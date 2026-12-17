# FlowPotion blueprints (test source)

A small set of blueprints for FlowPotion, shaped like the basic Zapier building blocks: catch a hook, forward it, wait, fetch on a schedule, alert, log, broadcast.

Add this repository in FlowPotion under **Settings → Blueprint sources** (address `https://github.com/frizzy/flowpotion-bp-test.git`; a private repository needs an access token kept under Secrets).

The first folder a blueprint sits in becomes its category in FlowPotion (`webhooks/` shows as "Webhooks"), and the flows it installs start in that group. A blueprint at the top level has no category and installs ungrouped.

| Blueprint | Folder | What it does |
| --- | --- | --- |
| `catch-hook-forward` | `webhooks/` | Catch a webhook and forward its JSON to another URL |
| `delayed-forward` | `webhooks/` | The same, after a wait |
| `webhook-to-websocket` | `webhooks/` | Push webhook calls to everyone connected on a WebSocket path |
| `uptime-alert` | `monitoring/` | Check a URL on a schedule, post to a chat webhook when it is down |
| `webhook-to-observe` | `monitoring/` | Turn webhook calls into events in the Observe panel |
| `scheduled-fetch-to-chat` | (top level) | Fetch a URL on a schedule and post the answer to chat |

Scheduled blueprints install with the schedule **off**: open the Trigger and turn it on. URLs that carry keys (the forward target, the chat webhook) are kept in secrets, never in the flow.

Each `*.blueprint.json` is one file: `{ "blueprint": 1, id, name, version, description, params, flows }`. `[[key]]` in any text of a flow is replaced by what you enter at install time.
