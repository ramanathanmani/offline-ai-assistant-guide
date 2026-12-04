# 02 — Model and Hardware Sizing (1B–3B Offline Models)

Choosing a model that is too large for your target device is the most common reason offline AI prototypes fail or crash. This guide provides a practical starting point for matching **small language models (1B–3B parameters)** to real-world hardware.

## 1. Why Quantization Matters

Raw (FP16) models use ~2 bytes per parameter. **Quantization** (most commonly **4-bit / INT4**, such as `Q4_K_M` in GGUF or 4-bit weights in ExecuTorch) compresses weights to roughly **0.5–0.7 bytes per parameter** with modest quality loss.

**Quick RAM estimate:**
- **Model weights (4-bit):** ~0.6–0.8 GB per 1B parameters
- **Runtime + KV cache (context window):** add **0.5–1.5 GB** of headroom depending on prompt length
- **Operating system:** leave at least **1–2 GB** free so the device does not freeze or swap heavily

## 2. Practical Sizing Matrix (4-Bit Quantized)

| Model Size | Examples | Approx. Storage | Recommended Free RAM | Typical Target Hardware |
| :--- | :--- | :--- | :--- | :--- |
| **~1B – 1.5B** | Llama 3.2 1B, Qwen 2.5 1.5B | ~0.7 – 1.1 GB | 2 – 3 GB | Raspberry Pi 4 (4 GB), budget Android phones (4–6 GB RAM) |
| **~2B – 3B** | Gemma 2 2B, Llama 3.2 3B, Phi-3.5 Mini | ~1.5 – 2.2 GB | 4 – 6 GB | Raspberry Pi 5 (8 GB), mid-range phones (8 GB RAM), older laptops |
| **~7B – 8B** | Llama 3.1 8B, Qwen 2.5 7B | ~4.5 – 5.5 GB | 8 – 12 GB | 16 GB laptops / desktops (generally too heavy for budget edge devices) |

*(Exact memory usage varies by runtime—e.g., ExecuTorch, llama.cpp, Ollama, MLC LLM—and context window size.)*

## 3. Practical Tips to Stay Within Memory Limits

1. **Cap the context window:** A 2K–4K context window uses far less RAM than 32K. Most narrow offline assistants do not need huge context windows.
2. **Test cold-start time:** Loading a 2 GB model from a slow microSD card (like on a Raspberry Pi) can take 10–30 seconds. Keep the model loaded in memory between questions when possible.
3. **Watch thermal throttling:** Sustained generation on phones or fanless single-board computers heats up the CPU/NPU and slows down token speed. Test 10 questions in a row, not just one.
4. **Benchmark on the real device:** Never judge speed only on a developer laptop—measure tokens/second and time-to-first-token on the actual target hardware.

---

**Next:** `03-offline-eval-checklist.md` (how to test accuracy, latency, and failure modes offline).
