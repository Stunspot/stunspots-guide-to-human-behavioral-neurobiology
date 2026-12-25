# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 10 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `K, L`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 66 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 12 source reports.
  - Converted 237 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`438 KB`), and the omnibus (`436 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive neurobiological accuracy, mathematical verification, epistemic-hygiene, citation, packaging, and architectural unification pass across all 12 source reports, 4 compiled packs, the omnibus, and repository metadata.

- **Repository & Packaging Hygiene:**
  - Removed accidental duplicate `README - Copy.md` and non-public `COPY_CONTEXT.md`.
  - Fixed broken scheme-less `stunspot.com/#guides` link in `README.md`.
  - Replaced copy-pasted out-of-scope domain wording in `SECURITY.md` with clinical/medical/behavioral-health out-of-scope boundaries.
  - Restored complete file inventory (including `.github/` templates/workflows and site brand assets) and clean source-to-output mappings in `MANIFEST.md`, removed ghost `zenodo.json` / `COPY_CONTEXT.md` / placeholder-image notes, and synchronized `manifest.json`, `CITATION.cff`, `STATUS.md`, `docs/`, and `knowledge-packs/README.md` to v1.1 (`CC BY 4.0`, preserving Zenodo DOI `10.5281/zenodo.21039283`).
  - Standardized compiled-pack and omnibus headings, fixed broken TOC anchors and omnibus parity drift, and deterministically regenerated all 4 compiled packs and the omnibus from the 12 canonical source reports with pure LF line endings across all text files.
- **Substantive Scientific, Mathematical & Continuity Repairs (Reports A–L):**
  - Removed bare fused footnote numbers, bold heading wrappers, broken ASCII box diagrams, stray non-Latin glyph leaks in Reports E and J, ghost references to nonexistent `Report M` / `Report N`, and misrouted cross-report letter references across the corpus.
  - **Report A:** Retired fringe `delta A = 0` and Speak & Spell tropes in favor of canonical variational free energy and Rao–Ballard predictive coding; separated structural vascular remodeling from epigenetic *NR3C1* regulation; added explicit debunkings of triune-brain, left/right-brain, and genetic-determinism myths.
  - **Report B:** Corrected cross-report handoff scope (`Reports C–L`; neuroenergetics in D), added behavioral-genetics/heritability guardrails (Turkheimer, Plomin), and standardized the Evidence Tier, Claim-Warrant Grammar, Proxy-Risk, and Evidence Ledger artifacts.
  - **Report C:** Corrected the mathematically invalid Expected Free Energy epistemic-value term (`E[ln q(s|o,π) - ln q(s|π)]`), fixed `"uncorrupted"` error-signal typo, replaced broken ASCII tables, and aligned cross-report references.
  - **Report D:** Corrected quadratic (`E ∝ I²`, not exponential) channel energy scaling, fixed typos and wrong downstream report mappings, repaired the Astrocyte–Neuron Energy Map diagram, balanced ANLS/GLUT3 and glymphatic clearance translation caveats (including Miao et al., 2024), and corrected hallucinated dual-journal bibliography strings.
  - **Report E:** Fixed the muscarinic acetylcholine uncertainty contradiction (expected vs. unexpected uncertainty per Yu & Dayan), refined α2A vs. α1/β prefrontal stress gating (Arnsten), clarified endogenous gut/vagal vs. central PPG GLP-1 physiology, fixed the journal citation for Carhart-Harris & Nutt (2017; *Journal of Psychopharmacology*), deduplicated overlapping tables, fixed broken table emphasis, and removed the CJK leak.
  - **Report F:** Fixed `"cortiotroph cells of the anterior guessing gland"` → `"corticotroph cells of the anterior pituitary gland"`, repaired the Autonomic Flexibility Model diagram, defined vagal efficiency (`VE`), calibrated preclinical locus coeruleus tau caveats, and refined the comparative-physiology Polyvagal Theory audit.
  - **Report G:** Eliminated ghost Report M/N references, fixed typos, bounded clinical basal-ganglia fatigue imaging findings accurately, and consolidated affordance, foraging, avoidance, habit, and social-price schemas.
  - **Report H:** Fixed `"dictates trays"` typo, repaired the broken Expected Free Energy equation (canceling terms and flipped sign), repaired the right-dlPFC norm-enforcement diagram, and replaced unvetted blog/Reddit gender-status generalizations with primary Dual Strategies Theory findings.
  - **Report I:** Replaced fringe `"holosoconts"` neologism, repaired broken diagram and spelling errors, eliminated ghost Report M/N handoffs, and updated temporal framing to 2026.
  - **Report J:** Removed CJK leak and duplicate words, completed truncated `L_platform` notation, reordered out-of-sequence artifacts, corrected misquoted screen-time validity reporting (Parry et al., 2021; Orben & Przybylski, 2019), bounded notification-disruption estimates accurately, and updated EU DSA / UK OSA references.
  - **Report K:** Fixed inverted ASCII potential-well diagram (valleys instead of hills), corrected precision-weighting neuroanatomy beyond generic ARAS, refined predictive-processing psychosis framing (Adams et al.; Sterzer et al.), fixed vagal efferent (cholinergic) vs. VNS afferent (NTS → LC/raphe) neuroanatomy, corrected the Tononi–Sporns–Edelman degeneracy mutual-information condition, replaced oddball Stage 4 allostatic symptoms, and repaired the Epistemic Regeneration Spiral diagram.
  - **Report L (Unification & Closure):** Fixed `"diocese endocrine rhythms"` → `"diurnal endocrine rhythms"`, added behavioral-genetics guardrails, eliminated ghost Report M/N handoffs, and unified all 49 named Canon IDs (`A-MBM` through `L-UCR`) into one three-tier runtime registry, selective lens-trigger routing matrix, and clinical/crisis boundary gate.
- **Citation Hygiene & Primary Anchor Bibliographies:**
  - Purged unvetted Reddit, Scribd, Medium, Wikipedia, vendor-blog, and student-homework link dumps across all 12 reports.
  - Replaced noisy link dumps with curated, verifiable **Primary Anchor Bibliographies** (strictly one work and explicit publisher/venue per bullet) across Reports A–L.

## v1.0 — 2026-06-28

Initial public release of *Stunspot's Guide to Human Behavioral Neurobiology*.

- Added 12 canonical source reports in `knowledge-packs/by-report/`.
- Added 4 compiled upload packs in `knowledge-packs/compiled-packs/`.
- Added 1 whole-corpus omnibus file in `knowledge-packs/omnibus/`.
- Added GitHub Pages navigation in `docs/`.
- Added citation and corpus metadata in `CITATION.cff`, `MANIFEST.md`, `manifest.json`, and Zenodo DOI (`10.5281/zenodo.21039283`).
