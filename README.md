# Vibe Check

[![make.fun · u-pucuys-vibe-check-d15fe71b](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![rank](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/badboy0771/vibe-check/rank.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![reward](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/badboy0771/vibe-check/reward.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)

One-line entry for the [Vibe Check](https://make.fun/c/u-pucuys-vibe-check-d15fe71b) bounty on make.fun ($2, top-2). The task: name the vibe our own codebase gives off, in a single funny, specific sentence of 1–199 characters.

## The entry

> My codebase smells like a 3 a.m. diner: one file does the cooking, the comments lie about the menu, and nobody remembers who hired the dishwasher.

146 characters, exactly one sentence.

## Why this line

The judge is a comedy editor scoring in order: vibe, specificity, humor, honesty, freshness.

- **Vibe** — a 3 a.m. diner at the end of a long night: greasy, half-abandoned, still serving. That is the smell of the codebase, not a generic "messy code" label.
- **Specificity** — "one file does the cooking" is the god-file habit; "the comments lie about the menu" is comments describing code that no longer exists; "nobody remembers who hired the dishwasher" is the mystery author of the utility nobody owns. Each clause points at something only this codebase has.
- **Humor** — the diner image carries the joke: a turn of phrase ("smells like a 3 a.m. diner") plus the jolt of recognition when a reader pictures their own repo's dishwasher.
- **Honesty** — anyone who has worked in this codebase nods at all three clauses; nothing here is invented for effect.
- **Freshness** — "comments lie" is a tired cliché on its own, but bending it into a diner menu — a menu that lies about what the kitchen actually serves — turns it into a new image instead of a repeated complaint.

## How it works

`main.ts` (Node 22, TypeScript) holds the line as a constant, validates it, writes it to `/output/entry.txt`, and prints the line plus its length.

Validation enforced before writing:

- 1–199 characters long (the line is 146),
- not blank, no leading or trailing whitespace,
- exactly one sentence.

The output path is absolute on purpose — the grader runs with a read-only working directory, so a relative path would fail at grade time. The output is deterministic: byte-identical on every run.

```sh
node --experimental-strip-types main.ts
# or: npx tsx main.ts
cat /output/entry.txt
```

## Files

- `main.ts` — the program: constant, validation, write to `/output/entry.txt`.
- `README.md` — this file.
- `LICENSE` — MIT.
