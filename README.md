# Servers

自建服务端源码仓库，与客户端 Agent Skills 仓库（`ZhoujunyuJuly/Skills`）解耦独立部署与运维。

## 服务列表

| 服务名称 | 目录 | 说明 |
| :--- | :--- | :--- |
| **表格转网页托管服务端** | [`sheet-to-webpage-server/`](./sheet-to-webpage-server/) | 零依赖 Node.js 多商家隔离选货页托管平台，配套 `sheet-to-webpage` Skill：提供 5 套高定前端模板、API Token 订阅鉴权、MD5 去重图床、口令/VIP底价锁、`/admin` 发码台与 `/dashboard` 商家自助 PV/UV 数据看板。 |

## 快速部署（Ubuntu 24.04）

```bash
# 1. 本地运行测试
node sheet-to-webpage-server/server.js

# 2. 云服务器 80 端口一键常驻部署（systemd）
sudo ADMIN_KEY="换一个强密码" bash sheet-to-webpage-server/deploy-ubuntu.sh
```
