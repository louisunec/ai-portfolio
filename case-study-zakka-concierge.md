# Zakka Concierge — Bilingual RAG Customer-Service Agent

> A production retrieval-augmented customer-service agent running over a live retail catalogue, where I treated **evaluation and reliability as the core engineering problem** rather than an afterthought.

**Role:** Sole engineer — architecture, build, eval, deploy
**Context:** Built for my own retail business (Zakka House), against a real catalogue and live customer traffic
**Stack:** Python · FastAPI · LangGraph · PostgreSQL / pgvector · OpenAI · Shopify Admin API · Docker · GitHub Actions

---

## The problem

An off-the-shelf LLM chatbot over a product catalogue *looks* great in a demo and fails in production: it confidently fabricates products, prices, and availability that don't exist. For a real store, a hallucinated price or a made-up product isn't a cosmetic bug — it's a broken customer promise.

The goal: a bilingual (English / Chinese) assistant that customers could actually trust, grounded in real catalogue and live inventory data, with reliability I could **measure and prove**, not just hope for.

## Architecture

- **Forced-retrieval grounding.** I built a custom **LangGraph `StateGraph`** with a forced-retrieval intake node: every user turn is grounded in catalogue data *before* generation, so the model can't answer from its own priors. This structurally eliminates fabricated product/price answers instead of trying to prompt them away.
- **Live-inventory tool.** A tool integration over the Shopify **OAuth client-credentials flow** (short-lived tokens with lazy in-memory refresh) so stock answers reflect reality, not a stale snapshot.
- **Multi-turn memory.** Conversation memory for natural follow-ups — which surfaced a genuine architectural tension between *forced-retrieval grounding* and *contextual follow-up resolution* that I had to design around, not paper over.
- **Production delivery.** Shipped as a same-origin, FastAPI-served chat widget with a **pluggable-adapter design** so additional messaging channels can be added without touching core logic.

## The part most people skip: evaluation

The hardest and most valuable engineering was making reliability **measurable**.

- I started with an **LLM-as-judge** eval and found it unusable: **30–53% run-to-run variance** on the same inputs. You can't ship against a ruler that changes length every time you measure.
- I replaced it with **deterministic, code-based gates**: regex-based fabrication checks, tool-selection accuracy, and grounding-rate metrics — reproducible and trustworthy.
- Results on a fixed golden dataset:
  - **0% fabrication**
  - **100% grounding**
  - **84.6% tool-selection accuracy**
- Every **production failure loops back as a regression case**, so the eval set hardens over time and the same bug can't ship twice.

## Why it matters

This is the difference between "exposure to AI/ML" and having shipped an AI feature that holds up under real load. The reliability problem was solved in **code and evaluation**, not in prompt-tweaking — which is exactly the 80% (data engineering + evaluation + LLMOps) that production AI work actually is.

## What I'd do next

- Expand the golden dataset with adversarial multilingual edge cases
- Add latency/cost budgets as first-class eval gates alongside correctness
- A/B the forced-retrieval-vs-follow-up trade-off with real session metrics

---

### Note on code visibility
This system runs (or ran) a real business, so the live repository is private — it contains business logic, customer data, and credentials. This write-up describes the architecture and results; I'm happy to walk through the code live or share a sanitized reference implementation of the eval harness on request.
