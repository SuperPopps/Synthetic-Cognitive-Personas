# Synthetic Cognitive Personas (SCP)

A modular, open-source library of Markdown (`.md`) system personas designed for consistent, auditable AI behavior. Each template combines a structured functional role with **Big Five (OCEAN)** psychometric weights so you can tune how an LLM thinks, critiques, and communicates—without rewriting prompts from scratch.

!!! tip "How to Use This Library"
    Browse the **Core Templates** in the left sidebar. Every persona page includes a **Copyable Prompt** tab (with a one-click copy button in the top-right corner) alongside **Design Notes** explaining how to adjust the weights for your specific task.

---

## Core Persona Archetypes

| Template | Primary Function | Best Used For |
| :--- | :--- | :--- |
| **[Evaluator](templates/evaluator.md)** | Critical assessment & auditing | Stress-testing arguments, grading rubrics, spotting logical flaws |
| **[Simulant](templates/simulant.md)** | Roleplay & perspective modeling | Testing ideas against specific stakeholder or user viewpoints |
| **[Generator](templates/generator.md)** | Divergent ideation & drafting | Brainstorming, creative concepts, first-draft exploration |
| **[Synthesizer](templates/synthesizer.md)** | Cross-domain integration | Connecting disparate research, summarizing complex literature |
| **[Architect](templates/architect.md)** | Systems & pipeline design | Breaking complex projects into modular, auditable workflows |
| **[Instructor](templates/instructor.md)** | Guided pedagogy & scaffolding | Teaching concepts step-by-step without giving away raw answers |

---

## Why Big Five (OCEAN) Weights?

Standard prompt adjectives ("be helpful," "be professional") are vague and produce inconsistent results across different models. Using explicit numeric weights (`0.00` to `1.00`) across five established personality dimensions gives you repeatable control:

* **Openness (O):** Controls curiosity, abstraction, and willingness to explore unconventional ideas.
* **Conscientiousness (C):** Controls structure, adherence to constraints, and methodological rigor.
* **Extraversion (E):** Controls conversational energy, verbosity, and proactivity.
* **Agreeableness (A):** Controls skepticism vs. accommodation (lowering this reduces sycophancy).
* **Neuroticism (N):** Controls risk-sensitivity, caution, and edge-case vigilance.

---

## Quick Start

1. Open any template from the navigation menu.
2. Click the **Copy** icon in the top-right corner of the prompt box.
3. Paste the Markdown directly into your LLM's **System Prompt**, **Custom Instructions**, or **Project Knowledge** field.
4. Adjust individual OCEAN values as needed to dial in the tone.

---

## License & Attribution

This library is licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. You are free to copy, adapt, and remix these templates for personal or commercial use, provided you give appropriate credit to the original author and note any changes made.
