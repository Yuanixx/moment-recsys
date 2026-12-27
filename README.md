# Moment — Content Community & Recommendation System

> Modular TypeScript/NestJS backend + Next.js web + React admin + Python recommendation training/serving. This repository is for local development, integration verification, and portfolio demonstration — "having code" does not mean "production-ready".

[![TypeScript](https://img.shields.io/badge/TypeScript-7.0-3178C6)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-336791)](https://www.postgresql.org/)
[![CI](https://github.com/Yuanixx/moment-recsys/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Yuanixx/moment-recsys/actions/workflows/ci.yml)

**English** | [简体中文](./README.zh-CN.md)

## Start here

For a quick tour, open the [offline docs page](./docs/index.html) — it converges current status, the single main task, common entry points and all categories into one page, and can be read directly via `file://`. (The docs are currently written in Chinese.)

| Goal | Single entry point |
|------|--------------------|
| First launch, mobile access, stopping services | [Quick start](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/01-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B.md) |
| Current implementation, completeness, boundaries | [Implementation status](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/02-%E5%AE%9E%E7%8E%B0%E7%8A%B6%E6%80%81.md) |
| Reproducible commands, test results, not-yet-run items | [Acceptance matrix](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/03-%E9%AA%8C%E6%94%B6%E7%9F%A9%E9%98%B5.md) |
| Architecture mechanisms and design decisions | [System architecture](./docs/02-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/README.md) |
| Web entry for all documentation | [docs/index.html](./docs/index.html) |
| Text reading rules | [docs/README.md](./docs/README.md) |

## Repository status and security baseline

- The repository keeps only reproducible source, docs and acceptance reports; debug artifacts, third-party screenshots, session logs and access logs are not committed, and local paths in docs and scripts are replaced with configurable placeholders.
- No real credentials live in the repository: connection strings, passwords and emails that appear are local development defaults or `@example.invalid` placeholders. Real secrets must come from environment variables or GitHub Secrets — never write them into source, logs or docs.
- Raw public-dataset files are not committed; verify source terms, licenses and personal-data compliance yourself before use.
- Tests, builds, model training and acceptance are authoritative only when run remotely on [GitHub Actions](https://github.com/Yuanixx/moment-recsys/actions/workflows/ci.yml); local results do not replace remote evidence.

## Runtime structure

```text
Next.js Web ───────┐
React/Vite Admin ──┼─ REST/JWT ── NestJS/TypeScript (8082)
                   │                  │
                   │                  ├─ PostgreSQL + pgvector
                   │                  ├─ Redis
                   │                  └─ Kafka
                   │
                   └──────────────► FastAPI model serving (8000)
                                  ▲
                           Python training / MLflow / MinIO
```

The React/Vite Admin is the only operations console, running at `http://localhost:3001` by default; the Next Web `/admin` route only redirects according to the server-side `ADMIN_APP_URL` and no longer maintains a second admin UI.

The TS backend is split by domain into `user`, `note`, `social`, `feed`, `search`, `recommend` and `admin` (see `backend/ts-app/src/`). Search defaults to PostgreSQL; an Elasticsearch adapter stays in the source but has not passed enablement acceptance. Media is written to a local development directory by default; the business MinIO/S3 adapter and CDN are not finished yet.

## Current capabilities at a glance

- Auth: BCrypt, access/refresh JWT, Redis refresh-session CAS rotation, revocation and RBAC.
- Content: notes, nine-image metadata, tags, visibility, moderation tasks and public detail pages.
- Social: likes, follows, comments/second-level replies; PostgreSQL is the source of truth for relationships, while events and caches are derived data.
- Feed/recommendation: Session, seven-way recall, coarse/fine ranking with fallback, re-ranking, visibility filtering and cursor pagination.
- Search/operations: database search, search history, moderation, user management, config history/rollback and basic experiment bucketing.

Completeness, prototype limitations and unimplemented goals live only in [Implementation status](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/02-%E5%AE%9E%E7%8E%B0%E7%8A%B6%E6%80%81.md); do not copy a list here that will drift.

## Common verification

```bash
# TS backend (backend/ts-app)
cd backend/ts-app
npm ci
npx tsc -p tsconfig.json --noEmit
npx vitest run
npm run build

# Next.js Web
cd frontend/apps/web
npm ci
npx tsc --noEmit --incremental false
npm run build
npm run test:e2e

# Standalone Admin
cd frontend
pnpm install --frozen-lockfile
pnpm --dir apps/admin check
```

For the full Docker, database migration, ML and acceptance commands, the [Acceptance matrix](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/03-%E9%AA%8C%E6%94%B6%E7%9F%A9%E9%98%B5.md) is authoritative; do not copy commands from old audits or chat logs.

Running the TS backend locally requires `.env` to provide two different 32+ byte `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` values. See [.env.example](.env.example) for sample variables.

## Directory overview

```text
frontend/apps/web/       Next.js user app and the `/admin` redirect entry (npm)
frontend/apps/admin/     React/Vite — the only operations console (pnpm)
backend/ts-app/          NestJS/TypeScript modular backend
backend/scripts/         API black-box acceptance and data tools
ml/                      Training, features and FastAPI serving
infra/                   Docker and MLOps infrastructure
docs/                    Single entry point for all documentation (Chinese)
artifacts/               Traceable acceptance reports (screenshots and debug artifacts are not committed)
```

## Documentation and code comments

Cross-module "why" lives in `docs/02-系统架构/`, target designs in `docs/04-设计规范/`, runtime evidence in `docs/01-项目手册/03-验收矩阵.md`; local invariants of classes, functions and React effects stay in source comments. See [documentation navigation](./docs/README.md) and [source comment guidelines](./docs/01-%E9%A1%B9%E7%9B%AE%E6%89%8B%E5%86%8C/06-%E4%BB%A3%E7%A0%81%E6%B3%A8%E9%87%8A%E8%A7%84%E8%8C%83.md) for details.

## License

The repository currently has no `LICENSE` file. Public visibility does not grant usage rights: until a clear license is added, do not label this project as MIT and do not assume it may be distributed under any open-source license.
