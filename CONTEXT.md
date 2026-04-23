# CONTEXT.md

The definitive project spec. If the README is for visitors, this is for anyone actually building.

-----

## 🧠 Core Idea

PermitAI is an AI-native system that evaluates building plans against regulatory constraints before formal submission.

It simulates how a city plan checker thinks — identifying likely approval outcomes, violations, and ambiguities — directly from raw design files.

This is not a rules checklist. It is a reasoning system.

-----

## 🎯 Problem

Permitting is slow, opaque, and iterative:

- Architects submit plans
- City reviewers reject them with comments
- Revisions are made
- The cycle repeats — weeks to months

Most delays are preventable: code violations, missing info, misinterpreted zoning.

No existing system:

- Understands plans as submitted
- Interprets local code contextually
- Predicts approval likelihood with reasoning

-----

## 💡 Vision

A pre-submission intelligence layer for the built environment. Given a set of building plans, it should:

- Understand geometry, layout, and intent
- Interpret applicable building + zoning codes
- Identify conflicts, risks, unknowns
- Produce a structured, explainable evaluation

> Behaves like a highly experienced plan checker reviewing a submission before it reaches the city.

-----

## 🧩 Key Principles

1. **No assumed workflow changes.** Users don’t reformat files or learn new tools. System adapts to PDFs.
1. **Maximum automation.** Info is extracted, inferred, or estimated. Manual input is last resort.
1. **Reasoning over rules.** Retrieval + interpretation. Handles ambiguity.
1. **Uncertainty is first-class.** “Unknown” is a valid, important output.
1. **Jurisdiction awareness.** Code depends on location. System adapts dynamically.

-----

## 🔒 MVP Scope (Locked)

**In scope:**

- Jurisdiction: **City of Los Angeles**
- Project type: **Single-family residential** — new construction + major additions
- Code stack: LAMC, LABC, CRC, CALGreen, Title 24 Part 6, BHMO, BMO, RFA, LADBS Information Bulletins, ZA Interpretations
- Input format: **PDF only**

**Explicitly deferred:**

- ADUs
- Multifamily / commercial / tenant improvements
- Beverly Hills (separate municipal code)
- Unincorporated LA County
- DWG/DXF ingestion (future enhancement via `ezdxf`)
- Full geometry reconstruction from drawings
- Structural, MEP, fire sprinkler layout review

**Why this scope:** aligned with available test data (5 permits), aligned with founder’s domain (Palisades/Beverly Hills SFR), and narrow enough to ship a credible demo in 10–12 weeks.

-----

## 🧠 Strategic Constraint (Critical)

**Only 5 permit applications available for MVP.**

This is not enough data to train anything. MVP is therefore a **retrieval + reasoning system**, not a trained model. The 5 permits serve as:

- Evaluation cases (hand-verified)
- Demo material (3 curated flawless scenarios)
- Benchmark for “catches human missed” stats

The MVP exists to win a **data partnership** with developers. Pitch ask: “give us 50 historical projects + rejection letters, we benchmark and check your active pipeline for free.” Once data flows in, the system improves.

-----

## 🔍 Information Required to Execute Permit Checking

### From the plan set

- **Title block:** address, APN, owner, architect, scope, sheet index
- **Floor plans:** room uses, dimensions, wall locations, door/window placement, areas
- **Site plan:** setbacks, lot dimensions, easements, FAR calcs, lot coverage, driveway, grading
- **Elevations:** building height (ridge, plate), stories, window sizes
- **Sections:** floor-to-floor, ceiling heights, roof pitch
- **Structural:** foundation type, framing notes (often not needed for zoning check)
- **Title 24** (energy compliance forms)
- **CALGreen** checklist
- **Survey/topo** if hillside
- **Soils report** reference
- **Existing conditions** (remodels/additions)

### From the parcel / jurisdiction

- Zoning designation (R1, RE40, etc.)
- Overlay districts (Hillside, Coastal, Historic, Specific Plan)
- Height District
- Flood zone (FEMA)
- Fault zones (Alquist-Priolo)
- Hillside classification
- Prior permits on parcel
- Setback requirements
- FAR / RFA limits
- Lot coverage maximum
- Required parking
- Tree preservation status
- Mello Act / coastal (for Palisades-adjacent)

### From code (four-layer stack — see ARCHITECTURE.md)

- **Base (state):** CBC, CRC, CMC, CPC, CEC, Title 24 Part 6
- **Local amendments:** LABC, LAMC, BHMO, BMO, RFA, grading ordinance
- **Interpretive:** LADBS Information Bulletins
- **Precedent:** ZA Interpretations

### Project metadata

- Occupancy group (R-3 typical for SFR)
- Construction type (V-B typical)
- Scope (new, addition, remodel, TI)
- Ministerial vs discretionary

-----

## 🤖 Agent Architecture (Summary)

See ARCHITECTURE.md for full detail.

|Agent                 |Job                                   |Primary tools                           |
|----------------------|--------------------------------------|----------------------------------------|
|**Parcel Resolver**   |Address → parcel facts                |LA GeoHub ArcGIS REST, ZIMAS fallback   |
|**Code Retriever**    |Query → relevant code sections        |Vector DB over four-layer code stack    |
|**Plan Parser**       |PDF → structured plan state           |PyMuPDF (vector), Claude Vision (raster)|
|**Dimension Verifier**|Plan state → numeric checks           |Geometric calculators                   |
|**Code Comparator**   |Plan + code → findings                |Claude (reasoning core)                 |
|**Report Generator**  |Findings → LADBS-style correction list|Templating                              |
|**Orchestrator**      |Coordinates the above                 |Claude (plan-checker persona)           |

-----

## ⚠️ Roadblocks & Mitigations

|# |Roadblock                                     |Mitigation                                                                                                                              |
|--|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
|1 |DWG is proprietary                            |PDF only for MVP                                                                                                                        |
|2 |Raster vs vector PDFs                         |Type-detect via PyMuPDF → Claude Vision fallback for raster                                                                             |
|3 |Dimension extraction unsolved                 |Vector-first + vision fallback + exploit architect’s summary box                                                                        |
|4 |Scale detection                               |Title-block callout + validate against known-dimension element                                                                          |
|5 |Symbol interpretation idiosyncrasy            |Clarifying-question UI gated on “does this flip a finding?”                                                                             |
|6 |Code ambiguity (“adequate”, “reasonable”)     |Deferred; real plan-checker data will train interpretation                                                                              |
|7 |Amendment stacking (CBC + LA + bulletins + ZA)|Vector store tags every chunk with `{jurisdiction, layer, section, effective_date}`; retrieval returns full stack                       |
|8 |ZIMAS has no real API                         |LA GeoHub ArcGIS REST endpoints primary; scrape ZIMAS for gaps; cache aggressively                                                      |
|9 |No public rejection-letter corpus             |Solved by developer data partnerships                                                                                                   |
|10|No feedback loop                              |Deferred                                                                                                                                |
|11|Liability                                     |In-product disclaimer day one; SaaS attorney papers ToS before first paid contract (~$2–5K)                                             |
|12|Architect skepticism                          |Sell to developers (buyers); position to architects as reputation protection (users); every demo includes a “catch humans missed” moment|

-----

## ⚠️ Non-Goals

- Full legal compliance guarantees
- Replacement of licensed professionals
- Perfect parsing of all CAD formats
- Handling every jurisdiction at launch

-----

## 🧱 System Philosophy

PermitAI is **not:** a static validator, form-filler, or rigid pipeline.

PermitAI **is:** an adaptive reasoning system built on large language + multimodal models, grounded in real regulatory data.

-----

## 🚀 Long-Term Direction

- Feedback loop from real permit outcomes
- Accuracy improves with data + corrections
- Multi-jurisdiction expansion
- Integrate into design workflows (not replace them)

-----

## ❗ Open Design Questions

- How far can automated plan parsing go without human input?
- Best internal representation of a “plan” — loose JSON (faster) vs strict schema (more reliable)? **Leaning loose for MVP, tighten post-pitch.**
- How should uncertainty be quantified and displayed?
- How should conflicting code interpretations be handled?
- What level of explanation builds trust without overload?

-----

## 🧭 Guiding Constraint

Every decision moves toward:

> Fully automated, high-confidence pre-permit evaluation with minimal user friction.

-----

## 🧪 Mental Model

Not a linter. Not a checklist. Not a CAD viewer.

> A reasoning engine that understands buildings and regulations well enough to challenge a submission before the city does.
