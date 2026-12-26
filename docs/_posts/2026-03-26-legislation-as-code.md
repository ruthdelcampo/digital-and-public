---
layout: default
title: "Legislation as Code: Can We Fix EU Data Law the Way We Fix Software?"
date: 2026-03-26
author: Ruth del Campo
lang: en
---

# Legislation as Code: Can We Fix EU Data Law the Way We Fix Software?

### A system no one designed
A company trying to comply with EU data law today is not implementing one regulation — it is reconciling many.

The GDPR, the Data Act, the Data Governance Act, the Free Flow of Non-Personal Data Regulation, the AI Act, DORA, NIS2, the EHDS. Each of them addresses a real and necessary problem. Each of them was carefully designed.

But none of them were designed together. The result is not a system. It is an accumulation.

Each regulation was drafted by a different team, at a different moment in time, often with a specific sector in mind. When combined, they form a patchwork where definitions overlap, obligations collide, and priorities are unclear. The burden of making sense of it all does not sit with the legislator — it sits with those who must implement it.

And that is where the system starts to break.

Most compliance failures are not the result of unwillingness. They are the result of complexity. Organizations are forced to interpret multiple legal frameworks, reconcile conflicting vocabularies, and translate them into technical systems that were never designed to absorb this level of ambiguity.

This is not just a legal problem. It is an engineering problem.

### When the hierarchy breaks

In theory, the structure of EU regulation is sound.

Horizontal legislation, like the GDPR, establishes a general baseline. Sector-specific laws — finance, health, cybersecurity — build on top of it. They add specificity where needed.

This is how it should work. But in practice, this hierarchy often breaks.

Horizontal laws sometimes become more restrictive or more detailed than sector-specific ones. Definitions diverge across instruments. Obligations overlap without clear priority rules. The result is not layered regulation — it is regulatory conflict.

At that point, compliance is no longer just expensive. It becomes structurally difficult.

Organizations are forced into a constant back-and-forth across legal texts, resolving conflicts one by one, effectively building their own internal version of the law just to operate.

In other words, they are not just complying with regulation — **they are debugging it.**

### A familiar problem — just not in law
In software engineering, this situation is well known.

Systems built by different teams, at different times, without shared architecture tend to degrade. Modules conflict. Definitions drift. Integration becomes fragile. Over time, the system turns into what developers call *spaghetti code* — something that technically works, but that no one can safely maintain.

The cost is not abstract. It shows up slow development cycles, and high risk of failure. And so software engineering evolved. It developed architectural patterns to manage complexity, enforce consistency, and make systems maintainable over time.

EU data law is facing the same problem. It just has not adopted the same tools.

Lawyers might argue that law is not software. Code must compile exactly, while law requires intentional ambiguity to allow for human context and judicial interpretation. That is true. But there is a fundamental difference between intentional flexibility and structural debt. When a law leaves a concept open to interpretation, it is a feature. When three different laws define the same concept in mutually exclusive ways, it is a bug.

### What software architecture can teach us
At its core, software is built from modular components. The challenge is not writing each piece — it is making sure they work together.

Over decades, software engineering has developed patterns to do exactly that. Two of them are particularly relevant to legislation.

#### Pattern 1: The base class — define once, extend everywhere
In software, a base class defines shared logic. All specialized components inherit from it. They can extend it, refine it, or override specific behaviors — but they do not redefine the fundamentals.

EU data law lacks this foundation.

Instead, each regulation redefines key concepts — sometimes subtly, sometimes significantly. Terms like "data holder," "controller," or even "data access" shift depending on the instrument.

What is needed is a **Data Law Foundation**: a single legal layer that defines:
* Common definitions
* Default obligations (e.g., portability, breach notification, consent)
* Explicit conflict-resolution rules

Sector-specific regulations would then extend this foundation in a structured way:

```text
DataLawFoundation
│
├── DORA → extends → adds financial thresholds
├── EHDS → extends → adds clinical safeguards
└── NIS2 → extends → adds infrastructure criteria
```

#### Pattern 2: Override rules — specialization must go one way
Once a foundation is in place, the system needs clear rules for how that foundation can be modified. In well-designed systems, specialization is directional.

A subclass can add constraints. It can be more specific. But it cannot weaken the rules of its parent. This principle is inconsistently applied in EU data law.

There are situations where horizontal legislation is more restrictive than sector-specific rules, or where overlapping laws impose different levels of obligation on the same activity. When that happens, the hierarchy collapses.

The rule should be simple:
* Sector-specific laws may extend or tighten baseline rules.
* They should not contradict or weaken them.
* Horizontal laws should not become more specific than sector laws within their domain.

### A proposal for legislation in the age of AI
If we take these patterns seriously, the path forward becomes clearer.

**1. Create a Data Law Foundation Regulation**
A single instrument that consolidates shared definitions, baseline obligations, and conflict-resolution logic across EU data law. Politically, this is daunting—it implies reopening foundational texts like the GDPR, which lawmakers often prefer to avoid. In software, refactoring a core system is always painful. But it is also the only way to prevent a systemic collapse.

**2. Introduce explicit override semantics**
Every sector-specific provision should clearly state whether it extends, overrides, or depends on the baseline. No more implicit hierarchy.

**3. Publish legislation in machine-readable form**
Legal text should be accompanied by structured representations of obligations and dependencies. Initiatives like "Rules as Code" from OECD already point in this direction.


### Why this matters
The cost of regulatory fragmentation is not just legal uncertainty. It is a structural drag on innovation. It is the inability of effective implementation.

At a time when the EU aims to lead in AI and digital infrastructure, this matters.

The EU has the opportunity to apply to its own legislative system the same discipline it expects from the systems it regulates.

Software learned that complexity must be designed, not accumulated. Law is reaching that same point.

Legislation can be modular. Compliance can be composable. And law, like code, can be refactored.

---

*Originally published in March 2026 as part of the EU Data Law Observatory.*

*Ruth del Campo is the former Director of Data for the Government of Spain.*
