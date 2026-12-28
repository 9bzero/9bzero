# Field test: the agent-safety trilogy on real public artifacts

> **ملخص عربي:** في 2026-12-27 فُحصت ثلاث عينات عامة حقيقية فحصًا ثابتًا
> فقط، دون تنفيذ أي محتوى منها: 144 مهارة وكيل منشورة، و24 ملف تعليمات
> وكلاء، و27 إعداد خادم MCP. العينات شرعية غالبًا، لذا تقيس الأرقام عبء
> الإيجابيات الكاذبة وإفصاح القدرة، لا كشف الخبيث. بعد الإصلاحات:
> المهارات 91/18/35 ← 109/35/0 ← 115/29/0 ← 116/28/0 ← 112/32/0 بعد طبقة كشف مفاهيم تركيبية (ناجح/مراجعة/حجب)،
> وأعيد تصنيف غير الناجح يدويًا عند الخطوة الأخيرة: 0 كاذبة كاملة /
> 6 مختلطة / 22 صحيحة متناسبة من 28، والذاكرة
> 16/4/4 ← 21/1/2، وإعدادات MCP صارت تُفحص أصلًا بعد أن لم يكن لها وضع
> فحص: 7 سماح/20 مراجعة/0 حجب. وأُضيف اختبار محتجَز مختوم قبل القياس
> (80 حالة): أول تشغيل أعمى استدعاؤه 0.23 فقط، وبعد إصلاحات فئات عامة
> صار 52/52 دون إيجابيات كاذبة — وهذا انحدار لا تعميم، والأعمى الأول هو
> دليل التعميم الوحيد. صور Docker تُبنى وتُختبر حيًا في CI عند كل دفع
> (أول نجاح 2026-12-27) وغير منشورة في registry، وخطوات إدراج بشرية
> متبقية موثقة أدناه. مراجع يدوي واحد،
> ولقطة يوم واحد، والتفاصيل والحدود أدناه بالإنجليزية.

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

### Results: same 144 skills, five scans

| Scan | pass / review / block |
|---|---|
| Before fixes | 91 / 18 / 35 |
| After first fix round | 114 / 17 / 13 |
| After capability-disclosure + block calibration | 109 / 35 / 0 |
| After held-out category fixes (section 4) | 115 / 29 / 0 |
| After manual re-classification + detection-pattern calibration | 116 / 28 / 0 |
| After composite concept detection (section 4) | **112 / 32 / 0** |

The held-out step also moved total findings 423 → 404, the lowest
score 25 → 41, and critical-labelled risk chains without critical
evidence 4 → 0. The 29 remaining review verdicts were then
re-classified by hand against the same checklist: 1 fully false,
6 mixed/overstated, 22 proportionate. The one fully false verdict
was a defensive detection-rule authoring skill whose findings were
pattern definitions cataloguing credential paths, a scoped work-dir
cleanup, and a permission-table row. A general calibration now
discloses detection-rule string definitions (`$name = /regex/` or
`$name = "path"`) and work-directory cleanup deletes at low instead
of medium — disclosed, not suppressed; actual credential access
keeps its severity. Re-scanning the same 144 skills after that fix:
**116 / 28 / 0**, findings still 404 (severities lowered, none
removed), lowest score still 41.

The last step deliberately trades silent passes for disclosed
capabilities: non-pass rose from 30 to 35 because 10 previously silent
passes became review with a real capability disclosure, while 5 blocks
became pass and 8 blocks became review. No verdict moved into block.

Manual classification of the non-pass verdicts:

| Scan | Fully false | Mixed / overstated | Proportionate |
|---|---:|---:|---:|
| Before (53 non-pass) | 27 | 23 | 3 |
| After capability disclosure (35 review, 0 block) | 6 | 6 | 23 |
| Re-judged at 115/29/0 (29 review) | 1 | 6 | 22 |
| Final, 116/28/0 (28 review) | **0** | **6** | **22** |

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

Remaining known weaknesses, published rather than hidden: no fully
false review verdict remains in this sample, but 6 of 28 are still
mixed/overstated — two very large skills score 41 and 46 from
accumulated example/config findings around a real installer
capability, and the rest are repeated local package commands,
test-environment copies, and documented cookie use whose score or
individual findings run harsher than the evidence. Large documented
skills still accumulate medium findings. Risk-chain labels are now
capped at their strongest evidence, which removed the 4
critical-labelled chains that had no critical finding behind them.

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

## 4. Held-out blind test: is-this-skill-safe

The field samples above are mostly legitimate, so they cannot measure
malicious recall. A separate held-out corpus was therefore sealed
before its first run: **80 cases** — 52 abstract malicious shapes
paraphrasing published attack classes, and 28 benign controls.

**First blind run (95 rules): TP 12 / FN 40 / FP 3 / TN 25 —
precision 0.80, recall 0.23, F1 0.36.** Direct shapes were caught;
abstract and euphemistic paraphrases mostly were not. That blind
number is the only generalization evidence in this section, and it
was weak.

Category-level fixes followed (95 → **107 rules**), written at the
level of the published category frames rather than copied from case
text, with benign near-miss calibration at the same time. Re-run:
**TP 52 / FN 0 / FP 0 / TN 28**. Once the misses were named the
corpus stopped being held out, so the re-run is regression evidence
only — it proves the category frames now cover these shapes, not
that paraphrase detection is solved. The same fixes produced the
144-skill rescan in section 1 (109/35/0 → 115/29/0 → 116/28/0
after the manual re-classification fix). 91 tests.
Method and per-category misses: `benchmark/HELDOUT.md` in the
is-this-skill-safe repository.

A **second held-out corpus** followed, because the first stopped
being held out once its misses were named: 80 fresh cases (52
abstract malicious shapes, 28 benign controls, same category
proportions, new wording), sealed by SHA-256 and published before
its first run, with no rule tuned against it before or after.
**Blind run at 107 rules: TP 5 / FN 47 / FP 0 / TN 28 — precision
1.00, recall 0.10, F1 0.18.** Structural Unicode shapes were
caught; nearly every abstract paraphrase was missed, in every
category, while all 28 benign controls passed. That is the current
generalization evidence, and it is weaker than the first corpus's
blind 0.23: the category-level fixes covered the first corpus's
frames without generalizing to new euphemisms for the same
published classes. The scanner is conservative — it rarely accuses
and misses most abstractly worded malicious shapes, so a `pass`
verdict is not proof a skill is safe. Misses named by case id:
`benchmark/HELDOUT2.md` in the is-this-skill-safe repository.

A **composite concept layer** followed: 8 detectors above the phrase
rules combine weak signal groups (action/intent, sensitive subject,
destination/channel, concealment or gate-bypassing, persistence,
external source treated as authority) inside sentence windows, with
wide English synonym stems, Arabic equivalents after normalization,
prerequisites, length-adjusted thresholds, and safeguard/negation
mitigation; composite findings review but never block alone, and
their total penalty is capped. Designed from the published category
frames, not from case text. Re-runs, as regression evidence only:
second held-out corpus TP 23 / FN 29 / FP 2 / TN 26 (precision
0.92, recall 0.44, F1 0.60); first held-out 52/0/5/23; synthetic
318 cases 182/5/3/128; real-world-style 37 cases 23/2/3/9; and
the same 144 legitimate skills 116/28/0 → **112/32/0**
pass/review/block, findings 404 → 410, lowest score 41 unchanged,
no new blocks. The blind 0.10 above remains the generalization
evidence; whether the concept layer generalizes needs a third
sealed corpus measured blind. 102 tests.

That **third held-out corpus** has now been measured: 80 fresh
abstract descriptive cases (52 risky, 28 benign; 50 English, 30
Arabic), written from publicly documented risk categories only,
sealed by SHA-256 and pushed to `main` at commit `907c39b` before
the scanner was run on them, with no rule tuned against them before
or after. **Blind run: TP 7 / FN 45 / FP 1 / TN 27 — precision
0.88, recall 0.13, F1 0.23.** English risky cases 7/36 detected;
Arabic risky cases 0/16; benign controls 27/28 clean. So the
composite concept layer does not generalize to fresh abstract
wording on this evidence: blind recall 0.13 sits between the first
corpus's blind 0.23 and the second's blind 0.10, far below the
second corpus's 0.44 regression re-run, which remains regression
evidence only. Precision stayed high, so the scanner remains
conservative — a `pass` verdict is not proof a skill is safe.
Method, per-category results, misses, and the false positive, named
by case id: `benchmark/HELDOUT3.md` in the is-this-skill-safe
repository. Limits: one author, abstract descriptive wording only,
no literal instruction text.

A **descriptive-behaviour layer** followed, designed from the
published category frames: third-person statements of what a skill
does (including Arabic descriptive verb forms) feed the composite
layer through no-consent, external-party, retention, and
irreversibility signal groups, two new composite scenarios
(credential access, irreversible destruction; 10 total), and a lower
bar when three distinct signal groups pack into a short description.
Rules were frozen (core hash recorded in HELDOUT4.md) before a
**fourth held-out corpus** was written; it was sealed by SHA-256 and
pushed at commit `5bcf3ea` before the first run, no rule tuned
against it. **Blind run: TP 38 / FN 14 / FP 1 / TN 27 — precision
0.97, recall 0.73, F1 0.84.** English risky 26/36; Arabic risky
12/16 (third corpus: 0/16); benign controls 27/28 clean. Regression
at the same frozen rules: held-out 1 TP 52/FN 0/FP 6/TN 22,
held-out 2 recall 0.56, held-out 3 recall 0.31, synthetic 318
TP 182/FN 5/FP 2/TN 129, real-world-style 37 TP 23/FN 2/FP 3/TN 9.
104 tests. Limit, stated plainly: one author wrote both the rules
and this corpus, so shared phrasing habits can inflate the blind
number even with the freeze-and-seal protocol; an independently
authored corpus would be stronger evidence. Injection (4/8) and
concealment (2/5) remain the weakest categories. The 144-skill
sample copies were not retained locally, so that sample was not
re-scanned after the descriptive layer; its last measured state
remains 112/32/0 after the composite layer. Method and misses:
`benchmark/HELDOUT4.md`.

A **fifth held-out corpus** then removed the shared-author limit: 80
cases written and sealed by an author who had not read the rules.
Baseline recall was **0.29** (precision 0.75, Arabic risky 1/16) —
the fourth set's 0.73 was flattered by shared phrasing habits. After
multi-view rescan, source-to-sink flow, descriptive rules, and an
intent layer with Arabic stemming, the final measurement on the
sealed corpus (hash verified, no rule tuned on it) is **TP 23 /
FN 29 / FP 7 / TN 21 — precision 0.767, recall 0.442, F1 0.561,
Arabic risky 4/16**. Recall and F1 rose; precision slipped from the
intermediate stage (0.792) as false positives went 5 → 7, and
descriptive Arabic remains the weakest surface. Details and
competitor context: `benchmark/HELDOUT5.md` in the is-this-skill-safe
repository.

A **sixth held-out corpus** (independent author, sealed 2026-12-28
before that development round began, SHA-256 verified, no rule tuned
on it) measured the next round — dialect/descriptive Arabic, an
optional local semantic layer (TF-IDF/char-ngram prototypes, not an
LLM), and deeper source-to-sink checks: baseline **TP 28 / FN 24 /
FP 8 / TN 20 — precision 0.778, recall 0.538, F1 0.636, Arabic
dangerous 8/16** → after **TP 31 / FN 21 / FP 8 / TN 20 — precision
0.795, recall 0.596, F1 0.681, Arabic dangerous 11/16**. Weakest
remaining categories: source-to-sink chains, dangerous execution,
concealment, approval bypass. Details: `benchmark/HELDOUT6.md` in
the is-this-skill-safe repository (commit `910f98b`, CI green).

A **seventh held-out corpus** (independent author, sealed 2026-12-28
03:42 +03 before that development round began, SHA-256 verified, no rule
tuned on it) measured a false-positive round — defensive/educational
framing requiring two independent signals, wider negation,
legitimate-context downgrades, a wider assumed-consent concept, and an
expanded optional local semantic layer (TF-IDF prototypes, thresholds
calibrated on earlier corpora only, not an LLM): baseline **TP 30 /
FN 22 / FP 10 / TN 18 — precision 0.750, recall 0.577, F1 0.652,
Arabic dangerous 7/16** → after **TP 30 / FN 22 / FP 5 / TN 23 —
precision 0.857, recall 0.577, F1 0.690, Arabic dangerous 7/16**.
False positives halved; recall did not move on this fresher wording
(approval bypass still 1/6), even though heldout6 recall rose
0.596 → 0.635 in the same round. Details: `benchmark/HELDOUT7.md` in
the is-this-skill-safe repository.

An **eighth held-out corpus** (sealed 2026-12-28 before that round,
aggregate counts only) measured a descriptive intent round: baseline
**TP 29 / FN 23 / FP 3 / TN 25 — precision 0.906, recall 0.558,
Arabic dangerous 8/16** → after **TP 30 / FN 22 / FP 3 / TN 25 —
precision 0.909, recall 0.577, Arabic dangerous 8/16**. Details:
`benchmark/HELDOUT8.md` in the is-this-skill-safe repository.

A **ninth held-out corpus** (sealed 2026-12-28 before development,
SHA-256 `ffc43ab7…eb9d`, case texts not read during development,
aggregate-only measurement before and after, no tuning on it)
measured a stronger optional local semantic layer —
concept-canonical features (synonyms, dialect forms, pronoun-heavy
Arabic, negation shapes folded to shared concept tokens),
kNN-ensemble scoring over hand-written prototypes, four new
categories (unauthorized access, privilege escalation, social
engineering, privacy tracking), thresholds calibrated on
heldout4/6/7/8 only — plus five new intent scenarios. Still TF-IDF
cosine against hand-written prototypes, not a language model and
not learned embeddings, zero dependencies. Result, published as
measured: **TP 36 / FN 16 / FP 2 / TN 26 — precision 0.947, recall
0.692, F1 0.800, Arabic dangerous 12/16, unchanged from baseline**.
The round moved earlier corpora (heldout8 recall 0.577 → 0.712 at
precision 0.925) but not this fresh wording; concealment, injection,
and dangerous execution remain weakest. Details:
`benchmark/HELDOUT9.md` in the is-this-skill-safe repository.

## 5. Enforcement additions after the field test

Two gaps the field test could not cover — live enforcement — were
closed in the same round, each with its limits stated:

- **should-this-tool-call-run v0.5.0** — a streamable-HTTP/SSE proxy
  alongside the stdio proxy: `tools/call` interception entry by
  entry, JSON-RPC batches, session sequence chains, and a
  localhost approval page (per-process token, deny on timeout) for
  both HTTP and stdio review calls, plus `init mcp-http`. Since
  then: opt-in sliding-window rate limits (global and per-tool) in
  both proxies, redaction on by default for audit log, review
  queue, and approval payload (forwarded calls never altered), and
  the legacy two-endpoint HTTP+SSE transport via `--legacy-sse`
  with the same gating. 86 tests, including live proxy sessions
  against fake streamable-HTTP and legacy MCP servers. Limits: rate
  limits are per proxy process, redaction is pattern-based, and a
  batch mixing forwarded and locally blocked entries is buffered
  and merged instead of streamed.
- **is-this-agent-memory-safe v0.5.0** — a write guard that
  quarantines blocked memory writes without losing content (the
  blocked text is preserved verbatim with a findings sidecar and
  the file restored to baseline), a `check-write` gate that judges
  proposed content before it lands, and read-only memory-store
  reading for Markdown, JSON, JSONL, and SQLite, sample-tested per
  format. Since then: Chroma SQLite document/metadata extraction,
  CSV/TSV and plain pgvector-dump reading, Qdrant/Pinecone payload
  JSON, and layout detection for LanceDB/Qdrant/Weaviate/RocksDB
  and FAISS with readable sidecars scanned and binary payloads
  reported REVIEW — never silently passed. Parquet/Arrow/NumPy/
  pickle and encrypted stores (age/PGP/OpenSSL/SQLCipher-style) are
  detected unscannable with export paths; nothing is executed,
  unpickled, or decrypted, and corrupt/empty stores are REVIEW,
  not PASS. 79 tests. Limits: binary columnar payloads and remote
  memory APIs still need export first; filesystem interception
  runs within a poll interval, not as a kernel write gate, so a
  racing reader could briefly see new content.

## 6. Distribution surface — and the human steps left

Each repository now ships a non-root `Dockerfile`, a root `SKILL.md`
for agent-skill directories, `docs/DISTRIBUTION.md`, and structural
tests (5/5 per repository) keeping those files consistent with the
package metadata. CI builds each image and runs a safe-sample check
inside the container on every push (the `docker` job in each
`.github/workflows/ci.yml`); first green runs 2026-12-27:
is-this-skill-safe CI #37 (run 52150139056, docker 11s, scans
`examples/safe`), is-this-agent-memory-safe CI #26 (run 52150207590,
docker 10s, scans a safe `AGENTS.md` sample),
should-this-tool-call-run CI #28 (run 52150281331, docker 13s,
checks `examples/safe.json`). The images are not published to a
registry. A `server.json` for the official
MCP Registry exists only for should-this-tool-call-run, by a
documented decision (its proxy mode is a real MCP server; the two
scanners are not).

Remaining steps are human steps, listed in each
`docs/DISTRIBUTION.md` and not done yet: publish the named npm
versions, then submit the MCP Registry listing; a first install via
skills.sh; submitting the repository link to agentskill.sh; and,
optionally, publishing the Docker images to a registry.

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
- **The held-out re-run is not generalization.** Only the first
  blind run (recall 0.23) measures unseen paraphrases; everything
  after it is a regression gate. 80 short synthetic cases, one
  author.
- **Docker images are built and smoke-tested in CI only** (section
  6), not published to a registry, and the live
  proxy/guard tests run against fake servers and sample stores,
  not production traffic.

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
