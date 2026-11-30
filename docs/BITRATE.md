# 主线一：电影码率与菜单标签

[English](BITRATE.en.md) · [返回 README](../README.md) · [教程](TUTORIAL.md) · [支持矩阵](../SUPPORT.md)

## 做什么

修改 E4 电影模式表的 `rate_a/rate_b`，并在同长度 UTF-16 菜单池里替换标签。
不改分辨率、时基、flag、编码器模式，也不新增菜单项。

## 表结构

典型 22 项 × `0x1C` 字节：

| 偏移 | 字段 |
| --- | --- |
| `0x00` | 宽高（`height × 65536 + width`） |
| `0x04` | 时基分子 |
| `0x08` | 时基分母 |
| `0x0C` | 帧率字段 |
| `0x10` | `rate_a` |
| `0x14` | `rate_b` |
| `0x18` | flag |

profile 用 1-based `entry` 指定表项。实测 `rate_b` 更接近实际目标码率：
`64/60` 录出约 61.2 Mbps（60 + 音频），stock `42/35` 约 37 Mbps（35 + 音频）。
所以“42M 普通品质”通常把 `rate_b` 设为 42；`rate_a` 是不低于它的上限。

## 支持的机型

| 机型 | Profile | 状态 |
| --- | --- | --- |
| D7200 C 1.04 | `profiles/d7200_hq64.json`（60p） | ✅ 真机实测 |
| D7200 C 1.04 | `time_limits/profiles/d7200_hq64_50p.json`（60p+50p） | 🟨 容器级验证，50p 未上机 |
| D750 1.15 | `profiles/d750_hq64.json`（60p + `Hq`） | ✅ 真机实测 |
| D810 1.14 | `profiles/d810_hq64.json` | 🟩 stock 校验 |
| D810A 1.03 | `profiles/d810a_hq64.json` | 🟩 stock 校验 |
| D4S 1.33 | `profiles/d4s_hq64.json` | 🟩 stock 校验 |
| D5500 1.02 | `profiles/d5500_hq64.json` | 🟩 stock 校验 |
| D5600 1.20 | `profiles/d5600_hq64.json` | 🟩 stock 校验（packaging B） |
| D3400 C 1.13 | `profiles/d3400_hq64.json` | 🟩 stock 校验（packaging B） |

D5300/D3300 有本地样本但标准表/标签未自动识别；D3500 缺数据。

## 用法

```powershell
# 只检查 stock
python nikon_movie_patch.py --module b1230_104.bin `
  --config profiles\d7200_hq64.json --check

# 写补丁模块
python nikon_movie_patch.py --module b1230_104.bin `
  --config profiles\d7200_hq64.json `
  --out b1230_104.hq64.bin --json report.json
```

重封包与回读见 [TUTORIAL.md](TUTORIAL.md)。

## 边界

- **1080p 组 cap = `70,780,800`**；64M 在其内。
- **720p cap = `47,187,200`**；不能写 64M，最多约 42–45M。
- **640×424 cap = `27,787,904`**；不要拿它做 64M。
- 只改 `rate_a/rate_b` 和同长度标签；菜单项数量、枚举、持久化都没动。
- 不支持 4K、1080i60 录像、10-bit、4:2:2；这些需要编码器/采集/buffer
  三套索引，不是数据补丁。
- 菜单字体缺字形时用 `Hq`（小写 q），不要用大写 `Q`。

## 验证

- `--check` 必须通过 stock 校验；
- 补丁后差异只落在声明的 rate/label 范围；
- 重封包自校验 + 解密回读；
- 真机先短录，确认码率/回放/标签。

已知问题与 workaround：[KNOWN_ISSUES.md](../KNOWN_ISSUES.md)。
