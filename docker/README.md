# Docker Deployment

[中文版](README_CN.md)

| File | Purpose |
|---|---|
| `docker-compose.yml` | Local development dependencies |
| `docker-compose.prod.yml` | Production deployment |
| `env.prod.example` | Production environment template |

## Production Deployment

For a new deployment, from the project root:

```bash
cp docker/env.prod.example .env
```

Edit `.env` to fill in the required credentials, public URL, and allowed CORS origins. For existing deployments, preserve the current configuration and data volumes.

```bash
docker compose --env-file .env -f docker/docker-compose.prod.yml up -d --build
curl http://127.0.0.1:8080/health
```

- The application defaults to `http://127.0.0.1:8080`. Set `APP_PORT` to change the port. The health check should return `"status":"healthy"`.
- Mongo Express and the MinIO console bind to localhost. See `.env` for their ports. MongoDB and MinIO API are accessed through the container network.
- The application supports a single instance with a single worker.

## Reverse Proxy

- Terminate public HTTPS at the reverse proxy and forward requests to the application port.
- Set `FORWARDED_ALLOW_IPS` to the proxy's upstream address or IP range.
- Disable response buffering for SSE endpoints and allow long timeouts (at least one hour recommended).
- To use a containerized proxy, attach the application to the proxy's network.
