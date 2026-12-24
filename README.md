# Reddit
 
A Reddit-style platform built as a set of polyglot microservices: **Go**, **Node.js**, and **Spring Boot**. It sits behind an Nginx edge and a Go API gateway, and runs with Kafka, gRPC, PostgreSQL, MongoDB, Redis, Elasticsearch, and MinIO.
 
<img width="3944" height="8580" alt="ahmadmuhamadi-reddit-diagram" src="https://github.com/user-attachments/assets/6085c34d-eae3-4160-ad60-0b363fdecff1" />
 
---
 
## Architecture at a glance
 
```
Client (Next.js) ──► Nginx (TLS, REST + gRPC) ──► API Gateway (Go)
                                                     │  JWT auth · rate limiting (Redis) · Consul discovery
                     ┌───────────────┬───────────────┼───────────────┬────────────────┬──────────────┐
                     ▼               ▼               ▼               ▼                ▼              ▼
                User (Spring)    Feed (Go)      Search (Go)     Video (Node)    Notification (Go)  Chat (Go)
                Postgres+Mongo   Redis          Elasticsearch   MinIO+Mongo     Mongo+Redis        Mongo+Redis
                     └───────────────┴──────── Kafka (async events) ────────────┴──────────────────┘
```
 
- **Sync:** REST between client and gateway. gRPC (protobuf contracts in [`proto/`](proto)) from the gateway to the services.
- **Async:** Kafka carries domain events such as new posts, uploads, and notifications.
- **Discovery:** Consul, with static URL fallbacks set in `docker-compose.yml`.
 
## Services
 
| Service | Stack | Responsibility | HTTP | gRPC | Data |
|---|---|---|---|---|---|
| `nginx` | Nginx 1.27 | TLS termination, edge proxy for REST and gRPC | 8090 / 8453 | 50443 | — |
| `api-gateway` | Go | Routing, JWT auth, rate limiting, service discovery | 8088 | 9090 | Redis |
| `user-service` | Java 17, Spring Boot 4 | Accounts, auth (Argon2, Google OAuth2), profiles | 8080 | 50051 | PostgreSQL, MongoDB, Redis |
| `feed-service` | Go | Home and community feeds | 8081 | 50052 | Redis |
| `search-service` | Go | Full-text search over posts and communities | 8082 | 50053 | Elasticsearch |
| `video-service` | Node.js, Express | Media upload, FFmpeg/HLS transcoding, thumbnails | 8083 | — | MinIO (S3), MongoDB |
| `notification-service` | Go | Event-driven user notifications | 8084 | 50055 | MongoDB, Redis |
| `chat-service` | Go | Real-time messaging over WebSockets | 8085 | — | MongoDB, Redis |
| `audit-service` | Go | Consumes Kafka events into an audit trail | — | — | — |
| `client` | Next.js 16, React 19 | Web frontend (HLS playback via hls.js) | 3000 | — | — |
 
## Getting started
 
**Prerequisites:** Docker and Docker Compose. Allow Docker at least 6 GB of RAM, since Elasticsearch and Kafka are memory-heavy.
 
```bash
git clone https://github.com/ahmadmuhamadi/Reddit.git
cd Reddit
 
cp .env.example .env              # then set JWT_SECRET (and Google OAuth keys if needed)
./nginx/gen-dev-certs.sh          # self-signed TLS certs for local Nginx
 
docker compose up --build -d
```
 
Frontend:
 
```bash
cd client
npm install
npm run dev                       # http://localhost:3000
```
 
### Useful local endpoints
 
| What | URL |
|---|---|
| Gateway via Nginx (HTTPS) | https://localhost:8453 |
| Gateway direct | http://localhost:8088/health |
| Consul UI | http://localhost:8500 |
| MinIO console | http://localhost:9001 (`minioadmin` / `minioadmin`) |
| Structurizr (C4 diagrams) | http://localhost:8086 |
| Elasticsearch | http://localhost:9200 |
 
## Repository layout
 
```
├── api-gateway/          Go API gateway
├── user-service/         Spring Boot user/auth service
├── feed-service/         Go feed service
├── search-service/       Go search service
├── VideoService/         Node.js media service
├── notification-service/ Go notification service
├── chat-service/         Go real-time chat
├── audit-service/        Go Kafka audit consumer
├── client/               Next.js frontend
├── proto/                Shared protobuf definitions (buf)
├── nginx/                Edge config + dev cert script
├── scripts/              Go version checks, go mod tidy helpers
└── Docs/                 SRS, C4 model, ADRs, API spec, diagrams
```
 
## Documentation
 
- **Requirements (SRS):** [`Docs/Requirements.md`](Docs/Requirements.md)
- **Architecture (C4 / Structurizr):** [`Docs/Architecture`](Docs/Architecture). Run it with `docker compose up structurizr`.
- **ADRs:** [`Docs/ADRs`](Docs/ADRs). Thirteen records covering the microservices split, database strategy, auth, inter-service communication, the gateway, object storage/CDN, caching, search, observability, resilience, and real-time chat.
- **API:** [`Docs/Api/swagger.yaml`](Docs/Api/swagger.yaml) and [sync vs. async communication](Docs/Api/Async_and_Sync_Communication.md)
- **Resilience:** [`Docs/Resilience`](Docs/Resilience)
 
## License
 
[MIT](LICENSE) © 2026 Ahmed Mohammady Mohammad
 
