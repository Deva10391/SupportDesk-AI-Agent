# SupportDesk AI Agent
*(was: SupportDesk Agentic RAG)*

## What it does
Answers a customer's question. It looks in the FAQ docs or the order database, or hands the question to a human when it is not sure.

## Result (50 test questions, local model)
- 94% sent to the right place
- 75% of answerable questions solved with no human
- 9 of 50 answers blocked because the sources did not support them
- 10.3 s average reply

## How it works
Question → hide personal data → pick a route (FAQ / order / human) → fetch → write an answer from the fetched text only → check the answer is supported (score 0–1, below 0.7 is blocked) → send answer or make a ticket.

## Built with
Python, LangGraph, FastAPI, Qdrant, PostgreSQL, Ollama, Docker

## Run
```bash
cp .env.example .env                         # set LLM_MODEL from `ollama list`, GUARD_THRESHOLD=0.7
mkdir data
docker compose up -d db qdrant
pip install -r requirements.txt
PYTHONPATH=. python scripts/seed.py
PYTHONPATH=. python scripts/eval.py          # prints the table
docker compose up --build api
curl -XPOST localhost:8000/query -H 'content-type: application/json' -d '{"query":"Where is order ORD-1005?"}'
PYTHONPATH=. pytest -q                       # PII masking tests (also run in CI)
```

## Limits
- 3 of 50 questions went to the wrong route.
- Speed is from a local CPU model; a hosted model would be faster.
- All data is fake.
