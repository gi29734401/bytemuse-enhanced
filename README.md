# Byte-Muse 魔改增强版 (Enhanced Edition)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-sloth2088%2Fbytemuse-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/sloth2088/bytemuse)
[![Version](https://img.shields.io/badge/version-v1.34.1--plus.1-blue.svg)](https://hub.docker.com/r/sloth2088/bytemuse/tags)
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