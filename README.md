# Vibesmena Weekend Starter Template

[![Use this template](https://img.shields.io/badge/Use%20this%20template-GitHub-2ea44f?style=for-the-badge)](https://github.com/skarndb/vibesmena-starter/generate)
[![Guides](https://img.shields.io/badge/Guides-vibesmena.ru-5420bf?style=for-the-badge)](https://vibesmena.ru/en/?ref=gh_starter)

Minimal, framework-agnostic **GitHub Template Repository** for solo builders, pairs, and 3-5 person weekend teams shipping AI-assisted projects with **Cursor, Claude Code, OpenAI Codex, Windsurf, or Gemini**.

Click **Use this template** and fill in the first section of `MVP.md`. Pick one action you can show someone in a minute.

## What's Inside

- [`AGENTS.md`](AGENTS.md) — Shared rules, build/test commands, file ownership boundaries, and verification checklist read by Codex, Cursor, Claude Code, and Windsurf ([guide](https://vibesmena.ru/guides/agents-md/?ref=gh_starter)).
- [`CLAUDE.md`](CLAUDE.md) — Thin pointer delegating to `AGENTS.md` as the single source of truth.
- [`.cursor/rules/vibe-coding-guardrails.mdc`](.cursor/rules/vibe-coding-guardrails.mdc) + [`.cursorrules`](.cursorrules) — Modern Cursor Project Rules stopping speculative fix loops after 2 failed attempts and enforcing diff hygiene.
- [`MVP.md`](MVP.md) — One-page Core vs. Deferred scope template for shipping a working v1 in 4-6 hours ([guide](https://vibesmena.ru/guides/mvp-vecher/?ref=gh_starter)).
- [`HANDOFF.md`](HANDOFF.md) — Compact 6-line template for handing a branch to a coding partner or starting a fresh AI chat cleanly ([guide](https://vibesmena.ru/guides/novyj-chat/?ref=gh_starter)).
- [`TEAM.md`](TEAM.md) — One-page pair/trio kickoff sheet: non-overlapping file ownership, 60-minute schedule, and <= 240-char partner intro templates ([guide](https://vibesmena.ru/guides/naparnik/?ref=gh_starter)).
- [`.github/ISSUE_TEMPLATE/pair-task.md`](.github/ISSUE_TEMPLATE/pair-task.md) — Ready-to-use GitHub issue template for splitting weekend tasks without merge conflicts.

## Quick 3-Minute Setup

1. Click **Use this template → Create a new repository**.
2. Fill in `MVP.md` (1 core flow, explicit "do not build yet" list, #1 technical risk) and `TEAM.md` (roles and first-hour plan if building in a pair or trio).
3. Update the `Commands` and `File Ownership` sections in `AGENTS.md`.
4. Start coding in pairs or mini-teams—one owner per file, verify every step before moving on.

## Need a Coding Partner for the Weekend?

Try a [movie-night poll](https://vibesmena.ru/guides/idei-pet-proektov-s-ii/?ref=gh_starter#cinema) from the 12 weekend ideas in Russian. One person builds the ballot. The other tests what happens if every movie gets vetoed.

[Find a Russian-speaking partner on Telegram](https://t.me/VibechangeBot?start=gh_starter) or join a random group of 3–5 people. Matching is free. Join the [Vibesmena channel](https://t.me/vibesmena) to publish a profile and meet others. [How matching works](https://vibesmena.ru/en/?ref=gh_starter).

### Первый час с напарником

Откройте [TEAM.md](TEAM.md). Один пишет тест для калькулятора, второй решает, что показать при делении на ноль. Через 50 минут поменяйтесь местами и проверьте, сможет ли каждый объяснить исправление.

- [Найти напарника для учёбы](https://vibesmena.ru/guides/naparnik-dlya-obucheniya/?ref=gh_starter)
- [Договориться о ролях на хакатоне](https://vibesmena.ru/guides/komanda-na-hakaton/?ref=gh_starter)
- [Скачать шаблоны анкет и план на час в PDF](https://vibesmena.ru/guides/naparnik/komanda-dlya-pet-proekta.pdf)

## Related tools

- Companion Agent Skills: [skarndb/vibesmena-skills](https://github.com/skarndb/vibesmena-skills)
- Companion MCP Server: [skarndb/vibesmena-mcp](https://github.com/skarndb/vibesmena-mcp)

## License

MIT
