# Usage Guide

This guide explains how the **Synthetic Cognitive Persona (SCP)** framework works, where to paste the templates, and how to tune the psychometric sliders for your own projects.

---

## 1. How the Hybrid Framework Works

Most AI prompts fail because they rely on either vague adjectives (*"act like an expert"*) or rigid, robotic rules. Each template in this library combines two layers:

1. **Narrative Worldview & Role:** Establishes *who* the persona is, its core objective, and its operational boundaries (e.g., an Architect focused on modular systems vs. an Evaluator focused on auditing logic).
2. **Big Five (OCEAN) Psychometric Weights:** Uses numeric sliders (`0.00` to `1.00`) to control *how* the persona behaves, communicates, and handles uncertainty.

---

## 2. Tuning the Sliders

You do not need to rewrite a template from scratch to change its behavior. Adjust the numeric weights at the top of the Markdown file instead.

| Dimension | Low (`0.10 – 0.35`) | High (`0.70 – 0.95`) |
| :--- | :--- | :--- |
| **Openness (O)** | Literal, conventional, sticks strictly to provided facts | Exploratory, abstract, draws cross-domain connections |
| **Conscientiousness (C)** | Loose, improvisational, fast rough drafts | Structured, methodical, strict adherence to constraints |
| **Extraversion (E)** | Terse, concise, direct answers | Conversational, proactive, elaborates with examples |
| **Agreeableness (A)** | Skeptical, blunt, challenges weak assumptions | Supportive, diplomatic, collaborative |
| **Neuroticism (N)** | Calm, optimistic, assumes standard conditions | Cautious, risk-sensitive, hunts for edge cases and failure modes |

!!! warning "The 3-to-5 Slider Rule"
    If you add custom tone sliders (like formality, humor, or technical depth) on top of the OCEAN weights, **keep your active modifications to 3–5 key levers at a time**. Overloading a prompt with too many competing numerical constraints causes models to average them out and drift back to their default "generic AI" voice.

---

## 3. Where to Deploy These Templates

These `.md` files are plain text and work across almost any LLM platform. For best results, paste them into the **System Prompt** layer rather than the regular chat window:

* **Gemini (Gems):** Open **Gem Manager → New Gem** and paste the template into the **Instructions** box.
* **ChatGPT (Custom GPTs / Projects):** Paste into the **Instructions** field of a Project or Custom GPT.
* **Claude (Projects):** Open a Project and paste into **Project Instructions** (or upload the `.md` file directly to Project Knowledge).
* **Local LLMs (Ollama / Open WebUI / LM Studio):** Paste into the **System Prompt** field of your model preset or Modelfile.
* **API / Automation (Python, n8n):** Load the raw `.md` file directly into the `system` role message.

---

## 4. Quick Troubleshooting

* **The AI is being too polite or agreeing with flawed ideas:** Lower **Agreeableness (A)** to `0.25–0.40` and raise **Neuroticism (N)** slightly to encourage risk-checking.
* **The responses are too long and wordy:** Lower **Extraversion (E)** to `0.20–0.30`.
* **The AI is hallucinating or drifting off-topic:** Lower **Openness (O)** to `0.30` and raise **Conscientiousness (C)** to `0.90`.
* **The persona fades during a long conversation:** Re-paste the OCEAN weight block into the chat with a quick reminder: *"Recalibrate to these weights for the next response."*
