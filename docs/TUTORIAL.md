# 教程：从原厂固件到刷机验证

[English](TUTORIAL.en.md) · [返回 README](../README.md) · [码率](BITRATE.md) · [时长](TIME_LIMITS.md)

本教程覆盖两条主线：**码率/菜单标签** 和 **时长表/卡容量**。所有改动都是
数据补丁，不改相机代码；4 GB、`NCDT`、4K、1080i60、10-bit 不在范围内。

> ⚠️ 刷机有风险。先读 [LEGAL.md](../LEGAL.md)；保留原厂镜像和回退方案；
> 只在你拥有的设备上操作。

## 0. 先确认目标

| 你想要 | 用哪条线 |
| --- | --- |
| 1080p60 HQ 64/60、NQ 42、菜单 `Hq` | 码率 |
| 单段定时器 20:00/29:59/59:59 | 时长表 |
| 突破 4 GB、修 `NCDT` 回放、4K/1080i60 | ❌ 不支持（代码/硬件级） |

先读 [KNOWN_ISSUES.md](../KNOWN_ISSUES.md)，尤其是“只有 `NCDT` 回放算 bug”的口径。

## 1. 准备

- 原厂完整镜像：`D7200_0104.bin` 或 `D750_0115.bin`；
- 覆盖该固件的 `key_all.json`，放在 `keys/key_all.json`；
- Python 3.9+、`pip install -r requirements.txt`；
- 一张相机可识别的 SD 卡，电量充足。

## 2. 解密原厂镜像

```powershell
python tools\decrypt_dslr2.py `
  --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --out D7200_0104.dec
```

会得到 `D7200_0104.dec.modules\b1230_104.bin`（D750 是
`b1010_115a.bin`）。先确认模块 SHA-256 和已知 stock 值一致，再往下做。

## 3A. 码率 / 菜单标签

以 D7200 为例（60p+50p 都到 64/60，并加 `Hq`）：

```powershell
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json `
  --out D7200_0104.dec.modules\b1230_104.hq64_50p.bin
```

D750 60p 用 `profiles/d750_hq64.json`。只改能通过 `--check` 的 stock 表项；
**不要**把 720p/640×424 写到 64M（cap 只有 47.19M/27.79M）。

## 3B. 时长表

以 D7200 为例（30 项全 59:59）：

```powershell
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out D7200_0104.dec.modules\b1230_104.time59.bin
```

D750 用 `d750_0115_time59.json`。只改 90 字节，表外 0。

> 时长表只改定时器；64 Mbps 下 4 GB 约 8:48 先到，59:59 看不到。
> 卡容量/单段上限见 [CARD_TIMES.md](../time_limits/docs/CARD_TIMES.md)。

## 4. 重封包

```powershell
python tools\repack_firmware.py `
  --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.hq64_50p.bin `
  --keep-tags --out D7200_0104.hq64_50p.bin
```

如果同时改了码率和时长，先把两个补丁依次打到同一个模块（先码率，再时长），
再替换、重封包。工具会重建目录/模块 CRC/包 CRC、重新加密并自校验。

## 5. 回读验证

```powershell
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.hq64_50p.bin `
  --out D7200_0104.check.dec
```

对比 `check.dec.modules\b1230_104.bin` 与补丁模块的 SHA-256；确认：
- 差异只落在声明的码率/标签/时长表范围；
- 时长表 30 项是目标值；
- 标签仍是同长度（或按 profile 替换）。

## 6. 刷机与测试

1. 把 `D7200_0104.*.bin` 复制到卡根目录（不要放子文件夹）；
2. 相机 SETUP MENU → Firmware version → Update；
3. 完成后先短录 10–20 秒，确认码率/回放/菜单；
4. 再做长录：64M 约 8:48、42M 约 13:25、24M 约 23:29 会撞 4 GB；
5. 长文件若相机报“无法显示该文件”，见 `NCDT` 说明，必要时用 exFAT/缩短单段。

## 7. 回退

保留原厂 `D7200_0104.bin`；用同样的更新流程刷回原厂镜像即可。不要刷错机型
（D750 与 D7200 镜像不通用）。

## 8. 常见问题

- 码率、菜单标签、支持矩阵：[BITRATE.md](BITRATE.md)；
- 时长、卡容量、4 GB/`NCDT`：[TIME_LIMITS.md](TIME_LIMITS.md)；
- Bug/限制/兼容性：[KNOWN_ISSUES.md](../KNOWN_ISSUES.md)；
- 新增机型：[ADD_MODEL.md](ADD_MODEL.md)。
