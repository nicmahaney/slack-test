# Elly Slack App — Architecture Overview

## Purpose

Build a distributable Slack app (listed on the Slack App Directory) that serves as Elly's AI Recruiting Coordinator. The app allows Elly to proactively communicate with hiring team members inside Slack — sending interview briefs, collecting feedback, and relaying candidate updates — so that no one on the hiring team ever needs to log into the ATS.

---

## System Context

```
┌─────────────────────────────────────────────────────────────┐
│                     ELLY PLATFORM                           │
│                                                             │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────┐ │
│  │ Elly DB  │  │ Elly API     │  │ Event/Job Processor   │ │
│  │ (Prisma) │◄─┤ (Next.js)    │◄─┤ (BullMQ / cron)      │ │
│  └──────────┘  └──────┬───────┘  └───────────┬───────────┘ │
│                       │                       │             │
│                       ▼                       ▼             │
│              ┌────────────────────────────────┐             │
│              │   Slack Integration Service    │             │
│              │   (standalone microservice)    │             │
│              └────────────┬───────────────────┘             │
│                           │                                 │
└───────────────────────────┼─────────────────────────────────┘
                            │
                            ▼
                   ┌────────────────┐
                   │   Slack API    │
                   │  (Web API +    │
                   │   Events API)  │
                   └────────┬───────┘
                            │
                            ▼
                   ┌────────────────┐
                   │  Customer's    │
                   │  Slack         │
                   │  Workspace     │
                   └────────────────┘
```

---

## Core Capabilities

### Capability 1: Send Messages (Outbound)

Elly's backend triggers messages into a customer's Slack workspace. Messages are sent to specific users identified by their email address (which Elly already has from the ATS data).

**Trigger sources:**
- Calendar events (interview starting soon)
- Pipeline stage changes (candidate moved to new stage)
- AI Interview completion (notes + scorecard ready)
- Manual actions by admins in Elly dashboard

**Message types:**
- Pre-interview brief (DM to interviewer)
- Post-interview scorecard request (DM to interviewer)
- Pipeline update (channel post or DM to hiring manager)
- Candidate status change notifications
- Scheduling confirmations/requests

**Technical flow:**
1. Elly event triggers a job in the queue (BullMQ)
2. Job processor calls Slack Integration Service
3. Service resolves email → Slack user ID via `users.lookupByEmail`
4. Service sends message via `chat.postMessage` using Block Kit
5. Message delivery status logged back to Elly DB

### Capability 2: Receive Messages (Inbound)

Interviewers and hiring managers interact with Elly's messages in Slack, and those interactions flow back into Elly's system.

**Interaction types:**
- Button clicks (scorecard ratings, approve/reject, schedule confirm)
- Dropdown selections (reschedule time slots, feedback categories)
- Free-text replies in DM threads (open-ended feedback)
- Slash commands (`/elly status <candidate>`, `/elly pipeline`)

**Technical flow:**
1. Slack sends event/interaction payload to Elly's public endpoint
2. Slack Integration Service validates the request signature
3. Service parses the interaction type and extracts data
4. Service calls Elly API with structured payload
5. Elly processes the data (update scorecard, log feedback, etc.)
6. Service optionally sends a confirmation message back

---

## User Identity Mapping

The bridge between Elly and Slack is **email**. Elly already stores user emails as part of the team/organization setup.

### Mapping Strategy

```
Elly User Record          Slack Workspace
┌──────────────┐          ┌──────────────┐
│ id: "usr_123"│          │ id: "U07ABC"│
│ email: "x@co"│ ──map──► │ email: "x@co"│
│ role: "HM"   │          │ name: "Sarah"│
└──────────────┘          └──────────────┘
```

**On workspace install:**
1. Store workspace `team_id` and `bot_token` in Elly DB
2. Optionally bulk-resolve existing Elly users → Slack user IDs
3. Cache mapping in `slack_user_mappings` table

**On message send:**
1. Check cache for Slack user ID
2. If miss → call `users.lookupByEmail`
3. Cache result
4. Send message to resolved user ID

---

## Data Model Additions

These tables/models get added to Elly's existing Prisma schema:

```prisma
model SlackInstallation {
  id              String   @id @default(cuid())
  organizationId  String   @unique
  teamId          String   @unique    // Slack workspace ID
  teamName        String
  botToken        String               // encrypted
  botUserId       String
  installerUserId String
  scopes          String[]
  installedAt     DateTime @default(now())
  updatedAt       DateTime @updatedAt

  organization    Organization @relation(fields: [organizationId], references: [id])
  userMappings    SlackUserMapping[]
}

model SlackUserMapping {
  id               String   @id @default(cuid())
  installationId   String
  ellyUserId       String
  slackUserId      String
  slackEmail       String
  dmChannelId      String?  // cached DM channel for faster sends
  resolvedAt       DateTime @default(now())

  installation     SlackInstallation @relation(fields: [installationId], references: [id])
  ellyUser         User @relation(fields: [ellyUserId], references: [id])

  @@unique([installationId, ellyUserId])
  @@unique([installationId, slackUserId])
}

model SlackMessage {
  id              String   @id @default(cuid())
  installationId  String
  channelId       String
  messageTs       String     // Slack message timestamp (unique ID)
  threadTs        String?    // parent thread timestamp
  type            SlackMessageType
  direction       MessageDirection
  ellyUserId      String?
  candidateId     String?
  jobId           String?
  interviewId     String?
  payload         Json       // full Block Kit payload or incoming event
  status          MessageStatus @default(SENT)
  createdAt       DateTime @default(now())

  @@index([installationId, messageTs])
  @@index([candidateId])
}

enum SlackMessageType {
  INTERVIEW_BRIEF
  SCORECARD_REQUEST
  PIPELINE_UPDATE
  SCHEDULING
  FEEDBACK_RESPONSE
  FREE_TEXT
  COMMAND_RESPONSE
}

enum MessageDirection {
  OUTBOUND
  INBOUND
}

enum MessageStatus {
  QUEUED
  SENT
  DELIVERED
  FAILED
  INTERACTION_RECEIVED
}
```

---

## Slack App Configuration

### Required Scopes (Bot Token)

| Scope | Purpose |
|-------|---------|
| `chat:write` | Send messages as Elly bot |
| `users:read` | List workspace users |
| `users:read.email` | Look up users by email |
| `im:write` | Open DM conversations |
| `im:history` | Read DM replies |
| `commands` | Register slash commands |

### Event Subscriptions

| Event | Purpose |
|-------|---------|
| `message.im` | Receive DM replies to the bot |
| `app_mention` | Respond when @Elly is mentioned in channels |

### Interactivity

- **Request URL**: `https://api.elly.ai/slack/interactions`
- Handles: button clicks, dropdown selections, modal submissions
- All interactive components include `action_id` prefixed with context: `scorecard_rating:{candidateId}:{interviewId}`

### Slash Commands

| Command | Description |
|---------|-------------|
| `/elly status [candidate]` | Get candidate pipeline status |
| `/elly pipeline` | View active pipeline summary |
| `/elly feedback [candidate]` | Open feedback modal for candidate |
| `/elly help` | Show available commands |

---

## Security Requirements

1. **Request verification**: Validate all incoming requests using Slack signing secret (`x-slack-signature` header)
2. **Token encryption**: Bot tokens encrypted at rest (AES-256) in the database
3. **Token rotation**: Support OAuth token refresh flow
4. **Scope minimization**: Request only necessary scopes
5. **Rate limiting**: Respect Slack's rate limits (Tier 1-4) with exponential backoff
6. **Audit logging**: Log all outbound messages and inbound interactions

---

## Deployment Architecture

The Slack Integration Service runs as a standalone service with:

- **HTTP server** (Express/Fastify) for receiving Slack events + interactions
- **Job queue consumer** (BullMQ) for processing outbound message jobs
- **Internal API client** for communicating with Elly's main API
- **Redis** for caching user mappings and rate limit tracking

This keeps Slack logic isolated from the main Elly API and allows independent scaling.
