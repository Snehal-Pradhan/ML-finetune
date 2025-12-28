# Project - 1

## Enforcing Behavioral Rules in Large Language Models

### Purpose

This project contains a **minimal, controlled fine-tuning experiment** designed to demonstrate what fine-tuning can do that prompt engineering cannot.

The goal is to enforce a **global behavioral rule** in an existing LLM using a **tiny supervised dataset**.

---

## Objective

Fine-tune a pre-trained language model so that it:

> **Always responds using exactly one sentence**, without requiring the rule to be restated in the prompt.

This project is intentionally small in scope to isolate and understand the core effect of fine-tuning.

---

## Why This Exists

Base LLMs frequently violate simple output constraints, even when explicitly instructed via prompts.
This experiment shows that:

- Prompting competes with the base model’s learned behavior
- Fine-tuning changes the model’s _default_ behavior
- Even very small datasets can meaningfully shape output distributions

This is the conceptual foundation behind:

- Style tuning
- Safety tuning
- Format enforcement
- Agent reliability

---

## Scope

- **Dataset size:** 5–10 examples
- **Training method:** Supervised Fine-Tuning (SFT) with LoRA
- **Time required:** ~30 minutes
- **ML knowledge required:** None beyond basic familiarity with LLM tooling

This is a learning exercise, not a production system.

---

## Tech Stack

- Python 3.10+
- Base model:

  - Mistral 7B or Llama 3 8B

- Libraries:

  - `transformers`
  - `datasets`
  - `peft`
  - `trl`

---

## Project Structure

```
.
├── data/
│   └── train.jsonl        # Tiny supervised dataset (5–10 examples)
├── train.py               # Fine-tuning script (LoRA + SFT)
├── inference.py           # Before/after comparison script
└── README.md
```

---

## Step-by-Step Tasks

### 1. Baseline Evaluation

Run inference on the base model with the following prompt:

> “Explain how garbage collection works in Java.”

**Expected behavior:**

- Multiple sentences
- Output constraint is not reliably respected

Save this output for comparison.

---

### 2. Dataset Creation

Create a JSONL dataset where **every output is exactly one sentence**.

Example:

```json
{"instruction":"Explain recursion","output":"Recursion is when a function calls itself until a base case stops it."}
{"instruction":"Explain Kubernetes","output":"Kubernetes is a system for orchestrating containerized applications."}
{"instruction":"Explain indexing in databases","output":"Indexing improves query performance by enabling faster data lookups."}
```

**Rules:**

- One sentence only
- Period at the end
- No lists or multi-clause chaining

---

### 3. Fine-Tuning

Run supervised fine-tuning using LoRA with default settings.

Notes:

- No hyperparameter tuning required
- Training duration should be short
- Focus is on behavioral change, not loss minimization

---

### 4. Post-Tuning Evaluation

Re-run inference with the same prompts used during baseline testing.

**Success criteria:**

- Responses are exactly one sentence
- Constraint applies to unseen topics
- No need to restate the rule in the prompt

---

## Expected Outcome

| Model State      | Behavior                                  |
| ---------------- | ----------------------------------------- |
| Base model       | Frequently violates one-sentence rule     |
| Fine-tuned model | Consistently enforces one-sentence output |

This demonstrates that fine-tuning modifies the model’s default behavior rather than reacting to instructions at inference time.

---

## Definition of Done

The project is considered complete when:

- The fine-tuned model enforces the one-sentence rule by default
- The behavior generalizes beyond training examples
- The difference between prompting and fine-tuning can be clearly articulated

---
