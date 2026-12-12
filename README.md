# Operations portfolio

Write-ups from running my own always-on server and from a simulated facility, in the
formats a critical environment team works in: incident reports, root-cause analyses, methods of
procedure (MOPs) and change control. I'm an industrial electrician with a
background in medium-voltage power restoration and AWS data center engineering
operations, moving into critical environment engineering. These show how I
protect uptime, isolate faults, follow procedure and document the work.

## How this maps to critical environment work

| Practice | Where it shows |
|---|---|
| Incident response and uptime | Service restored first, then root cause, then alerting so it can't recur silently |
| Root-cause analysis | Causes ruled out in order, measured rather than guessed, failed path isolated with a swap test |
| Backup power | Traced a diode-OR backup supply on the schematic, verified the fix with primary power removed |
| MOPs and change control | Tested off-production first, scripted steps with safety interlocks, rollback defined at three levels |
| Monitoring and maintenance | Alerting on key failure modes, backups proven by restore tests |
| Rounds and trending | Readings verified against their own history as they are taken; developing faults found days to weeks before a limit, on a simulated site |
| Maintenance documentation | The right page of the right manual for a job, with sources that can be checked, and a plain "this doesn't help" when it doesn't |
| Vendor coordination | Tracked the vendor's fix upstream and backported it under a staged rollout |

## Write-ups

| Write-up | What it shows |
|---|---|
| [Incident report: USB-C controller failure and display blackout](docs/incident-usb-c-display-stall.md) | Log correlation across subsystems, vendor fix backport, staged rollout with rollback, alerting for recurrence |
| [RCA: slow, unreliable Wi-Fi on a server board](docs/rca-wifi-noise.md) | Ruling out causes in order, measuring the noise floor, EMI from the board, swap test to isolate a failed path; 1.4 → 17 MB/s |
| [RCA: a new fast link that connected but carried nothing](docs/rca-direct-link-timeouts.md) | Packet capture at the receiving end, a silent block in the operating system, why earlier tests missed it, and a fallback that kept it from being an outage; 3 → 110 MB/s |
| [Clock backup battery, from the schematic to a verified fix](docs/rtc-backup-battery.md) | Reading a backup-supply schematic, choosing the right cell, verifying with primary power removed |
| [Change management and monitoring on a two-drive server](docs/change-management-and-monitoring.md) | MOP-style change: test system before production, three rollback levels, safety interlocks in scripts, alerting, backups with restore tests |
| [Rounds sheets that check themselves](docs/rounds-trending.md) | Trending beyond fixed limits on a simulated 2N site: 190 of 200 planted faults found against 77 with limit checks alone; a real photo test that exposed a fault, reproduced and fixed |
| [From a reading to the right page of the manual](docs/manuals-for-the-job.md) | Turning a trend into maintenance questions with page-level sources; a too-generous test of my own, how I caught it, and what honest scoring changed |

## Related projects

- [android-native-nix](https://github.com/1alecthenice1/android-native-nix): root-cause
  work on a locked-down Android system, least-privilege permission design, measured
  2–21× speed-up. It became the base for on-device AI: several apps on the phone use its
  TPU and Claude through one narrow, verified path ([one request, step by
  step](https://github.com/1alecthenice1/android-native-nix#one-request-end-to-end-read-the-text)).
- [lineage-rango-android-native-nix](https://github.com/1alecthenice1/lineage-rango-android-native-nix):
  a fault-tolerant, cost-controlled cloud build pipeline (spot VMs that restart
  themselves after being reclaimed, about $2.20 a build) with signed releases.

### How the software work carries over

| In these projects | In a critical environment |
|---|---|
| Every package pinned; any machine builds the same system; a known-good version is one step back | Standard configurations without drift; a back-out plan for every change |
| Extra rights for one program by verified identity, over one checked channel | Segmented building-management, power-monitoring and OT networks; least-privilege vendor access |
| AI on the device's own accelerator, next to the data; the agent acts only after a person approves | AI beside the equipment that works when the uplink is down, with the technician authorizing |
| Automatic fallback when a piece is missing | Fail safe: degrade instead of going down (transfer switches, N+1) |
| Acceptance tests and before/after benchmarks | Commissioning functional tests and baseline readings |
| Test system first, signed updates, verified installs | Staged changes under a method of procedure |

## Environment

ARM64 server board (Orange Pi 6 Plus, CIX CD8180), two NVMe drives, NixOS with
the whole system declared in Git, encrypted disks, UPS-backed power.
