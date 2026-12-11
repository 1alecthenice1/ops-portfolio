# Change management and monitoring on a two-drive server

How I run a home server (ARM64 board, two NVMe drives) with the same discipline as
a production site: every change is tested on a separate system first, every change
can be undone, and failures reach my phone.

## Layout: production and test on separate drives

| Drive | Role |
|---|---|
| **pro** | Production. Boots by default. Only receives changes that worked on proto. |
| **proto** | Test system. Experiments (kernels, drivers, filesystems, boot chain) happen here first. |

The boot menu picks the drive, so a failed experiment is one reboot away from a
working system. No USB stick, no reinstall.

## Method of procedure for a change

1. **Before:** commit the configuration and tag the current production state as known-good.
2. **Build on production, test on proto.** The test system's software is built on
   the production drive and copied over, so the test drive runs exactly what
   production will run.
3. **Test with the real trigger** (for example: reconnect the device that crashed
   the controller; boot without network; pull the power).
4. **Promote** to production only after the test passes.
5. **Kernel changes** get an extra boot entry for the previous kernel, protected
   from cleanup.
6. **After:** check for failed services, then tag the new known-good state.

## Three rollback levels

| Level | Time | How |
|---|---|---|
| Configuration generation | seconds | Switch back to the previous system generation |
| Configuration history | minutes | Every build records the commit it came from; known-good tags to return to |
| Drive | one reboot | Boot the other drive; reinstall the broken one from it (scripted, with safety checks) |

The reinstall scripts refuse to run if anything on the target drive is mounted,
if they would run on the wrong drive, if the two drives would share a partition
label, or if the boot menu doesn't match the new layout. If an install fails
after the point of no return, they print a red "NOT bootable" banner.

## Monitoring and alerting

Alerts go to my phone (push notifications) with host and unit names only, never log contents.

| What | How | Alert |
|---|---|---|
| Failed services | Check every 5 minutes, one alert per newly failed unit per boot; also services stuck restarting | Immediate |
| Daily status | Drive health (SMART), failed services, free space, highest temperature, age of the last good backup, age of the offline copy | Daily 09:00; high priority if SMART fails, disk ≥ 90 %, backup ≥ 48 h old, offline copy ≥ 35 days old |
| Drive health | `smartd` on both NVMe drives | Desktop + phone |
| Filesystem integrity | Monthly btrfs scrub | Via failed-service alerts |
| Memory exhaustion | `earlyoom` kills the least important process before the system locks up | Desktop + phone |
| Hardware stalls | Kernel log watcher for USB controller death, firmware timeouts, display timeouts | Phone, rate-limited, log snapshot saved |
| Automatic updates | Weekly application updates; refused if the kernel would change; health check after 2 minutes; **automatic rollback** + high-priority alert on failure | Phone, with the version changes |

## Backups

- Daily encrypted backup to cloud storage, with a restore test script that restores
  files and compares them with the live copies.
- Offline copy on a separate card, checked by the daily status message.
- A recovery set (encrypted keys, configuration bundle, essential system identity)
  kept both online and offline, so the server can be rebuilt from a blank drive.
- The whole system is declared in one Git repository (NixOS), so a rebuild produces
  the same system.

## Power

The server runs on a UPS. Next step: connect the UPS data port so the server shuts
down cleanly on low battery.
