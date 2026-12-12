# ChatSphere

A full-stack real-time chat application built with Spring Boot, React and PostgreSQL. It supports a public room, private messages, JWT authentication with optional TOTP two-factor auth, file sharing and full-text message search.

I built it to learn how authenticated WebSocket messaging works end to end, and to practise testing, containerising and deploying a backend service. It is a portfolio project, not a production system. The [Known limitations](#known-limitations) section lists what it does not do yet.

**[Live demo](https://chat-frontend.bravesea-1d87fdbf.centralindia.azurecontainerapps.io/)** (hosted on Azure; the first load may be slow if the app has been idle. Registration is open, so please do not use a real password.)

![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Screenshots

| Login & 2FA | Public room | Private chat + read receipts |
| --- | --- | --- |
| ![Login](docs/screenshots/login.png) | ![Public room](docs/screenshots/public-room.png) | ![Private chat](docs/screenshots/private-chat.png) |

| File preview | Search | 2FA setup |
| --- | --- | --- |
| ![File upload](docs/screenshots/file-upload.png) | ![Search](docs/screenshots/search.png) | ![2FA setup](docs/screenshots/2fa-setup.png) |

## Features

- **Authentication:** registration and login with BCrypt-hashed passwords. Access tokens (JWT, 15 min) and refresh tokens (7 days) are rotated on refresh, and a `type` claim stops one kind of token being used as the other.
- **Two-factor auth:** TOTP (RFC 6238) with QR-code enrolment, compatible with Google Authenticator, Authy and similar apps.
- **Public room and private DMs:** DMs are delivered through per-user STOMP queues, so other subscribers never receive them.
- **Presence:** online status that handles multiple tabs, so a user stays online until their last session closes.
- **Message history:** every message is stored in PostgreSQL and loaded when you open a chat.
- **Typing indicators and read receipts:** read state is persisted with a `read_at` timestamp and pushed to the sender in real time.
- **File uploads:** images and documents up to 10 MB, with an extension allow-list and inline image previews.
- **Full-text search:** PostgreSQL `tsvector` with a GIN index, scoped to the public room or a single private conversation.
- **Optimistic UI:** messages render immediately and are reconciled with the server echo using a `clientId`.

## Architecture

![Architecture diagram](docs/screenshots/architecture.png)

*React 18 (Vite) behind Nginx, Spring Boot 3.2 backend, PostgreSQL 16, orchestrated with Docker Compose.*

![Private message flow](docs/screenshots/message-flow.png)

*Private message delivery, sender echo and read receipts. The sender is always taken from the authenticated session, never from the message payload.*

### Design notes

- **Stateless auth for REST and WebSocket.** The STOMP `CONNECT` frame carries the same bearer token as REST requests. A `ChannelInterceptor` validates it and attaches a `Principal` to the session.
- **Clients can only send to `/app/**`.** This stops a client from publishing directly to `/topic/public` and impersonating someone else.
- **IDOR check on private history.** `GET /api/messages/private/{username}` derives the caller's identity from the JWT. A mismatched `me` parameter returns `403`.
- **Presence tracking.** A `ConcurrentHashMap<String, Set<String>>` maps usernames to session ids and is updated atomically, so closing one tab does not mark the user offline.
- **Input handling.** Message content is HTML-escaped on the server before it is stored, and React escapes it again on render. Attachment URLs must match the server-generated `/api/files/{uuid}.{ext}` pattern.
- **File downloads use unguessable URLs.** Files are served without authentication under UUID v4 names, so `<img>` tags work without custom headers. Anyone who has the link can open the file. See the limitations below.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2, Spring Security, jjwt 0.12.6 |
| Data | PostgreSQL 16, Spring Data JPA / Hibernate |
| Real-time | WebSocket + STOMP + SockJS (Spring's in-memory simple broker) |
| 2FA | `dev.samstevens.totp` 1.7.1 |
| Frontend | React 18.2, Vite 5, `@stomp/stompjs`, `sockjs-client` |
| Testing | JUnit 5, Mockito, MockMvc, H2, JaCoCo |
| Delivery | Docker (multi-stage builds), Docker Compose, GitHub Actions |
| Hosting | Azure Container Apps, Azure Database for PostgreSQL |

## Quick start

### Docker

```bash
git clone https://github.com/A-K-2006/chat-app.git
cd chat-app
docker-compose up --build
```

Open <http://localhost>, register two users in two browser windows and start chatting.

| Service | URL |
| --- | --- |
| Frontend (Nginx) | <http://localhost> |
| API | <http://localhost:8080> |
| Health check | <http://localhost:8080/actuator/health> |

The Compose file uses development-only defaults so it runs with one command. Before exposing it beyond localhost, copy `.env.example` to `.env` and set a strong secret:

```bash
cp .env.example .env
openssl rand -base64 48   # use as JWT_SECRET
```

Stop with `docker-compose down` (add `-v` to also delete the database and uploads).

### Local development

Requires JDK 17, Maven 3.8+, Node 20+ and PostgreSQL 16 (or Docker for the database only).

```bash
# 1. Database
docker run -d --name chat-pg -p 5432:5432 \
  -e POSTGRES_DB=chatdb -e POSTGRES_USER=chat -e POSTGRES_PASSWORD=chatpass \
  postgres:16-alpine

# 2. Backend (JWT_SECRET is required and must be at least 32 characters)
cd backend
export JWT_SECRET="$(openssl rand -base64 48)"
mvn spring-boot:run          # http://localhost:8080

# 3. Frontend (Vite proxies /api and /ws to :8080)
cd ../frontend
npm install
npm run dev                  # http://localhost:5173
```

## Testing

```bash
cd backend
mvn verify    # runs all tests, generates the JaCoCo report, enforces the 80% line-coverage gate
```

Backend line coverage was 92.3% at the time of writing (report at `backend/target/site/jacoco/index.html`). The frontend has no automated tests yet.

| Suite | Type | What it covers |
| --- | --- | --- |
| `AuthControllerTest` | MockMvc + H2 | Register, login, refresh rotation, token-type enforcement, validation, full 2FA enrolment and login |
| `MessageServiceTest` | Mockito | Sanitisation, public and private saves, history limits, read-receipt authorisation, attachment validation |
| `MessageRestControllerTest` | MockMvc + H2 | History auth, conversation scoping, `me` spoofing returns `403` |
| `FileControllerTest` | MockMvc | Upload and download, auth, extension allow-list, size limit, path traversal |
| `ChatWebSocketIntegrationTest` | Real server + real STOMP client | CONNECT rejection, public broadcast, DM privacy, typing, read receipts, presence, blocked topic injection |
| `JwtUtilTest` | Unit | Expiry, tampering, wrong key, token-type separation, short-secret rejection |
| `OnlineUserServiceTest` | Unit | Multi-session transitions and a multi-threaded concurrency test |
| `TwoFactorServiceTest` | Unit | Secret format, QR data URI, code verification |

Unit and MockMvc tests run on H2 in PostgreSQL mode. H2 does not support `tsvector`, so full-text search is covered by a separate 22-check smoke script (`scripts/smoke-test.mjs`). It runs against a real PostgreSQL instance and also checks auth flows, file upload rules, the IDOR guard and 2FA using an independently written TOTP client. The same smoke test runs in CI inside Docker.

## API reference

<details>
<summary>REST and STOMP endpoints</summary>

All endpoints return JSON. Authenticated routes need `Authorization: Bearer <accessToken>`. Errors look like `{"error": "message"}`.

### Auth

| Method | Path | Body | Notes |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | `{username, password}` | `201` + token pair. Username 3-30 chars `[a-zA-Z0-9_]`, password 8-72 chars |
| POST | `/api/auth/login` | `{username, password, twoFactorCode?}` | `401 {"error":"2FA_REQUIRED"}` when a code is needed |
| POST | `/api/auth/refresh` | `{refreshToken}` | Returns a rotated pair. Access tokens are rejected here |
| POST | `/api/auth/2fa/setup` | none | Authenticated. Returns `{secret, qrCodeDataUri}`; 2FA is not enabled yet |
| POST | `/api/auth/2fa/verify` | `{code}` | Authenticated. Enables 2FA once the code is verified |

### Messages (all authenticated)

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/messages/public?limit=100` | Oldest first, max 100 |
| GET | `/api/messages/private/{username}` | Identity comes from the JWT |
| GET | `/api/messages/search?q=` | Full-text search in the public room |
| GET | `/api/messages/search/private/{username}?q=` | Full-text search in your conversation with that user |

### Files

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/files/upload` | Authenticated. Max 10 MB, allow-listed extensions only |
| GET | `/api/files/{filename}` | Public, UUID-named |

### WebSocket (STOMP over SockJS)

Endpoint `/ws`. The `CONNECT` frame must include `Authorization: Bearer <accessToken>`. Clients may only send to `/app/**` and subscribe to `/topic/**` or their own `/user/queue/**`.

| Client sends to | Effect |
| --- | --- |
| `/app/chat.send` | Persist and broadcast to `/topic/public` |
| `/app/chat.private` | Persist, deliver to the receiver and echo to the sender |
| `/app/chat.typing` | Typing event for the room or one user |
| `/app/chat.read` | Mark a message read and notify the sender |

| Client subscribes to | Delivers |
| --- | --- |
| `/topic/public`, `/topic/users`, `/topic/typing` | Public messages, presence list, public typing |
| `/user/queue/messages`, `/user/queue/typing`, `/user/queue/read`, `/user/queue/errors` | Your DMs, typing events, read receipts, rejected-frame errors |

</details>

## Database

Hibernate creates the tables (`ddl-auto=update`) and `data.sql` adds the full-text index. Search uses `plainto_tsquery`, which is safe for arbitrary user input, and the query uses the same expression the GIN index was built on.

```sql
CREATE INDEX IF NOT EXISTS idx_messages_content_fts
    ON messages USING GIN (to_tsvector('english', coalesce(content, '')));
```

## Deployment

The demo runs on Azure Container Apps (Nginx frontend, Spring Boot backend) with Azure Database for PostgreSQL Flexible Server. Images are built with `az acr build` and deployed with the Azure CLI. CI builds and tests on every push, but deployment is a manual step, not an automated pipeline.

The full step-by-step guide, including cost tips and troubleshooting, is in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Known limitations

These are deliberate scope decisions, and I would address them in this order if I continued the project:

- **Single backend instance only.** The STOMP broker and the online-user list are in memory, so running two replicas would split users across brokers. The fix is a broker relay (e.g. RabbitMQ) plus shared presence (e.g. Redis).
- **Uploaded files are stored on local disk** and are lost when the container restarts. Object storage (S3 or Azure Blob) would fix this.
- **Refresh tokens are rotated but not revoked.** There is no logout-everywhere or reuse detection.
- **No rate limiting** on login, registration, uploads or WebSocket frames.
- **File downloads are public to anyone with the URL.** The UUID names make guessing impractical, but links can still be shared.
- **Schema is managed by `ddl-auto=update`** instead of migrations such as Flyway.
- **Server-side HTML escaping** is applied before storage as well as on render. Output-only escaping would be the cleaner design.
- **Frontend is untested**, and backend tests run on H2 apart from the smoke test.
- **The backend is publicly reachable** on the Azure demo and is protected by JWT and CORS, not by network isolation.

## Project structure

```
chat-app/
├── backend/        # Spring Boot app: config, controller, dto, entity, security, service, tests
├── frontend/       # React 18 + Vite, Nginx config, Dockerfile
├── scripts/        # smoke-test.mjs (22-check live API test)
├── docs/           # screenshots, diagrams, deployment guide
├── .github/workflows/ci.yml
├── docker-compose.yml
└── .env.example
```

## Author

**Aryan Kumar**: [GitHub](https://github.com/A-K-2006) · [LinkedIn](https://www.linkedin.com/in/aryan-kumar-62a738315/) · akaryankumar0001@gmail.com

Released under the MIT license. See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to contribute.
