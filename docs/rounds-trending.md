# Rounds sheets that check themselves: trending readings on a simulated site

| | |
|---|---|
| Period | December 2026, in development |
| Site | **Made up**: 2N UPS, two generators, two chillers, three CRAHs; 31 readings, twice a day |
| Result | **190 of 200** planted faults found, against 77 of 200 with limit checks alone; 6 false alarms in 200 site-months |

No employer data, photos or drawings are involved. Whether readings may be
photographed, and where they may be processed, is the site owner's decision.

## Problem

Readings from a round are compared once, with the limits printed on the sheet, and
then filed. Most developing faults stay inside their limits for weeks: a tank that
loses 0.4 % a day, a transformer running hotter than its load explains, a start
battery charger fading. The evidence is on the sheets, but nobody plots it.

A wrong number on the sheet is the second problem. A lost decimal point or two
swapped digits either causes a false alarm or hides a real one.

## Method

![Left: a reading that doesn't fit its history, shown with its line from the photo. Right: the shift report with a falling fuel level and its limit](../images/rounds.png)

1. **Capture.** The technician photographs the printed sheet, and a small server at
   home reads it on its own neural processor. Or they type the readings while walking
   the round, and a number that doesn't fit is pointed out at the gauge.
2. **Verify before recording.** Every number is compared with its own history. A
   reading that doesn't fit is shown next to its line cut from the photo, with the
   usual value. It can't be saved until a person has checked, corrected or marked it
   as not taken.
3. **No signal.** Photos and typed rounds wait on the phone until there is reception.
4. **Analyze.** Ordinary arithmetic, no AI:
   - limits, confirmed by two rounds in a row
   - sudden changes
   - trends that would reach a limit within 45 days, after taking out the part that
     load or outdoor temperature explains
   - totals no single gauge shows: if UPS-A plus UPS-B passes 90 %, one unit can no
     longer carry the load, and 2N exists only on paper
5. **Report.** What needs attention, what to watch, and how long until the limit. Each
   finding can be taken to the [manuals](manuals-for-the-job.md) with one tap.

Planned work is logged, so a filter change or a refill isn't reported as a fault.

## Results

Scored once on 100 simulated sites of 60 days each that were not used for tuning,
with two planted faults per site and 1 % of the readings wrong on purpose.

| Planted fault | Found | Typical delay | Found by limits alone |
|---|---|---|---|
| Generator jacket water heater failed | 14 / 14 | half a day | 14 / 14 |
| Filter clogging early | 22 / 22 | 4 days | 20 / 22, after 21 days |
| Load growth removes 2N redundancy | 29 / 29 | 6 days | 29 / 29, after 13 days |
| Start battery charger failing | 23 / 23 | 7 days | 11 / 23 |
| Condenser fouling (head pressure for the weather) | 28 / 28 | 8 days | 2 / 28 |
| Transformer too hot for its load | 33 / 34 | 10 days | 1 / 34 |
| Fuel leak | 20 / 22 | 11.5 days | 0 / 22 |
| UPS battery string ageing (float current) | 21 / 28 | 13 days | 0 / 28 |

Reading the sheets, scored once on 96 new generated photos (tilted, unevenly lit,
blurred) after the fix described below:

| Layout | Read correctly | Wrong or missing | Of those, asked about |
|---|---|---|---|
| Narrow columns, 36 sheets | 99.4 % of 1,116 readings | 7 | 7 |
| Wide columns, as photographed from a monitor, 60 sheets | 98.3 % of 1,860 readings | 31 | 30 |

The one that slipped through was 74.1 read as 74.7, a difference smaller than that
gauge's normal scatter. A check against history cannot see that.

## The first real photo found what the simulation missed

The first photo taken with the phone was of a sheet on a monitor. 28 of the 30
readings on it were read correctly. The software asked about the other two, and about the
decimal point and the missing line planted on purpose, so nothing wrong could have
been recorded unnoticed.

The two misses had one cause. The sheet's columns were wider than on any generated
sheet, and in a tilted photo a value on the far right lines up with the row above or
below. Wide, tilted sheets were added to the test set, which reproduced the fault
(90 % read correctly). Three changes fixed it: matching along the page's measured
tilt, reading the page as one piece, and ignoring row numbers mistaken for text.

## A skipped gauge is not a healthy gauge

While testing typed rounds I saved one with only 2 of the 31 readings. The report came
back clean: the falling fuel level had disappeared, because the tank hadn't been read
that time. That is the dangerous kind of error, because it looks like good news.

Now a finding stays in the report for up to three days without a new reading, marked
"not read this time", and the report lists what wasn't read. An automatic test covers
the case, and the fault-detection results above did not change.

## Limits

- The simulation and the analysis have the same author. Real faults are messier, so
  these figures show that the method works, not how it would do on a live site.
- Slow battery ageing is the weakest result. Float current is no substitute for
  impedance or capacity testing.
- Photos work for printed sheets only. Handwritten ones have to be typed in.
- A finding says where to look. It is not a diagnosis, and it never tells anyone to
  operate equipment. Switching stays with the approved procedure and qualified people.

## Lessons

- A limit shows that something has failed; a trend shows when it will.
- Compare a reading with what drives it (load, weather, run hours), not only with a
  fixed number.
- Check data at the point of entry, while the gauge is still in front of you.
- Missing data must never read as "all clear".
- Test with the real thing early. One photo found a fault that 96 generated
  sheets had not.
