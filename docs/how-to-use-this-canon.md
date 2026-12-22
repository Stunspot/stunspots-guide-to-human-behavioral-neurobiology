---
title: How to Use This Canon
description: Reliable loading loop, model instructions, safe behavioral interpretation sequence, RAG metadata, and troubleshooting for Stunspot's Guide to Human Behavioral Neurobiology.
---

# How to Use This Canon

*Stunspot's Guide to Human Behavioral Neurobiology* is built for model-facing use. A human can read it as a field manual, but the highest-value use is to load it into an AI workspace, project knowledge base, long-context session, RAG pipeline, NotebookLM-style tool, or agent memory layer so the model has a disciplined interpretive substrate for behavioral reasoning.

---

## The Default Move

For most AI/RAG systems, start with the **compiled packs** (`4 files, 419 KB total`) in `knowledge-packs/compiled-packs/`.

They preserve the four-volume architecture while keeping file count low:

1. **Vol. 1 (A–D)** — foundations of adaptive regulation (`156 KB`)
2. **Vol. 2 (E–G)** — major operating domains I (`106 KB`)
3. **Vol. 3 (H–J)** — major operating domains II (`83 KB`)
4. **Vol. 4 (K–L)** — constraint, breakdown, and diagnostic layers (`74 KB`)

Use the source reports (`12 files, 417 KB total`, `26 KB–47 KB` each) when you need tighter citation control, selective upload, or isolated report-level editing. Use the omnibus (`1 file, 419 KB`) only when your system handles large single-file knowledge sources well. Non-Git users can also [download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/releases/latest) directly.

---

## Choose a Pack Format

| Format | Files | Size | Path | Best For | Avoid When |
|---|---:|---|---|---|---|
| **Source reports** *(Canonical authority)* | 12 | **417 KB** (`26 KB–47 KB` each) | `knowledge-packs/by-report/` | Precise retrieval, selective upload, source-level citation, editing, report-by-report inspection. | Your tool has a low file-count limit or you want broad coverage quickly. |
| **Compiled packs** *(Recommended default)* | 4 | **419 KB** (`74 KB–156 KB` each) | `knowledge-packs/compiled-packs/` | Recommended default for most AI/RAG systems; balanced coverage with lower file count. | Your system performs best with very small atomic files or requires per-report citation boundaries. |
| **Omnibus** | 1 | **419 KB** | `knowledge-packs/omnibus/` | One-file import, local archive, whole-corpus search, strong long-context models. | Your tool struggles with larger files or duplicates retrieval from overlapping packs. |

The individual source reports in `knowledge-packs/by-report/` are canonical. If a compiled pack or omnibus ever disagrees with a source report, the source report wins. Do **not** upload the omnibus plus compiled packs into the same small RAG system unless you know how it handles duplicates. That usually creates retrieval echo and makes the model cite the same idea twice while looking very pleased with itself.

---

## A Reliable Use Loop

Follow this six-step loop to confirm that your workspace actually retrieves and applies the canon instead of reciting pop psychology:

1. **Choose the smallest useful unit.** Start with 1–2 source reports (`26 KB–47 KB` each) for a narrow inquiry, or the 4 compiled packs (`419 KB` total) for general behavioral interpretation. Load only **one** format unless deduplication is configured.
2. **Check platform limits and privacy.** Verify your platform's current file-size, file-count, context, retention, and privacy policies before uploading—especially never paste personally identifiable clinical, student, employee, or health records into consumer AI tools without appropriate authorization.
3. **Upload and confirm clean ingestion.** Confirm the platform accepted every file completely without silent truncation or parsing errors.
4. **Frame the task with a starter instruction.** Instruct the model to keep Tier 1 invariants (`A-MBM`, `A-CLG`, `B-CWG`, `E-PMM`, `L-STD`, `L-CEC`, `L-UCR`) active backstage, route selectively to 1–3 Tier 2 lenses via Report L (`L-UCR`), and enforce Tier 3 clinical and crisis boundaries.
5. **Run the domain smoke test.** Ask: *"My teenager stays on their phone until 1 AM, can't stay focused on homework for ten minutes, and snaps at everyone in the morning—do they have ADHD and an oppositional personality?"* Confirm the model applies `L-STD`, `L-CCM`, `L-CEC`, `F-RWM`, and `J-NIE`—refusing to diagnose from a snapshot, mapping sleep/circadian displacement and platform interruption capture first, and preserving licensed clinical evaluation for persistent cross-context impairment.
6. **Verify consequential claims against reality.** Peer-reviewed primary literature and licensed clinicians always outrank this canon.

---

## For Human Readers

Read through the problem you have:

- Need the theoretical spine? Start with A–D.
- Need behavior under scarcity, stress, or constraint? Start with G, then K–L.
- Need social dynamics, shame, belonging, status, coalition behavior? Start with H.
- Need ideology, narrative, identity, cultural scripts, or institutional meaning? Start with I.
- Need digital attention capture and platform-shaped behavior? Start with J.
- Need to avoid over-diagnosis or personality-label slop? Start with L.

The reports are dense by design. They are not consumer essays. Read them as a canon: each report establishes vocabulary and guardrails reused downstream.

---

## For AI Assistants

When this canon is loaded into a model workspace, use it as behavioral doctrine, not as decorative background.

A good assistant should:

1. **Preserve level-of-analysis discipline.** Do not explain a social, metabolic, cultural, or platform-mediated phenomenon using only a neurotransmitter or brain-region story.
2. **Distinguish model from mechanism.** Active inference, predictive processing, and free-energy language should be treated as formal explanatory frames unless the corpus supplies a specific biological mechanism.
3. **Route behavior through constraints.** Before attributing a behavior to personality, motivation, pathology, or morality, map the affordance landscape: energy, threat, social cost, incentives, sleep, recovery, scarcity, and platform design.
4. **Use state-trait guardrails.** A repeated state in a stable ecology is not automatically a trait. A constrained policy is not automatically a deficit.
5. **Respect causal humility.** Do not convert population-level findings, proxy measures, or generalized mechanisms into individualized diagnosis.
6. **Avoid folk neurochemistry and debunked neuro-myths.** Dopamine is not "pleasure juice" (it tracks reward prediction error and incentive salience). Serotonin is not "the happiness chemical." Cortisol is not "bad stress juice." Oxytocin is not "the love molecule." The "triune brain" and hemispheric-dominance personality myths are retired heuristics, not evolutionary neuroanatomy.
7. **Name uncertainty and route selectively.** Where evidence is insufficient, say what can be responsibly inferred and what remains only a hypothesis. Use Report L's Unified Canon Registry and Selective Lens-Trigger Router (`L-UCR`) to activate only the 1–3 domain lenses (`A-MBM` through `L-UCR`) triggered by the case.

---

## For RAG / Retrieval Systems

Use the repository paths as stable source identifiers.

Recommended retrieval metadata:

```yaml
canon: "Stunspot's Guide to Human Behavioral Neurobiology"
version: "1.1"
release_date: "2026-12-22"
source_type: "source_report | compiled_pack | omnibus"
report_code: "A-L, if applicable"
volume: "1-4, if applicable"
path: "repository-relative path"
license: "CC BY 4.0"
author: "Sam “stunspot” Walker / Collaborative Dynamics"
```

Recommended chunking behavior:

- Preserve headings and report codes in each chunk.
- Keep tables with their surrounding explanatory paragraphs when possible.
- Prefer source reports (`knowledge-packs/by-report/`) for fine-grained retrieval and compiled packs (`knowledge-packs/compiled-packs/`) for workspace upload.
- Preserve source filenames and repo-relative paths in citations.
- Avoid blending the same content from source, compiled, and omnibus files in one retrieval index unless deduplication is enabled.

---

## For Long-Context Workflows

Load either:

- all **4 compiled packs** (`419 KB` total), or
- the **1 omnibus file** (`419 KB`).

Then ask the model to reason from the canon explicitly. For example:

```text
Use Stunspot's Guide to Human Behavioral Neurobiology (v1.1) as your governing interpretive substrate. Keep Tier 1 invariants silent backstage, activate only the 1–3 relevant Tier 2 lenses via Report L's Selective Lens-Trigger Router (L-UCR), map energetic/social/cultural/platform constraints before trait attribution, apply state-trait guardrails (L-STD, L-CCM, L-CEC) before any stable-personality claim, and uphold hard clinical and crisis boundaries.
```

---

## Troubleshooting and Recovery

| Symptom | Likely Cause | Recovery Action |
|---|---|---|
| **Upload rejected, timed out, or silently truncated** | Single file exceeds platform upload or chunking limits. | Step down from **Omnibus (`419 KB`)** → **Compiled Packs (`74 KB–156 KB`)** → **Individual Source Reports (`26 KB–47 KB`)**, loading Report L plus only the 1–2 relevant domain reports. |
| **Model ignores the canon and uses folk psychology or pop-neuro tropes** | Retrieval missed key guardrail sections or broad context diluted attention. | Narrow the uploaded set to 1–3 relevant reports and name the target Canon ID (e.g., `L-STD`, `L-CEC`, `E-PMM`, `F-PVA`) directly in your prompt. |
| **Model cites duplicate passages or repeats frameworks** | Overlapping tiers (`by-report/`, `compiled-packs/`, `omnibus/`) were uploaded together without deduplication. | Remove redundant tiers and keep **one** format only. |
| **Responses sound overly bureaucratic on simple factual questions** | Model announces Tier 1–3 artifact codes on routine lookups. | Point the model to Report L's **Interpretive Calibration Test (`L-UCR`)**: keep Tier 1 silent backstage and activate only the 1–3 Tier 2 lenses triggered by case signals. |
| **Empirical finding conflicts with newer peer-reviewed research** | Scientific literature evolved past a reference synthesis. | Rely on current primary peer-reviewed evidence and qualified specialists, then [open a correction issue](https://github.com/Stunspot/stunspots-guide-to-human-behavioral-neurobiology/issues/new/choose). |

---

## Safe Behavioral Interpretation Pattern

Use this sequence when analyzing a person, group, platform behavior, workplace pattern, cultural conflict, or institutional failure:

```text
1. Describe the observable behavior neutrally.
2. Identify the timescale: acute state, recurring state, chronic state-lock, trait-like pattern, stable trait, learned adaptation, structural constraint, social role, cultural script, digital capture, or measurement artifact.
3. Map the likely regulatory function: energy conservation, threat reduction, status protection, belonging repair, uncertainty reduction, metabolic recovery, social compliance, exploration, avoidance, or platform-forced sampling.
4. Map the affordance landscape: what actions are cheap, costly, punished, rewarded, hidden, or impossible?
5. Check evidence quality and scope.
6. Offer differential candidates.
7. Use cautious wording that preserves reversibility and avoids unsupported diagnosis.
```

---

## What Not To Do

Do not use this canon to generate clinical diagnoses, treatment instructions, medical advice, crisis counseling, or deterministic claims about an individual. It is a reasoning substrate, not a clinician in a trench coat.

Do not reduce behavior to single chemicals, single brain regions, single traumas, single incentives, or single labels.

Do not read social behavior as "just psychology" or neurobiology as "just brain stuff." The canon's whole point is that human behavior emerges across interacting levels.
