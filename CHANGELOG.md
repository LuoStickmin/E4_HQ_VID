# Changelog / 更新日志

[中文](#中文) · [English](#english)

The English section keeps the full history. The Chinese section summarizes the
same releases.

## 中文

### [Unreleased] / 未发布
- **文档重组为两条主线**：码率/菜单标签、时长表/卡容量；README 重写，新增
  `docs/TUTORIAL.md`、`docs/BITRATE.md`、`docs/TIME_LIMITS.md` 及对应英文版。
- 新增 `KNOWN_ISSUES.en.md`；`KNOWN_ISSUES.md` 保持 Bug / Limitation /
  Compatibility 三类。
- 新增 `time_limits/`：E4 电影时长表扫描/补丁、D750 `0x2F2104`、D7200
  `0x2DDD98`、59:59 profile。
- 新增 `time_limits/profiles/d7200_hq64_50p.json`：60p/50p HQ 64/60；
  50p + 59:59 镜像容器级验证，未真机验证。
- 新增 `time_limits/docs/CARD_TIMES.md`：原厂单段上限 + 8/16/32/64 GB 卡时长。
- D3400/D5600 的 packaging-B K8 已恢复；`repack_firmware.py --k8` 可重算摘要，
  相机接受度仍未验证。

### [0.4.1] - 2026-11-16
- D750 1.15 码率 profile 真机验证通过（1080p60 HQ 64/60 + `Hq`，回放正常）。
- 状态文档更新：D7200/D750 为真机实测，其余 6 个 profile 仍是 stock 校验。

### [0.4.0] - 2026-11-15
- 新增 D4S/D5500/D5600/D810A profile；共 8 个 profile。
- D5600 packaging B，K8 `6FA0738BE53A7DE7`。
- D5300/D3300 待分析；D3500 缺数据。

### [0.3.0] - 2026-11-15
- 新增 `SUPPORT.md` EXPEED 4 全支持矩阵（11 款）。
- README 增加最近更新和机型总表。

### [0.2.1] - 2026-11-13
- 双语 README、CONTRIBUTING、LEGAL、SECURITY、CODE_OF_CONDUCT、CHANGELOG、
  FAQ、issue/PR 模板。

### [0.2.0] - 2026-11-13
- 新增 D3400 C 1.13 profile、组合标签补丁、packaging-B 警告。
- D3400 模块补丁 69 字节（8 码率 + 61 标签）。

### [0.1.0] - 2026-11-13
- 初始仓库：`nikon_movie_patch.py`、`scan_movie_modes.py`、D7200/D750/D810
  profile、解密/重封包工具、测试和用法文档。

## English

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

### [Unreleased]

#### Added
- **Documentation reorganized around two feature lines**: movie
  bitrate/menu labels and movie time limits/card duration. README rewritten;
  new `docs/TUTORIAL.md`, `docs/BITRATE.md`, `docs/TIME_LIMITS.md` and their
  English pairs.
- `KNOWN_ISSUES.en.md`; `KNOWN_ISSUES.md` keeps the Bug / Limitation /
  Compatibility split.
- `time_limits/`: read-only scanner and data patcher for the E4 movie
  time-limit table (u32 milliseconds). D750 1.15 table at `0x2F2104`, D7200
  1.04 at `0x2DDD98`; profiles set the 30 entries to 59:59.
- `time_limits/profiles/d7200_hq64_50p.json`: 1080p60 and 1080p50 HQ both
  64/60 Mbps with `Hq` labels. The combined 50p + 59:59 image is
  container-verified (SHA-256 `93974982…305288b`), not camera-tested.
- `time_limits/docs/CARD_TIMES.md`: stock per-clip limits plus calculated
  8/16/32/64 GB card totals (and the 64 Mbps patched rows).
- `KNOWN_ISSUES.md`: known bugs, limitations and compatibility notes. The only
  camera-side bug listed is the missing `NCDT` block on ~4 GB long recordings
  (camera refuses playback). The 4 GB cap, 59:59 timer, card-based LV estimate,
  60p/50p-only 64M scope and model/image rules are classified as limitations or
  compatibility notes, not bugs.

#### Changed
- Documentation audit: D3400's packaging-B `K8` is no longer "unknown". It was
  recovered as `AF08FBDBB582B587` on 2026-11-15 (see the sibling
  Nikon-Expeed-4-and-5-firmware-tool `docs/k8-dslr.md`); `repack_firmware.py --k8`
  can now verify and recompute the header digest. Camera acceptance remains
  unverified.
- Removed stale "K8 unknown / cannot repack" wording from README, SUPPORT,
  USAGE and FAQ.

### [0.4.1] - 2026-11-16

#### Changed
- D750 1.15 profile **camera-tested and passed**: 1080p60 HQ 64/60 Mbps +
  `Hq`, playback OK.
- Status docs now list D7200 and D750 as camera-tested; the other six profiles
  remain stock-checked only.

### [0.4.0] - 2026-11-15

#### Added
- D4S 1.33 profile (`d4s_hq64.json`, table `0x262F48`).
- D5500 1.02 profile (`d5500_hq64.json`, table `0x2D0334`, combined labels).
- D5600 1.20 profile (`d5600_hq64.json`, table `0x301C8C`, combined labels,
  packaging B; K8 recovered as `6FA0738BE53A7DE7`).
- D810A 1.03 profile (`d810a_hq64.json`, table `0x28B940`).
- `module` field in every profile, so the main module is explicit.

#### Changed
- Eight profiles now ship: D7200, D750, D810, D810A, D4S, D5500, D5600, D3400.
- At 0.4.0 only D7200 was camera-tested; D750 was verified later (0.4.1).
- D5300/D3300 are marked needs-analysis (standard table/labels not found in the
  local samples); D3500 is marked missing-data (no complete firmware/module).

### [0.3.0] - 2026-11-15

#### Added
- `SUPPORT.md`: complete EXPEED 4 DSLR support matrix (D4S, D750, D810, D810A,
  D7200, D5300, D5500, D5600, D3300, D3400, D3500) with status, packaging and
  limitations.
- README "Recent changes" short changelog and the 11-model overview table.

#### Changed
- README supported-model section now links to `SUPPORT.md` and separates
  camera-tested, stock-checked, scanner-ready and needs-analysis models.
- Clarified that D4S/D810A/D5300/D5500/D5600/D3300/D3500 have no profile yet.

### [0.2.1] - 2026-11-13

#### Added
- Bilingual README (`README.md`, `README.en.md`) with the disclaimer first and
  a copy-paste D7200 reproduction block.
- `CONTRIBUTING.md` with the GPL-3.0 open-source declaration, DCO 1.1,
  profile checklist and legal rules.
- `LEGAL.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`.
- `docs/FAQ.md`.
- GitHub issue/PR templates and `.gitattributes`.

### [0.2.0] - 2026-11-13

#### Added
- D3400 C 1.13 profile (`profiles/d3400_hq64.json`) derived from the official
  update, SHA-256 `4310b873…2f37a`.
- D3400 combined "Movie frame size/quality" label patches (four labels).
- Scanner test case for D3400.
- Packaging-B warning for D3400 (header digest / K8 unknown).

#### Changed
- README supported-model matrix now marks D3400 as a real, stock-checked
  profile rather than a template.
- D3400 module patch changes 69 bytes (8 rate bytes + 61 label bytes).

#### Removed
- `profiles/d3400_template.json` (replaced by the real profile).

### [0.1.0] - 2026-11-13

#### Added
- Initial `E4_HQ_VID` repository.
- `nikon_movie_patch.py`: data-driven movie-rate + UTF-16 label patcher with
  stock checks and diff-scope verification.
- `scan_movie_modes.py`: read-only movie-table and label scanner with profile
  skeleton emission.
- Profiles for D7200 C 1.04, D750 1.15 and D810 1.14 (1080p60 HQ 64/60 Mbps,
  `1080 60p Hq`).
- Decrypt/repack toolchain under `tools/`.
- Tests for the patcher, profiles and scanner.
- Usage and add-model documentation.
