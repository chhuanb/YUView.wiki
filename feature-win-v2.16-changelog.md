# `feature/win-v2.16` 相对官方 `v2.16` 的改动

以官方 `v2.16`（`b666a90f`）为基线，对比分支 `feature/win-v2.16` 的 `2d112c38`。该分支有 **40 个额外提交，涉及 61 个文件**。同一功能的实现和后续调整合并呈现。[完整差异](https://github.com/IENT/YUView/compare/v2.16...chhuanb:YUView:feature/win-v2.16)

## 新功能

| 功能 | 相对官方 2.16 的变化 | 提交号与链接 |
|---|---|---|
| **多文件对比** | Comparison 和 Side by Side 均支持 2–4 个文件。2 个左右排列，3 个左中右排列，4 个按 2×2 排列。长文件名按各窗格宽度换行。 | [`9aebebd5`](https://github.com/chhuanb/YUView/commit/9aebebd5) · [`84b77bc3`](https://github.com/chhuanb/YUView/commit/84b77bc3) · [`e51311bd`](https://github.com/chhuanb/YUView/commit/e51311bd) |
| **独立缩放、拖动和帧号** | 两种对比模式下，按住 Ctrl 可独立缩放或右键拖动当前窗格，松开后恢复同步。每个窗格可单独锁定帧号。 | [`dec2bc8c`](https://github.com/chhuanb/YUView/commit/dec2bc8c) · [`7a80581b`](https://github.com/chhuanb/YUView/commit/7a80581b) · [`47146a92`](https://github.com/chhuanb/YUView/commit/47146a92) · [`49a7f4ef`](https://github.com/chhuanb/YUView/commit/49a7f4ef) |
| **细粒度缩放** | 按住 Shift 使用 0.1× 步进，松开后使用原有的倍增／减半缩放。 | [`2f292b48`](https://github.com/chhuanb/YUView/commit/2f292b48) · [`e4c72191`](https://github.com/chhuanb/YUView/commit/e4c72191) |
| **批量修改文件属性** | 多选同类型文件后，可一起修改宽度、高度和颜色分量等兼容属性。 | [`2395b3b4`](https://github.com/chhuanb/YUView/commit/2395b3b4) |
| **YUV 分量展开** | 支持纵向排列 Y、U、V，分别查看三个分量。 | [`e9fee360`](https://github.com/chhuanb/YUView/commit/e9fee360) |
| **图像居中** | 在视图菜单新增 `Center Image`，可将平移后的图像重新居中。 | [`035d0826`](https://github.com/chhuanb/YUView/commit/035d0826) |
| **旋转与镜像** | RAW、图片和压缩视频支持旋转 90°、180° 或 270°，以及水平和垂直镜像。 | [`001db633`](https://github.com/chhuanb/YUView/commit/001db633) |
| **按文件名识别 YUV 色彩范围** | RAW YUV 或压缩 YUV 视频的文件名包含 `FullRange` 时，自动选择 `BT.709 Full Range`，匹配不区分大小写。没有该标记时沿用默认 `BT.709 Limited Range`，代码没有为 `LimitedRange` 定义单独的匹配规则。 | [`c00bc0c3`](https://github.com/chhuanb/YUView/commit/c00bc0c3) |
| **按文件名识别半平面 YUV** | `nv12`、`yuv_sp420`、`sp420_uv` 识别为 8-bit YUV 4:2:0 半平面 UV 交错。`nv21`、`yvu_sp420`、`sp420_vu` 识别为 VU 交错。匹配不区分大小写，候选格式还需与帧尺寸和文件大小兼容。 | [`83946f52`](https://github.com/chhuanb/YUView/commit/83946f52) |
| **播放列表保存新增参数** | `.yuvplaylist` 保存并恢复 YUV 色彩转换 `colorConversion`，包括矩阵和范围，以及 RAW、图片和压缩视频的旋转角度 `frameRotation`、水平镜像 `mirrorHorizontal`、垂直镜像 `mirrorVertical`。 | [`4c8f1166`](https://github.com/chhuanb/YUView/commit/4c8f1166) · [`001db633`](https://github.com/chhuanb/YUView/commit/001db633) |

## 缺陷修复

| 范围 | 相对官方 2.16 的变化 | 提交号与链接 |
|---|---|---|
| **压缩视频打开与关闭** | 修复打开 MP4 或裸码流时过早刷新统计面板导致的崩溃。关闭压缩视频时释放 FFmpeg 输入资源。 | [`b4b72d26`](https://github.com/chhuanb/YUView/commit/b4b72d26) · [`8897ed07`](https://github.com/chhuanb/YUView/commit/8897ed07) |
| **FFmpeg 解码画面** | 按各平面的实际尺寸和样本位深复制 Y/U/V，修正 4:2:2 色度采样轴，并更新 v210 帧尺寸测试。 | [`edb94418`](https://github.com/chhuanb/YUView/commit/edb94418) · [`06b160a9`](https://github.com/chhuanb/YUView/commit/06b160a9) · [`9b5e7e43`](https://github.com/chhuanb/YUView/commit/9b5e7e43) |
| **解码器与播放控制** | 按当前解码器能力填充 Display Signal。裸码流缺少有效帧率时默认 24 fps，恢复播放列表时保留 29.97 等小数帧率。 | [`f7042838`](https://github.com/chhuanb/YUView/commit/f7042838) · [`77de82b0`](https://github.com/chhuanb/YUView/commit/77de82b0) |
| **裸码流读取** | 处理 Annex B 文件打开失败和缓冲区读取边界。libde265 无法初始化时，可回退到 FFmpeg。 | [`81600281`](https://github.com/chhuanb/YUView/commit/81600281) · [`9fdd139a`](https://github.com/chhuanb/YUView/commit/9fdd139a) |
| **中文路径** | 修复原始 YUV、RAW、裸 RGB/RGBA、裸码流分析、容器视频辅助读取、TGA、CSV 和 VTMBMS 的路径转换，以及播放列表媒体路径保存与恢复。 | [`c143b0c8`](https://github.com/chhuanb/YUView/commit/c143b0c8) · [`3776a67c`](https://github.com/chhuanb/YUView/commit/3776a67c) · [`2d112c38`](https://github.com/chhuanb/YUView/commit/2d112c38) |
| **VTMBMS 解析与绘制** | 兼容旧版头部、无末尾换行的记录和宽值域，修复索引刷新及切换统计项后画布不更新的问题。 | [`34ef0d22`](https://github.com/chhuanb/YUView/commit/34ef0d22) · [`e0adf15b`](https://github.com/chhuanb/YUView/commit/e0adf15b) · [`15a93457`](https://github.com/chhuanb/YUView/commit/15a93457) |
| **RAW 播放列表恢复** | 加载播放列表属性后，重新计算 RAW 文件的帧数。 | [`d9cde26d`](https://github.com/chhuanb/YUView/commit/d9cde26d) |
| **单色 Difference** | 比较两个 YUV 4:0:0 文件时跳过不存在的色度平面。 | [`c1f6b1ac`](https://github.com/chhuanb/YUView/commit/c1f6b1ac) |
| **播放列表交互** | 提高选中项对比度，允许将外部文件拖到现有列表项上方导入。 | [`cfc548b8`](https://github.com/chhuanb/YUView/commit/cfc548b8) · [`bf49913a`](https://github.com/chhuanb/YUView/commit/bf49913a) |

## Windows 配置、打包与 CI

| 范围 | 相对官方 2.16 的变化 | 提交号与链接 |
|---|---|---|
| **DLL 打包与自动加载** | Windows 随包分发经校验的 FFmpeg 7.1。FFmpeg 和解码器默认从当前程序目录查找，也可切换到自定义模式。自动找到的路径不写入注册表。 | [`df8b4484`](https://github.com/chhuanb/YUView/commit/df8b4484) · [`0cd7400b`](https://github.com/chhuanb/YUView/commit/0cd7400b) |
| **版本配置隔离** | Windows 2.16 使用独立的注册表项。首次运行迁移主题、鼠标和播放等通用偏好，DLL 路径、最近文件和窗口布局各自保存。 | [`0cd7400b`](https://github.com/chhuanb/YUView/commit/0cd7400b) |
| **MSI 原地升级** | MSI 和引导安装程序使用构建版本号，修复升级后 Windows 应用列表出现多个 YUView 条目的问题。 | [`2f854959`](https://github.com/chhuanb/YUView/commit/2f854959) |
| **CI 平台与测试素材** | 支持按分支或手动选择构建平台。fork 缺少私有解码测试素材时，跳过依赖这些素材的测试组。 | [`5b60497f`](https://github.com/chhuanb/YUView/commit/5b60497f) · [`d36b9fd6`](https://github.com/chhuanb/YUView/commit/d36b9fd6) |
| **回归测试** | 覆盖随包 FFmpeg 自动加载、MP4 首帧字节、中文路径、VTMBMS 和 v210 帧尺寸。 | [`df8b4484`](https://github.com/chhuanb/YUView/commit/df8b4484) · [`edb94418`](https://github.com/chhuanb/YUView/commit/edb94418) · [`0cd7400b`](https://github.com/chhuanb/YUView/commit/0cd7400b) · [`2d112c38`](https://github.com/chhuanb/YUView/commit/2d112c38) · [`34ef0d22`](https://github.com/chhuanb/YUView/commit/34ef0d22) · [`e0adf15b`](https://github.com/chhuanb/YUView/commit/e0adf15b) · [`9b5e7e43`](https://github.com/chhuanb/YUView/commit/9b5e7e43) |

## 构建状态

`2d112c38` 对应的 Windows 构建 #57 已通过，x64 和 ARM64 MSI 均已产出。[构建记录与下载](https://github.com/chhuanb/YUView/actions/runs/48458191372)
