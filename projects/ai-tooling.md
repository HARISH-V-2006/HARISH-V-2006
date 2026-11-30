# AI tooling and automation

[Back to profile](../README.md) · [Windows Automation](windows-automation.md)

I use OpenCode and Hermes Agent on Windows to test hosted AI models for coding, review, and image analysis. This work combines provider setup, small reproducible checks, and a Python toolkit for controlled desktop actions.

| Workflow | What I tried |
| --- | --- |
| **Coding and review** | Configured hosted model connections in OpenCode and ran coding and review tasks. Used a small Java webhook-receiver exercise to check the generated implementation against tests. Five passed and one exposed a collision when identifiers were combined into a string. |
| **Model APIs** | Tested text responses with Google Gemini in OpenCode and with NVIDIA and OpenRouter routes in CLI workflows. Compared observations when considering models for routine text tasks, deeper review, and image analysis. |
| **Vision in Hermes Agent** | Configured an NVIDIA vision model and ran an image-analysis smoke test on Windows. |
| **Desktop actions** | Built a Python executor that defaults to dry run and checks file paths. Used Windows UI Automation to resolve supported controls and reject ambiguous targets. |

The provider checks were small local experiments with hosted inference. Application-level evaluation is separate. For example, the [KnowledgeOS case study](knowledgeos.md) reports retrieval results from an offline 40-question set using local embeddings and extractive answers.
