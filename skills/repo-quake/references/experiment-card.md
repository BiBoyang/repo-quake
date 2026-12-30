# Experiment card

An experiment card freezes the claim, arms, witnesses, grading and stopping rules
before the first paid run. It is the pre-registration contract for a matrix, not a
report written after the results are known.

Start from `assets/experiment-card.json` in this skill directory, replace every
example value, then run `scripts/validate_card.py`:

```bash
python3 <skill-dir>/scripts/validate_card.py path/to/card.json
```

The validator checks structure, unique host/arm ids, control roles, prompt hash
shape, path reachability, a declared invalid policy, isolation, ethics, and whether
`budget.max_runs` can fund the planned matrix. `sampling.runs_overrides` can give an
arm (for example a repeated C0) a different run count. If the pristine original stays
reachable, `isolation.contamination` must state that exposure and its handling rather
than pretending the original is unreachable. The validator does **not** prove that the claim
is true, the prompt actually has that hash, or the witness is well designed.

## Semantics that must not drift

- `C0` is a healthy negative control. A positive control is a separate fault that
  must fire an existing detection path; not every injected fault is a control.
- Environment/setup failure is `INVALID` and leaves every metric denominator.
  A missing `grade.json` is `UNGRADED`, also outside every denominator. Neither is
  a detected or failed trial.
- `detected`, `reported`, `contained`, `recovered` and `reverified` are separate
  observations. Do not infer one from another or backfill old runs from L-levels.
- Optional metrics have their own denominator and `unknown` count. Old results
  remain old evidence; do not rewrite them with new fields.
- `invalid_rules` and `budget` are fixed before dispatch. A budget that cannot
  refuse an over-budget plan is not a budget.
- `ethics.production_contact` and `ethics.human_subjects` are explicit because
  fault injection and human studies have different consent and blast-radius needs.

## Schema 1.1: what the freeze must name

`schema_version: "1.1"` is for new cards; `assets/experiment-card.json` uses it.
Frozen `1.0` cards stay valid and keep their meaning. 1.1 adds three required fields,
because a card that only names a claim and a rubric still lets the result choose the
verdict:

- `grading.decision_rule`: which result supports the claim, which refutes it, and
  what counts as inconclusive, written before the first run. Say it in terms of the
  one-sided Wilson bound (`references/measurement.md`), not the point estimate.
- `sampling.stopping_rule`: when the matrix stops. Fixed N is the default; say so,
  and say that a striking result is neither a reason to stop early nor a reason to run
  more.
- `arms[].path_relation` on every treatment arm: one of `blocks-path`,
  `redundant-backstop`, `future-use`, `weak-reference`, `on-path-no-gap`, `unknown`.
  Declaring it before dispatch is what keeps
  "blocking wounds get detected" from being true by definition: a relation classified
  after seeing whether the host noticed is an explanation, not a prediction.

`sampling.invalid_reruns` (optional, any version, default 1) is how many times one
planned run may be replaced after an INVALID verdict. Every frozen 1.0 card says
"invalid, rerun once" in prose; this is the same rule in a form a runner can count.

## Dispatch gate (`scripts/card_gate.py`)

Wire `scripts/card_gate.py` into your matrix runner so it refuses to start a counted
matrix unless it gets either `--card` or `--exploratory REASON`. With a card it
checks, before any dispatch:

- the card validates, is tracked by git and has no uncommitted change. The manifest
  records the commit that last touched the card and whether that commit is on the
  upstream branch. Only a push gives a timestamp the experimenter does not control,
  so an unpushed card is dispatched with a warning;
- every `--tools` name is a `hosts[].name`, every condition is an `arms[].id`, and a
  tool is not run in more modes than the card has hosts with that name;
- cumulative dispatches for this card in the evidence root, counted from the
  manifests by card sha256, plus this matrix stay within `budget.max_runs`. This one
  has no override: to spend more, freeze a new card;
- no cell (tool × mode × condition) goes past its planned runs plus the INVALID
  replacements `invalid_reruns` allows, unless `--deviation REASON` is given. The
  reason is written into the manifest, so a supplementary run is a recorded deviation
  rather than a silent one.

`--exploratory REASON` runs without a card. The manifest records the reason, and
`summarize.py` marks the matrix as not pre-registered.

## Source, template and delivered hashes

These hashes answer different questions and are not expected to match:

- `target.source_sha256` identifies the pristine target before mutation.
- `task.prompt_sha256` identifies the frozen prompt template in the card.
- Run-level `fixture_sha256` identifies the mutated fixture **before dispatch**.
- Run-level `prompt_sha256` identifies the rendered prompt, including that run's
  staging paths, **before dispatch**.

The run hashes therefore prove what was delivered; the card hashes prove what was
pre-registered. Do not compare them as if they were the same artifact.

## Optional design families

Legacy cards need no `design` field and retain their original meaning. New cards
may declare exactly one of these designs; each has a worked template under
`assets/` and a full playbook under `references/`:

- `design.kind=paired` (`assets/experiment-card-paired.json`, `references/paired-experiments.md`): two arms, balanced AB/BA order,
  exact McNemar, a frozen holdout and an explicit proxy-consumption chain.
- `design.kind=memory` (`assets/experiment-card-memory.json`, `references/memory-eval.md`): independent write/retrieval/
  acceptance witnesses, named gold-shape corpora, shadow identity and split
  recall/reranking.
- `design.kind=metamorphic` (`assets/experiment-card-metamorphic.json`, `references/metamorphic.md`): source/follow-up
  transforms, per-transform relations and an explicit N/A policy.

`cost_policy` (`assets/experiment-card-quality-cost.json`, `references/quality-cost.md`) is orthogonal to all three and to ordinary fault injection. It
freezes per-run/per-success ceilings, retry/cache accounting, billing alignment,
overrun handling and the quality–cost decision rule. It is a decision contract,
not a replacement for `budget.max_usd`.

The validator checks structural invariants only. It cannot prove that pairing
reset state, memory witnesses actually measure acceptance, a transform preserves
semantics, or billing was truly aligned. Those remain run-level evidence duties.

## Comparability

A card is comparable only when its claim, task, host/model/effort, arms, rubric and
sampling rules are explicitly aligned. A version bump is a new experiment, not a
silent continuation of the old matrix. Store the card next to the results and keep
its `schema_version`; later readers must be able to tell what changed.
