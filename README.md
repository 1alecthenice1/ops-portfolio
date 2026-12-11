# Operations portfolio

Write-ups from running my own infrastructure, in the formats data center
operations uses: incident reports, root-cause analyses and methods of procedure.
I'm an industrial electrician moving into critical facility and data center
operations; these show how I troubleshoot, document and control change.

| Write-up | What it shows |
|---|---|
| [Incident report: USB-C controller failure and display blackout](docs/incident-usb-c-display-stall.md) | Log correlation across subsystems, vendor fix backport, staged rollout with rollback, alerting for recurrence |
| [RCA: slow, unreliable Wi-Fi on a server board](docs/rca-wifi-noise.md) | Ruling out causes in order, measuring the noise floor, EMI from the board, swap test to isolate a failed path; 1.4 → 17 MB/s |
| [Clock backup battery, from the schematic to a verified fix](docs/rtc-backup-battery.md) | Reading a schematic (diode-OR backup supply), choosing the right cell, verifying with power removed |
| [Change management and monitoring on a two-drive server](docs/change-management-and-monitoring.md) | Test system before production, three rollback levels, safety interlocks in scripts, alerting, backups with restore tests |

## Related projects

- [android-native-nix](https://github.com/1alecthenice1/android-native-nix): root-cause
  work on a locked-down Android system, least-privilege permission design, measured
  2–21× speed-up.
- [lineage-rango-android-native-nix](https://github.com/1alecthenice1/lineage-rango-android-native-nix):
  a fault-tolerant, cost-controlled cloud build pipeline (spot VMs that restart
  themselves after being reclaimed, about $2.20 a build) with signed releases.

## Environment

ARM64 server board (Orange Pi 6 Plus, CIX CD8180), two NVMe drives, NixOS with
the whole system declared in Git, encrypted disks, on a UPS.
