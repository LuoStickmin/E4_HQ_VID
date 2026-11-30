# E4 movie time limits / E4 电影时长表

[中文](#中文) · [English](#english)

## 中文

`time_limits/` 是 E4 电影时长表的**只读扫描 + 数据补丁**工具。表项是
little-endian u32 毫秒值：`600000`=10 min、`1200000`=20 min、`1799000`=29:59、
`3599000`=59:59。

完整说明见 [docs/TIME_LIMITS.md](../docs/TIME_LIMITS.md)；教程见
[docs/TUTORIAL.md](../docs/TUTORIAL.md)。

### 支持的机型

| 机型 | 模块 | 表偏移 | Profile |
| --- | --- | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | `profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | `profiles/d7200_0104_time59.json` |

### 用法

```powershell
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out b1230_104.time59.bin --json report.json
```

补丁只改 30 个 u32（90 字节），表外 0。重封包/回读见
[docs/TUTORIAL.md](../docs/TUTORIAL.md)。

### 边界

- 时长表**不解除约 4 GB 单文件上限**（`0xFC000000`，4 GiB − 64 MiB），也不修
  相机回放依赖的 `NCDT`；
- 64 Mbps 约 8:48 先撞 4 GB，59:59 看不到；42M ~13:25、24M ~23:29；
- 卡容量/单段表：[docs/CARD_TIMES.md](docs/CARD_TIMES.md)、
  [docs/MAX_DURATIONS.md](docs/MAX_DURATIONS.md)；
- bug/限制/兼容性：[KNOWN_ISSUES.md](../KNOWN_ISSUES.md)。

### D7200 50p 64M

`profiles/d7200_hq64_50p.json` 是**码率** profile（不是时长表），把 60p/50p
HQ 都改成 64/60；用 `nikon_movie_patch.py` 应用。50p 仅容器级验证。

## English

`time_limits/` is a **read-only scanner + data patcher** for the E4 movie
time-limit table (little-endian u32 milliseconds: `600000`=10 min,
`1200000`=20 min, `1799000`=29:59, `3599000`=59:59).

Full guide: [docs/TIME_LIMITS.en.md](../docs/TIME_LIMITS.en.md); tutorial:
[docs/TUTORIAL.en.md](../docs/TUTORIAL.en.md).

### Supported models

| Model | Module | Table offset | Profile |
| --- | --- | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | `profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | `profiles/d7200_0104_time59.json` |

### Usage

```powershell
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out b1230_104.time59.bin --json report.json
```

The patch changes 30 u32 values (90 bytes) and nothing outside the table.
Repack/read-back: [docs/TUTORIAL.en.md](../docs/TUTORIAL.en.md).

### Boundaries

- The table does **not** lift the ~4 GB cap (`0xFC000000`, 4 GiB − 64 MiB) or
  fix `NCDT` playback;
- 64 Mbps hits 4 GB at ~8:48, so 59:59 is not observable; 42M ~13:25, 24M
  ~23:29;
- card/per-clip tables: [docs/CARD_TIMES.md](docs/CARD_TIMES.md),
  [docs/MAX_DURATIONS.md](docs/MAX_DURATIONS.md);
- bugs/limits/compatibility: [KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md).

### D7200 50p 64M

`profiles/d7200_hq64_50p.json` is a **bitrate** profile (not the time table):
it raises 60p/50p HQ to 64/60; apply it with `nikon_movie_patch.py`. 50p is
container-verified only.
