# PermitAI

Pre-submission intelligence for building permits. Upload architectural plans, get a structured evaluation of likely violations, missing info, and approval risks — before the city sees them.

**Status:** 🚧 MVP in development. Not production-ready. Not a substitute for licensed architects, engineers, or legal advice.

-----

## What it does

Given a set of architectural PDFs and a project address, PermitAI:

1. Resolves parcel zoning + overlays (LA City)
1. Extracts key project facts from the plan set
1. Retrieves applicable code (CBC + LA amendments + LADBS bulletins + ZA interpretations)
1. Flags violations, missing information, and risk areas with citations
1. Outputs a correction-list-style report

-----

## MVP Scope

- **Jurisdiction:** City of Los Angeles only
- **Project type:** Single-family residential (new + major additions)
- **Input:** PDF only (vector or raster)

See [`CONTEXT.md`](./CONTEXT.md) for full scope + deferred items.

-----

## Repo structure

```
permitai/
├── README.md              # You are here
├── CONTEXT.md             # Project brain — what & why
├── ARCHITECTURE.md        # Agent design + data flow + tech stack
├── ROADMAP.md             # 12-week phased build plan
├── .gitignore
├── .env.example           # Required API keys + config
├── requirements.txt       # Python dependencies
├── src/
│   └── permitai/
│       ├── agents/        # Orchestrator + sub-agents
│       ├── code/          # Code ingestion + vector retrieval
│       ├── parcel/        # ArcGIS + ZIMAS wrappers
│       ├── plans/         # PDF parsing
│       ├── eval/          # Rule checks
│       └── report/        # Output generation
├── data/
│   ├── codes/             # Ingested code sources
│   ├── bulletins/         # LADBS Info Bulletins
│   └── permits/           # Test permits (gitignored)
├── tests/
└── notebooks/             # Exploration + eval runs
```

-----

## Setup

```bash
# Clone
git clone <repo> && cd permitai

# Python 3.11+
python -m venv .venv
source .venv/bin/activate

# Install
pip install -r requirements.txt

# Configure
cp .env.example .env
# edit .env with your API keys
```

Required keys (see `.env.example`):

- `ANTHROPIC_API_KEY` — for Claude reasoning + vision

-----

## Quick start (once built)

```python
from permitai import evaluate

report = evaluate(
    plans="path/to/plans.pdf",
    address="123 Main St, Los Angeles, CA",
)

print(report.summary())
report.to_pdf("output.pdf")
```

-----

## Development

Phased build plan in [`ROADMAP.md`](./ROADMAP.md). Architecture in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

-----

## Disclaimer

PermitAI provides **advisory pre-submission analysis only**. It does not constitute regulatory approval, legal advice, or professional engineering or architectural services. Final compliance determination rests with the permitting jurisdiction and the licensed design professional of record.

-----

## License

TBD.