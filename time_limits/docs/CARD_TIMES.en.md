# D7200 duration and card-capacity table (stock limits)

[中文](CARD_TIMES.md) · [Back to README](../../README.en.md) · [Time limits](../../docs/TIME_LIMITS.en.md)

Date: 2026-11-26  
Target: D7200 1.04, stock bitrates and stock per-clip limits.  
Purpose: one reference for "per-clip limit + how long an 8/16/32/64 GB card
lasts".

## Assumptions

- Card capacity uses nominal **1 GB = 1,000,000,000 B**; real usable capacity
  and filesystem overhead are usually 5–10% lower, so the table is an upper
  bound.
- Nominal bitrates (stock: 42/24/12/8/5 Mbps; patched 60p/50p HQ: 64 Mbps);
  VBR/audio/container overhead makes real recordings a few percent shorter
  (your 16 GB/64M measurement was 32:21 vs the calculated 33:20, about 3%).
- Per-clip limits come from the stock time table: 1080p60/50 HQ 10:00, NQ
  20:00; 1080p30/25/24 and 720p HQ/NQ 20:00 or 29:59; 640×424 29:59.
- The 4 GB per-file cap and the `NCDT` playback bug are separate; see the end.

## Table A: stock bitrate + stock per-clip limit + total card time

| Mode | Bitrate | Stock clip | 8 GB | 16 GB | 32 GB | 64 GB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1080p60 HQ | 42 Mbps | 0:10:00 | 0:25:24 | 0:50:48 | 1:41:35 | 3:23:10 |
| 1080p60 NQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 1080p50 HQ | 42 Mbps | 0:10:00 | 0:25:24 | 0:50:48 | 1:41:35 | 3:23:10 |
| 1080p50 NQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 1080p30 HQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 1080p30 NQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 1080p25 HQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 1080p25 NQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 1080p24 HQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 1080p24 NQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 720p60 HQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 720p60 NQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 720p50 HQ | 24 Mbps | 0:20:00 | 0:44:27 | 1:28:53 | 2:57:47 | 5:55:33 |
| 720p50 NQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 720p30 HQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 720p30 NQ | 8 Mbps | 0:29:59 | 2:13:20 | 4:26:40 | 8:53:20 | 17:46:40 |
| 720p25 HQ | 12 Mbps | 0:29:59 | 1:28:53 | 2:57:47 | 5:55:33 | 11:51:07 |
| 720p25 NQ | 8 Mbps | 0:29:59 | 2:13:20 | 4:26:40 | 8:53:20 | 17:46:40 |
| 640×424 30p HQ | 8 Mbps | 0:29:59 | 2:13:20 | 4:26:40 | 8:53:20 | 17:46:40 |
| 640×424 30p NQ | 5 Mbps | 0:29:59 | 3:33:20 | 7:06:40 | 14:13:20 | 28:26:40 |

> "Card total" is cumulative across clips, not one clip. Each clip is still
> limited by the stock per-clip limit and the 4 GB cap. Example: 1080p60 HQ on
> 16 GB is 50:48 total, split into 5 × 10:00 + 0:48.

## Table B: number of stock-limit clips (16 GB / 64 GB)

| Mode | Stock clip | 16 GB | 64 GB |
| --- | ---: | ---: | ---: |
| 1080p60 HQ | 0:10:00 | 5 + 0:00:48 | 20 + 0:03:10 |
| 1080p60 NQ | 0:20:00 | 4 + 0:08:53 | 17 + 0:15:33 |
| 1080p50 HQ | 0:10:00 | 5 + 0:00:48 | 20 + 0:03:10 |
| 1080p50 NQ | 0:20:00 | 4 + 0:08:53 | 17 + 0:15:33 |
| 1080p30/25/24 HQ | 0:20:00 | 4 + 0:08:53 | 17 + 0:15:33 |
| 1080p30/25/24 NQ | 0:29:59 | 5 + 0:27:52 | 23 + 0:21:30 |
| 720p60/50 HQ | 0:20:00 | 4 + 0:08:53 | 17 + 0:15:33 |
| 720p60/50 NQ | 0:29:59 | 5 + 0:27:52 | 23 + 0:21:30 |
| 720p30/25 HQ | 0:29:59 | 5 + 0:27:52 | 23 + 0:21:30 |
| 720p30/25 NQ | 0:29:59 | 8 + 0:26:48 | 35 + 0:17:15 |
| 640×424 30p HQ | 0:29:59 | 8 + 0:26:48 | 35 + 0:17:15 |
| 640×424 30p NQ | 0:29:59 | 14 + 0:06:54 | 56 + 0:27:36 |

## Patched 64 Mbps (60p / 50p HQ)

With the 60p+50p 64/60 image (`d7200_hq64_50p.json`):

| Mode | Bitrate | 4 GB clip | 8 GB | 16 GB | 32 GB | 64 GB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1080p60 HQ | 64 Mbps | 0:08:48 | 0:16:40 | 0:33:20 | 1:06:40 | 2:13:20 |
| 1080p50 HQ | 64 Mbps | 0:08:48 | 0:16:40 | 0:33:20 | 1:06:40 | 2:13:20 |

- At 64 Mbps the 4 GB cap comes first (~8:48), so the per-clip limit is 4 GB,
  not the stock 10:00.
- Your 16 GB empty card at 1080p60 64M showed 32:21, close to the 33:20
  nominal (actual bitrate/capacity differ by ~3%); that display is **card
  total**, not the 8:48 clip limit.
- The 59:59 time table only changes the timer; 64 Mbps still hits 4 GB first.

## Two extra limits this table cannot solve

1. **4 GB per-file cap**: about `0xFC000000 = 4,227,858,432 B`, exFAT too;
   64 Mbps ~8:48, 42 Mbps ~13:25, 24 Mbps ~23:29.
2. **`NCDT` playback bug**: some ~4 GB long files are written without `NCDT`;
   the camera reports "cannot display this file". See
   [KNOWN_ISSUES.en.md](../../KNOWN_ISSUES.en.md).

The stock per-clip limits come from the stock time table; the 59:59 patch does
not change the 4 GB or `NCDT` behaviour.
