# Incident report: USB-C controller failure and display blackout

| | |
|---|---|
| Date | 2026-12-04, about 18:00–21:00 |
| System | Production server (ARM64 board, CIX CD8180 SoC, vendor Linux 6.6) |
| Severity | Medium: one I/O port lost, primary display lost; no data loss, services stayed up |
| Status | Mitigated 2026-12-05; no controller failure since. Two isolated display timeouts without USB activity seen 2026-12-07, monitored |

## Summary

Three times in one evening, the server's USB-C controller stopped working a few
seconds after a phone connected to it disconnected. At the same moments the
DisplayPort monitor went black and did not recover when replugged. Only a physical
replug of the USB-C cable brought the controller back. The kernel logs showed that
each failure came right after the SoC's power-management firmware stopped
answering. I backported 13 of the chip vendor's own USB fixes, moved the USB-C
interrupts off the CPU that also serves the firmware mailbox and the display, and
added alerting for this exact failure pattern.

## Impact

- USB-C port unusable until physically replugged (3 times).
- Main display black; the desktop session kept running behind it.
- No service outage: networking, storage, remote access and backups were unaffected.

## Timeline

| Time | Event |
|---|---|
| ~18:00 | Server booted; phone connected over USB-C for software installs |
| evening | 3× the same sequence: phone disconnects → burst of firmware timeouts (`arm-scmi … timed out in resp`) → display `flip done timeout` → ~6 s later USB controller `HC died` |
| 21:02 | Reboot; investigation started from the saved kernel logs |
| 12-04 night | Logs compared with the 5 previous boots: zero firmware timeouts there |
| 12-05 | Fixes built and tested on the test drive first, then rolled out to production with a fallback boot entry |
| 12-05 | Alerting for this pattern added and self-tested with an injected log line |

## Investigation

1. **Correlated the logs.** The display and the USB failures were the same event,
   not two problems: both followed the same burst of timeouts from the SoC's system
   control processor (SCP), the firmware that manages clocks and power.
2. **Checked for CPU starvation.** Every device interrupt on this board lands on
   CPU 0 (no interrupt balancing): USB-C, the firmware mailbox and the display
   controller. A USB interrupt storm could starve the other two. No RCU stall was
   logged and CPU 0's worker threads kept running, so a real firmware stall is more
   likely, but this was not proven either way.
3. **Compared with the vendor's source tree.** The chip vendor's own kernel had 18
   USB fixes from mid-2026 that the board maker's kernel lacked, including one for
   the controller looping after a disconnect. 14 applied cleanly in order; I left out
   the ones that conflicted or only touched device-mode code.

## Root cause

Most likely a stall in the SoC's power-management firmware triggered by the USB-C
disconnect, which the older USB driver did not survive. The firmware itself is
closed and could not be inspected, so the root cause is **probable, not confirmed**.

## Corrective actions

| Action | Type | Status |
|---|---|---|
| 13 vendor USB fixes backported to the production kernel (+1 adaptation to the older kernel API) | Fix | Done; compile-tested, then tested on the test drive with the failure trigger (phone re-enumerating), then production |
| USB-C interrupts pinned to a separate CPU core, re-applied by udev whenever the controller is re-created | Mitigation (removes the starvation theory) | Done, logged at every change |
| Fallback boot entry to the previous kernel, protected from garbage collection | Rollback path | Done |
| Alert to my phone on `HC died`, firmware timeouts or display timeouts (rate-limited, with a log snapshot saved for each) | Detection | Done; self-tested |
| Display/Type-C state logger (connector status, roles) on every change | Diagnostics | Done |
| Never reset or rebind the USB-C controller from software (an earlier attempt froze the system) | Procedure | Documented |

## Follow-up

Since the fix: no controller failure and no firmware timeouts. Two single display
timeouts on 2026-12-07, each 20 minutes to 2 hours after the last USB activity
and without firmware timeouts. The alerting caught both and saved a snapshot. Still watching.

## Lessons

- Two symptoms at the same moment are often one fault. Line up the timestamps first.
- Interrupt placement is a real reliability setting on small systems, not just a
  performance one.
- Test the fix with the trigger that caused the failure, on a non-production unit
  first, and keep a one-step way back.
