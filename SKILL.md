---
name: add-feishu-channel
description: "Adds Feishu (Lark) messaging channel to NanoClaw via the skills engine. Applies deterministic code changes — FeishuChannel class, unit tests, barrel import, and @larksuiteoapi/node-sdk dependency — then guides interactive bot setup including Feishu app creation, environment configuration, chat registration, and WebSocket connection verification. Use when integrating Feishu or Lark bot support into a NanoClaw instance, adding a new messaging channel, or configuring Feishu WebSocket event subscriptions."
---

# Add Feishu Channel

Adds Feishu (Lark) support to NanoClaw using the skills engine for deterministic code changes, then walks through interactive setup.

## Phase 1: Pre-flight

### Check if already applied

Read `.nanoclaw/state.yaml`. If `feishu` is in `applied_skills`, skip to Phase 3 (Setup). The code changes are already in place.

### Ask the user

Use `AskUserQuestion` to collect configuration:

```
AskUserQuestion: Do you have a Feishu app ID and secret, or do you need to create a bot app?
```

If they have credentials, collect them now. If not, create the app in Phase 3.

## Phase 2: Apply Code Changes

Run the skills engine to apply this skill's code package. The package files are in this directory alongside this SKILL.md.

### 1. Initialize skills system (if needed)

If `.nanoclaw/` directory doesn't exist yet:

```bash
npx tsx scripts/apply-skill.ts --init
```

### 2. Apply the skill

```bash
npx tsx scripts/apply-skill.ts .claude/skills/add-feishu
```

This deterministically:
- Adds `src/channels/feishu.ts` (FeishuChannel class with self-registration via `registerChannel`)
- Adds `src/channels/feishu.test.ts` (unit tests with Lark SDK mock)
- Appends `import './feishu.js'` to the channel barrel file `src/channels/index.ts`
- Installs the `@larksuiteoapi/node-sdk` npm dependency
- Records the application in `.nanoclaw/state.yaml`

If the apply reports merge conflicts, read `modify/src/channels/index.ts.intent.md` for the intended change and invariants.

### 3. Validate code changes

```bash
npm test
npm run build
```

All tests must pass (including the new Feishu tests) and build must be clean before proceeding.

## Phase 3: Setup

### Create Feishu Bot App (if needed)

If the user doesn't have credentials, guide them through app creation:

1. Go to [Feishu Open Platform](https://open.feishu.cn/app) (or Lark: https://open.larksuite.com/app)
2. Click **Create Custom App**, give it a name and description
3. In **Credentials & Basic Info**, copy the **App ID** and **App Secret**
4. In **Permissions & Scopes**, add:
   - `im:message` — Read/Send messages
   - `im:message.receive_v1` — Receive message events
   - `contact:user.base:readonly` — Read basic user info (for sender names)
   - `im:chat:readonly` — Read chat info (for chat names)
5. In **Event Subscriptions**, add `im.message.receive_v1`
6. In **Bot** tab, enable the bot feature
7. Publish the app (submit for review, or publish directly for internal enterprise apps)

Wait for the user to provide the App ID and App Secret.

### Configure environment

Add to `.env`:

```bash
FEISHU_APP_ID=cli_xxxxxxxxxxxx
FEISHU_APP_SECRET=your_app_secret_here
```

Channels auto-enable when their credentials are present — no extra configuration needed.

Sync to container environment:

```bash
mkdir -p data/env && cp .env data/env/env
```

### Build and restart

```bash
npm run build
launchctl kickstart -k gui/$(id -u)/com.nanoclaw
```

## Phase 4: Registration

### Get Chat ID

Guide the user to obtain the chat ID:

**Option A — Group chat:** Add the bot to the group, send any message, then check logs:

```bash
tail -f logs/nanoclaw.log | grep "Feishu message"
```

Look for the `chatJid` field (format: `fs:oc_xxxxxxxx`).

**Option B — Direct/P2P chat:** Start a direct message with the bot, send a message, and check the logs for the chat ID.

Wait for the user to provide the chat JID (format: `fs:oc_xxxxxxxx`).

### Register the channel

Use the IPC register flow or register directly. The chat JID, name, and folder name are needed.

For a main channel (responds to all messages):

```typescript
registerGroup("fs:<chat-id>", {
  name: "<chat-name>",
  folder: "feishu_main",
  trigger: `@${ASSISTANT_NAME}`,
  added_at: new Date().toISOString(),
  requiresTrigger: false,
  isMain: true,
});
```

For additional chats (trigger-only):

```typescript
registerGroup("fs:<chat-id>", {
  name: "<chat-name>",
  folder: "feishu_<chat-name>",
  trigger: `@${ASSISTANT_NAME}`,
  added_at: new Date().toISOString(),
  requiresTrigger: true,
});
```

## Phase 5: Verify

### Test the connection

Instruct the user to send a message in the registered Feishu/Lark chat:
- For main channel: any message works
- For non-main: use the trigger word (e.g., `@Andy hello`)

The bot should respond within a few seconds.

### Check logs if needed

```bash
tail -f logs/nanoclaw.log
```

## Troubleshooting

### Bot not receiving messages

1. Verify `FEISHU_APP_ID` and `FEISHU_APP_SECRET` are set in `.env` AND synced to `data/env/env`
2. Confirm `im.message.receive_v1` event is subscribed in the Feishu app dashboard
3. Ensure the app is published (not in draft)
4. Check service is running: `launchctl list | grep nanoclaw`
5. Check logs for WebSocket connection errors

### Permission errors when fetching user/chat info

Ensure these scopes are added in **Permissions & Scopes**:
- `contact:user.base:readonly`
- `im:chat:readonly`

If scopes were added after publishing, re-publish the app.

### Chat ID not appearing in logs

The bot logs chat IDs from unregistered chats at debug level:

```bash
tail -f logs/nanoclaw.log | grep -i feishu
```

### Bot only responds to trigger word

Default behavior for non-main channels (`requiresTrigger: true`). To change:
- Update the registered group's `requiresTrigger` to `false`
- Or register the chat as the main channel

## Capabilities

The Feishu bot supports:
- Text messages in registered chats (groups and direct messages)
- Media message placeholders (images, files, audio, video shown as `[图片]`, `[文件]`, etc.)
- Sender name resolution (via Feishu Contacts API)
- Chat name resolution (via Feishu Chat API)
- WebSocket long connection (no webhook/public URL required)
- Typing indicators are not supported by the Feishu API
