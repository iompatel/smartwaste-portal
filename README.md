<div align="center">
  <img src="./assets/hero.svg" alt="SmartWaste — waste management portal with tickets, workers, GPS and admin operations" width="100%">
</div>

<p align="center">
  <img alt="Angular" src="https://img.shields.io/badge/Angular-22-DD0031?style=for-the-badge&logo=angular&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
</p>

<p align="center">
  <sub>Angular 22 · Tailwind v4 · Express 5 · Mongoose · Leaflet · Firebase Auth · PDFKit</sub>
</p>

<p align="center">
  <b>From a citizen's photo of an overflowing bin to a completed, verified pickup.</b><br>
  <sub>A three-sided waste operations portal: citizens report, workers collect, admins dispatch — with live GPS, OTP-verified completion and photo proof at every step.</sub>
</p>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 📖 Contents

- [The three portals](#-the-three-portals)
- [Feature tour](#-feature-tour)
- [Ticket lifecycle](#-ticket-lifecycle)
- [Architecture](#-architecture)
- [Quick start](#-quick-start)
- [Configuration](#-configuration)
- [API reference](#-api-reference)
- [Data model](#-data-model)
- [Deployment](#-deployment)
- [Security](#-security)
- [Limitations](#-limitations)
- [License](#-license)

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 👥 The three portals

One Angular application, deployed in three fixed modes:

| Portal | Who | What they do |
|:--|:--|:--|
| **Citizen** | Residents | Report waste, attach photos, track the collector live, rate the result |
| **Worker console** | Field staff | Accept assignments, go on duty, share location, complete with OTP + after-photo |
| **Admin console** | Operators | Manage users, workers, tickets, hires, notifications, reports and the fleet map |

`SERVICE_MODE` on the backend decides which portal a deployment serves, so the same codebase can host three separate origins.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ✨ Feature tour

<table>
  <tr>
    <td valign="top" width="33%">

**Citizen**
- Firebase email/password + Google sign-in
- Photo upload with automatic resizing
- Address suggestions via Photon / OpenStreetMap
- Live worker route, privacy-scoped
- One-time nearby-worker alert at 500 m
- Ratings, reviews and repeat requests

    </td>
    <td valign="top" width="33%">

**Worker**
- Duty toggle and online heartbeat
- Hybrid auto / manual dispatch
- SLA-overdue indicators
- Completion OTP
- Mandatory after-photo proof
- Ticket-scoped chat

    </td>
    <td valign="top" width="33%">

**Admin**
- Users and workers CRUD
- Fleet map refreshed every 3 s
- Ticket assignment and status control
- Hire-request approvals
- Notification broadcast desk
- Filterable activity trail and PDF registers

    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔄 Ticket lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> assigned: admin dispatch / auto-match
    assigned --> accepted: worker accepts
    accepted --> in_progress: worker starts route
    in_progress --> completed: OTP + after photo
    completed --> [*]
    pending --> overdue: SLA breach
    assigned --> overdue: SLA breach
    accepted --> overdue: SLA breach
    overdue --> assigned: reassigned
```

Completion is deliberately two-factor: the citizen's OTP plus the worker's after-photo. A ticket cannot close on a tap alone.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🏗️ Architecture

```mermaid
flowchart TD
    C[Citizen portal] --> API[Express 5 API]
    W[Worker console] --> API
    A[Admin console] --> API
    API --> M[(MongoDB)]
    API --> AUX[(Optional D1 or<br/>location Mongo)]
    API --> FB[Firebase Admin]
    API --> PDF[PDFKit registers]
    API --> GEO[Photon / OSM geocoding]
    AUX --> MAP[Leaflet fleet map]
```

| Layer | Technology |
|:--|:--|
| Frontend | Angular 22, standalone components, Tailwind CSS v4, Leaflet |
| Backend | Node.js, Express 5, Mongoose 8 |
| Public auth | Firebase email/password + Google, bridged to a backend JWT |
| Admin auth | Short-lived HttpOnly cookie, DB-backed session, CSRF protection |
| Databases | `MONGO_URI` plus one optional auxiliary store (`WORKER_LOCATION_MONGO_URI` or Cloudflare D1) |
| Documents | PDFKit registers with corporation seal |

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🚀 Quick start

### Prerequisites

- Node.js 20+
- MongoDB (local service, `mongod`, or Atlas)
- A Firebase project with **Email/Password** enabled

### 1 · Backend

```bash
cd backend
npm install
cp .env.example .env      # fill in MONGO_URI, JWT_SECRET, Firebase service account
npm run dev               # http://localhost:4000
```

### 2 · Frontend

```bash
cd frontend
npm install
npm start                 # http://localhost:4200
```

### 3 · Optional live GPS + chat store

By default, location and chat data live in the primary MongoDB. Point `WORKER_LOCATION_MONGO_URI` at a second database (or configure Cloudflare D1) if you want the high-write location stream isolated.

### Build

```bash
cd frontend && npm run build
```

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ⚙️ Configuration

Backend environment (see `backend/.env.example`):

| Key | Purpose |
|:--|:--|
| `MONGO_URI` | Primary database connection |
| `JWT_SECRET` | Signs API tokens |
| `SERVICE_MODE` | Which portal this deployment serves (`public` / `worker` / `admin`) |
| `PUBLIC_FRONTEND_URL` | Allowed origin for the citizen portal |
| `WORKER_FRONTEND_URL` | Allowed origin for the worker console |
| `ADMIN_FRONTEND_URL` | Allowed origin for the admin console |
| `ADMIN_SESSION_TTL_MINUTES` | Admin session lifetime |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | First admin bootstrap — set these yourself, never commit them |
| `WORKER_LOCATION_MONGO_URI` | Optional auxiliary store for GPS streaming |

> [!IMPORTANT]
> `SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD` exist only to create the first account. Change the password immediately after first login, and keep the real values out of version control.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔌 API reference

Mounted under `/api`:

| Module | Routes |
|:--|:--|
| `auth.js` | Register, login, Firebase bridge, session refresh, password change |
| `tickets.js` | Create, list, assign, accept, progress, complete (OTP), rate, chat |
| `accounts.js` | Profile, settings, worker duty state |
| `notifications.js` | List, mark read, broadcast |
| `admin.js` | Users, workers, fleet map, activity, PDF registers, hire requests |
| `leaves.js` | Worker leave requests and approvals |

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🗄️ Data model

```mermaid
erDiagram
    USER ||--o{ TICKET : creates
    WORKER ||--o{ TICKET : handles
    TICKET ||--o{ MESSAGE : contains
    TICKET ||--o{ RATING : receives
    USER ||--o{ NOTIFICATION : gets
    WORKER ||--o{ LEAVE : requests
    WORKER ||--o{ LOCATION : streams

    TICKET {
      string status
      string priority
      geo location
      string afterPhoto
    }
    WORKER {
      string dutyState
      geo lastLocation
      bool online
    }
```

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ☁️ Deployment

`render.yaml` describes the whole topology:

- `smartwaste-backend` — public API
- `smartwaste-admin-backend` — admin-scoped API with its own origin
- `smartwasteportal` — the Angular portal, with a strict Content-Security-Policy, `Referrer-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Permissions-Policy` and cache rules

Deploy both services from the same repository, then set each `*_FRONTEND_URL` so CORS and cookies line up with the real origins.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔐 Security

- **Split auth.** Citizens use Firebase tokens bridged to a backend JWT; admins use a short-lived HttpOnly cookie backed by a DB session with CSRF protection.
- **Origin pinning.** Separate `PUBLIC_` / `WORKER_` / `ADMIN_FRONTEND_URL` values mean a portal cannot call another portal's API surface.
- **Least privilege on reads.** A citizen can only follow the route of *their own* ticket, and only sees worker contact details scoped to that request.
- **Proof before closure.** OTP plus after-photo.
- **Upload limits.** Server-side type and size checks before anything reaches disk or object storage.
- **Rate limiting and Helmet** on the Express layer.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ⚠️ Limitations

- **Three deployments, one codebase.** Running separate worker and admin origins is deliberate isolation, but it triples the deploy surface.
- **GPS is self-reported.** Worker location comes from the device; treat it as operational signal, not proof.
- **Firebase dependency.** Citizen auth requires a configured Firebase project; the portal will not authenticate without it.
- **MongoDB single cluster.** The optional auxiliary store isolates the high-write location stream, but the core data still depends on one cluster.

## 📄 License

MIT — see [LICENSE](./LICENSE).

Covers this repository's source. Firebase, MongoDB, Photon and Render remain under their own terms, and deployed data is not part of the grant.

<br>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
  <sub>Citizen · Worker · Admin — one system, three doors.</sub>
</div>
