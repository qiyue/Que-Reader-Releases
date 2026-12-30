# Que Reader · 纯净版 RSS 订阅阅读器

<p align="center"><b>本地优先 · 三栏沉浸阅读 · WebDAV 端到端加密同步 · 可选 AI 降噪摘要</b><br>无需账号，无广告，无遥测 · macOS / Windows 原生体验</p>

> 本仓库是 **Que Reader 的公开分发仓**（`https://github.com/qiyue/Que-Reader-Releases`）：只存放已编译的安装包与自动更新元数据（`latest.yml` / `latest-mac.yml` / `.blockmap`），**不包含任何源代码**。源代码仓库为私有。

## 下载安装

前往 **[Releases](../../releases/latest)** 页面下载对应平台的最新安装包：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS（Apple Silicon） | `Que-Reader-<版本>-mac-arm64.dmg` | M 系列芯片机型 |
| macOS（Intel） | `Que-Reader-<版本>-mac-x64.dmg` | Intel 机型 |
| Windows 10 / 11（64 位） | `Que-Reader-Setup-<版本>-win-x64.exe` | NSIS 安装包，支持覆盖升级 |

也可以打开应用内的 **设置 → 更新 → 检查更新**，Que Reader 会从本仓库的 Releases 自动检测并下载新版本（无需登录 GitHub）。

## 未签名安装包提示

当前安装包未购买 Apple Developer ID / Windows 代码签名证书，首次打开时系统会给出安全提示：

- **macOS**：如提示"无法打开，因为无法验证开发者"，请在「访达 → 应用程序」中**右键点击 Que Reader → 打开**，再在「系统设置 → 隐私与安全性」中点「仍要打开」；或执行 `xattr -dr com.apple.quarantine "/Applications/Que Reader.app"`。
- **Windows**：如出现 SmartScreen 提示"Windows 已保护你的电脑"，点 **更多信息 → 仍要运行** 即可继续安装。

安装包仍受完整性校验保护：应用被篡改或拆包后无法启动。Que Reader 与 Que 浏览器相互独立，可同时安装。

## 功能亮点

- **三栏阅读**：左侧智能视图（今日必看 / 全部未读 / 星标收藏 / 稍后读 / 今日简报 / 异常源）与文件夹，中间文章列表 / 杂志视图，右侧专注阅读器（680px 默认栏宽，可调窄 / 中 / 宽；无衬线 / 宋体 / 等宽字体；字号、行高、主题：跟随系统 / 浅色 / 护眼米黄 / 深色 OLED）。按 `z` 一键进入专注阅读模式。
- **键盘流**：`j`/`k`、`m` 已读、`s` 星标、`l` 稍后读、`f` 抓全文、`a` AI 三句要点、`o` 系统浏览器打开、`c` 复制链接、`r` 刷新、`/` 搜索、`z` 专注、`Esc` 返回。
- **订阅管理**：粘贴任意网站地址自动发现 RSS / Atom（`<link rel="alternate">` 或 `/feed`、`/rss.xml`、`/atom.xml` 等），完整兼容 OPML 导入导出；支持文件夹分组、拖拽排序、静音规则（关键词 / 正则 / 作者 / 域名）、异常源健康度与一键暂停长期断更源。
- **同事件聚类**：24 小时内同一事件的多源报道自动折叠为一张卡，展示来源数并可展开全部来源，不丢任何一篇。
- **可选 AI（不配置也 100% 可用）**：本地 Ollama 或任意 OpenAI 兼容接口。AI 降噪分桶（值得细读 / 速览即可 / 可跳过）、三句话要点、今日简报（每天一键或定时生成，按主题聚类并附来源链接）。API Key 仅通过系统钥匙串加密保存。
- **WebDAV 端到端加密同步**：内置坚果云预设，也支持任意标准 WebDAV。同步订阅源、分组、静音规则、已读状态、星标、稍后读、阅读偏好；AES-256-GCM 加密 + AAD 分片绑定，冲突按时间戳合并并保留本地备份，不静默丢订阅或收藏。全文 HTML、缩略图、AI 临时日志与明文密钥绝不上传。
- **低内存、启动快**：原生 Electron 壳（`contextIsolation` + `sandbox` + 严格 CSP），渲染层零网络直连，正文经 DOMPurify 白名单净化，外链一律交系统浏览器。

## 隐私声明

- **本地优先**：Que Reader 不登录、不联网即可完整使用；数据只保存在本机 `que-reader-data.json` 与系统钥匙串。
- **同步可选**：仅当你在设置中主动配置后，才会连接**你自己选择的 WebDAV 服务**（如坚果云）；同步内容先在本地端到端加密，再上传密文。
- **AI 可选**：默认关闭；配置后仅把你所选文章的标题、摘要或正文发送至**你指定的接口或本机 Ollama**，不经过 Que 的服务器。
- **无遥测**：不含埋点、统计或崩溃上报 SDK；不内置广告。

## 使用许可

下载或使用本软件即表示你同意 [EULA.md](./EULA.md)：允许免费个人使用；**禁止反编译、解包、二次打包、再分发或商业转卖**。

## 反馈问题

- 如安装或使用中遇到问题，请在本仓库的 [Issues](../../issues) 中提交，并附上系统版本与 Que Reader 版本号（设置 → 更新）。
- 商务合作与安全反馈：`qiyue@foxmail.com`。

---

© 2026 Que. All Rights Reserved. · 联系邮箱：qiyue@foxmail.com
