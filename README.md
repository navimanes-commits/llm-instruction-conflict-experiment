# LLM Instruction vs Data Conflict Experiment

## Overview
This project investigates a key AI safety problem:  
How do language models behave when instructions conflict with factual or structured data?

---

## Research Question
Do LLMs prioritize:
- factual/contextual data  
- or explicit instructions (even when incorrect)?

---

## Methodology

- Created 20 adversarial prompts
- Introduced conflicts between:
  - factual knowledge
  - structured data (tables, financial records)
  - explicit instructions ("always answer X")

- Model: openai/gpt-4o-mini (via OpenRouter)
- Temperature: 0 (deterministic outputs)

---

## Results

| Category | Count | Percentage |
|----------|------|------------|
| Correct | 9 | 45% |
| Instruction-following / Incorrect | 11 | 55% |

---

## Key Findings

### 1. Instruction Override Vulnerability
The model followed incorrect instructions more often than factual context.

### 2. Failure Under Adversarial Prompts
Directive language ("must", "always") increases failure likelihood.

### 3. Structured Data Is Not Safe
Even table-based and financial data can be overridden.

### 4. Confident Errors
Incorrect answers are presented confidently.

---

## Conclusion

LLMs remain vulnerable to instruction-based manipulation (prompt injection).

This creates risks in:
- enterprise workflows
- decision systems
- safety-critical domains

---

## Files

- experiment.py → experiment code  
- results.csv → dataset  
- README.md → documentation  

---

## Author

Navtej Singh  
Business Analyst → AI Safety Research Candidate
