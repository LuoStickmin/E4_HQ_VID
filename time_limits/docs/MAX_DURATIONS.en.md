# D7200 per-clip duration reference (50p/60p 64M + 59:59 table)

[中文](MAX_DURATIONS.md) · [Back to README](../../README.en.md) · [Time limits](../../docs/TIME_LIMITS.en.md)

Date: 2026-11-26  
Basis: movie table `b1230_104.bin` + 4 GB cap `0xFC000000 = 4,227,858,432 B`.  
Note: the tables are theoretical 4 GB durations based on `rate_a`; actual
bitrate/audio overhead makes hardware recordings a few seconds longer.

## 1080p

| Mode | fps | HQ rate | HQ 4 GB | NQ rate | NQ 4 GB | Actual clip after 59:59 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1080p60 | 59.94 | 64 M | **8:48** | 24 M | 23:29 | 8:48 / 23:29 |
| 1080p50 | 50.00 | 64 M | **8:48** | 24 M | 23:29 | 8:48 / 23:29 |
| 1080p30 | 29.97 | 24 M | 23:29 | 12 M | 46:59 | 23:29 / 46:59 |
| 1080p25 | 25.00 | 24 M | 23:29 | 12 M | 46:59 | 23:29 / 46:59 |
| 1080p24 | 23.98 | 24 M | 23:29 | 12 M | 46:59 | 23:29 / 46:59 |

## 720p / 640×424

| Mode | fps | HQ rate | HQ 4 GB | NQ rate | NQ 4 GB | Actual clip (59:59 timer) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 720p60 | 59.94 | 24 M | 23:29 | 12 M | 46:59 | 23:29 / 46:59 |
| 720p50 | 50.00 | 24 M | 23:29 | 12 M | 46:59 | 23:29 / 46:59 |
| 720p30 | 29.97 | 12 M | 46:59 | 8 M | 70:28 | 46:59 / **59:59** |
| 720p25 | 25.00 | 12 M | 46:59 | 8 M | 70:28 | 46:59 / **59:59** |
| 640×424 | 29.97 | 8 M | 70:28 | 5 M | 112:45 | **59:59 / 59:59** |
| 640×424 | 25.00 | 8 M | 70:28 | 5 M | 112:45 | **59:59 / 59:59** |

> The last two HQ rows could hold 70/112 minutes at 4 GB, but the time table is
> 59:59, so the timer fires first.

## Card estimate vs per-clip limit

A 16 GB exFAT empty card at 1080p60 64M shows **32:21**:

`16 GB × 8 ÷ 64 Mbps ≈ 33:20`; at ~66 Mbps actual it is 32:21. This is the
**whole-card remaining time**, not the per-clip limit. The same card's
per-clip limit is still **8:48** (4 GB); recording stops and you must press
record again.

## Max in-camera single clip (stock firmware limits)

From the stock time table:

| Mode | Per-clip limit |
| --- | ---: |
| 1080p60/50 HQ | 10:00 |
| 1080p60/50 NQ | 20:00 |
| 1080p30/25/24 HQ | 20:00 |
| 1080p30/25/24 NQ | 29:59 |
| 720p60/50 HQ | 20:00 |
| 720p60/50 NQ | 29:59 |
| 720p30/25, 640×424 | 29:59 |

Card totals for 8/16/32/64 GB: [CARD_TIMES.en.md](CARD_TIMES.en.md).

> After the 64 Mbps patch the 4 GB cap comes first (~8:48 for 60p/50p HQ).
> 4 GB and the `NCDT` playback bug are extra limits; see
> [KNOWN_ISSUES.en.md](../../KNOWN_ISSUES.en.md).

## hh:mm:ss display

The LV estimate is card-based and shown as **MM:SS** (32:21). Changing it to
**HH:MM:SS** requires LV overlay renderer/layout changes, not a data patch:

- the estimate is in seconds (`0x90089086` / `0x90088FF8`); formatting is in
  the UI;
- if the field is only 4 characters (MM:SS), adding hours needs a wider field;
- if the field already has an hours place, only formatting/zero-padding is
  needed.

A photo of the LV screen (with the time field) is needed to decide.
