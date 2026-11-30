# 主线二：电影时长表与卡容量

[English](TIME_LIMITS.en.md) · [返回 README](../README.md) · [教程](TUTORIAL.md) · [支持矩阵](../SUPPORT.md)

## 做什么

修改 E4 电影时长表（30 项 u32 毫秒值），把单段定时器改成 20:00/29:59/59:59；
并提供原厂单段上限、8/16/32/64 GB 卡累计时长、4 GB 上限和 `NCDT` 回放的
真实边界。

**它只改定时器，不改 4 GB 单文件上限，也不修复 `NCDT` 回放。**

## 表与值

| 值 | 含义 |
| ---: | --- |
| `600000` | 10 min |
| `1200000` | 20 min |
| `1799000` | 29:59 |
| `3599000` | 59:59 |

| 机型 | 模块 | 表偏移 | 项数 | Profile |
| --- | --- | ---: | ---: | --- |
| D750 1.15 | `b1010_115a.bin` | `0x2F2104` | 30 | `time_limits/profiles/d750_0115_time59.json` |
| D7200 1.04 | `b1230_104.bin` | `0x2DDD98` | 30 | `time_limits/profiles/d7200_0104_time59.json` |

表后哨兵：D750 `0x2F217C = 58348 (0xE3EC)`；D7200 `0x2DDE10 = 58347 (0xE3EB)`。

## 用法

```powershell
# 只检查 stock
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json --check

# 写 59:59 补丁模块
python time_limits\time_limit_patch.py --module b1230_104.bin `
  --profile time_limits\profiles\d7200_0104_time59.json `
  --out b1230_104.time59.bin --json report.json
```

补丁只改 30 个 u32，实际变化 90 字节，表外 0。重封包与回读见
[TUTORIAL.md](TUTORIAL.md)。

## 真正限制你的东西

### 4 GB 单文件上限

- 实测封口约 `0xFC000000 = 4,227,858,432 B`（4 GiB − 64 MiB），exFAT 卡也一样；
- 64 Mbps 约 8:48、42 Mbps 约 13:25、24 Mbps 约 23:29、≤9.4 Mbps 才可能 59:59；
- 这是固件/文件写入层面的限制，不是时长表能解决的。

### `NCDT` 回放 bug

- 4 GB 长文件在部分模式下写不出 `NCDT`，相机报“无法显示该文件”，电脑能放；
- 目前唯一被归类为 **bug** 的相机侧问题；
- 绕过：exFAT、缩短单段（50p 64M 约 8:48/26k 帧）、备份卡并 `chkdsk`；
- 根因（`NCDT` 写入/容量）未修，见 [KNOWN_ISSUES.md](../KNOWN_ISSUES.md)。

## 卡容量与单段上限

- 原厂单段上限 + 8/16/32/64 GB 卡累计时长：
  [time_limits/docs/CARD_TIMES.md](../time_limits/docs/CARD_TIMES.md)；
- 4 GB/59:59 的单段表：
  [time_limits/docs/MAX_DURATIONS.md](../time_limits/docs/MAX_DURATIONS.md)；
- D750/D7200 的机型细节：
  [D750.md](../time_limits/docs/D750.md)、[D7200.md](../time_limits/docs/D7200.md)；
- 4740/4741 的 `NCDT` 分析：
  [ANALYSIS_4740_4741.md](../time_limits/docs/ANALYSIS_4740_4741.md)。

## 边界

- 时长表只改定时器；4 GB、`NCDT`、>4 GB 文件、自动分页都不在范围内；
- 59:59 只在低码率/低帧率下才有意义；
- 表项与模式的对应按 D750/D7200 规格推断，未逐档真机验证；
- 只改数据，不改录像服务代码。

## 状态

| 机型 | 时长表 | 状态 |
| --- | --- | --- |
| D750 1.15 | ✅ 已映射 | 90 字节补丁，容器级验证 |
| D7200 1.04 | ✅ 已映射 | 90 字节补丁，容器级验证 |
| 其他 E4 | 🟨 需扫描 | 用 `scan_time_tables.py` 在各自模块上找 30 项表 |
