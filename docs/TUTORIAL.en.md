# Tutorial: from stock firmware to a tested image

[中文](TUTORIAL.md) · [Back to README](../README.en.md) · [Bitrate](BITRATE.en.md) · [Time limits](TIME_LIMITS.en.md)

This tutorial covers both feature lines: **bitrate/menu labels** and the
**time-limit table/card duration**. All changes are data patches; camera code
is not modified. 4 GB, `NCDT`, 4K, 1080i60 and 10-bit are out of scope.

> ⚠️ Flashing carries risk. Read [LEGAL.md](../LEGAL.md) first; keep a stock
> image and a recovery path; only work on devices you own.

## 0. Choose the feature

| Goal | Feature line |
| --- | --- |
| 1080p60 HQ 64/60, NQ 42, `Hq` label | Bitrate |
| Per-clip timer 20:00/29:59/59:59 | Time-limit table |
| Bypass 4 GB, fix `NCDT` playback, 4K/1080i60 | ❌ unsupported (code/hardware) |

Read [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md) first, especially the rule
that only the `NCDT` playback failure is classified as a bug.

## 1. Prepare

- Stock full image: `D7200_0104.bin` or `D750_0115.bin`;
- `key_all.json` covering it, placed at `keys/key_all.json`;
- Python 3.9+, `pip install -r requirements.txt`;
- a camera-compatible SD card and a charged battery.

## 2. Decrypt the stock image

```powershell
python tools\decrypt_dslr2.py `
  --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --out D7200_0104.dec
```

You get `D7200_0104.dec.modules\b1230_104.bin` (D750 uses
`b1010_115a.bin`). Verify the module SHA-256 and known stock values before
continuing.

## 3A. Bitrate / menu labels

Example: D7200, both 60p and 50p HQ to 64/60, with `Hq` labels:

```powershell
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json `
  --out D7200_0104.dec.modules\b1230_104.hq64_50p.bin
```

For D750 60p use `profiles/d750_hq64.json`. Only change stock entries that
pass `--check`; **never** write 64M to 720p/640×424 (caps are 47.19M/27.79M).

## 3B. Time-limit table

Example: D7200, all 30 entries to 59:59:

```powershell
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out D7200_0104.dec.modules\b1230_104.time59.bin
```

For D750 use `d750_0115_time59.json`. The patch changes 90 bytes and nothing
outside the table.

> The timer only changes the timer. At 64 Mbps the 4 GB cap arrives at ~8:48,
> so 59:59 is not observable. Card/clip limits:
> [CARD_TIMES.en.md](../time_limits/docs/CARD_TIMES.en.md).

## 4. Repack

```powershell
python tools\repack_firmware.py `
  --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.hq64_50p.bin `
  --keep-tags --out D7200_0104.hq64_50p.bin
```

If you combine bitrate and time-limit patches, apply both to the same module
(bitrate first, then time limit), then replace and repack. The tool rebuilds
the directory/module CRCs/package CRC, re-encrypts and self-verifies.

## 5. Read-back verification

```powershell
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.hq64_50p.bin `
  --out D7200_0104.check.dec
```

Compare `check.dec.modules\b1230_104.bin` with the patched module SHA-256 and
confirm:
- differences are only in the declared rate/label/time-table ranges;
- the time table has the target values;
- labels keep the same length (or match the profile).

## 6. Flash and test

1. Copy `D7200_0104.*.bin` to the card root (not a subfolder);
2. Camera SETUP MENU → Firmware version → Update;
3. Record 10–20 seconds first; check bitrate/playback/menu;
4. Then long recordings: 64M hits 4 GB at ~8:48, 42M ~13:25, 24M ~23:29;
5. If the camera reports "cannot display this file", see the `NCDT` note; use
   exFAT or shorter clips.

## 7. Rollback

Keep the stock `D7200_0104.bin`; flash it back with the same update flow.
Never cross-flash D750 and D7200 images.

## 8. FAQ

- Bitrate, labels, support matrix: [BITRATE.en.md](BITRATE.en.md);
- Time limits, card duration, 4 GB/`NCDT`: [TIME_LIMITS.en.md](TIME_LIMITS.en.md);
- Bugs/limitations/compatibility: [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md);
- Adding a model: [ADD_MODEL.md](ADD_MODEL.md).
