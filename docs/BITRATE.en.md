# Feature 1: movie bitrate and menu labels

[中文](BITRATE.md) · [Back to README](../README.en.md) · [Tutorial](TUTORIAL.en.md) · [Support matrix](../SUPPORT.md)

## What it does

Changes `rate_a/rate_b` in the E4 movie-mode table and replaces same-length
UTF-16 labels. It does not touch resolution, timebase, flag, encoder modes or
add new menu items.

## Table layout

Typically 22 entries × `0x1C` bytes:

| Offset | Field |
| --- | --- |
| `0x00` | width/height (`height × 65536 + width`) |
| `0x04` | timebase numerator |
| `0x08` | timebase denominator |
| `0x0C` | frame-rate field |
| `0x10` | `rate_a` |
| `0x14` | `rate_b` |
| `0x18` | flag |

Profiles select a 1-based `entry`. Measured behaviour: `rate_b` is closer to the
effective target bitrate — `64/60` records at ~61.2 Mbps (60 + audio), stock
`42/35` at ~37 Mbps (35 + audio). For an effective 42M NQ stream, set `rate_b`
to 42 and `rate_a` at or above it.

## Supported models

| Model | Profile | Status |
| --- | --- | --- |
| D7200 C 1.04 | `profiles/d7200_hq64.json` (60p) | ✅ camera-tested |
| D7200 C 1.04 | `time_limits/profiles/d7200_hq64_50p.json` (60p+50p) | 🟨 container-verified, 50p not camera-tested |
| D750 1.15 | `profiles/d750_hq64.json` (60p + `Hq`) | ✅ camera-tested |
| D810 1.14 | `profiles/d810_hq64.json` | 🟩 stock-checked |
| D810A 1.03 | `profiles/d810a_hq64.json` | 🟩 stock-checked |
| D4S 1.33 | `profiles/d4s_hq64.json` | 🟩 stock-checked |
| D5500 1.02 | `profiles/d5500_hq64.json` | 🟩 stock-checked |
| D5600 1.20 | `profiles/d5600_hq64.json` | 🟩 stock-checked (packaging B) |
| D3400 C 1.13 | `profiles/d3400_hq64.json` | 🟩 stock-checked (packaging B) |

D5300/D3300 have local samples but the standard table/labels were not
auto-detected; D3500 lacks data.

## Usage

```powershell
# stock check only
python nikon_movie_patch.py --module b1230_104.bin `
  --config profiles\d7200_hq64.json --check

# write the patched module
python nikon_movie_patch.py --module b1230_104.bin `
  --config profiles\d7200_hq64.json `
  --out b1230_104.hq64.bin --json report.json
```

Repack and read-back: [TUTORIAL.en.md](TUTORIAL.en.md).

## Boundaries

- **1080p group cap = `70,780,800`**; 64M fits.
- **720p cap = `47,187,200`**; 64M is not safe, keep ~42–45M.
- **640×424 cap = `27,787,904`**; do not use it for 64M.
- Only `rate_a/rate_b` and same-length labels; no new menu items, enums or
  persistence.
- No 4K, 1080i60 recording, 10-bit or 4:2:2; those need encoder/capture/buffer
  changes, not data patches.
- If the font lacks a glyph, use `Hq` (lowercase q), not uppercase `Q`.

## Verification

- `--check` must pass the stock check;
- patched differences stay inside the declared rate/label ranges;
- repack self-check + decrypt read-back;
- record 10–20 seconds and confirm bitrate/playback/labels.

Known issues and workarounds: [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md).
