<p align="center">
  <a href="https://github.com/US-Department-of-the-Treasury/ship">
    <img src="web/public/icons/blue/android-chrome-512x512.png" alt="Ship logo" width="120">
  </a>
</p>

<h1 align="center">Ship</h1>

<p align="center">
  <strong>Project management that helps teams learn and improve</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License"></a>
  <a href="https://github.com/US-Department-of-the-Treasury/ship/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <img src="https://img.shields.io/badge/Section_508-Compliant-blue.svg" alt="Section 508 Compliant">
  <img src="https://img.shields.io/badge/WCAG_2.1-AA-blue.svg" alt="WCAG 2.1 AA">
</p>

---

## What is Ship?

Ship is a project management tool that combines documentation, issue tracking, and sprint planning in one place. Instead of switching between a wiki, a task tracker, and a spreadsheet, everything lives together.

**Built by the U.S. Department of the Treasury** for government teams, but useful for any organization that wants to work more effectively.

---

## How to Use Ship

Ship has four main views, each designed for different questions:

| View | What it answers |
|------|-----------------|
| **Docs** | "Where's that document?" — Wiki-style pages for team knowledge |
| **Issues** | "What needs to be done?" — Track tasks, bugs, and features |
| **Projects** | "What are we building?" — Group issues into deliverables |
| **Teams** | "Who's doing what?" — See workload across people and sprints |

### The Basics

1. **Create documents** for anything your team needs to remember — meeting notes, specs, onboarding guides
2. **Create issues** for work that needs to get done — assign them to people and track progress
3. **Group issues into projects** to organize related work
4. **Plan sprints** to decide what to work on in the next two weeks

Everyone on the team can edit documents at the same time. You'll see other people's cursors as they type.

---

## The Ship Philosophy

### Everything is a Document

In Ship, there's no difference between a "wiki page" and an "issue" at the data level. They're all documents with different properties. This means:

- You can link any document to any other document
- Issues can have rich content, not just a title and description
- Projects and sprints are documents too — they can contain notes, decisions, and context

### Sprints Follow the Scientific Method

Ship treats each sprint as an experiment:

1. **Hypothesis (Sprint Plan)** — Before the sprint, write down what you plan to do and what you expect to happen
2. **Experiment (The Sprint)** — Do the work
3. **Conclusion (Sprint Retro)** — After the sprint, write down what actually happened and what you learned

This isn't paperwork for paperwork's sake. Teams that skip retrospectives repeat the same mistakes. Teams that write things down learn and improve.

### Learning, Not Compliance

Documentation requirements in Ship are visible but not blocking. You can start a new sprint without finishing the last retro. But the system makes missing documentation obvious — it shows up as a visual indicator that escalates from yellow to red over time.

The goal isn't to check boxes. It's to capture what your team learned so you can get better.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or newer
- [pnpm](https://pnpm.io/) (`npm install -g pnpm`)
- [Docker](https://www.docker.com/) (for the database)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/US-Department-of-the-Treasury/ship.git
cd ship

# 2. Install dependencies
pnpm install

# 3. Configure environment
cp api/.env.example api/.env.local

# 4. Start the database
docker-compose up -d

# 5. Create sample data
pnpm db:seed

# 6. Run database migrations
pnpm db:migrate

# 7. Start the application
pnpm dev
```

### Open the App

Once it's running, open your browser to:

**http://localhost:5173**

Log in with the demo account:
- **Email:** `dev@ship.local`
- **Password:** `admin123`

### What's Running

| Service | URL | Description |
|---------|-----|-------------|
| Web app | http://localhost:5173 | The Ship interface |
| API server | http://localhost:3000 | Backend services |
| PostgreSQL | localhost:5432 | Database (via Docker) |

### Common Commands

```bash
pnpm dev          # Start everything
pnpm dev:web      # Start just the web app
pnpm dev:api      # Start just the API
pnpm db:seed      # Reset database with sample data
pnpm db:migrate   # Run database migrations
pnpm test         # Run tests
```

---

## Technical Details

### Architecture

Ship is a monorepo with three packages:

- **web/** — React frontend with TipTap editor for real-time collaboration
- **api/** — Express backend with WebSocket support
- **shared/** — TypeScript types used by both

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, Vite, TailwindCSS |
| Editor | TipTap + Yjs (real-time collaboration) |
| Backend | Express, Node.js |
| Database | PostgreSQL |
| Real-time | WebSocket |

### Design Decisions

- **Everything is a document** — Single `documents` table with a `document_type` field
- **Server is truth** — Offline-tolerant, syncs when reconnected
- **Boring technology** — Well-understood tools over cutting-edge experiments
- **E2E testing** — 73+ Playwright tests covering real user flows

See [docs/application-architecture.md](docs/application-architecture.md) for more.

### Repository Structure

```
ship/
├── api/                    # Express backend
│   ├── src/
│   │   ├── routes/         # REST endpoints
│   │   ├── collaboration/  # WebSocket + Yjs sync
│   │   └── db/             # Database queries
│   └── package.json
│
├── web/                    # React frontend
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── pages/          # Route pages
│   │   └── hooks/          # Custom hooks
│   └── package.json
│
├── shared/                 # Shared TypeScript types
├── e2e/                    # Playwright E2E tests
└── docs/                   # Architecture documentation
```

---

## Testing

```bash
# Run all E2E tests
pnpm test

# Run tests with UI
pnpm test:ui

# Run specific test file
pnpm test e2e/documents.spec.ts
```

Ship uses Playwright for end-to-end testing with 73+ tests covering all major functionality.

---

## Deployment

Ship supports multiple deployment patterns:

| Environment | Recommended Approach |
|-------------|---------------------|
| **Development** | Local with Docker Compose |
| **Staging** | AWS Elastic Beanstalk |
| **Production** | AWS GovCloud with Terraform |

### Docker

Only the API ships as a Docker image, built from the root `Dockerfile` (the one `scripts/deploy-api.sh` sends to Elastic Beanstalk). The image copies in pre-built `shared/dist` and `api/dist`, so build them on the host first. There is no web image and no `docker-compose.prod.yml`: the web app is a static build (`pnpm build:web` writes `web/dist/`), and `./scripts/deploy-frontend.sh <dev|prod>` builds it and uploads it to S3 + CloudFront. See [DEPLOYMENT.md](./DEPLOYMENT.md).

```bash
# Build the API image (from the repo root, after pnpm install).
# Clear api/dist first: on a rebuild, cp -r nests new migrations under dist/db/migrations/migrations, where the runner doesn't look.
rm -rf api/dist
pnpm build:api
docker build -t ship-api .

# Build the web app (static files in web/dist/)
pnpm build:web
```

The image sets `NODE_ENV=production` and `PORT=80`, runs migrations, then starts the API. In production mode it reads `DATABASE_URL`, `SESSION_SECRET`, `CORS_ORIGIN`, `CDN_DOMAIN` and `APP_BASE_URL` from AWS SSM Parameter Store under `/ship/${ENVIRONMENT:-prod}/` in `${AWS_REGION:-us-east-1}`. These values override any `-e` values, and startup fails if one of them is missing. It also connects to Postgres over SSL. Without AWS credentials it exits with `CredentialsProviderError`.

To smoke-test the image locally against the Docker Compose database, override `NODE_ENV`. That skips SSM and SSL, so use it for local checks only. The API is published on `127.0.0.1:3001`, so it doesn't collide with `pnpm dev` on 3000 and isn't reachable from other machines:

```bash
docker compose up -d --wait
docker run -d --name ship-api-smoke -p 127.0.0.1:3001:80 \
  --add-host=host.docker.internal:host-gateway \
  -e NODE_ENV=development \
  -e DATABASE_URL=postgresql://ship:ship_dev_password@host.docker.internal:5432/ship_dev \
  ship-api
sleep 10 && curl http://localhost:3001/health   # {"status":"ok"}
docker logs ship-api-smoke                     # migrations, then "API server running"
docker rm -f ship-api-smoke
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Required (from SSM when `NODE_ENV=production`) |
| `SESSION_SECRET` | Cookie signing secret | Required in production (from SSM) |
| `CORS_ORIGIN` | Allowed web origin | `http://localhost:5173` (required in SSM in production) |
| `ENVIRONMENT` | SSM path segment, `/ship/<ENVIRONMENT>/` | `prod` |
| `AWS_REGION` | Region of the SSM parameters | `us-east-1` |
| `PORT` | API server port | `3000` (`80` in the Docker image) |

---

## Security

- **No external telemetry** — No Sentry, PostHog, or third-party analytics
- **No external CDN** — All assets served from your infrastructure
- **Session timeout** — 15-minute idle timeout (government standard)
- **Audit logging** — Track all document operations

> **Reporting Vulnerabilities:** See [SECURITY.md](./SECURITY.md) for our vulnerability disclosure policy.

---

## Accessibility

Ship is Section 508 compliant and meets WCAG 2.1 AA standards:

- All color contrasts meet 4.5:1 minimum
- Full keyboard navigation
- Screen reader support
- Visible focus indicators

---

## Contributing

We welcome contributions. See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

---

## Documentation

- [Application Architecture](./docs/application-architecture.md) — Tech stack and design decisions
- [Unified Document Model](./docs/unified-document-model.md) — Data model and sync architecture
- [Document Model Conventions](./docs/document-model-conventions.md) — Terminology and patterns
- [Sprint Documentation Philosophy](./docs/sprint-documentation-philosophy.md) — Why sprints work the way they do
- [Contributing Guidelines](./CONTRIBUTING.md) — How to contribute
- [Security Policy](./SECURITY.md) — Vulnerability reporting

---

## License

[MIT License](./LICENSE)
