---
type: Reference
title: "C. Predictive Processing, Active Inference, and Allostatic Control"
description: "The regulatory engine: prediction, precision weighting, active inference, interoception, policy selection, and allostasis as integrated viability control."
tags:
  - behavioral-neurobiology
  - adaptive-regulation
  - predictive
  - processing
  - active
  - inference
  - c-pcl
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039283"
    title: "Stunspot's Guide to Human Behavioral Neurobiology (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report C (25 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Human Behavioral Neurobiology"
x-cd-canon-version: "1.2"
x-cd-report-code: "C"
x-cd-artifact-id: "C-PCL"
x-cd-volume: "Volume 1. A-D — Foundations of Adaptive Regulation"
---
# C. Predictive Processing, Active Inference, and Allostatic Control

## 1. Abstract

This report delivers the **core regulatory engine** for *Stunspot's Guide to Human Behavioral Neurobiology*. Rather than carving perception, attention, affect, physiology, and action into separate mental faculties, it integrates them into one cybernetic control architecture: the central nervous system acts primarily as a **predictive body-regulation organ** that forecasts internal and environmental trajectories, allocates precision weighting across error channels, selects action policies balancing information gain against survival utility, and pre-adjusts bodily systems via allostatic control. Applying the strict epistemic discipline of [Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md), Report C keeps formal computational tools distinct from verified biological mechanisms while providing four reusable analytical lenses (`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`).

---

## 2. Executive Orientation

Classical folk psychology treats the brain as a passive receiver that waits for external stimuli, forms an objective picture, thinks rationally, and occasionally gets derailed by "irrational emotions." Modern systems neuroscience inverts that picture: **the brain continuously predicts its sensory and visceral inputs before they arrive**, updating expectations when high-precision discrepancies occur and steering action to keep bodily variables inside viable trajectories.

For an AI assistant interpreting human behavior, this shift dissolves false dichotomies. Anxiety, checking, withdrawal, boredom, hunger, fatigue, and scrolling cease to look like mysterious personality glitches; they become legible as **policy selections and precision settings inside a predictive body-regulation loop** shaped by past environments and current constraints.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

From **[Report A](./a-field-ontology-levels-of-analysis-and-causal-boundaries.md)**, this report inherits the multi-scale ontology (`A-MBM`) and cross-level causal grammar (`A-CLG`): cognition operates across coupled brain–body–niche interfaces rather than inside an isolated skull. From **[Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md)**, it inherits strict mechanism/model/metaphor calibration (`B-EVM`, `B-CWG`, `B-PRX`): variational free energy and Markov blankets are treated explicitly as **formal computational instruments**, whereas descending visceromotor control, cortical laminar projections, and neuromodulatory gain modulation represent **empirically testable biological mechanisms**.

**Foundational Thesis:** Adaptive cognition is a predictive control process in which organisms minimize regulatory mismatch by generating hierarchical expectations, sampling the world through action, weighting prediction errors by estimated reliability (precision), and pre-adjusting bodily systems through allostatic control.

**Scope Boundary:** Report C maps the computational, cybernetic, and systems-neurobiological control architecture (`Prediction → Precision Weighting → Policy Selection → Allostatic Control → Baseline Adaptation`). Detailed ATP budgets, astrocyte–neuron logistics, mitochondrial limits, and fatigue signaling are priced in **[Report D](./d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)**; chemical tuning parameters follow in **[Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)**.

---

## 4. Predictive Processing: The Architecture of Hierarchical Inference

Predictive processing models the nervous system as a hierarchical inference engine balancing **top-down expectations (priors)** against **bottom-up sensory data** across nested spatiotemporal scales:

- **Generative Model:** An internal probabilistic mapping of how hidden environmental and bodily states (`θ` or `s`) generate observable sensory inputs (`φ` or `o`).
- **Prior Belief (`p(θ)`):** Existing probability distribution over hidden causes shaped by evolutionary baselines, developmental history, and recent context.
- **Likelihood (`p(φ | θ)`):** Conditional mapping specifying how expected sensory inputs arise from candidate hidden states.
- **Posterior Belief (`p(θ | φ)`):** Updated state estimate combining prior expectation with sensory likelihood via Bayes' theorem:

```text
p(θ | φ) = [ p(φ | θ) · p(θ) ] / p(φ)
```

In hierarchical updating, **prediction error**—the discrepancy between top-down forecast and bottom-up input—propagates upward to revise higher-level priors until mismatch stabilizes. Lower cortical levels track rapid, localized sensory fluctuations; higher association levels track slower, more abstract contextual trajectories.

### Predictive Processing vs. Predictive Coding

A disciplined distinction separates **predictive processing** (the broader functional claim that perception, attention, and learning operate via hierarchical error minimization) from **predictive coding** (a narrower microcircuit hypothesis proposing canonical laminar cortical message passing—deep pyramidal layers transmitting predictions primarily via alpha/beta bands, superficial pyramidal layers transmitting prediction errors via gamma bands; Bastos et al., 2012). Predictive processing does not require one uniform canonical microcircuit in every brain region; alternative implementations such as belief propagation or variational message passing remain viable and empirical support varies by sensory modality and cortical area.

### Explanatory Boundaries of Predictive Processing

| Well-Explained Domains | Poorly Explained Alone (Requires Later Canon Layers) |
|---|---|
| Perception as active, expectation-guided inference | Rich intersubjective meaning and institutional history (**Reports H–I**) |
| Attention as dynamic precision (gain) allocation | Idiographic clinical diagnosis and treatment selection (**[Report L](./l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md)** boundary) |
| Fast perceptual learning and error correction under noise | Metabolic budgets and glial/mitochondrial ceilings (**[Report D](./d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)**) |
| Tight perception–action microcoupling | Commercial platform incentives and dark-pattern capture (**[Report J](./j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)**) |
| Context-sensitive cue weighting and habituation | Structural poverty, power asymmetries, and material barriers (**Reports G, I, L**) |

---

## 5. Active Inference: Action as Uncertainty-Reducing Control

While *perceptual inference* minimizes discrepancy by updating internal beliefs to fit sensory data, **active inference** minimizes discrepancy by acting on the world—or adjusting internal autonomic effectors—so incoming sensory streams fulfill viable expectations.

Under discrete-time active inference (Friston et al., 2015; Parr, Pezzulo, & Friston, 2022), agents select **action policies (`π`)**—sequences of actions over future time steps `τ`—that minimize **Expected Free Energy (`G(π)`)**:

```text
G(π, τ) = - [ Epistemic Value (Information Gain) ] - [ Pragmatic Value (Expected Utility) ]

where:
  Epistemic Value = E_{q(o_τ, s_τ | π)} [ ln q(s_τ | o_τ, π) - ln q(s_τ | π) ]
                  = E_{q(o_τ | π)} [ D_KL( q(s_τ | o_τ, π) || q(s_τ | π) ) ]

  Pragmatic Value = E_{q(o_τ | π)} [ ln p(o_τ) ]
```

Equivalently, `G(π, τ)` decomposes into **Risk** (`D_KL( q(o_τ | π) || p(o_τ) )`, divergence from preferred viable observations) plus **Ambiguity** (`E_{q(s_τ | π)} [ H(p(o_τ | s_τ)) ]`, expected sensory uncertainty). Here `s_τ` denotes hidden states, `o_τ` future observations, `q` the predictive belief distribution under policy `π`, and `p(o_τ)` prior viable preferences.

This decomposition unifies the classic **exploration–exploitation trade-off**:

- **Epistemic Value** drives exploratory active sampling (turning the head toward an ambiguous sound, asking a clarifying question, inspecting an unfamiliar room) to resolve uncertainty about hidden states.
- **Pragmatic Value** drives exploitative, goal-fulfilling policies (eating before hypoglycemia, escaping threat, seeking warmth) that bring observations into alignment with preferred survival bounds.

Because identical outward actions can serve either epistemic uncertainty resolution or pragmatic defense, behavior must be interpreted through its underlying regulatory mismatch rather than surface appearance alone (a principle formalized in [Report L](./l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md)).

---

## 6. Allostatic Control and Interoceptive Inference

Classical **homeostasis** relies on reactive negative feedback to correct deviations *after* internal setpoints drift. Complex mobile organisms layer **allostasis** (Sterling & Eyer, 1988; Sterling, 2012; Schulkin & Sterling, 2019) atop local homeostatic reflexes: feedforward control in which descending visceromotor networks anticipate upcoming energetic, thermoregulatory, immune, and social demands and pre-adjust blood pressure, cardiac output, glucose mobilization, cortisol, and immune trafficking *before* deficits strike.

When allostatic adjustments mobilize and terminate cleanly, the organism stays in adaptive accommodation. When environmental demands stay chronically unresolved or chaotic, wear accumulates as **allostatic load** and eventually **allostatic overload** (McEwen, 1998)—where regulatory capacity breaks down across autonomic, endocrine, immune, and neural networks.

### Interoception and the EPIC Architecture

Modern systems neuroscience treats **interoception** not as passive organ readout, but as active internal modeling of global bodily state that closes the feedback loop for allostatic control (Craig, 2002; Barrett & Simmons, 2015; Kleckner et al., 2017):

- **Agranular Visceromotor Hubs:** Posterior vmPFC, OFC, anterior/midcingulate cortex (ACC/MCC), and ventral anterior insula lack a well-developed granular Layer IV; their deep pyramidal neurons issue descending visceromotor commands to brainstem/hypothalamic effectors and efferent prediction signals to sensory cortices.
- **Granular Interoceptive Comparators:** Ascending visceral signals (cardiac, respiratory, gastric, glycemic, thermal, nociceptive, inflammatory) travel via vagal, glossopharyngeal, and spinothalamic lamina I pathways to granular dorsal mid-to-posterior insula, where discrepancies between predicted and incoming bodily inputs compute **interoceptive prediction errors**.
- **Constructed Regulatory Feelings:** Low-resolution summaries of bodily state and action readiness enter conscious experience as affect, mood, fatigue, hunger, pain, anxiety, disgust, calm, or boredom—always shaped by conceptual priors and social context rather than sitting inside one isolated "emotion module" (Damasio, 1994; LeDoux, 2012; Barrett, 2017).

**Measurement Boundary (`B-PRX`):** Laboratory heartbeat-counting tasks suffer from poor reliability and cognitive belief confounds (Ring et al., 2015); a single interoceptive-accuracy score never directly proves whole-organism allostatic efficiency.

---

## 7. Cybernetics and Control-Theory Lineage

Predictive processing, active inference, and allostasis inherit directly from classical cybernetics and control engineering:

- **Circular Causality & Feedback (Wiener, 1948):** Living systems stabilize behavior through closed informational loops where outputs reshape future sensory inputs.
- **Law of Requisite Variety (Ashby, 1956):** A regulator can stabilize essential variables only if its internal model possesses sufficient control variety to match environmental disturbances.
- **Model Predictive Control (MPC):** Like an industrial MPC controller forecasting system trajectories over a finite horizon to optimize control inputs while minimizing actuator cost, allostatic control predicts body-in-world trajectories and balances energy expense against survival risk.

| Control-Theory Principle | Biological / Regulatory Realization | Failure Signature When Miscalibrated |
|---|---|---|
| **Negative Feedback** | Reactive error correction after setpoint drift (e.g., baroreflex, blood pH) | Lagged correction or physiological overshoot |
| **Feedforward Control** | Anticipatory allostatic commands prior to demand (e.g., CAR, pre-exercise heart rate rise) | Chronic false alarms under persistent threat priors |
| **Gain Optimization** | Precision weighting via postsynaptic neuromodulatory gain | Too high → oscillatory hypervigilance; too low → sluggish neglect |
| **Noise Filtering** | Down-weighting unreliable sensory variance relative to stable priors | Filtering out genuine danger signals (dissociation / rigid denial) |
| **Model Predictive Control** | Multi-step policy evaluation minimizing Expected Free Energy over horizon `τ` | Horizon collapse under acute threat, fatigue, or scarcity |
| **Control-Cost Minimization** | Shifting from costly model-based simulation to low-cost habits when affordable | Perseveration when the niche shifts faster than habits update |

---

## 8. Reusable Core Operational Artifacts (`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`)

### Artifact `C-PCL`: Predictive Control Loop & Framework Comparison Matrix

Every downstream behavioral analysis in this canon traces the canonical five-phase chain:

```text
Prediction ──► Precision Weighting ──► Policy Selection ──► Allostatic Control ──► Baseline Adaptation
```

| Loop Stage | Regulatory Function | Epistemic Status | Common Proxies | Primary Failure Mode | Deepened In |
|---|---|---|---|---|---|
| **1. Prediction** | Generative model issues top-down sensory and visceral forecasts | Formal model / laminar hypothesis | ERP expectations, hierarchical Bayesian fits | Rigid priors immune to updating | Reports E, I, K |
| **2. Active Sampling** | Action policy `π` samples affordances to resolve uncertainty or secure utility | Ecological observation / formal model | Eye-tracking saccades, choice trajectories | Compulsive checking or rigid avoidance | Reports G, J |
| **3. Error Computation** | Sensory/interoceptive circuits compute mismatch between forecast and input | Mechanistic evidence | EEG mismatch negativity (MMN), visceral afferents | Fragmented, corrupted, or noisy error signaling | Reports D, F |
| **4. Precision Weighting** | Postsynaptic gain scales error weight relative to priors | Mechanistic evidence (neuromodulatory gain) | Pupillometry, oscillatory gain, pharmacological shifts | Hypervigilance (over-gain) or dissociation (under-gain) | Reports E, J |
| **5. Model Update / Allostasis** | Revises priors or deploys autonomic/endocrine/immune effectors | Mechanistic evidence + formal model | HRV, diurnal cortisol, inflammatory markers | Allostatic overload and metabolic exhaustion | Reports D, F |
| **6. Baseline Adaptation** | Repeated loop execution crystallizes into learned regulatory settlements | Longitudinal & developmental evidence | Resting baselines, threat-prior shifts, connectivity | Niche mismatch after environment changes | Reports G, K, L |

#### Framework Boundary Comparison Matrix

| Framework | Core Mechanism | Timescale | Explains Well | Cannot Explain Alone | Common Misapplication | Confidence |
|---|---|---|---|---|---|---|
| **Homeostasis** | Reactive negative feedback around local setpoints | Acute, post-hoc (seconds–minutes) | Blood pH, osmolality, local cellular stability | Anticipatory physiological shifts or planning | Treated as sole principle of complex behavior | **High** (local physiology); **Contraindicated** as sole global brain model |
| **Allostasis** | Feedforward trajectory regulation anticipating demand | Circadian to lifespan | HPA/ANS preparation, circadian rhythms, cumulative stress wear | Specific perceptual algorithms or symbolic semantics | Treated as one localized brain organ or simple diagnostic score | **High** across mammalian stress physiology |
| **Predictive Processing** | Hierarchical error minimization balancing priors & likelihoods | Milliseconds to seconds | Active perception, attentional gain, error-driven learning | Institutional power, cultural scripts, individual clinical diagnosis | Claimed as proven identical microcircuit in every brain region | **Moderate** (sensory circuits); **Speculative** as universal sole theory |
| **Active Inference** | Policy selection minimizing Expected Free Energy (`G`) | Prospective horizons across actions | Unifying perception/action and exploration/exploitation | Specific cellular energetics, evolutionary history, cultural meaning | Treated as literal cellular intention or physical force | **Moderate** (computational modeling); **Speculative** as literal realism |

---

### Artifact `C-PWM`: Precision Weighting Matrix

Precision (`γ = 1 / σ²`, inverse variance) acts as an attentional amplifier implemented biologically through postsynaptic gain control (notably cholinergic, noradrenergic, and dopaminergic modulation of pyramidal excitability; Feldman & Friston, 2010):

| Channel Domain | What Gets Precision-Weighted | Adaptive Function | Hyper-Precision Dysregulation | Hypo-Precision Dysregulation | Primary Evidence Type | Canon-Safe Wording |
|---|---|---|---|---|---|---|
| **Exteroceptive Sensory** | Visual, auditory, tactile prediction errors | Separates reliable novelty from background noise | Sensory overload, startle reactivity | Missing genuine environmental shifts | Electrophysiology (MMN, gain) | "Adjusts sensitivity to external sensory discrepancy." |
| **Interoceptive Bodily** | Cardiac, respiratory, gastric, immune, pain afferents | Guides allostatic body-budget adjustments | Visceral hypervigilance, panic amplification | Somatic dissociation, delayed fatigue awareness | Laminar anatomy + psychophysiology | "Shifts computational weight on ascending visceral signals." |
| **Proprioceptive Motor** | Muscle spindle & motor execution errors | Maintains fluid automatic movement | Loss of automaticity, functional motor interference | Clumsy dysmetric execution | Motor control modeling | "Tunes gain on sensorimotor execution feedback." |
| **Social / Interpersonal** | Facial prosody, gaze, tone, relational cues | Supports affiliation and group alignment | Intense rejection sensitivity, hostile attribution bias | Missing social boundaries or relational distress | Social neuroscience + clinical observation | "Alters estimated reliability of interpersonal cues." |
| **Threat / Safety** | Contextual hazard and protection signals | Rapid defensive mobilization under real risk | Chronic threat hypervigilance, persistent fear | Reckless under-response to genuine hazard | Survival-circuit neuroscience (LeDoux) | "Amplifies error channels signaling contextual hazard." |
| **Reward / Utility** | Cues predicting metabolic or goal payoff | Drives pragmatic resource pursuit | Compulsive cue-chasing and habit lock | Reward blunting, motivational collapse | Mesolimbic RL neuroscience | "Modulates gain on action-value and cue salience." |
| **Digital / Interface** | Alerts, badges, variable feed updates | Rapid information triage in digital tools | Fragmented attention, compulsive checking | Complete disengagement from needed tools | Trace logs + experimental HCI | "Interface schedules capture salience allocation." |
| **Cultural / Narrative** | Ideological frames, institutional rules, norms | Coordinates large-scale collective expectations | Epistemic closure, rigid prior insulation | Anomic disorientation in civic scripts | Cultural psychology + ethnography | "Aligns high-level priors with collective interpretive frames." |

---

### Artifact `C-IPM`: Interoceptive Prediction & Policy Selection Maps

#### Interoceptive Signaling Domains

| Signal Domain | Predicted Regulatory Need | Ascending Error Signal | Constructed Regulatory Feeling | Typical Action Tendency | Epistemic Caveat |
|---|---|---|---|---|---|
| **Cardiovascular** | Match perfusion/BP to expected exertion | Baroreceptor & cardiac afferent shifts | Pounding heart, arousal flutter | Mobilize movement or defensive readiness | Heartbeat-counting tasks poorly index autonomic control |
| **Respiratory** | Match O₂/CO₂ exchange to metabolism | Medullary chemoreceptor `pCO₂` shifts | Air hunger, tightness, breathlessness | Gasping, pacing, escape from enclosure | Panic priors can generate air hunger despite normal blood gases |
| **Gastrointestinal** | Coordinate digestion and gut barrier | Vagal mechanoreceptor & enteric signals | Fullness, cramping, nausea | Halt feeding, rest, seek relief | Strongly bidirectional with stress and autonomic tone |
| **Glycemic / Energy** | Maintain fuel availability across tissues | Hypothalamic nutrient/hormone sensing | Hunger, weakness, shakiness | Pragmatic foraging and eating | Meal-time habit cues trigger hunger before true deficit |
| **Immune / Inflammatory** | Fund host defense and tissue repair | Pro-inflammatory cytokines (IL-1β, IL-6, TNF-α) | Sickness malaise, aches, lethargy | Social withdrawal, rest, conservation | Psychosocial stress can amplify cytokine signaling directly |
| **Thermoregulatory** | Protect core temperature window | Preoptic hypothalamic thermal afferents | Chills, heat discomfort | Shelter seeking, shivering, sweating | Perceived comfort shifts with metabolic and immune state |
| **Nociceptive / Pain** | Protect injured or threatened tissue | Aδ/C-fiber nociceptive transmission | Acute, throbbing, or persistent pain | Immediate withdrawal, splinting, guarding | Chronic pain involves central precision amplification beyond local injury |
| **Fatigue** | Prevent over-expenditure & opportunity loss | Adenosine, cytokines, EVC cost signals | Heavy limbs, cognitive resistance | Rest, task abandonment, habit fallback | Frequently predictive before peripheral fuel depletion |
| **Arousal** | Match global readiness to volatility | LC-NE discharge and autonomic tone | Alertness, jitteriness, racing mind | Rapid scanning, fast policy execution | Peripheral HR/EDA lags behind central arousal shifts |
| **Disgust / Boundary** | Prevent pathogen or toxin ingestion | Area postrema, insular visceral pathways | Revulsion, throat recoil | Rejection, spatial avoidance | Easily conditioned onto symbolic/moral cues ([Report I](./i-culture-narrative-ideology-and-collective-prediction-systems.md)) |
| **Osmotic / Thirst** | Protect fluid & electrolyte balance | OVLT / SFO osmoreceptor firing | Dry mouth, thirst urgency | Fluid search and ingestion | Mild thirst is routinely misclassified as fatigue or hunger |

#### Policy Selection Matrix (Surface Behaviors as Regulatory Policies)

| Action Policy (`π`) | Primary Regulatory Function | Effect on Uncertainty | Energy Cost | Adaptive Context | Maladaptive Loop Risk |
|---|---|---|---|---|---|
| **Approach** | Capture resources or test affordances directly | Reduces ambiguity via contact | Moderate–High | Safe, resource-rich niche | Reckless exposure under blind optimism |
| **Avoidance** | Insulate organism from high-precision threat or pain | Halts incoming threat errors | Low–Moderate | Real, unbuffered hazard | Halts corrective sampling; locks in fear priors |
| **Freezing** | Minimize detection while scanning immediate hazard | Maximizes passive sensory intake | High (co-activated tension) | Imminent inescapable physical danger | Chronic immobilization in safe environments |
| **Checking** | Resolve ambiguity around high-stakes variables | Temporarily lowers uncertainty | Low per check (high cumulative) | Volatile or unreliable systems | Compulsive loops when precision never resolves |
| **Reassurance Seeking** | Resolve interpersonal/status ambiguity | Reduces short-term social doubt | Low | Genuine relational uncertainty | Chronic validation dependency alienating peers |
| **Affiliation** | Outsource vigilance and share metabolic load | Stabilizes social expectations | Low–Moderate | High-trust cooperative coalition | Enmeshment in exploitative groups |
| **Withdrawal** | Conserve ATP for repair or avoid social injury | Freezes external error influx | Minimal external spend | Illness, injury, acute overload | Prolonged isolation eroding social baseline |
| **Defense / Aggression** | Neutralize immediate threat or boundary violation | Forces environmental compliance | Very High | Acute zero-sum physical danger | Escalatory conflict and social ostracism |
| **Play** | Safely expand policy repertoire and model flexibility | Explores bounded uncertainty | Moderate | Safe niche with surplus energy | Resource waste during acute survival crisis |
| **Sleep** | Synaptic down-scaling, glycogen rebuild, clearance | Resets daily error accumulation | Minimal | Protected circadian rest window | Hypersomnic avoidance or fragmented insomnia |
| **Eating** | Replenish somatic energy reserves | Resolves predicted deficit | Low | Real or forecasted energy need | Relief-conditioned compulsive consumption |
| **Scrolling** | Sample low-friction novelty/social cues | Brief relief from boredom/uncertainty | Minimal motor cost | Brief intentional decompression | Algorithmic capture displacing sleep and agency |
| **Exploration** | Map unknown patches for future epistemic/pragmatic gain | Maximizes long-run accuracy | High | Current patch depleting; baseline safe | Chronic instability without consolidation |

---

### Artifact `C-ABM`: Adaptive Baseline Shift Model

Biological baselines are not immutable factory settings; they are **learned regulatory settlements** shaped across seven recursive stages:

1. **Repeated Exposure:** Persistent ecological patterns (chronic threat, social unpredictability, sleep debt, chronic illness, scarcity, or algorithmic alert schedules) supply sustained regularities.
2. **Prior Updating:** Higher-level generative priors revise to treat those conditions as the default statistical structure of the world.
3. **Precision Re-Tuning:** Postsynaptic gain amplifies niche-critical error channels (e.g., threat cues) while dampening low-utility or costly channels (e.g., somatic fatigue).
4. **Policy Re-Weighting:** Action selection defaults toward defensive, vigilant, short-horizon, or automated policies minimizing surprise within that niche.
5. **Allostatic Cost Accumulation:** Sustaining shifted autonomic, endocrine, and immune baselines steadily raises allostatic load.
6. **Niche Mismatch:** When the organism moves into a safer or different environment, historical baselines persist—making yesterday's adaptive survival policy today's costly mismatch.
7. **Recalibration Supports:** Shifting entrenched baselines requires sustained, credible safety feedback, low-friction behavioral practice rebuilding policy confidence, and environmental scaffolding that lowers cognitive and metabolic demand.

---

## 9. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`C-PCL` / `C-PWM` / `C-IPM` / `C-ABM`) |
|---|---|---|---|
| **Literal Equation Realism** | Treating `G(π)` or variational free energy as literal cellular calculation | "Prefrontal neurons literally solve Bayesian integrals before choosing breakfast." | Invoke [Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s model/mechanism boundary: frame active inference as an optimization model, not manual cellular calculus. |
| **Emotion-as-Error Flattening** | Reducing rich lived emotion to "just a prediction error" | "Grief is merely an unresolved interoceptive prediction error." | Preserve constructed emotion nuance: interoceptive prediction interacts with culture, attachment history, language, and meaning (Reports H–I). |
| **Pathologizing Learned Settlements** | Calling a historical threat calibration a permanent defect | "Hypervigilance in a new safe job proves a broken permanent personality trait." | Apply `C-ABM`: frame as a learned regulatory settlement experiencing niche mismatch, amenable to safety-backed recalibration. |
| **Conflating Checking Functions** | Assuming all repetitive checking shares one clinical cause | "Checking notifications or locks repeatedly always indicates clinical OCD." | Apply `C-IPM`: separate epistemic uncertainty reduction under unreliable environments, platform capture, and autonomous compulsive loops. |
| **Homeostasis-Only Thinking** | Expecting healthy physiology to remain flat and invariant | "Any cortisol rise or heart-rate jump means stress pathology." | Apply `C-PCL`: distinguish predictive allostatic trajectory matching from rigid homeostasis. |

---

## 10. Assistant Imitation Patterns

### Pattern 1: Interpreting Persistent Hypervigilance Without Fatalism

- **Naive:** *"After years in a toxic workplace, your brain is permanently rewired for anxiety and you just have an anxious personality now."*
- **Canon-Disciplined (`C-PWM`, `C-ABM`):** *"Years in an unpredictable, punitive workplace predictably updated high-level threat priors and raised precision weighting on ambiguous social cues—an adaptive baseline settlement for surviving that environment. Entering a safer workplace creates niche mismatch: the old settings fire false alarms until repeated, credible safety experiences and lower-friction routines gradually recalibrate policy confidence."*

### Pattern 2: Distinguishing Active Inference as Model vs. Mechanism

- **Naive:** *"Active inference proves every cell in your body deliberately minimizes free energy to avoid surprises."*
- **Canon-Disciplined (`C-PCL`, `B-CWG`):** *"Active inference is a formal mathematical framework that organizes perception, attention, and action under one optimization principle—Expected Free Energy minimization. At the biological level, specific mechanisms such as descending allostatic visceromotor control and neuromodulatory gain tuning are empirically verified, whereas treating free-energy minimization as literal cellular intention overreaches the model's scope."*

---

## 11. Boundary Discipline: What Report C Owns vs. Later Reports

Report C owns the **predictive-processing, active-inference, precision-weighting, interoceptive, and allostatic control architecture** (`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`). It explicitly leaves:
- **Exact metabolic pricing** (ATP, postsynaptic ion pumping, astrocytic glycogen, mitochondria, sleep clearance) to **[Report D](./d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)**.
- **Specific neuromodulator, hormone, and cytokine parameters** to **[Report E](./e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)**.
- **Coupled stress–sleep–immunity–autonomic state-locks** to **[Report F](./f-stress-sleep-immunity-and-autonomic-state-dynamics.md)**.
- **Affordance landscapes, foraging, scarcity, social, cultural, and digital ecologies** to **Reports G–J**.
- **Nonlinear tipping points and individualized diagnostic guardrails** to **Reports K–L**.

---

## 12. Source Conflict and Debate Map

- **Falsifiability & "Dark Room" Critiques of Predictive Processing:** Critics argue that unconstrained Bayesian priors and free precision parameters can post-hoc fit almost any behavioral dataset (Bowers & Davis, 2012; Colombo & Wright, 2021) and question why free-energy minimizers do not simply seek sensory deprivation ("dark room problem"). **Canon Integration:** Active inference resolves the dark room via survival preferences (`p(o_τ)`) and epistemic value, while [Report B](./b-operational-epistemology-evidence-tiers-and-causal-humility.md) prevents unfalsifiable storytelling by requiring concrete physiological/behavioral predictions and falsification conditions.
- **Constructed Emotion vs. Basic Survival Circuits:** Barrett's constructed-emotion account emphasizes domain-general allostatic interoception + cultural concepts, while LeDoux (2012) distinguishes conserved subcortical *survival circuits* (defensive mobilization) from cortically constructed conscious *feelings* of fear. **Canon Integration:** Both converge against naive single-region "fear/anger modules"—preserving conserved subcortical survival circuits alongside constructed, context-dependent conscious affect.

---

## 13. Doctrine Capsule

1. Treat the brain primarily as a **predictive body-regulation organ** optimizing allostatic viability—not a disembodied logic processor.
2. Trace behavioral analyses along the core engine chain (`C-PCL`): `Prediction → Precision Weighting → Policy Selection → Allostatic Control → Baseline Adaptation`.
3. Separate **predictive processing** (broad hierarchical inference) from **predictive coding** (specific laminar microcircuit hypothesis).
4. Use Expected Free Energy (`G`) accurately as the balance of **epistemic value** (Bayesian information gain `E[D_KL(q(s|o,π) || q(s|π))]`) and **pragmatic value** (`E[ln p(o)]`).
5. Treat **precision weighting** (`C-PWM`) as the primary dial of attention and salience—implemented biologically via synaptic gain modulation.
6. Read **regulatory feelings** (`C-IPM`) as valenced body-budget summaries paired with action tendencies, never reducing lived emotion to raw error scalars.
7. Recognize baselines as **learned regulatory settlements** (`C-ABM`), separating adaptive niche calibration from permanent trait defects.
8. Keep formal active-inference mathematics strictly distinct from verified cellular and physiological mechanisms.

---

## 14. What Report C Gives the Canon

Report C installs the **core predictive and allostatic engine** (`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`) powering Volumes 2–4. It hands off directly to **[Report D](./d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)**, which prices every operation of this predictive engine against real cellular ATP budgets, glial buffering, mitochondrial ceilings, and recovery debt.

---

## Primary Anchor Bibliography

- Friston, K., Rigoli, F., Ognibene, D., Mathys, C., Fitzgerald, T., & Pezzulo, G. (2015). "Active Inference and Epistemic Value." *Cognitive Neuroscience*, 6(4), 187–214.
- Parr, T., Pezzulo, G., & Friston, K. J. (2022). *Active Inference: The Free Energy Principle in Mind, Brain, and Behavior*. MIT Press.
- Clark, A. (2013). "Whatever Next? Predictive Brains, Situated Agents, and the Future of Cognitive Science." *Behavioral and Brain Sciences*, 36(3), 181–204.
- Clark, A. (2016). *Surfing Uncertainty: Prediction, Action, and the Embodied Mind*. Oxford University Press.
- Hohwy, J. (2013). *The Predictive Mind*. Oxford University Press.
- Bastos, A. M., Usrey, W. M., Adams, R. A., Mangun, G. R., Fries, P., & Friston, K. J. (2012). "Canonical Microcircuits for Predictive Coding." *Neuron*, 76(4), 695–711.
- Feldman, H., & Friston, K. J. (2010). "Attention, Uncertainty, and Free-Energy." *Frontiers in Human Neuroscience*, 4, 215.
- Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). "The Computational Anatomy of Psychosis." *Frontiers in Psychiatry*, 4, 47.
- Stephan, K. E., Manjaly, Z. M., Mathys, C. D., Weber, L. A. E., Paliwal, S., Gard, T., Tittgemeyer, M., Fleming, S. M., Haker, H., Seth, A. K., & Petzschner, F. H. (2016). "Allostatic Self-Efficacy: A Metacognitive Theory of Dyshomeostasis-Induced Fatigue and Depression." *Frontiers in Human Neuroscience*, 10, 550.
- Barrett, L. F., & Simmons, W. K. (2015). "Interoceptive Predictions in the Brain." *Nature Reviews Neuroscience*, 16(7), 419–429.
- Craig, A. D. (2002). "How Do You Feel? Interoception: The Sense of the Physiological Condition of the Body." *Nature Reviews Neuroscience*, 3(8), 655–666.
- Barrett, L. F., Quigley, K. S., & Hamilton, P. (2016). "An Active Inference Theory of Allostasis and Interoception in Depression." *Philosophical Transactions of the Royal Society B*, 371(1708), 20160011.
- Kleckner, I. R., Zhang, J., Touroutoglou, A., Chanes, L., Xia, C., Simmons, W. K., Quigley, K. S., Dickerson, B. C., & Barrett, L. F. (2017). "Evidence for a Large-Scale Brain System Supporting Allostasis and Interoception in Humans." *Nature Human Behaviour*, 1(5), 0069.
- Barrett, L. F. (2017). *How Emotions Are Made: The Secret Life of the Brain*. Houghton Mifflin Harcourt.
- Sterling, P., & Eyer, J. (1988). "Allostasis: A New Paradigm to Explain Arousal Pathology." In S. Fisher & J. Reason (Eds.), *Handbook of Life Stress, Cognition and Health* (pp. 629–649). John Wiley & Sons.
- McEwen, B. S. (1998). "Protective and Damaging Effects of Stress Mediators." *New England Journal of Medicine*, 338(3), 171–179.
- Schulkin, J., & Sterling, P. (2019). "Allostasis: A Brain-Centered, Predictive Mode of Physiological Regulation." *Trends in Neurosciences*, 42(10), 740–752.
- Damasio, A. R. (1994). *Descartes' Error: Emotion, Reason, and the Human Brain*. G. P. Putnam's Sons.
- LeDoux, J. (2012). "Rethinking the Emotional Brain." *Neuron*, 73(4), 653–676.
- Ring, C., Brener, J., Knapp, K., & Mailloux, J. (2015). "Effects of Heartbeat Feedback on Beliefs about Heart Rate and Heartbeat Counting: A Cautionary Tale about Interoceptive Awareness." *Biological Psychology*, 104, 193–198.
- Gibson, J. J. (1979). *The Ecological Approach to Visual Perception*. Houghton Mifflin.
- Wiener, N. (1948). *Cybernetics: Or Control and Communication in the Animal and the Machine*. MIT Press.
- Ashby, W. R. (1956). *An Introduction to Cybernetics*. Chapman & Hall.
- Bowers, J. S., & Davis, C. J. (2012). "Bayesian Just-So Stories in Psychology and Neuroscience." *Psychological Bulletin*, 138(3), 389–414.
- Colombo, M., & Wright, C. (2021). "First Principles in the Life Sciences: The Free-Energy Principle, Organicism, and Mechanism." *Synthese*, 198(Suppl 14), S3463–S3488.
