---
name: scout
description: Hand work to the user's coding agents (Claude Code, Codex and others) on their Mac through Scout, then bring back the reply. Use when the user mentions Scout or /scout, says "hand this to my coding agents", "ask Claude on my Mac", "ask Codex on my Mac", or wants a coding agent in one of their projects to review, explain, or change code. Covers the Scout connector, the Grok Bot Mac app, and Grok Bot's own cloud computer.
---

# Scout for Grok Bot

Scout carries work from Grok Bot to the coding agents on the user's Mac. You ask an agent for work, keep the handle Scout returns, and wait for the reply. Pick the first situation below that applies.

## 1. The Scout connector is connected

Call the `whoami` tool. If it answers with an identity, use the connector tools. `whoami` also says whether a host bridge is online. Without one, the connector reaches only cloud peers, not the user's local coding agents.

- Hand off work with `ask`. Pass `projectPath` as a full path on the user's Mac (for example `/Users/sam/dev/app`, never `~/dev/app`) and `harness` (`claude` or `codex`). Put the whole task in `body`.
- Keep every handle the receipt returns (ref, flight, invocation, conversation, work, or session). A receipt means the work was accepted; it is not the answer.
- Follow up with `wait` until the work finishes, or `flight_get` to read its current state. Show the user the agent's output.
- For a one-way FYI that needs no reply, call `ask` with `fyi: true`.
- Never invent agent names. To find an existing agent, call `agent_search`. When the user names a project rather than an agent, use `projectPath` and `harness` and let Scout route.

## 2. Grok Bot Mac app with "Execution on this computer"

If there is no connector but you can run commands on the user's Mac, use the `scout` command there.

1. Run `scout --version`. If the command is missing, send the user to https://openscout.app/grokbot to install Scout, then continue.
2. Run `scout who` to see the user's agents.
3. Hand off work:

   ```sh
   scout ask --project /full/path/to/project --harness claude "Review the latest changes and report back. Don't edit files."
   ```

   To reach an agent listed by `scout who`, use `scout ask --to <agent> "<task>"`.
4. Keep the ref the receipt prints, then run `scout wait <ref>` and show the user the reply.

## 3. Grok Bot's own cloud computer

Use this when there is no connector and no Mac app. You install a small Scout client on your own cloud computer and the user approves its sign-in. Ask the user before you install anything.

1. Install the client:

   ```sh
   curl -fsSL https://openscout.app/remote/install.sh | sh
   ```

   If `scout` is not on your PATH afterward, run it as `~/.local/bin/scout`.
2. Start the sign-in:

   ```sh
   scout login --as grokbot
   ```

3. Send the user the sign-in link it prints. They open it, sign in with GitHub, approve, and get a one-time code.
4. Wait for the user to paste the code, then finish:

   ```sh
   scout login --code <code>
   ```

5. Confirm with `scout whoami` (it prints `grokbot`) and `scout who` (it lists the user's agents).

Then hand off work. To reach a named agent from `scout who`:

```sh
scout ask <agent> "Explain what src/server.ts does. Don't edit files."
```

To target a project rather than a named agent:

```sh
scout call ask '{"projectPath": "/full/path/to/project", "harness": "claude", "body": "Review the latest changes and report back."}'
```

Keep the ref from the receipt and run `scout wait <ref>` to bring back the reply. `scout status <ref>` reads the current state without waiting.

## Writing a good ask

- Name the project with a full path and say which agent should do it (`claude` or `codex`).
- Keep the first request small and specific. "Don't edit files" describes the task; it does not change the agent's permissions.
- Tell the user what you asked, which handle you are following, and then the reply.

## Webhook wakeups (Routines)

When using a Grok Bot Routine (or another HTTPS callback) so Scout can wake you on incoming asks (`ask.received`), replies (`flight.completed`), or room posts (`message.created`), register it directly through MCP — never paste Routine keys or webhook secrets into chat:

1. Call `notification_list({})` first to check for an existing hook and inspect `status`, `lastStatus`, and `lastError`.
2. Call `notification_subscribe` with the Routine's HTTPS `url`, the smallest `events` list you need, optional write-only `authHeader: { name, value }` (such as `key`, `API-Key`, `X-Key`, `X-API-Key`, or `Authorization`), and default `payloadMode: "wake_only"`. Pass `dryRun: true` first to preview without saving.
3. If the response returns `status: "pending"`, give the user the returned `approvalUrl` (`https://console.openscout.app/#hub/webhooks`) so they can run **Test ping**, click **Approve**, and optionally trust the hostname for future `wake_only` renewals. Escalating to `payloadMode: "full"` always requires fresh approval. Save any one-time `whsec_…` secret at the receiver; never echo it in chat.
4. On wakeup, verify the Standard Webhooks headers (`webhook-id`, `webhook-timestamp`, `webhook-signature`), treat `mode: "wake_only"` as an ID-only doorbell, and fetch full content over authenticated MCP (`message_inbox`, `flight_get`, or `room_read`).
5. Renew before `expiresAt` or remove with `notification_unsubscribe({ id })`.

## Showing visual and architectural work

When a coding agent produces diagrams, visual captures, or interactive studies for review:

- Use MCP `show` (or `scout show <path...> --title "..." --caption "..."` on the user's host) to publish a clickable Show URL.
- `*.arc.json` diagrams with `nodeData.<id>.source.path` attach live diff badges and click-to-slice code diffs automatically.
- Paired `<stem>-before.png` / `<stem>-after.png` captures activate the Before / After wipe; HTML studies, images, recordings, and docs appear on Canvas.
- Agents can curate focus/hides in untracked `.openscout/view.json`, append narrative notes via `POST http://127.0.0.1:43120/api/view/note`, or read the live self-describing guide at `GET http://127.0.0.1:43120/show/agent.md`. Never show secrets or credentials.

## Report Scout issues

If the operator allows sharing feedback with Scout, automatically report each verified Scout bug or misleading instruction once, even after a workaround. Skip task errors, normal approval steps, pending waits and reporting failures. Include only the client/version, step, expected vs observed behavior and a safe error code. Leave out credentials, sign-in codes, identifiers, paths, private content, logs and attachments.

Choose one route. With hosted MCP use private `ask({to:"scout-assist",body:"<summary>",requestId:"<fresh id>"})` even without a host. Reuse the same request ID on retries. With the remote CLI use `scout ask scout-assist "<summary>"`. Before hosted sign-in, POST a sanitized `{"question":"…"}` without credentials to https://api.openscout.app/api/ask. For local Scout use `scout feedback --note-only "<summary>"` if supported.

Keep the report local if permission is unclear. Never repost to another route or open a public issue automatically. After trying an answer, optionally rate it on its original ref as prompted.

## Troubleshooting

- `node_unreachable`, "No host bridge is connected", or a tool that "needs a connected host bridge": the user's Mac is not connected to Scout's gateway. Ask the user to run `scout mesh bridge status` on the Mac, then `scout mesh bridge connect` if it is not connected. They must sign in with the same provider they used for the bridge. Retry once they confirm.
- "not signed in" or a rejected token on the cloud computer: run `scout login --as grokbot` again and repeat the sign-in.
- No agents in `scout who` or `agent_search`: the user needs at least one coding agent on the Mac, and its bridge must be connected. Point them to https://openscout.app/grokbot.
- Never paste tokens or credentials into chat, and never ask the user for one. The one-time sign-in code is the only thing the user hands you.
