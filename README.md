# Byte-Muse 魔改增强版 (Enhanced Edition)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-sloth2088%2Fbytemuse-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/sloth2088/bytemuse)
[![Version](https://img.shields.io/badge/version-v1.35.0--plus.16-blue.svg)](https://hub.docker.com/r/sloth2088/bytemuse/tags)
[![GitHub Issues](https://img.shields.io/github/issues/gi29734401/bytemuse-enhanced)](https://github.com/gi29734401/bytemuse-enhanced/issues)

本仓库用于 **Byte-Muse 魔改增强版**（Docker 镜像：[sloth2088/bytemuse](https://hub.docker.com/r/sloth2088/bytemuse)）的社区反馈与版本维护，主要用于：

- 🐞 **Bug 报告**
- 💡 **功能建议**
- 💬 **使用相关讨论**
- 📢 **版本相关说明与公告**

> 如在使用过程中遇到问题或有改进建议，请直接通过 [Issues](https://github.com/gi29734401/bytemuse-enhanced/issues) 反馈，或前往 [Discussions](https://github.com/gi29734401/bytemuse-enhanced/discussions) 交流讨论。

---

## 🐳 Docker 快速部署

```yaml
services:
  byte-muse:
    image: sloth2088/bytemuse:latest
    container_name: byte-muse
    restart: always
    environment:
      - TZ=Asia/Shanghai
      - PUID=0
      - PGID=0
    volumes:
      - ./data:/data
    ports:
      - "9988:3750"
```

---

## 📜 版本更新日志 (CHANGELOG)

### 🌟 [v1.35.0-plus.16] - 2027-01-01

#### ✨ 恢复搜索筛选排序栏、主站优先排序与紧凑种子卡片
- **恢复搜索页筛选栏与会话缓存**：补回站点与标签快捷筛选胶囊（全部 / 站点 / 在库 / 下载中 / 免费 / 中文 / 无码 / 1080p / UHD）及排序下拉框（默认主站优先、做种数、下载数、体积），切换页面返回后保留搜索结果与筛选状态。
- **修复主站排序**：后端 `search_torrents` 补传 `MAIN_SITE` 并归一化站点别名（`馒头` / `M-Team` / `mteam` 互通）；前端默认排序按 `MAIN_SITE`（未设默认馒头优先）排在最前。
- **紧凑重构种子卡片**：将标签栏与右侧「详情 / 复制 / 下载」按钮合并为同一行并收紧内边距，消除卡片中间大片空白；按钮补充「推送中... / 已添加 ✓」状态反馈及 1080p / 720p 清晰度徽章。
- **消除「已入库」与「待入库」冲突**：已完成做种且媒体库已入库的种子不再重复挂待入库标签；未入库但已下完的文案调整为更直观的 `⏳已下完·待入库`。

---

### 🌟 [v1.35.0-plus.15] - 2026-12-30

#### ✨ 即时选种与 Web 搜种精准标注下载中版本
- **统一接入 qBittorrent / Transmission 实时任务检测**：`get_downloader_torrents_for_code` 同时查询双下载器，修复顶部档案卡此前只查 Transmission、漏查 qBittorrent 导致仍显示 `❌ 尚未入库` 的问题；档案卡缓存命中时亦实时刷新下载状态。
- **Telegram 即时选种精确标注下载中版本**：按精确体积（及无体积磁力标题兜底）逐条匹配候选种子，在列表标签中展示 `⏳下载中 XX%` / `⏳排队中 XX%` / `⏳已下待入库`，对应序号按钮同步标为 `⏳ N (下载中)` / `⏳ N (待入库)`；点击「全部下载」自动跳过已在下载器中的版本。
- **Web 搜种卡片同步显示**：搜种卡片同步展示下载中 / 待入库状态徽章，并兼容读取 `in_library` 字段。

---

### 🌟 [v1.35.0-plus.14] - 2026-12-29

#### 🛠️ 修复 qBittorrent v5+ 添加种子误报拒绝
- **兼容 `TorrentsAddedMetadata` 返回值**：修复 `v1.35.0-plus.13` 中按旧版字符串 `'Ok.'` 校验 `torrents_add` 返回值，导致新版 `qbittorrent-api` + qBittorrent v5.x 返回 `{'success_count': 1, 'failure_count': 0, ...}` 时误判为拒绝添加的问题（同时保留对 `'Fails.'` 及 `failure_count > 0` 的失败拦截）。

---

### 🌟 [v1.35.0-plus.13] - 2026-12-29

#### 🛠️ 修复下载推送误判、补齐 qB 诊断日志与精简设置页
- **修复手动下载失败误标 `COMPLETE`**：修正 `wrapped_manual_dl` 里的状态兜底判断，推送失败时不再误报成功或修改订阅状态，并输出明确告警日志。
- **支持 qBittorrent 免密与返回值校验**：只要填写 URL 即可初始化客户端（支持局域网免验证模式），并严格校验 `torrents_add` 返回值，拒绝添加（如 `"Fails."`）时记录错误并返回失败。
- **补齐下载推送诊断日志**：种子下载失败或未找到可用下载器时，均输出带 `【下载推送】` 前缀的明确错误日志，方便在日志筛选中直接定位。
- **精简系统设置页**：默认对未配置 `GITHUB_ISSUE_REPO` / `GITHUB_TOKEN` 的用户隐藏 `GitHub Issue 监控` 页签（已配置环境自动显示，也可通过 `?cat=system&tab=github` 显式调出）。

---

### 🌟 [v1.35.0-plus.12] - 2026-12-29

#### 🛠️ 修复演员卡片名字被压缩省略
- **移除 `ActorCard` 姓名截断**：取消 `truncate` 省略号，改为允许完整换行显示（`break-words`）并适度收窄头像宽度（`w-24 sm:w-28`），保证任何窗口宽度下姓名完整可读。
- **演员网格改为最小宽度自适应列数**：`演员` 与 `搜索` 页的演员网格采用 `minmax(min(260px, 100%), 1fr)`，避免中等宽度窗口硬塞 3~4 列把姓名和操作按钮压挤变形；同时为 `搜索` 页影片网格补齐 `auto-rows-max`。

---

### 🌟 [v1.35.0-plus.11] - 2026-12-28

#### ✨ OTA 更新自动就绪刷新与设置页位置记忆
- **OTA 更新/回滚完成后智能轮询并自动刷新**：点击更新或回滚后显示重启等待状态条并锁定操作按钮，持续轮询 `/api/v1/ota/status` 直至新版本服务就绪后自动刷新页面，避免固定延时撞上重启 502。
- **设置页分类与子标签持久化到 URL 参数**：`系统设置` 页通过 `?cat=<category>&tab=<tab>` 同步当前位置，手动刷新或 OTA 自动刷新后均停留在原设置页。

---

### 🌟 [v1.35.0-plus.10] - 2026-12-28

#### 🛠️ 修复网格卡片压扁、进度条不显色与下载通知重复搜种
- **修复演员/上新/推荐/榜单/厂牌/热门/订阅/标签全部 8 个网格页卡片压扁截断**：移除 `<Card>` 外层的 `overflow-hidden`（保留在图片容器内部）并补充 `min-h-fit`，全部网格容器补充 `auto-rows-max`，彻底恢复卡片与头像正常高度。
- **修复巡检进度条不显色**：`频控与巡检` 与 `订阅` 页进度条填充改用显式内联尺寸与渐变背景（`#0ea5e9 → #10b981`），确保任何主题与浏览器下都清晰可见。
- **移除下载/完成通知阶段的重复全站搜种**：`app/main_core.py` 构造【开始下载 / 完成下载】通知上下文时显式传入 `include_pt_probe=False`，不再触发多余的 PT 站点二次探测，节省站点请求配额与防频控压力。

---

### 🌟 [v1.35.0-plus.9] - 2026-12-28

#### 🚀 极简 OTA 更新面板与定时检查/自动更新
- **新增定时检查与自动更新功能**：
  - 新增配置项 `OTA_AUTO_CHECK_ENABLE`（定时检查开关）、`OTA_AUTO_UPDATE_ENABLE`（自动热更开关）与 `OTA_CHECK_CRON`（默认每天 `04:00`），集成至 APScheduler 并在「任务」页注册可手动执行的「在线更新检查」任务。
  - 发现新版本且未开启自动更新时，自动推送 Telegram 提醒（同一版本去重）；开启自动更新时，兼容的纯 OTA 包自动下载校验并平滑重启生效，需换 Docker 镜像的大版本仅发提醒不强更。
- **精简重构 OTA 更新面板**：
  - 进入「设置 → 系统与扩展 → 在线热更新 (OTA)」即自动静默检查新版本，状态标签与确认弹窗改为大白话短句，技术信息收为页脚单行灰字。
  - 新增 4 个一键 Cron 预设按钮（每小时 / 每 6 小时 / 每 12 小时 / 每天 04:00），合并为「保存更新设置」一站式保存。

---

### 🌟 [v1.35.0-plus.8] - 2026-12-28

#### 🛠️ 前端滚动裁切修复与双平台更新日志解耦
- **修复固定视口下页面底部被截断/灰块遮挡问题**：
  - `Main` 容器补充 `min-h-0`，`html` 补充 `bg-background` 消除暗黑模式下超出一屏时的深灰底色断层。
  - 为 `频控与巡检`（`/rate-limit`）、`系统设置`（`/config`）、`系统日志`（`/logs`）、`定时任务`（`/task`）、`注意`（`/notice`）与 `账户`（`/profile`）补齐内部弹性滚动容器（`flex-1 min-h-0 overflow-y-auto`），完整呈现全部卡片与设置项。
- **修复影片卡片底部按钮溢出卡片边框与状态徽章换行**：`CodeCard` 底部操作栏（剧照/预告/退订/JP/编辑）改为紧凑自适应换行布局，`订阅中`/`已入库` 徽章禁止纵向折行，卡片补充 `overflow-hidden`。
- **修复演员卡片头像尺寸不统一**：`ActorCard` 头像容器固定正方形并顶部对齐裁切（`w-28 h-28 sm:w-32 sm:h-32 object-cover object-top`），避免个别竖图或封面兜底把卡片撑高 2~3 倍。
- **优化纯 OTA 发版速度**：新增 `arm64` 按文件 SHA256 增量 Cython 编译与缓存机制，仅重编实际改动的 `.py` 文件，纯前端或少量后端修复的发版耗时大幅缩短至数分钟。
- **双平台更新日志同步解耦**：`scripts/sync_docs.py` 将 Docker Hub 简介更新与 GitHub 公开仓 `README.md` 同步改为独立 `try/except`，并补充 HTTP 错误详情输出，单边失败不再阻断另一边同步。
- **纯在线 OTA 热更新包**：本版本未变更底层依赖与引导器，支持直接在 Web 设置页或 Telegram `/update` 一键平滑热更新。

---

### 🌟 [v1.35.0-plus.7] - 2026-12-28

#### 🚀 双架构 CI/CD 自动化发版与防变砖在线热更新 (OTA)
- **迁移至 GitHub Actions 双架构全自动打包**：支持 `linux/amd64` + `linux/arm64` 多阶段 Cython 加密编译（自动附带 Docker Hub Provenance & SBOM 安全校验），同时推送 Docker Hub 与阿里云镜像仓库并自动同步更新日志。
- **内置防变砖在线 OTA 热更新系统**：
  - Web「设置 → 系统与扩展 → 在线热更新 (OTA)」原生管理面板对接 `/api/v1/ota/{status,check,apply,rollback}`，支持版本/底座指纹查看、检查更新、一键热更（仅平滑重启 FastAPI，约 3~5 秒生效）、回滚上一版本/出厂底座及可选 `OTA_MIRROR_URL` GitHub 加速前缀。
  - Telegram Bot 原生支持 `/update`（检查/按钮热更/回滚）、`/update apply` 与 `/update rollback`。
  - 启动引导器 `app/main.py` 自动校验 `deps_hash`/`arch`/`py_abi`，并在热更新导入崩溃时自动回滚拉起。
- **全量整合近期增强**：完整包含 `v1.35.0-plus.4`（彻底脱敏与演员空头像兜底）、`v1.35.0-plus.5`（原生 React 19 七大分类重构，下线全部外挂脚本）及 `v1.35.0-plus.6`（TRAWL / FlareSolverr v1 原生兼容）。
- **过盾引擎拆分为独立 3 档配置**：`TRAWL_URL`（第一顺位）→ `FLARE_SOLVERR_URL`（第二顺位）→ `BYPASS_URL`（第三顺位），Web「设置 → 站点与刮削 → 全局代理与过盾」支持逐项独立测试与按优先级联合测试；CI Cython 构建启用 `-O1 -g0` 与 `arm64` 缓存复用以大幅提速双架构打包。

---

### 🌟 [v1.35.0-plus.6] - 2026-12-28

#### 🛡️ 原生兼容 TRAWL 与 FlareSolverr v1 过盾引擎
- **新增统一过盾客户端 `app/modules/ladysite/bypass.py`**：同时支持 **TRAWL**（`POST /v1` 与原生 `POST /scrape`）、**FlareSolverr v1** 与旧版 `CloudflareBypassForScraping`（`GET /html?url=...`），直连局域网/Docker 过盾服务不走全局 `PROXY`。
- **全站 4 大爬虫统一接入**：JavLibrary、AVBase、Jable、JavDB（保留 `javdb_limiter` 限流与 429 冷却）全部优先走 `FLARE_SOLVERR_URL`、失败自动回退 `BYPASS_URL`。
- **智能协议自动识别**：直接将 TRAWL / FlareSolverr 地址填入旧的 `BYPASS_URL` 时，遇到 `/html` 返回 404/405 会自动切换 `/v1` 协议并缓存。
- **新增测试接口与 UI**：新增 `POST /api/v1/test_bypass`；Web「设置 → 站点与刮削 → 全局代理与过盾」将 `TRAWL / FlareSolverr 地址` 置顶并新增「测试过盾连接」按钮。

---

### 🌟 [v1.35.0-plus.5] - 2026-12-28

#### 🧩 前端彻底原生化：下线全部外挂脚本与悬浮挂件
- **基于 React 19 + Vite + Tailwind + shadcn/ui 原生重构**：完整移除 `restore_translation.js` 悬浮挂件及 `/data/*.js` 运行时覆盖注入机制，启动时自动清理历史 Service Worker 缓存与残留引用。
- **新增侧边栏原生「频控与巡检」页面**（`/rate-limit`）：整合订阅巡检断点续搜控制台（暂停/继续/启动/停止/重置）、全站防频控状态监控与一键解封、PT 站实时滑动窗口遥测与诊断快照、策略参数与站点检索范围独立开关；订阅页同步新增实时进度条。
- **设置页重构为 7 大分类 + 二级子标签**：覆盖站点与刮削（PT 分站代理 / JavDB 图形验证码登录 / 全局过盾）、下载与网盘（qB / TR 独立开关与默认下载器）、媒体库（含可选 `EMBY_EXTERNAL_URL`）、通知与推送（5 话题分流 / 并行群组一键补建 / 内置推送格式模板编辑器 / 微信）、AI/翻译/MCP（一键修复异常翻译 & 自定义翻译提示词 / 独立 Agent 3 协议与两轮测试连接 / 对外 MCP 安全配置）、订阅与规则、系统与扩展（含 GitHub Issue 监控）。
- **原生增强搜索、卡片与日志页**：`Torrent` 支持主副标题分行、下载人数、体积自适应、已入库标记、详情与复制链接；`CodeCard` 内置 `JP` 按钮恢复日文原名；`Logs` 集成 9 大功能筛选、总行数统计与历史日志加载。
- **主题与体验优化**：补齐 `color-scheme: light dark` 与无障碍表单标签/密码显隐切换；右上角版本号链接修正为 `sloth2088/bytemuse/tags`。

---

### 🌟 [v1.35.0-plus.4] - 2026-12-28

#### 🔒 彻底脱敏与单层镜像重打包
- **移除硬编码地址并改为可选配置**：新增 `EMBY_EXTERNAL_URL`（默认留空，可在 Web 设置页 Emby 栏配置；未配置时不替换播放链接），并清除全部历史硬编码私有反代地址（改用用户通用 `PROXY` 直连）；示例话题 ID 改为通用占位符。
- **单层压平镜像**：彻底重建为单层镜像并清理旧历史标签，确保镜像层中不残留任何旧版本敏感字符串。

#### 🎭 演员无头像自动兜底与回填
- **新人演员头像兜底**：当 AVBase 未提供演员头像（`image_url` 为空）时，自动从该演员单人作品（优先）或参演作品中选取封面图作为兜底头像。
- **历史空头像自动回填**：`fill_lack_actors` 与 `fill_lack_actors_by_list` 在同步演员时自动检测并回填库内 `photo` 为空的已有记录。

---

### 🌟 [v1.35.0-plus.3] - 2026-12-25

#### 🩹 热修复：Cython 嵌套 Pydantic 模型 `ForwardRef` 报错
- **修复 PT 搜种 `EnhancedTorrent` 构造异常**：为 `main_core.py` 中函数内嵌套定义的 `EnhancedTorrent`（及 `JavdbCaptchaLoginRequest`）显式调用 `update_forward_refs(...)`，彻底解决 Cython 编译后 `Optional[int]` / `Optional[str]` 变成未解析 `ForwardRef` 导致 M-Team / NicePT / 肉丝搜到种子时抛 `ConfigError` 误返回 `0 个种子` 的问题。

---

### 🌟 [v1.35.0-plus.2] - 2026-12-25

#### 🐙 GitHub Issue 24 小时增量监控与 Telegram Bot 全流程处理
- **可选配置项（零硬编码）**：新增 `GITHUB_ISSUE_REPO`、`GITHUB_TOKEN`（敏感字段不回传前端、留空不覆盖）与 `GITHUB_ISSUE_CHECK_CRON`（默认 `*/30 * * * *`），未配置时完全静默零侵入。
- **增量监控引擎**：新增 `app/modules/github_issues.py`，状态持久化至 `/data/github_issue_monitor.json`；首次初始化静默建立基线不刷屏，后续仅在发现新 Open Issue 或外部新评论（自动过滤仓库所有者自评）时向 Telegram 主私聊推送卡片与快捷操作按钮。
- **Telegram `/issue` 指令与按钮回调**：支持 `/issue`（列表）、`/issue <编号>`（详情）、`/issue reply <编号> <内容>`、`/issue close/reopen <编号> [附言]`、`/issue check`（立即巡检），以及 `查看详情` / `关闭 Issue` / `重新打开` / `立即巡检` 内联按钮（严格白名单鉴权）。
- **Agent / MCP 新增 4 个工具**：`list_github_issues`、`view_github_issue`（纳入 MCP 只读白名单，只读 `24/38`）、`comment_github_issue`、`close_github_issue`；支持在 Telegram 直接用自然语言查询、回复或关闭 Issue。
- **Web 设置页新增配置面板**：在【设置】新增「🐙 GitHub Issue 监控与 Bot 处理」卡片，支持保存仓库/Cron/最小权限 PAT 及一键触发巡检。

---

### 🌟 [v1.35.0-plus.1] - 2026-12-25

#### 🚀 完整同步官方原版 v1.35.0 全部 4 项更新
- **BT 磁力下载保留外挂字幕**：在 `downloadclient/__init__.py` 新增 `is_subtitle_file` 白名单（支持 `.srt`/`.ass`/`.ssa`/`.vtt`/`.webvtt`/`.sub`/`.idx`/`.sup`/`.mks` 等 18 种格式，不区分大小写），qBittorrent、Transmission 与迅雷按最小体积过滤广告小文件时自动放行外挂字幕。
- **Agent 原生 Google Gemini 接口**：新增 `app/agent/gemini.py` 与公共 `app/agent/sse.py`（Anthropic 同步复用），`config.py` 新增 `AGENT_GEMINI_URL` / `AGENT_GEMINI_MODEL` / `AGENT_GEMINI_API_KEY`，支持 `/api/v1/agent/models` 拉取 Gemini 模型列表及 Web 面板独立配置；同时修复多轮工具调用消息透传，完整保留并行调用顺序与 `thoughtSignature`。
- **Agent「测试连接」升级与 Nginx 超时对齐**：新增 `POST /api/v1/agent/test-connection` 两轮只读 `connection_probe` 工具调用探针（单轮超时 60s，建连超时自动重试 1 次），明确区分建连超时、代理/证书错误、读超时与 HTTP 429 限流；内置 `nginx.conf` 同步为该接口单独配置 `180s` 读取超时。
- **对外 MCP 服务安全加固与只读模式**：`MCP_ENABLE` 默认关闭并停用 `SECRET_KEY` 鉴权，改用独立 `MCP_API_KEY`（`GET /api/v1/config/mcp-key`、`secrets.compare_digest` 校验、支持 `Bearer` / `X-API-KEY` / `?apikey=`）及 `MCP_READ_ONLY` 默认只读工具白名单；补齐 `Origin` 来源校验（Nginx `Host` 改为 `$http_host` 保留端口）、MCP 协议版本校验及严格 JSON-RPC 2.0 请求/通知规范；Web 设置页新增「对外 MCP 服务安全配置」卡片支持一键生成/重置密钥、测试连接与复制 `mcpServers` 客户端配置。

---

### 🌟 [v1.34.1-plus.2] - 2026-12-25

#### 🛡️ 4 层 PT 零做种死种拦截
- **全站适配器 + 入口层协同拦截**：在 M-Team、肉丝（API Key / Cookie 双模）、NicePT、PTT 适配器以及 `services.search_torrents`、`find_torrent`、`download_torrent` 硬门禁中过滤 `seeders <= 0` 的 PT 死种（保留 BT / JavDB 磁链，避免误杀未提供做种数的磁力资源）。

#### 🔎 东京热无连字符番号、JavDB 大小写兼容与订阅核验
- **东京热 `kXXXX` / `nXXXX` 番号解析**：识别 `k1179`、`n1234`、`tokyo-hot-k1179` 等无连字符番号（不再误插横杠为 `K-1179`），种子标题提取同步兼容。
- **JavDB 大小写不敏感匹配**：API 搜索 `crawler_api` 与网页搜索 `html_to_detail_url` 统一忽略大小写匹配。
- **杜绝假订阅成功与重复空刮**：无种自动订阅及「加入订阅」按钮均核验真实返回值并二次查库确认；元数据未命中时如实提示并跳过空卡片重复刮削。
- **Agent 精确查订阅**：`query_subscribes` 新增 `keyword` 与 `limit` 参数，避免订阅数过多时列表被截断。

#### 🧵 Telegram 转发图文与引用回复自动识别番号
- **引用 / 跨频道引用裸指令识别**：支持引用消息（`quote` / `external_reply` / `reply_to_message`）后直接发送 `下载`、`洗版`、`查片`、`订阅` 或 `/find`、`/info`（含「帮我下载」「下载这个」等口语变体），自动提取番号执行，并将引用上下文透传给 Agent。
- **转发图文卡片自动选种**：放开接收 `photo`、`video`、`document`、`animation` 的 `caption` 与隐藏超链；识别到单个番号直接弹出选种求片，多番号弹出快捷按钮选择，排除 `8KVR` / `1080P` / 日期 / 模型名等干扰词。

#### 🌸 `/av` 女优档案与 `/daily` 推荐优化
- **`/av` 崩溃修复与中文译名映射**：修复本地兜底误用 `Code.id` / `Code.image` 及 `primary.meta` 为 `None` 导致的报错与异常消息二次转义；新增中文译名经维基跨语言链接自动映射日文原名，并补齐维基基础参数兜底。
- **`/daily` 避开已订阅 & 按钮实时同步**：「今晚看点啥」优先过滤已订阅影片，缺失标签时自动以 JavDB 标签兜底；`/daily` 与 `/info` 卡片及按钮实时反映 `SUBSCRIBE` 状态，点击订阅后原地刷新为 `✅ 已在订阅`。

#### 🌐 AI 短标题翻译防误杀
- **取消 `< 5` 字一刀切拦截**：仅在简介 `< 10` 字，或原文 ≥20 字但译文被截短至 `< 4` 字时触发过短拦截（保留空输出、拒答话术与日文假名残留检测），日志输出具体拦截原因与长度。

---

### 🌟 [v1.34.1-plus.1] - 2026-12-18

#### 🚀 同步上游 v1.33.0 ~ v1.34.1 核心协议与特性
- **JavDB `JD2` 新版签名协议与设备自动注册（对齐原版 `1.34.1`）**：升级至 HMAC-SHA256 `JD2` 请求签名（App `1.9.44` / `Dart/3.14`），首次自动向 `/api/v2/devices` 注册设备凭据并持久化至 `/data/javdb-device.json`，遇到 `DeviceExpired` 自动重试；全面解决 JavDB 接口升级导致的「請更新 App 到最新版本後再試」报错。
- **JavDB App API 图形验证码登录与全局限流**：设置页自动展示图形验证码，人工输入登录后直接签发正式 App API JWT（兼容旧 Token 与网页 Cookie 兜底）；新增 `JAVDB_MIN_INTERVAL`（默认 3 秒）、`429 Retry-After` 冷却及 `JAVDB_MAGNET_ENABLED` 磁链源开关。
- **Agent 独立配置与 Anthropic / Claude 协议支持**：支持在设置页选择 `openai` 或 `anthropic`（原生 `/v1/messages`）并独立配置网关、密钥与模型，与标题翻译模型彻底解耦。

#### 🛡️ 同影片不同版本下载防覆盖（智能目录隔离）
- **冲突感知与自动隔离保存**：推种至 qBittorrent / Transmission 前解析 `.torrent` 顶层目录/文件名（`info.name`），并与下载器全量任务及历史记录比对。
- **零侵入保辅种**：无撞名冲突时照旧写入原下载目录，不影响 `iyuuplus` 等辅种工具；检测到同名目录/文件或同番号异版本冲突时，自动隔离至 `<下载目录>/versions/<番号_版本标签_站点_hash前8位>/`，并针对隔离任务关闭 qBittorrent 自动管理（`use_auto_torrent_management=False`）防止路径被覆盖回默认目录。

#### 🧵 Telegram 私聊话题 & 超级群并行话题分流全链路
- **5 类事件独立话题分流**：支持为「开始下载」「完成下载」「订阅上新」「榜单推荐」「即时选种」分别配置 `message_thread_id`，支持私聊话题与超级群并行推送；失效话题自动降级至默认区防止通知丢失。
- **群组与指令完善**：新增 `/topic`（查看/自动改名话题）与 `/topic init`（一键创建 5 个标准群组话题并落盘生效）；修复群聊 `@Bot` 指令解析与非白名单静默防刷屏。

#### 🌸 女优全息档案 `/av` 全面增强
- **信息补齐与日文爱好转中文**：补全血型、爱好（AVBase 优先、维基百科兜底，词典 + LLM 自动转简体中文）、精确出道年月与活跃时间（自动识别引退并防跨界出道误判）。
- **出道作与引退作精准匹配**：优先从 AVBase 末页提取真实出道作；对已引退女优通过官方 `引退作品` 标签优先 + 引退年份二分定位商业单体作（自动排除 BEST 合集与预告作）精准展示 `🏁 引退作品`，现役女优零额外耗时。
- **Telegram 1024 上限不含超链接**：自适应裁剪与 `safe_html_truncate` 按实体解析后的纯可见字符数计数（不计 `<a href>` URL 与标签），超长按标签/实体原子切分，防止截断 `&amp;` 实体或破坏标签闭合。

#### ⚡ PT 防频控深化与细节修复
- **按站点独立间隔锁与 `429 Retry-After`**：为 M-Team、NicePT、肉丝引入独立防撞车间隔锁，完整解析 HTTP `429 Retry-After` 进入全局冷却。
- **高频误判修复**：修复手动搜种误弹站点频控横幅、修复报错含十六进制内存地址 `429` 误触发限流、修复 `FC2-XXXX` / `FC2-PPV-XXXX` 番号识别与候选种子序号显示。

---

### 🌟 [v1.32.0-plus.1.3] - 2026-12-02

#### ⚙️ 下载器生态升级与自由调度
- **原生兼容 qBittorrent v5.2+**：升级内置 `qbittorrent-api` 至 `2026.11.0`，解决 qBittorrent v5.2.x 登录返回 `HTTP 204` 导致连接失败的兼容问题。
- **独立启用开关与默认下载器二选一**：在 Web 设置页【qBittorrent】与【Transmission】页签中各自新增「启用」开关与「默认下载器」单选，保留两端配置且不重复下载。

#### 🤖 Telegram Bot 极速交互与选种体验升级
- **极速选种响应**：搜到种子后先在上方发送档案占位消息并**立即**输出可点击的种子清单，后台异步组装档案后原地编辑补全；取消 120 秒超时限制，支持连续多选下载。
- **下载推送占位回执**：点击序号下载后先发送占位提示，推入下载器成功或失败后原地编辑更新状态。
- **在库洗版与精准标记**：已入库影片自动列出可洗版候选种子；种子文件大小与媒体库本地文件一致时自动标注 `✅ 在库`。
- **详情直达链接**：候选种子列表中的站点名称升级为对应种子详情页超链接。
- **智能搜种避让**：Bot 触发即时搜种时自动暂停后台订阅巡检，搜索完成等待防频控安全间隔后再自动恢复。

#### ⚡ 评分、标签与 AI 翻译优化
- **三方评分体系完善**：JavLibrary 评分统一折算为 5 分制（保留 2 位小数）；修复 DMM 评分误匹配日文页面库存/收藏上限提示的问题。
- **元数据并发抓取与内存缓存**：`get_movie_ratings` 改为三路并发抓取；`get_movie_meta_context` 新增 5 分钟 TTL 内存缓存并优先复用库内中文简介（强制繁转简）。
- **AI 翻译与标签修复**：仅在译文返回前剥离开头引导语前缀；补全各类点号标签切分与 `#` 标签英文句点兜底清理。

#### 🔐 JavDB 登录体验与报错透传
- **官方报错原样透传**：`/api/v1/test_javdb` 完整透传官方账号封禁、频率限制及登录异常详情。
- **设置页账号保存与登录状态**：修复更换 JavDB 账号点击保存不生效的问题，新增独立登录按钮与已登录账号名称展示。

---

### 🌟 [v1.32.0-plus.1.2] - 2026-11-15
- 逆向打通 JavDB 客户端 Sessions 登录鉴权体系，支持 JWT Token 自动申请与静默刷新。
- Web 前台设置页增加 JavDB 账号密码输入与【⚡ 测试连接】实时反馈按钮。

### 🌟 [v1.32.0-plus.1.1] - 2026-11-09
- Telegram Bot 全息交互矩阵（`/info`、`/av`、`/daily`、`/queue`、`/find`）及 PT 站点防封保护、18 秒强超时熔断与断点续搜。