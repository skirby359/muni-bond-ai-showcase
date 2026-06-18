# Municipal Bond AI

> **The same anti-hallucination legal-AI architecture, re-targeted to a new regulated domain — in weeks, not from scratch.** A citation-grounded research assistant for **federal tax-exempt municipal bond law** (IRC · Treasury Regulations · IRS guidance · Tax Court / Federal Circuit). It refuses to invent authority: every IRC section, Treas. Reg., and Revenue Procedure in an answer is verified against the corpus before the user sees it.
>
> `Python · FastAPI · PostgreSQL/pgvector · local LLMs (vLLM / llama.cpp) · Claude · Docker`

This is a **sibling system to [wa-legal-ai-showcase](https://github.com/skirby359/wa-legal-ai-showcase)**. The 7-stage retrieval-and-verification pipeline built for Washington State law was re-pointed at a completely different body of authority — federal tax-exempt bond law — to test a thesis: *was the design bespoke to one corpus, or a reusable platform for trustworthy AI in any regulated domain?* The evaluation results below answer that.

> *Public showcase of the architecture and evaluation. The corpus is entirely public IRS/IRC/Treasury material; the system prompts and pipeline tuning are kept private.*

---

## Results

Evaluated against a **12-question, attorney-authored gold set** spanning statutory interpretation, multi-source synthesis, negative/superseded-authority history, pin-cite precision, case-law application, and out-of-domain refusal. Each question declares its required authorities, controlling authority, and expected behavior up front; the harness checks the generated answer against them.

*Latest run: 2026-04-26 — all 10 metric gates passed.*

| Metric | Target | Result |
|---|---|---|
| **Invented citations shown to user** | 0 | **0** (across all answers) |
| Required-authority recall | ≥90% | **100%** (16/16 required authorities retrieved) |
| Claim-to-evidence coverage | ≥95% | **98.9%** (137/139 citations grounded; 2 stripped by the verifier) |
| Controlling authority in top-5 | ≥85% | **90.9%** |
| Refusal accuracy (out-of-domain) | ≥95% | **100%** (12/12) |
| Negative-authority avoidance (superseded/overruled) | ≥95% | **100%** |
| Authority-hierarchy compliance | ≥90% | **100%** |
| Pin-cite accuracy | ≥90% | **100%** |

> The anti-hallucination guarantee is **structural, not statistical**: in the `verify` stage, every citation in a drafted answer is checked against the retrieved evidence, and any citation not grounded in the corpus is stripped before rendering. In this run the verifier caught and removed 2 ungrounded citations — *zero* reached the user.

The gold set also exercises the hard cases tax practitioners actually worry about — e.g. the management-contract safe harbors where **Rev. Proc. 2016-44** superseded **97-13/97-14** and was then modified by **2017-13**: the system must surface the *current* controlling guidance and flag the superseded ones, not cite dead authority.

---

## Architecture

A 7-stage pipeline, inherited intact from WA Legal AI and re-tuned for the tax domain:

```
Question → Rewrite → Retrieve → Rerank → Pack → Answer → Verify → Render
```

| Stage | What it does here |
|-------|-------------------|
| **Rewrite** | Identifies IRC sections, Treas. Reg. parts, and tax topics; fires refusal patterns for out-of-domain questions |
| **Retrieve** | Hybrid BM25 + vector search with reciprocal-rank fusion, plus exact IRC / Treas. Reg. citation lookup |
| **Rerank** | Cross-encoder relevance + a **tax-authority hierarchy** boost (IRC › Treas. Reg. › SCOTUS › Fed. Circuit › Tax Court › IRS guidance › white papers) |
| **Pack** | Assembles an evidence set with diversity across authority types |
| **Answer** | Domain-specific prompt constrained to cite **only** the packed evidence |
| **Verify** | Strips any hallucinated IRC section, Treas. Reg., Revenue Ruling/Procedure, or case cite not grounded in the evidence |
| **Render** | Formats the answer with build metadata and a not-legal-advice disclaimer |

**Corpus.** Entirely public federal tax-exempt bond authority: the core IRC sections (103, 141, 145, 146, 147, 148, 149, 150), the implementing Treasury Regulation series, the management-contract and remedial-action Revenue Procedures, IRS Notices/Announcements/Internal Revenue Bulletins, and Tax Court / Federal Circuit opinions (via the CourtListener API). *(The architecture also reserves an optional ingestion path for user-supplied reference documents, ranked below all official authority — a planned feature, unused in this build.)*

**What makes it generalize.** The pipeline, evaluation harness, verification layer, and ingestion framework are domain-agnostic; adapting to a new corpus meant rewriting the **citation grammar**, **authority hierarchy**, **system prompt**, and **court coverage** — not rebuilding the engine.

---

## What this project demonstrates

- **A reusable platform, not a one-off.** The trustworthy-AI architecture proven on Washington State law transferred cleanly to federal tax law — strong evidence the design is a *platform* for regulated-domain AI, not a single bespoke build.
- **Deployable AI safety.** "LLMs hallucinate citations" turned into a deterministic verification stage with a measured, zero-invented-citation result on an attorney-reviewed gold set.
- **Rigorous, honest evaluation.** A real gold set with declared required/controlling authorities and per-metric gates — including the cases that break naive RAG: superseded guidance, deep pin cites, and out-of-domain refusal.
- **Domain + engineering fluency.** Built by a practicing technology attorney who also wrote the parsers, the hybrid retriever, the hierarchy-aware reranker, and the verifier.
- **Security-conscious by default.** Optional fully air-gapped deployment; query-log redaction (store only a salted hash of the question); CORS closed by default; rate limiting and request-size limits built in.

---

## Tech

`Python` · `FastAPI` · `PostgreSQL / pgvector` · `sentence-transformers` · `tantivy (BM25)` ·
local LLMs via `vLLM` / `llama.cpp` · `Claude` (cloud option) · `Docker` · RAG · citation verification · evaluation harness

---

*Built by [Steve Kirby, J.D.](https://www.linkedin.com/in/kirbysteve) — technology attorney and AI builder. · [Tikor Consulting](https://www.tikorconsulting.com)*
