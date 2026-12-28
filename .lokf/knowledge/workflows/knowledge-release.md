---
type: Service
id: https://w3id.org/lmodel/nist-ai-rmf/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge release (knowledge-release.yaml)
description: The workflow that attaches the bundle, the schema's adapt copy, an evidence table and, where enabled, a Copilot skill to a GitHub release, each with a checksum. It starts by hand or, once `KNOWLEDGE_RELEASE_ENABLED` is `true`, on each published release.
resource: .github/workflows/knowledge-release.yaml
references:
  - https://w3id.org/lmodel/nist-ai-rmf/knowledge/datasets/adapt-copy
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:27:07Z"
status: draft
---

# Knowledge release (knowledge-release.yaml)

Beside the bundle as a zip and the domain schema that `.lokf/justfile` names as `schema-<tag>-<name>.yaml`, each with its `.sha256`, the workflow attaches an evidence table, `evidence-<tag>-<name>.tsv`, one row per concept's `generated` record and `verified` event. When the repository variable `KNOWLEDGE_M365_ENABLED` is `true` and it has installed `.lokf/m365/`, it also attaches one Microsoft 365 Copilot skill zip per instructions file there. On a public repository each file's signed build provenance goes beside it. It runs no agent, and never commits or pushes.[^knowledge-release.yaml]

A release whose bundle and domain vocabulary are unchanged gets no zip: `pack` compares this tag's tree with the newest other published release that carries a bundle, and the `force` input of a manual run skips that comparison.[^knowledge-release.yaml]

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment
