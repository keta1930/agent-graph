# Docker 部署

[English](README.md)

| 文件 | 用途 |
|---|---|
| `docker-compose.yml` | 本地开发依赖服务 |
| `docker-compose.prod.yml` | 生产部署 |
| `env.prod.example` | 生产环境变量模板 |

## 生产部署

首次部署时，在项目根目录执行：

```bash
cp docker/env.prod.example .env
```

编辑 `.env`，填写所有留空的凭据，设置实际访问地址及允许的跨域来源。更新已有部署时保留原有配置和数据卷。

```bash
docker compose --env-file .env -f docker/docker-compose.prod.yml up -d --build
curl http://127.0.0.1:8080/health
```

- 应用默认地址为 `http://127.0.0.1:8080`，端口由 `APP_PORT` 配置。健康检查应返回 `"status":"healthy"`。
- Mongo Express 和 MinIO 控制台仅监听本机，端口见 `.env`。MongoDB 和 MinIO API 通过容器网络访问。
- 应用仅支持单实例、单 worker。

## 反向代理

- 公网 HTTPS 由反向代理处理，转发至应用端口。
- 将 `FORWARDED_ALLOW_IPS` 设置为反向代理回源时使用的地址或网段。
- SSE 接口需要关闭代理响应缓冲，并设置足够长的超时（建议至少 1 小时）。
- 若代理运行在容器中，将应用接入代理所在网络。
