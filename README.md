## Hi, I'm Jihan 👋

**Full-Stack Developer** based in Tangerang, Indonesia (GMT+7). I build web and mobile apps end to end with **TypeScript, React / Next.js, NestJS and React Native**.

🌏 Open to **remote** roles and **relocation**.

### 🛠 Tech Stack

**Frontend:** React · Next.js · TypeScript · Tailwind CSS · Redux Toolkit<br>
**Backend:** Node.js · NestJS · Express · Go (Gin) · Laravel<br>
**Data & Infra:** PostgreSQL · MySQL · Prisma · Redis · MinIO (S3) · Docker<br>
**Realtime & Media:** Socket.IO · WebRTC / RTMP live streaming · ffmpeg · HLS<br>
**Mobile:** React Native · Firebase<br>
**Auth & Security:** JWT with refresh-token rotation · httpOnly-cookie BFF · RBAC · signed media URLs

### 🎬 Products I've built

**[LahTube](https://lahtube.com)**: a video platform for Indonesian audiences with a vertical feed, live streaming, creator tools and a coin-based paid-content economy. We built it from zero as a team of three. **I own the web frontend and the backend API**, and my teammates handle the servers/infrastructure and the mobile apps.

- **Video pipeline:** chunked multipart upload → ffmpeg worker transcodes to multi-quality **HLS** → automatic publishing. Encoding and start quality are tuned for a fast first frame on mobile and Safari
- **Efficient, secure delivery:** free segments stream straight from object storage. Paid videos sit under a private prefix with **signed, re-authorised segment URLs**
- **Live streaming** from the browser (WebRTC) and OBS (RTMP), with real-time chat protected against identity spoofing by short-lived WebSocket tickets
- **Security-first architecture:** a Next.js **BFF** so the browser never holds a JWT (httpOnly cookies), refresh-token rotation with request de-duplication, an HMAC-signed media proxy, and rate limiting
- **Monetisation:** coin wallet, pay-per-video, gifts, points & rewards, creator payouts, admin dashboard
- **Product breadth:** search, nested comments, notifications, DMs, playlists, creator studio with analytics, i18n (ID / EN / AR with RTL), dark mode, PWA, Playwright E2E tests

`Next.js 16` `React 19` `TypeScript` `Tailwind v4` `NestJS` `PostgreSQL` `Prisma` `Redis` `MinIO` `ffmpeg` `HLS` `WebRTC` `Socket.IO` `Playwright`

**[Pariwarta](https://pariwarta.com)**: a citizen-journalism news platform for Indonesia where every submitted story passes through an AI verification pipeline (the "Trust Engine") before it is published. We built it from zero as a small team, and **I built the full-stack web app**: frontend, API, data model and the AI pipeline.

- **AI verification pipeline:** each submission is scored by an LLM (via OpenRouter) blended 70/30 with a rule-based heuristic, then routed to auto-publish, community review, editor review or rejection. If the LLM fails, it falls back to rules and **never auto-publishes**, and the path taken is recorded so editors can re-verify
- **Reputation system:** Bayesian-smoothed author trust scores, recomputed atomically in a single MongoDB aggregation update (no read-modify-write races), plus idempotent badge awards
- **Public-official accountability:** sentiment tracking per official (Indonesian rule-based analyser with negation handling + LLM), anti-brigading comment filters, a right-of-reply feature, and a conservative promise-fulfilment index
- **LLM cost control:** responses cached by a content + model + prompt-version hash, so editing a prompt invalidates exactly what it should
- **Production concerns:** NextAuth v5 (credentials + Google) with an Edge-safe middleware split, role-based admin/editor workspace, Redis rate limiting and 24h view de-duplication with bot filtering, XSS-sanitised rich-text editor, S3-compatible uploads, ad slots with impression/click tracking, and graceful degradation when optional services are missing
- **Product breadth:** news map (Leaflet), live feed, comments & votes, notifications, email verification & password reset, editorial guidelines and corrections pages, Vitest unit tests, Docker deployment

`Next.js 16` `React 19` `TypeScript` `Tailwind v4` `MongoDB` `Mongoose` `NextAuth` `Redis` `S3 / MinIO` `LLM (OpenRouter)` `TipTap` `Leaflet` `Vitest` `Docker`

### 🚀 Open-source projects

| Project | Description | Stack |
|---|---|---|
| [Realtime Chat](https://github.com/jihan-lab/realtime-chat) | Full-stack real-time chat: rooms, presence, typing indicators, JWT auth over HTTP & WebSocket, e2e tests, Docker & CI | NestJS · Socket.IO · Prisma · PostgreSQL · Next.js 15 |
| [MyDoctor](https://github.com/jihan-lab/MyDoctor) | Doctor consultation mobile app: doctor & hospital listing, real-time chat, profiles | React Native · Firebase · Redux |
| [KitabBiru](https://github.com/jihan-lab/KitabBiru) | E-learning mobile app: Firebase auth & profiles, learning module / quiz / mentor chat screens | React Native · Firebase |
| [Mine Web Store](https://github.com/jihan-lab/mine) | Multi-vendor marketplace: storefront, seller dashboard, admin panel, Midtrans checkout | Laravel · MySQL · Vue.js |
| [Go REST API](https://github.com/jihan-lab/go-rest-api) | Car inventory API: layered architecture, PostgreSQL, validation, pagination, graceful shutdown, tests & CI | Go · Gin · pgx · PostgreSQL |
| [Auth Multirole](https://github.com/jihan-lab/auth-multirole) | Session auth with role-based access control (admin/user) | Express · React · Redux Toolkit · MySQL |

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jihannabdul-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jihannabdul)
[![Email](https://img.shields.io/badge/Email-jihannabdul%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:jihannabdul@gmail.com)
