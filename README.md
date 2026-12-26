<img width="1920" height="1197" alt="image" src="https://github.com/user-attachments/assets/a56995b7-cd70-4a13-8f54-ee99585464b6" />

# AnyDoc Studio

> 把任意办公文档一键转成干净的 Markdown —— 单文件 HTML，纯本地解析，文件永不上传。

基于 Firecrawl 开源项目 [anydoc](https://github.com/firecrawl/anydoc) 的 WebAssembly 引擎（`@firecrawl/anydoc-wasm`）构建的纯前端文档转换工作台。无需安装、无需后端，双击 HTML 即可使用，可拷进 U 盘或放到内网。

![HTML](https://img.shields.io/badge/HTML5-单文件-E34F26?logo=html5&logoColor=white)
![WASM](https://img.shields.io/badge/WebAssembly-anydoc%20v0.2.5-654FF0?logo=webassembly&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## 版本选择

仓库里提供两个版本，按场景任选一个即可：

| 文件 | 说明 | 体积 | 适用场景 |
| --- | --- | --- | --- |
| **`anydoc-pro.html`** | **在线版**：引擎、OCR 与公式组件按需从公共 CDN 加载 | ~214 KB | 日常联网使用，体积最小、更新方便 |
| **`anydoc-offline.html`** | **纯离线版**：WASM 引擎、pdf.js、Tesseract 中英 OCR、语言包与 KaTeX 字体全部内嵌，**运行时零网络请求** | ~20.8 MB | 断网、内网、保密环境、U 盘随身携带 |
| `anydoc.html` | 最初的简易原型（仅保留基础批量转换功能） | ~17 KB | 仅作历史参考，可忽略 |

## 功能亮点

- **全格式覆盖**：按文件内容自动识别格式（CSV 按扩展名识别），统一输出 GFM（表格、脚注、LaTeX 公式、任务列表、嵌套列表）。
- **毫秒级、不卡界面**：解析放在 Web Worker 线程池（默认 2 个，可在设置中调 1–4）中执行，主线程只负责界面。
- **扫描件 PDF 也能读**：自动识别没有文本层的页面，**只对缺失页跑 OCR**，有文字层的页面直接用 pdf.js 提取文本，识别后自动合并被换行截断的段落。
- **多 CDN 容错（在线版）**：引擎在 jsDelivr / unpkg / esm.sh 之间自动回退；Worker 不可用时自动回退主线程，`file://` 直接双击打开也能用。
- **批量工作流**：文件队列、实时进度、取消、单文件重试与「重试未完成」、拖拽整个文件夹、`Ctrl+V` 粘贴文件。
- **四种结果视图**：渲染预览（内置 GFM 渲染器 + KaTeX 公式）、可编辑 Markdown 源码、大纲与字数统计、嵌入图片提取与下载。
- **灵活导出**：单文件 `.md`、合并 `.md`、一键 **ZIP 打包**（带 `manifest.json` 清单）。
- **体验细节**：明暗主题、偏好设置记忆、错误分类提示（加密 / 损坏 / 超限制 / 扫描件）、快捷键、移动端自适应。

## 支持的格式（20 种扩展名）

| 类别 | 扩展名 |
| --- | --- |
| Word | `.doc` `.docx` `.docm` |
| 演示文稿 | `.ppt` `.pptx` `.pptm` `.pps` `.ppsx` `.pot` |
| 电子表格 | `.xls` `.xlsx` `.xlsm` `.xlsb` `.csv` |
| PDF | `.pdf`（文本层直接解析，扫描页自动 OCR） |
| OpenDocument | `.odt` `.ods` `.odp` |
| 电子书 / 富文本 | `.epub` `.rtf` |

## 使用方法

### 本地直接使用

1. 下载任意一个 HTML 文件（如 `anydoc-pro.html` 或 `anydoc-offline.html`）。
2. 用现代浏览器（Chrome / Edge / Firefox / Safari 新版本）双击打开。
3. 拖入文件、选择文件或 `Ctrl+V` 粘贴文件，稍等片刻即可预览、复制或导出。

> 纯离线版是单个 ~20 MB 的文件，GitHub 网页端直接上传在 25 MB 限制内；更推荐用 `git push` 提交。

### 部署到 GitHub Pages

把仓库里的 HTML 放进仓库（例如 `index.html`），在 **Settings → Pages** 选择分支与根目录即可，无需任何构建步骤。

## 快捷键

| 按键 | 功能 |
| --- | --- |
| `Ctrl / ⌘ + O` | 选择文件 |
| `Ctrl / ⌘ + V` | 粘贴剪贴板中的文件 |
| `Ctrl / ⌘ + S` | 下载当前文件的 Markdown |
| `?` | 打开帮助弹窗 |
| `Esc` | 关闭弹窗 |

## 隐私与网络说明

- 所有文档字节都只在你自己的浏览器内存中处理，**不会上传到任何服务器**。
- **在线版**：仅从公共 CDN 加载静态资源（anydoc WASM 引擎、pdf.js、Tesseract、KaTeX）；首次使用扫描件 OCR 会下载中英语言包（约 30 MB），之后由浏览器缓存。
- **纯离线版**：引擎、OCR 核心、语言包与字体全部内嵌在 HTML 中，**不发起任何网络请求**，完全断网也能完成解析、OCR、公式排版与导出。

## 技术栈与说明

- 解析引擎：[firecrawl/anydoc](https://github.com/firecrawl/anydoc)（Rust 编写，编译为 WebAssembly，单文档中位耗时低于 5 ms）
- 单文件、无构建步骤：HTML + 原生 CSS + 原生 JavaScript，直接编辑 HTML 即可定制
- 扫描件补全：pdf.js 3.11 + Tesseract.js 5.1（中英语言包）
- 公式排版：KaTeX 0.16（检测到 `$...$` 时才加载）
- 建议浏览器支持 WebAssembly SIMD（Chrome / Edge 91+、Firefox 89+、Safari 16.4+，主流现代浏览器均满足）

## 第三方许可

界面与业务代码采用 **MIT** 许可；内嵌/调用的第三方组件遵循其各自许可证：

- [anydoc](https://github.com/firecrawl/anydoc) — MIT License
- [PDF.js](https://mozilla.github.io/pdf.js/) — Apache License 2.0
- [Tesseract.js](https://github.com/naptha/tesseract.js) / Tesseract — Apache License 2.0
- [KaTeX](https://katex.org/) — MIT License
