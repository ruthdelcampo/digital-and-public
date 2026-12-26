---
layout: default
title: "The Data Act as Transversal Law: Conflicts, Overlaps, and the Digital Omnibus Fix"
date: 2026-03-27
author: Ruth del Campo
lang: en
---

# The Data Act as Transversal Law: Conflicts, Overlaps, and the Digital Omnibus Fix

The EU Data Act (Regulation 2023/2854), applicable from 12 September 2025, is the most ambitious horizontal data-sharing law the EU has produced. It creates IoT data access rights, B2B sharing obligations, cloud switching rules, public sector emergency access, and interoperability requirements — all cutting across every sector of the economy.

But the Data Act does not operate in a vacuum. It lands in a regulatory landscape already populated by sector-specific laws that govern data in finance, health, cybersecurity, and the public sector. The result is a web of overlapping obligations, ambiguous hierarchies, and — in some cases — genuine conflicts. The November 2025 Digital Omnibus proposal is the Commission's acknowledgment that this web needs untangling.

This analysis maps the key friction points — and argues that the conflicts are sharpest not where laws contradict each other, but where the horizontal Data Act is *stricter* or *more specific* than the sector-specific law it is supposed to defer to.

---

## 1. The Lex Specialis Problem — and Why It Breaks Down

The Data Act's Article 44 establishes a lex specialis framework: sector-specific EU laws that entered into force before 11 January 2024 remain unaffected, and the Data Act is "without prejudice to" Union law specifying sector-specific data access requirements. In theory, this creates a clean hierarchy — sectoral rules prevail where they exist, and the Data Act fills the gaps.

The lex specialis principle works smoothly in one direction: when the sector-specific law is *stricter* than the general law, it simply prevails. No ambiguity. But the Data Act repeatedly inverts this expectation — it is often the *more demanding* instrument, imposing obligations or restrictions that the sector-specific law never contemplated. And Article 44 does not address this inversion. It protects what sectoral laws *say*, but is silent about what they *don't say*.

This creates the central legal question: when a sector-specific law is silent on a point that the Data Act covers, does the Data Act fill the gap — or does the sector-specific law's silence mean the obligation simply does not exist in that sector?

In normal EU legal interpretation, a horizontal regulation fills gaps left by sectoral rules. But industry lawyers argue the opposite: that a comprehensive sector-specific regime implicitly *occupies the field*, and silence means the legislator chose not to regulate that point.

The conflicts below are organised around this framing: the sharpest friction occurs where the Data Act goes further than sector-specific laws.

---

## 2. Where the Data Act Is Stricter or More Specific Than Sector Laws

### 2.1 Finance: PSD2 and DORA

**PSD2 (open banking) vs. Data Act (IoT data access)**

PSD2's Articles 66-67 created the EU's first mandatory data access regime — open banking. Payment Initiation Service Providers (PISPs) and Account Information Service Providers (AISPs) can access customer account data held by banks, subject to strong customer authentication and explicit consent. The Data Act's Chapter II creates a structurally similar right for connected products. The overlap surfaces when financial products qualify as "connected products" — smart payment terminals, connected POS systems, IoT-enabled ATMs.

The conflicts are sharpest where the Data Act adds rules PSD2 never considered:

- **Gatekeeper exclusion (Data Act is stricter)**: The Data Act bars DMA-designated gatekeepers from receiving user-shared data (Art. 5(3)). PSD2 has *no* equivalent restriction — any licensed PISP/AISP can access payment data regardless of market dominance. A gatekeeper that is also a licensed Payment Initiation Service Provider could legally access payment data under PSD2 but be blocked from receiving the same data through the Data Act's IoT channel. The Data Act imposes a market-power safeguard that PSD2's legislators never contemplated.

- **Unfair contract terms (Data Act covers ground PSD2 doesn't)**: The Data Act's Chapter IV prohibits unfair B2B data-sharing terms — automatically voiding clauses that prevent access to user-generated data, impose unilateral price changes, or unreasonably limit remedies. PSD2 has *no equivalent B2B fairness regime*. A fintech accessing payment IoT data faces protections under the Data Act that simply do not exist under PSD2. Does Chapter IV apply to payment data contracts, or does PSD2's comprehensive regulation of the payment sector implicitly exclude it?

- **Compensation (conflicting regimes)**: PSD2 mandates *free* access for licensed third-party providers — banks cannot charge PISPs or AISPs for API access. The Data Act allows FRAND-based compensation (Art. 8-9), but caps it at direct costs only for SMEs (Art. 9(4)). For data that qualifies under both regimes, a data holder gets contradictory signals: free under PSD2, chargeable under the Data Act. This is not a case of the Data Act being stricter — it is a genuine conflict between two incompatible pricing models.

- **Consent model (Data Act is broader)**: PSD2 requires *explicit, service-specific consent* for AIS access (Art. 67). The Data Act uses a simpler *user request* trigger (Art. 5). For payment-related IoT data, the Data Act's lower threshold could allow access that PSD2's stricter consent model would block.

**DORA vs. Data Act (switching and third-party risk)**

DORA's Chapter V imposes contractual requirements on financial entities' ICT third-party arrangements — including exit strategies and data portability clauses. The Data Act's Chapter VI creates parallel cloud switching obligations. Again, the Data Act goes further on points DORA left open:

- **Switching charges (Data Act is stricter)**: The Data Act eliminates cloud switching charges entirely from January 2027 (Art. 29). DORA requires exit strategies but is *silent* on charges. Can a cloud provider serving financial entities continue charging for switching by arguing that DORA's silence means the Data Act's zero-charge rule doesn't apply to the financial sector?

- **Transition period cap (Data Act is more specific)**: The Data Act caps transitions at 30 days, extendable to 7 months only if technically unfeasible (Art. 25). DORA requires exit plans but prescribes *no maximum duration*. For a bank switching cloud providers, the Data Act imposes a concrete deadline that DORA never set.

- **Oversight mismatch**: DORA designates "critical ICT third-party service providers" subject to direct oversight by European Supervisory Authorities. The Data Act treats all cloud providers equally. A "critical" provider under DORA faces regulatory constraints that may conflict with how it implements Data Act switching — e.g., a regulator might require extended transition periods for financial stability reasons that exceed the Data Act's 7-month maximum.

### 2.2 Health: EHDS and Clinical Trials Regulation

**EHDS vs. Data Act (health data access and portability)**

The EHDS is the most explicit sectoral implementation of Data Act principles, with two pillars — primary use (patient access, portability, MyHealth@EU) and secondary use (data permits, access bodies, secure environments). The overlap is by design. But the Data Act goes further in ways the EHDS does not:

- **Direct user access (Data Act is more permissive)**: The Data Act says users of connected products can access their data *directly* from the data holder, without intermediaries, in machine-readable format (Art. 4). The EHDS routes patient access through *digital health authorities* (Art. 19), with structured formats defined by the European EHR exchange format (Art. 15), via the MyHealth@EU infrastructure (Art. 23). A patient wearing a connected health monitor has two paths: the Data Act's direct pipe to the manufacturer, or the EHDS's governed health ecosystem. The Data Act's path is faster and simpler; the EHDS's path has institutional oversight and format standardisation. Can the patient choose the Data Act route, bypassing EHDS governance?

- **Public emergency access (Data Act covers a gap EHDS left)**: The EHDS built an elaborate secondary use framework for *routine* research and policy access — data permits, de-identification, secure processing environments, institutional oversight. But it did not create an emergency fast-track. The Data Act's Chapter V did — allowing public authorities to access private data during emergencies with fewer safeguards. During a pandemic, can a public health authority bypass the EHDS data permit process entirely by invoking the Data Act's emergency provisions? The Data Act fills a gap the EHDS deliberately left open, but with less privacy protection than the EHDS would normally require.

- **Accessibility by design (Data Act adds a product obligation EHDS doesn't have)**: The Data Act requires connected products to be designed so data is directly accessible by default (Art. 3). The EHDS imposes requirements on EHR *systems* (CE marking, harmonised components) but not on the *connected devices* that generate health data. A smart insulin pump manufacturer must comply with the EHDS for health data governance and the CRA for security — but only the Data Act tells them to build in direct data accessibility at the product level.

- **Interoperability standards (potential divergence)**: Both laws mandate interoperability through different mechanisms — the Data Act through common specifications for data spaces (Art. 33-35), the EHDS through harmonised EHR exchange formats (Art. 15) and CE-marked software (Arts. 25-49). If these standardisation tracks produce incompatible format requirements, medical device manufacturers face dual compliance for the same data.

**Clinical Trials Regulation — limited overlap**

The CTR's data provisions are narrowly focused on trial-specific infrastructure (CTIS portal, Eudravigilance safety reporting). The overlap with the Data Act is minimal and complementary. The main interaction is through the EHDS: clinical trial data may become accessible for secondary use under EHDS data permits, creating a CTR→EHDS→Data Act chain.

### 2.3 Cybersecurity: NIS2 and CRA

**NIS2 vs. Data Act (cumulative burden, not direct conflict)**

NIS2 requires incident reporting within 24 hours (early warning) and 72 hours (full notification). The GDPR requires personal data breach notification within 72 hours. DORA adds its own timelines for financial entities. The Data Act itself does not create incident reporting obligations — the conflict here is not with the Data Act directly but with the *cumulative regulatory stack* that Data Act data holders face. An organisation that is simultaneously a Data Act data holder, GDPR controller, NIS2 essential entity, and DORA-regulated financial entity may need to file four separate notifications for a single breach.

**CRA vs. Data Act (accessibility vs. security)**

This is a genuine tension where the Data Act adds a requirement that pulls in the opposite direction from the CRA:

- **Accessibility by design vs. security by design**: The Data Act requires product data to be "directly accessible" to users by default (Art. 3(1)). The CRA requires manufacturers to implement access control mechanisms and minimise exposure of data interfaces to vulnerabilities (Annex I). A manufacturer must simultaneously maximise data accessibility (Data Act) and minimise attack surface (CRA). Neither law addresses how to reconcile these objectives for the same product. For edge cases — e.g., an API providing real-time IoT sensor data — the boundary is genuinely unclear.

### 2.4 Public Sector: Open Data Directive and DGA

**Open Data Directive vs. Data Act (scope and pricing conflicts)**

- **Smart city IoT**: When a public sector body holds data generated by IoT devices it procured (e.g., smart city sensors), both laws apply. The Open Data Directive requires making public sector data available for *free* re-use (Art. 6). The Data Act allows *FRAND-based compensation* for connected product data (Art. 8-9). Same data, conflicting pricing signals.

- **IoT data access for public bodies**: The Data Act's Chapter V creates public sector access to *private* data during emergencies. The Open Data Directive only covers data *already held* by public bodies. These are complementary rather than conflicting, but the interaction is unaddressed for mixed cases — e.g., a public-private partnership operating IoT infrastructure.

**DGA vs. Data Act (parallel governance frameworks)**

The DGA created mandatory registration for data intermediation services. The Data Act's interoperability requirements for data spaces (Art. 33) create parallel but differently structured obligations for substantially similar activities. Different terminology, different governance, different enforcement — for the same function.

---

## 3. The Digital Omnibus: What It Fixes (and What It Doesn't)

The November 2025 Digital Omnibus proposal (COM(2025) 837) directly addresses several of these conflicts.

### What it fixes

**Legislative consolidation.** The most radical change: the Omnibus proposes to **repeal** the DGA, the Open Data Directive, and the Free Flow of Non-Personal Data Regulation, folding their provisions into the Data Act. The Data Act becomes the single horizontal instrument for EU data governance:
- DGA data intermediation and data altruism → new Chapter VIIa of Data Act (with registration becoming voluntary)
- Open Data Directive public sector re-use → new Chapter VIIc of Data Act
- FFD Regulation data localisation prohibition → new Chapter VIIb of Data Act

This eliminates the DGA/Open Data/Data Act scope ambiguities entirely.

**Incident reporting single-entry point.** The Omnibus creates a unified portal managed by ENISA where organisations report once, and the system routes notifications to all relevant authorities — covering NIS2, GDPR, DORA, eIDAS, and CER incidents. This addresses the "four notifications for one breach" problem.

**Public sector emergency access narrowed.** The Data Act's Chapter V "exceptional need" framework is restricted to **public emergencies only**, removing the broader "other public interest tasks" justification. This reduces the overlap with the EHDS's structured secondary use framework.

**Smart contract requirements repealed.** The Data Act's smart contract provisions (Art. 36) are removed, reducing compliance complexity.

### What it doesn't fix

**PSD2/Data Act interaction.** The Omnibus does not address the consent model conflict between PSD2's explicit consent and the Data Act's user request trigger for financial IoT data.

**EHDS/Data Act boundary.** The Omnibus does not clarify which access mechanism prevails for medical IoT devices — the Data Act's direct access or the EHDS's structured framework.

**CRA/Data Act tension.** The accessibility-vs-security tension for connected products is not addressed.

**DORA switching rules.** The Omnibus adds SME exemptions to the Data Act's cloud switching chapter but does not reconcile DORA's and the Data Act's divergent switching frameworks for financial entities.

### What it introduces that is new and controversial

**Narrowed personal data definition.** The Omnibus proposes a relative, entity-specific definition: data is only "personal" for a given entity if that entity has "means reasonably likely to be used" to identify the individual. The EDPB and EDPS strongly oppose this change, warning it undermines the GDPR's protective scope.

**Voluntary data intermediation.** DGA's mandatory registration for intermediation services becomes voluntary, which critics argue removes the accountability framework that distinguished trusted intermediaries from unregulated data brokers.

**Cloud switching exemptions.** Custom-made services and SMEs get broad exemptions from switching obligations, and providers can impose "proportionate early termination penalties." Critics note this preserves the contractual lock-in that Chapter VI was designed to eliminate.

---

## 4. The Structural Pattern: When the General Law Outgrows the Special

The lex specialis principle assumes a simple hierarchy: general rules set the baseline, special rules add sector-specific detail. The general law defers to the special one. This works when the special law is the *more demanding* instrument — it simply raises the bar within its sector.

The Data Act inverts this assumption. Across finance, health, cybersecurity, and the public sector, the Data Act repeatedly introduces obligations that are *stricter*, *more specific*, or *cover ground that the sector-specific law left entirely open*:

| Type of gap | Examples |
|---|---|
| **Data Act is stricter** | Gatekeeper exclusion (vs. PSD2's openness to all licensed providers), zero switching charges (vs. DORA's silence on charges), direct user access by default (vs. EHDS's structured institutional access) |
| **Data Act covers new ground** | Unfair B2B contract terms (no PSD2/EHDS equivalent), accessibility by design for products (no EHDS/CRA equivalent for health devices), public emergency data access (no EHDS fast-track) |
| **Data Act sets concrete parameters** | 30-day transition cap (vs. DORA's unspecified timeline), FRAND compensation framework (vs. PSD2's binary free/not-free model) |

This creates a question that Article 44 was not designed to answer: does the sector-specific law's *silence* on these points mean the Data Act fills the gap (the "floor" interpretation — the Data Act sets minimum rights that apply everywhere), or does it mean the sector-specific law implicitly *excluded* these obligations (the "occupied field" interpretation — comprehensive sectoral regulation displaces the general law entirely)?

The EU has not yet answered this. The Digital Omnibus consolidates horizontal instruments but does not resolve the horizontal-vertical gap-filling question. A health-tech company processing IoT wearable data still needs to navigate the Data Act, the EHDS, the GDPR, and potentially the CRA and NIS2. The Omnibus reduces the number of horizontal laws from four to one, but the vertical stack — and the silence gaps within it — remains.

This will likely require either CJEU case law or explicit legislative clarification in each sector. Until then, compliance officers face a choice: apply the Data Act's stricter rules as a cautious default (risking over-compliance and competitive disadvantage), or rely on lex specialis to exclude them (risking enforcement action if regulators disagree).

---

## 5. Conflict Matrix

| Data Act Provision | Sector Law | Gap Type | The Data Act Goes Further By... | Omnibus Fix? |
|---|---|---|---|---|
| Art. 5(3) — Gatekeeper exclusion | PSD2 (no equivalent) | DA is stricter | Blocking gatekeepers from receiving IoT payment data; PSD2 allows all licensed providers | No |
| Ch. IV — Unfair B2B terms | PSD2, EHDS (no equivalent) | DA covers new ground | Voiding exploitative data-sharing clauses; neither PSD2 nor EHDS has B2B fairness rules | No |
| Art. 8-9 — FRAND compensation | PSD2 Art. 66-67 (free access) | Genuine conflict | Two incompatible pricing models for the same data | No |
| Art. 4 — Direct user access | EHDS Arts. 3-10, 19 (structured access) | DA is more permissive | Allowing direct data access bypassing EHDS institutional governance | No |
| Ch. V — Emergency access | EHDS Ch. IV (data permits) | DA covers a gap | Enabling fast-track access that bypasses EHDS de-identification and secure environments | Partial (emergency-only) |
| Art. 3 — Accessibility by design | EHDS (no product obligation), CRA Annex I | DA covers new ground / tension | Requiring product-level data accessibility; EHDS doesn't address devices, CRA pulls opposite direction | No |
| Art. 29 — Zero switching charges | DORA Ch. V (silent on charges) | DA is stricter | Eliminating charges; DORA's silence creates ambiguity | No |
| Art. 25 — 30-day transition cap | DORA Ch. V (no max duration) | DA is more specific | Imposing concrete deadline DORA never set | No |
| Ch. VIII — Interoperability | EHDS Arts. 15, 25-49 | Potential divergence | Parallel standardisation tracks that may produce incompatible formats | No |
| Art. 33-35 — Data spaces | DGA (data intermediaries) | Parallel frameworks | Overlapping governance for same function | Yes (DGA merged) |
| N/A (cumulative) | NIS2 + GDPR + DORA | Cumulative burden | Four notifications for one breach | Yes (single-entry point) |

---

## 6. What to Watch

- **EDPB/EDPS pushback** on the narrowed personal data definition — if this survives trilogue, it redraws the boundary between the Data Act and the GDPR for every pseudonymised dataset
- **EHDS implementation** (phased from 2025-2029) — practical conflicts with the Data Act will surface as Member States build health data access bodies
- **Cloud switching charge elimination** (January 2027) — the Omnibus's proposed exemptions and early termination penalties may delay or hollow out this deadline
- **PSD3/PSR proposal** — the Commission's revision of PSD2 into PSD3 and a Payment Services Regulation may clarify the open banking / Data Act boundary
- **Sector-specific data space regulations** — upcoming data spaces for energy, mobility, and agriculture will each create new lex specialis interactions with the Data Act

---

*Originally published in March 2026 as part of the EU Data Law Observatory.*

*Ruth del Campo is the former Director of Data for the Government of Spain.*
