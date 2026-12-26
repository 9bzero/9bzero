# s

**Building AI developer tools — agent-skill security, prompt regression,
trace redaction, and Arabic-first validation.**

AI features fail in boring, checkable ways: a skill that quietly reads
your SSH keys, a prompt change that makes answers worse, an Arabic
prompt whose direction and numerals break before it reaches the model.
I build the small, tested, local-first tools that catch those failures
before your users do — with Arabic and RTL treated as first-class
inputs, not a locale added at the end.

## Start here

| If you are building… | Start with | Try it |
|---|---|---|
| Checking whether an agent skill is safe to install | [is-this-skill-safe](https://github.com/9bzero/is-this-skill-safe) | [Playground](https://9bzero.github.io/is-this-skill-safe/) |
| Prompt changes that must not regress | [prompt-regression](https://github.com/9bzero/prompt-regression) | [Playground](https://9bzero.github.io/prompt-regression/) |
| LLM traces with secrets or PII | [llm-trace-redactor](https://github.com/9bzero/llm-trace-redactor) | [Playground](https://9bzero.github.io/llm-trace-redactor/) |
| Arabic documents for RAG | [arabic-chunker](https://github.com/9bzero/arabic-chunker) | [Playground](https://9bzero.github.io/arabic-chunker/) |
| Agent tool / function definitions | [tool-schema-lint](https://github.com/9bzero/tool-schema-lint) | [Playground](https://9bzero.github.io/tool-schema-lint/) |
| Arabic prompts for an LLM | [arabic-prompt-check](https://github.com/9bzero/arabic-prompt-check) | [Playground](https://9bzero.github.io/arabic-prompt-check/) |
| Structured model output | [ai-output-validator](https://github.com/9bzero/ai-output-validator) | [Playground](https://9bzero.github.io/ai-output-validator/) |
| Retrieval / RAG | [rag-eval-lite](https://github.com/9bzero/rag-eval-lite) | [Playground](https://9bzero.github.io/rag-eval-lite/) |
| Arabic interfaces | [rtl-check](https://github.com/9bzero/rtl-check) | [Playground](https://9bzero.github.io/rtl-check/) |

Every tool is local-first, tested in CI, and documented with runnable examples and explicit limits.

## Selected work

- **[is-this-skill-safe](https://github.com/9bzero/is-this-skill-safe)** — Audits
  agent skills in English and Arabic before you install them: secret access,
  download-and-execute, exfiltration, multilingual prompt injection, MCP and
  A2A listings, and Arabic/RTL/BiDi deception — from a local path or a GitHub
  URL, with capability summaries, risk chains, SARIF, lock/verify, a GitHub
  Action, and a published 240-case benchmark. Local-first, zero
  dependencies, and it never executes what it scans.
- **[prompt-regression](https://github.com/9bzero/prompt-regression)** —
  Snapshot assertions, weighted scoring, and diffs for LLM outputs, so a
  prompt or model change that quietly makes answers worse fails in CI —
  Arabic-aware, local-first, zero dependencies.
- **[llm-trace-redactor](https://github.com/9bzero/llm-trace-redactor)** —
  Redacts secrets and PII from LLM traces (JSON, JSONL, text) locally while
  preserving structure, so traces can be shared, logged, and debugged safely.
- **[arabic-chunker](https://github.com/9bzero/arabic-chunker)** —
  Arabic-aware chunking for RAG: headings, sentences, overlap, and metadata
  that respect Arabic text instead of splitting it like English.
- **[tool-schema-lint](https://github.com/9bzero/tool-schema-lint)** —
  Lints LLM agent tool definitions locally: strict-mode JSON Schema
  issues, ambiguous or duplicate names, unbounded fields, and Arabic
  BiDi problems in descriptions — before a malformed tool breaks a call.
- **[arabic-prompt-check](https://github.com/9bzero/arabic-prompt-check)** —
  Checks Arabic prompts before they reach the model: paragraph direction,
  BiDi control characters, mixed numeral systems, unisolated URLs, code,
  and placeholders — each finding paired with a concrete fix.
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

- **[ai-output-validator](https://github.com/9bzero/ai-output-validator)** —
  Validates structured AI output against your schema and rules, and
  reports exactly which field failed and why.
- **[rag-eval-lite](https://github.com/9bzero/rag-eval-lite)** — Lightweight,
  local evaluation for retrieval pipelines: hit rate and ranking quality
  without a heavyweight eval platform.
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
