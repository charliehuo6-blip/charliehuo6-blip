# Charlie Huo

I build and evaluate tools for reliable model execution and software testing. My work focuses on failures that a completed job or successful return value can hide, with implementations, recorded experiments, and checks that make the results inspectable.

## Agent Recovery Lab — process failures and application state

[agent-recovery-lab](https://github.com/charliehuo6-blip/agent-recovery-lab) tests what remains after a worker stops during a tool call: database rows, saved files, and remote writes.

The latest work reproduces three snapshot problems in **linkding** and proposes small fixes with regression tests:

| Reproduced problem | Proposed fix | Upstream PR |
| --- | --- | --- |
| A worker stops after marking an asset complete but before updating the bookmark pointer | Commit both database changes together | [#1571](https://github.com/sissbruecker/linkding/pull/1571) |
| Assets created in the same second share a filename and overwrite content | Give each asset a distinct filename | [#1572](https://github.com/sissbruecker/linkding/pull/1572) |
| A retry accepts an old temporary capture or leaves the new capture unused | Remove old temporary output before capture and check the exit code | [#1573](https://github.com/sissbruecker/linkding/pull/1573) |

The latest local comparison uses **real SingleFile and Chrome captures, PostgreSQL application data, and a SQLite Huey queue on Windows**. Nine scenarios, two repetitions, and two source variants produce **36 boundary observations**. Recorded outcomes distinguish clean restarts, unused capture files, false successes, and correctly reported failures. Original batches and an incomplete harness observation are retained with the focused rerun.

**As of December 1, 2026, all three PRs are open and unmerged. Independent live reproduction is pending.** These controlled fault cases do not estimate production failure rates or establish distributed exactly-once execution.

[Case study and evidence](https://github.com/charliehuo6-blip/agent-recovery-lab/blob/main/reports/linkding-boundaries.md) · [Short reproduction without Chrome or PostgreSQL](https://github.com/charliehuo6-blip/agent-recovery-lab/blob/main/verification/linkding-v1/README.md) · [Current milestone](https://github.com/charliehuo6-blip/agent-recovery-lab/blob/main/MILESTONE.md)

The project also studies cancellation, ambiguous retries, and concurrent writes with LangGraph, Gitea, and Huey. [Study index](https://github.com/charliehuo6-blip/agent-recovery-lab/blob/main/STUDIES.md)

## GRPO diagnostics — did training actually change the model?

[llm-tool-use-evaluation](https://github.com/charliehuo6-blip/llm-tool-use-evaluation) follows a completed GRPO job that left its adapter unchanged, then traces recovery through rewards, advantages, token masks, gradients, parameter changes, and held-out behavior.

The recorded Qwen2.5-1.5B / LoRA / TRL experiments ran on a **6 GB RTX 3060 Laptop GPU**:

| Recorded observation | Original G=2 runs | G=8, temperature 1.0 runs |
| --- | ---: | ---: |
| Groups with different sampled rewards | 0/80 | 32/80 |
| Nonzero-gradient steps | 0/80 | 80/80 |
| Changed adapter tensors per run | 0 | 224 |

Each column covers four reward conditions with 20 steps per condition. Nonzero gradients can include KL contributions; parameter changes alone do not establish better decisions. These training comparisons do not isolate sampling size from the evolving policy. The **960 held-out evaluation episodes** remain a small, single-seed pilot and do not establish a reliable reward-design advantage.

The CPU-only **GRPO Doctor** inspects recorded group telemetry, preserves missing measurements as unknown, and distinguishes external self-reported telemetry from this repository's replay audits. Auditing stored evidence does not independently regenerate model outputs.

[Diagnostic case study](https://github.com/charliehuo6-blip/llm-tool-use-evaluation/blob/main/research/diagnostic-case-study.md) · [GRPO Doctor and telemetry format](https://github.com/charliehuo6-blip/llm-tool-use-evaluation/blob/main/research/grpo-doctor.md) · [Fixed-policy sampling follow-up](https://github.com/charliehuo6-blip/llm-tool-use-evaluation/blob/main/reports/diagnostic-case-study/sampling-results.md)

## Other projects

| Project | Question | Recorded outcome and evidence |
| --- | --- | --- |
| [local-inference-scheduler](https://github.com/charliehuo6-blip/local-inference-scheduler) | How should one GPU trade off short-request latency and long-request waiting? | **36 real GPU runs, 369 requests.** In the mixed trace, budget ordering reduced median run-level mean short-request time to first token from **41.85 s to 16.93 s**. Other traces expose fairness and misleading-budget costs. [Measured tradeoffs](https://github.com/charliehuo6-blip/local-inference-scheduler/blob/main/reports/results.md) |
| [small-model-tool-reliability](https://github.com/charliehuo6-blip/small-model-tool-reliability) | Does valid JSON imply the right tool decision? | On 96 synthetic test tasks, LoRA scored **65/96**, versus **32/96** for the constrained base model. It correctly rejected only **4/32** rejection cases. Includes a trained adapter, paired regressions, and a separate schema-prompt control. [Results](https://github.com/charliehuo6-blip/small-model-tool-reliability/blob/main/reports/results.md) |
| [change-aware-testing](https://github.com/charliehuo6-blip/change-aware-testing) | When can pytest select fewer tests, and when should it fall back? | **8 historical repairs, 12 workloads, 144 executions** on humanize and more-itertools. All compared strategies retained the full-run failure nodes in this sample; selection overhead and full-scope fallbacks limit speed gains. [Comparison](https://github.com/charliehuo6-blip/change-aware-testing/blob/main/reports/results.md) |
| [test-order-debugger](https://github.com/charliehuo6-blip/test-order-debugger) | Which preceding tests make a passing test fail? | Reduced supplied **22-, 10-, and 40-test orders to pairs** across four known cases from FastAPI, prettyconf, and PyGraph. **36 comparison workflows** with fresh-process confirmation; the existing baseline was faster. [Results and controls](https://github.com/charliehuo6-blip/test-order-debugger/blob/main/reports/results.md) |
| [bls-ai-forecast-revisions](https://github.com/charliehuo6-blip/bls-ai-forecast-revisions) | How do occupational projections and their revisions relate to AI use? | Research paper and replication materials following **641 occupations through five BLS releases**, with clustered inference, permutation tests, and rank/tie sensitivity analyses. The supplied inputs support replication, but the full raw-data preparation pipeline is not included. [Paper](https://github.com/charliehuo6-blip/bls-ai-forecast-revisions/blob/main/paper.pdf) |

The engineering experiments run locally on a laptop. Reports retain failures and limitations alongside successes. These are bounded studies and prototypes; they do not establish production readiness or general benchmark superiority.

[Browse all repositories](https://github.com/charliehuo6-blip?tab=repositories)
