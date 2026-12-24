# hey, I'm Miguel 👋

I build LLM agents, search and backend services, mostly in Python and Go. I just graduated from Monash University Malaysia, and lately I've been contributing to Ray (6 PRs merged so far).

**Right now I'm looking for AI or backend engineering roles.** Easiest way to reach me is [LinkedIn](https://www.linkedin.com/in/miguel-andre-varilla-383992279/).

## Where I've worked

**[Cashku](https://cashku.my)**, software engineering intern (Malaysian fintech), Nov 2025 – Feb 2026

- Built a Go pipeline that pulls factsheets for 621 funds from 34 fund houses (worker pool, retries with backoff, SHA-256 dedup)
- Ran it on AWS (Fargate, Lambda, S3, Postgres), with Claude on Bedrock pulling structured data out of the PDFs
- Wrote NAV collectors for about 2 million price records, and cleaned out outliers and duplicate share classes

**[EDOTCO](https://www.edotcogroup.com)**, rollout intern (telecom towers), Nov 2024 – Feb 2025

- Tracked down impossible structural values in the tower loading database to two input mistakes: dimensions in mm instead of m, and rooftop heights measured from the ground instead of the structure's base
- Wrote an Office Script to stop copying data between tracking workbooks by hand

## Things I've built

**[Shopwise](https://github.com/miggle711/shopwise)**: a shopping agent that can search, manage a cart, check out and remember what you like. LangGraph, FastAPI, Elasticsearch, Redis, Postgres, Gemini.
I picked the search design by measuring nDCG instead of guessing, fixed memory extraction so stated preferences actually get saved (0/5 → 5/5), and got the first request after a cold start down from 30 s to 5 s. 290+ tests.

**[pycodekg](https://github.com/miggle711/pycodekg)**: turns a Python repo into a knowledge graph (calls, inheritance, imports, tests), then uses whatever a patch changed to decide which code an LLM gets to see when it writes unit tests.
This was our final-year research project (team of four, got an HD), and it won Best FYP Paper for the Faculty of Information Technology (Software Engineering) at Monash, supervised by Prof. Aldeida Aleti. Across 7 open-weight LLMs on TestGenEval, the prompts were 42% to 48% smaller, and where both approaches passed, target function coverage was 5.7 to 16.6 points higher, at the cost of 5.3 to 21.9 points lower pass@1. On our fork of Meta's [TestGenEval](https://github.com/miggle711/testgeneval), I added mutation scoring scoped to the changed function and built the pipeline that runs generation and evaluation on Monash's M3 GPU cluster (vLLM, Apptainer, Slurm).

**transXenergy UAP**: a user access and platform-integration portal, built with a team of 8 for our software engineering capstone. Spring Boot, Angular, Postgres, with pluggable JDBC/Mongo connectors and an approval workflow with a full audit trail.
Main backend contributor (400+ commits): built the role-rank authorization system and set up CI-gated deploys to DigitalOcean App Platform.

**[Axon](https://github.com/miggle711/Axon)**: agent orchestration in Go. You define an agent as a JSON workflow of tool calls, LLM calls, branches, sub-agents and LLM-supervised loops. The engine schedules each step onto a Redis-backed queue I wrote from scratch (ack/nack, capped retries), and workers run independent steps in parallel.

**[toolcall-grpo](https://github.com/miggle711/toolcall-grpo)**: does GRPO beat SFT for teaching a 1.5B model to call functions? Nope, SFT won. Confidence intervals across 3 seeds.

**[high-throughput-payments](https://github.com/miggle711/high-throughput-payments)**: payments as Go microservices over Kafka, Postgres and Stripe, with a transactional outbox, idempotent consumers and saga-style compensation.

## Open source

Merged into [Ray](https://github.com/ray-project/ray):

- [#66950](https://github.com/ray-project/ray/pull/66950) **Train**: add `checkpoint_frequency` to `RayTrainReportCallback`
- [#67813](https://github.com/ray-project/ray/pull/67813) **Train**: use `reinit="finish_previous"` for wandb
- [#67844](https://github.com/ray-project/ray/pull/67844) **Serve**: copy the ASGI lifespan state into each request scope
- [#68006](https://github.com/ray-project/ray/pull/68006) **Docs**: use the global batch size in the TensorFlow Train examples
- [#68195](https://github.com/ray-project/ray/pull/68195) **Serve**: hold `initial_replicas` as the floor only while `target_capacity` is below 100
- [#69065](https://github.com/ray-project/ray/pull/69065) **Data**: read audio files on DataSource V2, with the sample type inferred from the files and a new `dtype=` argument

In review: Ray Tune [#68345](https://github.com/ray-project/ray/pull/68345), vLLM-Omni [#9925](https://github.com/vllm-project/vllm-omni/pull/9925) and [#10615](https://github.com/vllm-project/vllm-omni/pull/10615).
[All my Ray PRs →](https://github.com/ray-project/ray/pulls?q=author%3Amiggle711)

## Stuff I use

Python, Go, LangGraph, FastAPI, PyTorch, Ray, Elasticsearch, Redis, Postgres, Kafka, Docker, AWS, GCP Cloud Run
