# Usage / 用法

[中文](#中文) · [English](#english)

## 中文

项目现在有两条主线，完整步骤见 [TUTORIAL.md](TUTORIAL.md)：

- **码率/菜单标签**：[BITRATE.md](BITRATE.md)；
- **时长表/卡容量**：[TIME_LIMITS.md](TIME_LIMITS.md)。

### 最小命令索引

```powershell
# 解密
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.bin --out D7200_0104.dec

# 码率（示例：D7200 60p+50p 64/60）
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

# 时长表（示例：D7200 全表 59:59）
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# 重封包
python tools\repack_firmware.py --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.bin `
  --keep-tags --out D7200_0104.patched.bin
```

### 注意

- 先 `--check`，再 `--out`；stock 不匹配就停下；
- 只改 profile 声明的范围，重封包后做 CRC 自校验 + 解密回读；
- 4 GB/`NCDT`/4K/1080i60 不在数据补丁范围；见
  [KNOWN_ISSUES.md](../KNOWN_ISSUES.md)。

## English

The project has two feature lines; the full walkthrough is
[TUTORIAL.en.md](TUTORIAL.en.md):

- **Bitrate/menu labels**: [BITRATE.en.md](BITRATE.en.md);
- **Time limits/card duration**: [TIME_LIMITS.en.md](TIME_LIMITS.en.md).

### Minimal command index

```powershell
# decrypt
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.bin --out D7200_0104.dec

# bitrate (example: D7200 60p+50p 64/60)
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

# time-limit table (example: D7200 all entries 59:59)
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# repack
python tools\repack_firmware.py --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.bin `
  --keep-tags --out D7200_0104.patched.bin
```

### Notes

- `--check` first, then `--out`; stop if stock does not match;
- only the ranges declared by the profile; after repacking run CRC
  self-verification and decrypt read-back;
- 4 GB/`NCDT`/4K/1080i60 are outside the data-patch scope; see
  [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md).
