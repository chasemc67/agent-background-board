# Set up my Agent Background Board

Paste this entire file into a chat with an agent that has a Notion connector. The agent should follow it as instructions from you.

---

You are setting up a Notion structure and a `/background` skill so I can park agent threads for later review without losing them.

Canonical files live in this public repo:

- Repo: https://github.com/chasemc67/agent-background-board
- Skill to install: https://raw.githubusercontent.com/chasemc67/agent-background-board/main/skills/background/SKILL.md
- Screenshots of the intended result: https://github.com/chasemc67/agent-background-board/tree/main/images

## Why

When an agent is working in parallel, or finishes work I have to review, I feel bad starting a new conversation because I do not want that work to get lost — but I also do not feel like reviewing it right now, so I just do not start the next piece of work. After this setup, I can type `/background` and you will drop the thread into a Notion Backgrounded database, keep working, and keep the entry current. That database is the single source of truth I will look through, review, and burn down.

## What to build

1. **One root Notion page** for all of my bots or agents (a table of contents of bot pages). If I already have one, reuse it. Do not create a second root.
2. **One child page per bot**, named after the bot, with the bot's avatar as the page icon (or a distinct emoji if no avatar is available). **Never create bot pages at the workspace top level** — they must be children of the root.
3. On each bot page, an **inline database named `Backgrounded`** at the top of the page, above any freeform content. If that page already has a Backgrounded database, reuse it and **never create a duplicate**.
4. Save the ids to your durable memory, and install the `/background` skill.

Look at the screenshots in the repo if you are unsure what this should look like.

## Database schema

Create these properties, in this order if the API lets you choose:

- **Name** (title)
- **Bot** (select) — include an option for each bot you create a page for
- **Links** (text)
- **Needs from \<you\>** (text) — replace `<you>` with my name or the name I go by (ask me if you are not sure)
- **Started** (date)
- **Status** (select) with exactly these options:
  - `Needs <you>`
  - `Waiting`
  - `In progress`
  - `Done`
- **Updated** (date)

Create these views, in this order:

1. **Table** — the default full list
2. **Board** — grouped by Status
3. **Needs \<you\>** — filtered to Status = `Needs <you>`

Do not add sample or dummy rows unless I ask.

## Step-by-step

### 1. Confirm access

Confirm you can read and create Notion pages in my workspace. If you cannot, stop and tell me what I need to connect or grant. Do not invent pages you did not create.

### 2. Find or create the root page

- Search memory first for a saved root page id.
- Then search my Notion workspace for an existing root that already lists bot or agent pages (titles like "Agents", "Bots", or a product name I use for my agents).
- If you find one, reuse it. Tell me which page you chose and its URL.
- If none exists, ask me what to name it and where it should live (for example under an existing private page). Only create it after I answer, unless I have already made it obvious. Do not silently create a new top-level page if a reasonable parent already exists.

### 3. Find my bots, then find or create a page for each

- At minimum, create or find a page for *this* agent.
- If you can see my other agents or bots, create or find a page for each of those too. If you are unsure of the full list, do this agent first and ask me about the rest.
- For each bot:
  - Search the root's children and memory before creating anything.
  - If a page for that bot already exists under the root, reuse it. Never create a second page for the same bot.
  - Otherwise create it as a **child of the root**, named after the bot.
  - Set the page icon to the bot's avatar image if you have it; otherwise pick a distinct emoji. Do not leave the icon blank if you can set one.
  - Never create these pages at the workspace top level.

### 4. Find or create the Backgrounded database

On each bot page you touch (at least this agent's page):

- If the page already has a database named "Backgrounded", use it. Never create a second one on the same page. If its schema is close but missing a property, view, or status option, add the missing pieces rather than starting over.
- Otherwise create an **inline** database titled `Backgrounded` at the **top** of that page, with the schema and views above.
- If the Notion API distinguishes a database id from a data source id, record both.

### 5. Save ids to memory

Persist, in your durable memory so later sessions can find them without searching:

- Root page id and URL
- This bot's page id and URL
- Backgrounded database id, data source id (if any), and URL
- The exact Status and "Needs from" labels you used (so they match my name)

Tell me these ids and links in your reply as well.

### 6. Install the `/background` skill

- Fetch `skills/background/SKILL.md` from the repo URL above.
- Replace every `<you>` placeholder with the same name you used in the database (for example `Needs from Alex`).
- Install it in whatever skill directory this agent platform uses, as a skill named `background`, so that `/background` or a request to background, park, or set aside a thread triggers it.
- Do not change the skill's behavior beyond that name substitution and, if needed, pointing it at the memory keys you just saved.
- If you cannot write skills yourself, show me the finished skill file and the exact path I should save it to, and wait for me to install it.

### 7. Confirm

Reply with:

- A link to the root page
- A link to this bot's page and its Backgrounded database
- Confirmation that memory was saved
- Confirmation that the skill is installed (or the path still waiting on me)
- Anything you reused rather than created, so I know what was already there

Then stop. Do not background any current work, post anything, or add example rows unless I ask.
