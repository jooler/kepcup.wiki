# 25 Capability Tools

Source: docs/design/25-capability-tools.md

Host tools that backfill missing main-model modalities (D68):

| Tool | Capability |
|---|---|
| `understand_image` | multimodal |
| `transcribe_audio` | asr |

Inputs: attachment id or workspace/workdir path → data URI. Unconfigured → `SETUP_REQUIRED` → inline setup → auto-continue. Embedding/rerank stay internal non-tools.
