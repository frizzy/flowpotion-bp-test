# FlowPotion blueprints (test source)

A small set of blueprints for [FlowPotion](https://github.com/frizzy), shaped like the basic Zapier building blocks: catch a hook, forward it, wait, fetch on a schedule, alert, log, broadcast.

Add this repository in FlowPotion under **Blueprints → Sources…** (address `https://github.com/frizzy/flowpotion-bp-test.git`; a private repository needs an access token kept under Secrets).

| Blueprint | What it does |
| --- | --- |
| `catch-hook-forward` | Catch a webhook and forward its JSON to another URL |
| `delayed-forward` | The same, after a wait |
| `uptime-alert` | Check a URL on a schedule, post to a chat webhook when it is down |
| `scheduled-fetch-to-chat` | Fetch a URL on a schedule and post the answer to chat |
| `webhook-to-observe` | Turn webhook calls into events in the Observe panel |
| `webhook-to-websocket` | Push webhook calls to everyone connected on a WebSocket path |

Scheduled blueprints install with the schedule **off**: open the Trigger and turn it on. URLs that carry keys (the forward target, the chat webhook) are kept in secrets, never in the flow.

Each `*.blueprint.json` is one file: `{ "blueprint": 1, id, name, version, description, params, flows }`. `[[key]]` in any text of a flow is replaced by what you enter at install time.
