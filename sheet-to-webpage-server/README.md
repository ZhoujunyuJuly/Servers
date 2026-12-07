# `sheet-to-webpage-server`

配合 [`sheet-to-webpage`](https://github.com/ZhoujunyuJuly/Skills/tree/main/sheet-to-webpage) Skill 使用的多商家隔离托管服务端（零第三方依赖，Node.js 20+ 原生运行）。

## 核心架构
- **多商家 Namespace 严格隔离**：每个 `shopId` 拥有独立磁盘目录 `data/shops/<shopId>/{catalog.json, images/, events.jsonl}`，无公共广场页，禁止搜索引擎收录。
- **订阅与 Token 鉴权**：平台管理员在 `/admin` 发放绑定 `shopId` 与到期日的 `API Token`；Skill 端仅需凭 Token 调用 `POST /api/upload-image`、`POST /api/publish` 和 `GET /api/analytics`，无需接触服务器后台。
- **内置 5 套移动端高定模板**：`atelier-serif`（青山画报风）、`flagship-noir`（暗夜展厅风）、`pure-gallery`（白墙画廊风）、`soft-lookbook`（奶油买手风）、`classic-wholesale`（高密度批发风）。
- **商家自助数据看板（`/dashboard`）**：商家凭自己的 `API Token` 登录查看 PV/UV、商品点击率、加购率、要货单转化率、热门商品 Top 10 与 UTM 渠道链接生成器。

## 入口说明
- `/s/:shopId` — 商家专属展示网页
- `/dashboard` — 商家自助 PV/UV/转化看板（输入商家 `API Token`）
- `/admin` — 平台主理人发码与订阅后台（输入环境变量 `ADMIN_KEY`）
- `/api/templates` — 供 Skill 动态拉取可用模板列表
- `/api/health` — 健康检查

## 部署到 Ubuntu 服务器
```bash
sudo mkdir -p /opt/catalog-hub
sudo cp -r ./* /opt/catalog-hub/
sudo PORT=80 ADMIN_KEY="你自己的强密码" bash /opt/catalog-hub/deploy-ubuntu.sh
```
后续绑定备案域名并开启免费 HTTPS：修改 `Caddyfile.example` 为你的真实域名，复制到 `/etc/caddy/Caddyfile` 并重载 Caddy，同时将服务端口切为 `PORT=3088` 反向代理即可。
