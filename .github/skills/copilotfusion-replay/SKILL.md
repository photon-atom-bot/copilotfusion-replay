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
