# Elly Slack App — OAuth Flow & App Directory Submission

## Overview

This document covers the OAuth installation flow, token management, and the requirements for listing the app on the Slack App Directory so any team can install it.

---

## OAuth 2.0 Flow

### Step-by-Step

```
┌──────────┐     1. Click "Add to Slack"      ┌──────────────┐
│  Elly    │  ─────────────────────────────►   │  Slack OAuth  │
│  Admin    │                                   │  Consent      │
│  Dashboard│  ◄─────────────────────────────   │  Screen       │
│           │     4. Redirect with code         │               │
└─────┬─────┘                                   └───────┬───────┘
      │                                                 │
      │  5. Exchange code for token                     │  2. User reviews scopes
      ▼                                                 │  3. User approves
┌──────────────┐                                        │
│  Elly Slack  │  ──── oauth.v2.access ────────────────►│
│  Service     │  ◄─── bot_token, team_id ─────────────│
│              │                                        │
└──────────────┘
```

### 1. Install Button

Placed in Elly's dashboard under Settings → Integrations → Slack.

```html
<a href="https://slack.com/oauth/v2/authorize?
  client_id={SLACK_CLIENT_ID}&
  scope=chat:write,users:read,users:read.email,im:write,im:history,commands&
  redirect_uri=https://api.elly.ai/api/slack/oauth/callback&
  state={encrypted_state}">
  <img alt="Add to Slack" height="40" width="139"
    src="https://platform.slack-edge.com/img/add_to_slack.png" />
</a>
```

### 2. State Parameter

The `state` parameter prevents CSRF attacks and carries context:

```typescript
interface OAuthState {
  organizationId: string;     // which Elly org is installing
  userId: string;             // who initiated the install
  nonce: string;              // random string for CSRF
  expiresAt: number;          // Unix timestamp (15 min TTL)
}

// Encrypt before sending
const state = encrypt(JSON.stringify(oauthState), STATE_ENCRYPTION_KEY);
```

### 3. Callback Handler

```typescript
async function handleOAuthCallback(code: string, state: string) {
  // 1. Decrypt and validate state
  const oauthState = decrypt(state, STATE_ENCRYPTION_KEY);
  if (Date.now() > oauthState.expiresAt) throw new Error("State expired");

  // 2. Exchange code for token
  const response = await slack.oauth.v2.access({
    client_id: SLACK_CLIENT_ID,
    client_secret: SLACK_CLIENT_SECRET,
    code,
    redirect_uri: REDIRECT_URI,
  });

  // 3. Store installation
  await prisma.slackInstallation.upsert({
    where: { organizationId: oauthState.organizationId },
    create: {
      organizationId: oauthState.organizationId,
      teamId: response.team.id,
      teamName: response.team.name,
      botToken: encrypt(response.access_token),
      botUserId: response.bot_user_id,
      installerUserId: oauthState.userId,
      scopes: response.scope.split(","),
    },
    update: {
      botToken: encrypt(response.access_token),
      botUserId: response.bot_user_id,
      scopes: response.scope.split(","),
      updatedAt: new Date(),
    },
  });

  // 4. Trigger initial user mapping
  await slackJobQueue.add("sync-users", {
    organizationId: oauthState.organizationId,
    teamId: response.team.id,
  });

  // 5. Redirect to success page
  return redirect(`/dashboard/settings/integrations?slack=connected`);
}
```

### 4. Token Storage & Encryption

Bot tokens are sensitive — treat them like passwords.

```typescript
import { createCipheriv, createDecipheriv, randomBytes } from "crypto";

const ALGORITHM = "aes-256-gcm";

function encryptToken(token: string): string {
  const iv = randomBytes(16);
  const cipher = createCipheriv(ALGORITHM, TOKEN_ENCRYPTION_KEY, iv);
  const encrypted = Buffer.concat([cipher.update(token), cipher.final()]);
  const authTag = cipher.getAuthTag();
  return `${iv.toString("hex")}:${authTag.toString("hex")}:${encrypted.toString("hex")}`;
}

function decryptToken(stored: string): string {
  const [ivHex, authTagHex, encryptedHex] = stored.split(":");
  const decipher = createDecipheriv(ALGORITHM, TOKEN_ENCRYPTION_KEY, Buffer.from(ivHex, "hex"));
  decipher.setAuthTag(Buffer.from(authTagHex, "hex"));
  return Buffer.concat([decipher.update(Buffer.from(encryptedHex, "hex")), decipher.final()]).toString();
}
```

---

## Token Lifecycle Management

### Rotation

Slack bot tokens don't expire by default, but can be revoked. Monitor for `tokens_revoked` events.

### Health Check

Run a periodic check (every 6 hours) that calls `auth.test` for each stored token:

```typescript
async function healthCheckInstallations() {
  const installations = await prisma.slackInstallation.findMany({
    where: { status: "ACTIVE" },
  });

  for (const inst of installations) {
    try {
      const token = decryptToken(inst.botToken);
      await slackClient.auth.test({ token });
    } catch (err) {
      if (err.data?.error === "token_revoked" || err.data?.error === "invalid_auth") {
        await prisma.slackInstallation.update({
          where: { id: inst.id },
          data: { status: "DISCONNECTED" },
        });
        // Notify Elly admin
        await notifyAdmin(inst.organizationId, "Slack disconnected — please reinstall.");
      }
    }
  }
}
```

---

## App Directory Requirements

To list on the Slack App Directory, the app must meet these requirements:

### Required App Manifest Fields

```yaml
display_information:
  name: Elly
  description: AI Recruiting Coordinator — interview briefs, scorecards, and pipeline updates in Slack
  long_description: |
    Elly is an AI-native recruiting platform that brings your hiring
    pipeline into Slack. Interviewers get pre-interview briefs with
    candidate highlights and suggested questions. After interviews,
    Elly collects feedback through interactive scorecards right in
    Slack. Hiring managers get real-time pipeline updates without
    ever logging into an ATS.
  background_color: "#4F46E5"

features:
  bot_user:
    display_name: Elly
    always_online: true
  slash_commands:
    - command: /elly
      description: Interact with Elly recruiting assistant
      usage_hint: "[status|pipeline|feedback|help] [query]"
      url: https://api.elly.ai/slack/commands

oauth_config:
  redirect_urls:
    - https://api.elly.ai/api/slack/oauth/callback
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
      - im:write
      - im:history
      - commands

settings:
  event_subscriptions:
    request_url: https://api.elly.ai/slack/events
    bot_events:
      - message.im
      - app_mention
      - app_uninstalled
      - tokens_revoked
  interactivity:
    is_enabled: true
    request_url: https://api.elly.ai/slack/interactions
  org_deploy_enabled: false
  socket_mode_enabled: false
```

### App Review Checklist

Slack reviews every app before listing. Key requirements:

1. **Landing page**: Public page explaining what Elly does with Slack (e.g., `elly.ai/integrations/slack`)
2. **Privacy policy**: Must be accessible from the app listing
3. **Support URL**: Where users can get help
4. **Redirect URL consistency**: Must match exactly what's registered
5. **Scope justification**: Explain why each scope is needed in the submission form
6. **Error handling**: App must handle all Slack API errors gracefully
7. **Uninstall handling**: Must handle `app_uninstalled` event and clean up
8. **Rate limit compliance**: Must implement proper backoff
9. **Security**: HTTPS only, signed request validation, token encryption
10. **Testing**: Provide a test workspace or demo credentials for Slack reviewers

### Scope Justifications (for submission)

| Scope | Justification |
|-------|---------------|
| `chat:write` | Send interview briefs, scorecard requests, and pipeline updates to team members |
| `users:read` | Resolve team members for message delivery |
| `users:read.email` | Match Elly user accounts to Slack users via email address |
| `im:write` | Open direct message conversations with interviewers |
| `im:history` | Read replies to Elly's messages for feedback collection |
| `commands` | Provide /elly command for pipeline status and feedback |

---

## Elly Dashboard UI Requirements

### Settings → Integrations → Slack

**Disconnected state:**
- "Add to Slack" button
- Brief description of what the integration enables
- Link to docs

**Connected state:**
- Workspace name and connection date
- Status indicator (healthy/unhealthy)
- "Disconnect" button (with confirmation)
- Notification preferences section:
  - Toggle: Send pre-interview briefs (default: on)
  - Toggle: Send post-interview scorecard requests (default: on)
  - Toggle: Send pipeline update notifications (default: on)
  - Select: Default brief timing (15 min / 30 min / 1 hour before)
  - Select: Notification channel (DM only / specific channel)
