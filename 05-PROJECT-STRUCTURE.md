# Elly Slack App — Project Structure & File Map

## Overview

This document defines the complete file structure for the Slack Integration Service. It's designed as a standalone Node.js/TypeScript microservice that deploys independently from Elly's main Next.js app but shares the same Prisma schema (extended with Slack models).

---

## Directory Structure

```
elly-slack-service/
├── package.json
├── tsconfig.json
├── .env.example
├── .env.local
├── Dockerfile
├── docker-compose.yml              # local dev with Redis
│
├── prisma/
│   └── migrations/
│       └── XXXXXX_add_slack_models/ # migration for Slack tables
│           └── migration.sql
│
├── src/
│   ├── index.ts                     # entry point — starts HTTP server + queue workers
│   ├── config.ts                    # env var loading and validation
│   │
│   ├── server/                      # HTTP layer (receives from Slack)
│   │   ├── app.ts                   # Express/Fastify app setup
│   │   ├── middleware/
│   │   │   ├── verifySlackSignature.ts    # request signing validation
│   │   │   ├── resolveOrganization.ts     # lookup org from Slack team_id
│   │   │   └── errorHandler.ts
│   │   └── routes/
│   │       ├── oauth.ts             # GET /slack/install, GET /slack/oauth/callback
│   │       ├── events.ts            # POST /slack/events (Slack Events API)
│   │       ├── interactions.ts      # POST /slack/interactions (buttons, modals)
│   │       ├── commands.ts          # POST /slack/commands (slash commands)
│   │       └── health.ts            # GET /health
│   │
│   ├── services/                    # Business logic
│   │   ├── messageSender.ts         # Build Block Kit payloads and send via Slack Web API
│   │   ├── userResolver.ts          # email → Slack user ID resolution + caching
│   │   ├── interactionHandler.ts    # Process button clicks, modal submits
│   │   ├── commandHandler.ts        # Parse and respond to /elly commands
│   │   ├── feedbackProcessor.ts     # Handle free-text DM replies
│   │   ├── installationManager.ts   # OAuth flow, token storage, health checks
│   │   └── tokenEncryption.ts       # AES-256-GCM encrypt/decrypt for bot tokens
│   │
│   ├── templates/                   # Block Kit message builders
│   │   ├── interviewBrief.ts        # Pre-interview DM
│   │   ├── scorecardRequest.ts      # Post-interview scorecard
│   │   ├── pipelineUpdate.ts        # Stage change notification
│   │   ├── scorecardModal.ts        # Modal view for detailed feedback
│   │   └── helpers.ts               # Shared Block Kit utilities
│   │
│   ├── queue/                       # BullMQ job processing
│   │   ├── connection.ts            # Redis/BullMQ connection setup
│   │   ├── producers.ts             # Functions to enqueue jobs
│   │   ├── workers/
│   │   │   ├── sendMessage.worker.ts      # Process outbound messages
│   │   │   ├── syncUsers.worker.ts        # Bulk user mapping sync
│   │   │   └── healthCheck.worker.ts      # Periodic token health checks
│   │   └── schedules.ts             # Cron-style recurring jobs
│   │
│   ├── clients/                     # External API clients
│   │   ├── slackClient.ts           # @slack/web-api wrapper with rate limiting
│   │   ├── ellyApiClient.ts         # Internal Elly Core API client
│   │   └── redis.ts                 # Redis client setup
│   │
│   ├── db/                          # Database access
│   │   ├── prismaClient.ts          # Prisma client instance
│   │   ├── installations.ts         # SlackInstallation CRUD
│   │   ├── userMappings.ts          # SlackUserMapping CRUD
│   │   └── messages.ts              # SlackMessage CRUD
│   │
│   ├── types/                       # TypeScript type definitions
│   │   ├── slack.ts                 # Slack-specific types
│   │   ├── messages.ts              # Message payload types
│   │   ├── interactions.ts          # Interaction payload types
│   │   └── elly.ts                  # Elly API response types
│   │
│   └── utils/
│       ├── logger.ts                # Structured logging (pino)
│       ├── errors.ts                # Custom error classes
│       └── rateLimiter.ts           # Slack rate limit tracker
│
├── tests/
│   ├── unit/
│   │   ├── services/
│   │   │   ├── messageSender.test.ts
│   │   │   ├── userResolver.test.ts
│   │   │   └── interactionHandler.test.ts
│   │   └── templates/
│   │       ├── interviewBrief.test.ts
│   │       └── scorecardRequest.test.ts
│   ├── integration/
│   │   ├── oauth.test.ts
│   │   ├── events.test.ts
│   │   └── interactions.test.ts
│   └── fixtures/
│       ├── slackPayloads.ts         # Sample Slack event/interaction payloads
│       └── ellyData.ts              # Sample Elly entities
│
└── scripts/
    ├── create-slack-app.sh          # Slack CLI app creation helper
    ├── seed-test-data.ts            # Seed local DB with test installations
    └── simulate-events.ts           # Fire test events for local development
```

---

## File Responsibilities

### Entry & Config

| File | Purpose |
|------|---------|
| `src/index.ts` | Starts HTTP server on configured port, initializes queue workers, connects to Redis and DB |
| `src/config.ts` | Loads and validates all env vars with `zod`. Fails fast if required vars are missing |

### Server Layer

| File | Purpose |
|------|---------|
| `server/app.ts` | Express/Fastify setup with JSON parsing (raw body for Slack signature verification), CORS, request logging |
| `middleware/verifySlackSignature.ts` | Validates `x-slack-signature` and `x-slack-request-timestamp` headers using HMAC-SHA256 |
| `middleware/resolveOrganization.ts` | Extracts `team_id` from Slack payload, looks up `SlackInstallation`, attaches org context to request |
| `routes/oauth.ts` | Handles OAuth install redirect and callback. Stores tokens. Redirects to Elly dashboard |
| `routes/events.ts` | Receives Events API payloads. Handles URL verification challenge. Routes `message.im` to feedback processor |
| `routes/interactions.ts` | Receives interactive component payloads (buttons, dropdowns, modals). Parses `action_id` to route to handler |
| `routes/commands.ts` | Receives slash command payloads. Validates user permissions via Elly API. Routes to command handler |

### Services

| File | Purpose |
|------|---------|
| `services/messageSender.ts` | Core outbound engine. Accepts typed payload, selects template, resolves user, sends via Slack API, logs result |
| `services/userResolver.ts` | Resolves email to Slack user ID. Checks Redis cache first, then `users.lookupByEmail`, caches result |
| `services/interactionHandler.ts` | Routes interactions by `action_id` pattern. Updates messages, calls Elly API with structured data |
| `services/commandHandler.ts` | Parses `/elly` subcommands, fetches data from Elly API, formats response |
| `services/feedbackProcessor.ts` | Takes free-text replies, resolves thread context, sends to Elly for AI extraction |
| `services/installationManager.ts` | OAuth token exchange, installation CRUD, periodic health checks |
| `services/tokenEncryption.ts` | AES-256-GCM encrypt/decrypt. Used for bot tokens at rest |

### Templates

| File | Purpose |
|------|---------|
| `templates/interviewBrief.ts` | Builds Block Kit JSON for pre-interview DMs. Accepts typed data, returns blocks array |
| `templates/scorecardRequest.ts` | Builds scorecard request with rating buttons and modal trigger |
| `templates/pipelineUpdate.ts` | Builds pipeline stage change notification |
| `templates/scorecardModal.ts` | Builds modal view definition for detailed scorecard form |
| `templates/helpers.ts` | Reusable blocks: dividers, context footers, error messages, loading indicators |

### Queue

| File | Purpose |
|------|---------|
| `queue/connection.ts` | Creates BullMQ `Queue` and `Worker` instances with Redis connection |
| `queue/producers.ts` | Typed functions to add jobs: `enqueueSendMessage()`, `enqueueSyncUsers()`, etc. |
| `workers/sendMessage.worker.ts` | Processes outbound message jobs. Handles retries, rate limits, error logging |
| `workers/syncUsers.worker.ts` | Bulk resolves all Elly users in an org to Slack user IDs |
| `workers/healthCheck.worker.ts` | Periodic `auth.test` for all active installations |

### Database

| File | Purpose |
|------|---------|
| `db/prismaClient.ts` | Singleton Prisma client |
| `db/installations.ts` | `findByOrgId()`, `findByTeamId()`, `upsert()`, `markDisconnected()` |
| `db/userMappings.ts` | `findByEmail()`, `upsert()`, `bulkUpsert()`, `clearForInstallation()` |
| `db/messages.ts` | `create()`, `updateStatus()`, `findByThreadTs()`, `findByCandidate()` |

---

## Dependencies

```json
{
  "dependencies": {
    "@slack/web-api": "^7.x",
    "@slack/types": "^2.x",
    "@prisma/client": "^5.x",
    "bullmq": "^5.x",
    "express": "^4.x",
    "ioredis": "^5.x",
    "zod": "^3.x",
    "pino": "^9.x",
    "pino-pretty": "^11.x",
    "raw-body": "^2.x"
  },
  "devDependencies": {
    "typescript": "^5.x",
    "prisma": "^5.x",
    "@types/express": "^4.x",
    "vitest": "^2.x",
    "tsx": "^4.x",
    "dotenv": "^16.x"
  }
}
```

---

## Key Design Decisions

1. **Express over Fastify**: Broader ecosystem compatibility with Slack SDKs and middleware. Fastify is fine too but Express has more examples in Slack docs.

2. **BullMQ over direct sends**: All outbound messages go through the queue. This gives us retry logic, rate limit compliance, scheduled sends, and observability for free.

3. **Standalone service**: Keeps Slack logic out of the main Next.js app. Can scale independently (Slack event spikes don't affect the dashboard).

4. **Shared Prisma schema**: The Slack models live in the same Postgres database as Elly's main schema. The migration adds tables without touching existing ones.

5. **Redis dual-use**: Same Redis instance for BullMQ queues and user mapping cache. Separate key prefixes (`queue:` vs `cache:`).
