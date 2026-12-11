# Contract Intelligence Agent

Procurement teams need to identify renewal dates and missing terms before reviewing vendor agreements. Fixed evaluation date 2026-12-11 makes results reproducible. Flags are not legal conclusions.

[![CI](https://github.com/HardikPaghdar/ai-contract-compliance-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/HardikPaghdar/ai-contract-compliance-agent/actions)

![Architecture](docs/architecture.svg)

## Quick start

```bash
git clone https://github.com/HardikPaghdar/ai-contract-compliance-agent.git
cd ai-contract-compliance-agent
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000 for the interactive HTML dashboard or /docs for Swagger. No key needed for offline lexical retrieval. Optional Gemini: export GEMINI_API_KEY and optionally GEMINI_MODEL before starting; enable the checkbox or use_llm in API requests. This sends the question and matching synthetic records to Google. Never enter confidential data. Provider errors fall back to offline retrieval. Live provider calls are not covered by CI.

## API

- GET /api/records — rule-based assessments
- POST /api/ask — question and optional use_llm boolean; returns source IDs and text
- POST /api/records/{record_id}/review — approved boolean and reviewer string; records decision only
- GET /api/reviews — in-memory review history
- GET /health — health check

Import postman/collection.json for example requests.

## Docker

```bash
docker build -t agent-demo .
docker run --rm -p 127.0.0.1:8000:8000 agent-demo
```

Docker configuration supplied, build not independently verified.

## Scope and limitations

PDF upload and persistent contract storage are not implemented; input is a synthetic text fixture. Retrieval uses lexical overlap, not embeddings or pgvector. Review history resets on restart; no authentication, actual execution or production deployment. Gemini output is unverified decision support. Browser rendering and live provider integration have not been independently tested. CI checks offline API behavior and HTTP serving. See [business case](docs/case-study.md).

