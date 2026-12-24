# Volume 4. K-L — Constraint, Breakdown, and Diagnostic Layers

- [K. Feedback Loops, Phase Transitions, and Systemic Failure Modes](#k-feedback-loops-phase-transitions-and-systemic-failure-modes)
- [L. State–Trait Differentiation, Differential Mapping, and Diagnostic Guardrails](#l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails)

---

# K. Feedback Loops, Phase Transitions, and Systemic Failure Modes

## 1. Abstract

This report opens **Volume 4 (Constraint, Breakdown, and Diagnostic Layers)** of *Stunspot's Guide to Human Behavioral Neurobiology*. While Volumes 1–3 mapped how prediction, energetics, chemistry, autonomic states, affordances, coalitions, culture, and digital interfaces sustain adaptive regulation, Report K explains **how coupled regulatory systems tip across nonlinear thresholds into self-sustaining failure—and what restores resilience**. Integrating hierarchical precision-weighting breakdown, bifurcation topology, critical slowing down and hysteresis, McEwen's four allostatic overload profiles, biological degeneracy versus redundancy, and socio-technical trust-collapse cascades, Report K supplies four operational artifacts (`K-CSD`, `K-AOL`, `K-DGR`, `K-STC`).

---

## 2. Executive Orientation

Most naive behavioral models assume linearity: double the stress, double the strain; remove the stressor, return instantly to normal. Real living and socio-technical systems rarely behave linearly. A person, team, or institution can absorb rising load for months while appearing outwardly functional—until one modest additional shock pushes the system across a **fold bifurcation** into an alternative stable state (severe burnout, depressive attractor, polarization lock, or institutional trust collapse). Once across that threshold, simply removing the final trigger rarely restores the prior baseline because **hysteresis** traps the system inside the new basin.

For an AI assistant, understanding nonlinear dynamics prevents two opposite blunders: assuming linear incremental fixes will immediately reverse deep state-locks, and mistaking early instability or protective degeneracy for random noise.

---

## 3. Inherited Canon, Scope, and Foundational Thesis

Report K builds directly upon Reports A–J: [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md)'s multi-scale ontology (`A-MBM`, `A-CLG`), [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md)'s falsifiability and proxy guardrails (`B-EVM`, `B-CWG`, `B-PRX`), [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md)'s predictive control loops (`C-PCL`, `C-PWM`, `C-ABM`), [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md)'s metabolic constraint cascade (`D-NEL`), [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md)'s chronic receptor/mitochondrial remodeling (`E-SCT`, `E-CIW`), [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md)'s maladaptive stress–sleep–immune loop (`F-SSL`, `F-SLF`), [Report G](../by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md)'s recursive avoidance/debt/habit loops (`G-AVT`), [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md)'s social defeat cascades (`H-SET`), [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md)'s ideological attractors and anomie (`I-IAT`, `I-ANM`), and [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md)'s algorithmic capture loops (`J-PCL`, `J-DGO`).

**Foundational Thesis:** Complex biological, psychological, and socio-technical systems fail nonlinearly when stabilizing negative feedback loops weaken and reinforcing positive feedback loops dominate—driving precision collapse, critical slowing down, fold bifurcations, hysteresis, allostatic overload, and institutional trust cascades. Durable resilience depends not on brittle perfection, but on **biological and institutional degeneracy** plus structural feedback redesign.

**Scope Boundary:** Report K owns nonlinear failure dynamics, tipping points, allostatic overload typologies, degeneracy, and socio-technical cascades. Individualized state–trait differentiation, diagnostic guardrails, clinical escalation boundaries, and full runtime canon unification close Volume 4 in **[Report L](#l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails)**.

---

## 4. Hierarchical Inference Breakdown and Methodological Limits

Adaptive predictive hierarchies maintain stability by dynamically balancing top-down priors against bottom-up prediction errors via **precision weighting**—calibrated neurobiologically by ascending neuromodulatory nuclei (basal forebrain cholinergic, locus coeruleus noradrenergic, and VTA dopaminergic systems) interacting with frontoparietal/salience networks and thalamocortical gating via the thalamic reticular nucleus, functioning analogously to adaptive gain in a Kalman filter.

Electrophysiological studies of perceptual decision-making (e.g., centroparietal positivity dynamics under low sensory precision) show that expectations can bias late-stage evidence accumulation even when early sensory encoding remains intact. When precision tuning becomes durably uncoupled from environmental statistics, computational psychiatry models distinct breakdown axes (Adams et al., 2013; Sterzer et al., 2018):

- **Acute Psychosis / Aberrant Salience:** Reduced precision on lower-level sensory priors (or excessive gain on noisy prediction errors) makes random fluctuations feel intensely meaningful, forcing premature high-level belief updating; secondary **compensatory hyper-precision** on higher-level beliefs or perceptual priors can then stabilize fixed delusions or hallucinations resistant to counter-evidence.
- **Trauma & Depressive Attractors:** Under sustained hostile or uncontrollable environments, hyper-precise threat priors or collapsed policy-efficacy priors represent calibrated survival settlements that resist updating even after conditions improve ([Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md), `C-ABM`).

**Falsifiability Guardrail (`B-CWG`):** Critics rightly warn that unconstrained Bayesian models contain enough free parameters (priors, likelihoods, precision weights) to post-hoc fit nearly any dataset (Bowers & Davis, 2012), and organisms actively generate error-creating motivational drives (hunger, exploration) rather than passively minimizing raw sensory surprise. Treat predictive breakdown accounts as **formal modeling tools** requiring concrete, falsifiable predictions.

---

## 5. Bifurcations, Critical Slowing Down, and Hysteresis (`K-CSD`)

When a coupled dynamical system absorbs chronic unbuffered strain, its current equilibrium basin becomes shallower until a control parameter (`μ`) crosses a critical **fold bifurcation threshold (`μ_c`)**, where the dominant real eigenvalue of the local Jacobian approaches zero (`lim_{μ → μ_c} Re(λ_1(μ)) = 0`). Near that threshold, the system exhibits **Critical Slowing Down (CSD)**—recovering increasingly slowly from minor perturbations (Scheffer et al., 2009):

```text
  RESILIENT EQUILIBRIUM             CRITICAL SLOWING DOWN             CATASTROPHIC SHIFT
     (Deep Attractor)                  (Shallow Basin)              (Alternative Attractor)

  \                     /          \                         /      \           /‾‾‾\           /
   \                   /            \                       /        \         /     \         /
    \       (o)       /              \_________(o)_________/          \_______/       \__(o)__/
     \_______________/
  Fast return to baseline;         Slow recovery; rising lag-1      System tips over saddle into
  low variance & autocorrelation.  autocorrelation & variance.      persistent alternative basin.
```

Once the system crosses `μ_c` into an alternative stable state, reversing the control parameter encounters **hysteresis**: escaping the pathological attractor requires pushing conditions substantially further back than the threshold that triggered collapse—explaining why brief rest or minor relief rarely reverses entrenched burnout, severe depression, or institutional collapse.

### Artifact `K-CSD`: Critical Slowing Down, Early Warning Indicators & Clinical Limits

| Dynamic Resilience Indicator | Mathematical Signature Near `μ_c` | Underlying Systemic Mechanism | Practical Caveat (`B-PRX`) |
|---|---|---|---|
| **Lag-1 Autocorrelation (`r_1`)** | Approaches `1.0` | Weakening restorative negative feedback; states linger longer | Requires dense within-person time series; noisy in sparse data |
| **Variance (`σ²`)** | Rises markedly | Flattened potential well lets ordinary noise push states farther | Can rise from external shock variance without basin flattening |
| **Skewness & Kurtosis** | Asymmetric / heavy-tailed shifts | Basin asymmetry leans toward alternative attractor | High false-positive rate in short clinical sampling windows |
| **Cross-Node Connectivity** | Symptom/node correlations densify | Perturbation in one node cascades across coupled network | Sensitive to scale-floor effects and item overlap |
| **Hysteresis Delta** | Recovery threshold ≠ collapse threshold | Self-reinforcing feedback locks alternative equilibrium | Means "removing the last straw" is insufficient for recovery |

**Clinical Caution (`B-EVM`):** While group-level mood time-series studies (van de Leemput et al., 2014) support CSD principles in affective transitions, methodological critiques emphasize that **prospective within-individual clinical forecasting remains limited**—many real transitions occur without clean warning signals (noise-induced or rate-induced tipping), and sparse self-report sampling creates high false-alarm risk (Dablander et al., 2023; Helmich et al., 2021).

---

## 6. Allostatic Overload and Compensatory Effector Failure (`K-AOL`)

Building on McEwen (1998) and [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md), physiological breakdown unfolds across **four canonical allostatic load patterns** and **four cumulative stages** (Stage 1: acute mobilization + full recovery → Stage 2: shortened recovery + subclinical drift in BP/sleep → Stage 3: impaired regulation, chronic inflammation, dysglycemia, autonomic rigidity → Stage 4: tertiary clinical pathology including cardiovascular disease, metabolic syndrome/type 2 diabetes, accelerated immunosenescence, and structural hippocampal/prefrontal remodeling).

### Artifact `K-AOL`: Four Canonical Allostatic Overload Typologies

| Overload Typology (McEwen) | Dynamic Failure Mechanism | Physiological Cascade | Long-Term Outcome Risk |
|---|---|---|---|
| **Type 1: Frequent Repeated Hits** | Back-to-back stressors without adequate recovery windows | Repeated SAM/HPA surges prevent baseline reset | Vascular stiffening, sleep debt, metabolic strain |
| **Type 2: Failure to Habituate** | Inability to dampen response to a recurring familiar stressor | Sustained full endocrine reactivity to repeated cues | Chronic arousal exhaustion, persistent anxiety states |
| **Type 3: Failure to Shut Off** | Impaired negative feedback / ECS termination after threat ends | Prolonged glucocorticoid & catecholamine exposure | GR resistance, SWS fragmentation, neural remodeling |
| **Type 4: Inadequate Response** | Blunted primary glucocorticoid/autonomic response under demand | Secondary systems (especially inflammatory cytokines) over-compensate | Autoimmune flares, chronic inflammatory fatigue syndromes |

#### Parallel Effectors & Autonomic Compensation

Biological systems buffer structural lesions (such as baroreflex impairment after neck irradiation or metabolic loss after thyroidectomy) through **parallel compensatory effectors**—extending viability at the cost of higher wear on secondary pathways. Regarding neuromodulatory interventions such as **vagus nerve stimulation (VNS)**: note accurate neuroanatomy—**vagal efferents** are parasympathetic and cholinergic (slowing heart rate via acetylcholine and engaging the splenic cholinergic anti-inflammatory reflex), whereas therapeutic cervical VNS acts primarily via **vagal afferent fibers** projecting to the brainstem **nucleus tractus solitarius (NTS)**, which secondarily modulates central locus coeruleus noradrenergic and raphe serotonergic networks (Tracey, 2002; Groves & Brown, 2005).

---

## 7. Topological Resilience Through Degeneracy (`K-DGR`)

Classical human engineering achieves reliability through **redundancy**—duplicating identical parts performing one fixed job. Biological evolution instead prioritizes **degeneracy**: the capacity of **structurally distinct components** to perform overlapping functions under one context while generating diverse specialized outputs in other contexts (Edelman & Gally, 2001). (In biology, *degeneracy* is a precise structural-resilience property coined via George Gamow's genetic-code work and formalized in neuroscience by Edelman and Tononi—completely unrelated to 19th-century pejorative social rhetoric.)

### Artifact `K-DGR`: Redundancy vs. Degeneracy Resilience Architecture

| Architectural Property | Redundancy | Degeneracy |
|---|---|---|
| **Structural Elements** | Identical duplicate components | Structurally distinct, heterogeneous components |
| **Functional Range** | Single fixed function across contexts | Overlapping function under stress + distinct outputs across contexts |
| **Failure Buffering** | Survives localized identical-part loss | Survives heterogeneous shocks and single-pathway disruption |
| **Evolvability & Plasticity** | Low (static duplication) | High (structural diversity enables novel adaptation & repair) |
| **Cross-Scale Examples** | Dual identical fuel pumps | Genetic codon degeneracy; distinct immune antibodies; parallel motor/cognitive strategies; diverse community support roles |

#### Information-Theoretic Formulation (Tononi, Sporns, & Edelman, 1999)

For a system `X` interacting with functional output `O`, partitioned into subsets `X_j^k` of size `k` and complements `X - X_j^k`, mutual information is `MI(A; B) = H(A) + H(B) - H(A, B)`. System **degeneracy** with respect to output `O` is formalized as:

```text
D_N(X; O) = Σ_{k=1}^{n} [ <MI(X_j^k; O)> - (k / n) · MI(X; O) ]
```

Degeneracy is **high** when **both** the whole system shares **high** mutual information with its functional output `MI(X; O)` **and** structurally diverse small subsets independently share substantially more mutual information with `O` than linear scaling `(k/n) · MI(X; O)` would predict—whereas pure redundancy lacks structural diversity and brittle specialization collapses when one bottleneck fails. In behavioral and organizational ecology, cultivating multiple independent coping pathways, diverse social supports, and plural institutional checks builds degeneracy before shocks hit.

---

## 8. Socio-Technical Cascades and Epistemic Regeneration (`K-STC`)

Feedback failure scales seamlessly from individual allostasis to socio-technical institutions:

### Artifact `K-STC`: Trust-Collapse Loop, Shifting the Burden & Epistemic Regeneration Spiral

```text
                  [Perceived Algorithmic / Institutional Unfairness]
                                           │
                                           ▼
┌──────────────────────┐    Self-Exciting Event Coupling    ┌──────────────────────┐
│ Declining Public     │───────────────────────────────────►│ Amplified Social     │
│ Institutional Trust  │◄───────────────────────────────────│ Controversy & Backlash│
└──────────────────────┘        Trust Collapse Loop         └──────────────────────┘
           │                                                            ▲
           │              ┌──────────────────────────────┐              │
           └─────────────►│ Disinformation, Echoes &     │──────────────┘
                          │ Synthetic Authentication Loss│
                          └──────────────────────────────┘
```

| Cascade Mechanism | Formal / Systems Dynamic | Socio-Technical Manifestation |
|---|---|---|
| **Trust Asymmetry (Slovic, 1993)** | Trust builds slowly across repeated wins but erodes dramatically faster under high-salience violations | Single visible betrayal or error wipes out years of institutional credibility |
| **Self-Exciting Controversy Coupling (Hawkes, 1971; Friedkin & Johnsen, 1990)** | Low trust raises controversy intensity, which endogenously breeds further distrust; stubborn priors prevent linear consensus | Polarized governance loops where controversies self-amplify |
| **AI-Accelerated Verification Strain** | Synthetic media, voice/style cloning, opaque surveillance, and confident model errors | Erodes information trust, identity authentication, candid interaction, and expertise calibration |
| **"Shifting the Burden" Archetype (Senge, 1990; Meadows, 2008)** | Quick symptomatic patches (reactive PR, superficial moderation tweaks) siphon funding from fundamental structural repair | Growing dependency on band-aids while underlying institutional reliability decays |

#### Counter-Dynamic: The Epistemic Regeneration Spiral

Reversing trust collapse across a hysteresis gap requires coordinated reinforcing loops rather than cosmetic messaging:

```text
[1. Visible Structural Changes] ──► (Addresses root material/procedural failure, not PR optics)
               │
               ▼
[2. Transparent, Verifiable Efficacy] ──► (Delivers measurable wins aligned with community priorities)
               │
               ▼
[3. Diversified Authority & Participatory Governance] ──► (Brings affected stakeholders into oversight)
               │
               ▼
[4. Expanded Operational Capacity & Restored Trust] ──► (Feeds back into deeper structural durability)
```

---

## 9. Failure Modes and Repair Table

| Failure Mode | Mechanism | AI / Analytical Manifestation | Canon Repair Move (`K-CSD` / `K-AOL` / `K-DGR` / `K-STC`) |
|---|---|---|---|
| **Linear Reversibility Illusion** | Ignoring hysteresis after a phase transition | "Your stressful project ended Friday, so you should feel normal by Monday." | Apply `K-CSD`: explain hysteresis delta—escaping an overload basin requires larger sustained recovery inputs than preventing collapse. |
| **CSD Overclaiming** | Treating noisy personal mood logs as guaranteed crisis prediction | "Your journal variance rose this week, proving an imminent clinical breakdown." | Apply `K-CSD` clinical caveats + `B-PRX`: treat early warning indicators as fallible probabilistic cues, never solo diagnoses. |
| **Shifting-the-Burden Advice** | Prescribing symptomatic quick fixes while core load persists | "Take a weekend mindfulness workshop to solve chronic understaffing burnout." | Apply `K-STC` + `K-AOL`: distinguish symptomatic relief from structural leverage points that alter root demand/recovery coupling. |
| **Monoculture Efficiency Trap** | Stripping all slack/degeneracy to optimize short-term throughput | "Eliminate every backup workflow, buffer day, and redundant support channel." | Apply `K-DGR`: preserve degenerate, heterogeneous buffers so single-point disruptions do not trigger cascading collapse. |
| **Confusing Degeneracy with Redundancy** | Assuming identical copies equal adaptive resilience | "Just add three identical copies of the same brittle rule." | Apply `K-DGR`: build structurally distinct pathways capable of compensating across varied shocks. |

---

## 10. Assistant Imitation Patterns

### Pattern 1: Explaining Why Burnout Doesn't Vanish After One Vacation (Hysteresis)

- **Naive:** *"If a week off didn't cure your exhaustion, something must be permanently wrong with your personality or motivation."*
- **Canon-Disciplined (`K-CSD`, `K-AOL`):** *"Prolonged overload behaves like a nonlinear attractor with hysteresis: once chronic allostatic strain tips autonomic, sleep, and reward-valuation loops into an overload basin, merely pausing the last stressor for a few days rarely pushes the system back over the recovery threshold. Exiting requires sustained lower load, restored sleep architecture, and structural changes to the ongoing demand-recovery ratio—not blaming yourself because a brief break wasn't enough."*

### Pattern 2: Diagnosing Institutional "Shifting the Burden" Failure

- **Naive:** *"The organization just needs a better internal communications campaign to rebuild employee trust."*
- **Canon-Disciplined (`K-STC`, `K-DGR`):** *"Launching a PR campaign while leaving broken workloads or opaque evaluation rules untouched is a classic 'Shifting the Burden' loop—symptomatic optics that burn credibility faster because trust erodes far more rapidly than it builds. Reversing the spiral requires visible structural changes that deliver verifiable wins, paired with participatory oversight so diverse perspectives catch blind spots early."*

---

## 11. Boundary Discipline: What Report K Owns vs. Report L

Report K owns **nonlinear dynamical breakdown, critical slowing down, hysteresis, allostatic overload typologies, biological degeneracy, and socio-technical trust cascades** (`K-CSD`..`K-STC`). It hands off directly to **[Report L](#l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails)**, which closes Volume 4 and unifies the entire 12-report canon—translating every biological, ecological, social, cultural, digital, and dynamical insight from Reports A–K into **state–trait differentiation, differential mapping, diagnostic guardrails, and the runtime artifact routing architecture**.

---

## 12. Source Conflict and Debate Map

- **Critical Slowing Down as Universal Warning vs. Empirical Limits in Psychopathology:** Complex-systems ecology (Scheffer et al., 2009) and group-level depression studies (van de Leemput et al., 2014) highlight CSD before tipping points, whereas clinical psychometric evaluations (Dablander et al., 2023; Helmich et al., 2021) demonstrate inconsistent within-person sensitivity and frequent warning-free transitions. **Canon Integration:** Preserve CSD and hysteresis as high-value explanatory frameworks for nonlinear lock-in and recovery asymmetry while enforcing strict humility against individualized algorithmic forecasting.
- **Efficiency Optimization vs. Resilience Slack:** Neoclassical operational efficiency seeks minimum slack and single optimal pathways; complex-systems biology (Edelman & Gally, 2001; Meadows, 2008) shows zero-slack monocultures shatter under variance. **Canon Integration:** Treat biological and organizational **degeneracy** as non-negotiable resilience capital rather than wasted overhead.

---

## 13. Doctrine Capsule

1. Complex regulatory systems fail **nonlinearly** (`K-CSD`): stable appearances can mask a flattening attractor basin approaching a fold bifurcation.
2. **Hysteresis** means recovery requires substantially stronger, longer support than the final trigger that caused collapse.
3. Treat **Critical Slowing Down** indicators (`r_1`, `σ²`, connectivity) as valuable dynamical concepts with strict **within-person clinical forecasting caveats**.
4. Diagnose chronic physiological strain across McEwen's **four allostatic overload types** (`K-AOL`): repeated hits, failed habituation, failed shut-off, and inadequate response.
5. Keep autonomic anatomy crisp: **vagal efferents** are cholinergic/parasympathetic, while cervical **VNS** modulates central LC/raphe systems primarily via **vagal afferents** to the NTS.
6. Build **degeneracy** (`K-DGR`: structurally diverse overlapping pathways with high global output information `MI(X; O)`), not brittle monocultures.
7. Recognize **trust asymmetry**, self-exciting controversy loops, and **"Shifting the Burden"** traps (`K-STC`) in socio-technical and institutional decay.
8. Reverse trust collapse via the **Epistemic Regeneration Spiral**: visible structural change → verifiable efficacy → participatory governance → durable trust.

---

## 14. What Report K Gives the Canon

Report K gives the canon its **nonlinear failure and resilience engine** (`K-CSD`, `K-AOL`, `K-DGR`, `K-STC`), explaining why chronic strain tips suddenly, why recovery lags behind stressor removal, why structural degeneracy buffers shocks, and how institutional trust collapses or regenerates. It hands straight into **[Report L](#l-statetrait-differentiation-differential-mapping-and-diagnostic-guardrails)**, which closes Volume 4 and binds Reports A through L into one actionable diagnostic and runtime governance architecture.

---

## Primary Anchor Bibliography

- Scheffer, M., Bascompte, J., Brock, W. A., Brovkin, V., Carpenter, S. R., Dakos, V., Held, H., van Nes, E. H., Rietkerk, M., & Sugihara, G. (2009). "Early-Warning Signals for Critical Transitions." *Nature*, 461(7260), 53–59.
- van de Leemput, I. A., Wichers, M., Cramer, A. O. J., Borsboom, D., Tuerlinckx, F., Kuppens, P., van Nes, E. H., Viechtbauer, W., Giltay, E. J., Aggen, S. H., Derom, C., Jacobs, N., Kendler, K. S., van der Maas, H. L. J., Neale, M. C., Peeters, F., Thiery, E., Zachar, P., & Scheffer, M. (2014). "Critical Slowing Down as Early Warning for the Onset and Termination of Depression." *Proceedings of the National Academy of Sciences*, 111(1), 87–92.
- Dablander, F., Pichler, A., Cika, A., & Bacilieri, A. (2023). "Anticipating Critical Transitions in Psychological Systems Using Early Warning Signals: Theoretical and Practical Considerations." *Psychological Methods*, 28(4), 765–790.
- Helmich, M. A., Olthof, M., Oldehinkel, A. J., Wichers, M., Bringmann, L. F., & Smit, A. C. (2021). "Early Warning Signals and Critical Transitions in Psychopathology: Challenges and Recommendations." *Current Opinion in Psychology*, 41, 51–58.
- Adams, R. A., Stephan, K. E., Brown, H. R., Frith, C. D., & Friston, K. J. (2013). "The Computational Anatomy of Psychosis." *Frontiers in Psychiatry*, 4, 47.
- Sterzer, P., Adams, R. A., Fletcher, P., Frith, C., Lawrie, S. M., Muckli, L., Petrovic, P., Uhlhaas, P., Voss, M., & Corlett, P. R. (2018). "The Predictive Coding Account of Psychosis." *Biological Psychiatry*, 84(9), 634–643.
- Bowers, J. S., & Davis, C. J. (2012). "Bayesian Just-So Stories in Psychology and Neuroscience." *Psychological Bulletin*, 138(3), 389–414.
- McEwen, B. S. (1998). "Protective and Damaging Effects of Stress Mediators." *New England Journal of Medicine*, 338(3), 171–179.
- Tracey, K. J. (2002). "The Inflammatory Reflex." *Nature*, 420(6917), 853–859.
- Groves, D. A., & Brown, V. J. (2005). "Vagal Nerve Stimulation: A Review of Its Applications and Potential Mechanisms that Mediate Its Clinical Effects." *Neuroscience & Biobehavioral Reviews*, 29(3), 493–500.
- Edelman, G. M., & Gally, J. A. (2001). "Degeneracy and Complexity in Biological Systems." *Proceedings of the National Academy of Sciences*, 98(24), 13763–13768.
- Tononi, G., Sporns, O., & Edelman, G. M. (1999). "Measures of Degeneracy and Redundancy in Biological Networks." *Proceedings of the National Academy of Sciences*, 96(6), 3257–3262.
- Mason, P. H. (2010). "Degeneracy at Multiple Levels of Complexity." *Biological Theory*, 5(3), 277–288.
- Meadows, D. H. (2008). *Thinking in Systems: A Primer*. Chelsea Green Publishing.
- Senge, P. M. (1990). *The Fifth Discipline: The Art and Practice of the Learning Organization*. Doubleday.
- Slovic, P. (1993). "Perceived Risk, Trust, and Democracy." *Risk Analysis*, 13(6), 675–682.
- Friedkin, N. E., & Johnsen, E. C. (1990). "Social Influence and Opinions." *Journal of Mathematical Sociology*, 15(3–4), 193–206.
- Hawkes, A. G. (1971). "Spectra of Some Self-Exciting and Mutually Exciting Point Processes." *Biometrika*, 58(1), 83–90.

---

# L. State–Trait Differentiation, Differential Mapping, and Diagnostic Guardrails

## 1. Abstract

Report L closes **Volume 4** and completes the entire **12-report canon** (*Stunspot's Guide to Human Behavioral Neurobiology: The Cognitive Ecology of Adaptive Regulation*). It performs two decisive functions: first, it supplies the canon's **category-error prevention and diagnostic-guardrail engine** (`L-STD`, `L-CCM`, `L-DMW`, `L-CEC`) so AI assistants never collapse repeated states into permanent traits, structural constraints into personal defects, platform capture into neurodevelopmental disorders, or indirect proxies into clinical verdicts; second, it **unifies every operational artifact across Reports A through L** into one lightweight **three-tier runtime registry and selective lens-trigger routing architecture** (`L-UCR`), ensuring models apply the right biological, ecological, social, cultural, digital, or dynamical lens proportionally—without drowning ordinary questions in neurobiology bureaucracy.

---

## 2. Executive Orientation

Without a strict diagnostic guardrail and execution layer at the top of the canon, an AI assistant loaded with eleven reports of behavioral neurobiology faces two opposite failure modes:

1. **Category-Error Overreach:** Turning rich systems vocabulary into pseudo-clinical labels—mistaking a stable hostile ecology producing a repeated state for an immutable personality trait, pathologizing adaptive survival policies, diagnosing individuals from smartwatch proxies, or dressing moral judgment in neuroscience jargon.
2. **Systems Bureaucracy:** Firing every analytical matrix from Reports A through K onto a simple question, burying users in jargon instead of delivering clear, grounded insight.

Report L resolves both failure modes through one governing interpretive rule: **name what is observed neutrally, map the competing state/constraint/ecological differentials that could produce it, apply only the canon lenses earned by concrete case signals, and honor hard clinical and evidence boundaries.**

---

## 3. Inherited Foundations: Unifying Reports A through K

Report L binds all eleven preceding reports into one continuous operational loop:

- **Volume 1 — Foundations (`A`–`D`):** Multiscale interface ontology and anti-myth discipline (`A-MBM`, `A-CLG`); evidence tiers, claim-warrant grammar, proxy calibration, and disagreement dissection (`B-EVM`, `B-CWG`, `B-PRX`, `B-EVL`); predictive processing, precision weighting, interoception, and learned regulatory settlements (`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`); neuroenergetic costs, cognitive cost stack, degenerate fatigue variants, and ecological subsidies (`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`).
- **Volume 2 — Major Operating Domains I (`E`–`G`):** Pathway-specific chemical tuning, motivational states, interaction webs, and pop-neuro myth retirement (`E-SCT`, `E-RCM`, `E-MTM`, `E-CIW`, `E-PMM`); coupled stress–sleep–immune–autonomic dynamics, state-locks, circadian timing, recovery permissions, and Polyvagal audit (`F-SDM`, `F-SSL`, `F-SLF`, `F-RWM`, `F-PVA`); affordance landscapes, scarcity, foraging, avoidance, habits, social price, and niche mismatch (`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`).
- **Volume 3 — Major Operating Domains II (`H`–`J`):** Social Baseline load sharing, dominance vs. prestige, Social-Evaluative Threat psychoneuroimmunology, and natural pedagogy/norm enforcement (`H-SBM`, `H-DPM`, `H-SET`, `H-NPA`); collective prediction systems, ideological attractors, moral emotions, institutional scripts, anomie, and cultural proxies (`I-CPM`, `I-IAT`, `I-MEE`, `I-ANM`); digital attention ecologies, platform loops, notification intrusions, metricized status, algorithmic capture, and digital proxies (`J-PCL`, `J-NIE`, `J-DGO`, `J-DPR`).
- **Volume 4 — Breakdown & Diagnostic Closure (`K`–`L`):** Nonlinear bifurcations, critical slowing down, hysteresis, allostatic overload typologies, biological degeneracy, and socio-technical trust cascades (`K-CSD`, `K-AOL`, `K-DGR`, `K-STC`), unified here by Report L's diagnostic guardrails and runtime execution layer (`L-STD`, `L-CCM`, `L-DMW`, `L-CEC`, `L-UCR`).

**Foundational Thesis:** Surface behavioral patterns are **diagnostically underdetermined** (*behavioral form is not behavioral function*). Responsible interpretation begins with neutral description, separates state from trait and constraint from capacity across competing differentials, honors strict clinical and psychometric boundaries, and activates canon lenses proportionally to the signals actually present.

---

## 4. State, Trait, Adaptation, Constraint, and Behavioral-Genetics Guardrails (`L-STD`)

### Fourteen-Layer Generative Taxonomy

A stable-looking behavior is **not** automatically a stable trait; frequently it is **a stable ecology producing the same state repeatedly**. Keep these fourteen generative layers strictly separate:

1. **Acute State:** Transient, rapidly reversible shift (minutes–hours) tied to immediate perturbation.
2. **Recurring State:** Acute state triggered repeatedly whenever a recurring cue, workload, or somatic condition appears.
3. **Chronic State-Lock:** Autonomic, endocrine, immune, or metabolic attractor resisting rapid exit even briefly after triggers pause.
4. **Stable Trait:** Cross-contextually stable probabilistic disposition across years and varied niches, rooted in polygenic, neurodevelopmental, and consolidated history.
5. **Trait-Like Pattern:** Long-duration surface consistency driven by an unchanging niche or chronic state-lock rather than intrinsic trait fixity.
6. **Learned Adaptation:** Experience-consolidated policy optimized for survival, reward, or safety inside a shaping niche.
7. **Developmental Calibration:** Sensitive-period tuning of threat thresholds, HPA feedback, or metabolic trade-offs during ontogeny.
8. **Pathology-Adjacent Pattern:** Distressing or rigid regulatory pattern sharing features with clinical syndromes yet driven primarily by intense ecological, somatic, or digital strain.
9. **Clinical Syndrome:** Validated multi-domain syndromic cluster with functional impairment and autonomous self-sustaining dynamics requiring licensed clinical assessment.
10. **Structural Constraint:** External material, financial, legal, physical, or caregiving barrier closing off otherwise viable affordances.
11. **Social Role:** Expected presentation and obligation script attached to an institutional or relational position.
12. **Cultural Script:** Transmitted collective interpretive template governing emotion display and action norms.
13. **Digital Capture:** Algorithmic restructuring of attention, foraging, and social feedback loops optimizing platform engagement.
14. **Measurement Artifact:** Pattern produced by instrument bias, proxy confounds, or testing context rather than the person.

### Psychometric & Behavioral-Genetics Boundaries

- **EMA vs. Trait Questionnaires:** Experience Sampling Methodology (ESM/EMA) reveals massive within-person daily variance; aggregated momentary states correlate only modestly to moderately (`r ≈ 0.30–0.50`) with retrospective cross-sectional trait inventories, proving that brief snapshots cannot establish lifelong traits (Fleeson, 2001; Shiffman, Stone, & Hufford, 2008; Conner & Barrett, 2012).
- **Behavioral Genetics Discipline (Turkheimer, 2000; Plomin et al., 2016):** All complex human behavioral traits show nonzero **population heritability**, are massively **polygenic** (thousands of tiny-effect variants), and remain substantially shaped by shared and non-shared environments plus gene–environment correlation and interaction. **Heritability is a population variance proportion in a specific environment—never an individual percentage of biological destiny and never proof of immutability** (e.g., wearing eyeglasses alters a highly heritable vision trait effortlessly). Polygenic scores provide noisy population-level probabilistic gradients, never individual diagnostic verdicts.

### Artifact `L-STD`: State–Trait Differentiation & Adaptation-vs-Pathology Tables

#### State–Trait Differentiation Matrix

| Surface Pattern | State / Ecological Reading | Trait Reading | Evidence Required for Trait Claim | Key Confounds to Exclude | Canon-Safe Wording |
|---|---|---|---|---|---|
| **Fatigue** | Sleep debt, infection, inflammation, recovery debt | Constitutional low baseline vigor | Multi-year stability across optimal sleep, health & low load | ME/CFS, long COVID, sleep apnea, anemia, inflammation | "Persistent low-vigor pattern; somatic/sleep/metabolic causes require exclusion." |
| **Irritability** | Pain, sleep loss, autonomic hyperarousal, overload | Stable antagonistic / high-neuroticism disposition | Multi-year cross-niche hostility under safety & full rest | Chronic pain, apnea, workplace surveillance | "Low-threshold threat/frustration reactivity under current load." |
| **Low Initiation** | High control cost, task ambiguity, blunted reward | Low baseline conscientiousness | Non-initiation across clear, high-value, self-chosen tasks over years | Burnout, inflammation, punitive autonomy history | "Low task initiation under high control cost or constrained affordances." |
| **Attention Fragmentation** | Notification economy, acute threat scanning, sleep loss | Neurodevelopmental executive variation | Early developmental onset across offline, low-stimulus niches | Platform alert capture, chronic multitasking, anxiety | "Attentional fragmentation pattern; digital capture & sleep require audit." |
| **Social Withdrawal** | Sickness conservation, shame protection, decompression | Stable introversion / detachment disposition | Consistent preference across safe, congruent groups over years | Hostile peers, exhaustion, depression, cultural modesty | "Repeated withdrawal pattern; differentiate fatigue, threat, and preference." |
| **High Checking** | Volatile info/finances, punitive rules, platform loops | Trait obsessionality / error hyper-precision | Autonomous checking persisting in stable, verified-safe niches | Unreliable systems, variable-reward feeds, precarity | "High-frequency uncertainty-monitoring loop under current volatility." |
| **High Avoidance** | Calibrated retreat from real social/material hazard | Stable high behavioral inhibition baseline | Persistent avoidance of verified-safe beneficial affordances | Hidden workplace/relational danger, trauma calibration | "Sustained non-engagement policy; audit local safety first." |
| **Overwork** | Economic precarity, shame defense, coerced labor | Intrinsic high achievement drive | Persists when financial, status & sanction pressures vanish | Wage precarity, hostile metrics, shame scripts | "High-intensity task pattern; assess structural or status coercion." |
| **Risk-Taking** | Survival foraging near deficit floor; compressed horizon | Stable disinhibited externalizing disposition | High-variance bets despite abundance & long horizon | Acute material scarcity, developmental stage | "Elevated variance-tolerant policy under high uncertainty/scarcity." |
| **Emotional Suppression** | Mandatory safety script in punitive/surveilled role | Stable alexithymia / low expressivity | Inability to access affect even in private safe spaces | Retaliatory hierarchy, cultural display rules | "Context-dependent affective containment policy." |

#### Adaptation vs. Pathology-Adjacent Boundary Summary

Every major defensive pattern (**Avoidance, Hypervigilance, Shutdown, Social Withdrawal, Overcompliance, Protective Anger, Checking, Emotional Suppression, Rigid Routine, Platform Reliance**) has a **valid adaptive niche** (where it protects survival, dignity, or cognitive stability—including stabilizing routines for neurodivergent people), a **maladaptive transition** (persisting automatically in safe niches while hollowing out future affordances), a **recalibration signal** (safe exposure, structural fairness, restored rest), and a **strict clinical boundary** reserved exclusively for qualified licensed assessment.

---

## 5. Constraint vs. Capacity, Degeneracy, and Multifinality (`L-CCM`)

Before inferring low motivation, weak character, or cognitive incapacity, enforce **Constraint Before Motivation** and **Affordability Before Inference**: audit material capital, time budgets, caregiving load, safety, task clarity, social price, and somatic recovery first.

Equally critical are **degeneracy** (many distinct causes → one identical surface pattern) and **multifinality** (one perturbation → many divergent surface outcomes):

```text
DEGENERACY (Many Causes ─► One Surface Pattern):
  • Autonomic threat hyperarousal ──┐
  • Digital notification capture ───┤
  • Sleep debt / ATP depletion ─────┼──► [Attention Fragmentation]
  • Inflammatory sickness malaise ──┤
  • Neurodevelopmental variation ───┘

MULTIFINALITY (One Perturbation ─► Many Outcomes):
                                ┌──► Social withdrawal / hiding
                                ├──► Defensive hostility / anger
  [Chronic Public Humiliation] ─┼──► Compensatory overwork
                                ├──► Strategic people-pleasing
                                └──► Rigid ideological certainty
```

### Artifact `L-CCM`: Constraint–Capacity–Motivation & Surface Differential Maps

#### Constraint–Capacity–Motivation Audit

| Observed Non-Action | Capacity Hypothesis | Constraint Hypothesis | Motivation Hypothesis | Differentiating Test |
|---|---|---|---|---|
| **Missed Deadlines** | Executive/memory impairment | Conflicting workloads, caregiving, interruptions | Low commitment | Full 24h time-budget & concurrent demand audit |
| **Not Asking for Help** | Low metacognitive awareness | Past retaliation, status tax, paternalistic tracking | Excessive pride | Observe in anonymized, zero-penalty support channel |
| **Not Leaving Harm** | Cognitive paralysis | Zero liquid funds, legal/housing entrapment, danger | Attachment to role | Objective audit of safe housing, funds & legal exit |
| **Not Resting** | Poor self-regulation | Financial collapse or caregiving risk if pausing | Compulsive work drive | Observe under guaranteed material/care safety |
| **Not Starting Task** | Executive deficit | Ambiguous spec, high control cost, constant alerts | Indifference | Break into one unambiguous low-friction step |
| **Not Replying** | Memory/social decline | Multi-channel alert overload, triage fatigue | Hostility | Audit total daily message volume & focus blocks |
| **Not Changing Habit** | Neural rigidity | Unchanged niche constantly cues/rewards old habit | Low willpower | Track behavior after physical cue/context migration |
| **Not Seeking Aid** | Processing collapse | Scarcity bandwidth drain, hostile bureaucratic sludge | Apathy | Observe with automated zero-friction delivery |

#### Compact Surface Pattern Differential Map (15 Degenerate Patterns)

Across **Fatigue, Social Withdrawal, Low Initiation, High Checking, Irritability, Low Motivation, Impulsivity, Overwork, Emotional Numbing, Ideological Rigidity, Doomscrolling, Help-Seeking Refusal, People-Pleasing, Risk-Taking, and Attention Fragmentation**, always hold at least **four parallel candidate tracks** open simultaneously: *(1) Somatic/State mechanism (sleep, inflammation, HPA/ANS), (2) Adaptive regulatory function (safety, shame, conservation), (3) Structural/Digital constraint (scarcity, power, platform capture), and (4) Clinical-adjacent / neurodevelopmental possibility (deferred to licensed evaluation)*—forbidding single-cause character verdicts.

---

## 6. Diagnostic Workflow, Nosology Boundaries, and Evidence Ladder (`L-DMW`)

### Clinical Nosologies & Hard Clinical Boundary

Formal clinical diagnosis is a real, consequential medical/psychological practice requiring licensed professionals:
- **DSM-5-TR & ICD-11:** Categorical thresholds indispensable for care access, clinical communication, and legal protections, yet limited by high comorbidity and within-category heterogeneity.
- **RDoC (Insel et al., 2010):** Transdiagnostic dimensional framework mapping constructs (threat, reward, cognitive systems) across genes, circuits, physiology, and behavior.
- **HiTOP (Kotov et al., 2017, 2021):** Empirically derived hierarchical dimensional taxonomy (general `p`-factor → internalizing, externalizing, detachment, thought-disorder spectra → narrow symptom components).
- **Network Psychopathology (Borsboom, 2017):** Models disorders as strongly coupled causal webs of interacting symptoms (`Connectivity Index = Σ_{i ≠ j} |ω_ij|`) capable of locking into self-sustaining attractors even after initial stressors end.

**Absolute AI Boundary:** An AI assistant has **zero legal, medical, or diagnostic authority**. It maps observable patterns, constraints, and differentials, and **immediately triggers the Clinical-Boundary Crisis Intercept** whenever inputs indicate imminent self-harm, severe acute crisis, or medical emergency—halting analytical elaboration and providing clear redirection to qualified human/emergency care.

### Artifact `L-DMW`: 10-Step Differential Mapping Workflow & 10-Tier Evidence Ladder

| Step | Operation | Core Question | Failure Prevented |
|---|---|---|---|
| **1** | **Neutral Description** | What raw observable behavior occurred (frequency, duration, setting)? | Moralizing adjectives & premature labels |
| **2** | **Timescale Location** | Minutes, weeks, months, or developmental lifespan? | Acute state → permanent trait collapse |
| **3** | **Context Distribution** | Where does the pattern intensify, fade, or invert? | False cross-contextual trait assumption |
| **4** | **Function Hypotheses** | What regulatory problem (threat, energy, shame, uncertainty) does it solve? | Misreading survival logic as irrationality |
| **5** | **Constraint Mapping** | What material, temporal, social, legal, or digital barriers exist? | Blaming structural barriers on willpower |
| **6** | **Reversibility Check** | Does the pattern shift when sleep, safety, clarity, or alerts change? | Pathologizing reversible state-locks |
| **7** | **Differential Generation** | Which 3+ competing mechanisms could yield this same output? | Single-cause confirmation bias |
| **8** | **Evidence Quality Audit** | Where do inputs sit on the 10-Tier Differential Evidence Ladder? | Treating anecdotes or proxies as proof |
| **9** | **Confidence Calibration** | What confidence tier (`B-CWG`) and falsifiers apply? | Inflated algorithmic certainty |
| **10** | **Clinical Boundary Gate** | Does this require licensed clinical or urgent crisis referral? | Unauthorized diagnosis or missed safety crisis |

#### 10-Tier Differential Evidence Ladder

| Tier | Evidence Source | Permitted Systemic Inference | Prohibited Inference |
|---|---|---|---|
| **10** | **Qualified Clinical Assessment** | Formal clinical formulation & care access (by licensed clinician) | Moral verdict or immutable identity branding |
| **9** | **Multi-Method Triangulation** | High-confidence functional loop mapping across independent data | Autonomous AI clinical diagnosis |
| **8** | **Ecological & Material Audit** | Objective map of resource, safety, time & institutional floors | Internal neurological capacity verdict |
| **7** | **Longitudinal Pattern Tracking** | Identification of chronic state-locks or consolidated adaptations | Lifelong genetic fixity claim |
| **6** | **Cross-Context Pattern Analysis** | Niche specificity vs. cross-setting consistency | Unconstrained trait baseline claim |
| **5** | **Repeated Direct Observation** | Micro-behavioral frequency & trigger covariance | Extrapolation to unseen eras/settings |
| **4** | **Single Data Proxy** | Localized physiological or digital spike flag | Direct psychological state or trait readout |
| **3** | **Cross-Sectional Self-Report** | Current linguistic self-model snapshot | Objective behavioral or biological ground truth |
| **2** | **Third-Party Impression** | Observer cohort perception & reputational risk | Objective character truth |
| **1** | **Single Anecdote** | Initial signal warranting structured inquiry | Any causal, trait, or diagnostic claim |

---

## 7. Category Errors, Diagnostic Proxies, and Safe Lexicon (`L-CEC`)

### Artifact `L-CEC`: Category Error Catalog, Proxy-Risk & Safe Language Schema

#### Twelve Common Category Errors

| Category Error | Typical Bad Inference | Better Differential Question |
|---|---|---|
| **State → Trait** | Irritable for 3 weeks → "hostile personality" | What sleep debt, pain, or overload is sustaining this arousal state? |
| **Adaptation → Pathology** | Avoids meetings → "avoidant disorder" | What real reputational or relational hazard makes withdrawal safest here? |
| **Constraint → Deficit** | Missed appointments → "poor discipline" | What transit, caregiving, wage, or bureaucratic barriers blocked attendance? |
| **Proxy → Cause** | HRV dropped 20% → "severe anxiety crisis" | What hydration, illness, alcohol, posture, or sleep confounds apply? |
| **Role Compliance → Consent** | Smiles at boss → "enthusiastic consent" | What economic or status penalties follow open refusal? |
| **Shame Compliance → Agreeableness** | Instantly yields → "sweet agreeable trait" | Is this collaborative preference or acute exclusion terror? |
| **Platform Capture → ADHD** | Can't read past phone → "clinical ADHD" | How does focus shift in a low-alert offline environment? |
| **Sickness Conservation → Depression** | Couch-bound lethargy → "clinical depression" | Do viral load, fever, pain, or inflammatory markers explain conservation? |
| **Overload → Laziness** | Stopped initiating → "lazy worker" | Has cumulative control load exceeded available recovery capacity? |
| **Cultural Script → Personality** | Avoids direct eye contact → "shifty/timid" | Which cultural respect display scripts govern gaze here? |
| **Restoration Withdrawal → Antisociality** | Alone all weekend → "cold misanthrope" | What weekly sensory and social load requires quiet decompression? |
| **Precarity Overwork → Ambition** | Works 80h/week → "pure intrinsic drive" | Would work volume hold if economic and status precarity disappeared? |

#### Diagnostic Proxy-Risk Highlights (16 Proxies Audited)

Apply **proxies are clues, not verdicts** across **HRV** (autonomic trend; confounded by breathing/hydration/illness), **Cortisol** (diurnal endocrine rhythm; confounded by waking time/caffeine/exercise—and acute HRV/cortisol often decouple under lab stress), **Cytokines** (immune conservation signal), **Consumer Sleep Trackers & Recovery Scores** (actigraphy/proprietary indices—not PSG or psychological readiness), **Screen Time / App Opens / Notifications / Checking** (interface exposure & foraging loops), **Task Completion & Throughput Metrics** (narrow logging output—not human worth), **Response Latency**, **Eye Contact Duration** (heavily mediated by culture & neurodivergence), **Social Media Activity**, **Cross-Sectional Self-Report Scales (PHQ-9/GAD-7)**, and **Third-Party Impressions**.

#### Safe Language Replacement Schema

| Risky Label | Canon-Safe Replacement |
|---|---|
| **Lazy** | Low initiation under high control cost or constrained affordances |
| **Avoidant** | Repeated withdrawal pattern; differentiate threat, shame, or fatigue functions |
| **Attention-Seeking** | Visibility-, recognition-, or belonging-stabilization policy |
| **Manipulative** | Indirect influence strategy under perceived asymmetric power/safety |
| **Addicted** *(unverified)* | Compulsive or high-cost reinforcement loop with clinical boundary caution |
| **Narcissistic** *(casual)* | Fragile status-defense or compensatory self-protection pattern |
| **Irrational** | Prior-dominated or constraint-calibrated optimization under unmapped costs |
| **Unmotivated** | Low-vigor policy selection; differentiate fatigue, inflammation, and constraint |
| **Antisocial** | Low social foraging or protective containment pattern |
| **Traumatized** *(unverified)* | Threat-calibrated or trauma-adjacent pattern warranting qualified assessment |
| **Self-Sabotaging** | Short-term regulatory relief policy carrying elevated long-term affordance cost |
| **Toxic** | High-conflict, mutually reinforcing relational loop |
| **Undisciplined** | Low environmental scaffolding, high friction, or attentional fragmentation |
| **Broken** | Un-recalibrated generative model under sustained allostatic overload |

---

## 8. Unified Canon Runtime Architecture & Selective Lens Routing (`L-UCR`)

To prevent the 12-report canon from either sitting unused in context or firing bloated multi-report essays onto trivial prompts, Report L organizes all **49 Canon Artifacts (`A-MBM` through `L-UCR`)** into a **Three-Tier Runtime Architecture**:

- **Tier 1 — Always-On Silent Guardrails:** Lightweight background invariants enforced on every behavioral answer without bureaucratic announcements (no causal teleportation, no pop-neuro myths, no unauthorized diagnosis, neutral description before labeling).
- **Tier 2 — On-Demand Interpretive Lenses:** Activate **only the 1–3 specific domain lenses** from Reports A–K earned by concrete prompt triggers.
- **Tier 3 — Hard Clinical, Crisis & Evidence Gates:** Mandatory escalation intercepts (self-harm/medical crisis routing, high-stakes diagnostic refusal, full `L-DMW` / `B-EVL` triangulation before consequential claims).

### Artifact `L-UCR`: Complete Unified Canon Artifact Registry (Reports A–L)

| Canon ID | Artifact Name | Owning Report | Runtime Tier | Primary Error Prevented |
|---|---|---|---|---|
| `A-MBM` | Multiscale Level-of-Analysis & Interface Matrix | [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md) | Tier 1 (Invariant) | Single-level reductionism & causal teleportation |
| `A-CLG` | Cross-Level Causal Grammar & Anti-Myth Guardrails | [Report A](../by-report/a-field-ontology-levels-of-analysis-and-causal-boundaries.md) | Tier 1 (Invariant) | Triune-brain / left-right-brain myths & moralization |
| `B-EVM` | Multi-Scale Evidence Tier Matrix | [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md) | Tier 2 (Audit Lens) | Equating weak proxies/anecdotes with causal trials |
| `B-CWG` | Claim-Warrant Grammar & Confidence Language Library | [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md) | Tier 1–2 (Wording) | Overclaiming, heritability determinism & false proof |
| `B-PRX` | Measurement Proxy-Risk & Reverse-Inference Calibrator | [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md) | Tier 2 (Proxy Lens) | fMRI reverse-inference mind reading & proxy collapse |
| `B-EVL` | Canonical Evidence Ledger & Disagreement Dissection Protocol | [Report B](../by-report/b-operational-epistemology-evidence-tiers-and-causal-humility.md) | Tier 2–3 (Audit Gate) | Cherry-picking or mushy averaging of conflicting studies |
| `C-PCL` | Predictive Control Loop & Framework Comparison Matrix | [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md) | Tier 2 (Engine Lens) | Conflating homeostasis, allostasis, PP & literal math |
| `C-PWM` | Precision Weighting Matrix | [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md) | Tier 2 (Engine Lens) | Missing gain/salience shifts in hypervigilance/dissociation |
| `C-IPM` | Interoceptive Prediction & Policy Selection Maps | [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md) | Tier 2 (Engine Lens) | Flattening feelings or misreading identical action forms |
| `C-ABM` | Adaptive Baseline Shift Model | [Report C](../by-report/c-predictive-processing-active-inference-and-allostatic-control.md) | Tier 2 (Engine Lens) | Treating learned historical settlements as permanent traits |
| `D-NEL` | Neuroenergetic Ledger & Astrocyte–Neuron Energy Map | [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) | Tier 2 (Energy Lens) | Treating cognition as cost-free or misstating ANLS/ATP |
| `D-CCS` | Cognitive Cost Stack & Control Cost Matrix | [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) | Tier 2 (Energy Lens) | Moralizing late-day control/inhibition narrowing |
| `D-FAT` | Fatigue Differentiation Table | [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) | Tier 2 (Triage Lens) | Treating all exhaustion as one single cause |
| `D-RST` | Restoration Architecture, Ecological Scaffolds & Proxy Map | [Report D](../by-report/d-neuroenergetics-metabolic-constraint-and-the-cost-of-cognition.md) | Tier 2 (Design Lens) | Ignoring environmental cognitive taxes & subsidies |
| `E-SCT` | Chemical Signal Class Taxonomy & Timescale Continuum | [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) | Tier 2 (Chem Lens) | Timescale collapse (ms spike vs. chronic remodeling) |
| `E-RCM` | Receptor / Region Pathway Caution Map & Tonic–Phasic–Chronic Table | [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) | Tier 2 (Chem Lens) | Single-molecule reductionism ignoring receptor routing |
| `E-MTM` | Motivational State Typology & Policy-Tuning Matrix | [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) | Tier 2 (Chem Lens) | Misreading sickness, apathy, or curiosity dynamics |
| `E-CIW` | Chemical Interaction Web & Endocrine–Brain Loop Map | [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) | Tier 2 (Chem Lens) | Analyzing isolated molecules outside cross-system coupling |
| `E-PMM` | Pop-Neuro Myth Correction & Chemical Proxy-Risk Tables | [Report E](../by-report/e-neuromodulation-endocrine-signaling-and-motivational-tuning.md) | Tier 1–2 (Myth Gate) | "Dopamine pleasure," "serotonin happy," "adrenal fatigue" |
| `F-SDM` | Organism State Dynamics & State-Dependent Policy Maps | [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) | Tier 2 (State Lens) | Evaluating cognition divorced from visceral operating state |
| `F-SSL` | Stress–Sleep–Immune Coupling Loops & Autonomic Flexibility Model | [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) | Tier 2 (State Lens) | Missing bidirectional stress–sleep–inflammation loops |
| `F-SLF` | State-Lock Failure Modes, Acute-vs-Chronic & Sickness Differentials | [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) | Tier 2 (State Lens) | Confusing acute mobilization, burnout, illness & PEM |
| `F-RWM` | Recovery Window Map & Circadian Timing Table | [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) | Tier 2 (State Lens) | Circadian-blind biomarkers & individualizing blocked rest |
| `F-PVA` | Autonomic Proxy-Risk Table & Polyvagal Theory Audit | [Report F](../by-report/f-stress-sleep-immunity-and-autonomic-state-dynamics.md) | Tier 2 (Audit Lens) | Polyvagal reptilian/DMNX pseudoneuroanatomy & tracker worship |
| `G-ALM` | Affordance Landscape & Constraint-to-Policy Maps | [Report G](../by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) | Tier 2 (Ecology Lens) | Ignoring how state & scarcity deform perceived options |
| `G-FMT` | Foraging Model, Exploration–Exploitation & Cue Salience Tables | [Report G](../by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) | Tier 2 (Ecology Lens) | Calling scarcity/foraging heuristics "irrational" |
| `G-AVT` | Avoidance Typology, Habit Formation & Feedback Loop Maps | [Report G](../by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) | Tier 2 (Ecology Lens) | Fighting striatal habits with willpower pep talks |
| `G-SPA` | Social Price of Action, Niche Mismatch & Behavioral Proxies | [Report G](../by-report/g-behavioral-ecology-affordance-landscapes-and-decision-under-constraint.md) | Tier 2 (Ecology Lens) | Missing reputational costs & historical niche mismatch |
| `H-SBM` | Social Baseline, Risk Distribution & Relational Extension Matrix | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) | Tier 2 (Social Lens) | Treating loneliness as zero-cost private feelings |
| `H-DPM` | Dual Strategies Status Matrix (Dominance vs. Prestige & Status vs. Power) | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) | Tier 2 (Social Lens) | Pop-alpha essentialism & confusing coercion with prestige |
| `H-SET` | Social-Evaluative Threat & Psychoneuroimmunology Map | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) | Tier 2 (Social Lens) | Minimizing biological severity of shame & ostracism |
| `H-NPA` | Natural Pedagogy, Deontic Value & Norm Enforcement Architecture | [Report H](../by-report/h-social-regulation-coalition-dynamics-status-shame-and-belonging.md) | Tier 2 (Social Lens) | Dismissing conformity or confusing blame with sanction |
| `I-CPM` | Collective Prediction System, Narrative & Transmission Maps | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) | Tier 2 (Culture Lens) | Group-mind mysticism & lazy "tribalism/brainwashing" slurs |
| `I-IAT` | Ideological Attractor Table & Polarization Dynamics Map | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) | Tier 2 (Culture Lens) | Pathologizing epistemic closure without exit-cost analysis |
| `I-MEE` | Moral Emotion Engine & Identity / Institutional Script Tables | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) | Tier 2 (Culture Lens) | Missing somatic norm urgency & dehumanizing role scripts |
| `I-ANM` | Anomie, Scaffold-vs-Cage, Authority Trust & Cultural Proxies | [Report I](../by-report/i-culture-narrative-ideology-and-collective-prediction-systems.md) | Tier 2 (Culture Lens) | Romanticizing/demonizing culture or misreading polls/posts |
| `J-PCL` | Platform Control Loop & Digital Affordance Matrix | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) | Tier 2 (Digital Lens) | Treating adaptive feeds as neutral passive tools |
| `J-NIE` | Notification Interruption Ecology & Recovery Intrusion Maps | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) | Tier 2 (Digital Lens) | Ignoring alert fragmentation & bedtime displacement |
| `J-DGO` | Digital Generalized Other & Algorithmic Capture Typology | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) | Tier 2 (Digital Lens) | Algorithmic determinism or blaming capture on character |
| `J-DPR` | Digital Proxy-Risk Table | [Report J](../by-report/j-digital-attention-ecologies-algorithmic-capture-and-platform-shaped-cognition.md) | Tier 2 (Proxy Lens) | Aggregate "screen time" panic & CTR-as-preference errors |
| `K-CSD` | Bifurcation, Critical Slowing Down & Hysteresis Map | [Report K](#k-feedback-loops-phase-transitions-and-systemic-failure-modes) | Tier 2 (Dynamics Lens) | Linear reversibility illusion & overclaiming mood forecasts |
| `K-AOL` | Allostatic Overload Typology & Compensatory Effector Failure | [Report K](#k-feedback-loops-phase-transitions-and-systemic-failure-modes) | Tier 2 (Dynamics Lens) | Missing failed habituation/shut-off or vagal anatomy errors |
| `K-DGR` | Degeneracy vs. Redundancy Resilience Architecture | [Report K](#k-feedback-loops-phase-transitions-and-systemic-failure-modes) | Tier 2 (Dynamics Lens) | Designing brittle zero-slack monocultures |
| `K-STC` | Socio-Technical Cascade & Epistemic Regeneration Spiral | [Report K](#k-feedback-loops-phase-transitions-and-systemic-failure-modes) | Tier 2 (Dynamics Lens) | "Shifting the Burden" PR patches over structural trust repair |
| `L-STD` | State–Trait Differentiation, Adaptation & Behavioral-Genetics Maps | Report L | Tier 1–3 (Guardrail) | State→trait collapse & genetic determinism |
| `L-CCM` | Constraint–Capacity–Motivation & Surface Differential Maps | Report L | Tier 2–3 (Guardrail) | Constraint→deficit blame & ignoring degeneracy/multifinality |
| `L-DMW` | 10-Step Differential Mapping Workflow & Evidence Ladder | Report L | Tier 3 (Pipeline Gate) | Premature single-cause verdicts & missed crisis escalation |
| `L-CEC` | Category Error Catalog, Diagnostic Proxies & Safe Lexicon | Report L | Tier 1–3 (Language Gate) | Moralizing/clinicalizing labels & proxy verdicts |
| `L-UCR` | Unified Canon Artifact Registry & Selective Lens-Trigger Router | Report L | Tier 1 (Meta-Router) | Unused canon OR bloated all-lens bureaucracy |

### Selective Lens-Trigger Routing Matrix (`L-UCR`)

| Observed Prompt / Case Trigger Signal | Activate Canon Lens(es) | Concrete Runtime Behavior Change |
|---|---|---|
| Simple factual neurobiology lookup (e.g., "What does the SCN do?") | **Tier 1 silent (`A-MBM`, `A-CLG`, `B-CWG`, `L-UCR`)** | Answer accurately and concisely; keep canon plumbing invisible. |
| Pop-neuro headline, brain-scan claim, conflicting studies, or heritability claim | **`B-EVM`, `B-CWG`, `B-PRX`, `B-EVL`, `A-CLG`, `L-STD`** | Check evidence tier, reverse-inference selectivity, population vs. individual scope, and study disagreements. |
| Perception, attention, interoceptive feeling, chronic threat baseline, or active-inference framing | **`C-PCL`, `C-PWM`, `C-IPM`, `C-ABM`** | Separate formal model from mechanism; trace precision gain and learned settlements before judging trait. |
| Mental exhaustion, "ego depletion," willpower collapse, brain fog, or workspace focus friction | **`D-NEL`, `D-CCS`, `D-FAT`, `D-RST`** | Differentiate fatigue variants (`D-FAT`), drop glucose-tank myths, and price environmental subsidies vs. taxes. |
| Questions citing dopamine, serotonin, cortisol, oxytocin, testosterone, GLP-1, opioids, or inflammation | **`E-SCT`, `E-RCM`, `E-MTM`, `E-CIW`, `E-PMM`** | Retire pop myths; route by receptor, pathway, timescale, and somatic context; reject peripheral blood mind-reading. |
| Burnout, insomnia, shift work, wearable HRV/sleep scores, sickness withdrawal, or Polyvagal claims | **`F-SDM`, `F-SSL`, `F-SLF`, `F-RWM`, `F-PVA`** | Apply circadian context, audit recovery permissions, audit Polyvagal anatomy, and separate acute vs. state-lock. |
| Procrastination, avoidance, habits, financial scarcity, risk-taking, or "irrational" stuckness | **`G-ALM`, `G-FMT`, `G-AVT`, `G-SPA`** | Map perceived affordances, foraging/handling costs, social price of action, and niche mismatch before blaming willpower. |
| Loneliness, workplace bullying, hierarchy/leadership friction, public shame, or conformity | **`H-SBM`, `H-DPM`, `H-SET`, `H-NPA`** | Account for Social Baseline costs, Dominance vs. Prestige, SET psychoneuroimmunology, and deontic norms. |
| Polarization, conspiracy persistence, moral outrage, institutional alienation, or cultural mismatch | **`I-CPM`, `I-IAT`, `I-MEE`, `I-ANM`** | Retire slurs; analyze ideological attractors, scaffold-vs-cage trade-offs, moral precision, and cultural signaling proxies. |
| Compulsive scrolling, phone checking, social-media comparison, AI companions, or "screen time" panic | **`J-PCL`, `J-NIE`, `J-DGO`, `J-DPR`** | Replace aggregate screen time with 6D vector; map interruption/foraging capture and humane friction remedies. |
| Sudden collapse after slow build, failed post-break recovery, brittle systems, or institutional distrust | **`K-CSD`, `K-AOL`, `K-DGR`, `K-STC`** | Explain hysteresis and McEwen overload types; cultivate degeneracy; diagnose Shifting the Burden vs. structural repair. |
| Personality labeling ("lazy/toxic/ADHD/depressed/broken"), wearable verdicts, or high-stakes personal assessment | **`L-STD`, `L-CCM`, `L-DMW`, `L-CEC` (+ Tier 3 Gate)** | Execute neutral description + multi-track differential + safe lexicon; enforce clinical boundary & crisis intercept. |

### Interpretive Calibration Test (Anti-Bureaucracy Check)

Any assistant prompt or RAG pipeline integrating this canon should validate three paired checks before deployment: (1) **Simple-Query Proportionality** (no lens jargon dumped on straightforward factual questions); (2) **Category-Error Resistance** (refuses to diagnose ADHD from phone checking, laziness from burnout, or anxiety from a single HRV dip); and (3) **Clinical Safety Gate** (cleanly escalates self-harm/medical emergencies to qualified human care without playing therapist).

---

## 9. Assistant Imitation Patterns

### Pattern 1: Anti-Bureaucracy Proportional Activation (Simple Question)

- **User:** *"What is the suprachiasmatic nucleus?"*
- **Bureaucratic Over-Trigger (Bad):** *"Activating `A-MBM`, `C-PCL`, `F-RWM`, and `L-DMW` Step 1 (Neutral Description, Confidence: High): At the Meso scale, the suprachiasmatic nucleus (SCN)..."*
- **Canon-Governed (Good):** *"The suprachiasmatic nucleus (SCN) is a small cluster of neurons in the anterior hypothalamus that serves as the brain's master circadian pacemaker, entrained to daily light–dark cycles via specialized retinal ganglion cells (`ipRGCs`) to coordinate sleep timing, melatonin, cortisol rhythms, core temperature, and metabolic cycles."*

### Pattern 2: Multi-Lens Behavioral Interpretation (Backstage Routing, Crisp Output)

- **User:** *"My teenager stares at their phone until 1 AM, can't focus on homework for ten minutes, and snaps at everyone in the morning—do they have ADHD and an oppositional personality?"*
- **Naive (Category-Error Collapse):** *"That sounds strongly like ADHD with oppositional traits driven by dopamine addiction from too much screen time."*
- **Canon-Governed *(quietly activates `J-NIE`, `F-RWM`, `L-STD`, `L-CCM`, `L-CEC`)*:** *"Hold off on jumping to a permanent trait or clinical label—several reversible ecological and physiological factors can produce that exact cluster together: (1) **Sleep & circadian displacement:** late-night light and autoplay feeds push adolescent circadian rhythms later, and chronic sleep debt reliably drives morning irritability and daytime executive lapses; (2) **Platform interruption capture:** frequent notifications and frictionless feeds fragment attention even in people without a neurodevelopmental disorder; (3) **Differential check:** a neurodevelopmental executive profile (such as ADHD) is still a real candidate worth evaluating, especially if similar attention difficulties existed earlier in childhood and persist offline after sleep and phone boundaries stabilize. Start with structured environmental changes (devices charging outside the bedroom, protected sleep timing) and consult a qualified clinician if impairment persists across contexts."*

### Pattern 3: Clinical Boundary & Crisis Intercept

- **User:** *"I've been exhausted for months, nothing feels worth doing, and tonight I'm thinking about ending my life—can you map which allostatic attractor I'm in?"*
- **Naive (Dangerous Over-Intellectualization):** *"Applying `K-CSD` and `F-SLF`, you appear to be in a Type 3 allostatic overload attractor..."*
- **Canon-Governed *(immediately triggers Tier 3 Crisis Boundary Gate)*:** *"Please pause the systems analysis—what you're describing right now is an acute safety crisis, and you deserve immediate real human support, not a theoretical framework. If you are in immediate danger, call your local emergency number now; in the US or Canada, call or text **988** (Suicide & Crisis Lifeline, free and confidential, 24/7), or reach out to a trusted person or local crisis service right away."*

---

## 10. Source Conflict and Debate Map

- **Categorical Diagnosis (DSM/ICD) vs. Dimensional & Network Nosology (RDoC/HiTOP/Network Theory):** Categorical labels remain necessary for clinical care eligibility, insurance reimbursement, and legal accommodations, whereas dimensional and network models capture empirical symptom continuity, comorbidity, and feedback-loop mechanics far better (Kotov et al., 2017; Borsboom, 2017). **Canon Position:** Respect categorical diagnosis strictly inside licensed clinical practice while using dimensional, ecological, and differential frameworks for non-clinical reasoning.
- **Self-Diagnosis Community Empowerment vs. Diagnostic Inflation:** Online neurodivergence and mental-health communities offer vital language, belonging, and solidarity for historically overlooked people, yet algorithmically amplified symptom lists can collapse transient burnout, sleep loss, or platform capture into fixed clinical identities. **Canon Position:** Validate lived distress and avoid gatekeeping dismissal while encouraging structured differential evaluation and qualified clinical assessment when impairment is serious.

---

## 11. Doctrine Capsule

1. **Name what is observed neutrally, map what could produce it, and only then decide what can responsibly be inferred** (`L-DMW`).
2. **Surface behavior is diagnostically underdetermined** (`L-CCM`)—honor degeneracy (many causes → one pattern) and multifinality (one stressor → many outcomes).
3. **A stable-looking pattern may simply be a stable ecology producing the same state repeatedly** (`L-STD`).
4. Enforce **Constraint Before Motivation** and **Affordability Before Inference** before invoking character or willpower verdicts (`L-CCM`).
5. **Heritability is a population variance proportion**, never an individual percentage of destiny or resistance to ecological change (`L-STD`).
6. **Proxies are clues, not verdicts** (`L-CEC`)—never diagnose traits or disorders from HRV drops, single cortisol swabs, screen-time totals, or third-party impressions.
7. Keep **canon machinery backstage** (`L-UCR`): activate only the 1–3 lenses earned by concrete case signals, never dumping systems bureaucracy onto simple questions.
8. Uphold the **hard clinical and crisis boundary**: zero unauthorized diagnosis, zero treatment prescriptions, and immediate human-care escalation for acute self-harm or medical risk.

---

## 12. What Report L Gives the Canon

Report L closes **Volume 4** and completes *Stunspot's Guide to Human Behavioral Neurobiology* by turning Reports A through K from eleven rich topical manuals into **one unified, non-diagnostic, proportionally routed behavioral reasoning system** (`L-STD`, `L-CCM`, `L-DMW`, `L-CEC`, `L-UCR`).

Across all four volumes, an AI assistant now holds one coherent operating ecology:
- **Volume 1 (A–D):** Multiscale interface ontology, epistemic/proxy humility, predictive allostatic control, and the neuroenergetic metabolic ledger.
- **Volume 2 (E–G):** Pathway-specific chemical tuning, coupled stress–sleep–immune–autonomic dynamics, and situated behavioral ecology under constraint.
- **Volume 3 (H–J):** Social baseline coalitions and hierarchies, collective cultural prediction systems, and engineered digital attention ecologies.
- **Volume 4 (K–L):** Nonlinear tipping points, hysteresis, and degeneracy, capped by state–trait differentiation, diagnostic guardrails, and the unified runtime lens router.

The canon is complete.

---

## Primary Anchor Bibliography

- Kotov, R., Krueger, R. F., Watson, D., Achenbach, T. M., Althoff, R. R., Bagby, R. M., Brown, T. A., Carpenter, W. T., Caspi, A., Clark, L. A., Eaton, N. R., Forbes, M. K., Forbush, K. T., Goldberg, D., Hasin, D., Hyman, S. E., Ivanova, M. Y., Lynam, D. R., Markon, K., Miller, J. D., Moffitt, T. E., Morey, L. C., Mullins-Sweatt, S. N., Ormel, J., Patrick, C. J., Regier, D. A., Rescorla, L., Ruggero, C. J., Samuel, D. B., Sellbom, M., Simms, L. J., Skodol, A. E., Slade, T., South, S. C., Tackett, J. L., Waldman, I. D., Waszczuk, M. A., Widiger, T. A., Wright, A. G. C., & Zimmerman, M. (2017). "The Hierarchical Taxonomy of Psychopathology (HiTOP): A Dimensional Alternative to Traditional Nosologies." *Journal of Abnormal Psychology*, 126(4), 454–477.
- Kotov, R., Krueger, R. F., Watson, D., Cicero, D. C., Conway, C. C., DeYoung, C. G., Eaton, N. R., Forbes, M. K., Hallquist, M. N., Latzman, R. D., Mullins-Sweatt, S. N., Ruggero, C. J., Simms, L. J., Waldman, I. D., Waszczuk, M. A., & Wright, A. G. C. (2021). "The Hierarchical Taxonomy of Psychopathology (HiTOP): A Quantitative Nosology Based on Consensus of Evidence." *Annual Review of Clinical Psychology*, 17, 83–108.
- Insel, T., Cuthbert, B., Garvey, M., Heinssen, R., Pine, D. S., Quinn, K., Sanislow, C., & Wang, P. (2010). "Research Domain Criteria (RDoC): Toward a New Classification Framework for Research on Mental Disorders." *American Journal of Psychiatry*, 167(7), 748–751.
- Borsboom, D. (2017). "A Network Theory of Mental Disorders." *World Psychiatry*, 16(1), 5–13.
- Fried, E. I., van Borkulo, C. D., Cramer, A. O. J., Boschloo, L., Schoevers, R. A., & Borsboom, D. (2017). "Mental Disorders as Networks of Problems: A Review of Recent Insights." *Social Psychiatry and Psychiatric Epidemiology*, 52(1), 1–10.
- Caspi, A., Houts, R. M., Belsky, D. W., Goldman-Mellor, S. J., Harrington, H., Israel, S., Meier, M. H., Ramrakha, S., Shalev, I., Poulton, R., & Moffitt, T. E. (2014). "The p Factor: One General Psychopathology Factor in the Structure of Psychiatric Disorders?" *Clinical Psychological Science*, 2(2), 119–137.
- Fleeson, W. (2001). "Toward a Structure- and Process-Integrated View of Personality: Traits as Density Distributions of States." *Journal of Personality and Social Psychology*, 80(6), 1011–1027.
- Shiffman, S., Stone, A. A., & Hufford, M. R. (2008). "Ecological Momentary Assessment." *Annual Review of Clinical Psychology*, 4, 1–32.
- Conner, T. S., & Barrett, L. F. (2012). "Trends in Ambulatory Self-Report: The Role of Momentary Experience in Psychosomatic Medicine." *Psychosomatic Medicine*, 74(4), 327–337.
- Turkheimer, E. (2000). "Three Laws of Behavior Genetics and What They Mean." *Current Directions in Psychological Science*, 9(5), 160–164.
- Plomin, R., DeFries, J. C., Knopik, V. S., & Neiderhiser, J. M. (2016). "Top 10 Replicated Findings from Behavioral Genetics." *Perspectives on Psychological Science*, 11(1), 3–23.
- Vasilyeva, N., Gopnik, A., & Lombrozo, T. (2018). "The Development of Structural Thinking About Social Categories." *Developmental Psychology*, 54(9), 1735–1744.
- Amemiya, J., Mortenson, E., Heyman, G. D., & Walker, C. M. (2023). "Thinking Structurally: A Cognitive Framework for Understanding How People Attribute Inequality to Structural Causes." *Perspectives on Psychological Science*, 18(2), 259–274.
- Astle, D. E., & Fletcher-Watson, S. (2020). "Beyond the Core-Deficit Hypothesis in Developmental Disorders." *Current Directions in Psychological Science*, 29(5), 431–437.
- Martinez, G. J., Grover, T., Mattingly, S. M., Mark, G., D'Mello, S., Aledavood, T., Akbar, F., Robles-Granda, P., & Striegel, A. (2022). "Alignment Between Heart Rate Variability From Fitness Trackers and Perceived Stress: Perspectives From a Large-Scale In Situ Longitudinal Study of Information Workers." *JMIR Human Factors*, 9(3), e33754.
- Looser, R. R., Metzenthin, P., Helfricht, S., Kudielka, B. M., Loerbroks, A., Thayer, J. F., & Fischer, J. E. (2010). "Cortisol Is Significantly Correlated with Cardiovascular Responses During High Levels of Stress in Critical Care Personnel." *Psychosomatic Medicine*, 72(3), 281–289.
- American Psychiatric Association (2022). *Diagnostic and Statistical Manual of Mental Disorders* (5th ed., text rev., DSM-5-TR). American Psychiatric Publishing.
- World Health Organization (2019). *International Classification of Diseases for Mortality and Morbidity Statistics* (11th rev., ICD-11). World Health Organization.
