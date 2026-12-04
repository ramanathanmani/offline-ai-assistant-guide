# Offline AI Assistant Spec Template

Copy this sheet before building a new offline AI assistant to make sure your design fits your target device and users.

## 1. Use Case & Users
- **Who is the primary user?** (e.g., rural high school student, field technician, community health worker)
- **What single problem does it solve?**
- **What languages or code-mixed speech/text must it support?**

## 2. Target Hardware & Constraints
- **Target device:** (e.g., Raspberry Pi 4 4GB, budget Android phone, older laptop)
- **Available RAM for the model:**
- **Available storage:**
- **Internet availability:** (100% offline / occasional sync / offline-first)
- **Acceptable response time:** (e.g., under 8 seconds)

## 3. Model & Knowledge Strategy
- **Candidate small model(s):** (e.g., Llama 3.2 1B, Qwen 2.5 1.5B, Gemma 2 2B)
- **Quantization format:** (e.g., INT4 / GGUF Q4_K_M / ExecuTorch)
- **Local knowledge source:** (e.g., Markdown docs, SQLite database, textbook excerpts)
- **How will hallucinations be prevented?** (e.g., strict "answer only from local context" prompt)

## 4. Safety & Fallback Rules
- **What should the assistant say when it doesn't know?**
- **What topics must it refuse or redirect to a human?**
- **Maximum output length (tokens):**

## 5. Evaluation Plan (Before Sharing With Users)
- [ ] Tested with at least 15–20 real user-style questions
- [ ] Tested on the actual target hardware (not just a fast developer laptop)
- [ ] Measured average response latency and peak RAM usage
- [ ] Verified fallback behavior on out-of-scope questions
