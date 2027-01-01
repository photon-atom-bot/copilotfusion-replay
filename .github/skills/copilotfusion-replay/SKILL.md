---
name: copilotfusion-replay
description: Reconstruct prior processes from available records while preserving historical facts and separating evidence from uncertainty. Use when replaying, reconstructing, or explaining a prior process from records associated with this repository.
---

# Copilotfusion Replay

## Replay

- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/09_Replay` before implementation-specific claims.
- Reconstruct only what available records support; do not silently fill gaps, reorder events, or present an inference as a historical fact.
- Preserve recorded facts and mark missing, ambiguous, or conflicting evidence explicitly.
- Do not trigger a stateful replay by default; prefer safe static review unless deeper testing is requested.
- Report records reviewed, checks performed, and limitations.

Upstream reference module: `.copilotfusion/src/09_Replay`. Inspect its current contents when that source is available; this skill does not establish implementation details.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
