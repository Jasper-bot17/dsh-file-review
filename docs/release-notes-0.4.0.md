# v0.4.0 — 给 Office 文件加一个「文本视图」

> 状态：已发布（2026-12-04）。
> 发布日期：2026-12-04。

## 亮点

**装了 MarkItDown，就能把 docx / pptx 读成 Markdown，按行号加批注、一键回传 AI。**

- docx / pptx 页图上方多一个「页面 ｜ 文本」切换；文本侧是只读 Markdown 渲染，带行号列，标题 / 表格 / 列表 / 代码按行保留。
- 选中行即可加批注，消息固定为 `1. 文本视图 L12-12 【原文】"…" 【意见】…`——AI 按【原文】定位，不会拿转换后的行号去原文件里找。
- `.xls` / `.epub` 打开就是文本视图（这些格式原本只能 415）。
- 全部本地转换，不上传文件；不需要 Azure key。

## 同时修复

- 文本视图批注消息缺少「文本视图」视图标记（裸 `L12-12` 会让 AI 找错位置）。
- 扫描件 / 空文档从空白屏改为明确错误卡：`MARKITDOWN_BAD_OUTPUT`「这个文件没有可提取的文字（可能是扫描件或空文档）」+「切回页面视图」。
- 转换统一写 UTF-8 临时文件再读（`-o` + `PYTHONUTF8=1`），规避 stdout 编码导致的中文乱码。
- 超时 kill 进程树，避免残留 python 进程。
- PDF 不再出现「文本」入口：`/preview` 返回 `textView.available=false`，`/markdown` 400 `NOT_MARKDOWN`（中文断行会误导行号批注）。
- 长文截断可继续加载：首屏 1,000 行带「加载全部（较慢）」，点击后渲染到 5,000 行；只有 Host 已截断才改文案。
- 卡片行号格式统一：chip `文本视图 · L1-1`，footer 只写「文本视图」。

## 文档

- README 新增「文本视图」段、支持格式矩阵补 `.xls` / `.epub` / `.doc` / `.ppt` 与 PDF 口径。
- [install.md](install.md#markitdown)：MarkItDown 可选安装、环境变量与查找顺序、验收清单。
- [usage.md](usage.md)：文本视图操作、行号口径、截断与降级。
- [troubleshooting.md](troubleshooting.md)：`MARKITDOWN_*` 错误码对照与处理。
- [architecture.md](architecture.md)：`GET /api/markdown`、MarkItDown 调用约定、错误码表。

## 升级

1. 更新代码后重新构建：`npm install` → `npm run build` → `npm run verify`。
2. 重新装进 desktop profile：`dsh plugin --profile desktop add "<工程绝对路径>"`。
3. **重启桌面宿主**（Host 半变更需要重启；重启会断当前会话、端口会变）。
4. 可选：装 MarkItDown 后刷新页面即可看到「文本」切换；不装则文本 tab 置灰，其余功能照旧。
5. 0.3.0 的批注 / 媒体功能与数据兼容，无需迁移；批注存储位置不变（`.dsh-file-review/`）。

## 验证（发布前核对）

- `npm run verify`：契约 12/12、Host 107/107、client 52/52、EXIT=0。
- 产物：`lib/index.js` 104,071 B，SHA256 `095D2AF1A12984605B264400A093D87B51F41E82D113F6BB231FF87A78C94DA4`；`lib/client.js` 146,392 B，SHA256 `28819049977827178B5BFF00F730F493A7C3FBC9AE7B3A8E027B18B612BED4F1`。
- 真 CLI：`S2样本.docx` 清缓存首次 3.87 s（早前一轮 8.86 s）、二次打开 6 ms；xlsx 仍走 DOM 表格；11 MB 输入 → 413，`.msg` → 415。
- Claw 隔离实例：V-25 / V-26 / V-27 首轮主链路通过、3 处问题已修，待复测重拍。

## 已知限制

- 0.4.0 不做常驻 helper；首次打开文本视图约 4–15 s（按机器与文件而定），之后命中 sha256 缓存约 6–20 ms。
- `.doc` / `.ppt` 0.1.9 转不了，仍返回 415；PDF 不提供文本视图（中文断行会误导行号批注）；`.msg` 留后续。
- 文本视图上限 5,000 行 / 2 MB，超出截断；行号指转换后的 Markdown 行号，不是原文档段落号。
- 扫描版 PDF → `MARKITDOWN_BAD_OUTPUT`，请用页面视图整页批注。

## 安全

- 转换在本机进行，不上传文件；不生成本地服务，只由 Host 子进程调用。
- 文本视图同样受工作区路径锁死与本机请求校验（同 0.2.0 起的 Host 路由规则）。
- 报告漏洞请按 [SECURITY.md](../SECURITY.md) 私密通道。

## 致谢

- 感谢 [MarkItDown](https://github.com/microsoft/markitdown)（MIT）提供本地转换能力。
- 感谢 DSH 插件开发指南与同类先例项目。
