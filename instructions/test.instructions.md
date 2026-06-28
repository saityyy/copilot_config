---
name: Test instructions
description: Instructions for writing and updating tests
applyTo: "**/*.{test,spec}.*"
---

# Test instructions

- Prefer behavior-based tests over implementation-detail tests.
- Add regression tests for bug fixes.
- Cover normal cases, boundary cases, error cases, and permission cases.
- Use existing test utilities and conventions.
- Do not weaken or delete tests just to make the suite pass.