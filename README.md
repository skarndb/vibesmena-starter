# Vibesmena Weekend Starter Template

[![Use this template](https://img.shields.io/badge/Use%20this%20template-GitHub-2ea44f?style=for-the-badge)](https://github.com/skarndb/vibesmena-starter/generate)
[![Guides](https://img.shields.io/badge/38%20Guides-vibesmena.ru-5420bf?style=for-the-badge)](https://vibesmena.ru/en/)

Minimal, framework-agnostic **GitHub Template Repository** for solo builders, pairs, and 3-5 person weekend teams shipping AI-assisted projects with **Cursor, Claude Code, OpenAI Codex, Windsurf, or Gemini**.

Click **Use this template** above to start your next pet project with guardrails already in place—no broken merges, no rage-coding loops, no bloated first versions.

## What's Inside

- [`AGENTS.md`](AGENTS.md) — Shared rules, build/test commands, file ownership boundaries, and verification checklist read by Codex, Cursor, Claude Code, and Windsurf ([guide](https://vibesmena.ru/guides/agents-md/)).
- [`CLAUDE.md`](CLAUDE.md) — Thin pointer delegating to `AGENTS.md` as the single source of truth.
- [`.cursor/rules/vibe-coding-guardrails.mdc`](.cursor/rules/vibe-coding-guardrails.mdc) + [`.cursorrules`](.cursorrules) — Modern Cursor Project Rules stopping speculative fix loops after 2 failed attempts and enforcing diff hygiene.
- [`MVP.md`](MVP.md) — One-page Core vs. Deferred scope template for shipping a working v1 in 4-6 hours ([guide](https://vibesmena.ru/guides/mvp-vecher/)).
- [`HANDOFF.md`](HANDOFF.md) — Compact 6-line template for handing a branch to a coding partner or starting a fresh AI chat cleanly ([guide](https://vibesmena.ru/guides/novyj-chat/)).

## Quick 3-Minute Setup

1. Click **Use this template → Create a new repository**.
2. Fill in `MVP.md` (1 core flow, explicit "do not build yet" list, #1 technical risk).
3. Update the `Commands` and `File Ownership` sections in `AGENTS.md`.
4. Start coding in pairs or mini-teams—one owner per file, verify every step before moving on.

## Need a Coding Partner for the Weekend?

Find a 1-on-1 partner or random 3+ person mini-team for free in Telegram: **[@VibechangeBot](https://t.me/VibechangeBot)** ([vibesmena.ru](https://vibesmena.ru/) · [English overview](https://vibesmena.ru/en/)).

- Companion Agent Skills: [skarndb/vibesmena-skills](https://github.com/skarndb/vibesmena-skills)
- Companion MCP Server: [skarndb/vibesmena-mcp](https://github.com/skarndb/vibesmena-mcp)

## License

MIT
