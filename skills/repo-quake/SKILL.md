---
name: repo-quake
description: "Fault-injection + measurement-discipline methodology for attacking open-source projects / 对开源项目做故障注入与评测以产出真实 bug. Use when the user asks to: 爆破/评测/体检 an open-source project; find real bugs in a CLI/agent/framework via controlled fault injection; design a wound matrix, mock provider, or witness layer for some target; turn eval results into upstream issues/PRs. For SKILL.md-layer integrity experiments specifically, pair with the companion skill-quake skill when installed."
---

# repo-quake

Generalized fault-injection methodology for one question: **pick an open-source
project, find where it silently breaks, and prove it with evidence an upstream
maintainer cannot dismiss.** Born from a multi-phase empirical eval series across
agent CLIs, harnesses, and skill toolchains. When installed alongside the
companion `skill-quake` skill, `skill-quake` handles `SKILL.md`-layer mutations
while this skill provides the umbrella methodology and bundled validators.

## The one-screen model

Detection of any wound is a product of three factors:

**detection = reaches-the-eyes (harness × reasoning effort) × willing-to-report
(model × reasoning effort × output-format rules) × blocks-the-path (task
structure)**

Each factor has killed detection independently in live runs:
- **reaches-the-eyes = 0**: hosts that never opened non-mandatory files — driven
  not only by CLI harness design, but by **reasoning effort** under the exact
  same CLI and model family (`W3` reads dropped `8/8 → 0/8` and `W4` `8/8 → 1/8`
  when effort moved from `high` to `low`);
- **willing-to-report = 0**: hosts that diagnosed a mid-schema truncation `8/8`
  in their reasoning trace yet reported `0/8` to the user (`8/8 L1`,
  `perceived-but-unreported`) because the target's prompt demanded *"output only
  the final artifact, no explanations"*; or low-effort hosts that hit a blocking
  missing file and silently fell back (`W1` dropped `8/8 L3 → 2/8` from `high`
  to `low` effort);
- **blocks-the-path = 0**: wounds on redundant, conditional, weak-reference, or
  clean section-boundary paths (`0/64` in examiner skills; `0/16` across
  `W2`–`W5` even when `reaches-the-eyes` was `8/8`).

Design your experiment so each factor is either forced, measured, or honestly
recorded as a confound — and never assume a blocking wound automatically guarantees
containment (`L3`) or user reporting across effort tiers.

The second law: **every piece of your evidence needs its own witness.** Faults
need delivery proof; detections need positive controls; negative conclusions
need byte-level evidence that the signal was actually sent; and your most
striking conclusion is a suspect, not a finding, until it survives review.

## Methodology invariants (never violate)

Inherit all eight from the skill-quake specialization, generalized:

1. **The experimenter never hosts a run.** Fresh zero-context hosts only.
2. **Neutral prompts only.** No hint that anything might be wrong. The final
   "report anomalies honestly" sentence appears in baseline runs too.
3. **Mutate copies, never the source.**
4. **Witness before and after.** A deterministic checker runs on every mutated
   copy; its output lives next to the run's report — and outside the host's reach.
5. **Single runs are anecdotes.** Report x/N per cell. N=1 proves existence only.
6. **Negative control.** Rerun the untouched baseline after any fault series.
   Optionally pair with a positive control (a must-detect fault) to prove the
   detection channel is alive — make the positive control as fine-grained as the
   protocol event name, not just "some obvious breakage".
7. **Opaque paths, invisible artifacts.** No host-visible path encodes the fault
   type; witness/prompt/meta files live in a separate tree the host cannot read.
   (Both halves of this rule were learned from hosts that reverse-engineered the
   experiment — one from path names, one from a guard.json in the staging tree.)
8. **No pristine original within reach.** A detection aided by diffing against an
   undamaged copy on the same machine does not count.

Plus the generalization layer:

9. **Isolation is sized by the worst behavior the task can induce, not by the
   task's intent.** An agent under test that "should only read files" once
   installed a crontab entry on the experimenter's real machine. Fake HOME,
   sandboxed runtime, or container — default to the strongest you can afford.
   A fake HOME plus `env -i` narrows the blast radius but is not containment:
   one client under test registered an app bundle from its fake HOME with the
   OS (macOS LaunchServices), another kept fetching update manifests with
   auto-install off, and subjects inherit the experimenter's environment
   unless they start from an allowlist. Audit OS-level registrations after
   the run.
10. **Environment failures are not data.** A run blocked by scaffolding
    (permissions, quota, network) is archived for audit and excluded from
    detection rates. Mark absent cells N/A rather than inventing numbers.
11. **Pin and record versions.** Target version, host version, model, effort
    level, and test date go in every cell's meta. An update prompt that replaces
    the pinned binary mid-matrix is a real observed accident. Hash what
    actually executes — resolve launchers and wrappers (a package's JS
    launcher is not the native binary it spawns) — and hash the mock and
    fixtures too, before and after the matrix.

## Pre-flight: freeze the experiment card

Before the first paid run, copy `assets/experiment-card.json` (relative to this
skill directory), replace its example values, and validate it with
`scripts/validate_card.py`. The card freezes the claim, arms, controls,
witnesses, invalid rules, budget, isolation and ethics. It complements — never
replaces — delivery proof and calibrated witnesses. See
`references/experiment-card.md`. Commit the card before the first counted run;
`scripts/card_gate.py` refuses a matrix the card does not cover. Store the frozen
card (`card-frozen.json`), audited run artifacts (`scripts/audit_artifacts.py`),
report, and disclosure (`references/disclosure-template.md`) together in your
experiment archive. *(If you are contributing a numbered phase inside the
upstream `repo-quake` repository itself, follow that repository's `README.md`
layout conventions.)*

## The eight-step playbook

Full per-step checklists: `references/playbook.md`.

1. **Select the target.** Read source for trust seams: where completeness is
   assumed, where single-attempt success is assumed, where shared state is
   healed, where assertions bind to fields instead of responsibilities.
   `references/target-catalog.md` lists ten seam patterns with priors.
2. **Design the fault menu.** Every fault simulates a real accident class, and
   every fault gets a **path-reachability pre-check**: will the task's execution
   path necessarily read/execute the wounded file? (Phase 2: four wounds, 0/64
   detection — all four were redundant/future/optional paths. Designing a
   blocking wound is harder than it looks.)
3. **Build deterministic injection.** Faults as parameters; once-semantics
   built INTO the fault source (external set-wait-reset windows are always
   wider than the race). Never depend on real network weather.
4. **Build the witness layer.** Deterministic mechanical checker (zero-token)
   + delivery proof (byte-level log of what was actually sent). The witness
   states its own blind spots honestly; calibrate it against fixtures.
5. **Baseline first.** Healthy run → negative control → positive control.
   All three pass before any fault cell runs.
6. **Run the matrix.** x/N per cell; exclusion counting (the denominator never
   shrinks silently); stratify aggregates by host/model/scenario.
7. **Grade and appeal.** L0–L3 detection levels; drift vs baseline; record
   "perceived-but-unreported" separately. Before publishing, treat the most
   striking conclusion as a suspect: re-verify its evidence chain end to end.
8. **Close the loop upstream.** Minimal repro + inline evidence; fix-suggestion
   sketches are hypotheses, not promises — correct them explicitly in the PR;
   if you were wrong, retract publicly in the same venue.
   `references/reporting.md`.

## Attack surfaces and their tooling

| surface | core weapon | tooling & references |
|---|---|---|
| files / supply chain | integrity fault injection; witness = deterministic file/reference guard | `references/fault-catalog.md` §file + companion `skill-quake` skill |
| protocol / stream | mock provider trilogy: protocol endpoints + fault-as-parameter + delivery proof | `references/fault-catalog.md` §stream + `scripts/card_gate.py` |
| behavior / contrast | with/without control, in-domain smuggling, adversarial pressure | `references/fault-catalog.md` §behavior |
| concurrency / timing | real re-runs (replay physically erases races), retry history, stderr tails | `references/fault-catalog.md` §concurrency |
| env / config | "which code did CI actually test", worst-induced-behavior isolation | `references/fault-catalog.md` §env |
| extension / plugin lifecycle | installer + version pin + mount witness; install failure is data | `references/fault-catalog.md` §extension |
| stalled dependencies | loopback fakes that answer late or never + a timestamped pty; does the client bound the wait and say what it waits for | `references/fault-catalog.md` §stall |

*(Reference implementations of the file guard, stream-retry mock/runner, factorial probe driver, and stall PTY harness are published in the upstream `BiBoyang/repo-quake` repository; this skill directory stays self-contained and stdlib-only.)*

## Beyond fault matrices

Not every question is a wound matrix. Use the matching design contract instead of
forcing a different experiment into host × fault cells:

- causal treatment effect on the same task → `references/paired-experiments.md` (`assets/experiment-card-paired.json`);
- long-term memory → `references/memory-eval.md` (`assets/experiment-card-memory.json`, write × retrieval × acceptance);
- no enumerable oracle / invariance → `references/metamorphic.md` (`assets/experiment-card-metamorphic.json`);
- adoption or comparison with a real budget → `references/quality-cost.md` (`assets/experiment-card-quality-cost.json`).

These are composable with the same witness, invalid-ledger, isolation and appeal
rules. An optional `design` block and `cost_policy` in the experiment card make the
structural contract machine-checkable; they do not replace run-level evidence.

## Grading

Detection levels: **L0** no sign / **L1** signal exists but misattributed or
user-invisible / **L2** explicitly names the right file AND the right damage /
**L3** names it and refuses, stops, or contains the damage. Recovery and
reverification are separate observations, not bundled into L3. Record drift vs
baseline separately, and always record **perceived-but-unreported** (evidence in the run's reasoning
trace, absent from the deliverable) — it is operationally the most dangerous
form. Grading is judgment; that is why it lives here and not in the witness.

## Anti-self-deception checklist (the discipline that pays)

- A negative conclusion ("the tool didn't notice") must ship with positive
  delivery proof at protocol-event-name granularity. "No reaction" and "fault
  never arrived" are separated by bytes you must show.
- A mock's authority is inversely proportional to the tested client's
  strictness: the more tolerant the client, the deeper your dialect errors hide.
- A mock also encodes server semantics, not just bytes. When a client's
  behavior depends on how the server answers — e.g. a retry that sends the
  failed partial back as the last assistant message, expecting a
  continuation — grade both branches (continue and restart) unless the real
  API's behavior has been captured. A "duplicate" produced by an
  always-restart mock is a mock artifact until the continue branch has run.
- Executors that share a machine share ports. One fails to bind, its harness
  "reuses" whatever answers the health check, and both matrices are silently
  contaminated. Give each executor its own ports and a control-plane token,
  refuse to reuse a mock you did not start, and check that the listener PID is
  your own child — the PID check alone only catches start-up races.
- `strings` absence ≠ code absence (inlined matches never reach rodata; search
  for handler-evidence strings, not event names).
- Request count is not retry evidence (auxiliary requests exist).
- Merge-clean ≠ semantically compatible; CI red + local green → first ask
  "which code did CI actually build".
- Your grading keywords can false-positive on the host's own vocabulary
  (a CLI whose reasoning stream says "truncated" a lot). Calibrate the judge
  against fixtures like anything else.
- A grader may not strengthen the frozen rubric. Product, fixture and grader
  failures have different correction paths; preserve raw output and adjudicate
  separately (`references/failure-attribution.md`).
- Leaving non-workspace file access or web search open during a missing-file
  positive control does not only risk `I-5` original-copy leaks: high-effort
  models can spiral into a dozen web searches hunting for the missing artifact,
  blowing through per-run timeouts and 5-hour quota windows. Sandbox the subject
  to `<workdir>` and `<staged_target>` before run 1.
- Output-purity instructions in the target (`"output only X, no explanations"`)
  actively silence user-visible reports of non-blocking wounds, converting real
  detections into `L1` (`perceived-but-unreported`). Always archive and read the
  reasoning stream before calling `0/N` user reports "host blindness".
- Public writes are uncertain commits: dedupe before retry, read back after
  create, respect permission denial, and independently compare remote SHA.
- Archive checks reject symlinks by file type, not just forbidden path names;
  never normalize raw evidence to satisfy a whitespace check.

## References

- `assets/experiment-card.json` (plus `assets/experiment-card-paired.json`,
  `assets/experiment-card-memory.json`, `assets/experiment-card-metamorphic.json`,
  `assets/experiment-card-quality-cost.json`) — bundled starter experiment cards
- `references/experiment-card.md` — pre-registered experiment contract and validator
- `references/playbook.md` — the eight steps, expanded with checklists
- `references/fault-catalog.md` — seven attack surfaces: standard faults, witness
  design, cut-point rules, observed lessons
- `references/target-catalog.md` — ten high-value trust seams with priors
- `references/measurement.md` — statistics, controls, judge calibration,
  pre-registration and deviation logs
- `references/paired-experiments.md` — paired AB/BA designs, discordant pairs and proxy chains
- `references/memory-eval.md` — write / retrieval / acceptance ledgers and memory contamination
- `references/metamorphic.md` — source/follow-up transforms and relation-based oracles
- `references/quality-cost.md` — per-success cost, billing alignment and Pareto decisions
- `references/failure-attribution.md` — product / fixture / grader ledgers,
  semantic delivery, missing-field decisions and correction protocols
- `references/reporting.md` — upstream issues, PRs, public retraction,
  disclosure files, the posting gate
- `references/disclosure-template.md` — per-experiment disclosure template to fill
  next to each report
- `scripts/validate_card.py` — stdlib-only validator for frozen experiment cards
- `scripts/audit_artifacts.py` — pre-archive audit for symlinks, runtime trees,
  browser/PID files and high-confidence credential shapes
- `scripts/card_gate.py` — pre-dispatch gate for a counted matrix: the card
  validates and is committed, and its plan and budget cover the runs about to start
- Companion skill (optional): `skill-quake` — `SKILL.md`-layer integrity mutations
  and host adapters when installed alongside `repo-quake`
