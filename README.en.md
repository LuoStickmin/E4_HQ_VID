# E4_HQ_VID

[中文](README.md) | [English](README.en.md) | [Support matrix](SUPPORT.md) | [Tutorial](docs/TUTORIAL.en.md) | [Known issues](KNOWN_ISSUES.en.md)

**Quick links:** [Bitrate patches](docs/BITRATE.en.md) · [Time limits & card duration](docs/TIME_LIMITS.en.md) · [Tutorial](docs/TUTORIAL.en.md) · [Support matrix](SUPPORT.md)

> ## ⚠️ Disclaimer
>
> - This project is **not affiliated with, authorized by, or endorsed by Nikon**.
>   Nikon, EXPEED and related marks belong to their respective owners.
> - The repository contains **no firmware, decrypted modules, keys or flashable
>   images**. Obtain firmware and `key_all.json` legally yourself.
> - Modifying, repacking or flashing firmware can brick the camera, void the
>   warranty, lose data, or violate local law. **You accept all risk.** Keep a
>   stock image and a recovery path.
> - This project is for research, interoperability and format analysis on
>   devices you own. Full terms: [LEGAL.md](LEGAL.md).

## What this project does

`E4_HQ_VID` targets Nikon EXPEED 4 DSLRs and now has **two data-driven feature
lines**:

1. **Movie bitrate / menu labels**: change `rate_a/rate_b` in the movie-mode
   table and replace same-length UTF-16 labels. Eight profiles: D7200, D750,
   D810, D810A, D4S, D5500, D5600, D3400.
2. **Movie time-limit table / card duration**: the 30-entry u32 millisecond
   table in D750 (`0x2F2104`) and D7200 (`0x2DDD98`), settable to 59:59; plus
   calculated 8/16/32/64 GB card durations and the real boundaries of the
   ~4 GB per-file cap and the `NCDT` playback bug.

Both lines follow the same process: **stock check → change only declared
fields → repack CRC/encryption → decrypt and verify**. They do not modify
camera code and do not solve code-level problems such as the 4 GB cap or
`NCDT`.

## Quick start

You need a stock firmware image (e.g. `D7200_0104.bin` / `D750_0115.bin`), a
`key_all.json` covering it, and Python 3.9+.

```powershell
# 1. Decrypt the stock image
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.bin --out D7200_0104.dec

# 2A. Change bitrate (example: D7200 60p+50p 64/60)
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

# 2B. Change the time-limit table (example: D7200, 59:59)
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# 3. Repack (replace the matching module)
python tools\repack_firmware.py --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.bin `
  --keep-tags --out D7200_0104.patched.bin
```

The full decrypt → choose feature → patch → repack → read-back → flash/test
walkthrough is in **[docs/TUTORIAL.en.md](docs/TUTORIAL.en.md)**.

## Feature 1: bitrate / menu labels

The movie-mode table uses fixed-size records (typically 22 × `0x1C` bytes).
A profile selects a 1-based `entry` and changes only `rate_a/rate_b` and
same-length labels.

| Model | Profile | Status |
| --- | --- | --- |
| D7200 C 1.04 | `profiles/d7200_hq64.json` | ✅ camera-tested (60p 64/60 + `Hq`) |
| D750 1.15 | `profiles/d750_hq64.json` | ✅ camera-tested (60p 64/60 + `Hq`) |
| D810 1.14 | `profiles/d810_hq64.json` | 🟩 stock-checked |
| D810A 1.03 | `profiles/d810a_hq64.json` | 🟩 stock-checked |
| D4S 1.33 | `profiles/d4s_hq64.json` | 🟩 stock-checked |
| D5500 1.02 | `profiles/d5500_hq64.json` | 🟩 stock-checked |
| D5600 1.20 | `profiles/d5600_hq64.json` | 🟩 stock-checked (packaging B, K8 recovered) |
| D3400 C 1.13 | `profiles/d3400_hq64.json` | 🟩 stock-checked (packaging B, K8 recovered) |

- D7200 `time_limits/profiles/d7200_hq64_50p.json` raises **60p and 50p HQ**
  to 64/60; the 50p image is container-verified only.
- The 1080p group cap is `70,780,800`; **720p is only `47,187,200` and
  640×424 only `27,787,904`**, so 64M is not safe there.
- Data only: no new menu items, resolutions or codecs. 4K, 1080i60 recording
  and 10-bit are out of scope.

See **[docs/BITRATE.en.md](docs/BITRATE.en.md)**.

## Feature 2: time limits / card duration

The E4 movie time-limit table is 30 u32 millisecond values:

| Value | Meaning |
| ---: | --- |
| `600000` | 10 min |
| `1200000` | 20 min |
| `1799000` | 29:59 |
| `3599000` | 59:59 |

| Model | Module | Table offset | Profile |
| --- | --- | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | `time_limits/profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | `time_limits/profiles/d7200_0104_time59.json` |

- Stock per-clip limits and 8/16/32/64 GB card totals:
  **[time_limits/docs/CARD_TIMES.en.md](time_limits/docs/CARD_TIMES.en.md)**.
- The table changes the timer only. It does **not** lift the ~4 GB per-file cap
  (`0xFC000000`, 4 GiB − 64 MiB), nor fix the camera's `NCDT` playback
  requirement.
- At 64 Mbps the 4 GB cap arrives at ~8:48, so 59:59 is not observable; 42M
  ~13:25, 24M ~23:29, and only ≤9.4 Mbps can reach 59:59.
- A long file without `NCDT` makes the camera report "cannot display this
  file". This is the only camera-side issue classified as a **bug**; see
  [KNOWN_ISSUES.en.md](KNOWN_ISSUES.en.md).

See **[docs/TIME_LIMITS.en.md](docs/TIME_LIMITS.en.md)**.

## Support matrix

There are 11 EXPEED 4 DSLRs; 8 have bitrate profiles, D750/D7200 are
camera-tested, the rest are stock-checked. Time-limit tables are currently
mapped for D750/D7200 only. Full status: **[SUPPORT.md](SUPPORT.md)**.

> Only D7200 and D750 have been camera-tested. Other models are not "safe to
> flash" just because they are stock-checked.

## Repository layout

```text
E4_HQ_VID/
  README.md / README.en.md      # overview (two feature lines)
  SUPPORT.md                    # support matrix (bilingual)
  KNOWN_ISSUES.md / .en.md      # bug / limitation / compatibility
  docs/
    TUTORIAL.md / .en.md        # standalone tutorial
    BITRATE.md / .en.md         # feature 1
    TIME_LIMITS.md / .en.md     # feature 2
    USAGE.md / FAQ.md / ADD_MODEL.md
  profiles/                     # bitrate profiles
  time_limits/                  # time-limit tools, profiles, card/analysis docs
  tools/                        # decrypt / repack
  nikon_movie_patch.py / scan_movie_modes.py
  tests/
```

## Safety and boundaries

- Data tables and same-length strings only; no new menu items, no encoder
  modes.
- Always run `--check` against stock, then repack with CRC self-verification
  and decrypt-read-back.
- On hardware, record 10–20 seconds first, then longer; keep the stock image
  and a recovery path.
- 4 GB, `NCDT`, 4K, 1080i60 and 10-bit are code/hardware-level and outside the
  data-patch scope.

## Contributing / security / license

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing; report
vulnerabilities/keys privately per [SECURITY.md](SECURITY.md); code is
GPL-3.0, see [LICENSE](LICENSE). Third-party notices: [NOTICE.md](NOTICE.md).

## Credits

- [WonderLantern/nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool)
  for the decrypt/repack toolchain (GPL-3.0);
- contributors who provided modules and test feedback;
- everyone who researches only on devices they own and follows the law.
