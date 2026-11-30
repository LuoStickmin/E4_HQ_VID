# FAQ / 常见问题

[中文](#中文) · [English](#english)

## 中文

### 64 Mbps 是 64 MB/s 吗？
不是。64 Mbps = 8 MB/s。`rate_b` 更接近实际目标码率；`64/60` 实测约
61.2 Mbps（60 + 音频）。

### 为什么默认只改 HQ？
主仓库 profile 以“1080p60 HQ 64/60 + `Hq`”为主；D7200 的
`time_limits/profiles/d7200_hq64_50p.json` 把 50p 也加到 64/60。NQ 默认
不动；要 42M NQ 需要自定义 profile（把 `rate_b` 设 42）。

### 为什么菜单显示 `Hq` 而不是 `HQ`？
D7200 字体没有大写 `Q` 字形；小写 `q` 存在，所以用 `Hq`。

### 为什么标签不能直接写 `1920x1080; 60p HQ`？
UTF-16 池连续存放，替换必须同字符数；变长会让后面的标签整体错位。

### 59:59 为什么录不到？
时长表只改定时器；4 GB 单文件上限先到。64 Mbps 约 8:48，42M 约 13:25，
24M 约 23:29；≤9.4 Mbps 才可能接近 59:59。

### 为什么 4 GB 长文件相机不能放？
部分长文件写不出 `NCDT`，相机报“无法显示该文件”，电脑能放；这是目前唯一
被归为 bug 的相机侧问题。绕过：exFAT、缩短单段；见
[KNOWN_ISSUES.md](../KNOWN_ISSUES.md)。

### 640×424 为什么花屏/条纹？
模式表、编码器索引、buffer stride 是三套空间；表里有记录不等于编码器有该
模式。参见 FAILED_RESEARCHING 的 640×424 教训。

### D3400/D5600 为什么不能直接生成可刷镜像？
它们是 packaging B，32 字节头含 `SHA1(body || K8)`；K8 已恢复，可用
`repack_firmware.py --k8` 重算摘要，但相机接受度仍未验证。

### stock 校验失败怎么办？
说明模块版本/布局和 profile 不匹配；先看 `--check` 输出的实际值，不要强改。
需要重新扫描并写对应版本的 profile。

### 支持 D850/D5/Z 系列吗？
不支持。D850/D5/D500/D7500 是 EXPEED 5；Z 系列/Nikon 1 是不同平台/容器。

### 可以加 AVI/MP4 录制吗？
不行。没有 AVI/RIFF 写入器、MJPEG 通路和对应菜单；这是功能移植，不是补丁。

### 可以加 4K/1080i60 吗？
数据补丁不行。4K 需要传感器/ISP/编码器/带宽/散热全套；1080i60 需要隔行
编码器。E4 机型都没有 4K/60i 录像。

### 能改 hh:mm:ss 或每档最大时长提示吗？
需要改 LV UI 渲染/字段宽度，不是数据补丁；目前只能用
[time_limits/docs/MAX_DURATIONS.md](../time_limits/docs/MAX_DURATIONS.md)
或 CARD_TIMES 表。

### 怎么给自己的机型加 profile？
见 [ADD_MODEL.md](ADD_MODEL.md)；码率用 `scan_movie_modes.py`，时长用
`time_limits/scan_time_tables.py`。

## English

### Is 64 Mbps the same as 64 MB/s?
No. 64 Mbps = 8 MB/s. `rate_b` is closer to the effective target; `64/60`
measures about 61.2 Mbps (60 + audio).

### Why are only HQ rows changed by default?
The main profiles target 1080p60 HQ 64/60 + `Hq`; D7200
`time_limits/profiles/d7200_hq64_50p.json` also raises 50p to 64/60. NQ is
unchanged by default; a 42M NQ needs a custom profile (`rate_b` = 42).

### Why `Hq` instead of `HQ`?
The D7200 font lacks uppercase `Q`; lowercase `q` exists, so `Hq`.

### Why can't a label be longer, e.g. `1920x1080; 60p HQ`?
The UTF-16 pool is contiguous; replacements must keep the same character count,
otherwise every following label shifts.

### Why can't I record 59:59?
The time table only changes the timer; the 4 GB per-file cap arrives first.
64 Mbps ~8:48, 42M ~13:25, 24M ~23:29; only ≤9.4 Mbps can approach 59:59.

### Why can't the camera play a ~4 GB long file?
Some long files are written without `NCDT`; the camera reports "cannot display
this file" while a PC plays it. This is the only camera-side issue classified
as a bug. Workarounds: exFAT, shorter clips; see
[KNOWN_ISSUES.en.md](../KNOWN_ISSUES.en.md).

### Why does 640×424 look striped?
Mode table, encoder index and buffer stride are three different index spaces;
a table record does not prove the encoder has that mode. See the 640×424 lesson
in FAILED_RESEARCHING.

### Why can't D3400/D5600 produce a flashable image directly?
They are packaging B: the 32-byte header contains `SHA1(body || K8)`. K8 is
recovered and `repack_firmware.py --k8` can recompute the digest, but camera
acceptance is still unverified.

### What if the stock check fails?
The module version/layout does not match the profile. Inspect the actual values
printed by `--check`; never force it. Re-scan and write a matching profile.

### Do you support D850/D5/Z series?
No. D850/D5/D500/D7500 are EXPEED 5; Z series/Nikon 1 are different
platforms/containers.

### Can you add AVI/MP4 recording?
No. There is no AVI/RIFF writer, MJPEG path or menu; that is a feature port,
not a patch.

### Can you add 4K/1080i60?
Not with data patches. 4K needs sensor/ISP/encoder/bandwidth/thermal support;
1080i60 needs an interlaced encoder. No E4 body records 4K/60i.

### Can you add hh:mm:ss or a per-mode max-duration hint?
That requires LV UI renderer/field-width changes, not a data patch. Use the
tables in
[time_limits/docs/MAX_DURATIONS.md](../time_limits/docs/MAX_DURATIONS.md) or
CARD_TIMES for now.

### How do I add a profile for my model?
See [ADD_MODEL.md](ADD_MODEL.md); bitrate uses `scan_movie_modes.py`, time
limits use `time_limits/scan_time_tables.py`.
