# CLAUDE.md — Elly Slack Integration Service

## Project Overview

You are building a Slack Integration Service for Elly.ai, an AI-native recruiting platform. This is a standalone Node.js/TypeScript microservice that enables Elly to communicate with hiring team members (interviewers, hiring managers) inside their Slack workspace.

The app will be distributed via the Slack App Directory so any Elly customer can install it.

## Core Capabilities

1. **Send Messages** (outbound): Elly triggers messages to Slack users — pre-interview briefs, post-interview scorecard requests, pipeline updates. Messages use Slack Block Kit for rich formatting with interactive buttons and modals.

2. **Receive Messages** (inbound): Users interact with Elly in Slack via button clicks, modal submissions, free-text DM replies, and slash commands. All interactions flow back to Elly's core API.

## Planning Documents

Read these documents in order before writing any code. They are the source of truth for architecture, data models, API contracts, and implementation details:

1. `01-ARCHITECTURE.md` — System context, capabilities, data models, security requirements
2. `02-MESSAGE-TEMPLATES.md` — Block Kit message structures, interaction patterns, data contracts
3. `03-API-CONTRACTS.md` — All API interfaces between Elly Core ↔ Slack Service ↔ Slack
4. `04-OAUTH-AND-DISTRIBUTION.md` — OAuth flow, token management, App Directory requirements
5. `05-PROJECT-STRUCTURE.md` — Complete file tree, dependencies, file responsibilities
6. `06-SEQUENTIAL-BUILD-PLAN.md` — Step-by-step build order with acceptance criteria

## Build Order

Follow `06-SEQUENTIAL-BUILD-PLAN.md` exactly. Each phase has acceptance criteria. Do not move to the next phase until current phase criteria are met.

**Critical path for MVP**: Phase 0 → 1 → 2 → 3 → 6

## Tech Stack

- **Runtime**: Node.js 20+, TypeScript 5+
- **HTTP**: Express 4
- **Database**: PostgreSQL via Prisma ORM (extends Elly's existing schema)
- **Queue**: BullMQ with Redis
- **Slack SDK**: @slack/web-api
- **Validation**: Zod
- **Logging**: Pino
- **Testing**: Vitest

## Key Patterns

- All outbound messages go through BullMQ (never send directly from request handlers)
- User resolution: email → Redis cache → DB → Slack API (cascade with caching)
- All Slack incoming requests verified via HMAC-SHA256 signing secret
- Bot tokens encrypted at rest with AES-256-GCM
- Internal API endpoints protected by bearer token auth
- Respond to Slack within 3 seconds, process asynchronously

## Connection to Elly's Existing Systems

This service connects to:
- **Elly Core API** (Next.js) — fetches candidate data, user data, records feedback
- **Elly DB** (Postgres/Prisma) — shared database, new Slack tables added via migration
- **Elly's Interview System** — triggers pre/post interview messages
- **Elly's AI Pipeline** — provides candidate summaries, suggested questions, feedback extraction
- **Elly's Permissions Model** — Admin, Hiring Manager, Interviewer roles determine what users can access via Slack
- **Elly's Credit System** — AI-generated content in Slack messages consumes credits from the org's plan

## Environment

This service runs as its own process/container, separate from Elly's Next.js app. It needs:
- Access to Elly's Postgres database (same DB, new tables)
- Its own Redis instance (or shared with partition)
- A publicly accessible HTTPS endpoint for Slack event delivery
- Internal network access to Elly's Core API
