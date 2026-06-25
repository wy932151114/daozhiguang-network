# 🌐 道之光·命理AI — 网络部署版

> ⚠️ **此项目为网络部署版（Network Edition）**
> 用于 Railway 云部署，Docker 构建，生产环境运行

## 部署方式

```bash
# Docker 构建
docker build -t daozhiguang-network .

# 或通过 Railway CLI 部署
bash scripts/deploy-railway.sh
```

## 本地预览生产效果

```bash
docker build -t dzs-network .
docker run -p 8080:8080 dzs-network
```

## 访问地址

- 生产环境: https://daozhiguang-app-production.up.railway.app
- 健康检查: https://daozhiguang-app-production.up.railway.app/api/v1/health

## 项目特点

- 单端口服务（8080）
- 后端同时提供 API 和前端静态文件托管
- Docker 构建时自动编译核心库和前端
- 适合生产环境部署

---

*网络部署版 — 独立 Git 仓库，单独维护*
