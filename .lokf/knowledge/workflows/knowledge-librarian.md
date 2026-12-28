---
type: Service
id: https://w3id.org/lmodel/nist-ai-rmf/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: The sidecar's scheduled agent run that keeps the bundle in step with the repository, on one weekday the repository picks, and opens a pull request for a person to review. It is inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.
resource: .github/workflows/knowledge-librarian.yaml
references:
  - https://w3id.org/lmodel/nist-ai-rmf/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:27:07Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The schedule fires daily, but a scheduled run goes ahead only on this repository's own weekday: `KNOWLEDGE_LIBRARIAN_DAY` when it is set, else the day the repository's numeric ID picks. A run a person starts goes ahead on any day. It never pushes to the default branch and never merges, and it stays inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml]

A scheduled run also reads what became of the pull requests this workflow opened before: while one is still open it opens no second one beside it, and it proposes nothing a person closed without merging until the source moves or a reader asks again.[^knowledge-librarian.yaml]

Six jobs, for least privilege. `earlier` reads those pull requests under a token that can only read them, and runs no agent. `refresh` runs the agent under a read-only token with no git credentials on disk, and hands on only the patch file it wrote. `apply`, on a runner the agent never shared, applies that file with the default branch's pen and toolkit, validates the result, and hands `publish` the bundle change as an artifact. Only `publish` and `keep` hold a token that can write: `publish` pushes the branch and opens the pull request, and `keep` commits the run record to the `knowledge-run-records` branch under `.lokf/runs/`.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment
