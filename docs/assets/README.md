# docs/assets — README 与发布素材

README 里引用的图都在这里。**v0.1.0 版是设计参考稿渲染（假数据、已脱敏）；v0.2.0 起改用真机截图**，文件名不变，README 引用不用改。v0.3.0 起新增的媒体图、v0.4.0 起新增的文本视图图同样是真机截图。

## 规范

| 类型 | 尺寸 | 体积 | 格式 |
|---|---|---|---|
| 头图 `hero.png` | 1600×640（2.5:1） | ≤ 300 KB | PNG |
| 功能截图 | 1600×1000（16:10） | ≤ 500 KB | PNG |
| 架构图 `architecture.png` | 1600×900 | ≤ 500 KB | PNG |
| 演示 GIF `demo-flow.gif` | 1280×800 | ≤ 5 MB，10–15 s | GIF（10 fps） |

## 文件清单（当前 30 张图 + 1 个 GIF + 本说明）

- 头图与流程：`hero.png`、`demo-flow.gif`
- 架构：`architecture.png`
- 文本面板：`panel-main.png`、`panel-composer.png`、`panel-confirm.png`、`panel-dark.png`
- Office / PDF：`office-preview.png`、`office-select.png`、`office-select-dark.png`、`office-loading.png`、`office-error.png`、`office-dark.png`、`office-nolayer.png`
- 表格：`xlsx-preview.png`、`xlsx-preview-dark.png`、`xlsx-frozen.png`、`xlsx-truncated.png`
- 图片与错误态：`image-preview.png`、`image-encrypted.png`、`image-tiff.png`
- 媒体（v0.3.0）：`media-video.png`、`media-audio.png`、`media-loading.png`、`media-error.png`
- 文本视图（v0.4.0）：`text-view.png`、`text-view-fallback.png`、`text-view-truncated.png`
- 多文件 / 持久化 / 外部修改：`tabs-multifile.png`、`persist-restore.png`、`external-update.png`

**引用口径（2026-12-04）**：素材 **30 张图 + 1 个 GIF 全部被引用**——README 引 29 张图 + GIF，`docs/architecture.md` 引 `architecture.png`；README 另链本说明。全仓 md 坏链 0、missing 0。

## 版本与换图历史

| 版本 | 变化 |
|---|---|
| v0.1.0 | 设计参考稿渲染（假数据），22 张 |
| v0.2.0 | 20 张真机截图（隔离实例 + headed Edge CDP）+ 新增 `tabs-multifile`、`persist-restore`、`external-update` 与 GIF 重录；共 22 张图 + GIF |
| v0.3.0 | 新增媒体 4 张 + `image-tiff`（真机，隔离实例） |
| v0.4.0 | 新增 `text-view`、`text-view-fallback`、`text-view-truncated` 三张真机图（终版构建 `104,071 B / 146,392 B`，证据 `D:\dsh-lab\ui\v040-final2\`），替换同阶段设计稿；当前共 30 张图 + GIF |

## 这些图怎么来的

- **v0.1.0 设计稿**：原型 HTML 在 Edge 无头 2 倍渲染，裁到面板范围再缩到目标尺寸。
- **v0.2.0 起真机图**：隔离实例里 headed Edge + CDP，按 `.dsh-fr-panel` 的 rect 裁剪，再补边到 16:10、1600×1000；v0.4.0 文本视图三张沿用同一流程，在终版构建上拍。
- **架构图**：`design/architecture.html` 无头渲染 2 倍后裁 `(0,0)-(3200,1800)` → 1600×900。
- **GIF**：关键帧用 ffmpeg 合成，`fps=10` + `palettegen(max_colors=192)`，时长 10–15 s、≤5 MB。

## 替换约定

1. 真机截图保持同名、同尺寸、同体积上限，直接覆盖；
2. 截图只用演示工作区的假数据，别把本机路径、用户名、真实业务信息截进去；
3. 替换后跑一次引用检查（README 里 `docs/assets/xxx.png` 全部存在、无 missing）；
4. 深色图用 CDP 模拟 `prefers-color-scheme: dark`，不改系统主题。
