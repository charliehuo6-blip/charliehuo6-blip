# Charlie Huo

I build and evaluate tools for reliable model execution, local inference, and software testing. My work connects working implementations to reproducible experiments: what changed, what failed, and what the evidence supports.

## Seven projects, with results

| Project | Question | Recorded outcome and evidence |
| --- | --- | --- |
| [agent-recovery-lab](https://github.com/charliehuo6-blip/agent-recovery-lab) | What happens when a tool commits a write but the worker crashes before recording success? | In a real local Gitea application, reconciliation completed **15/15 sequential episodes with zero extra comments**, versus 6/15 with retry. Marker lookup alone still duplicated writes in all three synchronized races. [Application results](https://github.com/charliehuo6-blip/agent-recovery-lab/blob/main/reports/gitea-results.md) |
| [llm-tool-use-evaluation](https://github.com/charliehuo6-blip/llm-tool-use-evaluation) | Did a completed GRPO run actually update the model? | Diagnosed zero-update runs and verified recovery: **224 adapter tensors changed per run** across four reward conditions. Includes a CPU telemetry inspector and **960 held-out evaluation episodes**; reliable reward-design gains remain unestablished. [Case study](https://github.com/charliehuo6-blip/llm-tool-use-evaluation/blob/main/research/diagnostic-case-study.md) |
| [local-inference-scheduler](https://github.com/charliehuo6-blip/local-inference-scheduler) | How should one GPU trade off short-request latency and long-request waiting? | **36 real GPU runs, 369 requests.** In the mixed trace, budget ordering reduced median run-level mean short-request time to first token from **41.85 s to 16.93 s**. Other traces expose fairness and misleading-budget costs. [Measured tradeoffs](https://github.com/charliehuo6-blip/local-inference-scheduler/blob/main/reports/results.md) |
| [small-model-tool-reliability](https://github.com/charliehuo6-blip/small-model-tool-reliability) | Does valid JSON imply the right tool decision? | On 96 synthetic test tasks, LoRA scored **65/96**, versus **32/96** for the constrained base model. It correctly rejected only **4/32** rejection cases. Includes a trained adapter, paired regressions, and a separate schema-prompt control. [Results](https://github.com/charliehuo6-blip/small-model-tool-reliability/blob/main/reports/results.md) |
| [change-aware-testing](https://github.com/charliehuo6-blip/change-aware-testing) | When can pytest select fewer tests, and when should it fall back? | **8 historical repairs, 12 workloads, 144 executions** on humanize and more-itertools. All compared strategies retained the full-run failure nodes in this sample; selection overhead and full-scope fallbacks limit speed gains. [Comparison](https://github.com/charliehuo6-blip/change-aware-testing/blob/main/reports/results.md) |
| [test-order-debugger](https://github.com/charliehuo6-blip/test-order-debugger) | Which preceding tests make a passing test fail? | Reduced supplied **22-, 10-, and 40-test orders to pairs** across four known cases from FastAPI, prettyconf, and PyGraph. **36 comparison workflows** with fresh-process confirmation; the existing baseline was faster. [Results and controls](https://github.com/charliehuo6-blip/test-order-debugger/blob/main/reports/results.md) |
| [bls-ai-forecast-revisions](https://github.com/charliehuo6-blip/bls-ai-forecast-revisions) | How do occupational projections and their revisions relate to AI use? | Research paper and replication materials following **641 occupations through five BLS releases**, with clustered inference, permutation tests, and rank/tie sensitivity analyses. The supplied inputs support replication, but the full raw-data preparation pipeline is not included. [Paper](https://github.com/charliehuo6-blip/bls-ai-forecast-revisions/blob/main/paper.pdf) |

## Where to start

- **Systems and failure recovery:** agent-recovery-lab — actual HTTP writes, process crashes, database verification, and concurrency boundaries.
- **Model training and evaluation:** llm-tool-use-evaluation — trace a missing learning signal through rewards, gradients, parameter changes, and held-out behavior.
- **Inference engineering:** local-inference-scheduler — a bounded HTTP queue, real generation, deadlines, cancellation, and measured scheduling tradeoffs.

The engineering experiments run locally on a laptop; model experiments use a 6 GB RTX 3060 Laptop GPU. Reports retain failures and limitations alongside successes. These are bounded studies and prototypes, with no claim of production deployment or general benchmark superiority.

[Browse all repositories](https://github.com/charliehuo6-blip?tab=repositories)
