# Gather Groove

**Search together. Watch in sync.**

[![Live](https://img.shields.io/badge/Live-gather--groove.com-indigo?style=for-the-badge)](https://www.gather-groove.com)
[![Status](https://img.shields.io/badge/Source-Private-slate?style=for-the-badge)](#source-availability)
[![Stack](https://img.shields.io/badge/Stack-React%20%7C%20Cloudflare%20%7C%20Realtime-fuchsia?style=for-the-badge)](#tech-stack)

Gather Groove is a social **watch room** for movies, TV shows, anime, and shared video links. Create a private room, invite friends with one link, keep playback in sync, and chat live — all in the browser.

> **Live product:** [https://www.gather-groove.com](https://www.gather-groove.com)

---

## Why it exists

Watching together online usually means juggling three apps: one for video, one for chat, and a group thread for “wait, pause.” Gather Groove puts discovery, synced playback, and conversation in a single room so the plan actually starts.

Built for:

- remote movie nights
- TV binge sessions with friends
- anime watch parties
- long-distance date nights
- quick “paste a link and watch” hangouts

---

## Features

### Watch rooms that stay aligned
- Synced play, pause, seek, and playback rate across the room
- Host controls to keep the session on track
- Invite-only rooms with a single shareable link

### Discover what to watch together
- Search movies and TV (TMDB-backed catalog embeds)
- Search anime (AniList-backed catalog embeds)
- Paste a direct video URL when you already know the pick
- Switch embed sources when a player fails or times out

### Social by default
- Live in-room chat with system events (joins, leadership, now playing, and more)
- Friends list and friend requests
- Video pins and skip voting so the group can steer the queue
- In-room voice chat (WebRTC via Cloudflare Calls)

### Built for real sessions
- Runs in modern desktop and mobile browsers — no extension required
- Progressive Web App install support
- Ephemeral room chat: messages are not kept after the room closes
- Public marketing pages for use cases and guides (SEO-prerendered)

---

## How it works

```text
1. Create a room
2. Search a title or paste a link
3. Share the room link
4. Watch, chat, and react in the same moment
```

That’s it. Guests join in the browser and land in the same playback + chat space.

---

## Product surface

| Area | What users get |
| --- | --- |
| **Landing** | Product story, features, FAQ, auth entry |
| **Home** | Rooms, friends, recent/liked media, settings |
| **Room** | Player, chat, pins, members, voice, host tools |
| **Use cases** | Movie night, TV binge, anime, YouTube, long-distance date night |
| **Blog** | Guides for hosting watch parties and group sessions |
| **Legal** | Privacy / terms style public pages |

---

## Tech stack

High-level architecture of the production system:

| Layer | Technologies | Role |
| --- | --- | --- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/Radix, Zustand, TanStack Query, React Router 7, Socket.IO client | SPA + PWA UI, prerendered public pages |
| **Auth** | Clerk | Google + email/password sign-in |
| **Realtime API** | Express, Socket.IO, Redis (redis-om), Node.js | Room state, playback sync, chat, voice signaling |
| **HTTP API** | Hono on Cloudflare Workers, D1, Drizzle ORM | User accounts and non-realtime REST |
| **Voice** | Cloudflare Calls (WebRTC SFU) | In-room audio chat |
| **Hosting** | Cloudflare Pages + Workers, VPS for persistent realtime | Edge frontend/API + always-on socket server |
| **Media metadata** | TMDB, AniList | Catalog search and embed resolution |
| **Uploads** | UploadThing | Profile / media asset uploads |

### Architecture sketch

```text
┌──────────────────────────────┐
│  Cloudflare Pages (SPA/PWA)  │
│  React + Vite frontend       │
└──────────────┬───────────────┘
               │
     ┌─────────┴──────────┐
     │                    │
     ▼                    ▼
┌─────────────┐    ┌──────────────────┐
│ CF Worker   │    │ VPS Express      │
│ Hono + D1   │    │ Socket.IO + Redis│
│ /user/*     │◄──►│ /room/* + voice  │
└─────────────┘    └────────┬─────────┘
                            │
                            ▼
                   Cloudflare Calls (WebRTC)
```

Design goals:

- Keep **user data** on the edge (Worker + D1)
- Keep **room/realtime state** on a persistent Node process with Redis
- Keep **media SFU** serverless on Cloudflare Calls
- Avoid forcing guests through installs, extensions, or multi-app setup

---

## Highlights for engineers

- **Realtime-first UX** — playback drift handling, host leadership, pins/skips, and system chat events over Socket.IO
- **Split API topology** — Worker-safe REST vs Redis-bound room routes, intentionally separated
- **Catalog embed system** — TMDB/AniList sources with preferred-source memory and auto-rotate on failure
- **Typed client emits** — shared server types consumed by the frontend for socket contracts
- **SEO-aware SPA** — public landing/use-case/blog/legal pages prerendered at build time
- **PWA** — installable shell with network-first runtime behavior for app routes
- **Modern React stack** — React 19, Vite 7, Tailwind v4, Zustand + Immer, TanStack Query

---

## Status

Gather Groove is a live product. This repository is a **public showcase** of the project.

### Source availability

The full application source is **private**.

This public repo exists to:

- present the product and architecture
- document the stack and problem space
- share a portfolio-friendly overview without exposing production code, secrets, or infra details

If you’re a recruiter, collaborator, or curious engineer and want a deeper walkthrough, feel free to reach out.

---

## Links

- **Website:** [https://www.gather-groove.com](https://www.gather-groove.com)
- **Tagline:** Search together. Watch in sync.
- **Category:** Social watch rooms for movies, shows, anime, and videos

---

## License

All rights reserved. Source code is not open-sourced.

---

<p align="center">
  <sub>Built for people who want the same scene, the same joke, and the same moment — even when they’re not in the same room.</sub>
</p>
