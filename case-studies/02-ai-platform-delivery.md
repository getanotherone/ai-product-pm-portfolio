# Delivering an AI Document-Classification Platform on a 4-Person Team

*A case study in delivery PM work for an AI product: what I owned as the only PM on a small team, what the team shipped, and what I learned about running AI delivery without a dedicated QA or ML lead.*

---

## TL;DR

I was the only Product/Delivery Manager on a 4-person team building an AI document-classification platform for a B2B SaaS vendor. The team had pivoted from a previous product line and the new direction had a working prototype but no delivery rhythm, no roadmap, and no formal release process.

My job was to turn this into a system we could ship to clients with confidence. Architecture and ML decisions were owned by the tech lead. I owned scope, delivery framework, release cadence, documentation, and stakeholder alignment.

**What the team shipped (numbers from auto-generated wiki documentation):**

- 200K+ semantic chunks indexed across 34K+ source documents
- 4+ document formats supported (PDF, HTML, XLSX, DOCX) with 14K+ OCR pages
- 148K+ table blocks preserved through chunking (table-integrity protection)
- 98.9% pass rate on the team's quality-gate eval
- 100% Hit@k on the team's internal retrieval eval (20-question golden set)
- 10 roadmap stages + 4 new initiatives shipped in the first 3 months
- 5 industrial-domain catalog sources crawled through the ingest pipeline

**Team:** 4 people. I was the only PM/PO. No dedicated QA, no dedicated ML engineer.

---

## 1. Context

The company had pivoted from a previous product line. The new direction had:

- A working prototype, but no roadmap or backlog
- No formal release rhythm
- No CI/CD or automated test coverage
- One tech lead, one engineer, one part-time data person, and me

My job: turn this into something we could ship to clients with confidence and predictable cadence.

I want to be honest about scope up front. **Architecture and ML decisions were the tech lead's. I learned the AI vocabulary on the job — RAG, evals, chunking, vector stores — but I was not the person designing the system. I was the person making sure we shipped it.**

---

## 2. What I owned

### Delivery framework

The team had a prototype and a few half-written tickets when I joined the AI track. I built the delivery layer from scratch:

- **Roadmap and backlog** in Jira with explicit release stages
- **Jira workflow** with clear states, transitions, and a definition of done
- **CI/CD pipeline** introduced for the first time on this codebase
- **~90 automated tests** added across the pipeline in a team with no dedicated QA

The CI/CD part wasn't "I configured GitHub Actions" — it was making the case that we needed a release gate at all, getting the tech lead's buy-in on the threshold, and protecting the team's time to actually do the work.

### Documentation as infrastructure

I made the choice to put documentation in a wiki with auto-generated metrics. Run artifacts from each ingest job pushed numbers directly into the wiki pages (chunk counts, OCR pages, quality-gate pass rate, etc.) — so the wiki was always live, never stale.

This removed the failure mode where someone had to remember to update the status doc after every run. Stakeholders could refresh a page and see the truth. I owned the structure (16 pages, hierarchical), the publishing pipeline rhythm, and the editorial calls on what got documented and what didn't.

### Roadmap delivery

The team shipped 10 roadmap stages + 4 new initiatives in the first 3 months. Concretely what that meant week to week:

- Translating the tech lead's architectural plans into release stages with explicit acceptance criteria
- Coordinating across the ingest pipeline (my main scope) and the classification team (a sibling team consuming the output)
- Running the standup, release planning, and retro cadence
- Surfacing blockers and making sure they didn't sit

### Stakeholder reporting

Monthly status updates to the founder/CEO, in plain language, with the wiki metrics as the source of truth. Risks called out early with a proposed remediation, not just a flag.

---

## 3. What I did not own

Being explicit because this matters:

- **RAG architecture** (embedding model choice, vector store choice, retrieval pipeline) — the tech lead's call
- **Chunking strategy design** (the hierarchical chunker, table-integrity rules) — the tech lead's call. I learned about it during reviews.
- **Eval framework design** (multi-criteria rubric, golden set construction) — the tech lead's design. I made sure it shipped on time and got integrated into CI.
- **LLM routing logic** (cascade, primary/secondary) — the tech lead's call.
- **Any code in the production system** — engineers wrote it. I read enough to follow conversations.

When the tech lead and engineers made architecture calls, I was in the room and learning, sometimes asking questions, occasionally pushing back on scope creep. But I was not the technical decision-maker.

---

## 4. Results

What landed (numbers from the auto-generated wiki):

- **200K+ chunks indexed** across 34K+ source documents
- **5 industrial-domain catalog sources** brought into the ingest pipeline, including handling sites with anti-scraping protections and rate-limit signals
- **A 10-endpoint REST microservice** for the ingest layer, with API-key auth, Docker deployment, and async task registry — coordinated with the classification team so they could consume the data programmatically
- **HITL (Human-in-the-Loop) approval flow** for sensitive classification decisions
- **Quality-gate pass rate 98.9%** on the team's eval framework at steady state
- **100% Hit@k** on the internal retrieval eval (20-question golden set)
- **16 wiki pages** documenting architecture, operations, and metrics — auto-published from run artifacts

These outcomes are real and defensible. They're outcomes of the team, with my contribution being the delivery-framework layer that made the team's work shippable.

---

## 5. Lessons

**What I'd do differently as PM:**

1. **Insist on a vibe-check eval in week 1, even if it's rough.** The tech lead built the formal eval rubric in month 2. We could have caught a couple of regressions earlier with even a one-page "do these 5 retrievals look right" checklist in week 1. The lesson: any eval is better than no eval, and the PM is the right person to push for one when engineering is heads-down on the system itself.

2. **Better stakeholder calibration on AI metrics.** The 100% Hit@k number on a 20-question golden set is real, but stakeholders heard "100% accuracy" — which is not what it means. I should have done more work to land what the metric measured and what it didn't.

3. **Wiki auto-metrics earlier.** The wiki-as-source-of-truth pattern was the highest-leverage thing I did. I introduced it in month 2-3. Should have been week 2.

**What I learned that I didn't know on day one:**

- What RAG, evals, golden sets, embeddings, chunking, and vector stores actually are — at the conceptual level
- How an AI delivery cycle differs from a classical SaaS delivery cycle (the answer: more time on quality gates, less time on feature scope debates)
- How AI-assisted development changes what a 4-person team can ship (specifically when the eng team uses Claude/Codex in the loop on their own code, not just the product code)

I'm not a hands-on AI engineer. I am a delivery PM who learned to operate inside an AI team without pretending I knew more than I did. That's the real claim of this case study.

---

*Anonymization note: The product, company, client list, and proprietary domain are not named. Numbers cited come from auto-generated documentation snapshots and are defensible without exposing the underlying product.*
