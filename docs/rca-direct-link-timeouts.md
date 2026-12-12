# Root-cause analysis: a new fast link that connected but carried nothing

| | |
|---|---|
| Date | 2026-12-12 |
| System | Phone with my own Android build, home server, temporary 5 GHz link between them for system updates |
| Impact | None on service: every download fell back to the existing route and finished there |
| Result | A 2.1 GB update in **about 20 seconds at 110 MB/s**, instead of more than 10 minutes at about 3 MB/s |

## Background

System updates for the phone come from my own server. The usual route goes through a
router and an encrypted tunnel at about 3 MB/s. When both devices are in the same
room, the server can open a direct Wi-Fi link for just that download. The design
required a fallback: if the link fails at any point, the download continues on the
usual route from the same byte.

## Problem

On the first build with the feature, the server's link was up after 0.5 seconds and
the phone had an address on it 2 seconds after joining. Every connection over it then
timed out. The fallback took over as designed.

Earlier tests of the same link had reached 32 to 64 MB/s.

## Method: find out where the packets stop

| Check | Result | Conclusion |
|---|---|---|
| Link and address, both ends | Up, address assigned | The radio link is fine |
| Firewall on the server | The same rule works for another service on this kind of link | Not the server's firewall |
| Phone's source address in the error | The right one for the new link | Not a routing mistake |
| **Packet capture on the server's end** | Address requests and broadcasts from the phone arrive. **Not one connection attempt does** | Lost inside the phone, before it is sent |
| Phone's own table of network permissions per app | The updater lacks "local network access". Other apps have it | Cause found |

## Root cause

Android 17 blocks apps from reaching devices on the local network unless they hold a
new permission. It gives no error: the packets are dropped, which looks exactly like
a dead link. Apps built for older Android versions get the permission automatically.
The updater is built for the newest version and had to ask for it.

**Why testing missed it:** the earlier speed tests ran as a system tool that already
has this permission. They proved the link, not the path the real program takes.

## Correction and prevention

| | |
|---|---|
| Fix | The updater requests the permission, and the build grants it by default |
| Verification | The real updater on the real phone: 2.1 GB in about 20 s, no errors, home Wi-Fi stayed connected |
| Prevention | The automatic check after every build now fails if the permission is missing. Run against the faulty build, it reports the fault |

## A second finding: the check that cried wolf

Before this build could be installed, the signature check rejected it: "wrong
signature type". The signature was correct. The check stopped reading another
program's output as soon as it had its answer, that program sometimes reported the
closed connection as an error, and the check took that for a failure.

I confirmed the signature independently before changing anything, then corrected the
check and repeated all of them. Overriding a failed safety check because "it's
probably the check" would have been the wrong habit, even though it was the check.

## Lessons

- A link light is not a load test. Prove the path with the real equipment on it.
- Test with the same rights and the same program that will do the job. Testing around
  a protection says nothing about what happens through it.
- With a silent loss, measure at the receiving end: what arrives, and what doesn't,
  tells you where it stops.
- Design the fallback first. It turned this fault into a note in a log, not an outage.
- When a safety check fails, prove which one is wrong, the equipment or the check,
  before going on.
