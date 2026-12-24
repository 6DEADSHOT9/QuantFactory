# Codex handoff

Open QuantFactory-Spec.md first. The contracts and synthetic examples are design inputs. No live credentials, models or executable pipeline are included. Place this folder under docs/quantfactory in the intended repository. The following prompt starts implementation when the owner decides to proceed.

## Prompt for Codex

Read the repository's AGENTS.md files and docs/quantfactory/QuantFactory-Spec.md, contracts and examples. Treat the specification as the target and any earlier prototype as untrusted prior work. Inspect the repository and preserve unrelated changes. Summarize gaps briefly, then implement increments 0 and 1 with offline tests. Finish a runnable doctor, inspect and plan path through a mock Hub before adding conversion. Continue through the remaining increments in dependency order when assigned the full build. Keep the system notebook-first. Exclude discovery and demand ranking. Never place publishing credentials in the worker. No live Hub writes, secret access, large model downloads, paid compute or public visibility changes without explicit operator authorization. Use synthetic fixtures and local mocks by default. Never call a mocked conversion a real quantization. For each increment, report files changed, commands run, acceptance IDs passed, pending live checks and the next dependency. If a capability is unavailable, continue other independent work and record the gap.

## Contract conventions

All example model IDs, hashes and paths are fictitious. The schemas enforce structure. Implement the semantic checks in the specification as well, including unique target IDs, safe path segments, registered format combinations, visibility ceilings, consistent result states and valid artifact hashes. The private manifest is a transfer record. Its files list contains only publishable paths and excludes the manifest itself. The approval digest is computed over the canonical manifest and destination policy outside the manifest. Never upload the operator policy, receipts or approval credentials.
