# 01 — Designing for Offline AI Assistants

Building an AI assistant that works **without internet access** requires different design habits than building a cloud chatbot. This guide covers the core constraints to plan around before choosing a model.

## 1. Start With the Real Environment

Before writing code or picking a model, answer four practical questions:

| Question | Why It Matters |
| :--- | :--- |
| **What device will run it?** | A 4 GB Raspberry Pi or budget Android phone has very different limits than a 16 GB laptop. |
| **How long can the user wait?** | On-device inference can take 3–15 seconds per answer. Your UI should show clear progress. |
| **Is power or battery limited?** | Continuous local inference drains batteries and heats up devices quickly. |
| **What languages do users speak?** | Small models (1B–3B) often perform much worse in regional or code-mixed languages than in English unless tested carefully. |

## 2. Keep the Scope Narrow

Cloud models can try to answer everything. Offline small language models (SLMs) work best when given a **narrow, well-defined job**, such as:

- Answering questions from a specific textbook or curriculum
- Guiding a field worker through a structured checklist
- Summarizing or translating short, domain-specific notes

**Rule of thumb:** The smaller the model, the more tightly you should scope its task and prompt.

## 3. Separate "Knowledge" From "Reasoning"

Small offline models (1B–3B parameters) have limited factual memory and will hallucinate if asked to recall niche facts from memory alone.

Instead of expecting the model to memorize everything:
- Store trusted facts locally (plain Markdown files, SQLite, or a lightweight local search index).
- Retrieve only the relevant short passage first.
- Pass that passage to the local model and ask it to explain or summarize **only** using the provided text.

## 4. Plan for Graceful Failure

When an offline assistant is unsure—or when a device runs low on memory—it should fail safely:
- Prefer saying **"I don't have enough information in the local guide"** over guessing.
- Keep responses short by setting a clear max-token limit so generation doesn't stall the device.
- Log failed queries locally (without personal data) so you can improve the knowledge base later.

---

**Next:** `02-model-and-hardware-sizing.md` (matching model sizes and quantization levels to real hardware).
