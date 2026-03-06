# Elly Slack App — Sequential Build Plan for Claude Code

## How to Use This Document

This is a step-by-step action plan designed to be fed into Claude Code. Each phase builds on the previous one. Complete all steps in a phase before moving to the next. Each step includes acceptance criteria so you know when it's done.

---

## Phase 0: Project Scaffolding

### Step 0.1 — Initialize the project

```bash
mkdir elly-slack-service && cd elly-slack-service
npm init -y
npm install typescript @types/node tsx --save-dev
npx tsc --init
```

**Configure `tsconfig.json`:**
- `target`: `ES2022`
- `module`: `NodeNext`
- `moduleResolution`: `NodeNext`
- `outDir`: `./dist`
- `rootDir`: `./src`
- `strict`: `true`
- `esModuleInterop`: `true`

**Acceptance**: `npx tsx src/index.ts` runs without errors (empty file is fine).

### Step 0.2 — Install all dependencies

```bash
npm install @slack/web-api @slack/types @prisma/client bullmq express ioredis zod pino pino-pretty raw-body
npm install -D prisma @types/express vitest dotenv
```

**Acceptance**: `node -e "require('@slack/web-api')"` works.

### Step 0.3 — Create directory structure

Create every directory listed in `05-PROJECT-STRUCTURE.md`. Create placeholder `index.ts` files in each directory that re-export the module's public interface.

**Acceptance**: Directory tree matches the structure doc.

### Step 0.4 — Create `.env.example` and `src/config.ts`

Implement config loading with `zod` validation. All env vars from `03-API-CONTRACTS.md` Part 5 must be defined. Fail fast with clear error messages on missing vars.

```typescript
// src/config.ts
import { z } from "zod";

const envSchema = z.object({
  PORT: z.string().default("3001"),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  SLACK_CLIENT_ID: z.string(),
  SLACK_CLIENT_SECRET: z.string(),
  SLACK_SIGNING_SECRET: z.string(),
  SLACK_APP_ID: z.string(),
  ELLY_API_BASE_URL: z.string().url(),
  ELLY_INTERNAL_API_KEY: z.string(),
  DATABASE_URL: z.string(),
  REDIS_URL: z.string().default("redis://localhost:6379"),
  TOKEN_ENCRYPTION_KEY: z.string().min(32),
  BULLMQ_QUEUE_NAME: z.string().default("slack-messages"),
  BULLMQ_CONCURRENCY: z.string().default("10"),
  ENABLE_SLASH_COMMANDS: z.string().default("true"),
  ENABLE_FREE_TEXT_FEEDBACK: z.string().default("true"),
  ENABLE_AI_CONTENT_IN_MESSAGES: z.string().default("true"),
});

export const config = envSchema.parse(process.env);
```

**Acceptance**: Importing config with missing vars throws a clear zod validation error.

---

## Phase 1: Database Layer

### Step 1.1 — Extend Prisma schema with Slack models

Add the three models from `01-ARCHITECTURE.md` (SlackInstallation, SlackUserMapping, SlackMessage) and the enums to Elly's existing `schema.prisma`. If working in isolation without the full Elly schema, create stub models for Organization and User with just `id` fields.

**Acceptance**: `npx prisma validate` passes. `npx prisma migrate dev --name add_slack_models` runs.

### Step 1.2 — Build database access layer

Implement the three files in `src/db/`:

**`installations.ts`:**
- `findByOrgId(orgId: string)` — returns installation or null
- `findByTeamId(teamId: string)` — returns installation or null
- `upsert(data: CreateInstallationInput)` — create or update
- `markDisconnected(id: string)` — set status to disconnected
- `findAllActive()` — for health checks

**`userMappings.ts`:**
- `findByEmail(installationId: string, email: string)` — returns mapping or null
- `findByEllyUserId(installationId: string, ellyUserId: string)` — returns mapping or null
- `upsert(data: CreateMappingInput)` — create or update
- `bulkUpsert(installationId: string, mappings: CreateMappingInput[])` — batch
- `clearForInstallation(installationId: string)` — cleanup on uninstall

**`messages.ts`:**
- `create(data: CreateMessageInput)` — log outbound/inbound message
- `updateStatus(id: string, status: MessageStatus, slackTs?: string)` — update delivery status
- `findByThreadTs(installationId: string, threadTs: string)` — for threading context
- `findByCandidate(candidateId: string)` — message history for a candidate

**Acceptance**: Each function can be called against the local DB. Write a quick test script that creates an installation, adds a user mapping, and logs a message.

### Step 1.3 — Implement token encryption

Build `src/services/tokenEncryption.ts` with AES-256-GCM as specified in `04-OAUTH-AND-DISTRIBUTION.md`.

**Acceptance**: `encrypt("test-token")` → `decrypt(encrypted)` === `"test-token"`. Encrypted output contains IV, auth tag, and ciphertext.

---

## Phase 2: Slack Client & User Resolution

### Step 2.1 — Build Slack client wrapper

`src/clients/slackClient.ts`:
- Factory function: `createSlackClient(botToken: string)` → returns `WebClient` instance
- Built-in rate limit handling with exponential backoff
- Structured logging for all API calls
- Error wrapping with custom error types

**Acceptance**: Can call `client.auth.test()` with a valid token and get a response.

### Step 2.2 — Build Redis client

`src/clients/redis.ts`:
- Create `ioredis` client from config
- Helper functions: `cacheGet(key)`, `cacheSet(key, value, ttlSeconds)`, `cacheDel(key)`
- Key prefix: `elly:slack:cache:`

**Acceptance**: Can set and get a value from Redis.

### Step 2.3 — Build user resolver

`src/services/userResolver.ts`:
- `resolveUser(installationId: string, email: string)`: 
  1. Check Redis cache (`elly:slack:cache:user:{installationId}:{email}`)
  2. Check DB (`SlackUserMapping` table)
  3. Call `users.lookupByEmail` via Slack API
  4. Cache in both Redis (TTL: 24 hours) and DB
  5. Return `{ slackUserId, dmChannelId? }` or throw `UserNotFoundError`
- `openDmChannel(token: string, slackUserId: string)`:
  1. Call `conversations.open` 
  2. Return channel ID
  3. Cache in user mapping

**Acceptance**: Given a valid email, returns a Slack user ID. Second call for same email hits cache.

---

## Phase 3: Message Sending (Capability 1)

### Step 3.1 — Build Block Kit templates

Implement all four files in `src/templates/` following the exact Block Kit JSON from `02-MESSAGE-TEMPLATES.md`:

- `interviewBrief.ts` — export `buildInterviewBrief(data: PreInterviewBriefPayload): KnownBlock[]`
- `scorecardRequest.ts` — export `buildScorecardRequest(data: ScorecardRequestPayload): KnownBlock[]`
- `pipelineUpdate.ts` — export `buildPipelineUpdate(data: PipelineUpdatePayload): KnownBlock[]`
- `scorecardModal.ts` — export `buildScorecardModal(data: ScorecardModalPayload): View`
- `helpers.ts` — shared utilities: `contextFooter()`, `divider()`, `errorBlock()`, etc.

**Acceptance**: Each template function returns valid Block Kit JSON. Paste output into Slack's Block Kit Builder to verify rendering.

### Step 3.2 — Build message sender service

`src/services/messageSender.ts`:

```typescript
interface SendResult {
  success: boolean;
  messageId: string;
  slackTs?: string;
  error?: { code: string; message: string; retryable: boolean };
}

async function sendMessage(payload: SendMessageRequest): Promise<SendResult> {
  // 1. Look up installation by org ID
  // 2. Resolve recipient email → Slack user ID
  // 3. Open DM channel if needed
  // 4. Select template based on messageType
  // 5. Build Block Kit blocks from templateData
  // 6. Call chat.postMessage (or chat.update if threadTs)
  // 7. Log message to DB
  // 8. Return result
}
```

**Acceptance**: Can send a pre-interview brief DM to a real Slack user in a test workspace.

### Step 3.3 — Build BullMQ queue infrastructure

`src/queue/connection.ts`:
- Create BullMQ `Queue` instance for outbound messages
- Create separate `Queue` for background jobs (user sync, health checks)

`src/queue/producers.ts`:
- `enqueueSendMessage(payload, options?)` — add to message queue with optional delay and idempotency key
- `enqueueBulkSend(payloads)` — batch add
- `enqueueSyncUsers(orgId, teamId)` — trigger user resolution sync
- `enqueueHealthCheck()` — trigger installation health check

`src/queue/workers/sendMessage.worker.ts`:
- Process jobs by calling `messageSender.sendMessage()`
- Retry config: 3 retries, exponential backoff (1s, 5s, 30s)
- On `RATE_LIMITED`: re-queue with delay from Slack's `Retry-After` header
- On `USER_NOT_FOUND` or `WORKSPACE_DISCONNECTED`: fail permanently, log error
- On success: update message status in DB

**Acceptance**: Enqueue a message job → worker picks it up → message appears in Slack.

### Step 3.4 — Build internal API endpoints for Elly Core

These are the endpoints that Elly's main backend calls to trigger messages:

`routes/api.ts` (new route file for internal API, NOT Slack-facing):
- `POST /api/v1/messages/send` — validates request, enqueues job, returns message ID
- `POST /api/v1/messages/send-bulk` — validates batch, enqueues all, returns summary  
- `GET /api/v1/messages/:id/status` — returns message delivery status

Protected by `ELLY_INTERNAL_API_KEY` bearer auth.

**Acceptance**: `curl -X POST /api/v1/messages/send -H "Authorization: Bearer {key}" -d '{...}'` → returns `{ success: true, messageId: "..." }` → message arrives in Slack.

---

## Phase 4: Receiving Messages (Capability 2)

### Step 4.1 — Build Slack signature verification middleware

`src/server/middleware/verifySlackSignature.ts`:
- Read raw body (must parse before Express JSON middleware)
- Compute HMAC-SHA256 of `v0:{timestamp}:{body}` using signing secret
- Compare with `x-slack-signature` header
- Reject if timestamp is older than 5 minutes (replay protection)

**Acceptance**: Valid Slack requests pass. Tampered requests return 401.

### Step 4.2 — Build Events API handler

`src/server/routes/events.ts`:
- Handle `url_verification` challenge (required by Slack on setup)
- Handle `event_callback` → route by event type:
  - `message.im` → forward to feedback processor
  - `app_mention` → respond with help text
  - `app_uninstalled` → mark installation disconnected
  - `tokens_revoked` → mark installation disconnected

**Important**: Respond with 200 within 3 seconds. Process asynchronously.

**Acceptance**: Set the events URL in Slack app config → Slack verification succeeds. Send a DM to the bot → event received and logged.

### Step 4.3 — Build Interactions handler

`src/server/routes/interactions.ts`:
- Parse the `payload` form parameter (URL-encoded JSON)
- Route by interaction type:
  - `block_actions` → extract `action_id`, route to interaction handler
  - `view_submission` → extract modal data, route to scorecard submission handler

`src/services/interactionHandler.ts`:
- Parse `action_id` format: `{action}:{entity_id}:{sub_id}`
- Handle `rate:*` actions → call Elly API to record rating, update original message
- Handle `open_scorecard_modal:*` → open modal via `views.open`
- Handle scorecard modal submission → call Elly API with structured feedback data

**Acceptance**: Click a rating button in Slack → original message updates → Elly API receives the rating.

### Step 4.4 — Build feedback processor

`src/services/feedbackProcessor.ts`:
- Receive `message.im` events where `thread_ts` exists (replies to bot messages)
- Look up the parent message by `thread_ts` in the DB to get context (candidate, interview, job)
- If context found: forward text + context to Elly's feedback webhook
- If no context: respond asking what candidate this is about
- Respond in thread confirming feedback was captured

**Acceptance**: Reply to a scorecard request message → Elly receives structured feedback webhook.

### Step 4.5 — Build slash command handler

`src/server/routes/commands.ts`:
- Receive `/elly` command
- Parse subcommand: `status`, `pipeline`, `feedback`, `help`

`src/services/commandHandler.ts`:
- `handleStatus(query, orgId, userId)` → search Elly API for candidate, return pipeline position
- `handlePipeline(orgId, userId)` → fetch active jobs + candidate counts, return summary
- `handleFeedback(query, orgId, userId, triggerId)` → search for candidate, open scorecard modal
- `handleHelp()` → return usage text

**Important**: Respond within 3 seconds with acknowledgment. Use `response_url` for delayed responses.

**Acceptance**: Type `/elly help` in Slack → get usage response. Type `/elly pipeline` → get job pipeline summary.

---

## Phase 5: OAuth & Installation

### Step 5.1 — Build OAuth routes

`src/server/routes/oauth.ts`:
- `GET /slack/install` — generate state, redirect to Slack OAuth
- `GET /slack/oauth/callback` — validate state, exchange code, store installation, redirect to Elly dashboard

Follow the exact flow in `04-OAUTH-AND-DISTRIBUTION.md`.

**Acceptance**: Full OAuth flow works — click install → approve in Slack → redirected to Elly dashboard with success → installation record in DB.

### Step 5.2 — Build installation health checker

`src/queue/workers/healthCheck.worker.ts`:
- Runs every 6 hours (BullMQ repeatable job)
- For each active installation: call `auth.test` with decrypted token
- If token is invalid: mark disconnected, queue admin notification

**Acceptance**: Run health check → active installations verified → disconnected ones flagged.

### Step 5.3 — Build user sync worker

`src/queue/workers/syncUsers.worker.ts`:
- Triggered after OAuth install
- Fetches all Elly users for the org
- For each: resolve email → Slack user ID
- Bulk upsert mappings
- Log results

**Acceptance**: After install, all existing Elly users are mapped to Slack user IDs.

---

## Phase 6: Server Assembly & Testing

### Step 6.1 — Wire up the Express app

`src/server/app.ts`:
- Raw body parsing (for signature verification) BEFORE JSON parsing
- Mount routes: `/slack/events`, `/slack/interactions`, `/slack/commands`, `/slack/install`, `/slack/oauth/callback`, `/api/v1/messages/*`, `/health`
- Error handling middleware
- Request logging via pino

`src/index.ts`:
- Load config
- Connect to DB (Prisma)
- Connect to Redis
- Start HTTP server
- Start BullMQ workers
- Graceful shutdown handler (SIGTERM/SIGINT)

**Acceptance**: `npm run dev` starts the server. Health endpoint returns 200.

### Step 6.2 — Write unit tests

Priority test files:
1. `tests/unit/services/userResolver.test.ts` — mock Slack API, test cache flow
2. `tests/unit/services/interactionHandler.test.ts` — test action_id parsing and routing
3. `tests/unit/templates/interviewBrief.test.ts` — validate Block Kit output structure
4. `tests/unit/services/tokenEncryption.test.ts` — encrypt/decrypt roundtrip

**Acceptance**: `npm test` runs all tests and they pass.

### Step 6.3 — Write integration tests

Use Slack's test fixtures and mock server:
1. `tests/integration/events.test.ts` — simulate Slack event delivery with valid signature
2. `tests/integration/interactions.test.ts` — simulate button click payloads
3. `tests/integration/oauth.test.ts` — mock OAuth token exchange

**Acceptance**: Integration tests pass against local server.

### Step 6.4 — Create Docker setup

`Dockerfile`:
- Node 20 alpine
- Multi-stage build (builder + runner)
- Run as non-root user
- Health check on `/health`

`docker-compose.yml`:
- Service: `slack-service` (the app)
- Service: `redis` (Redis 7)
- Service: `postgres` (for local dev if needed)
- Volume mounts for local development

**Acceptance**: `docker-compose up` starts all services. Health check passes.

---

## Phase 7: Elly Core Integration Hooks

These changes go in Elly's main codebase (NOT the Slack service).

### Step 7.1 — Add Slack service client to Elly Core

Create an internal HTTP client in Elly's Next.js app that calls the Slack service's API:

```typescript
// lib/slack/slackServiceClient.ts
class SlackServiceClient {
  async sendMessage(payload: SendMessageRequest): Promise<SendMessageResponse>
  async sendBulk(payloads: SendMessageRequest[]): Promise<BulkSendResponse>
  async getMessageStatus(messageId: string): Promise<MessageStatusResponse>
}
```

### Step 7.2 — Hook into interview scheduling

In Elly's interview scheduling flow, after an interview is confirmed:
- Check if the org has an active Slack installation
- If yes, enqueue a pre-interview brief with calculated delay
- Store the scheduled message ID for cancellation if the interview changes

### Step 7.3 — Hook into AI interview completion

After an AI interview session ends:
- Generate interview notes summary
- Send scorecard request to the human interviewer via Slack
- Thread it under the original brief if one was sent

### Step 7.4 — Hook into pipeline stage changes

When a candidate moves stages:
- Determine notification recipients based on role (hiring manager gets notified)
- Check user's Slack notification preferences
- Send pipeline update if enabled

### Step 7.5 — Add Slack integration settings UI

In Elly's dashboard:
- Settings → Integrations → Slack section
- Install/disconnect flow
- Per-user notification preferences
- Global notification toggles (brief, scorecard, pipeline updates)

---

## Phase 8: App Directory Prep

### Step 8.1 — Create public landing page

Build `elly.ai/integrations/slack` with:
- Feature overview
- Screenshots of Slack messages
- "Add to Slack" button
- FAQ

### Step 8.2 — Submit to Slack App Directory

Complete the submission form with:
- All scope justifications (from `04-OAUTH-AND-DISTRIBUTION.md`)
- Privacy policy URL
- Support URL
- Test workspace credentials
- App manifest

### Step 8.3 — Address review feedback

Slack typically takes 1-2 weeks for review. Common feedback areas:
- Scope justification clarity
- Error handling edge cases
- Uninstall cleanup completeness

---

## Execution Order Summary

| Phase | Duration Est. | Dependencies |
|-------|--------------|--------------|
| Phase 0: Scaffolding | 1-2 hours | None |
| Phase 1: Database | 2-3 hours | Phase 0 |
| Phase 2: Slack Client | 2-3 hours | Phase 1 |
| Phase 3: Send Messages | 4-6 hours | Phase 2 |
| Phase 4: Receive Messages | 4-6 hours | Phase 3 |
| Phase 5: OAuth | 2-3 hours | Phase 1 |
| Phase 6: Assembly & Tests | 3-4 hours | Phase 3 + 4 + 5 |
| Phase 7: Elly Core Hooks | 4-6 hours | Phase 6 (can parallel) |
| Phase 8: App Directory | 2-3 hours + review | Phase 7 |

**Total estimated build time**: 24-36 hours of focused coding
**Critical path**: Phases 0 → 1 → 2 → 3 → 6 (MVP for outbound messages)
