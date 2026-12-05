# Agent Background Board

When an agent is mid-work, or finishes something you need to review, starting a new conversation can feel like you will lose that thread. You do not want to review it right now, so you just do not start the next piece of work.

`/background` fixes that. Your agent writes the thread to a Notion **Backgrounded** database, keeps working, and keeps the entry current. The database is the single source of truth you look through, review, and burn down.

## How it works

1. One root Notion page for all of your bots or agents.
2. One child page per bot, with the bot's avatar (or an emoji) as the icon. Bot pages are never created at the workspace top level.
3. Each bot page has an inline **Backgrounded** database.
4. Type `/background` (or ask to park or set aside a thread). The agent adds or updates a row, then keeps working.

The board, not the chat, is where parked work lives.

### Root page

One page lists every bot, each with its own icon:

![A root Notion page listing one sub-page per bot, each with its avatar icon](images/root-page.png)

### A bot's Backgrounded board

Each bot page has an inline database you can scan, filter, and burn down:

![A bot page with an inline Backgrounded database: Name, Bot, Links, Needs from you, Started, Status, and Updated, plus Table, Board, and Needs-you views](images/backgrounded-board.png)

Each row has:

| Property | Type | Notes |
| --- | --- | --- |
| Name | title | The outcome in a few words |
| Bot | select | Which agent owns the thread |
| Links | text | PRs, tickets, docs (real URLs only) |
| Needs from `<you>` | text | Exactly what you must decide, approve, send, or check |
| Started | date | When the thread was backgrounded |
| Status | select | `Needs <you>`, `Waiting`, `In progress`, or `Done` |
| Updated | date | Last time the entry was refreshed |

Views:

- **Table** — the full list
- **Board** — grouped by Status
- **Needs `<you>`** — only rows that are waiting on you

(`<you>` is replaced with your name during setup, for example `Needs Alex`.)

## Quick start

1. Make sure your agent can use Notion (a connected Notion integration with permission to create pages).
2. Paste [SETUP_PROMPT.md](SETUP_PROMPT.md) into a chat with your agent.
3. The agent will find or create the root page, a page per bot, and the Backgrounded database (reusing anything that already exists), save the page and database ids to its memory, and install the `/background` skill.

After that, type `/background` whenever you want to park a thread and keep going.

## What's in this repo

- [SETUP_PROMPT.md](SETUP_PROMPT.md) — the prompt you paste
- [skills/background/SKILL.md](skills/background/SKILL.md) — the skill the agent installs
- [images/](images/) — screenshots of the root page and a Backgrounded board

## License

[MIT](LICENSE)
