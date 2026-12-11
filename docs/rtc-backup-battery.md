# Hardware: clock backup battery, from the schematic to a verified fix

| | |
|---|---|
| Date | 2026-10-23 to 2026-10-25 |
| System | ARM64 server board (Orange Pi 6 Plus), real-time clock chip Epson RX8900 |
| Result | Correct time on every cold start; verified with power removed for 5½ minutes |

## Problem

After every power-off the server started with its clock at **2021-10-15**. The time
was only correct once the network time service synced. Until then, logs and
time-named backups got wrong dates, and anything that checks certificates or ages
could misbehave.

## Investigation

1. **Kernel log:** the clock chip reported "update was detected" (lost time) at
   cold boots; warm reboots kept the time. → the chip loses power when the board
   does.
2. **Chip registers (read-only):** the chip's charge path from the main supply to
   its backup input was switched off.
3. **Board schematic, RTC page:** a **diode-OR** feeds the chip's backup input
   from either the 3.3 V supply (through 1 kΩ and a Schottky diode) or a 2-pin
   battery header (through 10 kΩ and a second Schottky diode). The battery diode
   blocks any current back into the battery, so **the battery is never charged**.
4. **Connector:** the manual gives a 1.0 mm pitch 2-pin header (JST SH size), pin 1
   positive.

## Decision

- Use a **primary (non-rechargeable) CR2032** coin cell. A rechargeable cell would
  never be charged by this circuit, so it would slowly run flat.
- No add-on clock module needed; the on-board chip is fine once it has backup power.
- Do **not** change the chip's charge settings from software.
- The first battery's plug did not fit the 1.0 mm header; I got a holder with the
  correct plug rather than modifying the board.

## Installation and verification

1. Fit the cell. (If it is fitted with the board unplugged, the chip has already
   lost its time; that's fine, step 2 sets it.)
2. Boot, wait for network time sync, then write that time to the clock chip.
3. **Power off and unplug for 5½ minutes.**
4. Cold boot: the kernel set the system clock from the chip to the correct time;
   the later network sync needed no jump; the chip's "voltage low" flag was clear.

## Lessons

- Read the schematic before buying parts: here it decided between a primary and a
  rechargeable cell.
- Verify a power-loss fix by actually removing power, long enough to matter.
- Order matters when replacing the cell later: unplug, swap quickly, then set the
  time after the next boot.
