# ThinkPad T470: fix CPU stuck at 400 MHz with a replacement battery

A ThinkPad T470 runs normally on AC but crawls on battery: the CPU sits at about 0.4 GHz, idle and
under full load. The cause is BD PROCHOT, a throttle signal from the laptop's power circuitry to the
CPU, here most likely triggered by an aftermarket internal battery. Unticking BD PROCHOT in
ThrottleStop removes the lock. The part that is missing from most guides: the usual way of starting
ThrottleStop automatically is switched off by Windows exactly when the laptop runs on battery.

## Symptoms

- On battery the CPU stays at about 400 MHz, even at idle, so it is not thermal throttling; on AC it
  reaches its full turbo.
- Windows power settings make no difference, and neither do the BIOS settings for battery
  performance.
- Plugging in AC restores full speed immediately.

## Cause

Intel's datasheet for 7th-gen Core U/Y processors (document 334661, vol. 1, section 5.1.5.4
"Bi-Directional PROCHOT#") says that when an external device drives PROCHOT#, "the package will
immediately transition to the lowest P-State (Pn)" and stays there until the signal is released.
On the i5-7200U that lowest state is 400 MHz (multiplier 4). On the T470 and T470s, users report
this on battery mainly with replacement batteries, often aftermarket or counterfeit ones; which chip
drives the signal (the embedded controller or the battery charger) is not documented.

The CPU only obeys the external signal while bit 0 of MSR `0x1FC` ("bi-directional PROCHOT") is set.
Intel does not document that bit for 7th-gen CPUs; its meaning is known from coreboot's firmware
code ("Enable Bi-directional PROCHOT as an input") and from ThrottleStop's author, whose BD PROCHOT
checkbox clears it.

The machine this was tested on:

| Part             | Value                                                                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model            | ThinkPad T470 (20HE), Core i5-7200U                                                                                                                |
| Firmware         | BIOS 1.77 (N1QETA2W), EC 1.36; the latest is BIOS 1.79 with the same EC                                                                            |
| Windows          | Windows 11 Pro for Workstations 23H2                                                                                                               |
| Internal battery | aftermarket ([Amazon.de B0BF9HQ2ML](https://www.amazon.de/dp/B0BF9HQ2ML)), reports name `419` and manufacturer `SMP`, capacity 111 % of its rating |
| Rear battery     | reports `01AV424` and `SANYO`; it was idle whenever the lock appeared                                                                              |
| ThrottleStop     | 9.7.3                                                                                                                                              |

Firmware does not help. Lenovo's only related fix (BIOS 1.42, "Fixed an issue where CPU clock stays
low with FRU P/N 01AV452 battery") covers one genuine Lenovo battery, and no later changelog up to
BIOS 1.79 mentions the CPU clock on battery or PROCHOT. The BIOS setup has no BD PROCHOT option, and
the [thinkpad-ec](https://github.com/hamishcoleman/thinkpad-ec) project has no patched EC firmware
for this generation.

## Diagnose with Windows' own tools

Run this in PowerShell while something keeps the CPU busy. It estimates the clock from the CPU's
performance percentage and its nominal clock. On the test machine it printed about 350 to 400 MHz
on battery with the lock active, and about 3000 MHz on AC under load.

```powershell
$max = (Get-CimInstance Win32_Processor).MaxClockSpeed
1..10 | ForEach-Object {
    $p = Get-CimInstance Win32_PerfFormattedData_Counters_ProcessorInformation -Filter "Name='_Total'"
    '{0:HH:mm:ss}  {1,4} MHz' -f (Get-Date), [int]($max * $p.PercentProcessorPerformance / 100)
    Start-Sleep 2
}
```

To see how each battery identifies itself:

```powershell
Get-CimInstance Win32_Battery | Format-Table Name, DeviceID, EstimatedChargeRemaining
```

`Name` is the name the pack reports; a genuine internal pack shows a Lenovo part number such as
`01AV421`. A short or odd name, like `419` here or `424` in a counterfeit reported on the Lenovo
forum, is a warning sign. A full part number proves nothing, though, because clones can copy it.

## Fix

1. Download ThrottleStop from [TechPowerUp](https://www.techpowerup.com/download/techpowerup-throttlestop/)
   and unpack it, for example to `C:\Program Files\ThrottleStop`.
2. Start it as administrator and untick **BD PROCHOT** on the main window; this takes effect at once.
   Click **Save** to write the setting to `ThrottleStop.ini`, which ThrottleStop applies on every
   start, then close it.
3. Start it automatically with the task below, not with a task created in the Task Scheduler
   wizard.

### The Task Scheduler trap

Unless told otherwise, a scheduled task does not start on battery and is stopped when the computer
switches to battery; in the Task Scheduler window these are the conditions

- **Start the task only if the computer is on AC power**
- **Stop if the computer switches to battery power**

So ThrottleStop never starts when you sign in on battery, and Windows ends it the moment you unplug.
The laptop can still seem fixed for a while: ThrottleStop 9.7 locks BD PROCHOT off once you clear it,
and on some machines only a full shutdown releases that lock. Two more gaps:

- A sign-in trigger does nothing before anyone signs in.
- Waking from sleep can set BD PROCHOT again; this is reported for the X270 and the X1 Extreme.
  ThrottleStop's author recommends leaving it running so that it disables BD PROCHOT again after
  resume.

### The task

This task runs ThrottleStop as the system account at startup and after every wake from sleep, on
battery too, without a time limit. Started before sign-in, ThrottleStop runs in the background
without a window or tray icon. Adjust the two paths if ThrottleStop lives elsewhere, save it as
`ThrottleStop.xml`, and register it in an administrator PowerShell:

```powershell
Register-ScheduledTask -TaskName ThrottleStop -Xml (Get-Content -Raw .\ThrottleStop.xml)
Start-ScheduledTask ThrottleStop
(Get-ScheduledTask ThrottleStop).Principal   # should show SYSTEM and ServiceAccount
```

```xml
<Task version="1.2" xmlns="http://schemas.microsoft.com/windows/2004/02/mit/task">
  <RegistrationInfo>
    <Description>Starts ThrottleStop at startup and after every wake from sleep, so BD PROCHOT stays disabled on battery.</Description>
  </RegistrationInfo>
  <Triggers>
    <BootTrigger>
      <Enabled>true</Enabled>
      <ExecutionTimeLimit>PT0S</ExecutionTimeLimit>
    </BootTrigger>
    <EventTrigger>
      <Enabled>true</Enabled>
      <ExecutionTimeLimit>PT0S</ExecutionTimeLimit>
      <Subscription>&lt;QueryList&gt;&lt;Query Id="0" Path="System"&gt;&lt;Select Path="System"&gt;*[System[Provider[@Name='Microsoft-Windows-Power-Troubleshooter'] and EventID=1]]&lt;/Select&gt;&lt;/Query&gt;&lt;/QueryList&gt;</Subscription>
    </EventTrigger>
  </Triggers>
  <Principals>
    <Principal id="Author">
      <UserId>S-1-5-18</UserId>
      <RunLevel>HighestAvailable</RunLevel>
    </Principal>
  </Principals>
  <Settings>
    <MultipleInstancesPolicy>StopExisting</MultipleInstancesPolicy>
    <DisallowStartIfOnBatteries>false</DisallowStartIfOnBatteries>
    <StopIfGoingOnBatteries>false</StopIfGoingOnBatteries>
    <ExecutionTimeLimit>PT0S</ExecutionTimeLimit>
    <Enabled>true</Enabled>
  </Settings>
  <Actions Context="Author">
    <Exec>
      <Command>"C:\Program Files\ThrottleStop\ThrottleStop.exe"</Command>
      <WorkingDirectory>C:\Program Files\ThrottleStop</WorkingDirectory>
    </Exec>
  </Actions>
</Task>
```

Notes on the task:

- `PT0S` means no time limit. It is set on each trigger as well, because a trigger without its own
  limit defaults to 72 hours.
- The wake trigger listens for Power-Troubleshooter event 1, which Windows logs after sleep (S3) and
  hibernation. The T470 uses S3 sleep. On a laptop with Modern Standby (`powercfg /a` lists "Standby
  (S0 Low Power Idle)"), that event is reportedly not logged; use Kernel-Power event 507 there.
- `StopExisting` is meant to make the wake trigger restart ThrottleStop so that it applies its
  settings again; in the one wake tested here, the running copy simply kept going and the lock did
  not return.
- Disable any older ThrottleStop autostart task so that two copies do not run at once.
- To change a ThrottleStop setting later, stop the task, run ThrottleStop by hand, change and save,
  close it, and start the task again.

## Result

Measured on the test machine on battery, all four threads under full load, Windows power mode "Best
power efficiency":

| State                        | Idle     | Full load       |
| ---------------------------- | -------- | --------------- |
| Lock active, no ThrottleStop | ~380 MHz | ~380 MHz        |
| ThrottleStop task running    | ~1.1 GHz | ~1.8 to 2.0 GHz |

Normal power saving keeps working: ThrottleStop only removes the forced minimum. How much the CPU
saves on battery is still set by the Windows power mode ("Best performance" reached about 3.0 GHz
under the same load).

What was tested on battery:

- **Restart without anyone signing in:** the startup trigger started ThrottleStop about 45 seconds
  after boot, and the CPU ran at about 1.8 to 2.0 GHz under load.
- **One sleep and wake:** the lock did not return. After that wake the CPU reached full turbo under
  load even in "Best power efficiency"; whether Windows or ThrottleStop caused that is not known.

## Risks

- **ThrottleStop's driver has a known vulnerability**, CVE-2025-7771: `ThrottleStop.sys` 3.0.0.0
  allows arbitrary physical memory read and write and has been abused by ransomware to kill
  security software. There is no fixed version: 9.7.3 (April 2025) is the latest release, it still
  installs that driver (checked by hash on the test machine), and its author wrote in 2026 that
  ThrottleStop may never be updated. This setup loads the driver at every start. Some antivirus
  products and Microsoft Defender's rule "Block abuse of exploited vulnerable signed drivers" block
  it; check that ThrottleStop actually runs.
- **The CPU ignores every external throttle request.** Its own thermal protection stays active, but
  BD PROCHOT is also how the battery charger asks the CPU to slow down when the battery current is too
  high or the voltage drops. With it disabled, heavy load on a weak pack could trip the pack's own
  protection and switch the laptop off. If that happens, tick BD PROCHOT again.
- **Replacing the battery that triggers the lock** with a genuine Lenovo pack should remove the
  cause instead of hiding it: users report that the lock goes away as soon as the suspect pack is
  removed. Genuine packs have triggered it too, though (see the BIOS 1.42 fix above).

## References

- Intel 7th Gen Core U/Y datasheet, vol. 1 (334661), section 5.1.5.4:
  <https://cdrdv2-public.intel.com/334661/334661_7th-gen-core-family-mobile-u-y-processor-lines-datasheet-vol1-rev008.pdf>
- T470 stuck at 0.38 GHz with a counterfeit replacement battery:
  <https://forum.thinkpads.com/viewtopic.php?t=132396>, also on the
  [Lenovo forum](https://forums.lenovo.com/t5/ThinkPad-T400-T500-and-newer-T-series-Laptops/BIOS-ThinkPad-T470-CPU-speed-is-limited-to-38GHz-when-using-battery/m-p/5076613)
- T470 BIOS readme with the 01AV452 fix: <https://download.lenovo.com/pccbbs/mobiles/n1quj45w.html>
- ArchWiki, the same lock and the Linux equivalent (MSR `0x1FC`):
  <https://wiki.archlinux.org/title/Lenovo_ThinkPad_T480>
- ThrottleStop's author on starting it with the Task Scheduler:
  <https://www.techpowerup.com/forums/threads/throttlestop-auto-start-on-boot.334256/> and on
  keeping BD PROCHOT disabled after resume:
  <https://www.techpowerup.com/forums/threads/user-throttlestop-silently-to-disable-bd-prochot.291797/>
- CVE-2025-7771: <https://nvd.nist.gov/vuln/detail/cve-2025-7771> and Kaspersky's advisory
  <https://github.com/klsecservices/Advisories/blob/master/K-TechPowerUp-2025-001.md>
