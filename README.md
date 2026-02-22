# Financial State Extractor — Strukturierte Datenextraktion

An [OpenClaw](https://openclaw.com) skill and [ayaiay.org](https://ayaiay.org) pack for the post-consultation persistence pipeline.

## What it does

Extracts structured financial data from completed advisory conversations and transforms them into a canonical FinancialState JSON. Normalizes currencies, time periods, and categories with confidence scores.

1. **Gespraechsanalyse** — Identifies completed advisory skill and relevant dimensions
2. **Datenextraktion** — Extracts all persistable financial data from conversation
3. **Normalisierung** — Normalizes currencies (CHF default), dates (ISO-8601), categories
4. **JSON-Zusammenbau** — Builds complete FinancialState object with confidence scores

## Part of the Persistence Pipeline

This skill is part of the 6-skill post-consultation persistence pipeline:

1. **post-consultation-auto-persist** — Orchestrator
2. **financial-state-extractor** — Extract structured data from conversation
3. **db-diff-planner** — Compare extract vs DB, create write plan
4. **consistency-validator** — Cross-dimension validation
5. **transactional-db-writer** — Atomic DB write with audit
6. **user-persistence-confirmation** — User-facing summary

## Installation

### As OpenClaw skill

Copy the `skills/SKILL.md` and `references/` directory into your OpenClaw workspace skills folder, or install via the `.skill` package.

### As ayaiay pack

```bash
ayaiay install philippfrenzel/financial-state-extractor@1.0.0
```

## Files

```
financial-state-extractor/
├── ayaiay.yaml              # Pack manifest
├── README.md
├── skills/
│   └── SKILL.md             # Main skill definition
└── references/
    └── extraction-normalization-rules.md
```

## License

MIT
