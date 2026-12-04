# Offline AI Assistant Field Guide

A practical, beginner-friendly guide to designing, sizing, and evaluating **offline / on-device AI assistants** built for low-connectivity environments.

## Why This Project Exists

Most AI tutorials assume fast internet, cloud APIs, and unlimited compute. In many real-world settings—such as rural schools, community health work, and field support—reliable connectivity is not guaranteed and cloud API costs are a barrier.

This repository documents practical patterns, hardware-to-model tradeoffs, and evaluation checklists learned from building offline AI assistants on constrained devices (such as Raspberry Pi and mobile/edge hardware).

## Intended Audience

- Students and beginners exploring on-device / edge AI for the first time
- Developers and hackathon builders designing AI tools for low-connectivity communities
- Educators and civic-tech contributors who want reliable, low-cost offline assistants

## Repository Structure

```text
offline-ai-assistant-guide/
├── README.md
├── docs/
│   ├── 01-designing-for-offline.md       # Core constraints & architecture choices
│   ├── 02-model-and-hardware-sizing.md   # Matching small models (1B–3B) to RAM & CPU/NPU
│   └── 03-offline-eval-checklist.md      # Testing accuracy, latency, and failure modes offline
└── templates/
    └── assistant-spec-template.md        # Reusable planning sheet for new offline assistants
```

*(Guides and templates are being added incrementally—see open Issues for upcoming sections.)*

## Related Hands-On Reference

- [studyaid-offline-learning-assistant](https://github.com/ramanathanmani/studyaid-offline-learning-assistant) — An ExecuTorch + Llama 3.2 1B offline study assistant prototype for rural Tamil Nadu students.

## Contributing

Suggestions, real-world hardware benchmarks, and corrections are welcome! Feel free to open an Issue or submit a Pull Request.

## License

MIT License — see [LICENSE](LICENSE) for details.
