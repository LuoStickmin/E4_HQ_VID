# E4_HQ_VID

[中文](README.md) | [English](README.en.md) | [支持矩阵](SUPPORT.md) | [教程](docs/TUTORIAL.md) | [已知问题](KNOWN_ISSUES.md)

**快速入口：** [码率补丁](docs/BITRATE.md) · [时长/卡容量](docs/TIME_LIMITS.md) · [教程](docs/TUTORIAL.md) · [支持矩阵](SUPPORT.md)

> ## ⚠️ 免责声明
>
> - 本项目与尼康（Nikon）没有任何关联，未获尼康授权或背书；Nikon、EXPEED 等是
>   其各自权利人的商标。
> - 仓库**不包含**任何固件、解密模块、密钥或可刷写镜像。你需要自行合法取得固件和
>   `key_all.json`。
> - 修改、重封包、刷写固件可能导致相机变砖、失去保修、数据丢失，甚至违反当地法律。
>   **风险由使用者自行承担。** 刷机前保留原厂固件和可恢复方案。
> - 本项目用于自己拥有设备上的研究、互操作和格式分析，不意图规避版权保护或技术
>   保护措施。完整条款见 [LEGAL.md](LEGAL.md)。

## 项目现在做什么

`E4_HQ_VID` 面向 EXPEED 4 尼康单反，现在有两条主线，都是**数据驱动**的补丁：

1. **电影码率 / 菜单标签**：修改电影模式表的 `rate_a/rate_b`，在同长度 UTF-16
   菜单池里替换标签；支持 D7200/D750/D810/D810A/D4S/D5500/D5600/D3400 八个
   profile。
2. **电影时长表 / 卡容量**：D750 `0x2F2104`、D7200 `0x2DDD98` 的 30 项 u32
   毫秒表，可把单段定时器改成 59:59；提供 8/16/32/64 GB 卡时长表，并记录
   4 GB 单文件上限与 `NCDT` 回放 bug 的真实边界。

两条主线都遵循同一流程：**stock 校验 → 只改声明字段 → 重封包 CRC/加密 →
解密回读验证**。它们不修改相机代码，也不解决 4 GB/`NCDT` 这类代码级问题。

## 快速开始

需要：原厂固件（如 `D7200_0104.bin` / `D750_0115.bin`）、覆盖该固件的
`key_all.json`、Python 3.9+。

```powershell
# 1. 解密原厂镜像
python tools\decrypt_dslr2.py --key keys\key_all.json `
  --firmware D7200_0104.bin --out D7200_0104.dec

# 2A. 改码率（示例：D7200 60p+50p 64/60）
python nikon_movie_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --config time_limits\profiles\d7200_hq64_50p.json --check

# 2B. 改时长表（示例：D7200 全表 59:59）
python time_limits\time_limit_patch.py `
  --module D7200_0104.dec.modules\b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# 3. 重封包（替换对应模块）
python tools\repack_firmware.py --key keys\key_all.json `
  --firmware D7200_0104.bin `
  --replace-module b1230_104.bin=D7200_0104.dec.modules\b1230_104.bin `
  --keep-tags --out D7200_0104.patched.bin
```

完整的解密→选功能→补丁→重封包→回读→刷机后验证步骤，见
**[docs/TUTORIAL.md](docs/TUTORIAL.md)**。

## 主线一：码率 / 菜单标签

电影模式表是固定步长（典型 22 项 × `0x1C` 字节），profile 用 1-based
`entry` 指定行，只改 `rate_a/rate_b` 和同长度标签。

| 机型 | Profile | 状态 |
| --- | --- | --- |
| D7200 C 1.04 | `profiles/d7200_hq64.json` | ✅ 真机实测（60p 64/60 + `Hq`） |
| D750 1.15 | `profiles/d750_hq64.json` | ✅ 真机实测（60p 64/60 + `Hq`） |
| D810 1.14 | `profiles/d810_hq64.json` | 🟩 stock 校验 |
| D810A 1.03 | `profiles/d810a_hq64.json` | 🟩 stock 校验 |
| D4S 1.33 | `profiles/d4s_hq64.json` | 🟩 stock 校验 |
| D5500 1.02 | `profiles/d5500_hq64.json` | 🟩 stock 校验 |
| D5600 1.20 | `profiles/d5600_hq64.json` | 🟩 stock 校验（packaging B，K8 已恢复） |
| D3400 C 1.13 | `profiles/d3400_hq64.json` | 🟩 stock 校验（packaging B，K8 已恢复） |

- D7200 的 `time_limits/profiles/d7200_hq64_50p.json` 把 **60p 和 50p HQ**
  都改成 64/60；50p 镜像只做了容器级验证。
- 1080p 组的码率上限是 `70,780,800`；**720p 只有 `47,187,200`，640×424 只有
  `27,787,904`**，不能直接写 64M。
- 只改数据，不新增菜单项/分辨率/编码；4K、1080i60 录像、10-bit 都不在范围内。

详见 **[docs/BITRATE.md](docs/BITRATE.md)**。

## 主线二：时长表 / 卡容量

E4 电影时长表是 30 项 u32 毫秒值：

| 值 | 含义 |
| ---: | --- |
| `600000` | 10 min |
| `1200000` | 20 min |
| `1799000` | 29:59 |
| `3599000` | 59:59 |

| 机型 | 模块 | 表偏移 | Profile |
| --- | --- | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | `time_limits/profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | `time_limits/profiles/d7200_0104_time59.json` |

- 原厂单段上限与 8/16/32/64 GB 卡累计时长见
  **[time_limits/docs/CARD_TIMES.md](time_limits/docs/CARD_TIMES.md)**。
- **时长表只改定时器，不解除约 4 GB 单文件上限**（`0xFC000000`，4 GiB − 64 MiB），
  也不修复相机回放依赖的 `NCDT`。
- 59:59 在 64 Mbps 下看不到：4 GB 约 8:48 先到；42M 约 13:25；24M 约 23:29；
  ≤9.4 Mbps 才可能 59:59。
- 长文件缺少 `NCDT` 时，相机会报“无法显示该文件”；这是唯一被归为 **bug** 的
  相机侧问题，见 [KNOWN_ISSUES.md](KNOWN_ISSUES.md)。

详见 **[docs/TIME_LIMITS.md](docs/TIME_LIMITS.md)**。

## 支持矩阵

EXPEED 4 单反共 11 款；8 款有码率 profile，D750/D7200 真机实测，其余 stock
校验。时长表目前只映射了 D750/D7200。完整状态见 **[SUPPORT.md](SUPPORT.md)**。

> 只有 D7200 和 D750 由作者真机实测；其他机型不等于“可安全刷写”。

## 仓库结构

```text
E4_HQ_VID/
  README.md / README.en.md      # 总览（两条主线）
  SUPPORT.md                    # 支持矩阵（中英双语）
  KNOWN_ISSUES.md / .en.md      # Bug / Limitation / Compatibility
  docs/
    TUTORIAL.md / .en.md        # 单独教程
    BITRATE.md / .en.md         # 主线一
    TIME_LIMITS.md / .en.md     # 主线二
    USAGE.md / FAQ.md / ADD_MODEL.md
  profiles/                     # 码率 profile
  time_limits/                  # 时长表工具、profile、卡容量/分析
  tools/                        # 解密、重封包
  nikon_movie_patch.py / scan_movie_modes.py
  tests/
```

## 安全与边界

- 只改数据表/同长度字符串；不新增菜单项，不改编码器模式。
- 每次先 `--check` 核对 stock，重封包后做 CRC 自校验 + 解密回读。
- 真机先短录 10–20 秒，再长录；保留原厂镜像和回退方案。
- 4 GB、`NCDT`、4K、1080i60、10-bit 等代码/硬件级问题不在数据补丁范围内。

## 贡献 / 安全 / 许可

贡献前读 [CONTRIBUTING.md](CONTRIBUTING.md)；漏洞/密钥问题按
[SECURITY.md](SECURITY.md) 私下报告；代码 GPL-3.0，见 [LICENSE](LICENSE)。
第三方来源与商标声明见 [NOTICE.md](NOTICE.md)。

## 致谢

- [WonderLantern/nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool)
  的解密/重封包工具链（GPL-3.0）；
- 提供各机型模块与测试反馈的贡献者；
- 所有遵守法律、只在自有设备上做研究的人。
