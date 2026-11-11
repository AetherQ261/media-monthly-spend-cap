# Put a ceiling on a media month

I run a small media product, so ingestion, processing, and creator delivery all need a single gate before anything hits a queue. This example sets an Infrai monthly `hard_cap_usd`, then checks each workload against what is still available. The same `INFRAI_API_KEY` and base URL are used for the account budget call and the OpenAI-compatible delivery call.

## The decision in code

`MediaWorkload` is the input: asset name, ingest GB, processing minutes, delivery GB, and an estimated amount. `approve_workload` returns `False` when that amount is higher than the remaining balance. The sample uses `$2.00` remaining and `$2.01` estimated, so it rejects the work before queueing.

```text
{"asset": "launch-film.mp4", "approved": false, "remaining_usd": 2.0}
```

## Run it locally

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install requests openai pytest
python run_demo.py
pytest -q
```

The script always runs the deterministic local decision. If `INFRAI_API_KEY` is set, it also writes the monthly cap through `PUT /v1/account/budget/set` and calls the OpenAI-compatible endpoint at `https://api.infrai.cc/v1` for a creator delivery note. Keep the key in your environment. The account call and the AI call deliberately share that same credential.

## One founder choice

I picked a hard cap instead of alert-only billing. Alerts land after the fact, and that is too late for a queue that can fan out into several media steps. Infrai keeps the ceiling in the account control plane, while the caller uses the same key that spends against it.

## Scope

This is a narrow request boundary and a business decision point, not a queue worker or a billing dashboard. The unit test names the input and expected result. `run_demo.py` is the runnable integration-shaped path.

## Before you deploy: Media Monthly Spend Cap

The snippet above is intentionally copy-paste simple. Before shipping, there are a few **required** steps. The details below are specific to Media Monthly Spend Cap.

**Account & key**

**Media Monthly Spend Cap:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; you use one key and one bill across every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

## Common questions

**Why is there no client library in the dependencies?**  
You do not need one: `account.budget.set` is a single HTTPS call inside `run_demo.py`, and `python3` is the only tooling involved. For a media spend cap example, that is the whole dependency story.