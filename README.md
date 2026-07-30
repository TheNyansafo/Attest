# Attest

**AI compliance & audit-trail platform.** A jurisdiction-agnostic rules engine that
classifies an AI system by risk, derives the obligations that attach, flags gaps
against the system's declared controls, and records every assessment in a
**tamper-evident audit trail**.

> Venture 1 of the CGI AI Growth plan (RegTech). Target buyers: mid-size to
> enterprise teams deploying AI internally who must satisfy the EU AI Act
> (enforcement began 2026) and emerging U.S. state AI laws. Sells into the same
> IT/compliance/legal relationship CGI already holds.

## The core design decision

The business plan's #1 risk for this venture is *"regulatory timelines shift —
mitigate by building a flexible rules engine rather than hard-coding one
jurisdiction."* That mitigation **is the architecture**: regimes are **data**
(`Ruleset` + `Rule` with a small condition DSL), never Python. Adding a law is a
new ruleset module; the engine never changes. Ships with **EU AI Act** and
**Colorado AI Act** rulesets to prove the point across two very different regimes.

## Status

| Piece | State |
|---|---|
| Jurisdiction-agnostic rules engine (data-driven condition DSL) | Built |
| EU AI Act ruleset (Art. 5 prohibited, Annex III high-risk, Art. 50 transparency) | Built |
| Colorado AI Act ruleset (SB 24-205 consequential decisions + duties) | Built |
| AI system inventory | Built |
| Risk classification + obligation derivation + gap analysis | Built |
| Tamper-evident audit trail (SHA-256 hash chain, tamper detection) | Built |
| Algorithmic Impact Statement report (Markdown) | Built |
| Operator CLI + FastAPI HTTP API | Built |

**14 tests passing** — including a test that silently rewrites a past audit row and
confirms the chain verification catches it. Fully keyless / zero-dependency core.

## Layout

```
src/attest/
  models.py            AISystem, Rule, Ruleset, Assessment, Finding, risk tiers
  rules.py             the condition DSL + ruleset evaluation
  rulesets/            eu_ai_act, colorado_ai_act (data), + registry
  store.py             inventory + assessments + hash-chained audit_log (SQLite)
  audit.py             hash-chain primitives (tamper-evidence)
  assess.py            run system × ruleset → risk + obligations + gaps
  report.py            algorithmic impact statement (Markdown)
  api.py / cli.py      HTTP + operator surfaces
samples/               example AI system (hiring screener)
tests/                 14 tests
```

## Quickstart

```bash
pip install -e ".[dev]"
pytest

python -m attest jurisdictions
python -m attest register --file samples/hiring_screener.json
python -m attest assess  --system sys_hiring_screener --jurisdiction eu_ai_act
python -m attest report  --system sys_hiring_screener --jurisdiction colorado_ai_act
python -m attest audit-verify
```

HTTP API: `uvicorn attest.api:app` (needs the `api` extra). Same single-service +
SQLite shape as Tollgate, so the same Docker/Render deploy path applies.

## Next steps

1. **More rulesets** — EU per-Annex refinement, more U.S. states (as data files),
   NIST AI RMF mapping. Each is a module, no engine change.
2. **Evidence attachments** — let a "met" control link to the document/test that
   proves it, and hash those into the audit trail too.
3. **Continuous monitoring** — re-assess on system attribute changes and alert on
   new gaps when a system or a ruleset changes (priced per system monitored, matching
   the plan's $50–150K ACV model).
4. **SME advisor partnership** — pair rulesets with a legal reviewer per regime, per
   the plan's domain-expertise mitigation, before selling into regulated buyers.
5. **Signed exports** — cryptographically signed impact statements for auditors.

---

_Source code is private. This repository is a public write-up of what the project does, how it's built, and the decisions behind it — not the implementation._
