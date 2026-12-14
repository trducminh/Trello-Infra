# TaskBoard Infra

Docker Compose for the TaskBoard stack. Expects sibling folders `../Trello-Backend` and `../Trello-Fontend`.

## Local dev (deps in Docker, apps on host)

```bash
cp .env.example .env                      # dev defaults are fine
docker compose -f docker-compose.dev.yml --env-file .env up -d   # postgres 5432, redis 6379, minio 9000/9001, mailpit 1025/8025

cd ../Trello-Backend
cp .env.example .env                      # DB / MinIO credentials must match Infra .env
npm install && npm run prisma:migrate && npm run prisma:seed
npm run dev                               # API on :4000, Swagger at /api/docs
```

Then run the frontend apps (web :3000, admin :5173) from `Trello-Fontend` - they proxy `/api` to :4000.
MinIO console: http://localhost:9001.
Email: set `SMTP_HOST=localhost` and `SMTP_PORT=1025` in the API `.env`, then read mails at http://localhost:8025.

## Full stack

```bash
cp .env.example .env                      # set strong POSTGRES_PASSWORD, MINIO_SECRET_KEY, JWT_SECRET
docker compose up -d --build
docker compose exec api npx tsx prisma/seed.ts   # optional demo data
```

Open `http://<host>:${HTTP_PORT}` (default 8085). Only Nginx publishes a port:

| Path | Upstream |
|---|---|
| `/api/` | `api:4000` (prefix kept, 10 MB body limit) |
| `/admin/` | `admin:80` (static build, base `/admin/`) |
| `/` | `web:3000` |

The API container runs `prisma migrate deploy` on start. Set `COOKIE_SECURE=true` only behind HTTPS.
Set the `SMTP_*` and `MAIL_FROM` variables to send password reset and verification emails; without them links are only logged.
The Dev VPS is shared: pick a free `HTTP_PORT` before deploying.
