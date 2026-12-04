# dsh-file-review

在 DeepSeek Harness 的 Web GUI 里**预览 AI 产出的文件、选中就直接改、就加批注，批注一键发回给 AI** —— 把「看一遍 → 指出来 → AI 改」变成一次闭环，而不是反复重做。

<p align="center">
  <img src="docs/assets/hero.png" alt="看得到，改得动 —— 批注直接发给 AI" width="880">
</p>

<p>
  <a href="https://github.com/Jasper-bot17/dsh-file-review/releases/latest"><img src="https://img.shields.io/github/v/release/Jasper-bot17/dsh-file-review" alt="release"></a>
  <a href="https://github.com/Jasper-bot17/dsh-file-review/actions/workflows/ci.yml"><img src="https://github.com/Jasper-bot17/dsh-file-review/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Jasper-bot17/dsh-file-review" alt="license"></a>
</p>

> 当前版本 **v0.4.0（2026-12-04）**：新增可选「**文本视图**」——docx / pptx 页图旁切到 Markdown 文本读，行号区间批注回传 AI；`.xls` / `.epub` 只有文本视图；PDF 不提供（中文断行会让行号批注误导 AI）。需要本机装 MarkItDown，不装不影响其余功能，详见下方「文本视图」与 [docs/install.md#markitdown](docs/install.md#markitdown)。
>
> v0.3.0（2026-11-28）：修掉「页图放大就糊」和「音视频打不开」——页图 DPI 120 → 240，新增视频/音频预览（HTTP Range 流式、可拖动进度条、按时间码批注），补 `avif`/`ico` 和 `tiff`/`heic` 的明确提示。支持状态见下方「支持格式」矩阵。
>
> 上一版 v0.2.0（2026-11-27）：批注持久化、多文件标签（≤8）、快捷键、外部修改提示。

## 为什么做

AI 写完一个文件，人打开总会发现细节问题；用聊天一句句描述回去，既费 token，又容易改出新问题。

这个插件把「预览 → 直接改 / 批注 → 发回 AI」放进同一个面板：批注自带**文件路径、版本、位置（行号 / 页码 / 单元格）、原文摘录和你的意见**，AI 收到的是可执行的结构化反馈，不是「第 4 段再改改」。

## 功能

**预览与编辑**

- 文本类：`.md` `.txt` `.csv` `.json` `.yaml` 与常见代码文件（`.py` `.js` `.ts` `.html` `.css` 等）直接预览、编辑、保存；写回前自动生成 `.bak`，并发修改返回冲突而不是覆盖。
- Office：`docx` `pptx` 本地转页图 + **透明文字层**，可像文本一样选中原文加批注；无文字层（扫描件等）时提示只能用整页批注。
- PDF：按页渲染 + 文字层，支持选中批注。
- 表格 `xlsx`：**DOM 表格**渲染（行号列标、网格线、列宽、合并单元格、文字原生可选），批注落到单元格或区域；支持冻结窗格；大表默认渲染 1,000 行并明确提示截断，可确认后加载全部（上限 20,000 行 / 30 万格）。
- 图片：`png` `jpg` `gif` `webp` `bmp` 只读预览 + 整图批注。
- 错误态：加密 / 超大 / 转换超时 / 坏 XML 统一错误卡（一句人话 + 技术细节折叠 + 重试），已有批注不丢。

**批注与回传**

- 选中文本按行号区间批注；Office / PDF 按页 + 文字层选区；表格按单元格 / 区域；图片按整图。
- 「发给 AI」把批注格式化为结构化消息（文件路径 + 版本 + `L<起>-<止>` / 页码 / 单元格 + 原文摘录 + 意见），先确认再发送。
- 支持导出批注为 Markdown（`.annotations.md`）。

**v0.2.0 新增**

- **批注持久化**：批注改动自动保存到当前会话工作区 `.dsh-file-review/`；重开面板或刷新页面后自动还原，文件被外部改动时给出 stale 标记而不是错位锚号。
- **多文件标签**：一次最多打开 8 个文件，标签切换、关闭。
- **快捷键**：`Ctrl/Cmd + S` 保存、`Ctrl/Cmd + Enter` 发送批注、`Esc` 关闭面板 / 取消。
- **外部修改提示**：文件被 AI 或编辑器改动后面板提示「内容已更新」，可一键刷新；有未保存编辑时先提示冲突。

**v0.3.0 新增**

- 预览画质：页图渲染 DPI 120 → **240**（A4 约 2040px 宽），放大到 250% 也清晰；缓存在 `(sha256, dpi)` 维度区分，切档不复用。
- 视频与音频：视频 `mp4` `m4v` `webm` `ogv` `mov`（H.264 MOV 可播）、音频 `mp3` `wav` `m4a` `aac` `flac` `ogg` `oga` `opus` 直接播放；Host 复用 `/raw` 出口做 HTTP Range（`200` 全量 / `206` 分段 / `416` 越界，补 `HEAD`），可拖动进度条、暂停；可在某一秒加**时间码批注**，点批注卡 seek 到对应时间。单文件上限 **4 GB**，流式读取不整读内存。
- `tiff` `heic` 等浏览器不认的格式（415 `UNSUPPORTED_PREVIEW` 专属标题「这个格式暂不支持预览」），以及浏览器不支持的编码（HEVC、非 H.264 `mov`，2.5 s 看门狗）统一走错误卡：一句人话 + 转码建议，不黑屏、不永久转圈，批注入口置灰。
- 图片格式补 `avif` `ico`（原图预览 + 整图批注）。

## 支持格式

批注锚点列说明批注落在哪：文本按**行号区间**、Office/PDF 按**页 + 原文摘录**、表格按**单元格 / 区域**、图片按**整图**、视频/音频按**时间码（秒）**。

| 类型 | 扩展名 | 预览方式 | 批注锚点 | 状态 |
|---|---|---|---|---|
| 文本 / 代码 | `.md` `.markdown` `.mdx` `.txt` `.log` `.csv` `.tsv` `.json` `.jsonl` `.yaml` `.yml` `.toml` `.ini` `.cfg` `.conf` `.env` `.properties` 及 `.py` `.js` `.ts` `.tsx` `.jsx` `.vue` `.svelte` `.html` `.css` `.scss` `.xml` `.svg` `.sql` `.sh` `.ps1` `.java` `.c` `.h` `.cpp` `.rs` `.go` `.rb` `.php` `.lua` `.swift` `.kt` 等（共 60 种，另含 `Dockerfile` `Makefile` `README`） | 原文编辑、保存（写回前 `.bak`） | 行号区间 | **v0.2.0** |
| Word / PowerPoint | `.docx` `.pptx` | 本地转页图 + 透明文字层；**v0.4.0 页图旁可切「文本」（需 MarkItDown）** | 页 + 原文摘录 / 文本行号 | **v0.2.0**（页图 **v0.3.0** 提至 240） |
| PDF | `.pdf` | 按页渲染 + 文字层；**v0.4.0 不提供文本视图**（中文断行、字间空格会让行号批注误导 AI） | 页 + 原文摘录 | **v0.2.0**（同上） |
| Excel | `.xlsx` | DOM 表格（行号列标、网格线、冻结窗格、大表截断） | 单元格 / 区域 | **v0.2.0** |
| 图片 | `.png` `.jpg` `.jpeg` `.gif` `.webp` `.bmp` | 原图，不重采样 | 整图 | **v0.2.0** |
| 图片（新增） | `.avif` `.ico` | 原图 | 整图 | **v0.3.0** |
| TIFF / HEIC | `.tif` `.tiff` `.heic` | 错误卡：提示转 `png` 后预览 | — | **v0.3.0** |
| 旧版 Office / 电子书（仅文本视图） | `.xls` `.epub` | MarkItDown 转 Markdown，只读文本视图，可按行号加批注 | 文本行号 | **v0.4.0**（需装 MarkItDown） |
| 旧版 Word / PowerPoint | `.doc` `.ppt` | 415：请先转成 `.docx` / `.pptx`（MarkItDown 0.1.9 不支持旧格式） | — | **v0.4.0** |
| 视频（可播放） | `.mp4` `.m4v` `.webm` `.ogv` `.mov`（H.264） | 原生播放器 + `/raw` Range 流式（200/206/416）+ `HEAD` | 时间码（秒） | **v0.3.0** |
| 视频（浏览器不支持的编码） | 非 H.264 的 `.mov`、HEVC 编码的 `.mp4` 等 | 错误卡：`videoWidth===0` 或 2.5 s 内无元数据即判定，提示转 MP4(H.264) / WebM，不黑屏 | — | **v0.3.0** |
| 音频 | `.mp3` `.wav` `.m4a` `.aac` `.flac` `.ogg` `.oga` `.opus` | 原生播放器 + `/raw` Range 流式（200/206/416）+ `HEAD` | 时间码（秒） | **v0.3.0** |
| 其他 | 任意 | 明确提示不支持 + 建议（如转 pdf / png） | — | **v0.2.0** |

> 视频 / 音频能否播放取决于**浏览器原生编解码能力**：H.264 + AAC 的 `mp4`、VP9 + Opus 的 `webm` 最稳；H.264 的 `mov` 可播，HEVC 编码或非 H.264 的 `mov` 由客户端看门狗兜底（`loadedmetadata` 后 `videoWidth` 为 0，或 2.5 s 内没有元数据即出错误卡），不会黑屏。`.ogg`/`.oga`/`.opus` 归音频（Ogg Vorbis / Opus）；裸 ADTS `.aac` 在部分 Chromium 下不稳，遇到就按错误卡提示处理。

## 文本视图（可选增强，v0.4.0）

装 MarkItDown 后，docx / pptx 的页图上方会多一个「页面 ｜ 文本」切换：文本侧是只读 Markdown 渲染（行号列、标题 / 表格 / 列表 / 代码保留），选中行即可加批注。批注消息固定带视图标记，AI 不会拿转换后的行号去原文件里找：

<p align="center">
  <img src="docs/assets/text-view.png" alt="切到文本视图：行号列、选中行加批注，右侧批注卡显示「文本视图 · L1-1」。" width="880">
</p>

| 首屏 1,000 行 + 「加载全部」 | 未装 MarkItDown 的降级卡 |
| --- | --- |
| ![超过 1,000 行先渲染首屏，底部可加载全部（较慢）](docs/assets/text-view-truncated.png) | ![未检测到 MarkItDown 时只禁用文本视图，页面视图与批注不受影响](docs/assets/text-view-fallback.png) |

```text
1. 文本视图 L12-12 【原文】"…" 【意见】…
```

- **覆盖范围**：`.docx` / `.pptx` 页面 + 文本双视图；`.xls` / `.epub` 只有文本视图；`.doc` / `.ppt` 仍是 415（先转成 docx / pptx）；PDF 不提供文本视图（中文按字断行、字间插空格，行号批注会误导 AI，继续用页面 + 文字层）；xlsx 保持原生表格；`.html` 走现有可编辑文本预览。
- **上限与截断**：Host 硬上限 5,000 行 / 2 MB，超出按行边界截断并提示「已显示前 5,000 行（源文档更长）」；前端首屏渲染 1,000 行，点「加载全部」渲染**已经拿到的内容**（不是假按钮）。
- **性能**：按需转换 + 按内容 sha256 缓存（系统临时目录，不写工作区），同一文件二次打开约 6–20 ms；首次转换约 4–15 s（按机器与文件而定），期间显示转换中骨架，不阻塞页面视图。输入上限 10 MB，默认超时 30 s（`DSH_FILE_REVIEW_MARKITDOWN_TIMEOUT_MS` 可配）。
- **降级**：没装 / 找不到 MarkItDown → 文本 tab 置灰并给安装指引；扫描件或空文档 → `BAD_OUTPUT` 错误卡「这个文件没有可提取的文字（可能是扫描件或空文档）」+「切回页面视图」；转换失败给原因和重试，不影响页面预览、批注、持久化与导出。
- **安装（可选）**：`uv tool install markitdown` 或 `pipx install markitdown`，确认 `markitdown --version` 可用（0.1.9 实测）；插件按 `DSH_FILE_REVIEW_MARKITDOWN`（CLI 路径 / 命令）→ `%USERPROFILE%\.markitdown-bin\markitdown.cmd` → PATH 查找，或设 `DSH_FILE_REVIEW_MARKITDOWN_PYTHON` 跑 `-m markitdown`。不需要 Azure key，转换在本机完成、不上传文件。详见 [docs/install.md#markitdown](docs/install.md#markitdown)。

## 界面预览

> 图为 **v0.2.0 最终构建的真机截图**（隔离实例 50125，演示用假数据、已脱敏；hero 与架构图为设计稿渲染），素材规范见 [`docs/assets/README.md`](docs/assets/README.md)。

<p align="center">
  <img src="docs/assets/demo-flow.gif" alt="15 秒走完一遍：打开面板 → 选中写批注 → 确认后发给 AI" width="880">
</p>

**文本批注**

![工作区任意 md / txt / csv / 代码，点开就是可编辑的预览，右侧是批注栏。](docs/assets/panel-main.png)

工作区任意 md / txt / csv / 代码，点开就是可编辑的预览，右侧是批注栏。

![选中一段文字，写一句意见，批注就挂在原文上 —— 不用复制粘贴给 AI。](docs/assets/panel-composer.png)

选中一段文字，写一句意见，批注就挂在原文上 —— 不用复制粘贴给 AI。

**发给 AI 前的确认**

![发给 AI 前先看清楚：文件、版本、每条批注的行号和原文都在消息里，可勾选、可改。](docs/assets/panel-confirm.png)

发给 AI 前先看清楚：文件、版本、每条批注的行号和原文都在消息里，可勾选、可改。

**v0.2.0 新增**

| 多文件标签 | 批注持久化 | 外部修改提示 |
|---|---|---|
| ![一次开多个文件，标签栏到 8 个上限。](docs/assets/tabs-multifile.png) | ![关掉面板再打开，批注还在（存会话工作区 `.dsh-file-review/`）。](docs/assets/persist-restore.png) | ![文件被外部改过，顶部提示「内容已更新」一键刷新。](docs/assets/external-update.png) |

**Office / PDF**

![Word、PPT、PDF 直接看，不用先导出成图。](docs/assets/office-preview.png)

![Office 里也能选字批注，消息里带的是页码和原文摘录。](docs/assets/office-select.png)

**表格**

![表格按单元格真实渲染：网格、行号列标、右对齐数字，跟 Office 一致。](docs/assets/xlsx-preview.png)

![首行冻结、滚动到第 40 行也认得出列。](docs/assets/xlsx-frozen.png)

**图片**

![图片也能整图批注：`图片 【意见】…`，不带页号行号。](docs/assets/image-preview.png)

**视频与音频（v0.3.0 新增；下图为设计参考稿，媒体真机截图待后续补）**

| 视频播放器 | 音频卡 |
|---|---|
| ![视频预览：16:9 播放器、时间码与倍速工具条，批注按钮带当前时间。](docs/assets/media-video.png) | ![音频预览：波形、进度与元信息卡片，支持时间点批注。](docs/assets/media-audio.png) |

| 加载中 | 编码不支持（给转码建议，不黑屏） | TIFF 不支持（提示转 png） |
|---|---|---|
| ![媒体加载态：先出骨架与「正在准备播放…」，不白屏。](docs/assets/media-loading.png) | ![编码不支持：一句人话 + 可折叠详情 + 转码指引，批注入口置灰。](docs/assets/media-error.png) | ![TIFF 不支持：提示转 PNG 后预览，可调系统应用打开。](docs/assets/image-tiff.png) |

**边界与状态**

| 扫描件无文字层 | 加密 / 超大 / 超时 | 大表截断 |
|---|---|---|
| ![扫描件没有文字层？提示你只能整页批注，不会给你假的可选文字。](docs/assets/office-nolayer.png) | ![加密 / 超大 / 超时都用同一张错误卡：一句人话 + 重试，技术细节折叠起来。](docs/assets/image-encrypted.png) | ![上万行的表先渲染前 1000 行，明确告诉你截断了，不静默截断也不卡死。](docs/assets/xlsx-truncated.png) |

| 转换中（骨架屏 + 可取消） | 转换失败（一句人话 + 折叠详情 + 重试） |
|---|---|
| ![首次打开 Office 文件先出骨架屏，等待可取消，不假装已经加载好。](docs/assets/office-loading.png) | ![转换失败不甩堆栈：一句人话说明原因，技术细节折叠，给一键重试。](docs/assets/office-error.png) |

**深色模式**

![跟随 DSH 主题，深色下批注序号、选中高亮同样清晰。](docs/assets/panel-dark.png)

| 深色下看 Office | 深色下选字批注 | 深色下看表格 |
|---|---|---|
| ![跟随主题，深色下 Office 页图与文字层对比度足够。](docs/assets/office-dark.png) | ![深色下选中文字照样高亮，批注锚点清楚。](docs/assets/office-select-dark.png) | ![表格深色模式：网格线、行号列标在深色主题下不刺眼也不丢。](docs/assets/xlsx-preview-dark.png) |

## 安装

前置：**Node.js >= 22.13**（推荐 24 LTS；PDF 解析依赖 `pdfjs-dist 6.5.438`，22.0–22.12 不可用）。Windows PowerShell 下 `npm.ps1` 可能被执行策略拦截，用 `npm.cmd` 调用。

```powershell
# 1) 装依赖并构建
& "C:\Program Files\nodejs\npm.cmd" install
& "C:\Program Files\nodejs\npm.cmd" run build    # tsc 出 Host 半 + tsdown 出 Client 半
& "C:\Program Files\nodejs\npm.cmd" run verify   # 构建 + bundle 契约 + Host/Client 离线自测

# 2) 装进 desktop profile（本地路径）
dsh plugin --profile desktop add "C:\...\dsh-file-review"
```

- Host 半插件装进 desktop profile 后**需要重启桌面宿主**才生效（重启会断当前会话、端口会变）；之后仅改 Client 半时 rebuild + 刷新页面即可。
- 验证是否装进组合树，**不要**用 `dsh --profile desktop --dump-config`：desktop profile 由 Electron 桌面宿主独占管理，该命令会报 `profile "desktop" is managed exclusively by the Electron application`（exit 1）。可行方式：在隔离 `DSH_HOME` 里装 web profile 后 `dsh --profile web --dump-config` 检查，或重启后看会话输入条左侧是否出现「📝 批注」入口。
- 工程依赖统一用 **npm**（仓库带 `package-lock.json`）。`dsh plugin` 内部用 DSH 自带的 pnpm 装插件，那只服务装插件，不要混 lockfile。
- 安装、卸载、重启影响、免重启验收的权威版本见 [docs/install.md](docs/install.md)。
- **可选：文本视图（v0.4.0）** 需要本机有 MarkItDown。装法：`uv tool install markitdown` 或 `pipx install markitdown`，然后确认 `markitdown --version` 可用；也可用环境变量 `DSH_FILE_REVIEW_MARKITDOWN` 指定 CLI 路径、`DSH_FILE_REVIEW_MARKITDOWN_PYTHON` 指定 Python 解释器（跑 `-m markitdown`）。不装时页面预览、编辑、批注、导出全部照旧，只是文本 tab 置灰。详见 [docs/install.md#markitdown](docs/install.md#markitdown)。

## 使用

1. 打开 Web GUI 会话，点输入条左侧「📝 批注」入口打开浮层面板。
2. 在文件树里选工作区内的文件；需要对照时用标签打开多个文件（最多 8 个）。
3. 文本文件：直接改 → `Ctrl/Cmd+S` 保存；或选中一段 → 加批注。
   Office/PDF：在页图上选中原文 → 加批注；无文字层时用「＋ 批注本页」兜底。装了 MarkItDown 的 docx / pptx 可在页图上方切「文本」，选中行按行号批注（消息带「文本视图」标记）。
   表格：点单元格或拖选区域 → 加批注。
   图片：整图批注。
   视频/音频：直接播放，拖到要说的位置 → 按时间码加批注（点批注卡可 seek 回该秒）。
4. 点「发给 AI」，确认结构化批注消息进入输入框，可先改再发。
5. 批注会自动持久化，重开面板 / 刷新页面后还原；也可以导出 `.annotations.md` 归档。
6. AI 改完文件后，面板提示「内容已更新」，一键刷新即可看到新内容。

完整操作与边界说明见 [docs/usage.md](docs/usage.md)。

## 配置

插件当前**没有独立的设置页或配置文件**，行为随 DSH 主题和当前会话工作区走：

| 项 | 说明 |
|---|---|
| 批注存储 | `<会话工作区>/.dsh-file-review/`（运行时目录，建议加入 `.gitignore`）；上限 **512 KB/文件、500 条批注** |
| 写回备份 | 覆盖保存前生成同名 `.bak` |
| 面板尺寸 | 记在浏览器 localStorage |
| 媒体预览 | 单文件 ≤ **4 GB**，走 Range 流式读取，不整读进内存 |
| 文本视图（v0.4.0） | 可选，无设置 UI，只认环境变量：`DSH_FILE_REVIEW_MARKITDOWN`（CLI 路径 / 命令，缺省 `%USERPROFILE%\.markitdown-bin\markitdown.cmd` → PATH）、`DSH_FILE_REVIEW_MARKITDOWN_PYTHON`（跑 `-m markitdown`）、`DSH_FILE_REVIEW_MARKITDOWN_TIMEOUT_MS`（默认 **30000**，可配 5–600 s） |
| 文本视图上限 | 输入 ≤ **10 MB**（超限 413 `TOO_LARGE`）；输出截断 **2 MB / 5,000 行**，首屏 1,000 行；缓存在系统临时目录 `dsh-file-review-preview/markdown/`（按内容 sha256，不写工作区） |
| 主题 | 跟随 DSH Web GUI 的深色 / 浅色 |
| 隔离验收实例 | 用 `DSH_HOME` 指到独立目录 + `dsh web --port <空闲端口>`（见 [docs/install.md](docs/install.md) §4） |

## 快捷键

| 快捷键 | 作用 |
|---|---|
| `Ctrl/Cmd + S` | 保存当前文件 |
| `Ctrl/Cmd + Enter` | 发送批注消息 |
| `Esc` | 关闭面板 / 取消当前编辑 |

## FAQ

**Q：装了插件但输入条看不到「📝 批注」入口？**  
Host 半只在桌面宿主启动时组装。`dsh plugin add` 后要重启桌面应用；仅更新 Client 半则 rebuild 后刷新页面即可。

**Q：页面一直停在 loading？**  
一般是插件 boot 失败（entropy：`package.json` 缺 `"dsh": {"client": {"platform": "web"}}` / 缺 `./client` 导出 / 插件 `apply` 抛错）。看宿主终端或浏览器 Console 的报错；构建契约可用 `npm run check` 自检。

**Q：点「发给 AI」没反应？**  
v0.2.0 走 Host `/plugins/dsh-file-review/api/send`，请求失败时面板会提示并给出复制兜底。若日志显示 `canSendToSession()` 为 false，看当前会话是否处于可接收输入状态。

**Q：表格只显示 1,000 行？**  
大表默认渲染前 1,000 行并显示截断条，避免卡死；点「加载全部」可继续（上限 20,000 行 / 30 万格）。这是有意设计，不是加载失败。

**Q：扫描件 / 纯图片 PDF 为什么改不了字？**  
没有文字层就没有可选文字，只能用「＋ 批注本页」整页批注；要改内容请让 AI 改源文件。

**Q：批注存在哪里？重装会丢吗？**  
存在当前会话工作区的 `.dsh-file-review/` 里，跟工作区走，不随插件卸载删除。需要归档时用「导出 .md」。

**Q：Node.js 版本有什么要求？**  
>= 22.13 或 24 LTS；22.0–22.12 会在 PDF 解析处失败。

**Q：文本视图要额外装东西吗？**  
要。文本视图是可选增强，依赖本机 MarkItDown（0.1.9 实测）；`uv tool install markitdown` 或 `pipx install markitdown`，确认 `markitdown --version` 可用后刷新页面即可。不装时页面视图、编辑、批注、导出都不受影响，只是文本 tab 置灰。

**Q：为什么 PDF 没有文本视图？**  
实测 PDF 转文本后中文按字断行、字间插空格，按行号回传会让 AI 在原文里找错位置；所以 PDF 继续用「页面 + 文字层」批注，文本视图只给 docx / pptx 与 `.xls` / `.epub`。`.doc` / `.ppt` 需要先转成 docx / pptx。

**Q：文本视图报 `MARKITDOWN_MISSING` / `BAD_OUTPUT` 怎么办？**  
`MARKITDOWN_MISSING`：没找到 MarkItDown，检查 PATH 或设 `DSH_FILE_REVIEW_MARKITDOWN`；`BAD_OUTPUT`：文件是扫描件或没有可提取文字，换页面视图加整页批注；`TIMEOUT`：文件过大或首次 import 慢，可调大 `DSH_FILE_REVIEW_MARKITDOWN_TIMEOUT_MS` 后重试。

**Q：怎么卸载？**  
`dsh plugin --profile desktop remove dsh-file-review`，然后重启桌面宿主。

更多排障见 [docs/troubleshooting.md](docs/troubleshooting.md)。

## 架构

插件是 **Host + Client 双半**结构：Client 半注册 `shell.overlay` 浮层面板与 `conversation.input.left` 入口，通过 `fetch` 调 Host 半在 `/plugins/dsh-file-review/api/*` 上的本地路由；文件读写、格式转换、批注持久化都在 Host 侧完成，路径被锁死在**当前会话工作区**内。

一句话数据流：`浏览器面板 → fetch → Host 路由 → 路径栅栏 → 本地解析/转换 → JSON / PNG / 文本层 → 面板渲染`。

详见 [docs/architecture.md](docs/architecture.md)。

## 安全边界

- Host 侧 `/plugins/dsh-file-review/api/*` 只读写**当前会话工作区**内的路径：realpath 校验，拒绝 `..` 穿越、系统目录，拒绝把盘根当工作区；批注存储路径由服务端派生。
- 只通过 `127.0.0.1` 的 Web GUI 使用，不对外提供服务。
- 写回前自动生成 `.bak`；外部并发改动返回 409 冲突而不是覆盖。
- Office 转页图、PDF 文字层、xlsx 解析、批注持久化都在本地完成，不上传文件。
- xlsx 手写 XML/zip 解析带条目数、单条大小上限并禁用外部实体；批注消息与导出内容中的路径、原文做 Markdown 转义。

## 开发

```powershell
& "C:\Program Files\nodejs\npm.cmd" install
& "C:\Program Files\nodejs\npm.cmd" run typecheck  # Host / Client 两套 tsc 配置
& "C:\Program Files\nodejs\npm.cmd" run build      # tsc + tsdown → lib/index.js + lib/client.js
& "C:\Program Files\nodejs\npm.cmd" run check      # client bundle 契约校验（banner/footer/id/外部化）
& "C:\Program Files\nodejs\npm.cmd" test           # Host 自测 + Client 装载自测
& "C:\Program Files\nodejs\npm.cmd" run verify     # build + check + test 一条龙（CI 入口）
```

工程结构：`src/`（Host 与 Client 源码）、`lib/`（构建产物）、`scripts/`（bundle 校验与自测）、`cordis.patch.yml`（插件树插入声明）、`docs/`（文档）、`.github/`（issue 模板与 CI）。

构建约束（详见 [CONTRIBUTING.md](CONTRIBUTING.md)）：Client 半需 `"dsh": {"client": {"platform": "web"}}` 与 `./client` 导出；bundle 必须是 CJS closure factory（banner `window.__ModuleLoader__.load({ id: "<包名>", factory: (require) => {`）；`react`、`react-dom`、`@deepseek-ai/*` 平台模块必须外部化；`@deepseek-ai/*` 只允许 `import type`；前端扩展只走 Slot。

## 路线图

| 版本 | 内容 | 状态 |
|---|---|---|
| 0.1.0 | 预览 / 编辑 / 批注 / 发给 AI 闭环；docx / xlsx / pptx / pdf / 图片 | 已发布（2026-11-22） |
| 0.2.0 | 批注持久化、多文件标签（≤8）、快捷键、外部修改提示；CI 升 v5、文档重写、真机截图 | 已发布（2026-11-27） |
| 0.3.0 | 画质提升（页图 DPI 120→240）、视频与音频预览（Range 流式 + 时间码批注）、`avif`/`ico`、`tiff`/HEVC 友好错误卡 | 已发布（2026-11-28） |
| 0.4.0 | 文本视图（可选 MarkItDown）：docx / pptx「页面｜文本」切换、只读行号视图与行号批注，`.xls` / `.epub` 文本兜底；行级 diff、拖拽打开顺延 | 已发布（2026-12-04） |
| 0.4.1 | MarkItDown 常驻 helper（首次之后毫秒级）、`.msg` 与 `.doc` / `.ppt` 先转 docx / pptx、PDF 文本视图评估 | 计划 |

## 文档

- [docs/install.md](docs/install.md)：安装、卸载、重启影响、免重启验收、验收清单
- [docs/usage.md](docs/usage.md)：完整操作指南与边界
- [docs/architecture.md](docs/architecture.md)：Host/Client 结构、API、数据模型与构建
- [docs/troubleshooting.md](docs/troubleshooting.md)：常见问题排查
- [docs/release-notes-0.4.0.md](docs/release-notes-0.4.0.md)：0.4.0 Release notes
- [docs/release-notes-0.3.0.md](docs/release-notes-0.3.0.md)：0.3.0 Release notes
- [docs/release-notes-0.2.0.md](docs/release-notes-0.2.0.md)：0.2.0 Release notes
- [SECURITY.md](SECURITY.md)：安全边界与私密漏洞报告
- [CHANGELOG.md](CHANGELOG.md) / [CONTRIBUTING.md](CONTRIBUTING.md)
- `docs/assets/`：README 截图与演示 GIF（素材规范见 `docs/assets/README.md`）

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请勿公开开 issue，按 [SECURITY.md](SECURITY.md) 走私密报告通道。

## 许可证

[MIT](LICENSE)。

## 致谢

- DSH 插件开发指南：<https://github.com/anweat/dsh-plugin-dev-guide>
- 同类先例：[actcwlf/dsh-any-preview](https://github.com/actcwlf/dsh-any-preview)、[dadgrand/dsh-file-preview](https://github.com/dadgrand/dsh-file-preview)（只做预览；本项目补「批注 → 回传 AI」闭环）
