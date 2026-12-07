---
name: neo-updates
description: >-
  Build, publish, audit, and integrate in-app auto-updates with the internal
  NeoUpdates server (https://updates.neo7.cn, FaynoSync v2.11 + Aliyun OSS
  presigned direct transfer + NeoAuth SSO). Use whenever releasing desktop or
  mobile artifacts (Windows, macOS, Linux, Android, iOS), setting up CI/CD
  release uploads, implementing in-app auto-update checks, or auditing whether
  a project follows the standard release and auto-update workflow.
---

# NeoUpdates 发布与自动更新规范 (`https://updates.neo7.cn`)

本 Skill 定义了所有项目向内部统一更新源 **`https://updates.neo7.cn`** 发布构建产物，以及在 App 内接入自动更新的标准流程。

## 1. 服务架构与基础约定

- **更新源与下载门户**：`https://updates.neo7.cn`
  - 网页下载门户（`/`）与管理后台（`/dashboard/`）均已接入 **NeoAuth（`https://auth.neo7.cn`）单点登录**。
  - 产物存储在阿里云 OSS（华东2·上海私有 Bucket `neo7-update-source`）：**上传走 Presigned PUT 直传 OSS，下载经网关鉴权后 `302` 重定向至 5 分钟有效 OSS 私有直链**，不占用服务器带宽。
- **应用组织原则**：
  - 同一个项目的不同平台（Windows / macOS / Linux / Android / iOS）**共用 1 个 Application**（仅当某端版本号完全独立或需隔离发布权限时才拆分）。
  - 在 FaynoSync 后台创建应用时，**`Enable CDN` 与 `Private` 均保持关闭**（外层网关与私有 OSS 签名已保证全站与下载私有，同时完整兼容 Electron / Sparkle / Velopack / Tauri / Android / iOS 全端协议）。
- **标准元数据字典**（后台已预置）：
  - `channel`：`stable`（正式）、`beta`（测试）
  - `platform`：`windows`、`darwin`、`linux`、`android`、`ios`
  - `arch`：`amd64`、`arm64`、`universal`
  - `version`：严格遵循 SemVer（如 `1.2.3`，不要混用 `v1.2.3` 与 `1.2.3`）
  - `updater`：按框架一致填写——`tauri`、`electron-builder`、`sparkle`、`velopack`、`squirrel_windows` 或 `manual`（Android / iOS / 通用）

## 2. 凭据区分与安全红线

| Token | 作用域与用途 | 获取方式 | 传递方式 |
| :--- | :--- | :--- | :--- |
| **`FAYNOSYNC_TOKEN`** | **构建发布（写权限）**：CI/CD 或 Agent 上传产物 | 后台 `/dashboard/settings/tokens` 按应用签发 | `Authorization: Bearer $FAYNOSYNC_TOKEN` |
| **`TEAM_UPDATE_TOKEN`** | **App 自动更新（只读）**：客户端检查更新与拉取清单 | `neo-mini` 上 `/srv/updates/CREDENTIALS.txt` | 请求头 `X-Update-Token: $TEAM_UPDATE_TOKEN`（推荐）或 `?token=...` |

**安全红线**：
1. **严禁**将 `FAYNOSYNC_TOKEN` 打进客户端或前端代码。
2. **严禁**将任何 Token 明文硬编码或提交进 Git；构建时通过环境变量 / CI Secret 注入。
3. 缺少 Token 时，通过安全输入框向用户索取，不要在日志或对话中打印明文。

## 3. 构建与发布标准流程

当需要为项目构建并发布新版本时，按以下步骤执行：

1. **确认版本号与构建产物**：
   - 从项目配置（`package.json`、`tauri.conf.json`、`Cargo.toml`、`pubspec.yaml` 等）读取 SemVer 版本号。
   - 执行正式 Release 构建，确认生成目标平台的安装包及对应签名/校验文件（如 Tauri `.sig`、Sparkle EdDSA 签名、Electron `.blockmap`/`.yml`）。
2. **生成更新日志（Changelog）**：
   - 基于上一版本 tag 之后的 git commit 整理简明中文更新日志。
3. **通过 Presigned URL 直传发布**（或使用 `faynoSync-cli`）：
   - 所有接口携带 `Authorization: Bearer $FAYNOSYNC_TOKEN`：
     1. `POST https://updates.neo7.cn/upload/init`：提交 `app_name`、`version`、`channel`、`platform`、`arch`、`updater`、`changelog` 及文件元数据（文件名、大小、SHA-256），获取 `upload_id` 与预签名 `PUT` URL。
     2. `PUT <presigned_url>`：直接将构建产物上传到阿里云 OSS（带上返回的 required headers）。
     3. `POST https://updates.neo7.cn/upload/complete`：提交 `upload_id` 完成版本入库。
4. **发布后自检**：
   - 调用 `GET https://updates.neo7.cn/search?app_name=<app_name>`（携带 `Authorization: Bearer $FAYNOSYNC_TOKEN`）确认新版本与产物链接已入库。
   - 向用户汇报版本号、平台/架构、产物清单与下载门户地址 `https://updates.neo7.cn/`。

## 4. App 内自动更新接入规范

- **鉴权头**：优先使用 **`X-Update-Token: <TEAM_UPDATE_TOKEN>`**（避免跟随 302 跳转阿里云 OSS 时 `Authorization` 头冲突）；不支持自定义 Header 的框架可用 `?token=<TEAM_UPDATE_TOKEN>`。
- **下载免二次鉴权**：鉴权通过后，网关会自动为清单中的 `https://updates.neo7.cn/artifacts/...` 链接附加 15 分钟 HMAC 签名，客户端直接跟随 `302` 即可直连阿里云 OSS 高速下载。

| 平台 / 框架 | 标准接入方式 |
| :--- | :--- |
| **Tauri (v2)** | `tauri-plugin-updater`：`endpoints` 指向 `https://updates.neo7.cn/checkVersion?app_name=<app>&version={{current_version}}&channel=stable&platform={{target}}&arch={{arch}}&updater=tauri`，`check({ headers: { 'X-Update-Token': TOKEN } })` 自动验签更新。 |
| **Electron** | `electron-updater`（`generic` provider）：配置 `autoUpdater.requestHeaders = { 'X-Update-Token': TOKEN }`，指向对应 `electron-builder` 端点并调用 `checkForUpdatesAndNotify()`。 |
| **macOS (Sparkle 2)** | `SUFeedURL` 指向 `https://updates.neo7.cn/checkVersion?app_name=<app>&version=<ver>&channel=stable&platform=darwin&arch=<arch>&updater=sparkle`（带 `X-Update-Token` Header 或 `&token=`），开启 EdDSA 签名校验。 |
| **Windows (Velopack)** | 指向 `https://updates.neo7.cn/velopack/<owner>/<app>/windows/<arch>/`，携带 `X-Update-Token`。 |
| **Android (APK)** | `GET https://updates.neo7.cn/checkVersion?app_name=<app>&version=<ver>&channel=stable&platform=android&arch=arm64&updater=manual`（带 `X-Update-Token`）→ 跟随 302 下载 APK → 校验 SHA-256 → 通过 `FileProvider` 拉起安装器（需 `REQUEST_INSTALL_PACKAGES` 权限）。 |
| **iOS (企业/Ad-Hoc)** | 调 `GET /checkVersion?...&platform=ios&arch=arm64&updater=manual` 检测更新 → 弹窗引导 Safari 打开 `https://updates.neo7.cn/` 点击 **iOS OTA** 触发 `itms-services://` 安装。 |

## 5. 项目合规自检清单

审计已有项目时，逐项核对并输出 ✅ / ⚠️ / ❌ 报告：
- [ ] 发布脚本/CI 指向 `https://updates.neo7.cn` 且使用 Presigned 直传或 `faynoSync-cli`
- [ ] 发布仅使用环境变量 `FAYNOSYNC_TOKEN`，仓库无明文 Token
- [ ] 版本号为规范 SemVer，`platform` / `arch` / `channel` / `updater` 与服务端一致
- [ ] 桌面端生成并上传了对应更新签名文件
- [ ] 客户端更新检查指向 `https://updates.neo7.cn` 且只使用只读 `TEAM_UPDATE_TOKEN`（通过 `X-Update-Token` 或 `?token=`）
- [ ] 客户端允许跟随 `302` 重定向直连 OSS，并在安装前验证签名或 SHA-256

