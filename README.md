# s

**Building local-first security and evaluation tools for AI agents —
with Arabic and RTL treated as first-class inputs.**

Agents now install skills, remember instructions across sessions, and call
tools that can delete files, move money, or send data out. I build the
small, tested checks that sit at those three moments and answer one
question each, with evidence you can inspect.

## The agent-safety trilogy

| Moment | Question | Tool | Try it |
|---|---|---|---|
| Before install | Is this agent skill safe to install? | [is-this-skill-safe](https://github.com/9bzero/is-this-skill-safe) | [Playground](https://9bzero.github.io/is-this-skill-safe/) |
| In memory | Is this agent memory safe to trust? | [is-this-agent-memory-safe](https://github.com/9bzero/is-this-agent-memory-safe) | [Playground](https://9bzero.github.io/is-this-agent-memory-safe/) |
| Before execution | Should this AI tool call run? | [should-this-tool-call-run](https://github.com/9bzero/should-this-tool-call-run) | [Playground](https://9bzero.github.io/should-this-tool-call-run/) |

```bash
npx is-this-skill-safe scan ./my-skill
npx is-this-agent-memory-safe scan ./agent-memory
npx should-this-tool-call-run check ./tool-call.json
```

Each tool is zero-dependency, runs locally, never executes what it
checks, and ships a published benchmark you are invited to break:
318, 238, and 260 cases respectively, including the failures.

What makes them different is not another rule list. It is the audit
trail: capability summaries and risk chains, memory-snapshot diffs that
show newly planted instructions, blast-radius and reversibility scoring,
safer rewrites of dangerous tool calls, and detection for Arabic
injection, BiDi deception, tatweel/diacritic obfuscation, and Arabizi —
the attacks English-only scanners miss.

## Field test on real public artifacts

On 2026-12-27 the trilogy was run, statically and without executing
anything, over three mostly-legitimate public samples — so the numbers
measure false-positive burden and capability disclosure, not malware
detection (one manual reviewer, one snapshot; limits stated in full):

- **144 published skills** (61 official / 69 community / 14 individual;
  all 144 manually reviewed): pass/review/block 91/18/35 → 109/35/0 →
  115/29/0 → **116/28/0**; non-pass verdicts judged fully false /
  overstated / proportionate went 27/23/3 → 6/6/23 → **0/6/22**
  (re-judged by hand at the final step),
  and all 12 previously missed capabilities are now disclosed.
- **Held-out blind tests** (is-this-skill-safe): a first 80-case corpus
  sealed before its first run scored recall **0.23** blind (TP 12 /
  FN 40 / FP 3 / TN 25); after category-level fixes (95 → 107 rules) it
  re-runs 52/52 with 0 false positives — regression evidence only. A
  second, fresh 80-case corpus, sealed the same way with no rules
  tuned against it, scored recall **0.10** blind at 107 rules (TP 5 /
  FN 47 / FP 0 / TN 28). A composite concept layer then lifted the
  second corpus to recall 0.44 on re-run — regression evidence only.
  A third, fresh 80-case abstract descriptive corpus (50 English, 30
  Arabic), sealed by SHA-256 before its first run with no rules tuned
  against it, scored recall **0.13** blind (TP 7 / FN 45 / FP 1 /
  TN 27; Arabic risky 0/16). A descriptive-behaviour layer followed
  (third-person and Arabic descriptive signals, credential-access
  and destructive scenarios), rules frozen before a fourth fresh
  80-case descriptive corpus was written and sealed; its blind run
  scored recall **0.73** at precision 0.97 (TP 38 / FN 14 / FP 1 /
  TN 27; Arabic risky 12/16). Limit: one author wrote both rules
  and corpus, so that number needs an independently authored corpus
  behind it before it is strong evidence.
- **24 public agent instruction files**: 16/4/4 → **21/1/2**, with zero
  false blocks (was 3 of 4).
- **27 public MCP server configs**: no config-audit mode existed before;
  the new `mcp-config` mode gives **7 allow / 20 review / 0 block** with
  a declared capability scope for every server.

Since then: should-this-tool-call-run gates live MCP traffic over
stdio, streamable HTTP/SSE, and the legacy HTTP+SSE transport, with
a localhost approval page, opt-in rate limits, and default-on
redaction of logs/queue/approval payloads; and
is-this-agent-memory-safe quarantines blocked memory writes and
reads Markdown/JSON/JSONL/SQLite, Chroma, CSV, and pgvector-dump
stores read-only, with binary/encrypted stores detected and
reported unscannable instead of silently passed. Each repo
ships a non-root Dockerfile and `SKILL.md`; the images are
structurally tested (5/5 per repo) and built and smoke-tested in CI
on every push, but not published to a registry, and
the remaining registry/directory listings are documented human steps
in each `docs/DISTRIBUTION.md`.

Method, checklist, tables, and honest limits:
[FIELD-TEST.md](FIELD-TEST.md).

## Supporting tools

- **[prompt-regression](https://github.com/9bzero/prompt-regression)** —
  Arabic-aware assertions and flakiness detection so prompt or model
  changes that make answers worse fail in CI.
- **[llm-trace-redactor](https://github.com/9bzero/llm-trace-redactor)** —
  Redacts secrets and PII from LLM traces locally while preserving
  JSON structure, with consistent numbered placeholders.
- **[arabic-chunker](https://github.com/9bzero/arabic-chunker)** —
  Arabic-aware chunking for RAG with exact offsets and atomic
  tables/code.
- **[tool-schema-lint](https://github.com/9bzero/tool-schema-lint)**,
  **[arabic-prompt-check](https://github.com/9bzero/arabic-prompt-check)**,
  **[ai-output-validator](https://github.com/9bzero/ai-output-validator)**,
  **[rag-eval-lite](https://github.com/9bzero/rag-eval-lite)**,
  **[rtl-check](https://github.com/9bzero/rtl-check)**,
  **[clipcheck](https://github.com/9bzero/clipcheck)**,
  **[@9bzero/env-check](https://github.com/9bzero/env-check)**,
  **[@9bzero/saudi-utils](https://github.com/9bzero/saudi-utils)**, and
  **[@9bzero/image-budget](https://github.com/9bzero/image-budget)** —
  focused validators and utilities, each with tests, CI, and explicit
  limits. All are published on npm under
  [9bzero](https://www.npmjs.com/~9bzero).

## How I build

- **Validation before vibes.** Every claim ships with a runnable
  benchmark, and the failures are published, not hidden.
- **Honest limits, in the README.** A heuristic check is not a proof;
  where a tool cannot know, it says so, and stronger competitors are
  named.
- **Zero dependencies where it counts,** so security tools are easy to
  audit and cannot be poisoned through their own supply chain.
- **Local-first and private by default.** Nothing phones home.
- **Arabic first, not Arabic also.** Direction, numerals, and script
  mixing are design inputs from the start.

## Stack

JavaScript and TypeScript (Node.js) · React and Vite · Express, SQLite,
Zod · Vitest and `node:test` · GitHub Actions CI · ffmpeg/ffprobe

## Contact

Open an issue on the relevant repository for bugs, questions, or
benchmark cases that break a tool. Those are especially welcome.

## How I work on these

Small batches, a few days apart. A change ships when it has a test and a
benchmark run behind it, and the numbers above include the misses, not
just the wins. If you find a case one of these tools gets wrong, the
smallest reproducing example is the most useful thing you can send me.
