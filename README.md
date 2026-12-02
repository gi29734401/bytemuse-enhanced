# Byte-Muse 魔改增强版 (Enhanced Edition)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-sloth2088%2Fbytemuse-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/sloth2088/bytemuse)
[![Version](https://img.shields.io/badge/version-v1.32.0--plus.1.3-blue.svg)](https://hub.docker.com/r/sloth2088/bytemuse/tags)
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