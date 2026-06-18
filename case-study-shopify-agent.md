# Shopify AI Product Listing Agent

> An agentic, multimodal pipeline that turns a raw product photo or URL into a fully-structured, published Shopify listing — cutting onboarding from **~15 minutes of manual entry to under 30 seconds per SKU.**

**Role:** Sole engineer — full-stack (React front end → FastAPI back end → LLM integration → Shopify deploy)
**Context:** Built for my own retail business (Zakka House), against real product data and a live storefront
**Stack:** Python · FastAPI · TypeScript · React · GPT-4o Vision · gpt-image-1 · Shopify Admin GraphQL API

---

## The problem

Listing a new product manually meant ~15 minutes per SKU of re-typing titles, descriptions, attributes, taxonomy, and metafields — error-prone, mind-numbing, and a real bottleneck on how fast the store could move. I was personally paying that cost, which made it an obvious target to automate.

## What it does

Raw product photo or URL in → a fully-structured, published Shopify listing out. End to end, no manual data entry.

## Architecture

- **Vision extraction with hard guarantees.** GPT-4o Vision extracts **18+ typed fields** from a product image, with **strict JSON-schema validation** on the output. Schema validation is what makes a generative step *safe to deploy commercially* — the pipeline rejects malformed output instead of pushing garbage to a live store.
- **Two-stage generative imaging.** GPT-4o handles scene direction; **gpt-image-1** does reference-based editing — producing on-brand lifestyle photography rather than raw product shots.
- **End-to-end Shopify Admin GraphQL integration**, owned start to finish:
  - dual-mode **OAuth**
  - staged image uploads
  - `productSet` mutation
  - taxonomy auto-resolution
  - Google Shopping metafields
  - inventory placement
  - multi-channel publishing
- **Clean back-end design.** A FastAPI service with **6 modular routers** and **async I/O throughout**.
- **Full-stack ownership.** React / TypeScript front end on the FastAPI back end — I built and owned every layer, from UI to LLM calls to the deploy.

## Result

- **~15 min → under 30 sec per SKU** for product onboarding
- Structured, schema-validated output safe to publish directly to a live storefront
- A repeatable pipeline that removed a recurring operational cost from the business

## Why it matters

This is a prototype-to-production story in miniature: take a vague, manual, ambiguous task ("get products listed well, fast") and ship a reliable, full-stack product that real customers' purchases depended on. The judgment of *what* to build and *where* the reliability has to be hard (schema validation before a live mutation) matters as much as the model calls.

## What I'd do next

- Confidence scoring per extracted field with human-in-the-loop review only below a threshold
- Batch mode for bulk catalogue migration
- Eval gates on listing quality (title/description/taxonomy correctness) before publish

---

### Note on code visibility
This pipeline writes to a live commercial storefront, so the production repository is private (it holds OAuth credentials and business data). This write-up describes the architecture and results; I'm glad to demo it live or share a sanitized reference module on request.
