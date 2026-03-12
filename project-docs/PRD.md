# Product Requirements Document
## Flow — Open Source Time-Blocking Planner

**Version:** 0.1  
**Status:** Draft  
**Last Updated:** March 2026

---

## 1. Overview

Flow is an open-source, developer-friendly time-blocking planner inspired by Akiflow. It combines a task inbox, drag-to-calendar scheduling, third-party integrations, and AI-assisted planning into a single unified tool. The core differentiator over Akiflow is full open-source transparency, a public REST API, self-hostability, and a plugin system that lets the developer community contribute integrations.

---

## 2. Problem Statement

Productivity tools like Akiflow solve a real problem — turning a scattered task backlog into a structured, time-blocked calendar — but they are closed-source, expensive, and lock users into a proprietary ecosystem with no API access or extensibility. Developers and operators who want to automate their workflows, self-host their data, or build on top of their productivity layer have no good options today.

---

## 3. Target Users

- **Primary:** Developer-founders, operators, and technical PMs who manage their own time and want programmatic access to their productivity data.
- **Secondary:** Developers who want to build integrations or automations on top of a personal planning tool.
- **Tertiary:** Teams that want a self-hostable, privacy-respecting alternative to tools like Akiflow or Motion.

---

## 4. Core User Loop

The fundamental workflow that every product decision should serve:

```
Capture tasks → Triage inbox → Time-block on calendar → Execute
```

All features — integrations, AI, rituals, API — are layers on top of this loop. The loop must work flawlessly before anything else is prioritised.

---

## 5. Goals & Non-Goals

### Goals
- Build a web-first application that works across all modern browsers and devices.
- Support offline task creation and editing with automatic sync when connectivity is restored.
- Ship a public, documented REST API from day one.
- Build an extensible integration system with a community-contributable adapter pattern.
- Support both cloud-hosted (managed) and self-hosted deployment.

### Non-Goals (v1)
- Native desktop application (Tauri wrapper is a future phase).
- Native mobile application (iOS/Android). PWA covers this initially.
- Global keyboard capture shortcut (requires native layer).
- Team/collaborative features.
- Real-time multiplayer or shared workspaces.

---

## 6. Platform Strategy

### Web-First with PWA
The application is a responsive web app, designed mobile-first, with PWA capabilities enabled from launch. This covers all target platforms:

| Platform | Delivery |
|---|---|
| Desktop (Mac, Windows, Linux) | Web browser + installable PWA |
| iOS | Safari PWA (add to home screen) |
| Android | Chrome PWA (add to home screen) |

The only meaningful capability gap vs. a native app is a global hotkey for quick-capture. This is deferred to a future Tauri wrapper and is not a blocker for v1.

### Future Native (Post-v1)
If the project gains traction, a Tauri desktop wrapper will be added. Because the frontend is Next.js, this requires minimal additional engineering — Tauri wraps the existing web app and adds native OS integration (hotkeys, notifications, menu bar).

---

## 7. Data Architecture

### Cloud-Hosted with Offline Support

Data is stored in a cloud Postgres database (Supabase) and synced to the client. This enables cross-device access while supporting offline use through a three-layer client architecture.

### Offline Strategy: Optimistic UI + Sync Queue

```
User action (online or offline)
  → Write to IndexedDB immediately
  → Update UI instantly (optimistic)
  → If online: POST to server simultaneously
  → If offline: add to sync queue

Connectivity restored
  → Service worker detects network
  → Drain sync queue → server API
  → Reconcile server response with local state
```

**Three client layers:**

1. **TanStack Query** — client-side cache and optimistic UI updates. Handles rollback on failure.
2. **Dexie.js (IndexedDB)** — persistent local store. Survives page refreshes and browser restarts. Stores tasks, calendar blocks, and the pending sync queue.
3. **Service Worker** — caches app shell (HTML/JS/CSS) for offline load. Uses Background Sync API to drain the sync queue when connectivity returns.

### Conflict Resolution
Last-write-wins based on `updatedAt` timestamp. Since Flow is a single-user tool, true conflicts are rare. Every record carries `createdAt`, `updatedAt`, and a `syncedAt` field. The server timestamp wins on conflict in v1.

---

## 8. Technical Stack

| Layer | Choice | Rationale |
|---|---|---|
| Frontend framework | Next.js 14 (App Router) | SSR, strong ecosystem, PWA-compatible |
| Styling | Tailwind CSS + shadcn/ui | Fast iteration, accessible components |
| Drag and drop | @dnd-kit | Headless, flexible, handles calendar blocks well |
| Data fetching | TanStack Query | Optimistic updates, cache management |
| Local storage | Dexie.js (IndexedDB) | Clean API over native IndexedDB |
| Offline app shell | next-pwa | Service worker config with minimal setup |
| Backend framework | Hono (TypeScript) | Lightweight, OpenAPI-native via zod-openapi |
| Database | Supabase (Postgres) | Auth + Realtime + self-hostable |
| Authentication | Supabase Auth + OAuth2 | Needed for Google/Microsoft calendar OAuth |
| API documentation | Scalar + Zod OpenAPI | Auto-generated spec, beautiful docs UI |
| AI abstraction | Vercel AI SDK | Provider-agnostic, swap models without refactor |

---

## 9. Developer-Facing API

The open API is a first-class product feature, not an afterthought. It is the primary mechanism for developer trust and community growth.

### REST API
- Versioned at `/api/v1/`
- Full OpenAPI 3.1 spec served at `/api/docs`
- Interactive docs UI (Scalar) at `/docs`
- Authenticated via Bearer token (personal access tokens)

### Core Endpoints (v1)
```
GET    /api/v1/tasks
POST   /api/v1/tasks
PATCH  /api/v1/tasks/:id
DELETE /api/v1/tasks/:id

GET    /api/v1/blocks          # calendar time blocks
POST   /api/v1/blocks
PATCH  /api/v1/blocks/:id
DELETE /api/v1/blocks/:id

GET    /api/v1/integrations
POST   /api/v1/integrations/:provider/sync
```

### Webhooks
Fire events on key state changes:
- `task.created`
- `task.updated`
- `task.completed`
- `block.created`
- `block.updated`

### SDKs
TypeScript SDK and Python SDK auto-generated from the OpenAPI spec using `openapi-ts`. Published to npm and PyPI.

### CLI
```bash
flow task add "Review PR #123" --when tomorrow --duration 30m
flow task list --date today
flow block add --task abc123 --start "2pm" --duration 1h
```

---

## 10. Integration System

Integrations follow a shared adapter pattern. Each integration is a standalone module that implements a common interface, allowing community contributions without touching core application code.

### Adapter Interface
```typescript
interface IntegrationAdapter {
  id: string
  name: string
  sync(): Promise<Task[]>
  create?(task: Task): Promise<void>
  delete?(externalId: string): Promise<void>
  webhook?: WebhookHandler
}
```

### v1 Integrations (Built-in)
- Google Calendar (two-way sync — highest priority)
- Gmail (task capture from emails)

### v2 Integrations (Roadmap)
- Outlook Calendar
- Linear
- Notion
- Slack
- GitHub Issues

### OAuth Management
A single OAuth proxy handles token exchange and refresh for all providers. This keeps client secrets server-side and simplifies adding new OAuth integrations.

---

## 11. AI Layer

AI features are provider-agnostic via a shared abstraction. Users can configure their preferred provider or use Ollama for fully local, private AI.

### AI Provider Interface
```typescript
interface AIProvider {
  parseTask(input: string): Promise<ParsedTask>
  suggestSlot(task: Task, calendar: Event[]): Promise<TimeSlot>
  summarizeMeeting(transcript: string): Promise<MeetingNote>
}
```

### Supported Providers
- Anthropic Claude (default for cloud-hosted)
- OpenAI
- Ollama (for self-hosters who want local/private AI)

### v1 AI Features
- Natural language task parsing ("Review deck tomorrow at 3pm for an hour" → structured task with date, time, duration)
- Smart scheduling suggestions based on calendar gaps

### v2 AI Features
- Meeting assistant / note summarisation
- Daily planning brief
- Overcommitment detection

---

## 12. Phased Roadmap

### Phase 1 — Core Loop (MVP)
- Task inbox with manual entry
- Week-view calendar with drag-to-block scheduling
- Google Calendar two-way sync
- Optimistic UI + offline sync queue
- Basic REST API with personal access tokens
- PWA manifest + service worker

### Phase 2 — Integrations + Developer Experience
- Gmail and Outlook task capture
- Webhooks
- TypeScript + Python SDKs
- CLI (`flow`)
- Rituals / recurring task templates
- OpenAPI docs site

### Phase 3 — AI + Community
- Natural language task input
- Smart scheduling suggestions
- Community integration marketplace
- Tauri desktop wrapper (global hotkey, menu bar)
- Mobile PWA polish

---

## 13. Monetisation (Open Source Model)

Following the Cal.com / Plausible model:

| Tier | Description | Price |
|---|---|---|
| Self-hosted | Full feature set, run on your own infra | Free forever |
| Cloud Hobby | Managed hosting, 1 user | Free (rate-limited API) |
| Cloud Pro | Managed hosting, full API, all integrations | ~$10-15/month |
| Cloud Teams | Multi-user, SSO, audit logs | Per-seat pricing |

The open-source core is the marketing. The cloud hosting is the business.

---

## 14. Open Questions

- **Project name:** "Flow" is taken. Needs a unique name before public launch.
- **Self-hosting UX:** Docker Compose one-liner vs. manual setup? Aim for `docker compose up` to be the full install story.
- **Calendar view scope:** Week-view only for v1, or also day-view? Week-view should ship first given it's Akiflow's primary interface.
- **Task schema:** How deep does metadata go in v1? (priority, labels, estimated duration, energy level) — recommend keeping it minimal and extending via custom fields later.
- **Rate limits:** What are the API rate limits for the free cloud tier?