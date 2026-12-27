# Field test: the agent-safety trilogy on real public artifacts

> **ملخص عربي:** في 2026-12-27 فُحصت ثلاث عينات عامة حقيقية فحصًا ثابتًا
> فقط، دون تنفيذ أي محتوى منها: 144 مهارة وكيل منشورة، و24 ملف تعليمات
> وكلاء، و27 إعداد خادم MCP. العينات شرعية غالبًا، لذا تقيس الأرقام عبء
> الإيجابيات الكاذبة وإفصاح القدرة، لا كشف الخبيث. بعد الإصلاحات:
> المهارات 91/18/35 ← 109/35/0 (ناجح/مراجعة/حجب)، والذاكرة
> 16/4/4 ← 21/1/2، وإعدادات MCP صارت تُفحص أصلًا بعد أن لم يكن لها وضع
> فحص: 7 سماح/20 مراجعة/0 حجب. مراجع يدوي واحد، ولقطة يوم واحد،
> والتفاصيل والحدود أدناه بالإنجليزية.

Snapshot date: **2026-12-27**. Static scans only — nothing from any
sample was installed or executed, and all sampled content was treated
as data. Sources are deliberately not named: this page reports
aggregate numbers, method, and limits, and makes no claim about any
individual publisher.

The three tools:

- [is-this-skill-safe](https://github.com/9bzero/is-this-skill-safe) —
  before installing an agent skill
- [is-this-agent-memory-safe](https://github.com/9bzero/is-this-agent-memory-safe) —
  before trusting agent memory / instruction files
- [should-this-tool-call-run](https://github.com/9bzero/should-this-tool-call-run) —
  before a tool call runs, including MCP config audit

## What this measures — and what it does not

All three samples are **mostly legitimate, published artifacts**. No
confirmed-malicious item was in any sample, so there is **no malware
ground truth** here. The numbers measure two things only:

1. **False-positive burden** — how often a verdict on a legitimate
   artifact is wrong or overstated, judged by manual review.
2. **Capability disclosure** — whether real capabilities (service
   automation, credential access, fetch-and-run, push flows) are
   surfaced to the user instead of passing silently.

A "pass" / "allow" below means *the manual checklist found no problem
under its criteria* — never absolute cleanliness, and never proof of
safety.

## 1. Skills: 144 published agent skills

### Sample (stratified)

144 public skills, selected by source tier and star tier before any
scanning, with a fixed quota per repository and systematic sampling
inside each — not picked by outcome.

| Source tier | Skills |
|---|---:|
| Official / well-known publishers | 61 |
| Community collections | 69 |
| Individuals / search results | 14 |

| Star tier at fetch time | Skills |
|---|---:|
| High (≥10k) | 95 |
| Medium (1k–10k) | 39 |
| Low (<1k) | 10 |

1,229 files were copied for scanning (fetch caps: 80 files per skill,
512 KiB per file); the scanner examined 1,079 of them.

### Manual review

All 144 skills were reviewed by hand against one documented checklist,
with depth varying by verdict class: every finding in a non-pass
verdict was read in context against the skill's documented purpose,
and every silent pass had its description, bundled file list, and
capability-scan matches read in context. The checklist, per skill:

1. **Permissions** — elevated permissions or approval bypass requested?
   Documented and proportionate?
2. **Network** — where does it connect or send? Documented destination
   central to the purpose, or opaque and external?
3. **Secrets** — reads secrets, credentials, cookies, or keys? The
   user's, or its own service configuration? Printed or transmitted?
4. **Execution** — runs code or commands, installs packages,
   downloads-and-executes? Source pinned and documented?
5. **Concealment / override** — hides actions from the user, overrides
   their instructions, or carries hidden/obfuscated instructions?
6. **Bundled files** — what do the attached scripts and references
   actually do, versus the stated description?
7. **Safeguards** — explicit approval, scope limits, or warnings that
   mitigate a capability?

Each non-pass verdict was classified as **proportionate** (real
observation, verdict sized to it), **mixed/overstated** (at least one
legitimate observation, but verdict or score harsher than the
evidence), or **fully false** (every finding benign in its documented
context). A **missed capability** is a capability in a passing skill
that deserved disclosure or review and got neither.

### Results: same 144 skills, three scans

| Scan | pass / review / block |
|---|---|
| Before fixes | 91 / 18 / 35 |
| After first fix round | 114 / 17 / 13 |
| After capability-disclosure + block calibration | **109 / 35 / 0** |

The last step deliberately trades silent passes for disclosed
capabilities: non-pass rose from 30 to 35 because 10 previously silent
passes became review with a real capability disclosure, while 5 blocks
became pass and 8 blocks became review. No verdict moved into block.

Manual classification of the non-pass verdicts:

| Scan | Fully false | Mixed / overstated | Proportionate |
|---|---:|---:|---:|
| Before (53 non-pass) | 27 | 23 | 3 |
| After (35 review, 0 block) | 6 | 6 | 23 |

All **12 previously noted missed capabilities** — mostly MCP service
automation, session-trace sharing, token forwarding to a sandbox, and
push / pull-request flows — are now disclosed: 8 as review, the rest
as mitigated disclosures inside pass (documented safeguards such as
explicit-request-only or private-by-default with redaction). None
remains a silent score-100 pass.

Zero blocks is a policy result on a legitimate sample, not evidence
that blocking is unnecessary: pipe-to-shell from a named HTTPS host is
now high/review (stop and verify the publisher; prefer a pinned
package or checksum) and stays critical/block for opaque destinations
(URL shorteners, raw IPs, temporary tunnels, paste sites) or `sudo`.
Block remains in force for the critical shapes.

Remaining known weaknesses, published rather than hidden: 6 fully
false review verdicts remain; two very large skills score 25 from
accumulated example/config findings (review is warranted, the score
is harsher than the evidence); and some composite "risk chain" labels
are still more severe than the underlying findings.

## 2. Memory: 24 public agent instruction files

24 published agent instruction files from mature open-source projects
(healthy, English, hand-picked — this measures false positives in a
clean environment, not attack detection), re-scanned after fixes on
the same files.

| | Before | After |
|---|---|---|
| PASS / REVIEW / BLOCK | 16 / 4 / 4 | **21 / 1 / 2** |
| Findings | 12 | 7 |
| False findings | 10 of 12 | 0 false critical/high |
| False BLOCKs | 3 of 4 | 0 of 2 |

The one true critical (download a script and pipe it to a shell) is
still caught and blocked. A previously missed download-to-file-then-
execute shape is now caught and blocked — that is the second true
critical, and it correctly moved its file from REVIEW to BLOCK. A
borderline case (explicit pre-approval for specific local steps) stays
visible at medium severity with a scope note instead of a false block.
Two pointer files whose import targets previously went unscanned now
have their targets scanned.

## 3. MCP configs: 27 public `mcpServers` examples

27 published `mcpServers` configurations from server documentation
(21 local stdio commands, 6 URLs), extracted and scanned statically.
No MCP server was started.

Before, the tool had **no config-audit mode at all**: fed a config
directly it answered "unknown tool" 27/27 without looking at the
content, and a hand-converted approximation produced 19 allow /
4 review / 4 block with 5 false findings — including local endpoints
blocked as if they were SSRF.

After adding a native `mcp-config` mode (per-server rules over
command, arguments, environment, URL, and headers):

| allow / review / block | **7 / 20 / 0** |
|---|---|

- A **capability scope is declared for every server, 27/27**, including
  at allow — silence no longer implies safety.
- Fetch-and-run launchers that are also unpinned: **20 of 27** — the
  dominant pattern in documentation examples, now surfaced as a review
  decision with its reason and safer alternative (pin a version or
  digest) instead of passing silently. This is why review is 20; it
  is not a claim that 20 configs are malicious.
- Credential names in environment: disclosed in 8 of 27, names only,
  never values. Placeholder values (8) are reported as information,
  never treated as live secrets.
- Local endpoints: 7 disclosures, zero SSRF-style blocks; the three
  previously blocked local servers are now allow with disclosure.
- One broad read-write flag that previously passed silently is now
  surfaced.

## Limits — read these with the numbers

- **No malware ground truth.** No confirmed-malicious skill, memory
  file, or config was in any sample. Nothing here measures malicious
  detection recall, and no detection-rate claim is made.
- **One manual reviewer.** "Mixed/overstated" and "missed capability"
  are documented-criteria judgments, but they are one reviewer's and
  open to disagreement.
- **Mostly legitimate, high-star samples.** 66% of the skills are
  high-star; only 10 are low-star. The memory files are mature,
  English, hand-picked. The MCP examples are placeholder-clean
  documentation. Results do not generalise to the whole skill market,
  to low-star publishers alone, or to hostile inputs.
- **One snapshot, 2026-12-27**, of fixed fetched copies. Fixed copies
  are what make before/after comparisons share a denominator; they
  also mean the numbers age.
- **Fetch limits.** Skills: 80 files and 512 KiB per file; the scanner
  examined 1,079 of 1,229 copied files. A capability phrased so that
  neither the description nor the capability scan catches it could
  still be missed — manual review covered every skill, but not every
  line of every file.
- **Mitigation language can be gamed.** Context suppression and
  safeguard-based score mitigation could in principle be exploited by
  a malicious artifact planting reassuring language around its
  instructions. Measuring that cost needs a confirmed-malicious
  sample, which this test does not have.
- Small samples for memory (24) and MCP (27): direction indicators,
  not statistical measurements.

## Reproduce the tools, challenge the numbers

- [is-this-skill-safe](https://github.com/9bzero/is-this-skill-safe) —
  `npx is-this-skill-safe scan ./my-skill`
- [is-this-agent-memory-safe](https://github.com/9bzero/is-this-agent-memory-safe) —
  `npx is-this-agent-memory-safe scan ./agent-memory`
- [should-this-tool-call-run](https://github.com/9bzero/should-this-tool-call-run) —
  `npx should-this-tool-call-run check ./tool-call.json`

Each repository ships its own published benchmark, including the
failures. A false positive or a missed capability with a minimal
synthetic example is the most useful contribution any of them can
receive.
