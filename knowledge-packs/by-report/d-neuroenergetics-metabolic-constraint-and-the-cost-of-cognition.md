---
type: Reference
title: "D. Neuroenergetics, Metabolic Constraint, and the Cost of Cognition"
description: "The metabolic ledger: cognitive control, fatigue, neural energy demand, local resource limits, and recovery debt as hard constraints on behavior."
tags:
  - behavioral-neurobiology
  - adaptive-regulation
  - neuroenergetics
  - metabolic
  - constraint
  - cost
  - d-nel
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-mbm
    resource: "/a-field-ontology-levels-of-analysis-and-causal-boundaries.md"
    title: "A. Field Ontology, Levels of Analysis, and Causal Boundaries"
  - id: canon-b-evm
    resource: "/b-operational-epistemology-evidence-tiers-and-causal-humility.md"
    title: "B. Operational Epistemology, Evidence Tiers, and Causal Humility"
  - id: canon-c-pcl
    resource: "/c-predictive-processing-active-inference-and-allostatic-control.md"
    title: "C. Predictive Processing, Active Inference, and Allostatic Control"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039283"
    title: "Stunspot's Guide to Human Behavioral Neurobiology (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report D (28 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Human Behavioral Neurobiology"
x-cd-canon-version: "1.2"
x-cd-report-code: "D"
x-cd-artifact-id: "D-NEL"
x-cd-volume: "Volume 1. A-D — Foundations of Adaptive Regulation"
---
# D. Neuroenergetics, Metabolic Constraint, and the Cost of Cognition

## 1. Abstract

This report establishes the **metabolic ledger** completing Volume 1 of *Stunspot's Guide to Human Behavioral Neurobiology*. Every stage of the predictive and allostatic engine introduced in [Report C](./c-predictive-processing-active-inference-and-allostatic-control.md)—sensory coding, precision weighting, active inhibition, working memory, planning, social monitoring, and model updating—must be financed out of finite neural and systemic bioenergetic infrastructure. Report D maps biophysical cortical energy budgets, neuron–glia–vasculature fuel logistics, mitochondrial quality limits, the Expected Value of Control (EVC), sleep-linked restoration, and social/environmental cognitive subsidies, delivering four reusable operational artifacts (`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`).

---

## 2. Executive Orientation

Folk psychology and productivity culture treat self-control, patience, emotional restraint, and long-horizon planning as morally graded acts of free willpower—while pop biohacking swings to the opposite caricature, blaming everyday sluggishness on a drained "glucose willpower tank" or defective individual mitochondria.

Systems neurobiology dismantles both caricatures. **Cognition is energy-constrained control.** Attention, inhibition, working memory, planning, and social calibration carry real thermodynamic and opportunity costs. When vascular delivery, astrocytic glycogen buffering, sleep restoration, systemic metabolic signaling, or social/environmental scaffolding is constrained, organisms rationally shift their **policy economy** toward cheaper, shorter-horizon, more habitual, or externally scaffolded behaviors. That shift is protective resource allocation under constraint—not character decay.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

This report inherits [Report A](./a-field-ontology-levels-of-analysis-and-causal-boundaries.md)'s embodied multi-scale ontology (`A-MBM`, `A-CLG`) and [Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s evidence-tier and proxy-risk discipline (`B-EVM`, `B-CWG`, `B-PRX`). It directly prices the predictive control engine of [Report C](./c-predictive-processing-active-inference-and-allostatic-control.md) (`C-PCL`) through a six-stage bioenergetic dependency chain:

```text
Energy Supply ──► Local Allocation ──► Control Cost ──► Fatigue Signaling ──► Policy Economy ──► Recovery / Debt
```

**Foundational Thesis:** Attention, inhibition, working memory, patience, planning, emotional regulation, social monitoring, and model updating are metabolically and computationally costly control operations supported by distributed neuroenergetic infrastructure. Under constrained fuel logistics, impaired sleep restoration, systemic inflammation, or high environmental cognitive taxes, organisms adaptively narrow toward lower-cost, shorter-horizon, or externally scaffolded policies.

---

## 4. Biophysical Brain Energy Budgets and Wiring Economics

Although the adult human brain constitutes roughly 2% of body mass, it accounts for approximately **20% of resting whole-body energy consumption**, relying overwhelmingly on continuous oxidative metabolism of glucose to generate adenosine triphosphate (ATP) while storing minimal local reserve.

Bottom-up biophysical energy audits of mammalian cortical grey matter (Attwell & Laughlin, 2001; Harris, Jolivet, & Attwell, 2012) show that **signaling dominates over housekeeping**:

- **Postsynaptic Ion Fluxes (~50% of signaling budget):** Glutamatergic receptor currents admit `Na+` and `Ca2+` that must be continuously extruded via the `Na+/K+-ATPase` pump.
- **Action Potential Propagation (~21%):** Restoring axonal ionic gradients after spiking.
- **Resting Potential Maintenance (~20%):** Sustaining baseline membrane polarization across neurons and glia.
- **Presynaptic Release & Vesicular Recycling (~9%):** Transmitter cycling and `Ca2+` clearance.

Because neural communication consumes roughly an order of magnitude more energy than local computation (Levy & Calvert, 2021 estimate ~35-fold communication-to-computation ratio in cortical wiring), evolution enforces **sparse distributed coding** (typically fewer than ~15% of cortical neurons simultaneously active) and energy-efficient synaptic transmission optimizing bits per joule rather than raw bit rate. Crucially, metabolic expenditure scales **quadratically (non-linearly)** with neural information capacity (`E ∝ I²`): achieving a 5-fold increase in information capacity demands roughly a **25-fold increase in energy cost** (Laughlin et al., 1998; Niven, Anderson, & Laughlin, 2007; Sterling & Laughlin, 2015). High-resolution, sustained precision control therefore hits steep biophysical cost walls rapidly.

---

## 5. Neuron–Glia Energy Logistics and Mitochondrial Ceilings

Neurons depend on an integrated **neurovascular unit** (endothelial cells, pericytes, smooth muscle, astrocytes, microglia) matching local blood flow to transient synaptic demand.

### Astrocyte–Neuron Energy Logistics (ANLS, NALS, and AMLS)

Under the **Astrocyte–Neuron Lactate Shuttle (ANLS)** hypothesis (Pellerin & Magistretti, 1994), astrocytic sodium-coupled glutamate transporters (`EAAT1/2`) clear synaptic glutamate along with `3 Na+` ions, activating astrocytic `Na+/K+-ATPase`, accelerating aerobic glycolysis, and exporting lactate via `MCT1/4` to neurons (`MCT2`) for oxidative phosphorylation. Because quantitative imaging and modeling also support substantial direct neuronal glucose uptake via `GLUT3` (Dienel, 2012; Bak & Walls, 2018), the exact baseline fraction of shuttled lactate versus direct neuronal glucose oxidation remains an active empirical debate (**Moderate Confidence** for baseline flux ratios).

There is **High Confidence**, however, on two functional anchors:
1. **Astrocytic Glycogen Buffering:** Astrocytes store virtually the brain's entire local carbohydrate reserve as glycogen, rapidly mobilizing glycogenolysis during intense neural demand or noradrenergic surges to sustain synaptic function when immediate vascular supply lags (Brown & Ransom, 2007).
2. **Inflammatory Re-Routing (AMLS Shift):** During sustained neuroinflammation, glial metabolism shifts toward activated microglia (fueling immune defense and reactive oxygen species generation), taxing neuronal metabolic support and elevating local control costs.

### Mitochondrial Dynamics and Anti-Biohacking Guardrails

Neuronal oxidative phosphorylation relies on balanced **mitochondrial dynamics**—fission (mediated by `DRP1`) and fusion (mediated by `MFN2` and `OPA1`)—to maintain organelle quality, ATP output, and trafficking to high-demand dendritic spines and axon terminals. Under severe chronic neuroinflammation, oxidative stress, or neurodegenerative pathology, hyper-fission, `Ca2+` overload, impaired mitophagy, and leaked mitochondrial DNA (`mtDNA`, acting as sterile inflammatory DAMPs) drive vicious cellular decline.

**Overclaim Guardrail (`B-CWG`):** Mitochondrial bioenergetics set *cellular work-capacity ceilings*, especially in inherited mitochondrial disease, neurodegeneration, and chronic allostatic overload. They do **not** map one-to-one onto daily willpower, personality, or life purpose—reject biohacking tropes treating mitochondria as a simple consumer "motivation dial."

---

## 6. Active Inhibition, Effort Valuation, and the Retirement of Literal "Ego Depletion"

### Inhibition Is Metabolically Active

Suppressing a prepotent impulse, overriding a strong prior, or masking emotional expression is **not** a passive pause. Top-down prefrontal modulation recruits GABAergic interneurons whose `GABA-A`-mediated `Cl-` influx hyperpolarizes target neurons; maintaining chloride gradients requires continuous ATP-financed extrusion (via `KCC2` and `Na+/K+-ATPase`). Sustained demanding suppression degrades conflict-monitoring efficiency—indexed in EEG studies by attenuation of the anterior cingulate **error-related negativity (ERN)** (Inzlicht & Gutsell, 2007).

### Retiring the "Willpower = Blood Glucose" Myth

Legacy social psychology framed self-control as **ego depletion**—literally draining a finite pool of circulating blood glucose replenished by sugary drinks. Pre-registered multi-lab replication projects (Hagger et al., 2016) and metabolic critiques (Kurzban, 2010) dismantled literal systemic glucose depletion during brief self-control tasks.

Contemporary cognitive neuroscience replaces the empty-tank myth with two formal cost-valuation frameworks:

- **Expected Value of Control (EVC; Shenhav, Botvinick, & Cohen, 2013):** Dorsal anterior cingulate cortex (dACC) and connected networks compute the net subjective value (`SV`) of allocating control vector `u`:

```text
SV(u) = P(Outcome | u) · V(Outcome) - C(u)
```

where `C(u)` penalizes both metabolic/computational load and **opportunity cost**—the value of alternative goals sacrificed by tying up limited prefrontal capacity.
- **Opportunity-Cost & Shifting-Priorities Models (Kurzban et al., 2013; Inzlicht & Schmeichel, 2012; Westbrook & Braver, 2015):** Because high-control model-based planning occupies scarce bandwidth, prolonged low-payoff exertion raises perceived opportunity cost. In reinforcement learning, tonic dopamine tracks the environment's long-run average reward rate (`R`), pricing the opportunity cost of slow deliberation (Niv et al., 2007). **Cognitive fatigue** thus functions primarily as an adaptive valuation signal shifting behavior from costly model-based deliberation toward lower-cost habits or restorative alternatives—not as a literal empty gas tank.

---

## 7. Sleep Restoration, Peripheral Metabolism, and Social Energy Scaffolding

### Sleep as Daily Neuroenergetic Reset

Sleep timing follows the **Two-Process Model** (Borbély, 1982; Borbély et al., 2016): homeostatic sleep pressure (**Process S**, linked to waking extracellular adenosine accumulation) interacts with endogenous circadian gating (**Process C**, driven by the suprachiasmatic nucleus). Deep slow-wave sleep (**N3 / SWS**) supports three core restorative functions:
1. **Synaptic Homeostasis (SHY; Tononi & Cirelli, 2014):** Global down-scaling of waking synaptic potentiation reduces next-day resting ATP demand and restores signal-to-noise learning capacity.
2. **Astrocytic Glycogen Replenishment:** Reduced waking excitatory load enables glial energy buffer rebuilding.
3. **Metabolite Clearance (Glymphatic System & Translation Caveats):** In rodent two-photon imaging, noradrenergic withdrawal during SWS expands interstitial space (~60%), facilitating `AQP4`-dependent convective CSF–ISF flushing of solutes including amyloid-β and tau (Xie et al., 2013; Nedergaard & Goldman, 2020). **Epistemic Caveat (`B-PRX`):** Direct invasive clearance measurement is rarely possible in healthy humans; human evidence relies heavily on indirect proxies (such as DTI-ALPS or CSF flow imaging), and recent rodent findings debate the exact magnitude and convective-vs-diffusive balance of sleep-dependent clearance (Miao et al., 2024). Avoid pop headlines claiming one poor night "poisons the brain."

### Peripheral Metabolism & Social Energy Scaffolding

Central energetics remain tightly coupled to peripheral physiology: while glucose enters the brain mainly via insulin-independent `GLUT1/GLUT3`, central insulin receptors in hypothalamus, hippocampus, and cortex regulate synaptic plasticity, and systemic **insulin resistance**, microvascular small-vessel disease, anemia, or hypoxia lower the effective bioenergetic ceiling. Gut and adipose hormones—leptin, ghrelin, and GLP-1—directly recalibrate central effort-discounting circuits (deepened in [Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)).

Outside the skin, **Social Baseline Theory** (Coan & Sbarra, 2015) and the **economy of action** demonstrate that trusted social partners and well-designed environments act as real **bioenergetic subsidies**: reliable companionship lowers prefrontal threat vigilance and reduces perceived effort cost (with experimental caveats regarding demand characteristics in visual slant studies; Durgin et al., 2009), so social resources operate functionally alongside internal metabolic reserves.

---

## 8. Mechanism / Model / Metaphor Audit of Metabolic Tropes

| Concept / Trope | Scientific Status | Valid Explanatory Use | Common Abuse Pattern | Market / Field Driver |
|---|---|---|---|---|
| **"Willpower is Glucose"** | **Contraindicated / Misleading** | None for brief cognitive tasks | Claiming candy restores moral self-control | Legacy textbook inertia; snack marketing |
| **Astrocyte–Neuron Lactate Shuttle (ANLS)** | **Moderate Confidence / Active Debate** | Explains glial-neuronal coupling and glycogen support | Treated as uncontested exclusive fuel route, ignoring direct neuronal GLUT3 uptake | Subfield modeling rivalries |
| **"Mitochondria Explain Laziness"** | **Contraindicated / Misleading** | Cellular ceilings in clinical mitochondrial/neurodegenerative disease | Blaming ordinary motivation shifts on consumer organelle hacks | Biohacking & supplement markets |
| **"Sleep Washes Brain Toxins"** | **Moderate Confidence / Stylized Metaphor** | Broadly illustrates SWS metabolic maintenance and glymphatic research | Claiming one bad night causes permanent toxic dementia | Consumer sleep-tracker anxiety marketing |
| **Fatigue = Empty Fuel Tank** | **Contraindicated / Misleading** | Extreme peripheral muscular exhaustion or starvation only | Ignoring opportunity-cost valuation and immune/sleep signals | Productivity-hustle "refuel and push" tropes |
| **"Adrenal Fatigue"** | **Contraindicated / Misleading** | None (unrecognized non-existent condition; Cadegiani & Kater, 2016) | Reducing chronic burnout/HPA dysregulation to exhausted adrenal glands | Alternative wellness testing & supplements |
| **"Dopamine Depletion"** | **Contraindicated / Misleading** | Severe clinical states (e.g., Parkinson's disease, acute stimulant withdrawal) | Claiming phone scrolling literally empties brain dopamine tanks | "Dopamine detox" coaching culture |
| **Ketosis = Universal Brain Upgrade** | **Low Confidence / Context-Specific** | Therapeutic ketogenic diet in refractory epilepsy; starvation adaptation | Claiming exogenous ketones universally raise healthy human IQ | Diet & exogenous-ketone supplement branding |

---

## 9. Reusable Core Operational Artifacts (`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`)

### Artifact `D-NEL`: Neuroenergetic Ledger & Astrocyte–Neuron Energy Map

```text
[Presynaptic Glutamate Release]
              │
              ▼
[Astrocytic Uptake (EAAT1/2: 3 Na+ / Glu)] ──► [Astrocytic Na+/K+-ATPase Activation]
              │                                               │
              ▼                                               ▼
[Astrocytic Glycogen Buffer] ──(High Demand / NE)──► [Astrocytic Aerobic Glycolysis]
                                                              │
                                                              ▼
                                           [Extracellular Lactate Pool (MCT1/4)]
                                                    │                    │
                                   (Normal Support) ▼                    ▼ (Chronic Neuroinflammation)
                             [Neuronal Uptake (MCT2) & OxPhos]   [AMLS Shunt to Activated Microglia]
```

| Cognitive / Control Operation | Energetic Cost Profile | Primary Support Infrastructure | Common Proxies | Primary Failure Mode | Confidence | Later-Report Link |
|---|---|---|---|---|---|---|
| **Sensory Processing** | Low–Moderate; sparse distributed coding | Neurovascular coupling, GLUT1/3, Na+/K+-ATPase | Regional BOLD, oxygen extraction | Sensory lag, overload | **High** | [Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) (Digital Attention) |
| **High-Precision Attention** | Moderate–Heavy; sustained neuromodulatory gain | LC-NE, basal forebrain ACh, GABAergic noise suppression | Alpha suppression, pupillometry | Salience capture, fragmentation | **High** | [Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) & [Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) |
| **Working Memory** | Heavy; continuous recurrent excitation | Frontostriatal loops, astrocytic glycogen, monoamines | N-back accuracy, PFC BOLD | Task-set dropout, omissions | **High** | [Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) & [Report L](./l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md) |
| **Response Inhibition** | Heavy; active hyperpolarization & ion pumping | PFC–subthalamic circuits, GABA-A, KCC2 pumps | Stop-signal RT, EEG ERN attenuation | Prepotent impulse release | **High** | [Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) & [Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) |
| **Task Switching** | Moderate–Heavy; repeated prior reconfiguration | Frontoparietal control network, monoamines | Switch-cost latency, post-switch errors | Cognitive perseveration | **High** | [Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) & [Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) |
| **Model-Based Planning** | Severe; multi-step branching simulation | Prefrontal–hippocampal circuits, episodic retrieval | Two-step RL tasks, horizon tasks | Collapse into model-free habit | **High** | [Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) (Decision Ecology) |
| **Emotion Regulation** | Heavy; sustained subcortical modulation | vmPFC/dlPFC–amygdala circuits, vagal gating | HRV, corrugator EMG, reappraisal tasks | Irritability, affective lability | **High** | [Report F](./f-stress-sleep-immunity-and-autonomic-state-dynamics.md) & [Report H](./h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) |
| **Social Monitoring** | Heavy; mentalizing and hierarchy tracking | DMN, TPJ/mPFC networks, social neuropeptides | Mentalizing tasks, social tracking latency | Stereotyping, social withdrawal | **Moderate** | [Report H](./h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) (Social Regulation) |
| **Threat Vigilance** | Severe multi-system burden; chronic HPA/SAM drive | Amygdala–hypothalamic–brainstem loops | EDA, flattened diurnal cortisol | Hypervigilance lock, exhaustion | **High** | [Report F](./f-stress-sleep-immunity-and-autonomic-state-dynamics.md) & [Report K](./k-feedback-loops-phase-transitions-and-systemic-failure-modes.md) |
| **Digital Alert Recovery** | Low single cost; severe compounding switch tax | Frontoparietal re-orienting + salience networks | Check frequency, resumption lag | Chronic attention fragmentation | **Moderate** | [Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) (Digital Ecologies) |
| **Model Updating** | Moderate–Heavy; error integration & plasticity | NMDA signaling, cortical remodeling | MMN, post-error updating rates | Prior rigidity, confirmation lock | **Moderate** | [Report I](./i-culture-narrative-ideology-and-collective-prediction-systems.md) & [Report K](./k-feedback-loops-phase-transitions-and-systemic-failure-modes.md) |
| **Sleep Restoration** | Coordinated daily reset policy | N3 slow oscillations, NE withdrawal, glycogen rebuild | PSG delta power, actigraphy | Recovery debt, executive collapse | **High** | [Report F](./f-stress-sleep-immunity-and-autonomic-state-dynamics.md) (Sleep & Immunity) |

#### Metabolic Constraint Cascade

1. **Energy Supply Disruption** (sleep debt, insulin resistance, inflammation, hypoxia) → brain-fog phenotype, reduced vigor.
2. **Precision Degradation** → vulnerability to bottom-up salience capture and distraction (**[Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)**).
3. **Inhibition Failure** → attenuated conflict monitoring (ERN), impulse breakthrough (**[Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md)**).
4. **Policy Narrowing** → protective shift from model-based planning to model-free habits and short horizons (**[Report G](./g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md)**, **[Report K](./k-feedback-loops-phase-transitions-and-systemic-failure-modes.md)**).
5. **Allostatic Cost & Baseline Shift** → sustained HPA/SAM mobilization, flattened diurnal cortisol, mitochondrial strain (**[Report F](./f-stress-sleep-immunity-and-autonomic-state-dynamics.md)**, **[Report K](./k-feedback-loops-phase-transitions-and-systemic-failure-modes.md)**).
6. **Recovery or Structural Debt** → ecological subsidies permit recovery; unbuffered continuation consolidates burnout/allostatic overload (**[Report L](./l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md)**).

---

### Artifact `D-CCS`: Cognitive Cost Stack & Control Cost Matrix

```text
┌────────────────────────────────────────────────────────┐
│           Layer 8: Baseline Recalibration              │  (Highest structural & metabolic investment)
├────────────────────────────────────────────────────────┤
│             Layer 7: Emotion Regulation                │
├────────────────────────────────────────────────────────┤
│             Layer 6: Social Monitoring                 │
├────────────────────────────────────────────────────────┤
│               Layer 5: Model-Based Planning            │
├────────────────────────────────────────────────────────┤
│                 Layer 4: Working Memory                │
├────────────────────────────────────────────────────────┤
│                Layer 3: Active Inhibition              │
├────────────────────────────────────────────────────────┤
│              Layer 2: Precision Attention              │
├────────────────────────────────────────────────────────┤
│             Layer 1: Sparse Sensory Coding             │  (Most metabolically optimized)
└────────────────────────────────────────────────────────┘
```

| Control Operation | Energetic / Precision Demand | Typical Environmental Tax | Cheap Substitute Policy | Restoration / Scaffold Option | Epistemic Caveat |
|---|---|---|---|---|---|
| **Attention** | Moderate–Heavy; steep gain tuning | Notifications, visual clutter, alert flicker | Bottom-up salience capture, passive scrolling | Quiet single-task spaces, notification batching | Task scores confound motivation with raw capacity |
| **Inhibition** | Heavy; sustained GABAergic suppression | Ubiquitous tempting cues, frictionless traps | Immediate impulse or automated habit | Pre-commitment, cue removal, option pruning | Lab inhibition tests show modest test–retest stability |
| **Task Switching** | Moderate–Heavy; prior reloading | Multitasking workflows, open-office noise | Cognitive perseveration | Time-blocking, asynchronous defaults | Brief lab switch costs understate all-day compounding |
| **Patience** | Heavy; sustained future valuation | Instant-delivery feeds, institutional volatility | Short-horizon exit or immediate relief | Escrow/commitments, predictable timelines | Confounded by baseline trust and material security |
| **Planning** | Severe; branching forward simulation | Economic precarity, chaotic rules | Model-free habits, binary heuristics | External checklists, shared planning tools | Hard to separate from prior reinforcement history |
| **Emotion Suppression** | Heavy; sustained expressive masking | Hostile surveillance, punitive hierarchies | Emotional outbursts, somatic dissociation | Safe co-regulation, boundary protection | Heavily reliant on self-report or noisy facial proxies |
| **Social Monitoring** | Heavy; multi-agent mentalizing | Shifting alliances, context-collapsed feeds | Tribal stereotypes, social retreat | Stable high-trust small cohorts, clear norms | Lab mentalizing poorly captures real relationship load |
| **Ambiguity Tolerance** | Heavy; holding rival models open | Polarized outrage feeds, unclear mandates | Premature certainty, dogmatic scripts | Explicit decision protocols, transparent rules | Interacts strongly with developmental threat priors |
| **Long-Horizon Goals** | Heavy; months-long prior protection | Financial crisis, constant disruptions | Immediate comfort-seeking, doomscrolling | External milestones, accountable peer pacing | Vulnerable to unmodeled macro life shocks |

---

### Artifact `D-FAT`: Fatigue Differentiation Table

Fatigue is a **degenerate phenotype**: identical exhaustion feelings and reduced output arise from radically distinct mechanisms that demand different interpretations.

| Fatigue Variant | Primary Mechanism | Evidence Type | Typical Proxies | Distinguishing Feature | Common Misinterpretation | Ethical Caution |
|---|---|---|---|---|---|---|
| **Peripheral Physical Fatigue** | Muscle glycogen depletion, `H+` / metabolite buildup | Direct exercise physiology | Blood lactate, power drop, EMG shift | Motor output drops while cognition stays intact | Confused with central/cognitive fatigue | Overriding risks musculoskeletal injury |
| **Central Motor Fatigue** | Altered central motor drive along corticospinal tracts | Human/animal neurophysiology | Twitch interpolation voluntary activation | Involuntary motor drive drop despite effort | Labeled psychological weakness | Hard protective limit against thermal/organ injury |
| **Cognitive Fatigue** | Rising EVC opportunity cost, prefrontal adenosine/glutamate shifts, ERN drop | EEG/fMRI + computational RL | ERN attenuation, RT variability, effort discounting | Aversion to mental effort while basic motor acts work | Treated as literal empty blood-sugar tank | Ignoring motivation/meaning structure misses real levers |
| **Sleepiness** | Homeostatic Process S (adenosine) + circadian Process C | Polysomnography & chronobiology | EEG slow-wave propensity, microsleeps, PVT lapses | Heavy eyelids, involuntary microsleeps, diurnal cycle | Masked with stimulants as "boredom" | Severe accident/safety hazard |
| **Sickness Behavior** | Cytokines (IL-1β, IL-6, TNF-α) retuning basal ganglia & hypothalamus | Mechanistic animal + human clinical | Elevated CRP/IL-6, fever, hyperalgesia | Accompanied by fever, aches, anorexia, withdrawal | Misread as clinical depression or laziness | Pushing through impairs host immune defense |
| **Inflammatory Malaise** | Chronic low-grade inflammation dampening striatal dopamine | Clinical immunology + neuroimaging | hs-CRP, cytokine panels, effort tasks | Persistent flatness surviving sleep without acute fever | Dismissed as poor attitude or low grit | Pep talks fail when systemic inflammation persists |
| **Motivational Fatigue** | Low EVC due to poor payoff or high opportunity cost | Computational RL + valuation fMRI | Effort-discounting task shifts | Lifts rapidly when high-value/meaningful task appears | Moralized as character laziness | Reflects rational policy economy, not defect |
| **Burnout-Like Overload** | Chronic HPA/autonomic strain, sleep loss, recovery debt | Longitudinal cohort + endocrine assays | Flattened cortisol slope, suppressed HRV | Multi-month resistance to weekend rest; cynicism | Treated as minor fatigue solved by a wellness app | Returning unchanged to toxic niche causes relapse |
| **Learned Low Policy Confidence** | Priors predicting personal actions cannot improve outcomes | Computational RL / learned helplessness | Broad behavioral passivity despite reserves | Persists even when energy and rewards exist | Reduced to single chemical shortage | Requires credible agency and small verifiable wins |
| **Chronic Illness / Post-Exertional Fatigue** | Multi-system bioenergetic, autonomic, or neuroimmune dysfunction | Clinical cohorts & cardiopulmonary testing | Post-exertional malaise (PEM), delayed crashes | Delayed 12–48h crashes after minor exertion | Dismissed as psychological resistance | Forced graded exertion can cause lasting harm |

---

### Artifact `D-RST`: Restoration Architecture, Ecological Energy Scaffolds & Proxy-Risk Table

#### Restoration Vectors

| Restorative Vector | Primary Function | Confidence | Timescale | Overclaim Risk | Boundary Condition |
|---|---|---|---|---|---|
| **Sleep (N3 + REM)** | Synaptic down-scaling, glycogen rebuild, clearance, affective recalibration | **High** | Nightly (7–9 h typical adult window) | Treating consumer sleep scores as clinical PSG | Excess sleep cannot erase chronic daytime illness or toxicity |
| **Waking Quiescence** | Brief pause in executive load; short-term adenosine/task reset | **Moderate** | 10–20 min intervals | Cannot substitute for SWS structural repair | Fails if filled with scrolling or anxious rumination |
| **Low-Demand Spaces** | Removes active distractor filtering and inhibition costs | **High** | Hours to multi-day resets | Cannot cure systemic inflammatory or metabolic illness | Requires real escape from alerts and surveillance |
| **Play** | Low-penalty model exploration and repertoire expansion | **Moderate** | Weekly blocks | Forced "corporate fun" with evaluation destroys benefit | Collapses immediately under status judgment or shame |
| **Social Buffering** | Outsourcing threat vigilance; HPA attenuation (SBT) | **High** | Minutes to lifespan | Hostile or obligatory socializing *taxes* energy instead | Requires authentic trust and psychological safety |
| **Physical Exercise** | Vascular perfusion, insulin sensitivity, lactate signaling, neurotrophins | **High** | 30–60 min bouts to months | Overtraining accelerates allostatic load | Contraindicated in post-exertional malaise (PEM) cohorts |
| **Metabolic Stability** | Reliable fuel supply and preserved central insulin sensitivity | **High** | Daily to lifespan | "Brain-food" supplements cannot bypass sleep debt | Severe caloric restriction taxes executive control |
| **Environmental Scaffolding** | Offloading working memory & rules onto checklists, routines, clear interfaces | **High** | Daily to structural | Over-engineered productivity apps add new setup friction | Scaffolds must stay low-friction and legible |

#### Ecological Energy Scaffold Map: Subsidies vs. Taxes

- **Cognitive Subsidies (Lower Control Cost):** Predictable routines, trusted social partners, unambiguous rules, intuitive tools, shared labor, acoustic/visual calm, sleep-compatible schedules, physical safety, external memory aids, humane low-interruption interfaces.
- **Cognitive Taxes (Inflate Control Cost):** Role ambiguity, physical/social threat, constant interruption, continuous workplace surveillance, public shame, material scarcity, institutional instability, dark-pattern interfaces, interpersonal volatility, circadian/sleep disruption.

#### Neuroenergetic Proxy-Risk Summary

| Measurement Proxy | Common Overclaim | Valid Use | Required Triangulation |
|---|---|---|---|
| **Blood Glucose** | Immediate willpower gauge | Systemic glycemia / diabetes tracking | Long-term glycemic baselines (never brief mental-task willpower) |
| **Insulin / Lactate** | Direct real-time brain ATP or ANLS proof | Systemic metabolic risk / anaerobic threshold | Clinical metabolic panels or in vivo MRS |
| **BOLD fMRI / FDG-PET** | Exact energetic price of one moral choice | Regional perfusion / gross clinical hypometabolism | EEG, vascular baselines, arterial sampling |
| **HRV / Wearable Energy Scores** | Exact cellular ATP or daily willpower permission | Longitudinal autonomic/activity trends | Consistent circadian baselines, context & illness logs |
| **Consumer Sleep Trackers** | Clinical PSG or glymphatic wash score | Gross sleep timing & duration consistency | Clinical PSG validation and daytime symptom logs |
| **Pupillometry / RT** | Unconfounded measure of honesty or IQ | LC-arousal proxy, cognitive workload, sleepiness | Ambient luminance controls; speed–accuracy error rates |

---

## 10. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`D-NEL` / `D-CCS` / `D-FAT` / `D-RST`) |
|---|---|---|---|
| **Willpower Moralization** | Treating energy-constrained policy narrowing as weak character | "People who scroll instead of planning at 9 PM just lack self-discipline." | Apply `D-CCS` and `D-RST`: audit preceding control load, sleep debt, social taxes, and scaffold friction before judging motivation. |
| **Glucose-Tank Mythology** | Repeating debunked ego-depletion physiology | "Have a candy bar to refill your prefrontal willpower glucose." | Apply EVC / opportunity-cost models: distinguish motivational/valuation shifts from literal blood-sugar collapse. |
| **Monolithic Fatigue Collapse** | Treating all exhaustion as one single cause | "Tired all week? You just need more sleep (or more motivation)." | Run `D-FAT`: differentiate sleepiness, sickness behavior, inflammatory malaise, burnout overload, motivational fatigue, and PEM. |
| **Mitochondrial / Glymphatic Hype** | Translating cellular/rodent findings into consumer lifestyle absolutes | "Six hours of sleep leaves toxic amyloid buildup that ruins your mitochondria." | Apply [Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md) proxy discipline: note rodent-to-human translation boundaries and reserve mitochondrial pathology for real clinical/overload regimes. |
| **Ignoring Social & Structural Scaffolds** | Analyzing cognition inside a bare skull | "Just try harder to maintain working memory in a noisy, surveilled open office." | Apply `D-RST` Ecological Energy Scaffold Map: price environmental cognitive taxes and propose structural subsidies first. |

---

## 11. Assistant Imitation Patterns

### Pattern 1: Reframing Late-Day Decision Collapse Without Moralizing or Pseudo-Biology

- **Naive:** *"You can't focus after 4 PM because your brain burned through its willpower glucose—drink juice or build stronger discipline."*
- **Canon-Disciplined (`D-CCS`, `D-FAT`, `D-RST`):** *"Sustained decision-making, task switching, and interruption filtering accumulate high control costs and rising opportunity costs across the day—not a literal blood-glucose tank running dry. Under high prefrontal control load, the Expected Value of Control shifts policy selection toward low-effort defaults. High-leverage repairs change the cost structure: batch complex planning earlier in your circadian alertness peak, eliminate notification switching, and offload working memory onto external checklists."*

### Pattern 2: Differentiating Fatigue Before Recommending Action

- **Naive:** *"If you feel exhausted and unmotivated for weeks, push through with an intense workout routine to boost your mitochondria."*
- **Canon-Disciplined (`D-FAT`, `D-RST`, `B-CWG`):** *"Persistent exhaustion is a degenerate phenotype—it can reflect accumulated sleep debt, low-grade systemic inflammation, chronic burnout overload, low-payoff motivational fatigue, or post-exertional chronic illness. Pushing intense exertion can worsen recovery debt or trigger severe crashes in post-exertional conditions. Before recommending behavioral pushes, differentiate sleep timing, somatic symptoms, workload sustainability, and medical evaluation."*

---

## 12. Boundary Discipline: What Report D Owns vs. Later Reports

Report D owns the **metabolic ledger, cognitive control pricing, fatigue differentiation, and environmental energy scaffolding** (`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`). It closes **Volume 1 (Foundations of Adaptive Regulation)** and hands five core questions directly to **[Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)** (Volume 2): how noradrenergic transients mobilize astrocytic glycogen; how tonic dopamine balances reward rate against PFC control costs; how chronic glucocorticoids drive mitochondrial allostatic load; how social scaffolding enters central valuation; and how peripheral metabolic/immune hormones (GLP-1, leptin, ghrelin, insulin, cytokines) retune EVC and effort discounting.

---

## 13. Source Conflict and Debate Map

- **ANLS vs. Direct Neuronal Glucose Uptake:** Pellerin & Magistretti's ANLS model emphasizes astrocytic glycolysis supplying neuronal lactate; critics (Dienel, 2012; Bak & Walls, 2018) argue neurons directly import and oxidize substantial glucose via GLUT3 during activation. **Canon Position:** Preserve high-confidence astrocytic glycogen buffering and neurovascular coupling while treating exact resting ANLS flux ratios as actively debated (**Moderate Confidence**).
- **Sleep-Dependent Glymphatic Clearance Magnitude:** Xie et al. (2013) demonstrated marked sleep-linked interstitial expansion and convective clearance in mice; Miao et al. (2024) reported reduced rather than enhanced brain clearance during sleep/anesthesia under alternative dye-tracking protocols, renewing methodological debate. **Canon Position:** Preserve SWS synaptic down-scaling and restorative sleep physiology at **High Confidence**, while framing human glymphatic convective clearance at **Moderate Confidence** with explicit proxy caveats.
- **Embodied Hill-Slant Effects vs. Demand Characteristics:** Proffitt (2006) and Schnall et al. (2008) reported bioenergetic and social modulation of perceived hill steepness; Durgin et al. (2009) showed backpack effects can be heavily shaped by experimental demand characteristics. **Canon Position:** Treat Social Baseline Theory's neural/autonomic threat-buffering evidence at **High Confidence** while keeping perceptual hill-slant demonstrations explicitly bounded at **Moderate Confidence**.

---

## 14. Doctrine Capsule

1. Cognition is **energy-constrained control** (`D-NEL`): postsynaptic signaling dominates cortical ATP use, and metabolic expenditure scales quadratically with neural information capacity (`E ∝ I²`).
2. **Inhibition is active work**, not a passive pause—sustained suppression taxes GABAergic and conflict-monitoring systems.
3. Retire literal **"willpower = blood glucose"** depletion; model cognitive effort through **Expected Value of Control (EVC)** and **opportunity cost**.
4. Treat **fatigue as a degenerate regulatory signal** (`D-FAT`)—never collapse sleepiness, sickness behavior, inflammation, motivational shifts, burnout, and post-exertional illness into one label.
5. **Astrocytic glycogen** is the brain's key local rapid energy buffer; keep ANLS baseline ratios and human glymphatic proxies honestly scoped.
6. Reject **"adrenal fatigue"** and **"mitochondrial laziness"** biohacking tropes; keep organelle limits grounded in real clinical/overload physiology.
7. Price **ecological cognitive subsidies and taxes** (`D-CCS`, `D-RST`): trusted people, clear rules, quiet spaces, and good tools are genuine bioenergetic infrastructure.
8. When energy budgets contract, shifting toward shorter horizons and habits is **protective policy economy**, not moral failure.

---

## 15. What Report D Gives the Canon

Report D completes **Volume 1** by attaching a rigorous biophysical price tag (`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`) to every operation of [Report C](./c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive control engine. Volume 2 now opens with **[Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)**, mapping the chemical tuning-board—neuromodulators, neuropeptides, endocrine hormones, and cytokines—that dynamically shifts those energetic and predictive parameters in real time.

---

## Primary Anchor Bibliography

- Attwell, D., & Laughlin, S. B. (2001). "An Energy Budget for Signaling in the Grey Matter of the Brain." *Journal of Cerebral Blood Flow & Metabolism*, 21(10), 1133–1145.
- Harris, J. J., Jolivet, R., & Attwell, D. (2012). "Synaptic Energy Use and Supply." *Neuron*, 75(5), 762–777.
- Laughlin, S. B., de Ruyter van Steveninck, R. R., & Anderson, J. C. (1998). "The Metabolic Cost of Neural Information." *Nature Neuroscience*, 1(1), 36–41.
- Niven, J. E., Anderson, J. C., & Laughlin, S. B. (2007). "Fly Photoreceptors Demonstrate Energy-Information Trade-Offs in Neural Coding." *PLOS Biology*, 5(4), e116.
- Sterling, P., & Laughlin, S. (2015). *Principles of Neural Design*. MIT Press.
- Levy, W. B., & Calvert, V. G. (2021). "Communication Consumes 35 Times More Energy than Computation in the Human Cortex, but Both Costs Are Needed to Predict Synapse Number." *Proceedings of the National Academy of Sciences*, 118(18), e2008173118.
- Pellerin, L., & Magistretti, P. J. (1994). "Glutamate Uptake into Astrocytes Stimulates Aerobic Glycolysis: A Mechanism Coupling Neuronal Activity to Glucose Utilization." *Proceedings of the National Academy of Sciences*, 91(22), 10625–10629.
- Dienel, G. A. (2012). "Brain Lactate Metabolism: The Discoveries and the Controversies." *Journal of Cerebral Blood Flow & Metabolism*, 32(7), 1107–1138.
- Bak, L. K., & Walls, A. B. (2018). "CrossTalk Opposing View: Lack of Evidence Supporting an Astrocyte-to-Neuron Lactate Shuttle Coupling Neuronal Activity to Glucose Utilisation in the Brain." *Journal of Physiology*, 596(3), 351–353.
- Brown, A. M., & Ransom, B. R. (2007). "Astrocyte Glycogen and Brain Energy Metabolism." *Glia*, 55(12), 1263–1271.
- Shenhav, A., Botvinick, M. M., & Cohen, J. D. (2013). "The Expected Value of Control: An Integrative Theory of Anterior Cingulate Cortex Function." *Neuron*, 79(2), 217–240.
- Kurzban, R. (2010). "Does the Brain Consume Additional Glucose during Self-Control Tasks?" *Evolutionary Psychology*, 8(2), 244–259.
- Kurzban, R., Duckworth, A., Kable, J. W., & Myers, J. (2013). "An Opportunity Cost Model of Subjective Effort and Task Performance." *Behavioral and Brain Sciences*, 36(6), 661–679.
- Inzlicht, M., & Schmeichel, B. J. (2012). "What Is Ego Depletion? Toward a Mechanistic Revision of the Resource Model of Self-Control." *Perspectives on Psychological Science*, 7(5), 450–463.
- Inzlicht, M., & Gutsell, J. N. (2007). "Running on Empty: Neural Signals for Self-Control Failure." *Psychological Science*, 18(11), 933–937.
- Hagger, M. S., Chatzisarantis, N. L. D., Alberts, H., Anggono, C. O., Batailler, C., Birt, A. R., Brand, R., Brandt, M. J., Brewer, G., Bruyneel, S., Calvillo, D. P., Campbell, W. K., Cannon, P. R., Carlucci, M., Carruth, N. P., Cheung, T., Crowell, A., De Ridder, D. T. D., Dewitte, S., ... & Zwienenberg, M. (2016). "A Multilab Preregistered Replication of the Ego-Depletion Effect." *Perspectives on Psychological Science*, 11(4), 546–573.
- Westbrook, A., & Braver, T. S. (2015). "Cognitive Effort: A Neuroeconomic Approach." *Cognitive, Affective, & Behavioral Neuroscience*, 15(2), 395–415.
- Niv, Y., Daw, N. D., Joel, D., & Dayan, P. (2007). "Tonic Dopamine: Opportunity Costs and the Control of Response Vigor." *Psychopharmacology*, 191(3), 507–520.
- Borbély, A. A. (1982). "A Two Process Model of Sleep Regulation." *Human Neurobiology*, 1(3), 195–204.
- Tononi, G., & Cirelli, C. (2014). "Sleep and the Price of Plasticity: From Synaptic and Cellular Homeostasis to Memory Consolidation and Integration." *Neuron*, 81(1), 12–34.
- Xie, L., Kang, H., Xu, Q., Chen, M. J., Liao, Y., Thiyagarajan, M., O'Donnell, J., Christensen, D. J., Nicholson, C., Iliff, J. J., Takano, T., Deane, R., & Nedergaard, M. (2013). "Sleep Drives Metabolite Clearance from the Adult Brain." *Science*, 342(6156), 373–377.
- Nedergaard, M., & Goldman, S. A. (2020). "Glymphatic Failure as a Final Common Pathway to Dementia." *Science*, 370(6512), 50–56.
- Miao, A., Luo, T., Hsieh, B., Edge, C. J., Gridley, M., Wong, R. T. C., Constandinou, T. G., Wisden, W., & Franks, N. P. (2024). "Brain Clearance Is Reduced During Sleep and Anesthesia." *Nature Neuroscience*, 27(6), 1046–1050.
- Coan, J. A., & Sbarra, D. A. (2015). "Social Baseline Theory: The Social Regulation of Risk and Effort." *Current Opinion in Psychology*, 1, 87–91.
- Proffitt, D. R. (2006). "Embodied Perception and the Economy of Action." *Perspectives on Psychological Science*, 1(2), 110–122.
- Schnall, S., Harber, K. D., Stefanucci, J. K., & Proffitt, D. R. (2008). "Social Support and the Perception of Geographical Slant." *Journal of Experimental Social Psychology*, 44(5), 1246–1255.
- Durgin, F. H., Baird, J. A., Greenburg, M., Russell, R., Shaughnessy, K., & Waymouth, S. (2009). "Who Is Being Deceived? The Experimental Demands of Wearing a Backpack." *Psychonomic Bulletin & Review*, 16(5), 964–969.
- Cadegiani, F. A., & Kater, C. E. (2016). "Adrenal Fatigue Does Not Exist: A Systematic Review." *BMC Endocrine Disorders*, 16, 48.
