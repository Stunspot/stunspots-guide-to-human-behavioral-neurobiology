# Volume 2. E-G — Major Operating Domains I

- [E. Neuromodulation, Endocrine Signaling, and Motivational Tuning](#e-neuromodulation-endocrine-signaling-and-motivational-tuning)
- [F. Stress, Sleep, Immunity, and Autonomic State Dynamics](#f-stress-sleep-immunity-and-autonomic-state-dynamics)
- [G. Behavioral Ecology, Affordance Landscapes, and Decision Under Constraint](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)

---

# E. Neuromodulation, Endocrine Signaling, and Motivational Tuning

## 1. Abstract

This report opens **Volume 2 (Major Operating Domains I)** by establishing the **chemical tuning-board model** of adaptive regulation. Moving permanently beyond pop-neuroscience "mood chemical" folklore ("dopamine = pleasure," "serotonin = happiness," "oxytocin = love," "cortisol = poison"), Report E formalizes how neurotransmitters, neuromodulators, neuropeptides, endocrine/metabolic hormones, and immune cytokines act as **context-sensitive control parameters**. By shifting receptor- and pathway-specific gain, effort valuation, temporal horizon, social salience, and recovery priority across timescales from milliseconds to lifespans, these signaling arrays determine which action policies feel urgent, affordable, attractive, safe, or unreachable. Report E supplies five reusable operational artifacts (`E-SCT`, `E-RCM`, `E-MTM`, `E-CIW`, `E-PMM`).

---

## 2. Executive Orientation

A single chemical name is never a behavioral explanation; it is only the opening address of a pathway question (*which receptor subtype, which brain circuit, which timescale, and which ecological context?*). The same molecule—dopamine at prefrontal D1 vs. D2 receptors, norepinephrine at high-affinity α2A vs. low-affinity α1 receptors, serotonin at 5-HT1A vs. 5-HT2A receptors, or oxytocin under safety vs. threat priors—produces sharply different, even opposite behavioral effects depending on where, how fast, and in what ecological context it acts.

For an AI assistant interpreting human motivation, apathy, craving, patience, vigilance, or sickness withdrawal, the chemical tuning-board model prevents lazy chemical reductionism while illuminating real biological constraints on policy selection.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

Report E inherits [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md)'s embodied multi-scale ontology (`A-MBM`, `A-CLG`) and [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s evidence-tier and proxy-risk discipline (`B-EVM`, `B-CWG`, `B-PRX`). It directly modulates [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive/allostatic engine (`C-PCL`) and resolves the five bioenergetic boundary questions handed off by [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) (`D-NEL`): (1) noradrenergic mobilization of astrocytic glycogen; (2) tonic dopaminergic reward-rate pricing against prefrontal control cost; (3) chronic glucocorticoid shifts into mitochondrial allostatic load; (4) neuropeptide/opioid valuation of social baseline scaffolding; and (5) peripheral metabolic and cytokine retuning of effort valuation.

**Foundational Thesis:** Neuromodulators, neuropeptides, endocrine hormones, and immune cytokines do not directly manufacture discrete emotions or character traits; they operate as an integrated **chemical mixing board** whose pathway- and timescale-specific parameters tune policy precision, vigor, learning rates, effort discounting, temporal horizons, social salience, and recovery priorities inside the organism's active inference and metabolic architecture.

**Scope Boundary:** Report E covers chemical signaling parameters and motivational tuning (`Somatic/Ecological Signal → Receptor/Pathway Routing → Computational Parameter Shift → Policy Bias → Long-Term Allostatic Consequence`). Coupled whole-organism state-locks, circadian/sleep architecture, and autonomic dynamics follow in **[Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics)**; affordance landscapes and foraging ecology follow in **[Report G](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)**.

---

## 4. Major Signaling Systems and Computational Tuning Roles

### Dopamine: Policy Precision, Vigor, Learning, and Effort Valuation

Originating primarily in the **substantia nigra pars compacta (SNc)** and **ventral tegmental area (VTA)**, dopaminergic pathways do **not** encode raw hedonic pleasure ("liking"; Berridge & Robinson, 1998). Instead, dopamine regulates whether a behavioral policy is worth energizing, learning, stabilizing, or updating across two distinct timescales:

- **Phasic Signaling (Milliseconds–Seconds):** Encodes **reward prediction error (`δ_n = r_n - v_n`)** (Schultz, Dayan, & Montague, 1997), driving corticostriatal synaptic weight updates (`w_(n+1) = w_n + η · x_n · δ_n`) and reinforcing predictive cues and policies.
- **Tonic Signaling (Minutes–Hours):** Ambient extrasynaptic dopamine tracks the local environment's long-run **average reward rate (`R`)**, mathematically pricing the **opportunity cost of time** (Niv et al., 2007). Higher tonic tone increases response vigor and lowers subjective effort discounting (Westbrook & Braver, 2016); cytokine- or depletion-blunted tone steepens effort discounting toward conservation.

Pathway and receptor localization govern the behavioral output:
- **Nigrostriatal (SNc → Dorsal Striatum):** Gates motor execution and model-free habit consolidation.
- **Mesolimbic (VTA → Nucleus Accumbens):** Scales incentive salience ("wanting") and Expected Value of Control effort willingness.
- **Mesocortical (VTA → Prefrontal Cortex):** Balances **D1-like (`G_s/olf`, lower affinity)** goal stabilization against **D2-like (`G_i/o`, higher affinity)** working-memory flexibility and updating (Cools, 2015).

### Norepinephrine: Arousal, Volatility, PFC Gating, and Glycogen Mobilization

Originating in the brainstem **locus coeruleus (LC)**, norepinephrine (NE) tracks **unexpected uncertainty (structural volatility)** (Yu & Dayan, 2005) and implements **Adaptive Gain Theory** (Aston-Jones & Cohen, 2005):

- **Phasic LC Mode:** Low tonic baseline with stimulus-locked bursts sharpens attentional signal-to-noise ratio and stabilizes exploitation of the current task.
- **High Tonic LC Mode:** Elevated diffuse volume transmission disrupts settled task representations, increasing exploratory variance when current models fail or environments turn volatile.

Receptor affinity creates an **inverted-U prefrontal performance curve** (Arnsten, 2009):
- **High-Affinity α2A-Adrenergic Receptors (`G_i`, PFC dendritic spines):** Engaged at moderate, alert NE levels; inhibit cAMP and close **HCN channels**, strengthening recurrent prefrontal network connectivity and focused working memory.
- **Low-Affinity α1-Adrenergic (`G_q`, PLC/PKC/Ca²⁺) & β-Adrenergic (`G_s`, cAMP) Receptors:** Engaged during acute stress surges; α1 activation (alongside excessive D1-R stimulation opening HCN/KCNQ channels) rapidly takes slow prefrontal control offline while β-AR signaling enhances amygdalar/hippocampal threat memory consolidation and triggers **astrocytic β2-AR-mediated glycogenolysis**—mobilizing astrocytic glycogen into L-lactate to finance rapid network resets across the neurovascular unit (Hertz et al., 2015).

### Acetylcholine: Sensory Precision and Expected Uncertainty

Projecting from basal forebrain nuclei (including the **nucleus basalis of Meynert** and medial septum), acetylcholine (ACh) tracks **expected uncertainty**—estimating cue reliability within noisy environments (Yu & Dayan, 2005)—and tunes sensory precision (`Π_i`) in hierarchical belief updating (`dμ/dt = Σ_i (Π_i · ε_i)`):

- **Nicotinic Receptors (`nAChRs`, e.g., α7, α4β2):** Fast ionotropic cation channels boosting thalamocortical glutamate entry into sensory Layer IV, amplifying ascending prediction errors.
- **Muscarinic Receptors (`mAChRs`, M1–M5):** Metabotropic GPCRs (`M1/M3/M5` via `G_q`; `M2/M4` via `G_i`) increasing pyramidal excitability while presynaptically suppressing lateral intracortical recurrent connections (`M2/M4`), favoring incoming sensory evidence over entrenched internal priors (Hasselmo & Sarter, 2011).

ACh and NE operate as complementary uncertainty trackers: ACh calibrates **expected uncertainty** (reliable vs. noisy cues within a known context), whereas LC-NE signals **unexpected uncertainty** (regime shifts demanding policy reset).

### Serotonin: Temporal Horizon, Restraint, and Bipartite Stress Coping

Originating in the brainstem **dorsal and median raphe nuclei (DRN/MRN)**, serotonin (5-HT) does not function as a simple "happiness fluid," and contemporary umbrella reviews find no consistent evidence for the folk "low serotonin causes depression" chemical-imbalance claim (Moncrieff et al., 2023). Instead, serotonin coordinates behavioral restraint, patience, aversive prediction, and bimodal stress coping:

- **Patience & Temporal Horizon:** Dorsal raphe serotonergic firing elevates during active waiting for delayed rewards, extending the temporal discounting horizon (`γ`) and restraining impulsive action (Miyazaki et al., 2014).
- **Bipartite Stress Coping (Carhart-Harris & Nutt, 2017):**
  - **5-HT1A Pathway (`G_i`, high affinity, limbic/hippocampal postsynaptic & raphe autoreceptors):** Opens GIRK potassium channels to hyperpolarize stress-reactive limbic circuits, supporting **passive coping**—enduring unavoidable stress without panic collapse (gradually enhanced via chronic SSRI adaptation).
  - **5-HT2A Pathway (`G_q`, lower affinity, dense on cortical Layer V pyramidal apical dendrites):** Engaged under high serotonergic surges or classic serotonergic psychedelics; triggers `Ca²⁺` / BDNF / mTOR plasticity cascades that relax rigid high-level priors and support **active coping** and structural model revision.

### Endogenous Opioids and Endocannabinoids: Hedonic Liking, Relief, and Extinction

- **Opioid System:** Separates **liking** from dopaminergic wanting via localized **mu-opioid receptor (MOR)** hedonic hotspots (rostrodorsal nucleus accumbens shell, caudal ventral pallidum, parabrachial nucleus; Berridge & Kringelbach, 2015), where enkephalins and β-endorphins amplify consummatory pleasure and pain relief. Conversely, **kappa-opioid receptors (KOR)** activated by stress-induced dynorphins suppress accumbal dopamine and induce dysphoria—acting as an aversive circuit breaker halting unsustainably costly policies. **Delta-opioid receptors (DOR)** modulate baseline anxiety and affective buffering.
- **Endocannabinoid System (ECS):** Retrograde lipid messengers—**anandamide (AEA)** and **2-arachidonoylglycerol (2-AG)**—act on presynaptic **CB1 receptors** to dampen excess glutamate/GABA release, terminate HPA-axis stress responses, and gate **fear extinction learning** in the basolateral amygdala (Hill et al., 2010), enabling the nervous system to register returned safety (deepened in [Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics)).

### Oxytocin and Vasopressin: Context-Sensitive Social Salience

Synthesized in hypothalamic paraventricular (PVN) and supraoptic (SON) nuclei, **oxytocin (OXT)** is **not** a universal "love hormone." Under the **Social Salience Hypothesis** (Shamay-Tsoory & Abu-Akel, 2016), oxytocin raises precision on interpersonal cues: under safety priors it attenuates amygdalar threat reactivity and facilitates trust, bonding, and Social Baseline load sharing; under competitive or out-group threat priors it amplifies **in-group favoritism and defensive out-group hostility** (De Dreu et al., 2010). **Arginine vasopressin (AVP)** biases social tuning toward territorial boundary monitoring, status defense, and sympathetic mobilization.

### Cortisol, Metabolic Hormones, Cytokines, and State Stabilizers

- **Cortisol (HPA Axis):** Essential circadian and allostatic fuel allocator acting through high-affinity **mineralocorticoid receptors (MR, ~90% basal occupancy)** maintaining baseline rhythm/excitability and lower-affinity **glucocorticoid receptors (GR)** mobilized during morning awakening peaks and acute stress to redirect glucose via hepatic gluconeogenesis and mobilize defensive policies. Chronic unresolving hypercortisolemia drives **glucocorticoid resistance** and **Mitochondrial Allostatic Load (MALT)**—depleting anti-apoptotic mitochondrial `Bcl-2` buffers, provoking calcium overload, hyper-fission, and sterile `mtDNA`-driven neuroinflammation (Picard, Juster, & McEwen, 2014).
- **Metabolic Hormones (Leptin, Insulin, Ghrelin, GLP-1):** Translate somatic wealth directly into mesolimbic effort valuation: **leptin** (`LepR`) and **insulin** dampen VTA reward-work breakpoints and enhance striatal DAT clearance (blunted under central insulin/leptin resistance); **ghrelin** (`GHSR1a` in VTA) increases dopaminergic firing and effort breakpoints under fasting; **GLP-1** (short-lived ~2 min endogenous gut hormone acting primarily via vagal afferents and circumventricular organs, paired with central hindbrain NTS preproglucagon neurons projecting to hypothalamus, septum, and VTA/NAc) dampens food-cue salience and alters mesolimbic reward valuation—while long-acting pharmacological GLP-1R agonists act predominantly through circumventricular, hypothalamic, and hindbrain circuits rather than magically injecting "moral willpower."
- **Immune Cytokines (`IL-1β`, `IL-6`, `TNF-α`, `IFN-α`):** Communicate systemic infection or injury via fast vagal afferents and humoral endothelial pathways (`PGE2`, tight-junction permeability shifts), upregulating striatal DAT clearance and reducing dopamine availability to enforce **sickness behavior**—an active energy-conservation policy shifting organisms from "won't" to capability-bounded "can't" (Dantzer et al., 2008; Felger & Miller, 2012).
- **State Stabilizers & Endocrine Context:** Lateral hypothalamic **orexin (hypocretin)** neurons stabilize wake–sleep state boundaries via dense locus coeruleus and monoaminergic projections (loss causes narcolepsy/cataplexy; Li, Hu, & de Lecea, 2014); tuberomammillary **histamine** sustains cortical wakefulness; pineal **melatonin** provides circadian dark-phase timing (not mechanical sedation); **thyroid hormones (`T3/T4`)** calibrate basal neural metabolic velocity; and **gonadal steroids (testosterone, estrogens)** modulate context-dependent status-maintenance and reproductive probabilities within prevailing cultural rules rather than hard-coding aggression (Eisenegger et al., 2011; Sapolsky, 2017).

---

## 5. Reusable Core Operational Artifacts (`E-SCT`, `E-RCM`, `E-MTM`, `E-CIW`, `E-PMM`)

### Artifact `E-SCT`: Signal Class Taxonomy & Timescale Continuum

```text
[ Milliseconds – Seconds ] ──► Fast Ionotropic & Phasic Gating (Glutamate/GABA, nAChR, Phasic DA RPEs, Phasic LC Reset)
[ Minutes – Hours ]        ──► Metabotropic & Hormonal State Tuning (mAChR Gain, NE Glycogenolysis, Cortisol MR/GR, Ghrelin/GLP-1)
[ Days – Weeks ]           ──► Receptor & Transporter Remodeling (5-HT1A/2A Adaptation, Cytokine DAT Shifts, Leptin/Insulin Resistance)
[ Months – Lifespan ]      ──► Structural & Developmental Programming (MALT Fragmentation, PFC/Hippocampal Remodeling, Early Calibration)
```

| Signal Class | Signaling Mode | Typical Timescale | Spatial Range | Representative Molecules | Primary Regulatory Function | Common Misinterpretation |
|---|---|---|---|---|---|---|
| **Classical Neurotransmitters** | Point-to-point synaptic wiring; ionotropic gating | Milliseconds | Synaptic cleft | Glutamate, GABA, glycine | Fast excitatory/inhibitory signal transmission | Framed as isolated switches for complex emotions |
| **Neuromodulators** | Volume transmission + synaptic GPCR modulation | Seconds to minutes | Regional extracellular micro-domains | Dopamine, norepinephrine, acetylcholine, serotonin | Tune precision gain, vigor, learning rates, horizon | Misread as single-purpose "mood liquids" |
| **Neuropeptides** | High-affinity GPCRs via dense-core vesicles; slow clearance | Minutes to hours | Regional/cross-structural diffusion | Endorphins, enkephalins, dynorphin, oxytocin, vasopressin, orexin | State-switchers for safety, relief, social salience, wake stability | Treated as on/off switches for love or pain |
| **Endocrine & Metabolic Hormones** | Systemic circulation; BBB transport, vagal, or CVO entry | Hours to weeks | Whole-organism coordination | Cortisol, insulin, leptin, ghrelin, GLP-1, T3/T4, sex steroids | Price somatic wealth, mobilize fuel, recalibrate effort curves | Treated as disconnected from cognitive control |
| **Immune Cytokines** | Vagal afferents + humoral/endothelial signaling | Days to months | Systemic-to-central neuroimmune axis | IL-1β, IL-6, TNF-α, IFN-α | Retune motivation toward host defense and conservation | Reduced to simplistic "inflammation = sadness" |

---

### Artifact `E-RCM`: Receptor / Region Pathway Caution Map & Tonic–Phasic–Chronic Dynamics

| Pathway / Receptor Split | Primary Functional Contrast | Operational Timescale | Common Overgeneralization | Canon-Safe Wording |
|---|---|---|---|---|
| **PFC D1-like vs. D2-like** | Goal stabilization (high barrier) vs. flexible updating (low barrier) | Phasic bursts vs. tonic occupancy | Treating dopamine as one monolithic reward gas pedal | "D1/D2 balance tunes prefrontal persistence versus updating flexibility." |
| **Nigrostriatal vs. Mesolimbic vs. Mesocortical DA** | Motor habit gating vs. effort/incentive salience vs. working memory | Milliseconds (RPE) to hours (tonic `R`) | Equating all dopamine activity with pleasure or addiction | "Dopamine effects depend strictly on striatal versus prefrontal pathway routing." |
| **α2A vs. α1 / β Adrenergic** | High-affinity PFC focus (closing HCN) vs. stress PFC impairment, threat memory & astrocytic glycogenolysis | Milliseconds to hours | Treating norepinephrine as pure panic | "Adrenergic receptor affinities generate an inverted-U arousal curve in PFC." |
| **Nicotinic vs. Muscarinic ACh** | Fast sensory Layer IV error boost vs. lateral prior dampening | Milliseconds vs. seconds–minutes | Calling acetylcholine a generic "memory chemical" | "Cholinergic pathways weight expected uncertainty and sensory error precision." |
| **5-HT1A vs. 5-HT2A** | Passive stress buffering (limbic) vs. active structural plasticity (Layer V cortex) | Seconds to weeks | Treating all serotonergic agents as uniform mood boosters | "Serotonin bifurcates between 5-HT1A stress moderation and 5-HT2A prior relaxation." |
| **MOR vs. KOR vs. DOR** | Consummatory liking & relief vs. stress-induced dopamine suppression/dysphoria vs. anxiolysis | Minutes to hours | Calling all opioids simple painkillers | "MOR validates relief/liking while KOR acts as an aversive circuit breaker." |
| **CB1 vs. CB2** | Retrograde synaptic dampening & fear extinction vs. immune/microglial modulation | Seconds to days | Equating endocannabinoids purely with intoxication | "Endocannabinoid CB1 signaling gates stress termination and safety learning." |
| **Oxytocin vs. Vasopressin** | Context-dependent social cue salience vs. territorial/status defense | Minutes to hours | Treating OXT/AVP as binary gender/love chemicals | "Oxytocin and vasopressin tune social salience across safety and threat priors." |
| **MR vs. GR Glucocorticoids** | Basal circadian stability (~90% MR occupied) vs. peak/stress transcriptional reallocation | Hours to months | Labeling all cortisol toxic | "The MR/GR balance separates basal rhythm control from allostatic mobilization and chronic overload." |
| **Gut/Vagal vs. Central PPG GLP-1** | Peripheral incretin/vagal satiety vs. central hindbrain-to-mesolimbic cue dampening | Minutes to days (long-acting analogs) | Calling GLP-1 agonists "willpower in a syringe" | "GLP-1 signaling modulates satiety, food-cue salience, and reward-effort valuation." |

#### Tonic vs. Phasic vs. Chronic Summary

| System | Tonic Role | Phasic Role | Chronic Load Adaptation | Key Measurement Challenge |
|---|---|---|---|---|
| **Dopamine** | Average reward rate (`R`) & response vigor | Reward prediction error (`δ_n`) | Receptor downregulation; habit rigidity | Separating extrasynaptic tonic tone from phasic cleft bursts |
| **Norepinephrine** | Exploration threshold & volatility tracking | Task-locked attentional network reset | Hypervigilance lock; PFC dendritic spine loss | Pupil diameter is confounded by luminance and non-LC inputs |
| **Acetylcholine** | Background sensory precision baseline | Rapid cue-reliability gating | Receptor desensitization; attentional drift | Isolating basal forebrain volume release from local interneurons |
| **Serotonin** | Waiting patience & temporal horizon (`γ`) | Aversive prediction signaling | Autoreceptor adaptation; coping shift | Blood/platelet serotonin does not reflect central raphe dynamics |
| **Cortisol** | Circadian energy & vascular rhythm | Acute glucose mobilization for demand | GR resistance & mitochondrial allostatic load | Single samples miss diurnal slope and ultradian pulses |
| **Metabolic Peptides** | Long-term adiposity & glycemic wealth | Pre/postprandial foraging/satiety errors | Central leptin/insulin resistance | BBB/CVO signaling lags and peripheral resistance decoupling |
| **Cytokines** | Baseline tissue immune surveillance | Acute sickness conservation shunt | Persistent reward blunting & malaise | Peripheral serum panels do not directly map central microglia |

---

### Artifact `E-MTM`: Motivational State Typology & Policy-Tuning Matrix

| Motivational State | Primary Chemical Configuration | Computational Effect on Engine | Adaptive Context | Maladaptive Lock-In Risk | Confidence |
|---|---|---|---|---|---|
| **High-Vigor Pursuit** | Elevated tonic/phasic DA, phasic LC focus, low cytokines, ghrelin | Flattens effort-discounting curve; raises vigor | High-yield foraging or opportunity window | Compulsive over-pursuit, stereotypy | **High** |
| **Low-Vigor / Sickness Conservation** | Cytokine-suppressed striatal DA, elevated IL-6/IL-1β/PGE2 | Steepens effort cost ("can't"); halts external spend | Active infection, tissue healing | Chronic inflammatory anhedonia | **High** |
| **Exploratory Curiosity** | Elevated tonic LC-NE, high ACh sensory precision, PFC D2 bias | Lowers goal barriers; widens search variance | Volatile or depleting local patch | Chronic distractibility, fragmentation | **High** |
| **Defensive Mobilization** | α1/β-AR surges, GR cortisol, vasopressin | Redirects glucose; prioritizes fast subcortical defense | Acute physical or boundary threat | PFC impairment, chronic anxiety, MALT | **High** |
| **Anxious Hypervigilance** | Sustained tonic NE, elevated cortisol, reduced AEA/CB1 tone | Hyper-precision on narrow threat error channels | Unpredictable high-hazard niche | Avoidance lock-in, exhaustion | **High** |
| **Appetitive Seeking** | Elevated ghrelin, mesolimbic DA velocity, low leptin/GLP-1 | Raises effort breakpoints for reward pursuit | Real nutritional or resource deficit | Binge/compulsive cue capture | **High** |
| **Satiety & Restraint** | Postprandial GLP-1/insulin, leptin, tonic 5-HT, PFC D1/α2A | Dampens cue salience; extends patience horizon | Post-consumption consolidation; long goals | Metabolic resistance or rigid over-inhibition | **High** |
| **Relief-Seeking** | High aversive error, dynorphin/KOR dysphoria, acute MOR relief | Prioritizes rapid termination of pain/distress | Escaping acute injury or social harm | Compulsive relief/substance loops | **High** |
| **Social Bonding** | Oxytocin under safety priors + limbic MOR validation | Lowers individual vigilance; validates load sharing | Cooperative kin/coalition security | Out-group hostility under threat; enmeshment | **Moderate** |
| **Status Defense** | Vasopressin, high noradrenergic gain, context-gated testosterone | Elevates valuation of rank/boundary preservation | Contested resource hierarchy | Reactive escalation, status paranoia | **Moderate** |
| **Shame-Linked Withdrawal** | Elevated cortisol/cytokines, blunted DA, KOR suppression | Terminates visible social policies to limit punishment | Status defeat or exclusion threat | Social isolation lock, chronic withdrawal | **Moderate** |
| **Boredom / Low Yield** | Low phasic DA RPE, moderate tonic NE | Lowers current-task precision to trigger patch switch | Exhausted low-information niche | Restless digital switching loops | **High** |
| **Sleep Pressure & Repair** | Adenosine accumulation, pineal melatonin, low histamine/orexin | Shifts policy economy toward SWS synaptic/metabolic reset | Safe circadian rest window | Sleep debt or circadian misalignment | **High** |

*(Policy-tuning summary: Explore = tonic NE + ACh + D2; Exploit = moderate tonic/phasic DA + phasic LC; Inhibit = 5-HT + α2A + D1; Affiliate = OXT + MOR under safety; Defend = α1/β-AR + GR + AVP; Conserve = cytokines + suppressed DA; Rest/Repair = melatonin + adenosine + low monoamines.)*

---

### Artifact `E-CIW`: Chemical Interaction Web & Endocrine–Brain Loop Map

| Interaction Pair | Net Regulatory Effect on Policy Selection | Context Dependency | Overclaim Risk |
|---|---|---|---|
| **Dopamine × Cortisol** | Acute surges combine fuel access with high-vigor action | Chronic cortisol causes GR resistance & blunts DA | Treating cortisol as uniformly anti-motivational |
| **Dopamine × Cytokines** | Steepens effort discounting to fund immune defense | Reversible after acute illness; sticks in chronic inflammation | Calling immune conservation "psychological laziness" |
| **Dopamine × Metabolic Hormones** | Ghrelin invigorates effort; leptin/insulin/GLP-1 dampen cue salience | Central resistance breaks satiety feedback | Reducing peptides to mechanical fullness switches |
| **Norepinephrine × Acetylcholine** | Balances expected cue noise (ACh) vs. unexpected regime shift (NE) | High NE surge resets settled muscarinic/PFC configurations | Conflating attentional reset with memory storage |
| **Norepinephrine × Cortisol** | Amplifies threat salience and emotional memory consolidation | Adaptive in danger; toxic under non-resolving strain | Treating NE purely as panic without tracking value |
| **Serotonin × Dopamine** | Trades immediate vigor for patience and aversive restraint | Tonic DRN firing brakes impulsive striatal action | Framing 5-HT and DA as simple opposing mood liquids |
| **Oxytocin × Opioids & Cortisol** | Safety priors → HPA buffering & bonding; threat priors → in-group defense | Flips direction entirely based on perceived safety/out-group | Claiming oxytocin guarantees universal empathy |
| **Endocannabinoids × HPA Axis** | CB1 retrograde signaling terminates CRH/cortisol surges and gates extinction | Chronic stress upregulates FAAH, depleting AEA brake | Treating endocannabinoids purely as euphoria |
| **Orexin × Dopamine / Histamine** | Stabilizes continuous wakefulness and motivated state transitions | Loss fragments wake–sleep boundaries (narcolepsy) | Limiting orexin solely to appetite signaling |

---

### Artifact `E-PMM`: Pop-Neuro Myth Correction & Chemical Proxy-Risk Tables

| Pop-Neuro Myth | Core Biological Error | Systems-Neurobiology Reality | Canon-Safe Replacement Wording |
|---|---|---|---|
| **"Dopamine = Pleasure Juice"** | Confuses wanting/learning with hedonic liking | DA tracks RPE (`δ_n`), average reward rate (`R`), and effort valuation; MOR hotspots gate liking | "Dopamine modulates policy vigor, reward learning, and effort valuation along specific pathways." |
| **"Dopamine Detox"** | Treats brain transmitters like a toxin tank emptied by fasting | Receptor sensitivity and habit cues adapt via learning/context, not tank flushing | "Reducing high-salience intermittent cues recalibrates habit triggers and effort valuation." |
| **"Serotonin = Happiness / Chemical Imbalance"** | Reduces multi-receptor coping architecture to a mood-juice deficit | 5-HT1A buffers stress; 5-HT2A opens prior plasticity; DRN extends patience | "Serotonin modulates behavioral restraint, temporal horizon, aversive signaling, and coping plasticity." |
| **"Oxytocin = Love Molecule"** | Omits out-group defensiveness and ethnocentrism | Oxytocin amplifies social cue salience relative to safety or threat priors | "Oxytocin increases social-cue salience, supporting bonding or defensive in-group bias by context." |
| **"Cortisol = Toxic Stress Poison"** | Ignores vital morning awakening and acute fuel allocation | Cortisol mobilizes energy under anticipated demand; chronic unresolving load causes damage | "Cortisol allocates metabolic fuel for anticipated demand; chronic dysregulation impairs recovery." |
| **"Endorphins = Runner's High Only"** | Omits endocannabinoids and non-BBB peripheral peptide limits | Peripheral β-endorphin barely crosses BBB; central endocannabinoids + central opioids mediate post-exercise state | "Central endocannabinoid and opioid signaling coordinate relief, analgesia, and recovery states." |
| **"GLP-1 = Willpower in a Syringe"** | Moralizes metabolic/cue-salience signaling as injected character | GLP-1R signaling acts on hindbrain/hypothalamic/mesolimbic circuits to lower food-cue salience and appetite | "GLP-1 signaling alters satiety, food-cue salience, and metabolic reward valuation under specific physiological conditions." |
| **"Cytokines = Depression"** | Treats evolved host-defense retuning as random mental failure | Pro-inflammatory cytokines suppress striatal DA to finance immune repair | "Cytokine signaling retunes motivation toward conservation and healing during immune demand." |
| **"Testosterone = Pure Aggression"** | Ignores status-context moderation (cooperation vs. competition) | Testosterone increases valuation of status-maintenance policies shaped by social rules | "Testosterone modulates status-preservation valuation within prevailing social norms." |
| **"Adrenal Fatigue"** | Invents non-existent adrenal gland burnout | Chronic load involves central HPA/GR feedback dysregulation and MALT, not empty adrenals | "Chronic allostatic load alters central HPA feedback sensitivity and recovery capacity." |
| **"Neurotransmitter Personality Typing"** | Maps complex individuals to one dominant molecule | Motivation emerges from dynamic multi-system interactions across contexts | "Behavioral patterns reflect dynamic interactions across an integrated chemical tuning board and niche." |

#### Chemical Proxy-Risk Guardrails

- **Peripheral Blood Dopamine / Serotonin / Oxytocin:** Do **not** mirror central synaptic release (blood serotonin sits overwhelmingly in platelets; peripheral oxytocin correlates poorly with central volume transmission).
- **Single Salivary Cortisol Swabs:** Meaningless without waking time and multi-point diurnal slopes.
- **Serum Cytokines / Insulin / Leptin / Ghrelin / Testosterone:** Valid for peripheral metabolic, endocrine, or inflammatory clinical assessment; never standalone proofs of psychological character, willpower, or moral intent.
- **Pharmacological Responses:** Improvement on a drug affecting receptor X does **not** prove a pre-existing baseline deficiency of chemical X (*"aspirin cures headaches, but headaches are not an aspirin deficiency"*).

---

## 6. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`E-SCT` / `E-RCM` / `E-MTM` / `E-PMM`) |
|---|---|---|---|
| **Single-Molecule Storytelling** | Treating one chemical name as a full causal explanation | "Scrolling floods your brain with dopamine pleasure, then crashes you." | Apply `E-RCM` + `E-PMM`: specify intermittent reward-prediction/relief learning and cue salience, separating wanting from liking. |
| **Timescale Collapse** | Confusing fast phasic signals with weeks-long remodeling | "One stressful meeting causes permanent cortisol brain atrophy." | Apply `E-SCT` Timescale Continuum: separate acute adaptive mobilization (minutes) from chronic GR resistance/MALT (months). |
| **Peripheral-to-Central Proxy Leap** | Reading blood assays as direct brain states | "Her blood serotonin test is low, explaining her personality." | Apply `E-PMM` Proxy Guardrails: separate peripheral platelet/vascular pools from central neural circuits. |
| **Treatment-to-Etiology Fallacy** | Inferring baseline deficiency from drug response | "Because an SSRI helped, depression must be a serotonin shortage." | Apply `E-RCM` + `B-CWG`: note downstream plasticity and 5-HT1A/network adaptations rather than simple tank deficits. |
| **Moralizing Sickness or Metabolic Signaling** | Ignoring cytokine or metabolic effort-discounting shifts | "People recovering from viral illness or chronic inflammation just need grit." | Apply `E-MTM` + `E-CIW`: frame inflammatory reward blunting as biological capability constraint ("can't"), not preference ("won't"). |

---

## 7. Assistant Imitation Patterns

### Pattern 1: Replacing "Dopamine Detox" Folklore with Systems Neurobiology

- **Naive:** *"Take a 24-hour dopamine detox to flush out excess dopamine so your pleasure receptors reset and your motivation comes back."*
- **Canon-Disciplined (`E-RCM`, `E-PMM`):** *"You cannot literally drain or flush dopamine like a toxin tank, and dopamine is not simple pleasure juice—it tracks reward prediction errors, cue salience, and effort valuation. What actually helps when you step away from high-frequency feeds is reducing constant low-friction intermittent cues and interruption loops so everyday higher-effort tasks become competitive again in your effort-valuation landscape."*

### Pattern 2: Explaining Why Chronic Stress Impairs Focus Without Folk Psychology

- **Naive:** *"Stress floods you with toxic cortisol and panicky adrenaline, ruining your willpower."*
- **Canon-Disciplined (`E-RCM`, `E-CIW`):** *"Under acute threat or uncontrollable stress, high noradrenergic surges shift prefrontal binding from high-affinity α2A receptors (which normally sharpen working memory) to lower-affinity α1 receptors alongside elevated glucocorticoids, rapidly taking slow prefrontal control offline while prioritizing fast habitual and threat-monitoring circuits. That shift protects rapid survival in real danger, but becomes exhausting when triggered daily by unresolved workplace or financial strain."*

---

## 8. Boundary Discipline: What Report E Owns vs. Later Reports

Report E owns the **chemical tuning-board architecture**: signal classes, receptor/pathway specificity, tonic–phasic–chronic timescales, motivational state typologies, endocrine–brain loops, and pop-neuro myth guardrails (`E-SCT`..`E-PMM`). It hands off directly to **[Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics)** to assemble these chemical parameters into whole-organism coupled state-dynamics across stress, sleep architecture, circadian gating, immunity, and autonomic flexibility vs. state-lock.

---

## 9. Source Conflict and Debate Map

- **Monoamine Hypothesis vs. Network-Plasticity & Immunometabolic Accounts of Mood:** While legacy clinical communication popularized single-transmitter "chemical imbalance" metaphors, Moncrieff et al. (2023) highlighted weak direct evidence for low baseline serotonin in depression, whereas clinicians emphasize that serotonergic medications remain demonstrably effective for many patients via downstream neuroplasticity, emotional-processing shifts, and stress-buffering pathways (Carhart-Harris & Nutt, 2017; Harmer et al., 2017). **Canon Position:** Retire "chemical imbalance" folklore while preserving empirically verified receptor-mediated plasticity and stress-coping mechanisms without clinical overreach.
- **Intranasal Oxytocin Replication & Scope:** Early intranasal oxytocin studies reported dramatic universal trust increases; subsequent pre-registered replications found modest, highly context- and person-dependent effects (Shamay-Tsoory & Abu-Akel, 2016; Nave et al., 2015). **Canon Position:** Frame oxytocin strictly as a context-sensitive social-salience modulator (**Moderate Confidence**), never a universal prosocial switch.

---

## 10. Doctrine Capsule

1. A chemical name is **never an explanation**—always specify **receptor subtype, anatomical pathway, timescale, and ecological context** (`E-SCT`, `E-RCM`).
2. **Dopamine** tunes reward prediction error (`δ_n`), average reward rate (`R`), vigor, and effort valuation—never raw hedonic pleasure.
3. **Norepinephrine** tunes unexpected uncertainty and inverted-U PFC control (`α2A` focus vs. `α1/β` stress shift and astrocytic glycogenolysis); **acetylcholine** tunes expected uncertainty and sensory error precision.
4. **Serotonin** regulates waiting patience, aversive signaling, and bipartite stress coping (`5-HT1A` passive buffering vs. `5-HT2A` prior-relaxing plasticity).
5. **Opioids** gate consummatory liking (`MOR`) and stress-induced dysphoric braking (`KOR`); **endocannabinoids (`CB1`)** terminate HPA surges and enable fear extinction.
6. **Oxytocin** amplifies **social salience**—supporting bonding under safety and in-group defense under threat; **vasopressin** biases toward boundary and status defense.
7. **Cortisol**, **metabolic hormones (ghrelin, leptin, insulin, GLP-1)**, and **immune cytokines** directly rewrite mesolimbic effort-discounting and policy affordability (`E-CIW`).
8. Retire pop-neuro slogans permanently (`E-PMM`) and never read peripheral blood assays or drug responses as direct brain-tank deficits.

---

## 11. What Report E Gives the Canon

Report E installs the **chemical tuning-board** (`E-SCT`, `E-RCM`, `E-MTM`, `E-CIW`, `E-PMM`) connecting [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive engine and [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)'s metabolic ledger to real receptor- and hormone-level control parameters. It hands off directly to **[Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics)**, which tracks how stress, sleep, circadian timing, immunity, and autonomic balance couple into whole-organism operating states and recovery windows.

---

## Primary Anchor Bibliography

- Schultz, W., Dayan, P., & Montague, P. R. (1997). "A Neural Substrate of Prediction and Reward." *Science*, 275(5306), 1593–1599.
- Berridge, K. C., & Robinson, T. E. (1998). "What Is the Role of Dopamine in Reward: Hedonic Impact, Reward Learning, or Incentive Salience?" *Brain Research Reviews*, 28(3), 309–369.
- Berridge, K. C., & Kringelbach, M. L. (2015). "Pleasure Systems in the Brain." *Neuron*, 86(3), 646–664.
- Niv, Y., Daw, N. D., Joel, D., & Dayan, P. (2007). "Tonic Dopamine: Opportunity Costs and the Control of Response Vigor." *Psychopharmacology*, 191(3), 507–520.
- Cools, R. (2015). "The Cost of Dopamine for Dynamic Cognitive Control." *Current Opinion in Behavioral Sciences*, 4, 152–159.
- Westbrook, A., & Braver, T. S. (2016). "Dopamine Does Double Duty in Motivating Cognitive Effort." *Neuron*, 89(4), 695–710.
- Aston-Jones, G., & Cohen, J. D. (2005). "An Integrative Theory of Locus Coeruleus-Norepinephrine Function: Adaptive Gain and Optimal Performance." *Annual Review of Neuroscience*, 28, 403–450.
- Arnsten, A. F. T. (2009). "Stress Signalling Pathways that Impair Prefrontal Cortex Structure and Function." *Nature Reviews Neuroscience*, 10(6), 410–422.
- Yu, A. J., & Dayan, P. (2005). "Uncertainty, Neuromodulation, and Attention." *Neuron*, 46(4), 681–692.
- Hasselmo, M. E., & Sarter, M. (2011). "Modes and Models of Forebrain Cholinergic Neuromodulation of Cognition." *Neuropsychopharmacology*, 36(1), 52–73.
- Hertz, L., Xu, J., Song, D., Du, T., Li, B., Yan, E., & Peng, L. (2015). "Astrocytic Glycogenolysis: Mechanisms and Functions." *Metabolic Brain Disease*, 30(1), 317–333.
- Carhart-Harris, R. L., & Nutt, D. J. (2017). "Serotonin and Brain Function: A Tale of Two Receptors." *Journal of Psychopharmacology*, 31(9), 1091–1120.
- Miyazaki, K. W., Miyazaki, K., Tanaka, K. F., Yamanaka, A., Takahashi, A., Tabuchi, S., & Doya, K. (2014). "Optogenetic Activation of Dorsal Raphe Serotonin Neurons Enhances Patience for Future Rewards." *Current Biology*, 24(17), 2033–2040.
- Moncrieff, J., Cooper, R. E., Stockmann, T., Amendola, S., Hengartner, M. P., & Horowitz, M. A. (2023). "The Serotonin Theory of Depression: A Systematic Umbrella Review of the Evidence." *Molecular Psychiatry*, 28(8), 3243–3256.
- Harmer, C. J., Duman, R. S., & Cowen, P. J. (2017). "How Do Antidepressants Work? New Perspectives for Refining Future Treatment Approaches." *The Lancet Psychiatry*, 4(5), 409–418.
- Hill, M. N., Patel, S., Campolongo, P., Tasker, J. G., Wotjak, C. T., & Bains, J. S. (2010). "Functional Interactions between Stress and the Endocannabinoid System: From Synaptic Signaling to Behavioral Output." *Journal of Neuroscience*, 30(45), 14980–14986.
- Shamay-Tsoory, S. G., & Abu-Akel, A. (2016). "The Social Salience Hypothesis of Oxytocin." *Biological Psychiatry*, 79(3), 194–202.
- Nave, G., Camerer, C., & McCullough, M. (2015). "Does Oxytocin Increase Trust in Humans? A Critical Review of Research." *Perspectives on Psychological Science*, 10(6), 772–789.
- De Dreu, C. K. W., Greer, L. L., Handgraaf, M. J. J., Shalvi, S., Van Kleef, G. A., Baas, M., Ten Velden, F. S., Van Dijk, E., & Feith, S. W. W. (2010). "The Neuropeptide Oxytocin Regulates Parochial Altruism in Intergroup Conflict Among Humans." *Science*, 328(5984), 1408–1411.
- Picard, M., Juster, R.-P., & McEwen, B. S. (2014). "Mitochondrial Allostatic Load Puts the 'Gluc' Back in Glucocorticoids." *Nature Reviews Endocrinology*, 10(5), 303–310.
- Dantzer, R., O'Connor, J. C., Freund, G. G., Johnson, R. W., & Kelley, K. W. (2008). "From Inflammation to Sickness and Depression: When the Immune System Subjugates the Brain." *Nature Reviews Neuroscience*, 9(1), 46–56.
- Felger, J. C., & Miller, A. H. (2012). "Cytokine Effects on the Basal Ganglia and Dopamine Function: The Subcortical Source of Inflammatory Malaise." *Frontiers in Neuroendocrinology*, 33(3), 315–327.
- Li, J., Hu, Z., & de Lecea, L. (2014). "The Hypocretins/Orexins: Integrators of Multiple Physiological Functions." *British Journal of Pharmacology*, 171(2), 332–350.
- Eisenegger, C., Haushofer, J., & Fehr, E. (2011). "The Role of Testosterone in Social Interaction." *Trends in Cognitive Sciences*, 15(6), 263–271.
- Sapolsky, R. M. (2004). *Why Zebras Don't Get Ulcers* (3rd ed.). Holt Paperbacks.
- Sapolsky, R. M. (2017). *Behave: The Biology of Humans at Our Best and Worst*. Penguin Press.

---

# F. Stress, Sleep, Immunity, and Autonomic State Dynamics

## 1. Abstract

This report serves as the **organism-level state-dynamics manual** for Volume 2 of *Stunspot's Guide to Human Behavioral Neurobiology*. Rather than treating stress physiology, sleep architecture, circadian timing, immune signaling, and autonomic tone as separate lifestyle variables, Report F models them as one **tightly coupled regulatory matrix** governing when an organism mobilizes, defends, explores, affiliates, conserves, repairs, sleeps, or locks into overload. Distinguishing adaptive state switching from chronic state-lock—and rigorously auditing both wearable proxies and popular autonomic theories such as Polyvagal Theory—Report F supplies five operational artifacts (`F-SDM`, `F-SSL`, `F-SLF`, `F-RWM`, `F-PVA`).

---

## 2. Executive Orientation

Healthy human regulation is **not** permanent calm. Healthy regulation is **autonomic and neuroendocrine flexibility**: mobilizing energy swiftly when demand arrives, terminating mobilization once safety returns, sleeping deeply when protected, conserving energy during illness, engaging socially when safe, and returning to baseline without heroic willpower.

Systemic dysfunction arises when that state-switching architecture stalls into **state-lock**—when stressors remain uncontrollable, recovery windows are structurally blocked, sleep fragments, circadian clocks desynchronize, and low-grade inflammation feeds back into motivational blunting. For an AI assistant, understanding organism-level state dynamics stops the reflexive error of reading a state-locked nervous system as a defective personality or treating a smartwatch recovery score as clinical truth.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

Report F builds directly across Reports A–E: [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md)'s embodied multi-scale ontology (`A-MBM`, `A-CLG`), [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s proxy-risk and clinical boundaries (`B-EVM`, `B-CWG`, `B-PRX`), [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive/allostatic engine (`C-PCL`, `C-ABM`), [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)'s metabolic ledger and fatigue differentiation (`D-NEL`, `D-FAT`, `D-RST`), and [Report E](#e-neuromodulation-endocrine-signaling-and-motivational-tuning)'s chemical tuning-board (`E-SCT`..`E-PMM`). It assembles chemical parameters into whole-organism operating states through a five-stage progression:

```text
Demand Signal ──► Autonomic/Endocrine Mobilization ──► Immune/Sleep Coupling ──► Recovery Window or State-Lock ──► Baseline Remodeling
```

**Foundational Thesis:** Stress, sleep, circadian timing, immunity, and autonomic balance operate as one coupled regulatory system governing mobilization, defense, conservation, social engagement, and repair. Acute mobilization is adaptive; chronic breakdown emerges when ecological constraints block allostatic termination and recovery windows, locking the organism into rigid state-lock.

**Clinical Boundary:** Report F is explanatory systems physiology—never a diagnostic protocol or medical/lifestyle prescription for PTSD, depression, insomnia, dysautonomia, ME/CFS, long COVID, sleep apnea, or autoimmune disease.

---

## 4. Stress Mobilization, HPA Termination, and Endocannabinoid Braking

A strict distinction separates the **stressor** (the physical, metabolic, or psychosocial disruption) from the **stress response** (the organism's costly mobilization policy). Mobilization unfolds across two coordinated axes:

1. **Sympathetic–Adrenal–Medullary (SAM) Axis (Milliseconds–Seconds):** Preganglionic sympathetic outflow triggers adrenal medullary epinephrine/norepinephrine and terminal catecholamines—accelerating heart rate and ventilation, mobilizing glucose, sharpening sensory gating, inducing brief stress analgesia, and trafficking leukocytes to peripheral barriers.
2. **Hypothalamic–Pituitary–Adrenal (HPA) Axis (Minutes–Hours):** Parvocellular neurons in the hypothalamic **paraventricular nucleus (PVN)** release **CRH** and **AVP** into the hypophyseal portal vessels, stimulating **corticotroph cells of the anterior pituitary gland** to cleave POMC and secrete **ACTH**, which activates melanocortin-2 receptors in the adrenal **zona fasciculata** to release **cortisol**. Cortisol promotes gluconeogenesis, mobilizes free fatty acids, restrains inflammatory overshoot, and temporarily defers digestion, growth, and reproduction.

### Circadian, Ultradian, and Receptor-Mediated HPA Termination

Cortisol follows a sharp **cortisol awakening response (CAR)** peaking roughly 30–45 minutes after waking and declining toward an overnight nadir, overlaid on hourly ultradian secretory pulses. Termination depends on nuclear receptor balance: high-affinity **mineralocorticoid receptors (MR)** stay largely saturated at baseline to stabilize hippocampal inhibitory tone, whereas lower-affinity **glucocorticoid receptors (GR)** engage during circadian peaks and stress surges to drive negative feedback at pituitary, PVN, and hippocampus—fine-tuned intracellularly by `11β-HSD1` (cortisone → active cortisol) and `11β-HSD2` (cortisol inactivation).

The **endocannabinoid system (ECS)** gates both acute mobilization and allostatic termination (Hill et al., 2010):
- Under acute stress, CRH upregulates **FAAH**, rapidly lowering basolateral amygdala (BLA) **anandamide (AEA)** tone and releasing the tonic CB1 brake on HPA output, while rapid glucocorticoid-triggered **2-AG** modulates local synaptic disinhibition.
- During safety learning and **fear extinction**, retrograde endocannabinoid signaling at amygdalar and hypothalamic **CB1 receptors** dampens excitatory drive onto the PVN and restores GR-mediated shutdown.
- Under chronic uncontrollable strain, persistent FAAH upregulation, CB1 downregulation, and central **glucocorticoid resistance** uncouple feedback termination—promoting hippocampal/mPFC dendritic retraction alongside BLA dendritic hypertrophy (McEwen, 2007), or in some chronic trauma/exhaustion profiles, flattened diurnal slopes with hypocortisolism.

---

## 5. Sleep Architecture, Circadian Gating, and Neuroimmune Coupling

### Sleep as Daily State-Transition Repair

Guided by **Process S** (homeostatic adenosine accumulation) and **Process C** (circadian gating by the **suprachiasmatic nucleus [SCN]** entrained via retinal melanopsin `ipRGC` light signals; Borbély et al., 2016), human sleep cycles between **NREM** and **REM**:

- **Slow-Wave Sleep (N3 / SWS):** Synchronized cortical slow oscillations (0.5–4 Hz), marked locus coeruleus noradrenergic withdrawal, growth hormone release, parasympathetic dominance, synaptic down-scaling (SHY; Tononi & Cirelli, 2014), astrocytic glycogen rebuilding, and interstitial metabolite clearance dynamics (Xie et al., 2013; note human translation proxy caveats and active clearance-magnitude debate in Miao et al., 2024; sedative "pseudo-sleep" can suppress physiological sleep oscillations).
- **REM Sleep:** High cholinergic tone, low aminergic (NE/5-HT) tone, somatic muscle atonia, and affective memory integration—vulnerable to disruption when elevated nocturnal noradrenergic tone persists under chronic stress (Walker, 2017).

### Circadian Context Rule

**A biomarker without circadian context is a fortune cookie with decimals.** Cortisol, core temperature, HRV, glucose tolerance, melatonin, and immune cytokines swing dramatically across the 24-hour cycle. Shift work, irregular light exposure, and social jet lag impose real physiological misalignment costs independent of individual discipline.

### Neuroimmune Feedback & Locus Coeruleus Vulnerability

Chronic sleep fragmentation and unresolved stress link directly into **neuroimmune amplification**:
- Prolonged wakefulness and cellular strain elevate extracellular ATP, engaging microglial **P2X7 receptors**, `NF-κB/MAPK` signaling, and **NLRP3 inflammasome** maturation of `IL-1β`, `TNF-α`, and `IL-6`. Chronic cytokine elevation disrupts astrocytic glycogen handling and fragments SWS delta synchronization.
- Pro-inflammatory cytokines enter central signaling via fast vagal afferents (to NTS) and humoral endothelial pathways (`PGE2`), driving **sickness behavior**—energy conservation, hyperalgesia, social withdrawal, and insula/ventral-striatal reward blunting (Dantzer et al., 2008). Distinct immunometabolic profiles also diverge in appetite (e.g., cortisol-linked anorexia vs. insulin-resistant/inflammatory hyperphagic profiles in subsets of mood states; Simmons et al., 2016), while post-illness metabolic feedback (such as systemic ammonia/urea cues) modulates macronutrient aversion during recovery.
- *Preclinical Frontier Note (**Low–Moderate Confidence** for human stress translation):* Chronic high-tonic LC noradrenergic drive depletes astrocytic glycogen and impairs local neurovascular buffering; while early hyperphosphorylated tau appears in the human LC in postmortem aging staging (Braak et al., 2011), causal stress-to-LC-tau acceleration remains primarily demonstrated in rodent models rather than established in healthy human stress cohorts.

---

## 6. Autonomic State Dynamics, Recovery Windows, and Ecological Permission

The autonomic nervous system (ANS) coordinates **sympathetic** mobilization and **parasympathetic** (primarily vagal) slowing, digestion, and repair—not as a binary on/off switch, but as a multi-dimensional state space including co-activation (e.g., defensive freezing pairs high sympathetic drive with vagal motor/cardiac braking). **Respiratory sinus arrhythmia (RSA)**—heart-rate acceleration on inhalation and deceleration on exhalation—and **vagal efficiency (VE)** (the slope of cardiac period change per unit RSA shift) serve as indirect proxies of efferent cardiovagal control alongside **baroreflex sensitivity (BRS)**.

Crucially, **recovery is a state transition requiring ecological permission, not a private moral virtue**. Downshifting into parasympathetic recovery and restorative sleep requires objective boundary conditions: physical safety, social safety, low sensory load, circadian alignment, predictability, trusted co-regulation, and sufficient agency. Hostile workplaces, shift volatility, surveillance, financial precarity, and late-night alert streams emit continuous high-precision threat/demand signals that structurally block recovery regardless of personal intention.

---

## 7. Reusable Core Operational Artifacts (`F-SDM`, `F-SSL`, `F-SLF`, `F-RWM`, `F-PVA`)

### Artifact `F-SDM`: Organism State Dynamics & State-Dependent Policy Maps

| Operating State | Autonomic Profile | Endocrine & Immune Profile | Sleep / Circadian Impact | Cognitive & Policy Bias | Lock-In Risk | Confidence |
|---|---|---|---|---|---|---|
| **Safe Engagement** | Strong cardiovagal brake; stable RSA & vagal efficiency (VE) | Balanced diurnal cortisol; homeostatic immune monitoring | Intact sleep cycles & spindle density | Broad flexible attention; long horizon; play & affiliation | Minimal if niche remains safe | **High** |
| **Orienting** | Brief vagal deceleration; rapid sensory pause | Baseline unchanged | Brief arousal if nocturnal | Sharpened sensory gating; immediate information sampling | Minimal (transient) | **High** |
| **Focused Mobilization** | Moderate sympathetic rise; partial vagal withdrawal | Controlled anticipatory cortisol; leukocyte trafficking | Suppressed sleep drive during task | Narrowed task focus; efficient habit/goal execution | Chronic overwork without downshift | **High** |
| **Threat Mobilization** | High sympathetic drive; full vagal withdrawal | Strong SAM + HPA surge; acute-phase immune priming | Delayed sleep onset; nocturnal micro-arousals | Narrowed threat capture; short horizon; defensive scripts | Sympathetic dominance & baseline drift | **High** |
| **Defensive Freezing** | **Co-activated** high sympathetic + strong cardiovagal braking | High CRH & catecholamines; inflammatory priming | Severe sleep fragmentation | Locked hazard tracking; primed musculoskeletal tension | Chronic somatic tension / vigilance lock | **High** |
| **Shutdown Conservation** | Marked hypoarousal / autonomic withdrawal | Blunted/flat HPA reactivity in chronic entrapment | Disrupted SWS synchronization | Passive conservation; dissociation; minimal output | Chronic hypoarousal / dissociative lock | **Moderate** |
| **Sickness Behavior** | Strong subdiaphragmatic vagal afferent signaling | Elevated central/peripheral IL-1β, IL-6, TNF-α | Extended NREM SWS; suppressed REM | Interoceptive pain/malaise focus; withdrawal & anorexia | Persistent post-infectious conservation | **High** |
| **Inflammatory Malaise** | Blunted reactivity; lowered resting HRV | Elevated hs-CRP/IL-6; GR resistance | Truncated SWS delta depth | Reward hyposensitivity; elevated effort cost; avoidance | Chronic anhedonic flattening | **High** |
| **Sleep Pressure** | Progressive parasympathetic shift | Rising evening adenosine / melatonin | Escalating delta propensity | Attention lapses, microsleeps, high salience capture | Insomnia–hyperarousal interference | **High** |
| **Slow-Wave Repair (N3)** | Parasympathetic dominance; high overnight HRV | Growth hormone peak; cortisol nadir; immune repair | Synchronized 0.5–4 Hz delta waves | Synaptic down-scaling; offline consolidation | Micro-arousal fragmentation | **High** |
| **REM Recalibration** | Phasic autonomic variability; somatic atonia | Suppressed aminergic (NE/5-HT) tone | Late-night cycle dominance | Affective memory integration | Nocturnal NE intrusion / nightmares | **High** |
| **Recovery Window** | Accessible parasympathetic downshift; high VE | Stable MR baseline control; pro-resolving immune mediators | High restorative sleep efficiency | Open curiosity; multi-month planning; creativity | Eroded quickly by intrusive demands | **High** |
| **Overload / Allostatic Debt** | Narrowed autonomic dynamic range; rigid state-lock | Flattened cortisol slope or hypocortisolism; chronic microglial priming | Chronic SWS truncation | Executive collapse; rigid avoidance; survival-only horizon | Multi-month burnout lock requiring niche change | **High** |

---

### Artifact `F-SSL`: Stress–Sleep–Immune Coupling Loops & Autonomic Flexibility Model

#### Adaptive vs. Maladaptive Coupled Loops

```text
ADAPTIVE LOOP:
Predictable Demand ─► Acute SAM/HPA Mobilization ─► Successful Action ─► ECS/CB1 Termination
       ▲                                                                         │
       └──── Flexible Baseline ◄──── Immune Resolution ◄──── SWS/REM Repair ◄────┘

MALADAPTIVE CHRONIC LOOP:
Unresolved Demand ─► Sustained SAM/HPA & GR Resistance ─► Nocturnal NE / SWS Fragmentation
       ▲                                                                         │
       └── Further Threat Mobilization ◄─ Reduced Recovery Behavior ◄─ Cytokines & Reward Blunting
```

#### Autonomic Flexibility Model (Branch A vs. Branch B)

```text
BRANCH A — FLEXIBLE DEMAND MATCHING:
[Flexible Baseline] ─► [Mobilize] ─► [Act] ─► [ECS Downshift] ─► [SWS/REM Repair] ─► [Re-Engage] ─┐
         ▲                                                                                         │
         └─────────────────────────────────────────────────────────────────────────────────────────┘

BRANCH B — RIGID MOBILIZATION & STATE-LOCK:
[Rigid Mobilization] ─► [Failed Downshift (GR/AEA Loss)] ─► [Sleep Fragmentation] ─► [Microglial P2X7/NLRP3]
         ▲                                                                                     │
         └────────── [Baseline Structural Remodeling] ◄─────────── [Policy Narrowing] ◄────────┘
```

- **Branch A** sustains the energetic and autonomic headroom needed for complex affordance navigation and exploration in **[Report G](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)**.
- **Branch B** feeds directly into policy repertoire narrowing (**[Report G](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)**), social withdrawal (**[Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md)**), and nonlinear phase-transition hysteresis (**[Report K](../by-report/k-feedback-loops-phase-transitions-and-systemic-failure-modes.md)**).

---

### Artifact `F-SLF`: State-Lock Failure Modes, Acute-vs-Chronic Matrix & Sickness Differentials

| State-Lock / Differential Pattern | Primary Mechanism | Biological / Sleep Signature | Distinguishing Ecological Clue | Common Misread Trap | Clinical / Ethical Guardrail |
|---|---|---|---|---|---|
| **Hypervigilance Lock** | Tonic LC-NE firing; AEA depletion; BLA sensitization | Flattened evening cortisol; hyper-scanning | Persistent surveillance, hazard, or relational volatility | Labeled fixed "anxious trait" | Honor threat history before judging trait |
| **Sympathetic Dominance** | Suppressed cardiovagal brake; upregulated adrenergic drive | High RHR; compressed HRV; short horizon | Unpredictable demands, alert overload | Every fast heart rate called "panic" | Screen cardiovascular/metabolic causes |
| **Insomnia–Hyperarousal Lock** | Nocturnal NE leakage blocking SWS entry | Long sleep latency; fragmented nights | Nighttime light, shift work, bedroom threat conditioning | Blamed purely on weak sleep hygiene | Distinguish from primary sleep apnea |
| **Acute Sickness Conservation** | Vagal/humoral IL-1β, IL-6, TNF-α retuning | Fever/chills, extended SWS, REM drop | Active infection or tissue injury | Called depression or laziness | Never push exertion during acute infection |
| **Chronic Inflammatory Malaise** | Persistent low-grade CRP/IL-6 blunting striatal DA | Truncated SWS; flat reward sensitivity; no acute fever | Chronic visceral/metabolic/immune strain | Moralized as apathy or low grit | Pep talks fail without addressing inflammation |
| **Post-Viral / Post-Exertional Fatigue** | Multi-system autonomic, vascular, immune, or bioenergetic dysfunction | Orthostatic intolerance; 12–48h delayed crash (PEM) | Disproportionate crash after minor exertion | Dismissed as deconditioning or anxiety | Forced graded exercise is contraindicated |
| **Burnout Allostatic Overload** | GR desensitization; flattened diurnal slope; multi-month debt | Flat HRV range; unrefreshing weekends | Multi-year high-demand, low-agency ecology | Treated as time-management flaw | Recovery requires ecological/workload overhaul |
| **Sleep-Deprivation Fatigue** | High Process S adenosine accumulation | Microsleeps, PVT lapses, high sugar craving | Restricted sleep opportunity / shift schedules | Confused with structural burnout | Resolves visibly with consecutive protected sleep |
| **Social-Defeat Withdrawal** | Social-evaluative HPA + cytokine mobilization | Nocturnal arousal; submissive hiding | Acute humiliation, status loss, hostile coalition | Labeled low self-esteem or introversion | Requires social safety before exposure |
| **Freeze / Shutdown Conservation** | Extreme co-activation (freeze) or hypoarousal withdrawal | Dissociation; rigid immobility or flatness | Inescapable entrapment or overwhelming threat | Labeled compliance, calm, or laziness | Exclude acute medical shock/dehydration |

#### Acute vs. Chronic Contrast Rule

Acute stress, acute cortisol surges, acute sympathetic drive, acute inflammation, and acute sickness withdrawal are **adaptive protective maneuvers**. Pathology emerges from **chronic persistence without termination**—never conflate a 10-minute mobilization spike with months-long allostatic overload.

---

### Artifact `F-RWM`: Recovery Window Map & Circadian Timing Table

#### Recovery Permission Conditions

Recovery requires structural access across four clusters:
1. **Safety Permissions:** Physical safety, social safety, trusted co-regulation, and genuine agency/controllability over demands.
2. **Temporal Permissions:** Protected sleep opportunity (7–9 h typical adult need), circadian alignment with endogenous chronotype, and uninterrupted time blocks free of nocturnal alerts.
3. **Sensory & Cognitive Permissions:** Low ambient sensory load, reduced precision/error-penalty pressure, and simplified physical/digital environments.
4. **Somatic Permissions:** Metabolic/nutritional stability and resolution of active infectious or inflammatory loads.

#### Key Circadian Timing Vectors

| Biological Vector | Endogenous Rhythm | Regulatory Role | Disruption Pattern | Canon-Safe Interpretation |
|---|---|---|---|---|
| **Cortisol** | Sharp CAR 30–45 min post-waking; midnight nadir | Anticipatory fuel & vascular mobilization | Flattened diurnal slope; elevated midnight nadir | Clock-aligned mobilization curve—never single-point "stress truth" |
| **Melatonin** | Low in daylight; rises post-dusk; peaks ~02:00–04:00 | Circadian dark-phase gating (not mechanical sedative) | Suppressed/delayed by late blue-enriched light | Endogenous biological night timing signal |
| **Adenosine (Process S)** | Accumulates across waking; clears in SWS | Homeostatic metabolic sleep pressure | Masked temporarily by caffeine antagonism | Accumulated waking metabolic cost signal |
| **Core Body Temperature** | Nadir ~2 h before natural waking; late-afternoon peak | Metabolic pacing & sleep-onset gating | Flattened amplitude; shifted phase | Thermodynamic circadian phase marker |
| **Glucose Tolerance** | Higher in biological morning; declines late evening | Aligns nutrient handling with active phase | Late-night insulin resistance under shift work | Temporal metabolic gating—not pure dietary morality |
| **Immune Cytokines** | Coordinated nocturnal SWS tissue-repair rhythm | Immune memory & cellular repair | Daytime pro-inflammatory spillover | Timed allocation of host-defense investment |
| **Light Exposure** | Bright daytime spectrum; darkness overnight | Primary zeitgeber entraining SCN via ipRGCs | Dim days + bright late-night screens | Primary external circadian permission signal |

---

### Artifact `F-PVA`: Autonomic Proxy-Risk Table & Polyvagal Theory Audit

#### Autonomic & Endocrine Proxy-Risk Summary

| Proxy | Direct Measurement | Common Overclaim | Key Biophysical Confounds | Canon-Safe Wording |
|---|---|---|---|---|
| **HRV / RSA** | Beat-to-beat R–R interval variability / respiratory modulation | Moral resilience score or proof of "social safety system" | Respiration rate, tidal volume, posture, alcohol, fitness, age | "Context-sensitive indirect proxy of cardiovagal modulation." |
| **Resting Heart Rate (RHR)** | Beats per minute at rest | Proof of psychological anxiety | Fever/subclinical infection, dehydration, heat, digestion | "Indicator of gross cardiovascular and metabolic demand." |
| **Skin Conductance (EDA)** | Eccrine sweat-gland sympathetic cholinergic conductance | Proof of fear, guilt, or deceit | Ambient heat/humidity, movement, non-specific arousal | "Measures sympathetic arousal velocity, not discrete emotion." |
| **Salivary Cortisol / CAR** | Unbound salivary glucocorticoid at sampling time | Single-sample burnout or trauma proof | Waking-time logging error, food/oral blood, circadian phase | "Indexes diurnal HPA mobilization when sampled serially." |
| **Wearable Recovery Score** | Proprietary black-box blend of optical HR/HRV/motion | Objective clinical readiness or permission to work | Sensor fit, algorithm updates, orthosomnia feedback | "Black-box algorithmic estimate of peripheral cardiovascular trends." |
| **Subjective Stress / Fatigue** | Phenomenological self-report scale | Identical to cortisol or ATP depletion | Alexithymia, cultural norms, flat hypocortisolism | "Captures conscious appraisal of load; triangulate biologically." |

#### Balanced Polyvagal Theory Audit (Grossman & Taylor, 2007; Neuhuber & Berthoud, 2022; Grossman, 2023)

| Construct | Useful Clinical / Heuristic Insight | Established Physiology | Contested / Refuted Evolutionary Claim | Canon-Safe Formulation |
|---|---|---|---|---|
| **Social Engagement & Vagal Brake** | Links facial/vocal expressivity with rapid cardiac autonomic modulation | Myelinated vagal fibers from **nucleus ambiguus (NAmb)** rapidly brake the SA node alongside cranial nerve social muscles | Claim that myelinated cardiac vagus and RSA are unique mammalian evolutions absent in non-mammals (refuted by comparative vertebrate neuroanatomy) | "Coordination of facial/vocal signaling with rapid NAmb cardiovagal modulation." |
| **"Dorsal Vagal Shutdown"** | Normalizes severe hypoarousal/immobilization as protective conservation rather than laziness | **Dorsal motor nucleus of the vagus (DMNX)** primarily regulates subdiaphragmatic gut/visceral functions with minimal cardiac-rate effect in mammals | Claim that DMNX drives lethal "reptilian" bradycardia, vasovagal syncope, and emotional dissociation (vasovagal syncope involves sympathetic vascular withdrawal + NAmb vagal slowing) | "Severe hypoarousal / conservation state-lock (avoid false reptilian-DMNX anatomy claims)." |
| **Defensive Freeze** | Recognizes immobility under threat as active survival physiology | High-arousal **co-activation** of sympathetic mobilization and NAmb vagal/motor braking | Framing freeze as a passive low-energy dorsal vagal collapse | "High-arousal autonomic co-activation maintaining primed readiness." |
| **Vagal Tone = Virtue / Safety** | Highlights autonomic flexibility in emotion regulation | Resting RSA correlates modestly with regulatory capacity across contexts | Treating RSA as direct vagal nerve traffic or moralized personal virtue | "Resting RSA is an indirect, respiration-confounded cardiovagal proxy." |
| **"Trauma Stored in Body"** | Affirms somatic, autonomic, and neuroendocrine impact of chronic threat | Chronic stress drives HPA/ECS/amygdala remodeling and baseline shifts | Treating trauma as literal stored liquid/memory inside skeletal muscle fibers | "Chronic allostatic overload durably recalibrates autonomic, endocrine, and threat-circuit baselines." |

---

## 8. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`F-SDM` / `F-SSL` / `F-SLF` / `F-RWM` / `F-PVA`) |
|---|---|---|---|
| **Polyvagal Pseudoneuroanatomy** | Repeating refuted reptilian/DMNX claims as settled biology | "Your ancient dorsal vagal reptile nerve shut down your heart during that meeting." | Apply `F-PVA`: retain the valid autonomic-state insight while correcting NAmb vs. DMNX physiology and comparative anatomy. |
| **Circadian-Blind Biomarker Reading** | Interpreting cortisol, glucose, or HRV without time-of-day context | "Your 8 AM cortisol is high—you must be chronically stressed!" | Apply `F-RWM`: reference against the normal morning CAR peak and multi-point diurnal curve. |
| **Orthosomnia / Tracker Worship** | Letting black-box consumer wearable scores dictate distress | "My watch says 42% recovery and low REM, so my brain is damaged today." | Apply `F-PVA`: distinguish optical actigraphy estimates from clinical PSG and avoid inducing stress from noisy scores. |
| **Individualizing Blocked Recovery** | Offering breathwork/hacks as substitutes for unsafe environments | "Just do box breathing to fix your nervous system during 70-hour night shifts." | Apply `F-RWM`: name ecological permission barriers (safety, shift schedules, agency) explicitly alongside any self-regulation tools. |
| **Time-Collapse Error** | Equating adaptive acute mobilization with chronic overload | "Any stress spike damages your hippocampus." | Apply `F-SLF`: separate adaptive acute mobilization from non-resolving chronic state-lock. |

---

## 9. Assistant Imitation Patterns

### Pattern 1: Correcting Polyvagal Overclaim Without Dismissing Lived Somatic Experience

- **Naive:** *"When you went numb in that confrontation, your primitive reptilian dorsal vagus nerve hijacked your heart into a shutdown state."*
- **Canon-Disciplined (`F-PVA`, `F-SDM`):** *"Going flat or numb during an overwhelming confrontation is a real protective hypoarousal/conservation response when active defense or escape feels unsafe or blocked. Comparative physiology does not support the popular 'reptilian dorsal vagus' story—in mammals the dorsal motor nucleus mainly serves gut functions—so it is more accurate to frame this as an autonomic state-lock triggered by threat overload rather than an ancient reptile circuit taking over."*

### Pattern 2: Interpreting Sleep–Stress–Inflammation Entanglement

- **Naive:** *"You just need stronger sleep discipline and a stricter bedtime routine to stop feeling tired and unmotivated."*
- **Canon-Disciplined (`F-SSL`, `F-RWM`):** *"Unresolved daytime threat, irregular schedules, and fragmented sleep form a coupled feedback loop: sustained noradrenergic arousal fragments deep slow-wave sleep, which amplifies pro-inflammatory cytokine signaling, which in turn blunts striatal reward sensitivity and raises the perceived effort cost of recovery habits. Breaking the loop usually requires changing ecological recovery permissions—light timing, night-time alert removal, and workload predictability—not just lecturing yourself about discipline."*

---

## 10. Boundary Discipline: What Report F Owns vs. Later Reports

Report F owns **whole-organism coupled state dynamics**: SAM/HPA mobilization and ECS termination, sleep and circadian architecture, neuroimmune sickness behavior, autonomic flexibility vs. state-lock, ecological recovery permissions, and Polyvagal/autonomic proxy audits (`F-SDM`..`F-PVA`). It hands off directly to **[Report G](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)**, which maps how these visceral states deform the **perceived affordance landscape** and govern real-world foraging, avoidance, habits, and decision-making under constraint.

---

## 11. Source Conflict and Debate Map

- **Polyvagal Theory vs. Comparative Autonomic Physiology:** Porges' Polyvagal Theory shaped trauma-informed clinical language around autonomic states and social safety, while comparative neuroanatomists and psychophysiologists (Grossman & Taylor, 2007; Neuhuber & Berthoud, 2022; Grossman, 2023) demonstrate that its core evolutionary and DMNX cardiac claims contradict vertebrate anatomy. **Canon Position:** Preserve the validated clinical focus on autonomic flexibility and safety cues while strictly retiring the refuted phylogenetic/DMNX claims (`F-PVA`).
- **Inflammatory Depression Subtypes vs. General Mood Models:** Pro-inflammatory cytokines clearly induce sickness behavior and account for reward-blunting phenotypes in a meaningful clinical subset (elevated CRP/IL-6), yet most individuals with depressive syndromes do not exhibit uniform high inflammation (Felger & Miller, 2012; Raison & Miller, 2013). **Canon Position:** Treat inflammatory malaise as one major degenerate pathway (`F-SLF`), never a universal mono-causal theory of depression.

---

## 12. Doctrine Capsule

1. **Healthy regulation is flexible state switching**, not permanent calm—mobilize cleanly, terminate cleanly, repair deeply.
2. Separate the **stressor** from the **stress response**; acute SAM/HPA mobilization is adaptive, while chronic failed termination drives allostatic overload (`F-SSL`).
3. **Endocannabinoid CB1 signaling** gates HPA-axis termination and fear extinction; chronic stress erodes both GR feedback and AEA braking.
4. **A biomarker without circadian context is a fortune cookie with decimals** (`F-RWM`)—always anchor cortisol, temperature, HRV, and glucose to biological phase.
5. **Sleep (Process S + Process C)** is daily regulatory repair; keep human glymphatic clearance proxies and wearable sleep stages honestly bounded.
6. **Sickness behavior** is an active immune-driven conservation policy, not laziness or moral defect (`F-SLF`).
7. **Recovery access is an ecological property** (`F-RWM`)—breathing hacks cannot replace physical safety, sleep opportunity, or structural agency.
8. Audit **Polyvagal Theory** cleanly (`F-PVA`): keep NAmb vagal-brake and safety-cue insights while retiring refuted reptilian/DMNX anatomy claims.

---

## 13. What Report F Gives the Canon

Report F supplies the **whole-organism operating-state layer** (`F-SDM`, `F-SSL`, `F-SLF`, `F-RWM`, `F-PVA`) coupling stress, sleep, circadian timing, immunity, and autonomic flexibility. It hands off directly to **[Report G](#g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint)**, which translates these somatic operating states into real-world behavioral ecology, affordance landscapes, and decision-making under constraint.

---

## Primary Anchor Bibliography

- McEwen, B. S. (2007). "Physiology and Neurobiology of Stress and Adaptation: Central Role of the Brain." *Physiological Reviews*, 87(3), 873–904.
- Sapolsky, R. M., Romero, L. M., & Munck, A. U. (2000). "How Do Glucocorticoids Influence Stress Responses? Integrating Permissive, Suppressive, Stimulatory, and Preparative Actions." *Endocrine Reviews*, 21(1), 55–89.
- de Kloet, E. R., Joëls, M., & Holsboer, F. (2005). "Stress and the Brain: From Adaptation to Disease." *Nature Reviews Neuroscience*, 6(6), 463–475.
- Hill, M. N., Patel, S., Campolongo, P., Tasker, J. G., Wotjak, C. T., & Bains, J. S. (2010). "Functional Interactions between Stress and the Endocannabinoid System: From Synaptic Signaling to Behavioral Output." *Journal of Neuroscience*, 30(45), 14980–14986.
- Borbély, A. A., Daan, S., Wirz-Justice, A., & Deboer, T. (2016). "The Two-Process Model of Sleep Regulation: A Reappraisal." *Journal of Sleep Research*, 25(2), 131–143.
- Tononi, G., & Cirelli, C. (2014). "Sleep and the Price of Plasticity: From Synaptic and Cellular Homeostasis to Memory Consolidation and Integration." *Neuron*, 81(1), 12–34.
- Xie, L., Kang, H., Xu, Q., Chen, M. J., Liao, Y., Thiyagarajan, M., O'Donnell, J., Christensen, D. J., Nicholson, C., Iliff, J. J., Takano, T., Deane, R., & Nedergaard, M. (2013). "Sleep Drives Metabolite Clearance from the Adult Brain." *Science*, 342(6156), 373–377.
- Miao, A., Luo, T., Hsieh, B., Edge, C. J., Gridley, M., Wong, R. T. C., Constandinou, T. G., Wisden, W., & Franks, N. P. (2024). "Brain Clearance Is Reduced During Sleep and Anesthesia." *Nature Neuroscience*, 27(6), 1046–1050.
- Walker, M. (2017). *Why We Sleep: Unlocking the Power of Sleep and Dreams*. Scribner.
- Irwin, M. R. (2019). "Sleep and Inflammation: Partners in Sickness and in Health." *Nature Reviews Immunology*, 19(11), 702–715.
- Dantzer, R., O'Connor, J. C., Freund, G. G., Johnson, R. W., & Kelley, K. W. (2008). "From Inflammation to Sickness and Depression: When the Immune System Subjugates the Brain." *Nature Reviews Neuroscience*, 9(1), 46–56.
- Felger, J. C., & Miller, A. H. (2012). "Cytokine Effects on the Basal Ganglia and Dopamine Function: The Subcortical Source of Inflammatory Malaise." *Frontiers in Neuroendocrinology*, 33(3), 315–327.
- Raison, C. L., & Miller, A. H. (2013). "The Evolutionary Significance of Depression in Pathogen Host Defense (PATHOS-D)." *Molecular Psychiatry*, 18(1), 15–37.
- Simmons, W. K., Burrows, K., Avery, J. A., Kerr, K. L., Bodurka, J., Savage, C. R., & Drevets, W. C. (2016). "Depression-Related Increases and Decreases in Appetite: Dissociable Patterns of Aberrant Activity in Reward and Interoceptive Neurocircuitry." *American Journal of Psychiatry*, 173(4), 418–428.
- Grossman, P., & Taylor, E. W. (2007). "Toward Understanding Respiratory Sinus Arrhythmia: Relations to Cardiac Vagal Tone, Evolution and Biobehavioral Functions." *Biological Psychology*, 74(2), 263–285.
- Neuhuber, W. L., & Berthoud, H. R. (2022). "Functional Anatomy of the Vagus System: How Does the Polyvagal Theory Comply?" *Biological Psychology*, 174, 108425.
- Grossman, P. (2023). "Fundamental Challenges and Likely Refutations of the Five Basic Premises of the Polyvagal Theory." *Biological Psychology*, 180, 108589.
- Baron, K. G., Abbott, S., Jao, N., Manalo, N., & Mullen, R. (2017). "Orthosomnia: Are Some Patients Taking the Quantified Self Too Far?" *Journal of Clinical Sleep Medicine*, 13(2), 351–354.
- Braak, H., Thal, D. R., Ghebremedhin, E., & Del Tredici, K. (2011). "Stages of the Pathologic Process in Alzheimer Disease: Age Categories from 1 to 100 Years." *Journal of Neuropathology & Experimental Neurology*, 70(11), 960–969.
- Roenneberg, T., Allebrandt, K. V., Merrow, M., & Vetter, C. (2012). "Social Jetlag and Obesity." *Current Biology*, 22(10), 939–943.

---

# G. Behavioral Ecology, Affordance Landscapes, and Decision Under Constraint

## 1. Abstract

This report closes **Volume 2 (Major Operating Domains I)** by formalizing the **action-selection ecology** of human behavior. Moving past idealized unconstrained rational-choice models and moralized "irrationality" labels, Report G shows how the somatic states, metabolic budgets, and chemical parameters established in Reports C–F actively deform the organism's **perceived affordance landscape** before conscious deliberation begins. Integrating ecological psychology, optimal and information foraging theory, bounded/ecological rationality, habit automation, risk-sensitive choice under scarcity, and the social price of action, Report G delivers four operational artifacts (`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`).

---

## 2. Executive Orientation

Human beings never choose from an abstract, unpriced menu of theoretically available options. Two people can stand in the exact same room, share the exact same institutional handbook, and look at the exact same opportunity—yet inhabit completely different **perceived action landscapes** depending on their sleep debt, inflammatory load, material scarcity, trauma priors, skill history, and social vulnerability.

For an AI assistant, this lens turns baffling behavioral patterns—procrastination, avoidance, risk-seeking under poverty, staying in depleted jobs, people-pleasing, comfort locking, doomscrolling—from moral failures into legible outputs of **local rationality under constraint**, while simultaneously showing how short-term survival policies can recursively shrink future freedom.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

Report G inherits [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md)'s embodied ontology (`A-MBM`, `A-CLG`), [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s epistemic discipline (`B-EVM`, `B-CWG`, `B-PRX`), [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive/allostatic control loop (`C-PCL`, `C-IPM`), [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)'s metabolic ledger (`D-NEL`, `D-CCS`, `D-FAT`), [Report E](#e-neuromodulation-endocrine-signaling-and-motivational-tuning)'s chemical tuning-board (`E-MTM`), and [Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics)'s whole-organism state-dynamics (`F-SDM`, `F-SSL`). It translates internal operating state into situated behavior along one core chain:

```text
Somatic State × Environment Geometry ─► Perceived Affordances ─► Constraint Pricing ─► Policy Selection ─► Feedback ─► Niche / Habit Update
```

**Foundational Thesis:** Decision-making under constraint is not abstract utility maximization; it is **state-dependent affordance navigation**. Organisms select policies by estimating what appears available, affordable, safe, timely, socially permissible, metabolically sustainable, and likely to reduce uncertainty or secure value inside their local niche. **State shapes affordance; affordance shapes policy; policy reshapes niche.**

**Scope Boundary:** Report G owns general behavioral ecology, affordance landscapes, foraging, avoidance, habits, scarcity, and social pricing. Dedicated treatment of coalition dynamics, status, and shame follows in **[Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md)**; cultural narratives and institutions in **[Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md)**; engineered digital attention ecologies in **[Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)**; nonlinear cascades in **[Report K](../by-report/k-feedback-loops-phase-transitions-and-systemic-failure-modes.md)**; and diagnostic guardrails plus runtime unification in **[Report L](../by-report/l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md)**.

---

## 4. Affordance Landscapes and Objective vs. Perceived Terrain

Rooted in ecological psychology (Gibson, 1979) and radical embodied active inference (Bruineberg & Rietveld, 2014), an **affordance** is a relational action possibility emerging between an organism's capabilities/state and its environment's physical, social, and institutional geometry. Critically, the **objective environment** (raw physical infrastructure and formal rules) diverges sharply from the **perceived affordance landscape** filtered by bodily state, skill, threat priors, and social status:

- **Affordance Suppression & Narrowing:** Fatigue, sleep debt, systemic inflammation, and acute threat shrink visible options—deleting multi-step, exploratory, and long-horizon actions (**"fatigue prunes the affordance landscape"**). In clinical fatigue and cytokine-challenge neuroimaging cohorts, blunted basal ganglia reactivity (including caudate and globus pallidus / ventral striatal circuits; Capuron et al., 2012; Miller et al., 2014) tracks with heightened subjective effort cost and narrowed behavioral vigor.
- **Affordance Inflation:** Under exhaustion or precarity, low-friction short-term relief options (scrolling, avoidance, high-calorie comfort) command disproportionate precision and salience.
- **Affordance Expansion (Agency):** Agency is not a fixed inner essence; it scales dynamically when recovery windows, physical/social safety, legible rules, and external scaffolds reopen complex pathways.

---

## 5. Ecological Rationality, Scarcity, Foraging, and Habits

### Bounded & Ecological Rationality

In complex real-world environments ("large worlds" with finite time, energy, and imperfect data), global optimization is computationally intractable (Simon, 1956). Organisms **satisfice** and deploy an adaptive toolbox of **fast and frugal heuristics** (Gigerenzer & Gaissmaier, 2011) that trade abstract optimality for speed, robustness, and energy conservation. Hence the canon's core behavioral-ecology rule: **irrationality is often rationality evaluated outside the constraint field that produced it.**

### Scarcity Makes the Future Expensive

Material, financial, temporal, sleep, or safety scarcity compresses planning horizons and drives steep **temporal discounting** (Mullainathan & Shafir, 2013; Stephens & Krebs, 1986). Near survival boundaries, variance matters as much as mean yield (**risk-sensitive foraging**; Caraco et al., 1980; Kacelnik & Bateson, 1996): when safe low-variance options guarantee deficit, choosing high-variance risks can be mathematically survival-maximizing. Both *objective material precarity* and *learned/platform-manufactured precarity* produce similar horizon compression—yet require very different interventions.

### Optimal & Information Foraging

Under **Charnov's Marginal Value Theorem (MVT)** (Charnov, 1976), an optimal forager leaves a depleting patch when instantaneous intake falls below the global environment's average return rate (incorporating travel, search, handling, and safety costs). High travel/search costs trap organisms in depleted jobs, relationships, or neighborhoods; near-zero digital travel costs turn human **informavores** (Pirolli & Card, 1999) toward hyper-frequent patch switching guided by **information scent** (deepened in [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)).

### Habits as Control-Cost Reduction

Because **model-based control** (simulating multi-step future contingencies) carries steep prefrontal energy costs, corticostriatal loops progressively offload repeated cue–action sequences into **model-free habits** (Yin & Knowlton, 2006; Wood & Rünger, 2016):

> **Canonical Habit Definition:** A habit is a learned policy that reduces control cost by making action increasingly cue-triggered, low-deliberation, and resistant to goal revaluation.

Habits are vital metabolic shortcuts—until **the environment changes faster than the policy updates**, or stress/fatigue takes model-based control offline and triggers automated relapse.

### Avoidance, Niche Mismatch, and Recursive Niche Construction

**Avoidance is a valid short-term regulatory control strategy** that rapidly drops autonomic distress and shields against real danger. It turns destructive under two recursive laws:
1. **Short-Term Regulation Becomes Long-Term Constraint:** Avoiding an ambiguous or distressing context halts corrective environmental sampling, preventing extinction learning and progressively shrinking the future affordance landscape (Hayes et al., 2006).
2. **Niche Mismatch & Niche Construction:** **A policy can be rational in the niche that shaped it and maladaptive in the niche that inherits it.** Hypervigilance, secrecy, people-pleasing, or hoarding forged in volatile or punitive environments persist into safer niches—and defensive actions can recursively reshape social environments (pushing away allies, triggering institutional penalties) so the external world comes to confirm the internal threat prior.

### The Social Price of Action

An option can be physically unobstructed and financially free yet functionally impassable because of its **social price of action**—the expected reputational, relational, status, or exclusion penalty attached to executing it (asking for help, resting visibly, admitting doubt, setting boundaries, refusing unfair demands, reporting harm).

---

## 6. Reusable Core Operational Artifacts (`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`)

### Artifact `G-ALM`: Affordance Landscape & Constraint-to-Policy Maps

#### Ten Affordance Classes

| Affordance Type | Action Made Possible | What Amplifies Salience | What Raises Cost | Primary Failure Mode | Deepened In |
|---|---|---|---|---|---|
| **Physical** | Locomotion, object manipulation | Spatial proximity, clear visibility | Biomechanical friction, injury, fatigue | Overexertion or unsafe exposure | [Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics) & [Report L](../by-report/l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md) |
| **Metabolic** | Nutrition, hydration, thermal balance | Deficit signals, scarcity | Search/handling time, cost | Hyper-palatable over-harvesting | [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) & [Report E](#e-neuromodulation-endocrine-signaling-and-motivational-tuning) |
| **Social** | Alliance, care, co-regulation | Warm prosody, trusted proximity | Reputational/shame tax, relational labor | Compliance traps or isolation | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) |
| **Institutional** | Legal recourse, credentials, services | Legible rules, formal channels | Bureaucratic friction, eligibility barriers | Administrative paralysis, alienation | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) & [Report L](../by-report/l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails.md) |
| **Technological** | Extended reach, cognitive offloading | Clear UI cues, accessibility | Learning curve, financial access | Deskilling, algorithmic dependency | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) |
| **Cultural / Narrative** | Role participation, shared scripts | Familiar symbols, group identity | Divergence friction, identity mismatch | Rigid unreflective script compliance | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) |
| **Temporal** | Sequencing, window-bound execution | Deadlines, schedule legibility | Opportunity cost of competing timelines | Mistiming, deadline paralysis | [Report K](../by-report/k-feedback-loops-phase-transitions-and-systemic-failure-modes.md) |
| **Deontic** | Binding commitments, rule-governed acts | Normative/obligatory markers | Autonomy limits, sanction risk | Over-binding to exploitative rules | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) & [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) |
| **Predatory** | Instant relief/novelty capture | Engineered hyper-salience, zero friction | Long-term agency/recovery erosion | Compulsive platform/debt capture | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) & [Report K](../by-report/k-feedback-loops-phase-transitions-and-systemic-failure-modes.md) |
| **Recovery** | Parasympathetic downshift, sleep, play | Safety, quiet, dark, protected time | Social/economic penalty for pausing | Blocked recovery & chronic state-lock | [Report F](#f-stress-sleep-immunity-and-autonomic-state-dynamics) |

#### Constraint-to-Policy Map & Repertoire Width

| Constraint | Dominant Policy Bias | Adaptive Logic | Maladaptive Risk | Confidence | Canon-Safe Wording |
|---|---|---|---|---|---|
| **Material Scarcity** | Short-horizon temporal discounting; risk-sensitivity | Protects immediate survival near existential floor | Deletes long-term asset building | **High** | "Scarcity-compressed planning horizon." |
| **Acute Threat** | Immediate escape, defense, or freeze | Minimizes physical/social injury | Generates excessive false alarms if prolonged | **High** | "Acute defensive script narrowing." |
| **Chronic Threat** | Overgeneralized avoidance & checking | Insulates against unpredicted trauma | Progressive affordance contraction | **High** | "Threat-calibrated avoidance and survival bias." |
| **Uncertainty / Ambiguity** | Ambiguity aversion; default retention | Avoids ruinous bets on unmapped odds | Stagnation; refusal of learning | **High** | "Ambiguity-driven policy hesitation." |
| **Volatility** | Rapid patch switching & exploration | Tracks shifting resource distributions | Prevents skill consolidation | **Moderate** | "Volatility-sensitive exploratory switching." |
| **Fatigue / Sleep Debt** | Habit fallback; salience capture; lower inhibition | Protects overdrawn metabolic ledger | Tactical errors; cue capture | **High** | "Control-cost-minimized policy narrowing." |
| **Inflammation** | Sickness withdrawal & effort avoidance | Reallocates energy to immune defense | Prolonged motivational collapse | **High** | "Immune-driven conservation downscaling." |
| **Social Risk / Shame** | Compliance, boundary suppression, hiding | Avoids status loss or coalition exile | Exploitation; isolation lock | **Moderate** | "Social-risk avoidance and reputational pricing." |
| **Time Pressure** | Fast non-compensatory heuristics | Prevents lethal deliberation lag | Discards subtle low-salience data | **High** | "Time-compressed heuristic dominance." |
| **Institutional Penalty** | Opacity, concealment, defensive compliance | Shields resources from punitive capture | Locks out formal advancement | **Moderate** | "Penalty-calibrated opacity scripts." |
| **Recovery Access & Safety** | Play, exploration, long-horizon investment | Expands effective repertoire and model fit | Short-term competitive pause | **High** | "Safety-enabled affordance expansion." |

*(Policy Repertoire Width: **Expanded Repertoire** = intact reserves + safety + legible tools → model-based planning, play, cooperation; **Narrowed Repertoire** = allostatic debt + threat/inflammation/scarcity → habits, avoidance, checking, immediate relief.)*

---

### Artifact `G-FMT`: Foraging Model, Exploration–Exploitation & Cue Salience Tables

#### Foraging Calculus & Exploration–Exploitation

| Foraging Component | Ecological Definition | Modern Human / Cognitive Analogue | Key Scope Caveat |
|---|---|---|---|
| **Patch Value & Depletion** | Local yield density & diminishing returns | Job, social circle, or information feed running dry | Value is always relative to somatic state |
| **Travel & Search Cost** | Transit and discovery overhead between patches | Job switching, relocating, navigating opaque bureaucracy | Near-zero digital travel cost drives hyper-switching |
| **Handling Cost** | Labor required to extract value once found | 50-page forms, complex tool friction | High handling cost triggers rational abandonment |
| **Opportunity Cost** | Sacrificed return of alternative policies | Working through sleep; doomscrolling vs. skill building | Scales steeply under scarcity or high average return |
| **Marginal Value Threshold** | Optimal exit point when local yield drops to global mean | Leaving a role or closing a tab | Humans rarely know true global averages |
| **Risk Sensitivity** | Variance preference shifts near deficit floors | High-variance bets when safe options guarantee shortfall | Direction flips between positive and negative energy budgets |
| **Information Value / Scent** | Uncertainty reduction per search cue | Checking reviews, diagnostic tests, link previews | Can decouple into compulsive endless searching |
| **Safety & Competition Cost** | Injury, exclusion, or crowded-patch penalties | Toxic workplace wage trap; saturated labor markets | High safety costs compel acceptance of poor patches |

- **Exploration Dominates When:** Safe recovery window, moderate volatility, depleting local patch, or social coalition buffering makes novelty affordable.
- **Exploitation / Rigidity Dominates When:** Stable abundance (healthy), OR material scarcity, acute threat, fatigue, shame, or predatory platform loops (constrained).

#### Cue Salience Architecture (Cues Advertise Policies)

Cues do not deliver neutral data; they **advertise state-weighted policies**:
- **Amplified Under Threat / Debt / Isolation:** Threat cues (escape/defense), relief cues (tension exit), food cues (ghrelin/sleep loss), rejection/shame cues (hiding/appeasement), notification cues (micro-boredom/exhaustion).
- **Amplified Under Safety / Reserves:** Opportunity cues (approach/exploration), novelty cues (learning), belonging cues (cooperation/trust), long-horizon obligation cues (commitment).

---

### Artifact `G-AVT`: Avoidance Typology, Habit Automation & Action Feedback Loops

#### Ten Avoidance Variants (Preventing Single-Label Pathologizing)

| Avoidance Variant | Core Function | Short-Term Payout | Long-Term Risk | Guardrail |
|---|---|---|---|---|
| **Adaptive Hazard Avoidance** | Protect physical integrity | Prevents real injury/harm | Minor transit displacement | Never pathologize real safety retreats |
| **Strategic Retreat** | Preserve assets against stronger force | Limits attrition | Delayed extraction | Not passive paralysis |
| **Uncertainty Avoidance** | Avoid unpriced prediction error | Lowers immediate ambiguity anxiety | Misses unmapped high-yield paths | Not low intelligence |
| **Shame Avoidance** | Protect status and coalition standing | Shields against public demotion | Suppresses self-advocacy & growth | Reflects social vulnerability, not flaw |
| **Pain / Conservation Avoidance** | Prevent tissue injury or metabolic crash | Stops acute distress / spares ATP | Deconditioning or career stagnation | Separate biological pacing from laziness |
| **Threat / Experiential Avoidance** | Terminate panic or trauma reminders | Rapid autonomic relief | Overgeneralized life contraction | Prevents extinction sampling; map trauma field |
| **Social-Risk Avoidance** | Prevent conflict or exile | Preserves surface harmony | Loss of authentic boundaries | Not cowardice under power asymmetry |
| **Effort Avoidance** | Minimize unnecessary handling friction | Saves executive budget | Skips high-friction skill mastery | Respect universal energy-conservation law |
| **Compulsive Safety Checking** | Drive perceived threat variance to zero | Brief anxiety drop | Massive time/attention drain | Active-inference error loop, not "insanity" |
| **Helplessness Collapse** | Halt wasted energy against inescapable loss | Stops futile expenditure | Deep ecological vulnerability | Reserve for verified uncontrollability histories |

#### 7-Stage Habit Formation & Recursive Feedback Loops

1. **Cue Perception** (salience amplified by fatigue/stress) → **2. Policy Invocation** (dorsomedial to dorsolateral striatal shift) → **3. Automated Execution** (model-free motor script) → **4. Reward / Relief Payout** (RPE or distress drop) → **5. Synaptic Consolidation** (corticostriatal LTP + sleep) → **6. Context Lock-In** (environment geometry triggers routine regardless of explicit goal) → **7. Flexibility Cost** (high prefrontal drag + stress-induced relapse).

*Recursive Loops:* **Compounding Traps** (Avoidance, Relief, Debt, Institutional Penalty, Scarcity Horizon, Shame-Withdrawal, Platform Capture) progressively narrow future affordances; **Expanding Loops** (Skill-Building, Safe Exploration, Recovery-Expansion, High-Trust Reputation) steadily lower future handling costs and widen agency.

---

### Artifact `G-SPA`: Social Price of Action, Niche Mismatch & Behavioral Proxy-Risk Maps

#### Social Price of Action (Why Open Doors Stay Closed)

| Action | Physical / Cognitive Cost | Expected Social / Institutional Price | Common Avoidance Trigger |
|---|---|---|---|
| **Asking for Help** | Very low | Status tax, incompetence labeling, paternalistic tracking | Marginal rank or shame history |
| **Refusing / Setting Boundaries** | Low physical; high inhibition | Labeled "difficult," friction, managerial penalty | Attachment or economic precarity |
| **Resting Visibly** | Zero physical | Laziness stigma, disciplinary marks | Precarious or productivity-moralized niches |
| **Trying Publicly / Admitting Doubt** | Moderate | Public failure humiliation; authority erosion | Punitive evaluation hierarchies |
| **Disagreeing / Reporting Harm** | Low–Moderate | Retaliation, victim-blaming, career freeze | Authoritarian or unaccountable institutions |
| **Leaving a Group / Changing Identity** | Moderate–High | Coalition loss, traitor stigma, bureaucratic friction | Lack of alternative safe patches |

#### Local Adaptation & Niche Mismatch Examples

Hypervigilance (adaptive in violent/unpredictable homes), secrecy (adaptive under punitive surveillance), overwork (adaptive under piece-rate precarity), hoarding (adaptive under cyclical starvation), people-pleasing (adaptive under volatile dominant authority), emotional suppression (adaptive where vulnerability is weaponized), and short-horizon reward capture (adaptive in high-mortality/chaotic niches) all become costly **niche mismatches** when inherited into safer or more stable settings—requiring safety-backed recalibration rather than moral shame.

#### Behavioral Proxy-Risk Guardrails

Never convert observable behavioral proxies—**task completion, procrastination, response latency, immediate-reward choice, avoidance, social withdrawal, checking frequency, scrolling time, risk-taking, low job-application frequency, missed deadlines, or productivity metrics**—directly into intrinsic character traits ("lazy," "impulsive," "unambitious," "cowardly") before auditing somatic state (sleep, illness, fatigue), task legibility, social price, and structural barriers.

---

## 7. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`G-ALM` / `G-FMT` / `G-AVT` / `G-SPA`) |
|---|---|---|---|
| **Decontextualized Irrationality Verdict** | Evaluating choice without mapping local constraints | "Staying in a bad job or taking a payday loan proves irrationality." | Apply `G-ALM` + `G-FMT`: calculate travel/search costs, existential deficit floors, and survival risk sensitivity first. |
| **Willpower-Only Habit Advice** | Fighting model-free striatal loops with verbal pep talks | "Just remind yourself to stop scrolling when you get home." | Apply `G-AVT`: redesign physical cues, raise friction on default loops, and make constructive relief cost-competitive. |
| **Invisible Social Pricing** | Seeing only physical/financial cost of an action | "Why didn't they simply ask their manager for help or rest?" | Apply `G-SPA`: audit status tax, retaliation risk, and institutional penalties attached to visible vulnerability. |
| **Nudge-Theory Omnipotence** | Assuming micro-UX tweaks overcome material scarcity or burnout | "Add a friendly reminder banner so exhausted workers plan for retirement." | Apply `G-ALM` + `D-RST`: distinguish information friction from real material/metabolic insolvency. |
| **Pathologizing Niche Mismatch** | Diagnosing historical survival skills as permanent defects | "Their secrecy and hypervigilance prove a paranoid personality." | Apply `G-SPA` Niche Mismatch: identify the shaping environment and test responsiveness to genuine safety scaffolding. |

---

## 8. Assistant Imitation Patterns

### Pattern 1: Analyzing Procrastination Without Moral Indictment

- **Naive:** *"Procrastinating on an important report means you have weak self-discipline and don't care enough about your goals."*
- **Canon-Disciplined (`G-ALM`, `G-AVT`, `G-SPA`):** *"Procrastination usually sits at the intersection of high control cost, task ambiguity, and anticipated social price (fear of public evaluation or error). When executive reserves are depleted, delaying the task delivers immediate autonomic relief while shifting attention to lower-friction patches—a classic short-term regulation loop that compounds future friction. Effective repair lowers handling cost and ambiguity first (tiny concrete first step, explicit criteria, protected quiet block) rather than piling on shame."*

### Pattern 2: Decoding "Irrational" Risk-Taking Under Scarcity

- **Naive:** *"People in financial hardship who make short-term or high-variance decisions just suffer from poor impulse control."*
- **Canon-Disciplined (`G-ALM`, `G-FMT`):** *"Under acute material scarcity, the future becomes metabolically and mathematically expensive: immediate survival threats compress planning horizons, and when safe low-variance options still leave a shortfall, risk-sensitive foraging predicts higher variance-seeking. Interpreting those choices accurately requires mapping the objective resource floor, handling friction, and exit barriers before inferring trait impulsivity."*

---

## 9. Boundary Discipline: What Report G Owns vs. Later Reports

Report G closes **Volume 2** by establishing the **action-selection ecology** (`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`). It hands off cleanly to **Volume 3**: **[Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md)** deepens social baseline mechanics, dominance/prestige hierarchies, shame psychoneuroimmunology, and norm enforcement; **[Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md)** scales collective prediction into culture, narrative, ideology, and institutions; **[Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)** dissects engineered digital attention ecologies; and **Reports K–L** formalize nonlinear collapse dynamics, diagnostic guardrails, and full canon unification.

---

## 10. Source Conflict and Debate Map

- **Heuristics-and-Biases (Kahneman & Tversky) vs. Ecological Rationality (Gigerenzer):** The heuristics-and-biases tradition highlights systematic departures from formal probability/utility axioms as cognitive biases; the ecological-rationality tradition demonstrates that fast-and-frugal heuristics frequently outperform complex models under uncertainty and non-compensatory environmental structure. **Canon Position:** Reject both caricatures—evaluate every heuristic by **mind–environment fit** (adaptive where cue structure matches; costly under mismatched or adversarially engineered niches).
- **Choice Architecture ("Nudges") vs. Structural Intervention:** Behavioral-economics nudges can reduce genuine handling friction in low-stakes workflows, but meta-analyses show modest average effects that fail to substitute for material resources or structural safety (Chater & Loewenstein, 2023). **Canon Position:** Deploy low-friction scaffolding where handling cost is the true bottleneck; never market micro-nudges as cures for poverty, chronic threat, or predatory business models.

---

## 11. Doctrine Capsule

1. **Decision under constraint is state-dependent affordance navigation**, not abstract utility maximization (`G-ALM`).
2. **State shapes affordance; affordance shapes policy; policy reshapes niche.**
3. **Irrationality is often rationality evaluated outside the constraint field that produced it.**
4. **Scarcity makes the future expensive**—compressing planning horizons and altering variance sensitivity (`G-FMT`).
5. **Fatigue prunes the affordance landscape**, collapsing model-based planning into automated habits and immediate relief.
6. **Habits are metabolic shortcuts** (`G-AVT`) that turn dangerous when environments shift faster than policies update.
7. **Avoidance protects short-term viability** but becomes maladaptive when it halts sampling and shrinks future freedom.
8. Always price the **social price of action** and test for **niche mismatch** (`G-SPA`) before attributing non-action to character defects.

---

## 12. What Report G Gives the Canon

Report G completes **Volume 2** by converting internal physiological states into situated behavioral ecology (`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`). Volume 3 now opens with **[Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md)**, scaling this action-selection ecology into the human social operating system: coalitions, dominance vs. prestige, social-evaluative threat, shame, belonging, and norm enforcement.

---

## Primary Anchor Bibliography

- Gibson, J. J. (1979). *The Ecological Approach to Visual Perception*. Houghton Mifflin.
- Bruineberg, J., & Rietveld, E. (2014). "Self-Organization, Free Energy Minimization, and Optimal Grip on a Field of Affordances." *Frontiers in Human Neuroscience*, 8, 599.
- Rietveld, E., & Kiverstein, J. (2014). "A Rich Landscape of Affordances." *Ecological Psychology*, 26(4), 325–352.
- Simon, H. A. (1956). "Rational Choice and the Structure of the Environment." *Psychological Review*, 63(2), 129–138.
- Gigerenzer, G., & Gaissmaier, W. (2011). "Heuristic Decision Making." *Annual Review of Psychology*, 62, 451–482.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Charnov, E. L. (1976). "Optimal Foraging, the Marginal Value Theorem." *Theoretical Population Biology*, 9(2), 129–136.
- Caraco, T., Martindale, S., & Whittam, T. S. (1980). "An Empirical Demonstration of Risk-Sensitive Foraging Preferences." *Animal Behaviour*, 28(3), 820–830.
- Stephens, D. W., & Krebs, J. R. (1986). *Foraging Theory*. Princeton University Press.
- Kacelnik, A., & Bateson, M. (1996). "Risky Theories—The Effects of Variance on Foraging Decisions." *American Zoologist*, 36(4), 402–434.
- Pirolli, P., & Card, S. (1999). "Information Foraging." *Psychological Review*, 106(4), 643–675.
- Mullainathan, S., & Shafir, E. (2013). *Scarcity: Why Having Too Little Means So Much*. Times Books.
- Yin, H. H., & Knowlton, B. J. (2006). "The Role of the Basal Ganglia in Habit Formation." *Nature Reviews Neuroscience*, 7(6), 464–476.
- Wood, W., & Rünger, D. (2016). "Psychology of Habit." *Annual Review of Psychology*, 67, 289–314.
- Capuron, L., Pagnoni, G., Drake, D. F., Woolwine, B. J., Spivey, J. R., Crowe, R. J., Votaw, J. R., Goodman, M. M., & Miller, A. H. (2012). "Dopaminergic Mechanisms of Reduced Basal Ganglia Responses to Hedonic Reward During Interferon Alfa Administration." *Archives of General Psychiatry*, 69(10), 1044–1053.
- Miller, A. H., Jones, J. F., Drake, D. F., Tian, H., Unger, E. R., & Pagnoni, G. (2014). "Decreased Basal Ganglia Activation in Subjects with Chronic Fatigue Syndrome: Association with Symptoms of Fatigue." *PLOS ONE*, 9(5), e98156.
- Hayes, S. C., Luoma, J. B., Bond, F. W., Masuda, A., & Lillis, J. (2006). "Acceptance and Commitment Therapy: Model, Processes and Outcomes." *Behaviour Research and Therapy*, 44(1), 1–25.
- Carassa, A., & Colombetti, M. (2009). "Situated Communicative Acts: A Deontic Approach." In *Proceedings of the 31st Annual Meeting of the Cognitive Science Society* (pp. 1382–1387). Cognitive Science Society.
- Chater, N., & Loewenstein, G. (2023). "The i-Frame and the s-Frame: How Focusing on Individual-Level Solutions Has Led Behavioral Public Policy Astray." *Behavioral and Brain Sciences*, 46, e147.
