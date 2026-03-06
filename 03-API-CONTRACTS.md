# Elly Slack App — API & Integration Contracts

## Overview

This document defines every interface between Elly's existing platform and the new Slack Integration Service, as well as the contracts between the Slack Integration Service and Slack's APIs.

---

## System Boundary Diagram

```
┌──────────────────────┐     Internal API      ┌─────────────────────────┐     Slack Web API     ┌──────────┐
│                      │  ──────────────────►   │                         │  ──────────────────►  │          │
│   Elly Core API      │                        │  Slack Integration      │                       │  Slack   │
│   (Next.js)          │  ◄──────────────────   │  Service                │  ◄──────────────────  │          │
│                      │     Webhook callbacks  │  (Express/Fastify)      │     Events + Actions  │          │
└──────────────────────┘                        └─────────────────────────┘                       └──────────┘
         │                                               │
         ▼                                               ▼
┌──────────────────────┐                        ┌─────────────────────────┐
│   Elly DB (Postgres) │                        │   Redis Cache           │
│   via Prisma         │                        │   (user mappings,       │
│                      │                        │    rate limit state)    │
└──────────────────────┘                        └─────────────────────────┘
```

---

## Part 1: Elly Core → Slack Service (Outbound Messages)

### 1.1 Send Message Endpoint

The Elly Core API calls this when it needs to send a Slack message.

```
POST /api/v1/messages/send
```

**Headers:**
```
Authorization: Bearer {internal_service_token}
Content-Type: application/json
X-Elly-Org-Id: {organization_id}
```

**Request Body:**

```typescript
interface SendMessageRequest {
  // Routing
  organizationId: string;
  recipientEmail: string;          // used to resolve Slack user
  channelOverride?: string;        // optional: send to channel instead of DM
  threadTs?: string;               // optional: reply in existing thread

  // Message content
  messageType: SlackMessageType;
  templateData: Record<string, any>;  // type-specific payload (see 02-MESSAGE-TEMPLATES.md)

  // Elly context (for tracking and threading)
  candidateId?: string;
  jobId?: string;
  interviewId?: string;
  ellyUserId?: string;

  // Options
  priority?: "high" | "normal" | "low";  // affects queue priority
  scheduledFor?: string;                  // ISO 8601 — delayed send
  idempotencyKey?: string;                // prevent duplicate sends
}
```

**Response:**

```typescript
interface SendMessageResponse {
  success: boolean;
  messageId: string;              // Elly's internal message ID
  slackTs?: string;               // Slack message timestamp (if sent immediately)
  status: "queued" | "sent" | "failed";
  error?: {
    code: string;
    message: string;
    retryable: boolean;
  };
}
```

**Error Codes:**

| Code | Meaning | Retryable |
|------|---------|-----------|
| `USER_NOT_FOUND` | No Slack user matches the email | No |
| `WORKSPACE_DISCONNECTED` | Bot token invalid/revoked | No |
| `RATE_LIMITED` | Slack rate limit hit | Yes |
| `CHANNEL_NOT_FOUND` | Channel override doesn't exist | No |
| `TEMPLATE_ERROR` | Invalid template data | No |
| `INTERNAL_ERROR` | Service error | Yes |

### 1.2 Bulk Send Endpoint

For batch operations (e.g., notify all interviewers for tomorrow's interviews).

```
POST /api/v1/messages/send-bulk
```

```typescript
interface BulkSendRequest {
  organizationId: string;
  messages: SendMessageRequest[];  // max 50 per batch
}

interface BulkSendResponse {
  results: Array<{
    index: number;
    success: boolean;
    messageId?: string;
    error?: { code: string; message: string };
  }>;
  summary: {
    total: number;
    sent: number;
    queued: number;
    failed: number;
  };
}
```

### 1.3 Message Status Endpoint

```
GET /api/v1/messages/{messageId}/status
```

```typescript
interface MessageStatusResponse {
  messageId: string;
  status: "queued" | "sent" | "delivered" | "failed";
  slackTs?: string;
  sentAt?: string;
  interactions: Array<{
    type: string;
    userId: string;
    timestamp: string;
    data: Record<string, any>;
  }>;
}
```

---

## Part 2: Slack Service → Elly Core (Inbound Events)

### 2.1 Interaction Webhook

When a user interacts with an Elly message in Slack, the Slack Service calls back to Elly Core.

```
POST /api/webhooks/slack/interaction
```

**Headers:**
```
Authorization: Bearer {internal_service_token}
Content-Type: application/json
X-Slack-Signature: {verified_upstream}
```

```typescript
interface SlackInteractionWebhook {
  // Context
  organizationId: string;
  slackUserId: string;
  ellyUserId?: string;            // resolved if mapping exists
  slackUserEmail: string;

  // Interaction details
  interactionType: "button_click" | "dropdown_select" | "modal_submit" | "message_reply";

  // Parsed action data
  action: {
    actionId: string;             // e.g., "rate:strong_yes"
    blockId?: string;             // e.g., "scorecard_rating:cand_123:int_456"
    value: string;
    triggerId?: string;           // for opening modals
  };

  // Elly entity references (parsed from action_id/block_id)
  candidateId?: string;
  jobId?: string;
  interviewId?: string;

  // Original message context
  originalMessageTs: string;
  threadTs?: string;
  channelId: string;

  // For message_reply type
  replyText?: string;

  // For modal_submit type
  modalData?: Record<string, any>;

  // Raw Slack payload (for debugging)
  rawPayload: Record<string, any>;
}
```

**Response from Elly Core:**

```typescript
interface InteractionResponse {
  success: boolean;

  // Optional: tell Slack Service to send a follow-up
  followUpMessage?: {
    text: string;
    blocks?: any[];
    threadTs?: string;
    replaceOriginal?: boolean;
  };

  error?: {
    code: string;
    message: string;
    userFacingMessage?: string;   // shown to user in Slack
  };
}
```

### 2.2 Free-Text Feedback Webhook

When a user replies to a bot message in a DM thread with plain text.

```
POST /api/webhooks/slack/feedback
```

```typescript
interface FreeTextFeedbackWebhook {
  organizationId: string;
  ellyUserId?: string;
  slackUserEmail: string;
  text: string;
  threadTs: string;               // links to original message
  messageTs: string;

  // Context resolved from thread parent
  candidateId?: string;
  jobId?: string;
  interviewId?: string;
}
```

Elly Core processes this through the AI feedback extraction pipeline and stores structured feedback.

### 2.3 Slash Command Webhook

```
POST /api/webhooks/slack/command
```

```typescript
interface SlashCommandWebhook {
  organizationId: string;
  command: string;                // e.g., "/elly"
  args: string;                   // e.g., "status John Smith"
  parsedCommand: {
    action: "status" | "pipeline" | "feedback" | "help";
    query?: string;
  };
  slackUserId: string;
  ellyUserId?: string;
  responseUrl: string;            // for delayed responses
  triggerId: string;              // for opening modals
}
```

---

## Part 3: OAuth & Installation Flow

### 3.1 Install Initiation

```
GET /api/slack/install?org_id={elly_org_id}
```

Redirects to Slack OAuth authorization URL with:
- `client_id`: Elly's Slack app client ID
- `scope`: `chat:write,users:read,users:read.email,im:write,im:history,commands`
- `redirect_uri`: `https://api.elly.ai/api/slack/oauth/callback`
- `state`: encrypted `{elly_org_id, nonce}` for CSRF protection

### 3.2 OAuth Callback

```
GET /api/slack/oauth/callback?code={code}&state={state}
```

1. Validate `state` parameter (decrypt, verify nonce)
2. Exchange `code` for access token via `oauth.v2.access`
3. Store `SlackInstallation` record
4. Redirect to Elly dashboard with success message

### 3.3 Uninstall Handler

Slack sends `app_uninstalled` event:
1. Mark `SlackInstallation` as disconnected
2. Clear cached user mappings
3. Notify Elly admin

---

## Part 4: Elly Core Connection Points

These are the existing Elly systems that need to integrate with the Slack service:

### 4.1 Interview Scheduling System

**Existing**: Elly already tracks interviews with calendar integrations.

**New hook**: When an interview is scheduled or approaches, fire a `SEND_INTERVIEW_BRIEF` job to the Slack service queue.

```typescript
// In Elly's interview scheduling service
async function onInterviewScheduled(interview: Interview) {
  await slackJobQueue.add("send-message", {
    type: "INTERVIEW_BRIEF",
    organizationId: interview.organizationId,
    recipientEmail: interview.interviewer.email,
    candidateId: interview.candidateId,
    interviewId: interview.id,
    jobId: interview.jobId,
    // ... template data
  }, {
    delay: calculateDelayUntilBriefTime(interview.startTime),
    jobId: `interview-brief-${interview.id}`,  // idempotency
  });
}
```

### 4.2 AI Application Review System

**Existing**: Elly's 8-prompt AI review pipeline generates candidate evaluations.

**New hook**: After AI review completes, optionally notify the hiring manager with a summary.

```typescript
async function onAIReviewComplete(review: AIReview) {
  const job = await review.getJob();
  const hiringManager = await job.getHiringManager();

  if (hiringManager.slackNotificationsEnabled) {
    await slackJobQueue.add("send-message", {
      type: "PIPELINE_UPDATE",
      organizationId: job.organizationId,
      recipientEmail: hiringManager.email,
      candidateId: review.candidateId,
      jobId: job.id,
      templateData: {
        candidateName: review.candidate.name,
        newStage: "AI Review Complete",
        aggregateScore: review.overallScore,
        // ...
      },
    });
  }
}
```

### 4.3 AI Interviewer (VAPI)

**Existing**: Elly's VAPI-based AI interviewer conducts interviews and generates transcripts/notes.

**New hook**: After AI interview session ends, send scorecard request to the human interviewer.

```typescript
async function onAIInterviewComplete(session: InterviewSession) {
  const notes = await generateInterviewNotes(session);

  await slackJobQueue.add("send-message", {
    type: "SCORECARD_REQUEST",
    organizationId: session.organizationId,
    recipientEmail: session.interviewer.email,
    candidateId: session.candidateId,
    interviewId: session.interviewId,
    templateData: {
      aiInterviewNotesSummary: notes.summary,
      candidateName: session.candidate.name,
      roleTitle: session.job.title,
    },
  });
}
```

### 4.4 Permissions Model

**Existing**: Elly has three roles — Admin, Hiring Manager, Interviewer.

**Slack mapping**:
- **Admin**: Can install/uninstall Slack app, configure notification preferences
- **Hiring Manager**: Receives pipeline updates, can use `/elly pipeline` and `/elly status`
- **Interviewer**: Receives interview briefs and scorecard requests

The Slack service checks Elly permissions before processing slash commands and only returns data the user's role permits.

### 4.5 Credit System

**Existing**: Elly uses a credit-based pricing model across Free, Starter, and Growth tiers.

**Slack impact**: Slack messages themselves don't consume credits. However, AI-generated content in messages (candidate summaries, suggested questions, feedback extraction) uses the same credit pool as other AI features. The Slack service checks available credits before generating AI content and gracefully degrades (sends message without AI summary) if credits are exhausted.

---

## Part 5: Environment Configuration

```env
# Slack App Credentials
SLACK_CLIENT_ID=
SLACK_CLIENT_SECRET=
SLACK_SIGNING_SECRET=
SLACK_APP_ID=

# Elly Internal API
ELLY_API_BASE_URL=https://api.elly.ai
ELLY_INTERNAL_API_KEY=

# Database
DATABASE_URL=postgresql://...

# Redis
REDIS_URL=redis://...

# Encryption
TOKEN_ENCRYPTION_KEY=          # AES-256 key for bot token encryption

# Queue
BULLMQ_QUEUE_NAME=slack-messages
BULLMQ_CONCURRENCY=10

# Feature Flags
ENABLE_SLASH_COMMANDS=true
ENABLE_FREE_TEXT_FEEDBACK=true
ENABLE_AI_CONTENT_IN_MESSAGES=true
```
