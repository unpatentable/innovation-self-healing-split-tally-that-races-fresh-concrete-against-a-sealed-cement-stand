# Self-Healing Split Tally That Races Fresh Concrete Against a Sealed Cement Standard

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Structural Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=structural-materials)

---

### Why We Invented This Technology
Root constraint: a self-building family or small mason cannot tell, while the mix is still wet and fixable, whether concrete or blocks will be strong enough, because strength depends on the actual water, cement quality, sand salt and curing, and shows only days or weeks later. Those at risk are the low-income households, schoolchildren and tenants among the roughly 1 billion people in informal settlements (background UN-scale figure, not checked in this search), plus many more in self-built homes. Most will never see a collapse, but the harm is catastrophic when an earthquake or overload finds weak concrete: earthquakes in Haiti (2010) and Türkiye-Syria (2023) each killed tens of thousands or more, with poor construction a major contributor, though no reliable count isolates weak concrete alone. The search summary reported one set of Haitian blocks averaging about 5.3 MPa on net area with wide scatter, and one paper on residential concrete with 7 in 10 in-situ results below the national benchmark (summaries only, full papers not read; https://www.researchgate.net/publication/283707974 and https://www.researchgate.net/publication/378073113). The best options today are cube crushing at a lab, which gives an answer after the pour; the slump cone, which measures flow rather than strength; the rebound hammer, which works only on hardened concrete and needs calibration; and the block drop test, which is cheap and useful but only screens finished blocks. None gives a small builder an affordable strength warning before the pour. It stays unsolved because cement sellers gain little from exposing bad mixes, labs serve large projects, informal builders are outside inspection, and the family who bears the risk has no way to demand proof. If nothing changes, weak homes and schools will keep being built and will stand for decades as hidden hazards, while cautious builders waste scarce money on extra cement that may not fix the real fault.

### The Innovation
## Abstract
A pocket-sized, power-free test tells a household, before pouring, whether a hand-mixed concrete batch contains enough live cement per unit of paste. A fixed volume of screened paste must neutralise a pre-weighed buffer dose faster than a sealed "barely acceptable" cement standard running beside it. The readout is a two-part strip whose borate-responsive polymer seam heals only once the buffer is exhausted. Healed seams lift small weights and unhealed seams slide apart. One reading captures both over-watering and inert adulteration, and a third well shows whether the batch can be rescued with extra cement. Mason and household each own half of the strip, so a pass becomes a physical, jointly held record.

## Background & Prior Work
Practical incumbents are the hand squeeze, slump cone and 28-day cube. Slump cannot detect weak cement, and cubes report too late. Kelly-Vail analysis measures water by chloride titration and cement by calcium, with results reported in [under 15 minutes](https://apps.dtic.mil/sti/tr/pdf/ADA039120.pdf). It needs trained operators, and calcium also comes from chalk. [US 4,196,614](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4196614) covers on-site cement and water analysis. PVA-borate healing is known, but not found as a concrete assay. This design differs in its seam readout, race against a standard, and single lumped measurement.

**Margin:** a pre-pour verdict in about 20 minutes instead of 28 days, at about 1/39 of the cost.
**Basis:** cube set about $15 (recalled, varies by country); this design $0.35 card + $6 kit/200 uses = $0.38 (estimate); 15/0.38 ≈ 39. Time: 40,320 min/20 min ≈ 2,000.

## Competitive Landscape & Strategic Edge
Laboratories sell cube crushing, and instrument makers sell maturity sensors, rebound hammers and microwave water meters. These mostly serve engineered sites and assume electricity, calibration or a paying contractor. Mix-design apps calculate proportions but cannot detect what is actually in the bag or bucket. The blind spot is a shared assumption that cement and water must be measured separately and then interpreted. A household needs only one answer: is this paste at least as good as an acceptable paste? Comparison against a standard, long used in coinage assay, removes the need for calibration, temperature correction and numerical literacy. The split tally, an old accounting device, removes the need to trust whoever holds the instrument.

## Core Concept
**1. What is measured.** Féret's strength law relates strength to the square of the cement volume fraction in paste, including water and air. For a fixed paste volume, live cement per millilitre is:

D = a / (1/3.15 + w/c) g/mL

Here *a* is the active-cement fraction and w/c is the water/cement mass ratio. Extra water lowers D, and so does inert filler. The proposed limit is D* = 1.09 g/mL, equal to sound cement at w/c 0.60. Unadulterated paste at w/c 0.80 gives 0.90 and fails. Cement cut 30% with inert dust at w/c 0.60 gives 0.76 and fails, although slump may look normal.

**2. Selective chemistry.** Each of three 50 mL wells holds 40 mL of water, 8.7 mmol (1.6 g) triethanolamine hydrochloride (pKa about 7.8) and 0.8 mmol (50 mg) boric acid. Clinker dissolves rapidly in this undersaturated buffer and releases base. The dose assumes about 4 mmol base per gram of cement in 8–10 minutes at 25 °C, roughly one-fifth of cement's total acid-neutralising capacity. This value is an estimate. The rule for resetting it is: dose = 2.18 g × measured 10-minute release (mmol/g). Chalk contributes little because dissolved calcium suppresses calcite dissolution once pH exceeds about 7. Sand and most ash release little base on this timescale. When the buffer is exhausted, pH climbs steeply from about 9 towards 12.

**3. The healing seam.** Each strip has two halves overlapping by 15 × 15 mm.
- **Carrier:** polyester nonwoven filled with annealed, water-insoluble polyvinyl alcohol (PVA).
- **Healing face:** a dry 3:1 blend of hydroxypropyl guar and PVA at about 20 g/m², swelling to a combined layer of roughly 0.2–0.3 mm at 8–10 wt% polymer.
- **Contact:** a low-friction clip applying about 2 kPa and guiding the halves in line.

In acidic or neutral solution, the faces form a shear-thinning, slippery layer. As pH passes roughly 8.5–9.5, boric acid becomes borate and forms reversible diol bridges across the seam. An 80 g steel weight on the lower half applies about 0.69 N after buoyancy, or 3 kPa shear. An unhealed seam should slide more than 5 mm in 10 seconds, and a healed seam less than 1 mm. Both are design targets.

Self-healing is essential because the operator does not know when the endpoint will arrive. A one-shot adhesive tested too early is ruined. This seam slips, is lowered, re-seats and heals again, so it can be probed every minute.

**4. The race.** All wells share one lid, one hand-operated paddle and one temperature.

| Well | Contents | Buffer dose | Question |
|---|---|---|---|
| Reference (R) | 2.18 g sealed certified cement + 1.3 mL water | 100% | When is the limit reached? |
| Pour (P) | 2.0 mL batch paste | 100% | Is D ≥ D*? |
| Rescue (F) | 2.0 mL batch paste | 85% | Is D ≥ 0.85 D*? |

Boric acid is the same in every well. If base release follows approximately t^0.5, crossing time varies as 1/D². A paste 10% short of the limit therefore takes about 12.3 minutes when the reference takes 10. Temperature, stirring, seam diffusion and polymer softening affect all wells similarly and largely cancel.

**5. Procedure.**
1. Mason and household sign and tear the numbered tally along its irregular printed line. The household half clips to the lid and the mason's half to the weight.
2. When water first touches the batch, wet the reference cement with its supplied water ampoule. Hold it in its capsule.
3. After mixing, the household takes mortar from three places. A 60 mL piston barrel with a 150 µm mesh is tapped and pressed gently (below 20 kPa) to collect about 6 mL of paste.
4. Tap out air, then fill and strike level two 2.0 mL cups.
5. Tip both cups and the reference into the wells together. Lower the lid and stroke the paddle once per second.
6. Each minute, raise the lid 5 mm for 10 seconds, then lower it.
7. Stop at the first lift when R holds its weight, and read P and F on that same lift.

**Decision rule**
- **R and P hold:** pour.
- **R and F hold, P slides:** add one-third of the original cement mass, no water, remix for 3 minutes and retest.
- **Only R holds:** do not use the batch structurally.
- **P holds before half of R's eventual time:** void; suspect lime or another added alkali. Honest paste would need w/c near 0.33 to do this.
- **R does not hold within 25 minutes:** void.

The rescue dose follows from D. At the rescue limit, over-watered sound cement has w/c 0.76. Adding one-third more cement lowers this to 0.57, giving D = 1.12. If the cause is instead 24% inert filler at w/c 0.50, adding the same poor cement gives D = 1.09, which is borderline, so the retest is mandatory.

**6. Governance built into the material.** Neither party can assemble the tally alone. A passing strip is rinsed, dried while joined and kept with the element's name. Failed halves return separately to their owners. Columns, beams and ring beams are always tested. For other batches, the household rolls a die *after* mixing and tests on 1 or 2. If ten batches are deficient, the chance of catching at least one is 1 − (2/3)^10 = 98%, assuming the test detects each sampled deficiency. No phone, registry or token is required.

**7. Bag-check embodiment.** Before purchase, 20 g of cement is weighed on a folding balance against a supplied counterweight and mixed with 12 mL water. Testing this paste isolates cement quality from site water. Block makers should use this mode because zero-slump mixes may not yield paste through the mesh.

## Physics & Logical Feasibility
Mass balances close. Neutralising 8.7 mmol acid releases about 4.4 mmol calcium, or 0.11 M. If tricalcium silicate dominates, silica reaches about 36 mM (0.2 wt%), low enough that bulk gelation is unlikely. At this calcium level and pH 7 or above, equilibrium limits dissolved carbonate to roughly 1 mM or less, so chalk's contribution is far below the acid dose. Diffusion across 0.3 mm takes about 90 seconds at 5 × 10⁻¹⁰ m²/s and is common to all wells.

Combining estimated errors for paste volume, probe interval and reagents gives about ±7% in D, or ±14% in inferred strength. The design assumes that screened paste represents batch paste and that short-term base release tracks strength-giving cement. Neither has been demonstrated here.

## Implementation Readiness & Key Constraints
No component requires new science, but the integrated assay is untested. The first go/no-go experiment should compare seam slip with pH from 6 to 12.5 in calcium-rich buffer.

- **Months 0–9:** tune seam, load and buffer; measure base release at 10, 25 and 40 °C.
- **Months 9–18:** blind trials across w/c 0.40–1.0, 0–40% fillers, stale cement and silty sands, paired with cubes.
- **Months 18–30:** operator trials with masons and households; shelf-life testing.
- **Months 30–48:** local card production and submission as a screening method to standards bodies.

Estimated development cost is $3–6 million. Each cement class needs its own reference: ordinary, limestone and fly-ash blends come first. Slag-rich cements remain excluded until calibrated because they release less early base.

## Utility & Purpose
The test moves quality knowledge to the only moment when it can change the outcome. Families can reject or repair a column batch before it supports a roof. Masons gain proof of good work and a reason to resist requests for extra water. Buyers can check a bag before paying the full order. Households using surplus cement as insurance can reduce it when results are consistently comfortable. Immediate users include owner-builders, small contractors, block yards and post-disaster reconstruction programmes. The test directly addresses over-watering, inert adulteration and lost cement activity. It does not detect chloride in sand, poor compaction, inadequate curing or missing reinforcement, so those checks remain necessary.

## Potential Applications & Impact
Aid programmes could require tallies for columns and ring beams before releasing the next construction instalment. Lenders and tenants could inspect dried tallies alongside photographs. Cement dealers could run public bag checks, making adulteration commercially risky. Researchers could use the wells as an inexpensive reactivity screen for aged cement.

The broader contribution is a class of "healing-gated" assays: a chemical threshold becomes a repeatable load-bearing event, and a co-run standard replaces calibration. With other buffers and bond chemistries, similar devices might check lime for water treatment, soil stabiliser dose or fertiliser alkalinity. Over time, routine batch evidence could connect informal builders with formal codes without requiring laboratories everywhere.

## Market/Adoption Feasibility (If Applicable)
Estimated consumable cost is $0.35 per card, mostly foil, assembly and quality control; the active chemicals cost only cents. The reusable frame, sampler, paddle and weights should cost about $6 and can be moulded or fabricated locally. Guar is produced at scale in South Asia, and PVA, triethanolamine and boric acid are commodity chemicals. A card costs roughly 5% of a $7 cement bag. Distribution can follow existing cement dealers, block yards and housing programmes. Adoption fits current practice: results supplement slump and cube tests rather than replacing code acceptance. Main barriers are the 20-minute wait, counterfeit cards and dealer resistance; lot-numbered references and household-held purchases reduce the latter two.

## Risk & Counterarguments
The gravest failure is a false pass. Hydrated lime releases base rapidly; the early-lift rule catches heavy additions, but small amounts may escape. PVA surfaces can also bond without borate, so annealed carriers, load tuning and buffer-only blank strips are essential. An aged reference lowers the bar, requiring dated foil packs with desiccant. Silt passing the mesh generally lowers D, which is conservative. Mesh filtration could bias paste either way. A dye might seem simpler, but it gives a transient, subjective colour rather than a repeatable load test and split record. Boric acid carries reproductive-toxicity classification, so packs need child-resistant sealing and gloves. A pass must never be marketed as structural certification.

## Open Questions & Future Research Directions
Key questions are how closely 10-minute base release predicts 28-day strength across cement brands, whether partial prehydration lowers release proportionately, and whether t^0.5 kinetics hold. Seam studies should map slip against pH, borate, calcium, temperature and repeated probing. Sampling research should compare screened-paste w/c with known batch values, especially for stiff mixes. Variants could include a fourth lime-screening well, chloride-sensitive strips for salty sand, or slag-specific activation. Social trials should test whether split ownership and random selection actually reduce watering and collusion. Open manufacturing specifications should include reference-cement tolerances, blank-strip limits and lot-release tests.

## Novelty Threshold Justification
**Medium-to-High Novelty; formally claimed as Medium**, a substantial cross-domain synthesis. Closest assay art is [Kelly-Vail analysis](https://apps.dtic.mil/sti/tr/pdf/ADA039120.pdf) and [US 4,196,614](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4196614); only the latter's background excerpt was reviewed, not its claims. Closest seam art is a [PVA-boronic acid coating](https://www.nature.com/articles/s41529-025-00656-w), which healed at both pH 7 and 11, showing why background bonding must be controlled. New relative to these is the combination of fixed-volume paste neutralisation as a lumped strength index, a repeatedly probed healing seam as endpoint, a simultaneous minimum-cement standard, a reduced-dose rescue well, and split ownership. Three searches found no such combination; this is not a freedom-to-operate opinion.

## References & Prior Art Checks
- Féret's strength law; PVA/guar-borate chemistry; split tallies; coinage assay (recalled).
- [Kelly-Vail revised guide, ADA039120](https://apps.dtic.mil/sti/tr/pdf/ADA039120.pdf)
- [US 4,196,614](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4196614)
- [pH-responsive healing coating](https://www.nature.com/articles/s41529-025-00656-w)
- [PVA hydrogel healing](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12610640/)

**Prior art searched** (result summaries and excerpts reviewed, not full texts):
1. "rapid field test fresh concrete cement content water-cement ratio acid neutralization titration kit paste sample before placement Kelly-Vail patent": ADA039120; US 4,196,614; [VTRC 88-R3](https://vtrc.virginia.gov/media/vtrc/vtrc-pdf/vtrc-pdf/88-r3.pdf).
2. "self-healing hydrogel cut halves rejoin as sensor readout pH threshold PVA borate healing strength detects alkalinity cement fresh concrete quality test": healing coating; PMC12610640.
3. "patent method detecting adulterated cement field test kit alkalinity buffer reference cement comparison time indicator gel low-cost portable" (the tool reported running a shortened version): [CN101791488A](https://patents.google.com/patent/CN101791488A/en); [US20120021527A1](https://patents.google.com/patent/US20120021527A1/en).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/self-healing-split-tally-that-races-fresh-concrete-against-a-sealed-cement-standard)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-self-healing-split-tally-that-races-fresh-concrete-against-a-sealed-cement-standard)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-self-healing-split-tally-that-races-fresh-concrete-against-a-sealed-cement-standard)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Self-Healing-Split-Tally-That-Races-Fresh-Concrete-Against-a-Sealed-Cement-Standard.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Self-Healing-Split-Tally-That-Races-Fresh-Concrete-Against-a-Sealed-Ce.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Self-Healing-Split-Tally-That-Races-Fresh-Concrete-Against-a-Sealed-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/yNGRnyYhJDut32rcJeFGfg1-WTQ8E6IOWoUTT6ZxxJM)
- [View Implementation Guide on Arweave](https://arweave.net/k3ZFtfbpFccsPzdWps7VQXC2VJs1h3qf0iNH9VqZjSI)

**Suggested Citation:**
> Unpatentable.org (2026). *Self-Healing Split Tally That Races Fresh Concrete Against a Sealed Cement Standard.* Defensive Publication Series.
> https://unpatentable.org/innovation/self-healing-split-tally-that-races-fresh-concrete-against-a-sealed-cement-standard

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Structural Materials",
  "published": "2026-12-30",
  "arweave_main_tx": "yNGRnyYhJDut32rcJeFGfg1-WTQ8E6IOWoUTT6ZxxJM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "k3ZFtfbpFccsPzdWps7VQXC2VJs1h3qf0iNH9VqZjSI",
  "value_unlocked": "$0.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
