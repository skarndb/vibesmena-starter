<!-- Template: https://vibesmena.ru/guides/agents-md/ -->
# AGENTS.md

## Project
- Name: <replace with your project name>
- Goal (1 sentence): <the single core user flow this v1 must solve>
- Stack: <e.g., Static HTML/CSS/JS | Node 20 + SQLite | Python 3.12 + aiogram>

## Commands (replace with real commands before coding)
- Install: `<e.g., npm ci>`
- Dev: `<e.g., npm run dev>`
- Test: `<e.g., npm test>`
- Build: `<e.g., npm run build>`

## File Ownership (Pair / Mini-Team)
- `src/core/` — Owner: <Partner A>
- `src/ui/` — Owner: <Partner B>
- Shared contracts (`MVP.md`, JSON schemas) — Change only after mutual agreement.

## Guardrails (Mandatory for All AI Agents)
1. **Plan before editing:** Before modifying >2 files, state the plan, target files, and acceptance check.
2. **Respect boundaries:** Only modify files required for the current step. Never silently refactor unrelated modules, weaken tests, or install new dependencies without asking.
3. **2-Strike Circuit Breaker (No Rage-Coding):** If 2 consecutive edits fail to fix a bug, STOP editing code. Switch to diagnosis mode: list observed facts, competing hypotheses, and 1 minimal discriminating check.
4. **Never leak secrets:** Keep `.env`, API tokens, and real user data out of git, logs, and prompts.
5. **Fresh context on topic switch:** Update `HANDOFF.md` before starting a new chat or passing the branch to a partner.

## Definition of Done
1. Run the real test/build command and confirm 0 errors.
2. Review `git diff --stat` and verify no incidental edits slipped in.
3. Check at least 1 edge case (empty state, error response, or 320-390px mobile layout).
