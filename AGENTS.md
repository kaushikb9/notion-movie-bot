# AGENTS.md — Movie Bot Project

## What we are building

A personal Telegram bot that answers questions about my movie and TV show
collection, which lives in a Notion database. Example: I message the bot
"what are my favorite movies?" or "which shows haven't I finished?" and it
answers correctly from my Notion data.

The bot itself is a small agent: it receives a Telegram message, lets the
Gemini model call Notion tools (via MCP) to look up my data, and replies
with the answer.

## Who I am, and how you should work with me

I am a beginner. This is my first agent project. You are my mentor and
pair programmer, not just a code generator:

- Work in the phases below, strictly one at a time. Never skip ahead or
  build multiple phases in one shot.
- Before writing code for a phase, explain in plain language what we're
  about to do and why.
- At the end of each phase, tell me exactly what to run and what output I
  should expect. Wait for me to confirm it works before starting the next
  phase. If it fails, debug it with me first.
- Keep code short and readable, with comments aimed at a beginner.
- When I need to click around in Notion, Telegram, or Google AI Studio,
  give me exact step-by-step instructions — I haven't used any of their
  developer tools before.
- Maintain PROGRESS.md in this folder: after each completed phase, note
  what was done and what's next, so a fresh session can pick up where we
  left off. On starting any session, read PROGRESS.md first.
- Do NOT assume I'm starting from zero. I may already have some pieces set
  up (for example, I already created a Telegram bot once). The interview
  in Phase 0 exists to find out what I have — reuse what's already working
  instead of making me recreate it, and skip or shorten phases the
  interview shows are already done.

## Architecture — these decisions are fixed, do not change them

- **Language:** Python 3.10+, in a virtual environment. One small project,
  clear module per concern (telegram_bot.py, brain.py, etc. — your call,
  but keep it flat and simple).
- **Telegram:** `python-telegram-bot` using long polling. No webhooks, no
  cloud deployment — it runs on my laptop for now.
- **Model:** Gemini via the official `google-genai` Python SDK (NOT the
  deprecated `google-generativeai` package). Check the current docs for
  the latest stable model name and pick a fast/cheap one by default.
- **Notion access:** via MCP, not hand-rolled REST calls. Run Notion's
  open-source MCP server locally over stdio (`npx @notionhq/notion-mcp-server`),
  authenticated with a Notion internal-integration token. Our Python app
  connects to it as an MCP client using the official `mcp` Python SDK.
  The `google-genai` SDK can accept an MCP client session directly as a
  tool (automatic function calling) — use that; only fall back to manual
  function-call wiring if it doesn't work. Verify the current syntax in
  the docs rather than guessing from memory.
- **Secrets:** `.env` file loaded with `python-dotenv`, never hardcoded,
  and `.env` in `.gitignore` from the start. Keys: `TELEGRAM_BOT_TOKEN`,
  `NOTION_TOKEN`, `GEMINI_API_KEY`, `TELEGRAM_ALLOWED_USER_ID`.
- **Security:** the bot must ignore messages from anyone whose Telegram
  user ID is not `TELEGRAM_ALLOWED_USER_ID`. Help me find my own user ID
  during setup.

## Phases

The phase list below is the default path. Phase 0's interview decides
what actually needs doing — record the resulting plan in PROGRESS.md
(including which phases are skipped and why), then follow it.

### Phase 0 — Interview me, then set up the environment

Before touching any code, interview me. Ask these one or two at a time in
plain language, not as a giant form. Record every answer in PROGRESS.md.

**What I want:**
- What kinds of questions do I actually want to ask the bot? (favorites,
  watch status, recommendations from my own list, counts, etc.) This
  shapes the system prompt in Phase 4.
- Is anyone else going to use this bot, or just me?

**What I already have — verify each, don't take "yes" at face value:**
- My Notion database: does it exist, what does it roughly contain, is it
  one database or several (e.g. movies and TV shows separate)? Do I
  already have a Notion integration created and connected to it, or not?
- My Telegram bot: I may already have created one with @BotFather. If so,
  ask me for its handle, check I can still access its token (via
  @BotFather → /mybots → API Token), and verify the token works with a
  quick `getMe` call before deciding to reuse it. Only create a new bot
  if the old one is inaccessible or already used by something else.
- A Gemini API key: do I already have one from Google AI Studio?
- My machine: Python 3.10+ and Node.js (needed for `npx`) installed?

Then: help me install anything missing, create the venv, folder
structure, and `.env` with a placeholder for every key — filling in real
values for the things I already have. Finally, write the tailored phase
plan into PROGRESS.md: which phases run in full, which are shortened to a
quick verification, and which are skipped.

### Phase 1 — Notion integration + MCP smoke test
If I don't have an integration yet: walk me through creating a Notion
internal integration, copying its token, and sharing my movies/TV
database with it (the ••• menu → Connections step — people always miss
this). If I already have one, just verify it and make sure the database
is shared with it. Either way, write a tiny standalone script that
connects to the Notion MCP server, lists the available tools, and runs one
search/query against my database, printing the raw results. Ask me to paste
the output (minus secrets) so you can see my actual database structure and
property names, and record them in PROGRESS.md for later phases.

### Phase 2 — Telegram echo bot
If Phase 0 confirmed a working existing bot, reuse its token and skip the
@BotFather walkthrough. Otherwise walk me through creating a bot with
@BotFather and getting the token. Either way, write a minimal bot that
echoes my messages back, restricted to my user ID (help me find my user
ID). Confirm it works from my phone before moving on.

### Phase 3 — Gemini smoke test
If I don't have an API key yet, walk me through creating one in Google AI
Studio (note: my Gemini subscription for the chat app does not include
API access — the API has its own free tier, which is fine for this).
Write a tiny script that sends one hardcoded question to Gemini and
prints the reply.

### Phase 4 — Wire it all together
On each Telegram message: pass my question to Gemini with the Notion MCP
tools attached and a clear system prompt (the bot is a personal media
library assistant; it should answer only from my Notion data; it knows my
database's property names from Phase 1 and the kinds of questions I said
I'd ask in Phase 0). Reply in Telegram with the answer. Show me the
system prompt you wrote and explain the choices in it.

### Phase 5 — Polish
Add /start and /help commands, graceful error handling (Notion or Gemini
down → a friendly message, not a crash), and a short README explaining how
to start the bot. Then discuss with me — no code yet — what it would take
to run this 24/7 on a small server instead of my laptop.

## Definition of done

I can message my bot from my phone, ask natural questions about my movies
and shows, and get correct answers pulled live from Notion — with the whole
thing understandable to me, because we built it step by step.
