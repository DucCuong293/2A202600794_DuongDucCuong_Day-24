# Lab 24 - Production Evaluation and Guardrail Stack

**Student:** Duong Duc Cuong  
**Student ID:** 2A202600794  
**Track:** Track 3  
**Topic:** Production-grade RAG evaluation, LLM-as-judge, and guardrail validation

## Overview

This repository contains the completed Day 24 lab for building a production evaluation and safety layer around a Day 18 RAG pipeline. The implementation evaluates answer quality across a 50-question test set, validates an LLM-as-judge workflow against human labels, and tests a multi-layer guardrail stack against adversarial inputs.

The project is designed around three production concerns:

- **Quality evaluation:** measure RAG answer quality across factual, multi-hop, and adversarial distributions.
- **Evaluation reliability:** compare LLM judge decisions with human labels and measure judge bias.
- **Safety controls:** detect PII, block prompt attacks/off-topic requests, and validate output safety.

## Completed Scope

| Phase | Deliverable | Status |
|---|---|---|
| Phase A | RAGAS-style 50-question evaluation | Completed |
| Phase B | LLM-as-judge, swap-and-average, Cohen kappa, bias report | Completed |
| Phase C | Presidio PII scan, NeMo guardrails, adversarial suite, latency report | Completed |
| Task 13 | CI/CD guardrail blueprint | Completed |
| Analysis | Failure cluster report and judge bias report | Completed |

## Key Results

| Metric | Result |
|---|---:|
| Test set size | 50 questions |
| Factual average score | 0.792 |
| Multi-hop average score | 0.722 |
| Adversarial average score | 0.656 |
| Cohen's kappa | 0.7826 |
| Guardrail adversarial pass rate | 19/20 |
| Total guard latency P95 | 28,886.87 ms |

The adversarial distribution scores lower than factual, which is expected for this lab because the adversarial questions include version conflicts, negation traps, and policy contradiction cases.

## Repository Structure

```text
.
├── analysis/
│   ├── bias_report.md
│   └── failure_clusters.md
├── data/
│   └── HR policy corpus and reference PDFs
├── guardrails/
│   ├── config.yml
│   └── rails.co
├── reports/
│   ├── blueprint.md
│   ├── guard_results.json
│   ├── judge_results.json
│   └── ragas_50q.json
├── src/
│   ├── m1_chunking.py
│   ├── m2_search.py
│   ├── m3_rerank.py
│   ├── m4_eval.py
│   ├── m5_enrichment.py
│   ├── phase_a_ragas.py
│   ├── phase_b_judge.py
│   ├── phase_c_guard.py
│   └── pipeline.py
├── tests/
├── answers_50q.json
├── adversarial_set_20.json
├── human_labels_10q.json
├── test_set_50q.json
└── check_lab.py
```

## Setup

Use Python 3.11 or newer.

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_lg
```

Optional Qdrant service for regenerating RAG answers:

```bash
docker compose up -d
```

Create a local environment file:

```bash
copy .env.example .env
```

Then fill in `OPENAI_API_KEY` in `.env`. The `.env` file is ignored by git and must not be committed.

## Run the Lab

Generate or refresh pipeline answers:

```bash
python setup_answers.py
```

Run Phase A:

```bash
python src/phase_a_ragas.py
```

Run Phase B:

```bash
python src/phase_b_judge.py
```

Run Phase C:

```bash
python src/phase_c_guard.py
```

Run the final submission check:

```bash
python check_lab.py
```

On Windows terminals with Vietnamese output, use:

```powershell
$env:PYTHONIOENCODING='utf-8'; python check_lab.py
```

## Validation

The latest local validation passed:

```text
Score: 22/22 checks passed
pytest tests/ passes
```

## Notes

- The committed reports are included as submission artifacts.
- `answers_50q.json` is intentionally included because Phase A depends on it.
- `.env`, Python caches, pytest temporary folders, and local evaluation caches are ignored.
- The RAGAS report documents the fallback/proxy behavior used when the live LLM evaluator is unavailable. The code supports live evaluation when a valid API key with quota is configured.

## Submission Artifacts

- `src/phase_a_ragas.py`
- `src/phase_b_judge.py`
- `src/phase_c_guard.py`
- `reports/blueprint.md`
- `reports/ragas_50q.json`
- `reports/judge_results.json`
- `reports/guard_results.json`
- `analysis/failure_clusters.md`
- `analysis/bias_report.md`
