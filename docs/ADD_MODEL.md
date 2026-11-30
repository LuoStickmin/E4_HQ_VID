# Adding a model / 新增机型

[中文](#中文) · [English](#english)

## 中文

### 1. 准备解密模块

用 `tools/decrypt_dslr2.py` 解密该机型的原厂完整镜像，得到
`*.dec.modules/<模块>.bin`。先确认模块大小/哈希和机型/版本一致。

### 2. 码率：扫描电影表

```powershell
python scan_movie_modes.py --module b1230_104.bin --model D7200
```

确认 22 项 × `0x1C` 表的基址、1080p60 HQ 表项、EN/ZH 标签偏移/长度。
可以 `--emit-profile profiles/<model>_hq64.json` 生成 profile 骨架，再手工核对
`expect` 值。

### 3. 时长表：扫描 30 项 ms 表

```powershell
python time_limits\scan_time_tables.py --module b1230_104.bin
```

找 30 项、值在 {600000, 1200000, 1799000, ...} 的连续 u32 表；确认表后哨兵，
复制 `time_limits/profiles/d7200_0104_time59.json`，填该机型的 `expected`。

### 4. 写 profile 的硬约束

- 码率：只改 `rate_a/rate_b`；1080p cap `70,780,800`，720p `47,187,200`，
  640×424 `27,787,904`；不要越 cap。
- 标签：UTF-16 同长度；先确认字体有字形（如 `Hq`）。
- 时长：30 项 u32 ms；只改表内，表外 0。
- 不新增菜单项/分辨率/编码；4K/1080i60/10-bit 不在范围。

### 5. 校验、补丁、重封包

```powershell
python nikon_movie_patch.py --module <module>.bin --config profiles\<model>_hq64.json --check
python nikon_movie_patch.py --module <module>.bin --config profiles\<model>_hq64.json --out <module>.hq64.bin
python tools\repack_firmware.py --key keys\key_all.json --firmware <stock>.bin `
  --replace-module <module>=<module>.hq64.bin --keep-tags --out <stock>.hq64.bin
```

再解密回读，确认差异只在声明范围；真机先短录 10–20 秒。

### 6. 扫描器不能决定的东西

- 编码器是否有该模式/分辨率（表里有记录不等于编码器支持）；
- 菜单描述符/枚举/持久化；
- 4 GB/NCDT/4K 等代码/硬件级问题；
- 哪个标签字形存在。

这些需要真机/进一步逆向，不能靠扫描器猜。

## English

### 1. Get a decrypted module

Use `tools/decrypt_dslr2.py` on the model's stock full image to get
`*.dec.modules/<module>.bin`. Confirm the module size/hash matches the
model/version first.

### 2. Bitrate: scan the movie table

```powershell
python scan_movie_modes.py --module b1230_104.bin --model D7200
```

Confirm the 22 × `0x1C` table base, the 1080p60 HQ entry and the EN/ZH label
offsets/lengths. `--emit-profile profiles/<model>_hq64.json` writes a skeleton;
review the `expect` values manually.

### 3. Time limits: scan the 30-entry ms table

```powershell
python time_limits\scan_time_tables.py --module b1230_104.bin
```

Find the contiguous 30-entry u32 table with values in
{600000, 1200000, 1799000, ...}; confirm the end marker; copy
`time_limits/profiles/d7200_0104_time59.json` and fill the model's `expected`.

### 4. Hard constraints for a profile

- Bitrate: only `rate_a/rate_b`; 1080p cap `70,780,800`, 720p `47,187,200`,
  640×424 `27,787,904`; never exceed the cap.
- Labels: same UTF-16 length; confirm the font has the glyph (e.g. `Hq`).
- Time limits: 30 u32 ms values; only the table, nothing outside.
- No new menu items/resolutions/codecs; 4K/1080i60/10-bit are out of scope.

### 5. Check, patch, repack

```powershell
python nikon_movie_patch.py --module <module>.bin --config profiles\<model>_hq64.json --check
python nikon_movie_patch.py --module <module>.bin --config profiles\<model>_hq64.json --out <module>.hq64.bin
python tools\repack_firmware.py --key keys\key_all.json --firmware <stock>.bin `
  --replace-module <module>=<module>.hq64.bin --keep-tags --out <stock>.hq64.bin
```

Decrypt the output again and confirm differences are only in the declared
ranges; record 10–20 seconds on hardware first.

### 6. What the scanner cannot decide

- Whether the encoder has that mode/resolution (a table record does not prove
  encoder support);
- menu descriptors/enums/persistence;
- code/hardware issues such as 4 GB/`NCDT`/4K;
- which label glyphs exist.

These need hardware testing or further reversing; do not guess.
