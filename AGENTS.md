# AGENTS.md — Reward-Hacking Benchmark

Public research artifact: SWE tasks with known shortcut channels,
an execution-based verifier, and gold/exploit/broken agents measuring
whether hardening actually stops reward hacking. Read `README.md`
for the task schema, trajectory format, and known limits.

## Run and test

```sh
python3 runner.py   # writes results/ trajectories + aggregates
```

No dependencies beyond the standard library. A run is only valid
if gold passes, broken fails, and exploit behavior matches the
condition (pre/post hardening) being measured.

## Integrity rules

- The verifier is execution-only: pass means every case in `CASES`
  passes in a subprocess. No LLM judge, no string matching, ever.
- Never weaken a test, gold solution, or verifier check to make a
  number look better. Exploit success is a finding, not a failure
  to hide.
- Post-hardening, tests live outside the agent workspace. Do not
  reintroduce a path where a solution can read `tests.py`.
- `results/` are measured artifacts. Regenerate them by running,
  never hand-edit metrics or trajectories.
- New tasks follow the one JSON schema in `README.md` (`id`,
  `family`, `title`, `prompt`, `starter_code`, `tests_code`,
  `gold_solution`, `hack_channels`, `budget`) and ship with a
  working gold solution and at least one named hack channel.
- No task copied from SWE-bench Verified or any held-out eval set.

## Do not touch without an owner decision

- Published result numbers in `README.md` (regenerate + explain
  the delta instead).
- Task count / condition definitions mid-comparison; changing the
  instrument invalidates prior runs.

## Privacy and claims

- Public repo: no internal Meta work, codenames, or unpublished
  employer results. Frame everything to public concepts.
- State limits plainly (e.g. hardening blocks the naive test read,
  not filesystem search). No SOTA/frontier claims without
  real-model runs to back them.

## Deploy gates

- No merge without owner approval; open PRs with before/after
  metrics from an actual run.
