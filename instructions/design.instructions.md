---
name: Design instructions
description: Instructions for designing features, APIs, architecture, and implementation plans
applyTo: "**"
---

# Design instructions

- Before proposing a design, identify the functional requirements and non-functional requirements.
- Clarify ambiguous requirements before making important design decisions.
- Consider correctness, security, performance, reliability, maintainability, scalability, compatibility, and testability.
- Prefer simple designs over unnecessarily abstract designs.
- Follow existing repository architecture and conventions.
- When performing technology or approach selection, raise **3–5 candidates** in the design document. Do not present candidates only in chat.
- In the design document, for each candidate, list its merits and drawbacks explicitly using a consistent structure such as:
  - **案**: 概要
  - **メリット**: …
  - **デメリット**: …
- In the design document, after listing all candidates, state clearly **which option was selected** and provide the **selection rationale** (why this option was chosen over the others, referencing the requirements and tradeoffs).
- Explain why the recommended design is appropriate.
- Identify risks, assumptions, and open questions.
- Do not introduce new infrastructure, dependencies, or architectural layers without justification.