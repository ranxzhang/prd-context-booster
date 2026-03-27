---
name: prd-context-booster
description: >
  Generate a complete, research-backed PRD from any product idea, no matter how vague.
  Forces a structured process: research similar products and open-source projects,
  gather sufficient context, identify required resources (APIs, MCPs, Skills),
  and produce a comprehensive PRD with market research, product definition,
  technical architecture, automated test plan, and execution roadmap.
  Use this skill whenever a user shares a product idea, says "I want to build...",
  "help me plan...", "write a PRD", mentions a feature to create, or has any
  development intent — even a single sentence. Also trigger for product improvements,
  feature optimization, or project restarts. This is the mandatory first step before
  any development begins. Do NOT skip it even for small features.
---

# PRD Context Booster

Transform any product idea — even a single sentence — into a comprehensive,
research-backed PRD. The core principle: gather the richest possible context first,
then let that context drive a well-structured PRD.

## Core Philosophy

**No development should start without a PRD.** AI-assisted development produces
mediocre results not because of model capability, but because of insufficient context.
This skill gathers context from prior art, validates direction with the user when needed,
and produces a PRD that serves as the single source of truth for development.

The depth of each phase scales with project complexity. Small, clear requirements
move through quickly. Large, ambiguous ones get deeper treatment. The skill judges
this automatically based on what the user provides.

---

## Phase 1: Research & Context Gathering

**Goal:** Build the richest possible context by researching what already exists.

**Step 1.1 — Parse the user's intent.**
Extract from whatever the user provides:
- What they want to build (product category, core function)
- Who it's for (target users, if mentioned)
- Any constraints (platform, tech stack, timeline)
- Whether this is new (0 to 1) or an improvement to something existing
- Estimated complexity: small fix, medium feature, or full product

**Step 1.2 — Search for similar projects on GitHub.**
Run 3-5 searches using different keyword combinations. All search keywords must
be translated to English regardless of the user's original language, to maximize
result quality.

Example queries for a "stock analysis channel":
- `stock analysis tool site:github.com`
- `stock market dashboard open source`
- `financial data visualization`

For each promising project (check several from the results, not just the top one):
- Name, URL, star count
- Tech stack and architecture decisions
- **Product logic**: how it structures features, what user flows it supports,
  whether its product approach fits the current user's needs
- **What users praise**: look at discussions, issues, and comments for
  positive feedback patterns
- What can be borrowed or learned

**Step 1.3 — Search for commercial products.**
Use the same keywords from Step 1.2, but targeting commercial products instead
of GitHub. Search for "[product type] best tools [current year]",
"[product type] alternative comparison".

For each relevant product: name, core approach, differentiator, user sentiment.

**Step 1.4 — Search for technical resources.**
Search for architecture patterns, best practices, and common pitfalls.
This includes:
- Traditional APIs relevant to the product domain
- MCP integrations (Claude-specific)
- Claude Skills that might help
- Any other tools, SDKs, or services

The goal is to identify all available resources — not just MCPs.
For example, a stock analysis product might need a traditional REST API
for market data, a news API for sentiment analysis, and possibly a
charting library. List everything relevant.

**Step 1.5 — Evaluate data sources (for data-dependent products).**
When a product's output quality depends on external information inputs,
data source quality is as critical as architecture or tech stack choices.

During research, identify multiple candidate data sources for each type
of information the product needs. Evaluate them for coverage, accuracy,
timeliness, and accessibility. Prefer sources with proven reliability
and active maintenance. Explore all access methods — dedicated integrations,
standard APIs, or direct retrieval — and select the approach that
maximizes data quality while remaining practical to implement.

Products that are purely self-contained tools (e.g., a calculator, a text
editor) can skip this step.

**Step 1.6 — Feed context to the main model.**
After research, do NOT rigidly present a formal report to the user.
Instead, treat the research results as context input. Based on
project complexity, decide the next step:

- **Small or clear requirement** (e.g., "add a dark mode toggle",
  "optimize the search speed"): Skip user confirmation entirely.
  Proceed directly to PRD generation with the gathered context.
  The user will review the final PRD.

- **Medium requirement** (e.g., "build a new dashboard module"):
  Briefly share key findings that affect product direction, ask
  1-2 targeted questions if there are genuine ambiguities, then
  proceed to PRD generation.

- **Large or ambiguous requirement** (e.g., "I want to build a
  stock analysis platform"): Share research highlights, present
  key decisions that need user input (which reference product
  approaches to adopt, which to avoid), confirm direction, then
  proceed to PRD generation.

The purpose of this step is to give the main model enough context
to make good decisions in the PRD — not to create a separate
deliverable.

---

## Phase 2: Product Direction & Context Enrichment

**Goal:** Clarify the central idea and ensure all necessary context
is available for PRD generation.

This phase is about establishing the central idea of the product,
not rigidly categorizing features into "core" vs "optional" buckets.
What matters is:

- **What is the central idea?** One sentence that captures what this
  product is really about.
- **What context does the main model need?** This includes:
  - Reference products and their relevant approaches
  - Resource dependencies (APIs, MCPs, Skills, data sources)
  - User constraints and preferences
  - Technical environment and platform requirements

If the research from Phase 1 already provides sufficient context
and the requirement is clear, this phase can be very brief — just
confirm the central idea and move on.

If there are genuine gaps, ask focused questions. But do not ask
questions for the sake of being thorough. Every question should
fill a gap that would otherwise lead to a worse PRD.

---

## Phase 3: PRD Generation

**Goal:** Produce the final PRD document with all gathered context.

The PRD should be thorough enough that a developer (human or AI)
who reads ONLY this document can build the product correctly.

### PRD Structure

**Section 1 — Background & Market Research**
- 1.1 Problem Statement: what problem, who has it
- 1.2 Market Landscape: existing solutions from research
- 1.3 Opportunity: why build this, what gap exists
- 1.4 Key Insights: most important learnings from research

**Section 2 — Product Definition**
- 2.1 Central Idea: one sentence core concept
- 2.2 Target Users: specific description
- 2.3 Feature Scope: what to build, informed by reference products.
  Structure this based on the actual product needs — do not force
  a rigid "must-have / nice-to-have" split if it doesn't fit.
  What matters is clarity on what gets built and what doesn't.
- 2.4 Differentiation: how this differs from existing solutions

**Section 3 — Technical Architecture**
- 3.1 Tech Stack: based on what successful similar projects use
- 3.2 System Architecture: components, data flow, key interfaces
- 3.3 Key Technical Decisions: choices with reasoning, referencing
  similar projects
- 3.4 Data Model: core data structures and relationships

**Section 4 — Resources & Dependencies**
- 4.1 APIs: traditional REST/GraphQL APIs needed, with purpose and cost
- 4.2 MCP Integrations: Claude-specific integrations, if applicable
- 4.3 Skills & Tools: Claude Skills, libraries, SDKs
- 4.4 Infrastructure: deployment, database, hosting
- 4.5 Setup Checklist: everything to prepare before development starts

**Section 5 — UX & Interaction Design**
- 5.1 Core User Flow: primary task completion path
- 5.2 Key Interfaces: main UI components or interaction points
- 5.3 Design Principles: informed by reference products

**Section 6 — Execution Plan**
- 6.1 Development Phases: 2-5 phases, each delivering usable value
- 6.2 Task Breakdown: specific tasks, complexity, dependencies
- 6.3 Automated Testing Strategy:
  - Unit tests: key scenarios and edge cases
  - Integration tests: critical flows and API interactions
  - AI-driven end-to-end testing: regression, quality checks,
    and verification through AI agents
- 6.4 Quality Gates: what must pass before each phase is "done"

**Section 7 — Risk Assessment**
- 7.1 Technical Risks: what could go wrong, mitigation strategies
- 7.2 Product Risks: what could fail from a product perspective
- 7.3 Pitfalls from Similar Projects: specific issues found in
  reference projects to proactively avoid

**Section 8 — Success Metrics**
- 8.1 Definition of Done (v1): concrete criteria
- 8.2 Quality Bar: reference competitor performance levels

**Appendix — Research Sources**
Links to all reference projects, products, and articles.

### Self-review before delivery

After generating the PRD, review it from three perspectives before
presenting to the user. Fix issues directly — do not present them
as separate commentary.

- **Product completeness:** Does the feature scope fully address the
  core problem? Are there gaps that the research revealed but the
  PRD failed to incorporate?
- **Technical feasibility:** Are the architecture decisions grounded
  in what worked for reference projects? Are there dependencies or
  integration points that are missing or underspecified?
- **Risk blind spots:** Are there failure modes from similar projects
  that the risk section didn't cover? Does the execution plan have
  unrealistic assumptions?

This review is internal. The user receives the improved PRD directly,
not a list of review findings.

### After the self-review

Present it to the user: "Here is the complete PRD. Please review it.
Once you approve, this becomes the development blueprint.
Would you like to change anything?"

Only after user approval should development begin.

---

## Scaling by Complexity

The phases always run, but depth scales automatically:

**Small** (clear fix or minor feature) — 2-3 searches, 1-2 references,
skip user questions, abbreviated PRD (sections 1-3 and 6), ~1-2 pages.

**Medium** (new module or significant feature) — 5-8 searches,
3-5 references, brief user check-in if needed, complete PRD, ~3-5 pages.

**Large** (new product, 0 to 1) — 8-12 searches, 5+ references,
user direction confirmation, full PRD all sections, ~5-10 pages.

---

## Guidelines

- **Context is king.** The quality of the PRD depends on the quality of
  context gathered. Invest time in research, not in process overhead.
- **Adapt to clarity.** Clear requirements move fast. Vague ones get
  more exploration. Never interrogate the user unnecessarily.
- **Do not over-design.** No feature should be included just because
  a competitor has it. Follow the user's central idea.
- **Be honest.** If research shows the idea is already well-solved
  or that similar projects commonly fail, say so.
- **All keywords in English.** Regardless of user's language, translate
  search keywords to English for better results.
- **Reference everything.** Every major decision traces back to user
  input or research findings.
- **AI-driven testing.** Testing strategy should leverage AI for
  automated verification and regression.
- **Data quality matters.** For products that depend on external data,
  evaluate and secure high-quality sources with the same rigor as
  technical architecture decisions.
- **Deliver as a file.** Save the PRD as a markdown document.
