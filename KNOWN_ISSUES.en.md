# Known issues

[中文](KNOWN_ISSUES.md) · [Back to README](README.en.md) · [Tutorial](docs/TUTORIAL.en.md)

This document uses three categories so design limits and compatibility rules
are not mistaken for bugs:

- **Bug**: should work but does not — a camera/firmware defect.
- **Limitation**: design or patch-scope limit; not a bug.
- **Compatibility / ops**: model, image and verification rules; not a bug.

Scope: EXPEED 4 DSLR movie-bitrate and time-limit patches (D7200 1.04 and
D750 1.15 are the primary targets; other E4 bodies are stock-checked only).

## 1. Bugs (camera/firmware defects)

### BUG-1. A ~4 GB long file lacks `NCDT`, so the camera refuses playback 🟥
- **Symptom**: camera reports "cannot display this file"; VLC/PC/other devices
  play it normally.
- **Measured**:
  - 4740 (1080p60 HQ, 9:13, 33,141 frames): `udta` 104,256 B, including
    104,248 B `NCDT`; the camera plays it;
  - 4741 (1080p50 HQ, 15:13, 45,669 frames): `udta` only 8 B, **no `NCDT`**;
    the camera cannot play it;
  - a FAT32 64M file that filled 4 GB (4738) showed the same symptom.
- **Suspected cause**: before the file hits the 4 GB cap, the `NCDT`
  index/metadata does not fit (about a 128 KiB buffer, 3 B/frame or roughly
  90 B/sync sample); finalization writes an empty `udta`. This is a camera-side
  defect, not something caused by the bitrate/time-limit patches.
- **Workarounds**:
  1. use an exFAT card (4740 plays; FAT32 4738 does not);
  2. shorten each clip: raise 1080p50 HQ to 64/60 (~8:48, ~26k frames) with
     `time_limits/profiles/d7200_hq64_50p.json`;
  3. back up the card and run `chkdsk` for lost clusters.
- **Status**: open. The root cause is `NCDT` writing/capacity, which is
  code-level, not a data-table patch.
- **Still needed**: stock 50p, 50p 64M and 60p 24M recordings to 4 GB, comparing
  `NCDT` and playback, to separate frame/duration from 50p mode/finalization.

### BUG-1a. FAT32 full files are also unplayable (same root cause)
- **Symptom**: a 64 Mbps file that filled 4 GB on a FAT32 card cannot be
  played by the camera.
- **Workaround**: same as above — prefer exFAT plus shorter clips.
- **Status**: open; tracked together with BUG-1.

> Note: the 4 GB cap itself is a **Limitation** (Nikon's design), not a bug.
> The bug is that the camera rejects its own freshly written 4 GB file.

## 2. Limitations (design/scope, not bugs)

### L1. ~4 GB hard per-file cap 🟥
- About `0xFC000000 = 4,227,858,432 B` (4 GiB − 64 MiB); exFAT behaves the same.
- 64 Mbps ≈8:48, 42 Mbps ≈13:25, 24 Mbps ≈23:29; only ≤9.4 Mbps can approach
  59:59.
- **Not a bug**: Nikon's per-file design limit.

### L2. Setting the time table to 59:59 does not bypass 4 GB 🟨
- The table only controls the timer; the 4 GB cap arrives first.
- 59:59 only matters at low bitrate or if >4 GB support exists.

### L3. LV remaining time is card time, not per-clip limit 🟨
- A 16 GB empty card at 1080p60 64M shows 32:21, while a single clip is only
  8:48.
- The estimate (`0x90089086`/`0x90088FF8`) reads `rate_a` and free card space,
  so 32:21 is card time and is not a math bug.
- **Not a bug**: a UX/display-semantics limitation.

### L4. hh:mm:ss and per-mode max-duration hints are not implemented 🟥
- The LV field is MM:SS; HH:MM:SS requires UI renderer/layout changes, not a
  data patch.
- There is no dynamic "this mode max 8:48" hint; a static menu label can only
  be a fixed value.
- **Workaround**: use the tables in
  [time_limits/docs/MAX_DURATIONS.en.md](time_limits/docs/MAX_DURATIONS.en.md).
- **Status**: feature not implemented; not a bug.

### L5. Only 60p/50p HQ are 64/60; 30p/25p/24p remain 24/20 🟨
- The main `d7200_hq64.json` only changes 60p;
  `time_limits/profiles/d7200_hq64_50p.json` adds 50p; 30p/25p/24p are
  untouched.
- **Not a bug**: patch scope. Extending all HQ rows requires a custom profile
  and is unverified.

### L6. 50p 64M is not camera-tested ⚠️
- 60p 64M is camera-tested; 50p uses the same encoder at a different frame
  rate, so risk is low but unmeasured.
- **Advice**: record 10–20 seconds first; check bitrate/playback/heat.

### L7. Low-resolution modes such as 640×424 ⚠️
- The movie table contains 640×424 records, but the D7200 encoder may not have
  that mode; do not treat it as a reliable low-bitrate long-recording path (see
  the 640×424 lesson in FAILED_RESEARCHING).

## 3. Compatibility / ops (not bugs)

### C1. D750 and D7200 images are not interchangeable
- Normal model difference, not a bug.
- Use the matching full image: `D750_0115.*` for D750, `D7200_0104.*` for
  D7200; verify SHA-256 before flashing.

### C2. QEMU/analysis copies are not flashable
- `b1010_mmuoff.bin`, `b1230_104.*.bin` are modules/analysis artifacts, not
  full containers.
- Use the stock image plus `repack_firmware.py`.

### C3. "stock-checked" is not "camera-tested"
- D7200 60p and D750 60p are camera-tested; other models are stock-checked
  only.
- Record a short clip first on unverified models.

### C4. D3300 1.02: the 30-entry table was not found
- `scan_time_tables.py` finds 0 candidates in `b860_102.bin`; the constants at
  `0x1897D8`/`0x189CA4` look like code constants.
- This is an analysis-coverage gap, not a bug; D3300 needs separate work.

### C5. D810 Nikon-Patch offsets are container offsets
- `0x2BA67C`/`0x2EBBB0` are offsets in the container `.bin`, not in the
  `b920_114.bin` module.
- Re-scan the module and write a module-level profile.

### C6. Strict stock checks reject different versions
- `time_limit_patch.py` verifies every stock value; a different version/layout
  fails.
- Run `--check` first; never force a patch without matching stock.

### C7. Menu labels must keep the same length
- The UTF-16 pool is contiguous; replacements must have the same character
  count. The font may lack glyphs (e.g. uppercase `Q`), so this repository
  uses `Hq`.

## 4. One-line summary

- **Actual bug**: a ~4 GB long file lacks `NCDT`, so the camera cannot play it
  (BUG-1).
- **Not bugs**: model images are not interchangeable; only 60p/50p are 64M;
  59:59 does not bypass 4 GB; LV shows card time; QEMU copies are not
  flashable; D3300/D810 analysis coverage is incomplete.
