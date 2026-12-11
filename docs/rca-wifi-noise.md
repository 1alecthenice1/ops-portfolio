# Root-cause analysis: slow, unreliable Wi-Fi on a server board

| | |
|---|---|
| Period | 2026-10-25 to 2026-11-26 |
| System | ARM64 server board with an M.2 Wi-Fi card (Realtek RTL8852BE, 2×2) |
| Result | Download speed **1.4 → 17 MB/s**, signal-to-noise ratio **5 → 25 dB**, 0 % packet loss |

## Problem

Large downloads broke off every ~1.3 MB, and the board could not finish a 16 MB
download without many retries. The first suspicion was the VPN.

## Method: rule out, then measure at the radio

| Check | Result |
|---|---|
| VPN tunnel size (MTU) and configuration | Fine |
| Network manager / VPN / driver events in the logs | None at the moments of failure |
| Same access point and channel throughout, channel otherwise quiet | Yes |
| Power saving on the card, off vs on | No difference |
| **Another device (phone) on the same access point** | **Fast (680/576 Mbit/s)** → router and coverage are fine; the problem is at the board |
| Ping to the router | Average 11 ms, max 191 ms, losses in bursts up to 10 % |
| **Card's own radio statistics (driver debug data)** | Signal −60 dBm (normal) but **SNR only 5–7 dB**: the noise floor was about −66 dBm where −90 to −95 is normal |

The signal was strong, but the noise near the card was about 25 dB too high. The
board itself was the noise source.

## Fixes, one at a time, each measured

| Step | SNR | Speed through the VPN | Notes |
|---|---|---|---|
| Start: antennas lying loose over the heatsink and fan | 5–7 dB | 1.4–2.1 MB/s with breaks | |
| Antennas moved away from the board | 10–12 dB idle, **6–8 under load** | 4.2–7.5 MB/s, no breaks | Noise still rose with CPU load → antennas still too close |
| External antennas + EMF shielding | **20–22 dB, steady under load** | 2.1 MB/s | Noise solved, but one receive chain was **34 dB weaker** than the other, so the board fell back to 2.4 GHz |
| **Swap test**: swap the two external antennas | Weak chain stayed on chain A | | → antennas fine; fault inside the case (connector not seated / pigtail) |
| Reseated chain A | | 5.1 MB/s | Board back on 5 GHz |
| 6 dBi antennas | **24–26 dB steady**, chain gap ~10 dB | **16–17.6 MB/s** | 0 % loss over 50 pings |

## Root cause

Electrical noise from the board (CPU, power stages, high-speed links next to the
Wi-Fi card) coupled into antennas placed directly over it, plus a poorly seated
antenna connector on one receive chain.

## Lessons

- Signal strength alone says little: measure the **noise floor** too.
- A known-good device on the same network splits the problem in half immediately.
- Swap tests isolate a fault between parts without extra instruments.
- Change one thing at a time and measure after each change; the load-dependent
  noise was only visible because SNR was measured idle **and** under load.
