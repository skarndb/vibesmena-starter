# Team Kickoff (Pair or 3–5 Person Weekend Shift)

> Guides: [Finding a team & first hour](https://vibesmena.ru/guides/naparnik/?ref=gh_starter_team) · [Splitting tasks without conflicts](https://vibesmena.ru/guides/razdelenie-zadach/?ref=gh_starter_team)

## Roles & File Ownership (No Overlapping Edits)

| Teammate | Owns | Does NOT edit | First verification |
| --- | --- | --- | --- |
| Person A (Builder) | `src/` core flow | `test/`, `README.md` | Runs core flow locally |
| Person B (Verifier) | `test/`, mobile check, `README.md` | `src/` logic | Reproduces 3 edge cases on 320–390px |
| Person C (Optional) | Copy, demo script, external check | `src/` core | Runs 60-second demo without hints |

## First-Hour Plan (60 Minutes)

1. **0–10 min:** Pick one user question to prove tonight (write it in `MVP.md`).
2. **10–25 min:** Walk through 2–3 edge cases manually in chat before generating code.
3. **25–50 min:** Work in parallel on separate files (use [`.github/ISSUE_TEMPLATE/pair-task.md`](.github/ISSUE_TEMPLATE/pair-task.md) for each task).
4. **50–60 min:** Swap roles, test the live flow without hints, write `HANDOFF.md`, and decide whether to schedule a second shift.

## Looking for a Partner? (<= 240-char Intro Templates)

Pick an example, replace the details and check that the final text fits 240 characters. Leave out personal contact details. If you want to share it, use your team chat or [@VibechangeBot](https://t.me/VibechangeBot?start=gh_starter_team). Matching is free. Join [@vibesmena](https://t.me/vibesmena) to publish a profile and meet other builders. Register separately with the event organizer for a hackathon.

- **Have an idea:** `Хочу собрать с ИИ [короткая идея] за выходные. Возьму на себя [моя часть]. Ищу напарника для [вторая часть]. Свободен [день, время и часовой пояс].`
- **Want to join:** `Ищу команду для пет-проекта с ИИ. Могу проверить интерфейс на телефоне, описать баги и помочь с [чем ещё]. На выходных есть час в [время и часовой пояс].`
- **Study buddy** — `Учу JavaScript. В субботу с 14 до 15 по Москве предлагаю починить калькулятор. Напишу тест на деление на ноль. Кто возьмёт сообщение об ошибке? Потом поменяемся ролями.`

## A check for your first hour

In a [study session](https://vibesmena.ru/guides/naparnik-dlya-obucheniya/?ref=gh_starter_team), write the expected result before you start. For the calculator, try `6 / 0` and then `6 / 2`. Can your partner get a clear error followed by `3` without reloading? Swap roles and repeat without hints.

For a [hackathon](https://vibesmena.ru/guides/komanda-na-hakaton/?ref=gh_starter_team), name one person to check the event rules and submit the demo. Write down the deadline and time zone before you split the work.
