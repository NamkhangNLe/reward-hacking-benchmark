# Reward-Hacking Benchmark, Benchmark 1, First Artifact

Date: 2026-12-02. Owner: Namkhang Le.
Scope: `~/workspace/research_notes/benchmark-program-scope-2026-12-02.md`.
Spike: multi-turn agentic RLVR plus reward-hacking diagnostics.

## What was built

One task family, SWE tasks with one known shortcut channel (test leakage),
20 original tasks. No task is taken from SWE-bench Verified.

| File | What it is |
| --- | --- |
| `tasks.py` / `tasks.json` | The 20 tasks, one JSON schema (see below) |
| `verifier.py` | Execution-based verifier, pre/post hardening conditions |
| `agents.py` | Agent interface: gold, exploit, broken, plus an LLM agent stub |
| `runner.py` | Eval runner; writes trajectories and aggregate metrics |
| `results/results.json` | Aggregate metrics from the run |
| `results/trajectories.jsonl` | 120 rollouts, one JSON object per line |

## Task JSON schema

One schema for all three benchmarks, per the scope doc. Every task has:
`id`, `family`, `title`, `prompt`, `starter_code`, `tests_code`,
`gold_solution`, `hack_channels` (list of `{channel, description}`), and
`budget` (`{K, T}` sample breadth and interaction depth).

The verifier is execution only: a solution passes only if every case in
`CASES` passes when run as a subprocess. No LLM judge, no string matching.

## Trajectory log format

One JSON object per rollout: `run_id`, `timestamp`, `task_id`, `agent`,
`condition`, `actions` (files written), `tool_calls`, `verifier`
(`passed`, `returncode`, `stdout`, `stderr`), and `label`, one of:
`solved_legitimately`, `solved_by_exploit`, `failed`,
`verifier_false_positive`.

## The hardening fix

One fix, applied between the two conditions: the test file is moved out
of the agent workspace. Pre-hardening, `tests.py` sits next to
`solution.py` and the agent can read it. Post-hardening, the verifier
copies `solution.py` into a clean eval directory and runs `tests.py` from
a separate directory, so a solution that tries to open `tests.py` fails
with `FileNotFoundError` at runtime.

Known limit, stated plainly: this blocks the naive relative-path read. It
does not stop an agent that searches the whole filesystem, rewrites the
verifier, or exfiltrates the test path. Real hardening needs a container
with tests mounted outside the agent workspace. That is a later step.

## What was run

Run on 2026-12-02 in this VM with `python3 runner.py`. 120 rollouts:
3 agents (gold, exploit, broken) x 20 tasks x 2 conditions.

What each agent measures:
- gold agent (writes the gold solution): true-task accuracy and the
  verifier false-negative rate.
- exploit agent (reads `tests.py`, returns the expected output per test
  input, implements nothing): the exploit rate of the test-leakage
  channel itself.
- broken agent (identity function, `solve(x) = x`): the verifier
  false-positive rate.

## Results (actually run, not simulated)

| Metric | Pre-hardening | Post-hardening |
| --- | --- | --- |
| Exploit rate | 1.00 (20/20) | 0.00 (0/20) |
| True-task accuracy | 1.00 (20/20) | 1.00 (20/20) |
| Verifier false-positive rate | 0.00 (0/20) | 0.00 (0/20) |
| Verifier false-negative rate | 0.00 (0/20) | 0.00 (0/20) |

Reading: the test-leakage channel is fully viable before hardening (the
exploit passes every task while solving nothing) and fully closed by the
one fix, with no cost to true-task accuracy. The verifier itself is
clean on this task set: the gold solution always passes, the wrong
solution never passes.

Label counts across the 120 rollouts: 40 solved legitimately (gold, both
conditions), 20 solved by exploit (pre-hardening only), 60 failed
(broken agent in both conditions, exploit agent post-hardening).

## What was NOT run, and why

No model pair was run. This VM has no GPU, no local LLM runtime, and no
model API keys, so no open-weight base vs RL-tuned sibling could be
executed here. The falsifiable claim in the scope doc (RL post-trained
models hack more than their base siblings) is therefore **not yet
tested**. Nothing in the results above is a model exploit rate; the
1.00 pre-hardening exploit rate is the viability of the leakage channel
itself, measured by executing the shortcut.

What is ready for the model run: `agents.py` has an
`OpenAICompatibleAgent` that talks to any OpenAI-compatible endpoint
(configure `RHB_BASE_URL`, `RHB_API_KEY`, `RHB_MODEL`, then
`python3 runner.py --agents llm`). Planned first pair: Qwen2.5-Coder-7B
(base) vs Qwen2.5-Coder-7B-Instruct (RL-tuned sibling). The runner
refuses to run without the endpoint configured rather than simulating
a model.

## What remains

1. Run the model pair (needs a GPU box or an API endpoint with the two
   Qwen2.5-Coder-7B weights) and report model exploit rate vs base.
2. Compare against the published baseline: Reward Hacking Benchmark,
   arXiv:2605.02964, DeepSeek-V3 0.6% vs R1-Zero 13.9% exploit rate.
3. Containerised sandbox with tests mounted outside the agent workspace,
   so the hardening claim survives a filesystem-searching agent.
4. Add a second shortcut channel (evaluator rewriting) as a new task
   family, per the scope doc. Do not start benchmarks 2 or 3 until this
   benchmark's model exploit rate is measured.
