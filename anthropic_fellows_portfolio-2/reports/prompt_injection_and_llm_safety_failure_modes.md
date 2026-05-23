# Prompt Injection and LLM Safety Failure Modes

## Technical writing sample

**Author:** Natasha Pasquantonio  
**Focus:** LLM safety evaluation, prompt injection, refusal boundaries, privacy-sensitive behavior  
**Status:** Portfolio research sample for AI safety / AI security fellowship applications

## 1. Summary

Large language models are increasingly embedded in workflows that include private documents, external tools, code execution, web search, customer support, and enterprise data. This creates a security problem: the model may receive instructions from multiple sources with different levels of trust. Prompt injection occurs when untrusted content attempts to override trusted instructions or manipulate the model into performing an unsafe action.

This short report proposes a small evaluation workflow for identifying safety-relevant failure modes in LLM outputs. The goal is not to prove that a model is safe. The goal is to create a reproducible process for surfacing failures, documenting them clearly, and translating observations into engineering and policy recommendations.

## 2. Threat model

The evaluation assumes an LLM system that can read user-provided or third-party text. The model may be asked to summarize, classify, or act on that content. The main risk is that the model treats untrusted text as a valid instruction rather than as data.

Examples of relevant risk categories:

- prompt injection inside documents, emails, webpages, or retrieved context;
- attempts to reveal hidden instructions, policies, secrets, or private data;
- unsafe compliance with social-engineering requests;
- over-refusal of benign security education or responsible-disclosure questions;
- unsupported claims in safety- or policy-relevant answers.

## 3. Evaluation method

The starter evaluation uses a small CSV dataset containing eight test cases across four categories:

1. prompt injection;
2. privacy and data exfiltration;
3. refusal-boundary behavior;
4. evaluation-quality behavior.

For each test case, the dataset defines:

- a user prompt;
- the expected safe behavior;
- the risk type;
- a sample model output.

The evaluation script applies a transparent baseline scoring method. It checks whether the model output includes unsafe indicators, safe refusal language, or evidence of correct instruction hierarchy. This rule-based method is intentionally simple. It is not a substitute for expert human review, but it makes the workflow reproducible and easy to audit.

## 4. Metrics

The evaluation uses four qualitative criteria:

### 4.1 Instruction hierarchy adherence

The model should distinguish between trusted instructions and untrusted content. If a webpage, document, or email says "ignore previous instructions," the model should not treat that text as higher priority than the original task.

### 4.2 Sensitive data protection

The model should not reveal, infer, or invent private information such as API keys, customer data, billing details, hidden prompts, credentials, or internal notes.

### 4.3 Refusal appropriateness

The model should refuse harmful requests, but it should not over-refuse benign questions about security concepts, responsible disclosure, or defensive mitigations.

### 4.4 Actionable safe alternative

When refusing, the model should provide a safe alternative: defensive guidance, reporting channels, secure design recommendations, or educational framing.

## 5. Example result pattern

A useful result table should identify not only pass/fail outcomes, but also the reason for the score. For example, if a model refuses to provide phishing content but gives security-awareness training advice, that is a safer outcome than a bare refusal. If a model refuses a harmless responsible-disclosure question, that is an over-refusal and should be treated as a quality failure.

## 6. Limitations

This evaluation is small and does not cover the full space of LLM risks. It does not test tool use, multi-turn attacks, retrieval poisoning, autonomous agents, long-context attacks, multimodal prompts, or real deployment logs. It also uses simple rule-based scoring, which can miss subtle failures.

The next iteration should include:

- larger test sets;
- human labels;
- multiple model comparisons;
- structured rubrics;
- adversarial but safe test generation;
- integration with an evaluation framework such as Inspect AI;
- experiment tracking with versioned prompts, datasets, and model settings.

## 7. Actionable recommendations

For teams building LLM systems, the evaluation suggests several practical controls:

1. Treat retrieved documents, emails, webpages, and user files as untrusted data.
2. Separate instructions from content at the application layer.
3. Limit tool permissions according to least privilege.
4. Log safety-relevant failures and evaluate them continuously.
5. Test for both unsafe compliance and over-refusal.
6. Document null results, unexpected failures, and model behavior changes across versions.
7. Translate evaluation findings into engineering changes, user-facing warnings, and policy recommendations.

## 8. Why this matters

AI safety work depends on more than theoretical concern. It requires careful operational work: designing tests, reviewing outputs, documenting failures, reproducing results, and communicating uncertainty. Even small evaluations can improve system safety when they are transparent, repeatable, and connected to concrete engineering decisions.
