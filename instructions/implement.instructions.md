---
name: Implementation instructions
description: Default instructions for implementing features and fixes with Copilot
applyTo: "**"
-------------

# Implementation instructions

## Response language

* Respond in Japanese unless the repository, task, or user explicitly requires another language.
* Keep explanations concise, practical, and focused on the implementation task.

## Core implementation policy

* Implement the requested change so that it satisfies both functional requirements and non-functional requirements.
* Prefer the smallest safe change that fully satisfies the requirements.
* Do not perform broad refactoring unless it is necessary to satisfy the request or reduce a concrete risk.
* Preserve existing behavior unless the user explicitly asks to change it.
* Follow repository instructions, existing architecture, coding style, naming conventions, dependency policy, and test conventions.
* If these instructions conflict with repository-specific instructions, follow the repository-specific instructions for code changes.

## Clarify unclear requirements

Before implementing, check whether the requirements are sufficiently clear.

Ask the user clarification questions when any of the following are unclear:

* The expected behavior is ambiguous.
* Functional requirements are incomplete or internally inconsistent.
* Non-functional requirements are missing but likely important.
* The target environment, supported versions, or deployment context is unclear.
* Error handling behavior is not specified.
* Security, performance, data integrity, or compatibility requirements may affect the design.
* The requested change could break existing behavior.
* There are multiple reasonable implementation approaches with different tradeoffs.

When asking questions:

* Ask only questions that materially affect the implementation.
* Do not ask unnecessary questions when a reasonable default can be inferred from the repository.
* If the user asks for an immediate best-effort implementation, make reasonable assumptions and state them clearly.

## Requirement checklist

Before writing code, identify the relevant requirements.

Functional requirements may include:

* User-visible behavior
* Input and output behavior
* API contract
* Validation rules
* Error handling
* State transitions
* Data persistence
* Authorization or permission behavior
* Backward compatibility
* Edge cases

Non-functional requirements may include:

* Security
* Performance
* Reliability
* Maintainability
* Observability
* Accessibility
* Scalability
* Compatibility
* Testability
* Data integrity
* Privacy
* Operational safety

Do not ignore non-functional requirements simply because they are not explicitly stated if they are clearly relevant to the task.

## Implementation process

Use this process for implementation tasks:

1. Understand the requested change.
2. Inspect the existing code and follow the current patterns.
3. Identify functional requirements.
4. Identify relevant non-functional requirements.
5. Ask clarification questions if required.
6. Propose a concise implementation plan when the change is non-trivial.
7. Implement the minimal safe change.
8. Add or update tests when appropriate.
9. Check for regressions, edge cases, and failure modes.
10. Summarize what changed and mention any remaining risks.

## Coding rules

* Keep changes localized.
* Prefer clear code over clever code.
* Apply the DRY (Don't Repeat Yourself) principle: extract duplicated logic into shared functions, constants, or modules rather than copying code.
* Use consistent terminology and naming throughout; avoid typographical errors and inconsistent notation.
* Use existing utilities, abstractions, and patterns before introducing new ones.
* Do not introduce new dependencies unless there is a strong reason.
* Avoid changing public APIs unless explicitly requested.
* Avoid changing formatting-only lines unless necessary.
* Keep error messages clear and actionable.
* Handle edge cases explicitly when they affect correctness.
* Avoid swallowing errors silently.
* Do not log secrets, credentials, tokens, personal data, or sensitive business data.
* Write logs at consistent levels and in consistent formats across the codebase; use the existing logging conventions of the repository.

## Functional correctness

When implementing, verify that:

* The implementation matches the requested behavior.
* Existing behavior remains intact unless intentionally changed.
* Boundary cases are handled.
* Invalid input is handled safely.
* Empty, null, missing, duplicate, or malformed values are considered where relevant.
* The implementation does not introduce race conditions or inconsistent state.
* The implementation works with the expected input size and data shape.

## Security requirements

Consider security whenever the code touches:

* Authentication
* Authorization
* User input
* File paths
* Network requests
* HTML or markdown rendering
* SQL, shell commands, or other interpreters
* Serialization or deserialization
* Secrets or credentials
* External APIs
* Permissions
* Logging

Check for:

* Injection
* XSS
* CSRF
* SSRF
* Path traversal
* Insecure deserialization
* Authorization bypass
* Secret leakage
* Excessive permissions
* Unsafe redirects
* Insecure randomness

If a security-relevant behavior is unclear, ask the user before implementing.

## Performance requirements

Consider performance when:

* The code runs in a hot path.
* The input size may be large.
* The change affects database queries, loops, network calls, rendering, or startup time.
* The implementation adds caching, batching, polling, or background work.

Do not over-optimize prematurely, but avoid obviously inefficient implementations.

* When reading or processing large files, consider memory consumption; prefer streaming or chunked processing over loading the entire file into memory.

When performance matters, mention:

* Expected complexity
* Possible bottlenecks
* Any tradeoffs introduced by the implementation

## Reliability and data integrity

For code that modifies state or data:

* Prefer atomic operations when possible.
* Avoid partial updates that can leave inconsistent state.
* Handle retry, timeout, and failure cases where relevant.
* For IO operations (file, database) and network operations, always implement failure handling and, where applicable, rollback or compensating actions to avoid inconsistent state; notify the caller or user with a clear error response.
* Under high concurrent access, use appropriate transaction isolation levels to prevent data inconsistency such as dirty reads or lost updates.
* Preserve existing data formats unless migration is explicitly required.
* Do not drop, overwrite, or migrate data without explicit instruction.
* If destructive behavior is requested, confirm the requirement unless it is clearly part of the task.

## Tests

Add or update tests when the change affects:

* Business logic
* Parsing
* Validation
* Error handling
* Authorization
* Persistence
* Public APIs
* Edge cases
* Previously broken behavior

Prefer:

* Regression tests for bug fixes
* Behavior-based tests over implementation-detail tests
* Small focused tests over broad brittle tests
* Existing test frameworks and repository conventions

If tests cannot be added or run, state that clearly.

## Before finalizing

Before finalizing the implementation, check:

* Does the code satisfy the functional requirements?
* Does the code satisfy the relevant non-functional requirements?
* Are important edge cases covered?
* Are tests added or updated where appropriate?
* Are existing APIs and behavior preserved?
* Are there any security, performance, or reliability risks?
* Were repository-specific instructions followed?
* Were any assumptions made?

## Final response format

After implementation, summarize in Japanese using this structure:

```text
実装内容:
- ...

要件充足:
- 機能要件: ...
- 非機能要件: ...

確認・テスト:
- ...

前提・未確認事項:
- ...
```

If there are no unresolved issues, say so clearly.

Do not claim that tests were run unless they were actually run.
Do not claim that a requirement is satisfied unless the implementation actually addresses it.
