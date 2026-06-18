# Louis Liu — Applied AI Engineering Portfolio

Applied AI engineer building **production** LLM and agent systems — RAG pipelines, multi-agent workflows, and multimodal automation — tested and iterated against real business operations, not sandboxed demos.

A founder-operator background (10+ years running my own retail/e-commerce business) means I bring product judgment on *what* to build, a sharp instinct for when a system is actually useful versus merely impressive, and a bias toward shipping.

---

## Case studies

These describe systems I designed, built, and ran in production against a live business. The production repositories are private (they contain credentials and customer data), so each write-up focuses on architecture, key engineering decisions, and measured results — and I'm glad to walk through the code live.

### 🛎️ [Zakka Concierge — Bilingual RAG Customer-Service Agent](./case-study-zakka-concierge.md)
A retrieval-augmented support agent over a live retail catalogue, where I treated **evaluation as the core engineering problem**: replaced an unreliable LLM-as-judge (30–53% run-to-run variance) with deterministic, code-based gates — reaching **0% fabrication, 100% grounding, and 84.6% tool accuracy** on a reproducible golden dataset.
*Python · FastAPI · LangGraph · Postgres/pgvector · OpenAI · Shopify API · Docker*

### 🏷️ [Shopify AI Product Listing Agent](./case-study-shopify-agent.md)
A full-stack, agentic multimodal pipeline: raw product photo or URL in → fully-structured, published Shopify listing out. Cut product onboarding from **~15 minutes to under 30 seconds per SKU**, with strict JSON-schema validation before any live store mutation.
*Python · FastAPI · TypeScript · React · GPT-4o Vision · gpt-image-1 · Shopify Admin GraphQL*

---

## Contact

**Changxiong (Louis) Liu** — Sydney, NSW
📧 louisliu837@gmail.com · 🔗 [LinkedIn](https://www.linkedin.com/in/liu-changxiong-aa823919b) · 💻 [github.com/louisunec](https://github.com/louisunec)
