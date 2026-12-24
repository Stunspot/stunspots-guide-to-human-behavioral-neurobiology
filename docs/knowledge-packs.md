---
title: Knowledge Packs
description: Verified pack sizes, canonical source authority, and upload format selection for Stunspot's Guide to Human Behavioral Neurobiology.
---

# Knowledge Packs — Stunspot's Guide to Human Behavioral Neurobiology

The repository ships the same **v1.2** canon in three upload shapes: individual reports, compiled packs, and an omnibus file. The content is intentionally redundant across formats. Pick **one shape** for your workflow unless your retrieval system has explicit deduplication.

**Canonical source authority:** The 12 individual files in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/tree/main/knowledge-packs/by-report) are the canonical source reports. Files in `knowledge-packs/compiled-packs/` and `knowledge-packs/omnibus/` are derived packaging copies deterministically compiled from those source reports. If a compiled pack or omnibus ever disagrees with a source report, the file in `knowledge-packs/by-report/` wins. Avoid indexing multiple pack tiers together without deduplication.

Non-Git users can also [download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/releases/latest) directly.

---

## Recommended Default

Use the **compiled packs** (`4 files, 438 KB total`) in `knowledge-packs/compiled-packs/` for most AI Projects, RAG systems, long-context workspaces, and NotebookLM-style tools.

They give the model the whole canon in four coherent files while preserving the volume structure. It is the best balance of coverage, orientation, and file-count sanity.

---

## Pack Types

| Pack Type | Files | Verified Size | Path | Best Use |
|---|---:|---|---|---|
| **Source reports** *(Canonical authority)* | 12 | **460 KB** total (`29 KB–54 KB` each) | [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/tree/main/knowledge-packs/by-report) | Precise retrieval, selective upload, report-level citation, corpus inspection, editing. |
| **Compiled packs** *(Recommended default)* | 4 | **438 KB** total (`79 KB–161 KB` each) | [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/tree/main/knowledge-packs/compiled-packs) | Recommended default: grouped coverage with lower file count and preserved volume logic. |
| **Omnibus** | 1 | **438 KB** | [`knowledge-packs/omnibus/`](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/tree/main/knowledge-packs/omnibus) | One-file import, local archive, whole-corpus indexing, or strong long-context systems. |

---

## Use and Recovery

1. **Choose the smallest unit that covers your task.** Check your platform's file-size, file-count, and privacy policies before uploading.
2. **Confirm clean ingestion.** Verify that the workspace accepted every file completely without silent truncation.
3. **Run a quick retrieval probe.** Ask a differential behavioral question (such as the late-night phone / homework focus / morning irritability smoke test) and verify the response applies `L-STD`, `L-CCM`, `L-CEC`, `F-RWM`, and `J-NIE` instead of pop-neuro clichés or armchair diagnosis.
4. **Recover cleanly if upload or retrieval degrades:**
   - Upload rejected or truncated → step down **Omnibus (`438 KB`) → Compiled Packs (`79 KB–161 KB`) → Individual Source Reports (`29 KB–54 KB`)**.
   - Model ignores the canon → narrow uploaded files to 1–2 relevant reports and name the target Canon ID directly in your prompt.
   - Duplicate citations appear → remove overlapping pack tiers so only **one** format is indexed.

For the full loading procedure, starter instructions, and troubleshooting table, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Decision Guide

Use **source reports** (`29 KB–54 KB` each) when:

- you need citations tied to a specific report;
- you are building a high-quality RAG index with metadata filters;
- you want to upload only part of the canon;
- you are editing, auditing, or sampling the corpus.

Use **compiled packs** (`79 KB–161 KB` each) when:

- you want the canon to work immediately inside an AI project;
- your tool has a moderate file-count limit;
- you want the model to retain volume-level structure;
- you need broad coverage without juggling 12 files.

Use the **omnibus** (`438 KB`) when:

- your tool prefers one file;
- you want an archival copy;
- you are using a long-context model;
- you are building a local search or indexing workflow that handles large Markdown files cleanly.

Avoid mixing pack types in the same naive retrieval index. Loading `by-report/`, `compiled-packs/`, and `omnibus/` together can cause duplicate retrieval and overweight repeated passages.

---

## Source Reports (`knowledge-packs/by-report/`, 12 files, 460 KB)

Source reports are the canonical individual units. Use them for precise retrieval, selective upload, source-level citation, or manual inspection.

| Code | Report | Size | File Link |
|---|---|---:|---|
| A | Field Ontology, Levels of Analysis, and Causal Boundaries | `31 KB` | [Open Report A](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md) |
| B | Operational Epistemology, Evidence Tiers, and Causal Humility | `49 KB` | [Open Report B](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md) |
| C | Predictive Processing, Active Inference, and Allostatic Control | `38 KB` | [Open Report C](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/c-predictive-processing-active-inference-and-allostatic-control.md) |
| D | Neuroenergetics, Metabolic Constraint, and the Cost of Cognition | `47 KB` | [Open Report D](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) |
| E | Neuromodulation, Endocrine Signaling, and Motivational Tuning | `43 KB` | [Open Report E](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) |
| F | Stress, Sleep, Immunity, and Autonomic State Dynamics | `38 KB` | [Open Report F](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) |
| G | Behavioral Ecology, Affordance Landscapes, and Decision Under Constraint | `34 KB` | [Open Report G](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) |
| H | Social Regulation, Coalition Dynamics, Status, Shame, and Belonging | `29 KB` | [Open Report H](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) |
| I | Culture, Narrative, Ideology, and Collective Prediction Systems | `32 KB` | [Open Report I](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) |
| J | Digital Attention Ecologies, Algorithmic Capture, and Platform-Shaped Cognition | `33 KB` | [Open Report J](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) |
| K | Feedback Loops, Phase Transitions, and Systemic Failure Modes | `30 KB` | [Open Report K](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/k-feedback-loops-phase-transitions-and-systemic-failure-modes.md) |
| L | State–Trait Differentiation, Differential Mapping, and Diagnostic Guardrails | `54 KB` | [Open Report L](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/by-report/l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md) |

---

## Compiled Packs (`knowledge-packs/compiled-packs/`, 4 files, 438 KB)

Compiled packs are the recommended default upload shape.

| Pack | Coverage | Size | File Link |
|---|---|---:|---|
| Volume 1. A-D — Foundations of Adaptive Regulation | Foundational ontology, evidence discipline, predictive/allostatic engine, metabolic ledger | `161 KB` | [Open Volume 1 compiled pack](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/compiled-packs/knowledge-volume-1-a-d-foundations-of-adaptive-regulation.md) |
| Volume 2. E-G — Major Operating Domains I | Chemical tuning, stress/sleep/immunity, behavioral ecology, affordance landscapes | `110 KB` | [Open Volume 2 compiled pack](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/compiled-packs/knowledge-volume-2-e-g-major-operating-domains-i.md) |
| Volume 3. H-J — Major Operating Domains II | Social regulation, culture/narrative/ideology, digital attention ecologies | `87 KB` | [Open Volume 3 compiled pack](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/compiled-packs/knowledge-volume-3-h-j-major-operating-domains-ii.md) |
| Volume 4. K-L — Constraint, Breakdown, and Diagnostic Layers | Feedback loops, systemic failure modes, state-trait differentiation, diagnostic guardrails, and runtime unification (`L-UCR`) | `79 KB` | [Open Volume 4 compiled pack](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/compiled-packs/knowledge-volume-4-k-l-constraint-breakdown-and-diagnostic-layers.md) |

---

## Omnibus (`knowledge-packs/omnibus/`, 1 file, 438 KB)

The omnibus is the entire canon in one file:

- [Stunspot's Guide to Human Behavioral Neurobiology — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/blob/main/knowledge-packs/omnibus/knowledge-human-behavioral-neurobiology-omnibus.md) (`436 KB`)

Use it for archival import, local search, or long-context systems. Avoid it in small RAG systems that chunk poorly or lose heading metadata.

---

## Suggested RAG Metadata

```yaml
canon: "Stunspot's Guide to Human Behavioral Neurobiology"
version: "1.2"
release_date: "2026-12-24"
license: "CC BY 4.0"
author: "Sam “stunspot” Walker / Collaborative Dynamics"
pack_type: "source_report | compiled_pack | omnibus"
report_code: "A-L if applicable"
volume: "1-4 if applicable"
repo_path: "knowledge-packs/..."
```

---

## Practical Upload Recommendations

| Workflow | Recommended Upload |
|---|---|
| ChatGPT Project / Claude Project / Gemini Gem-style knowledge | 4 compiled packs (`438 KB`) |
| NotebookLM-style broad study | 4 compiled packs (`438 KB`) or omnibus (`438 KB`) |
| RAG index with citation control | 12 source reports (`460 KB`) |
| Local archive | Omnibus (`438 KB`) plus manifest files (or [Latest Release ZIP](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/releases/latest)) |
| Focused analysis on one domain | Relevant source reports (`29 KB–54 KB` each) only |
| Model instruction/persona development | Compiled packs plus Report L if using selective upload |

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`10` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`438 KB`) and the omnibus (`436 KB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
