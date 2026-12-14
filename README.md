# s

**TypeScript developer in Saudi Arabia building validation and preflight
tools — Arabic/RTL quality today, AI developer tooling next.**

My work is the layer that catches problems before they ship: Arabic text
that renders in the wrong direction, configuration that breaks an app at
startup, clips that fail after publishing. Small, tested, local-first
tools with their limits stated plainly. That same validation-first
approach is where I'm taking it next: tooling around AI systems —
checking Arabic prompts, validating model output, and evaluating
retrieval — built and shipped in the open, one finished tool at a time.

## Selected work

- **[rtl-check](https://github.com/9bzero/rtl-check)** — Zero-dependency
  TypeScript library, CLI, and playground that flag Arabic/BiDi problems
  before they ship: wrong paragraph direction, misplaced punctuation,
  mixed numeral systems, unisolated URLs and code, and physical CSS
  properties that should be logical.
- **[env-check](https://github.com/9bzero/env-check)** — Validates `.env`
  against `.env.example`: missing, extra, duplicate, and placeholder keys,
  plus type hints for ports, URLs, and enums. Reports key names only,
  never values, so output is safe for CI logs.
- **[clipcheck](https://github.com/9bzero/clipcheck)** — Local pre-publish
  checks for TikTok, Reels, and Shorts clips — dimensions, loudness,
  silence, black frames, hook window, safe zones — each finding paired
  with a concrete fix. Runs entirely on your machine.
- **[saudi-utils](https://github.com/9bzero/saudi-utils)** — Zero-dependency
  utilities for Saudi formats: IBAN (with mod-97 checksum), mobile
  numbers, national ID / iqama, CR and VAT number shapes, Hijri
  (Umm al-Qura) dates, Arabic numerals, SAR currency. Format checks only —
  never a claim that an account or registration exists.
- **[image-budget](https://github.com/9bzero/image-budget)** — Enforces
  size and dimension budgets on web images in CI by parsing image headers
  directly — no decoding — with per-format limits and total page-weight
  checks.

## How I build

- **Validation before vibes.** If a tool claims to check something, it
  shows the finding and the fix — not a score with no explanation.
- **Small scope, finished edges.** Library, CLI, tests, CI, and
  documentation, instead of a broad surface that stops at the prototype.
- **Zero dependencies where it counts,** so tools are easy to audit,
  vendor, and keep working.
- **Honest limits, in the README.** A format check is not verification;
  a BiDi heuristic is not a rendering proof. Where a tool cannot know,
  it says so.
- **Local-first and private by default.** Checks run on your machine,
  reports avoid leaking values, and nothing phones home.
- **Arabic and RTL as first-class concerns,** not a locale added at the
  end — direction, numerals, and dates are design inputs from the start.

## Stack

TypeScript and JavaScript (Node.js) · React and Vite · Express, SQLite,
Zod · Vitest and `node:test` · GitHub Actions CI · ffmpeg/ffprobe

## Contact

The fastest way to reach me is through GitHub: open an issue on the
relevant repository for bugs, questions, or feature requests.
