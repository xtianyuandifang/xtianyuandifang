<div align="center">

# 🛰️ XP Automation

**一组运行在 GitHub Actions 上的自动化脚本集合**

[![Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)](https://github.com/xtianyuandifang/xp/actions)
[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![Keepalive](https://img.shields.io/badge/Keepalive-Weekly-8A2BE2?style=flat-square)](./.github/workflows/keepalive.yaml)

</div>

---

## ✨ 功能一览

| 模块 | 说明 | 触发 | 状态 |
|:---|:---|:---|:---:|
| 🎮 **光遇自动任务** | 跑图 / 每日任务 / 献祭 / 无翼适配 | 每天 02:04 (UTC+8) | ![main](https://img.shields.io/badge/-main.yml-2ea44f?style=flat-square) |
| 📖 **禁漫签到** | 每日自动签到，时区对齐 UTC+8 | 每天 01:00 (UTC+8) | ![jm](https://img.shields.io/badge/-jm--checkin.yml-ff69b4?style=flat-square) |
| 🐕 **看门狗** | 检测定时任务是否漏跑，自动补触发 | 每 9 小时 | ![watch](https://img.shields.io/badge/-watchdog.yml-orange?style=flat-square) |
| 💓 **仓库保活** | 每周自动提交，防止 workflow 被停用 | 每周日 08:00 (UTC+8) | ![keep](https://img.shields.io/badge/-keepalive.yaml-8a2be2?style=flat-square) |
| 🧹 **历史清理** | 手动清理 Actions 运行记录，支持按状态筛选 | 手动 | ![clean](https://img.shields.io/badge/-cleanup--runs.yml-6e7781?style=flat-square) |

---

## 🚀 快速开始

### 1. Fork 本仓库

点右上角 **Fork**，在你自己的账号下创建副本。

### 2. 配置 Secrets

进入 **Settings → Secrets and variables → Actions → Secrets**，按需添加：

| Secret | 用途 | 用于 |
|:---|:---|:---|
| `ACCOUNT_EMAIL` | 光遇平台登录邮箱 | `main.yml` / `watchdog.yml` |
| `ACCOUNT_PASSWORD` | 光遇平台登录密码 | `main.yml` / `watchdog.yml` |
| `JM_USERNAME` | 禁漫天堂用户名 | `jm-checkin.yml` |
| `JM_PASSWORD` | 禁漫天堂密码 | `jm-checkin.yml` |
| `MONITOR_TOKEN` | 看门狗 PAT（`actions:read` 权限） | `watchdog.yml` |

### 3. 配置 Variables（可选）

进入 **Settings → Secrets and variables → Actions → Variables**，按需添加：

| Variable | 默认值 | 作用 |
|:---|:---:|:---|
| `CLEANUP_ON_SCHEDULE` | `false` | 定时触发清理（用于 `cleanup-runs.yml`） |

### 4. 手动触发测试

进入 **Actions**，选择对应 workflow，点 **Run workflow** 验证配置是否正确。

---

## 🧩 模块详解

<details>
<summary><b>🎮 光遇自动任务</b> <code>main.yml</code> + <code>run.py</code></summary>

- 每日自动登录光遇平台，批量执行账号任务
- **献祭日**按北京时间判定（每周三）
- **无翼账号**自动跳过献祭
- **封禁账号**自动识别并跳过（支持解封时间判断）
- 失败账号自动记录，由看门狗重试
- 验证码 OCR 自动识别，失败自动重试

</details>

<details>
<summary><b>📖 禁漫签到</b> <code>jm-checkin.yml</code> + <code>checkin.py</code></summary>

- 每日自动签到，时区统一 UTC+8
- 服务端判定是否已签到，避免重复
- 登录 / 签到失败自动重试 3 次

</details>

<details>
<summary><b>🐕 看门狗</b> <code>watchdog.yml</code></summary>

- 定时检查 `main.yml` / `jm-checkin.yml` 是否在最近 24 小时运行
- 若漏跑，自动 `workflow_dispatch` 补触发
- 同时负责重试 `failed_tasks.json` 中的失败账号

</details>

<details>
<summary><b>💓 仓库保活</b> <code>keepalive.yaml</code></summary>

- GitHub Actions 若 60 天无活动会自动停用
- 每周自动更新 `keepalive.txt` 并提交，保持仓库活跃

</details>

<details>
<summary><b>🧹 历史清理</b> <code>cleanup-runs.yml</code></summary>

- **纯手动**触发，不参与定时
- 三种清理模式：`每个 workflow 各自保留` / `只清理指定 workflow`
- 按状态筛选：成功 / 失败 / 取消 / 跳过等
- 支持 `retain_days=0` 全删（保留正在运行的）
- 并发数、保留条数、删除天数均可自定义

</details>

---

## 📁 目录结构

```
.
├── .github/workflows/
│   ├── jm-checkin.yml       📖 禁漫签到
│   ├── main.yml             🎮 光遇自动任务
│   ├── watchdog.yml         🐕 看门狗
│   ├── keepalive.yaml       💓 仓库保活
│   └── cleanup-runs.yml     🧹 历史清理（手动）
├── checkin.py               📖 签到脚本
├── run.py                   🎮 光遇脚本
├── keepalive.txt            💓 保活时间戳（自动生成）
└── README.md
```

---

## ⚠️ 免责声明

> 本项目仅供**个人学习与自动化技术研究**使用。
>
> 使用本脚本可能违反相关平台的服务条款，由此产生的一切后果（包括但不限于账号封禁、数据丢失）由使用者**自行承担**。
>
> 请勿将本项目用于任何商业用途。若你不同意上述条款，请立即停止使用。

---

<div align="center">

**Made with ❤️ for automation**

</div>