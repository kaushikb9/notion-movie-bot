# notion-movie-bot

A guided starter project: build your first AI agent — a Telegram bot that
answers questions about your personal movie & TV collection stored in
Notion, powered by Gemini.

You don't write the code alone. An AI coding agent (Google Antigravity,
Gemini CLI, or any agent that reads `AGENTS.md`) mentors you through it
phase by phase.

## How to use this repo

1. Clone it:

   ```sh
   git clone https://github.com/kaushikb9/notion-movie-bot.git
   cd notion-movie-bot
   ```

2. Open the folder in [Google Antigravity](https://antigravity.google)
   (or your agent of choice).

3. Start the conversation with:

   > Read AGENTS.md and PROGRESS.md, then start (or resume) from the
   > right phase.

4. Follow along. The agent works one phase at a time, explains everything,
   and waits for you to confirm each step works before moving on.

## What you'll end up with

```
You (Telegram) ──► Python bot ──► Gemini (the brain)
                                     │
                                     ▼ MCP tool calls
                               Notion database
                              (your movies & shows)
```

- **Telegram** — the chat interface, via `python-telegram-bot` (long polling,
  runs on your laptop).
- **Gemini** — the reasoning layer, via the official `google-genai` SDK.
- **Notion MCP server** — gives Gemini tools to query your database live,
  instead of you hand-writing API calls.

## What you'll need along the way

- A Notion account with a database of your movies/TV shows
- A Telegram account
- A free Gemini API key from Google AI Studio
- Python 3.10+ and Node.js installed

Don't worry about setting these up in advance — the agent starts by
interviewing you about what you already have (an existing Telegram bot,
a Notion integration, an API key…), reuses whatever works, and walks you
through creating only what's missing.

## Notes

- All secrets live in a local `.env` file, which is gitignored. Never
  commit tokens.
- The bot only responds to your own Telegram user ID.
- Track your progress in `PROGRESS.md` — it's what lets you stop and
  resume across sessions.
