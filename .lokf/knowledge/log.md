# Change Log

## 2026-12-28

* **Changed**: the vendored modules are pinned to lmodel/nist-ai-100-1 and lmodel/nist-ai-600-1 v0.2.4, which changed none of them, so the description no longer names the older v0.1.0/v0.1.1 pins.
* **Changed**: the pin moved from v0.1.0 to v0.2.4; `scripts/check_upstream_release.py`'s `VENDORED_FROM` and `tests/test_upstream.py` both name the new tag.
* **Changed**: the pin moved from v0.1.1 to v0.2.4; the two repositories' files did not change at the new tag, so the description drops the now-irrelevant comparison with v0.1.0.
* **Changed**: a row's object is an Annex A control, not an "Annex B item"; `scripts/build_crosswalk.py` reads a printed Annex B number as the guidance for the Annex A control of the same number, so the pair the PDF yields names the control.
* **Changed**: `SECURITY.md` now names two release assets, the adapt copy and the bundle zip, and conditions them on the bundle or schema having changed; the concept dropped its third item, a Copilot skill zip, that the current text no longer states.
* **Changed**: the header comment now says the check runs each day, not each week.
* **Changed**: the workflow now also rebuilds weekly from the default branch, beside the push-triggered build; the header comment names this.
* **Changed**: the script now takes `GITHUB_TOKEN` and the workflow passes its own token to api.github.com; this fixed the anonymous rate limit failing the run (CHANGELOG 0.2.5, 2026-12-16).
* **Changed**: the workflow now runs on a daily schedule gated to this repository's own weekday (not fixed to Mondays), and six jobs, not two, split the work: `earlier` and `apply` were added, and a `record`/`keep` pair now commits a run record to `knowledge-run-records`.
* **Changed**: the workflow now also attaches an evidence table of `generated`/`verified` events, and the Copilot skill zip is conditional on `KNOWLEDGE_M365_ENABLED` and a `.lokf/m365/` folder, which the body did not say before.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow, the documentation site and the sources map describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-07

* **Changed**: the neighbour copies cite the crosswalk builder.
* **Changed**: `tests/neighbours/` holds lmodel/iso42001's v0.1.0 asset, so the crosswalk's objects are checked.
* **Changed**: the watch no longer waits for lmodel/iso42001's first release, since its copy is in `tests/neighbours/`.
* **Changed**: the lmodel/nist-ai-600-1 reference and the re-vendor playbook say plainly which files and which asset they mean.
* **Prose**: reworded 2 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the audit of 2026-11-07: lmodel/nist-ai-600-1 is vendored at v0.1.1 (no schema change), `NistAiRmfFamily` refuses a document with neither publication, and the watch reports lmodel/iso42001's first release.

## 2026-11-06

* **Changed**: `lokf.yaml` and `nist-ai-rmf.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Prose**: reworded one concept body in plain English. No fact, link, number or frontmatter changed.
* **Changed**: What the repository leaves out, a dead word out of its description.
* **Added**: The family schema.
* **Added**: Vendored modules.
* **Added**: The two catalogues.
* **Added**: The schema's adapt copy.
* **Added**: Generated artefacts.
* **Added**: Example data.
* **Added**: Neighbours' adapt copies.
* **Added**: GOVERN 1.1.
* **Added**: Confabulation.
* **Added**: Why one schema for two publications.
* **Added**: The ISO/IEC 42001 crosswalk.
* **Added**: What the repository leaves out.
* **Added**: NIST AI 100-1.
* **Added**: NIST AI 600-1.
* **Added**: lmodel/nist-ai-100-1.
* **Added**: lmodel/nist-ai-600-1.
* **Added**: AI RMF to ISO/IEC 42001 crosswalk.
* **Added**: Adapt copy.
* **Added**: Crosswalk.
* **Added**: Regenerate and test.
* **Added**: Re-vendor the modules.
* **Added**: Build the crosswalk.
* **Added**: Release.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Security policy.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for nist-ai-rmf with placeholder
  services. Real concepts to follow.
