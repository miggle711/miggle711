# Hi, I'm Miguel

I'm a software engineer focused on AI and backend systems, and I recently graduated from Monash University Malaysia. I mostly build LLM agents, search systems and backend services in Python and Go. I also contribute to Ray, with 4 merged PRs so far.

**I'm currently looking for AI or backend engineering roles.** The best way to reach me is [LinkedIn](https://www.linkedin.com/in/miguel-andre-varilla-383992279/).

## Experience

**Software Engineering Intern, [Cashku](https://cashku.my)** (Malaysian fintech) · Nov 2025 – Feb 2026

- Built a Go pipeline that collects factsheets for 621 funds from 34 fund houses (worker pool, retries with backoff, SHA-256 dedup)
- Deployed it on AWS (Fargate, Lambda, S3, Postgres), with Claude on Bedrock extracting structured data from the PDFs
- Wrote NAV collectors covering about 2 million price records, and cleaned out outliers and duplicate share classes

**Rollout Intern, [EDOTCO](https://www.edotcogroup.com)** (telecom tower infrastructure) · Nov 2024 – Feb 2025

- Audited the tower loading database and traced impossible structural values to two input errors: dimensions in mm instead of m, and rooftop heights measured from the ground instead of the structure's base
- Wrote an Office Script to automate copying data between tracking workbooks

## Open source

Merged into [Ray](https://github.com/ray-project/ray):

- [#66950](https://github.com/ray-project/ray/pull/66950) **Train**: add `checkpoint_frequency` to `RayTrainReportCallback`
- [#67813](https://github.com/ray-project/ray/pull/67813) **Train**: use `reinit="finish_previous"` for wandb
- [#67844](https://github.com/ray-project/ray/pull/67844) **Serve**: copy the ASGI lifespan state into each request scope
- [#68006](https://github.com/ray-project/ray/pull/68006) **Docs**: use the global batch size in the TensorFlow Train examples

In review: Ray Serve [#68195](https://github.com/ray-project/ray/pull/68195), Ray Tune [#68345](https://github.com/ray-project/ray/pull/68345), vLLM-Omni [#9925](https://github.com/vllm-project/vllm-omni/pull/9925).
[All my Ray PRs →](https://github.com/ray-project/ray/pulls?q=author%3Amiggle711)

## Projects

**[Shopwise](https://github.com/miggle711/shopwise)**: an ecommerce shopping agent (LangGraph, FastAPI, Elasticsearch, Redis, Postgres, Gemini) with search, cart, checkout and long-term customer memory.
Measured retrieval quality (nDCG) to choose the search design, fixed memory extraction so stated preferences are saved (0/5 → 5/5), and cut the first request after a cold start from 30 s to 5 s. 290+ tests.

**[pycodekg](https://github.com/miggle711/pycodekg)**: builds a knowledge graph of a Python repository (calls, inheritance, imports, tests) and uses the code a patch changes to pick the context an LLM sees when it writes unit tests.
Final-year research project with three teammates, graded High Distinction. In our fork of Meta's [TestGenEval](https://github.com/miggle711/testgeneval), I added mutation scoring scoped to the changed function and built the pipeline that runs generation and evaluation on Monash's M3 GPU cluster (vLLM, Apptainer, Slurm).

**[Axon](https://github.com/miggle711/Axon)**: a distributed agent orchestration framework in Go. Agents are JSON-defined workflows of tool calls, LLM calls, branches, sub-agents and LLM-supervised loops. An engine schedules each step onto a Redis-backed queue I built from scratch (ack/nack, capped retries), and workers run independent steps in parallel.

**[toolcall-grpo](https://github.com/miggle711/toolcall-grpo)**: GRPO vs SFT for function calling on a 1.5B model. SFT won, reported with confidence intervals across 3 seeds.

**[high-throughput-payments](https://github.com/miggle711/high-throughput-payments)**: Go microservices over Kafka with Postgres and Stripe, using a transactional outbox, idempotent consumers and saga-style compensation.

## Stack

Python · Go · LangGraph · FastAPI · PyTorch · Ray · Elasticsearch · Redis · Postgres · Kafka · Docker · AWS · GCP Cloud Run
