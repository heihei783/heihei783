<div align="center">

# 你好，我是 heihei783 👋


[![Email](https://img.shields.io/badge/邮件-2423848119@qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:2423848119@qq.com)
[![GitHub](https://img.shields.io/badge/heihei783-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/heihei783)
[![Stars](https://img.shields.io/github/stars/heihei783?style=flat-square&label=%E6%94%B6%E8%8E%B7%E6%98%9F%E6%98%9F&color=f5a623)](https://github.com/heihei783?tab=repositories)

</div>

---

## 🧭 关于我

- 🎓 在**重庆邮电大学**读书。
- 🧱 主攻**后端**：Go（Gin / GORM）写业务与实时通信。
- 🤖 兼顾**AI Agent 工程化**：规划 → 调度 → 工具调用 → 结果验证 → 可回放的 Trace，而不只是「套一层聊天框」。
- 🖥️ 也做**前端与跨端**：React + TypeScript + Capacitor 打包 Android / Web，本地优先（SQLite / 端侧直连）而不是「什么都丢给服务器」。


---

## 🚀 精选项目

### 🐍 LightMe · 会陪伴、能规划、可执行、可追踪的桌面 Agent

<p align="center">
  <img src="https://raw.githubusercontent.com/heihei783/lightme/main/data/images/%E9%A1%B9%E7%9B%AE%E6%88%AA%E5%9B%BE/%E4%B8%BB%E9%A1%B5.png" alt="LightMe 主界面" width="92%" />
</p>

把 **Live2D 桌面陪伴** 和 **可用的 AI Agent** 放在同一个应用里：Planner 生成带依赖与验收条件的子任务，Scheduler 按 DAG 就绪状态调度 Worker，真实执行搜索、文件、Python、Shell、浏览器操作，聊天页实时展示执行卡片、工具调用与证据，支持失败重试、局部重规划、跨轮记忆、知识库问答、可打断语音与口型联动。

`Python 3.12+ · FastAPI · LangGraph · Live2D · Apache-2.0` → [**查看仓库**](https://github.com/heihei783/lightme)

### 📒 GoNote · 本地优先的星空账本，账单和笔记都不上云

<p align="center">
  <img src="https://raw.githubusercontent.com/heihei783/GoNote/main/docs/screenshots/mobile-dashboard-zh.png" alt="GoNote 笔记首页" width="24%" />
  <img src="https://raw.githubusercontent.com/heihei783/GoNote/main/docs/screenshots/mobile-ledger.png" alt="GoNote 记账看板" width="24%" />
  <img src="https://raw.githubusercontent.com/heihei783/GoNote/main/docs/screenshots/mobile-ai.png" alt="GoNote AI 助手" width="24%" />
</p>

把**记账**、**私密笔记**和**AI 助手**塞进同一个 Android / Web 应用，所有数据只落在本机 SQLite：没有登录注册、没有自建数据库、不强制上云。`.xlsx / .xls / .csv / .json / .txt` 账单直接导入（兼容微信、支付宝导出，自动识别转账收入并过滤余额宝、零钱通这类内部划转），支持周 / 月 / 年收支趋势与「支出分类去处 / 收入分类来源」双饼图；AI 助手端侧直连 DeepSeek / OpenAI / Claude / Gemini / Kimi / 通义 / 智谱等厂商，实时刷新推理过程与工具调用进度，能拍张小票直接记账，也能在对话里渲染交互式图表。

`React 19 · TypeScript · Vite · Capacitor 8 · SQLite · TailwindCSS` → [**查看仓库**](https://github.com/heihei783/GoNote) ｜ [**下载 APK**](https://github.com/heihei783/GoNote/releases)

### 🎧 saku music · 一套归一化接口，接住三家音乐平台

<p align="center">
  <img src="https://raw.githubusercontent.com/heihei783/saku_music/main/docs/screenshots/console-search.png" alt="saku music 网关控制台" width="92%" />
</p>

网易云、QQ 音乐、酷狗的字段差异全部收进一层归一化领域模型，后端按 `transport → service → domain → platform → infra` 五层单向依赖，三个接口面刻意分开：**Meting 兼容层**（`/meting`、`/api.php`，可直接顶掉现成的 PHP 部署）、**归一化层**（`/api/v1/*`：搜索、我喜欢的音乐、歌单、SSE 扫码登录推送）、**原始转发层**（`/api/<provider>/*`，网易云 459 条路由全部可用，不必等适配器补齐）。登录态集中在网关一个会话里（cookie `saku_sid` / `X-Session-Id` / Bearer 三选一），客户端永远碰不到 `MUSIC_U` 这种凭据；落盘防抖，扫码完立刻重启也不掉登录。自带零构建的 `saku studio` 播放器：跨平台收藏合并去重、发现页、同步歌词、128k / 320k / FLAC 音质切换、下载到本地目录、酷狗概念版每日 VIP 自动领取。

`Go 1.24+ · 五层架构 · SSE · Meting 兼容 · Node sidecar 托管` → [**查看仓库**](https://github.com/heihei783/saku_music)

### 其余项目一览

| 项目 | 技术栈 | 一句话 |
| :--- | :--- | :--- |
| 🦀 [**save_life_time**](https://github.com/heihei783/save_life_time) ⭐2 | `Rust` `Axum` `Docker` | 重邮畅课签到服务：CAS 多账号会话、摄像头扫二维码、数字码与雷达定位签到，`/data` 持久化 + 一键部署 |
| 🧩 [**astrbot_plugin_who_is_who**](https://github.com/heihei783/astrbot_plugin_who_is_who) ⭐2 | `Python` `AstrBot` | 群聊上下文增强：让 AI 分清「谁在说话、在说谁」，自动学习称呼与关系|
| 💬 [**chat-room**](https://github.com/heihei783/chat-room) | `Go` `Gin` `GORM` `WebSocket` `Redis` | 从零写完的 IM 学习项目：邮箱验证码、群聊私聊、在线状态、站内通知、文件上传、断线重连 |
| 📝 [**blog-system**](https://github.com/heihei783/blog-system) | `Go` | 个人博客后端完整代码，`cmd / internal / pkg` 标准分层 |
| ✅ [**todo_api**](https://github.com/heihei783/todo_api) | `Go` `REST` | 功能完整的 Todo REST API：统一响应、分页、统计、自描述文档 |
| 🎭 [**live2d-ai**](https://github.com/heihei783/live2d-ai) | `Python` `JavaScript` `Docker` | 网页端 Live2D + AI 对话，前后端一体、容器化部署 |
| 📚 [**rag-agent**](https://github.com/heihei783/rag-agent) | `Python` `Chroma` | 检索增强 Agent 实践：`agent / rag / prompts / utils` 分层落地的 RAG 骨架 |
| 🧰 [**JuanNiang-Plugins**](https://github.com/heihei783/JuanNiang-Plugins) | `Lua` `Go` `HTML` | JuanNiang-Neo 插件仓库：CLI 脚手架、`jn.lua` SDK、元数据分片与严格的分支 / PR 规范 |

---

## 🧰 技术栈

**语言**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**后端与数据**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=gin&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**前端与跨端**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**AI 与工程化**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20%2F%20Chroma-6E4AFF?style=flat-square&logo=databricks&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 📈 我的 GitHub

<div align="center">

<img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=heihei783&theme=tokyonight" alt="GitHub 概览" />

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=heihei783&theme=tokyonight" alt="提交统计" /><img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=heihei783&theme=tokyonight" alt="主力语言" />

</div>


---


欢迎交流 **Go / Rust 后端实践**、**Agent 的规划与调度**、**Live2D 桌宠**，或者单纯来要一个能省命的脚本。

- 📮 邮箱：**2423848119@qq.com**
- 🐛 Bug / 想法：直接在这些仓库里开 Issue


<div align="center">
<br />



</div>
