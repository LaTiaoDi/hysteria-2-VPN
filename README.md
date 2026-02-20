<div align="center">

# 🌶️ 辣条云

**高速稳定的网络加速服务 · 基于 Hysteria2 协议**

[![Website](https://img.shields.io/badge/官网-latiaodi.com-orange?style=for-the-badge&logo=safari)](https://latiaodi.com)
[![Protocol](https://img.shields.io/badge/协议-Hysteria2-blue?style=for-the-badge)](https://hysteria.network)
[![Platform](https://img.shields.io/badge/平台-iOS%20%7C%20Web-green?style=for-the-badge)](https://latiaodi.com)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**[立即使用](https://latiaodi.com) · [iOS 下载](#ios-客户端) · [使用教程](#快速开始) · [套餐价格](https://latiaodi.com)**

</div>

---

## 什么是辣条云？

辣条云是一款基于新一代 **Hysteria2** 协议的高速网络加速工具，提供低延迟、高带宽、抗封锁的网络访问体验。无论是访问 Google、YouTube、ChatGPT、Twitter/X、GitHub，还是日常流媒体、远程办公，辣条云都能提供稳定流畅的连接。

> 官网：**[https://latiaodi.com](https://latiaodi.com)**

---

## ✨ 核心特点

| 特性 | 说明 |
|------|------|
| 🚀 **极速连接** | 基于 Hysteria2 / QUIC 协议，比传统 VPN 快数倍 |
| 🔒 **安全加密** | 全程 TLS 1.3 加密，流量混淆，防审查防封锁 |
| 📱 **多端支持** | iOS 原生客户端 + Web 订阅，随时随地使用 |
| 🌍 **多节点覆盖** | 香港、新加坡、美国等多地区高速节点 |
| ⚡ **智能路由** | 自动选择最优节点，无需手动切换 |
| 📊 **流量管理** | 实时流量统计，清晰掌握用量 |
| 🔄 **自动续费** | 免费套餐自动续期，付费套餐到期提醒 |
| 💬 **中文支持** | 全中文界面，简单易用 |

---

## 📱 iOS 客户端

辣条云提供原生 iOS App，支持一键连接，无需复杂配置。

- **系统要求**：iOS 17.0 及以上
- **下载地址**：[https://latiaodi.com](https://latiaodi.com)
- **特性**：
  - 基于 sing-box 内核，兼容性强
  - 支持 Hysteria2 / VLESS / VMess 等多种协议
  - 后台保持连接，自动重连
  - 一键导入订阅链接

---

## 🌐 支持访问的服务

辣条云可用于访问（但不限于）以下服务：

**搜索与生产力**
- Google、Gmail、Google Drive、Google Docs
- ChatGPT / OpenAI、Claude、Gemini
- Microsoft 365、OneDrive

**社交与通讯**
- Twitter / X、Facebook、Instagram、Threads
- Telegram、WhatsApp、Discord
- Reddit、Quora

**视频与娱乐**
- YouTube、Netflix、Disney+、HBO Max
- Twitch、Spotify、Apple Music

**开发与技术**
- GitHub、GitLab、Stack Overflow
- npm、Docker Hub、PyPI

---

## 🛠️ 技术架构

本项目是辣条云服务的完整后端面板，采用现代化技术栈构建：

### 后端
- **NestJS** + TypeScript — 高性能 API 服务
- **Prisma** + PostgreSQL — 数据持久化
- **Redis** — 流量缓存与实时统计
- **JWT** + Refresh Token — 安全认证体系

### 前端
- **React 18** + TypeScript + Vite
- **Tailwind CSS** + shadcn/ui — 现代化 UI
- **TanStack Query** — 数据请求管理

### 节点侧
- **Hysteria2** — 核心代理协议（基于 QUIC/UDP）
- **Node Agent** — 节点流量上报与状态监控
- **自动化部署脚本** — 一键部署节点

### 客户端
- **iOS (Swift / SwiftUI)** — 原生 iOS 应用
- **sing-box / libbox** — VPN 内核

---

## 📂 项目结构

```
Spicy-Stick-Cloud/
├── apps/
│   ├── api/          # NestJS 后端 API
│   ├── web/          # 用户前端面板
│   └── admin/        # 管理员后台
├── apps/ios/         # iOS 原生客户端
├── agent/
│   └── hysteria-agent/  # 节点 Agent（流量上报）
├── docker/           # Docker 部署配置
└── prisma/           # 数据库 Schema
```

---

## 🚀 快速开始

### 环境要求

- Node.js >= 18
- pnpm >= 8
- PostgreSQL 15+
- Redis 7+

### 本地开发

```bash
# 1. 克隆仓库
git clone https://github.com/LaTiaoDi/Spicy-Stick-Cloud.git
cd Spicy-Stick-Cloud

# 2. 安装依赖
pnpm install

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 填写数据库、Redis、JWT 密钥等

# 4. 初始化数据库
pnpm db:push

# 5. 启动开发服务器
pnpm dev
```

访问地址：
- 用户前端：http://localhost:5173
- 管理后台：http://localhost:5174
- API 文档：http://localhost:3000/docs

### Docker 部署

```bash
cd docker
cp .env.example .env
# 编辑 .env
docker-compose up -d
```

### 节点部署

```bash
# 一键部署 Hysteria2 节点 + Agent
bash agent/hysteria-agent/scripts/deploy.sh <节点IP>
```

---

## 📖 功能模块

### 用户系统
- 邮箱注册 / 登录
- 邀请码注册，支持多级分销
- JWT 双 Token 认证（Access + Refresh）

### 套餐与订阅
- 免费套餐（注册自动获得，到期自动续期）
- 付费套餐（按流量 / 按时间）
- 节点分组权限控制（不同套餐访问不同节点）

### 节点管理
- 节点增删改查，支持分组
- 自动生成 Hysteria2 / VLESS 订阅链接
- 节点流量倍率配置

### 流量统计
- 实时流量同步（每 5 分钟写库）
- 用户维度流量面板
- 流量超限自动断开

### 分销系统
- 邀请码 / 兑换码
- 佣金比例配置
- 邀请记录追踪

---

## 🔑 关键词

`科学上网` `翻墙` `VPN` `代理` `加速器` `Hysteria2` `sing-box`
`iOS VPN` `机场` `订阅` `节点` `香港节点` `新加坡节点`
`ChatGPT加速` `YouTube加速` `Google加速` `Netflix解锁`
`高速稳定` `低延迟` `抗封锁` `QUIC协议`

---

## 🤝 联系我们

- **官网**：[https://latiaodi.com](https://latiaodi.com)
- **客服**：访问官网在线咨询

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源。

---

<div align="center">

**[🌶️ 立即访问辣条云官网](https://latiaodi.com)**

*稳定 · 快速 · 安全 · 简单*

</div>
