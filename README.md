# s

**Building AI developer tools for Arabic — prompt checks, output
validation, and lightweight RAG evaluation.**

AI features fail in boring, checkable ways: an Arabic prompt whose
direction and numerals break before it reaches the model, structured
output that almost matches the schema, retrieval that quietly returns
the wrong passages. I build the small, tested, local-first tools that
catch those failures before your users do — with Arabic and RTL treated
as first-class inputs, not a locale added at the end.

## Start here

| If you are building… | Start with | Try it |
|---|---|---|
| Arabic prompts for an LLM | [arabic-prompt-check](https://github.com/9bzero/arabic-prompt-check) | [Playground](https://9bzero.github.io/arabic-prompt-check/) |
| Structured model output | [ai-output-validator](https://github.com/9bzero/ai-output-validator) | [Playground](https://9bzero.github.io/ai-output-validator/) |
| Retrieval / RAG | [rag-eval-lite](https://github.com/9bzero/rag-eval-lite) | [Playground](https://9bzero.github.io/rag-eval-lite/) |
| Arabic interfaces | [rtl-check](https://github.com/9bzero/rtl-check) | [Playground](https://9bzero.github.io/rtl-check/) |

Every tool is local-first, tested in CI, and documented with runnable examples and explicit limits.

## Selected work

- **[arabic-prompt-check](https://github.com/9bzero/arabic-prompt-check)** —
  Checks Arabic prompts before they reach the model: paragraph direction,
  BiDi control characters, mixed numeral systems, unisolated URLs, code,
  and placeholders — each finding paired with a concrete fix.
- **[ai-output-validator](https://github.com/9bzero/ai-output-validator)** —
  Validates structured AI output against your schema and rules, and
  reports exactly which field failed and why — so malformed model output
  is caught in CI or at the boundary, not in production.
- **[rag-eval-lite](https://github.com/9bzero/rag-eval-lite)** — Lightweight,
  local evaluation for retrieval pipelines: run a question set against
  your retriever and see hit rate and ranking quality without standing up
  a heavyweight eval platform.
- **[rtl-check](https://github.com/9bzero/rtl-check)** — Zero-dependency
  TypeScript library, CLI, and playground that flag Arabic/BiDi problems
  in text and CSS before they ship: wrong direction, misplaced
  punctuation, mixed numerals, and physical CSS properties that should
  be logical.
- **[clipcheck](https://github.com/9bzero/clipcheck)** — Local pre-publish
  checks for TikTok, Reels, and Shorts clips — dimensions, loudness,
  silence, black frames, hook window, safe zones — each finding paired
  with a concrete fix. Runs entirely on your machine.
- **[env-check](https://github.com/9bzero/env-check)** — Validates `.env`
  against `.env.example`: missing, extra, duplicate, and placeholder keys,
  plus type hints for ports, URLs, and enums. Reports key names only,
  never values, so output is safe for CI logs.

## How I build

- **Validation before vibes.** If a tool claims to check something, it
  shows the finding and the fix — not a score with no explanation.
- **Small scope, finished edges.** Library, CLI, tests, CI, and
  documentation, instead of a broad surface that stops at the prototype.
- **Zero dependencies where it counts,** so tools are easy to audit,
  vendor, and keep working.
- **Honest limits, in the README.** A heuristic check is not a proof of
  correctness; an eval on your question set is not a benchmark claim.
  Where a tool cannot know, it says so.
- **Local-first and private by default.** Prompts, outputs, and documents
  stay on your machine; nothing phones home.
- **Arabic first, not Arabic also.** Direction, numerals, and dates are
  design inputs from the start.

## Supporting work

- **[saudi-utils](https://github.com/9bzero/saudi-utils)** — Zero-dependency
  Saudi format utilities: IBAN, mobile numbers, Hijri dates, Arabic
  numerals, SAR currency.
- **[image-budget](https://github.com/9bzero/image-budget)** — Size and
  dimension budgets for web images in CI, by parsing headers directly.

## Stack

TypeScript and JavaScript (Node.js) · React and Vite · Express, SQLite,
Zod · Vitest and `node:test` · GitHub Actions CI · ffmpeg/ffprobe

## Contact

The fastest way to reach me is through GitHub: open an issue on the
relevant repository for bugs, questions, or feature requests.
