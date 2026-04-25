# BangNiCMS Deploy

> 这里只放**部署文件**（一键安装脚本、Compose 编排、Caddy 反向代理、Portainer 应用模板）。
>
> BangNiCMS 业务源码不在本仓库。

## 一键安装（在 Ubuntu / Debian / CentOS VPS 用 root 执行）

```bash
curl -fsSL https://raw.githubusercontent.com/miaochi998/BangNiCMS-deploy/main/install-vps.sh | bash
```

国内服务器加速：

```bash
curl -fsSL https://raw.githubusercontent.com/miaochi998/BangNiCMS-deploy/main/install-vps.sh | bash -s -- --mirror=cn
```

## 文件清单

| 文件 | 说明 |
|---|---|
| `install-vps.sh` | 一键安装脚本：Docker + Compose + Portainer + 防火墙 + 数据目录 |
| `generate-secrets.sh` | 一键生成 3 个 32 字符随机密钥（POSTGRES_PASSWORD / JWT_SECRET / REVALIDATE_SECRET） |
| `docker-compose.prod.yml` | 生产堆栈编排（postgres + redis + server + web + admin + caddy） |
| `caddy/Caddyfile` | 反向代理 + 自动 HTTPS（Let's Encrypt） |
| `.env.prod.example` | 环境变量模板 |
| `portainer/template.json` | Portainer App Templates 元数据 |
| `portainer/logo.svg` | 品牌 logo |

## 镜像

镜像托管于 GitHub Container Registry（公开）：

```
ghcr.io/miaochi998/bangnicms-server:0.1.0
ghcr.io/miaochi998/bangnicms-web:0.1.0
ghcr.io/miaochi998/bangnicms-admin:0.1.0
```

任何人均可 `docker pull`，无需登录。

## 域名要求

- 主域：例如 `example.com` → 前台 + API（`/api/*`）
- 子域：`admin.example.com` → 后台

两个 A 记录都要指向 VPS 公网 IP。

## 部署流程

1. 跑 `install-vps.sh` —— 装好 Docker / Portainer / 防火墙 / 数据目录
2. SSH 跑 `generate-secrets.sh` —— 生成 3 个密钥
3. 浏览器打开 `https://<IP>:9443` —— 创建 Portainer admin（30 秒内）
4. App Templates → BangNiCMS 外贸独立站 → Deploy → 填表 → 部署
5. 等 3–5 分钟（拉镜像 + DB 初始化 + Caddy 申请证书）
6. 访问 `https://<your-domain>` 完成网站初始化向导

## 自助升级

后台『系统 → 在线升级』点击即可。底层走 Portainer API redeploy stack 拉新版镜像。

## 详细文档

业务源码 + 完整设计文档在主仓库（私有）；公开发布的部署教程将在宣传站上线时随主仓库公开 release notes 发布。

## License

部署文件遵循 [MIT License](LICENSE)（与业务源码 license 独立）。
