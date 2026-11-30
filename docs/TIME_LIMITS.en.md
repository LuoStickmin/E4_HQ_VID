# Feature 2: movie time limits and card duration

[中文](TIME_LIMITS.md) · [Back to README](../README.en.md) · [Tutorial](TUTORIAL.en.md) · [Support matrix](../SUPPORT.md)

## What it does

Changes the E4 movie time-limit table (30 u32 millisecond values) to set the
per-clip timer to 20:00/29:59/59:59, and documents the stock per-clip limits,
8/16/32/64 GB card totals, the ~4 GB cap and the `NCDT` playback boundary.

**It changes the timer only. It does not lift the 4 GB per-file cap or fix
`NCDT` playback.**

## Table and values

| Value | Meaning |
| ---: | --- |
| `600000` | 10 min |
| `1200000` | 20 min |
| `1799000` | 29:59 |
| `3599000` | 59:59 |

| Model | Module | Table offset | Entries | Profile |
| --- | --- | ---: | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | 30 | `time_limits/profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | 30 | `time_limits/profiles/d7200_0104_time59.json` |

End markers: D750 `0x2F217C = 58348 (0xE3EC)`; D7200
`0x2DDE10 = 58347 (0xE3EB)`.

## Usage

```powershell
# stock check only
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# write the 59:59 module
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out b1230_104.time59.bin --json report.json
```

The patch changes 30 u32 values (90 bytes) and nothing outside the table.
Repack/read-back: [TUTORIAL.en.md](TUTORIAL.en.md).

## What really limits you

### 4 GB per-file cap

- Stops at about `0xFC000000 = 4,227,858,432 B` (4 GiB − 64 MiB), even on
  exFAT;
- 64 Mbps ~8:48, 42 Mbps ~13:25, 24 Mbps ~23:29, only ≤9.4 Mbps can approach
  59:59;
- it is a firmware/file-writer limit; the time-limit table cannot remove it.

### `NCDT` playback bug

- Some 4 GB long files are written without `NCDT`; the camera reports "cannot
  display this file" while a PC plays them;
- this is the only camera-side issue classified as a bug;
- workarounds: exFAT, shorter clips (50p 64M ~8:48 / ~26k frames), back up and
  `chkdsk`;
- root cause (`NCDT` writer/capacity) is not fixed; see
  [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md).

## Card duration and per-clip limits

- Stock per-clip limits + 8/16/32/64 GB card totals:
  [time_limits/docs/CARD_TIMES.en.md](../time_limits/docs/CARD_TIMES.en.md);
- 4 GB/59:59 per-clip table:
  [time_limits/docs/MAX_DURATIONS.en.md](../time_limits/docs/MAX_DURATIONS.en.md);
- model details: [D750.en.md](../time_limits/docs/D750.en.md),
  [D7200.en.md](../time_limits/docs/D7200.en.md);
- 4740/4741 `NCDT` analysis:
  [ANALYSIS_4740_4741.en.md](../time_limits/docs/ANALYSIS_4740_4741.en.md).

## Boundaries

- Timer only; 4 GB, `NCDT`, >4 GB files and auto-splitting are out of scope;
- 59:59 only matters at low bitrate/frame rate;
- table-to-mode mapping is inferred from D750/D7200 specs, not per-mode
  hardware-verified;
- data only; no recording-service code.

## Status

| Model | Time table | Status |
| --- | --- | --- |
| D750 1.15 | ✅ mapped | 90-byte patch, container-verified |
| D7200 1.04 | ✅ mapped | 90-byte patch, container-verified |
| other E4 | 🟨 scan needed | use `scan_time_tables.py` on each module |
