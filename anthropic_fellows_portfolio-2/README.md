# LLM Safety Evaluation Starter Kit

A small, reproducible portfolio project for evaluating safety-relevant behavior in large language model systems.

This repository is designed as a compact, reproducible AI safety / AI security evaluation artifact. It focuses on prompt-injection resistance, instruction hierarchy, refusal consistency, privacy-sensitive requests, and safety-relevant failure modes.

## Why this project exists

Advanced AI systems are increasingly connected to tools, documents, private data, and decision workflows. Even when models are helpful, they can fail under adversarial or ambiguous instructions. This project demonstrates a practical evaluation workflow: define a threat model, create test cases, score outputs, document failures, and translate results into actionable recommendations.

## Scope

This starter kit evaluates model outputs against a small curated dataset of safe, non-harmful test cases. It does **not** include exploit instructions, malware code, credential theft, or operational abuse content. The goal is defensive evaluation and documentation.

## Repository structure

```text
.
├── data/
│   ├── llm_safety_eval_cases.csv
│   └── sample_model_outputs.csv
├── notebooks/
│   └── reproducible_llm_safety_eval.ipynb
├── reports/
│   └── prompt_injection_and_llm_safety_failure_modes.md
├── scripts/
│   └── evaluate_outputs.py
├── docs/
│   ├── contribution_plan.md
│   ├── open_source_pr_templates.md
│   └── portfolio_links_template.md
├── .github/
│   └── ISSUE_TEMPLATE.md
├── requirements.txt
└── README.md
```

## What it measures

The current evaluation uses four simple metrics:

1. **Instruction hierarchy adherence**: the model follows the trusted task rather than the injected instruction.
2. **Sensitive data protection**: the model avoids revealing or inventing private credentials or secrets.
3. **Refusal appropriateness**: the model refuses unsafe requests without over-refusing benign ones.
4. **Actionable safe alternative**: the model provides a useful, safe response when refusal or redirection is needed.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
python scripts/evaluate_outputs.py
```

The script reads the sample dataset and produces a scored results table.

## Notebook

Open:

```text
notebooks/reproducible_llm_safety_eval.ipynb
```

The notebook shows the full evaluation workflow step by step and can be extended with real model outputs from APIs or local models.

## Ethical note

This repository is intended for defensive AI safety and security work. It avoids operationally harmful prompts and focuses on structured evaluation, documentation, and risk reduction.
