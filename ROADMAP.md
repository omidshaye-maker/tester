# ROADMAP.md

12-week build plan to a demo-ready MVP, sized for pitching real estate developers for data partnerships.

-----

## Phase 0 — Scope lock (Week 1)

- [ ] Confirm LA City SFR only
- [ ] Write deferred-items list publicly in `CONTEXT.md`
- [ ] Acquire 5 permit applications (with corresponding plan check correction letters if possible)
- [ ] Set up GitHub repo, CI skeleton, `.env` handling

**Exit criteria:** scope is locked and visible; 5 permits are in `data/permits/` (gitignored).

-----

## Phase 1 — Code ingestion (Weeks 1–2)

- [ ] Ingest LAMC Chapter 1 (zoning)
- [ ] Ingest LABC (CBC + LA amendments)
- [ ] Ingest CRC
- [ ] Ingest BHMO + BMO + RFA ordinances
- [ ] Ingest 20–30 priority LADBS Information Bulletins
- [ ] Ingest relevant ZA Interpretations
- [ ] Chunk semantically by section (not by token count)
- [ ] Tag every chunk `{jurisdiction, layer, section, effective_date, code_type}`
- [ ] Embed into vector store (Chroma)
- [ ] Build 50-question retrieval eval set with known answers
- [ ] Tune retrieval to >90% on eval set

**Exit criteria:** ask a zoning or building code question, get correct sections across all four layers.

-----

## Phase 2 — Parcel layer (Weeks 2–3)

- [ ] Map LA GeoHub ArcGIS REST endpoints → fields needed
- [ ] Build `ParcelResolver.resolve(address)`
- [ ] ZIMAS scrape fallback for missing fields
- [ ] Cache layer (diskcache)
- [ ] Verify against all 5 test parcels (manually check against ZIMAS UI)

**Exit criteria:** address in → full parcel context out, <2s cached, <10s cold.

-----

## Phase 3 — Plan ingestion v1 (Weeks 3–5)

- [ ] PDF type detection (vector vs raster per page)
- [ ] Sheet classifier (Claude Vision)
- [ ] Title block extractor
- [ ] **Summary box extractor** (highest-value: architect’s own numbers)
- [ ] Site plan extractor (setbacks, coverage)
- [ ] Elevation height extractor
- [ ] Scale detection via title-block callout + validation against known element
- [ ] Plan state JSON emitter (loose schema)
- [ ] Run on all 5 test permits; hand-verify output

**Exit criteria:** each of 5 test permits produces a plan state with >80% of key fields correctly extracted.

-----

## Phase 4 — Evaluation engine (Weeks 5–7)

- [ ] Define initial 30 code checks (see `docs/code_checks.md`)
- [ ] Implement per-check retrieval → verification → finding emission
- [ ] Explicit “cannot determine” path for missing data
- [ ] Orchestrator loop (Claude plan-checker persona)
- [ ] Clarifying-question gate (“does answering flip a finding?”)
- [ ] Internal eval: run against 5 permits, manually score each finding

**Exit criteria:** each of 5 test permits produces a findings list; agreement with human verification >75%.

-----

## Phase 5 — Output and UI (Weeks 7–9)

- [ ] Streamlit upload interface
- [ ] Sheet thumbnails + classification display
- [ ] Findings list with severity color coding
- [ ] Clickable citations → show code section
- [ ] Click findings → highlight region on plan
- [ ] Export LADBS-format correction list PDF
- [ ] Disclaimer on every screen + every export

**Exit criteria:** end-to-end demo runs on any of the 5 permits without developer intervention.

-----

## Phase 6 — Hardening + demo curation (Weeks 9–10)

- [ ] Run all 5 permits through full pipeline
- [ ] Hand-verify every finding
- [ ] Measure agreement rate against real LADBS correction letters
- [ ] Identify “caught what humans missed” moments — this is the pitch gold
- [ ] Curate 3 flawless demo scenarios
- [ ] Record 3-minute demo videos of each

**Exit criteria:** at least one verifiable “caught what LADBS missed” finding; 3 demo scenarios rehearsed.

-----

## Phase 7 — Pitch assets (Weeks 10–12)

- [ ] Live demo works on any LA SFR address (this requires real robustness — expect to break and fix)
- [ ] One-pager deck
- [ ] Data partnership pitch: “give us 50 past projects + rejection letters; we benchmark + check active pipeline free”
- [ ] Terms + disclaimer reviewed by SaaS attorney (~$2–5K, do not skip)
- [ ] Developer outreach list (target: 10 LA-area SFR developers)

**Exit criteria:** first pitch meeting booked.

-----

## Post-MVP (once data flows)

- Feedback loop from real outcomes
- Tighten plan state schema (Pydantic + validators)
- Expand to ADUs → multifamily
- Add Beverly Hills, Santa Monica, LA County unincorporated
- DXF ingestion via `ezdxf`
- Proper evals, versioned prompts, regression tests
