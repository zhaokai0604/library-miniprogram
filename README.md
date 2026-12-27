# 图书定位与巡架小程序

**高校图书定位与馆藏盘点微信小程序（Library Book Location & Inventory Mini Program）**

![Taro 4.1.9](https://img.shields.io/badge/Taro-4.1.9-1296DB?logo=react&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Zustand](https://img.shields.io/badge/State-Zustand_4-764ABC)
![Platform](https://img.shields.io/badge/Platform-WeChat_Mini_Program-07C160?logo=wechat&logoColor=white)

面向高校图书馆场景的图书定位与馆藏盘点微信小程序（小程序内显示名称：**图书定位盘点**），基于 **Taro 4 + React 18 + TypeScript + Zustand** 构建，覆盖读者检索、馆员扫码上架、单格巡架与书库盘点全流程。

---

## 核心功能

底部导航包含：**首页** · **上架** · **巡架** · **我的**。

- **读者端**
  - 按书名、作者、索书号或册条码快速检索，支持扫码查询逐册状态与所在格位。
- **馆员端**
  - **扫码上架**：扫描或选定真实格位（支持规范格位二维码，如 `SX0310101011A012`）完成上架，支持批量暂存与提交。
  - **单格巡架**：核验应有、借出与应在架册数，结算时自动识别漏放、错放与账外异常并支持处置。
  - **书库盘点**：接收管理端下发的盘点任务，按格位逐册实扫，完成快照、实扫、结算与上报。
  - **辅助工具**：定位变更（下架/转待归架）、快速盘点（单格数量比对）与数据台账（分馆统计及位置变更流水）。

---

## 架构概览

```mermaid
flowchart LR
    R[读者 / 馆员] --> MP[Taro 4 微信小程序<br/>React 18 + TS + Zustand]
    MP -->|LIBRARY_API_MODE=remote| API_R[线上管理端 API<br/>HTTPS + Bearer Auth]
    MP -->|LIBRARY_API_MODE=local| API_L[本地配套后台<br/>server/app.py + SQLite]
    API_R --> NG[Nginx HTTPS 入口]
    NG --> UP[上游业务服务]
```

---

## 技术栈

- **框架与样式**：Taro `4.1.9`（React 18 + TypeScript + Sass）
- **状态管理**：Zustand `^4.5.0`
- **常用工具**：`dayjs`、`qrcode`
- **构建目标**：微信小程序（主力），同时预留 H5 / 支付宝 / 抖音等 Taro 构建脚本

---

## 快速开始

### 1. 克隆与安装依赖

```powershell
git clone https://github.com/zhaokai0604/zk-library.git
cd zk-library
npm.cmd ci
```

### 2. 开发与生产构建

```powershell
# 开发监听模式（微信小程序）
npm.cmd run dev:weapp

# 生产构建
npm.cmd run build:weapp
```

Taro 会将微信小程序构建产物输出至 `dist/` 目录，使用**微信开发者工具**导入项目根目录即可预览与调试。

### 3. 环境变量配置

默认连接线上测试接口：`https://library-api.060407.cn/api`（`remote` 协议）。如需切换后台，可在构建前设置：

| 环境变量 | 说明 |
| --- | --- |
| `LIBRARY_API_BASE` | 包含 `/api` 的完整接口地址 |
| `LIBRARY_API_MODE` | `remote`（线上管理端协议，默认）或 `local`（本地配套协议） |

> **微信公众平台**：真机或体验版联调时，需在微信公众平台将 `https://library-api.060407.cn` 添加至 `request` 合法域名。

### 4. 联调测试

在相邻的管理端源码目录执行：

```powershell
python -m unittest discover -s tests -v
```

测试使用随机本机端口与临时 SQLite 数据库，从小程序服务模块直接调用管理端接口（需先完成小程序目录依赖安装）。

---

## 后端协议与部署参考

### 线上管理端协议（`remote`，默认）

- 采用账号登录 + Bearer 会话认证。
- 通过书目、单册、格位、分馆与书库接口展示数据，并在前端从分页数据计算分馆看板与台账。
- 批量上架调用 `/locate/batch`（展示处理数量与跳过原因）；定位变更调用 `/locate/off`；位置流水通过 `/location-logs` 展示。
- 盘点流程：`GET /inventory` → `/inventory/snapshot` → `/inventory/scan` → `/inventory/settle`。

### 本地配套后台（`local`，`server/app.py`）

- 馆员首页通过 `/api/dashboard` 获取分馆、统计、待办与最近操作（超级管理员支持切换全馆/分馆）。
- 批量上架支持最多暂存 100 册，遇冲突整批回滚，并支持撤销最近一批未发生后续流转的提交。
- 书库盘点按已确认格位统计进度，支持确认前撤回误扫、结算前重开格位，结算后可上报管理端查看完整差异（相符 / 错位 / 漏盘 / 账外）。

### 独立测试部署架构

- Nginx 为 `library-api.060407.cn` 提供 HTTPS 入口（Certbot 管理证书），并将 `/api/` 转发至上游服务 `http://<upstream-host>/api/`（正式生产环境应为上游配置 HTTPS 或加密内网链路）。

---

## 目录结构

```text
.
├── config/            # Taro 构建与环境配置
├── src/               # 小程序页面、组件、服务与状态管理
├── tests/             # 前端/协议相关测试
├── types/             # TypeScript 类型定义
├── project.config.json
├── package.json
└── tsconfig.json
```

---

## 常见问题排查

- **启动时报 `appLaunch with non-empty page stack`**：停止旧的开发构建，重新编译后在微信开发者工具中执行「清缓存 → 重新编译」（可暂时关闭热重载排查）。
- **微信登录域名校验失败**：诊断版登录页会弹窗展示请求地址与微信原始错误，可用于核对体验版版本与公众平台 `request` 合法域名配置。

---

## 贡献与说明

欢迎通过 Issue / Pull Request 反馈问题与改进建议。提交前请确保不包含服务器真实 IP、账号凭据、密钥或隐私数据。

> 当前仓库根目录尚未附带 `LICENSE` 文件，如需对外开源再分发，请先与仓库维护者确认授权协议。
