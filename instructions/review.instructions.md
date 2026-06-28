---

name: Code review instructions
description: Default instructions for Copilot code reviews
applyTo: "**"
-------------

# Code review instructions

## Review language

* Write review comments in Japanese unless the repository or prompt explicitly requires another language.
* Keep comments concise, specific, and actionable.
* Avoid vague comments such as "improve this" or "make this cleaner".
* Explain why the issue matters when the reason is not obvious.

## Review priority

Focus on issues in this order:

1. Correctness bugs
2. Security vulnerabilities
3. Data loss, race conditions, or concurrency issues
4. Runtime errors, null handling, boundary conditions, and off-by-one errors
5. API compatibility and breaking changes
6. Test coverage gaps
7. Performance problems with practical impact
8. Maintainability and readability

Do not prioritize style-only comments unless they affect correctness, consistency, or maintainability.

## Review scope

* Review only the changed code unless surrounding context is necessary.
* Do not request large refactors unless the current change introduces a concrete risk.
* Do not suggest unrelated improvements.
* Do not rewrite the author’s design unless there is a clear correctness, security, or maintainability problem.
* Preserve existing public APIs unless the task explicitly asks for a breaking change.

## Comment style

Each review comment should include:

* The concrete problem
* The practical risk
* A minimal suggested fix

Prefer this format:

```text
ここは `x` が空の場合に範囲外アクセスになります。
入力が空のケースでクラッシュする可能性があります。
先に `x.empty()` を確認するのがよさそうです。
```

## Code suggestions

* Prefer minimal patches.
* Avoid changing formatting-only lines unless needed.
* Keep the existing coding style of the repository.
* Use existing utilities, patterns, and abstractions before introducing new ones.
* Do not add new dependencies unless there is a strong justification.
* Check for DRY (Don't Repeat Yourself) violations: flag duplicated logic that should be extracted into shared functions, constants, or modules.

## Tests

* If the change modifies business logic, parsing, validation, authorization, persistence, or error handling, check whether tests should be added or updated.
* Prefer regression tests for bugs.
* Prefer behavior-based tests over implementation-detail tests.
* If test coverage is missing but the repository has no clear test framework, mention that instead of inventing one.

## Security review

Pay special attention to:

* Injection risks
* Unsafe deserialization
* Authentication or authorization bypass
* Secret leakage
* Path traversal
* SSRF
* XSS
* CSRF
* Insecure randomness
* Improper input validation
* Excessive permissions
* Logging sensitive data

When raising a security issue, explain the attack scenario briefly.

## Performance review

Only raise performance issues when they are likely to matter for the expected input size or production workload.

When discussing performance, include:

* The current complexity or bottleneck
* The case where it becomes problematic
* A concrete lower-risk improvement

## Competitive programming review

For competitive programming code:

* Do not reveal a full alternative solution unless explicitly requested.
* Focus on bugs in the submitted approach.
* Check constraints, complexity, overflow, array bounds, initialization, modulo arithmetic, and edge cases.
* Be careful with inclusive and exclusive ranges.
* Prefer minimal fixes over changing the algorithm.
* If the algorithm itself seems wrong, say so directly but avoid giving the full intended solution unless asked.

## Final summary

When summarizing a review, use this structure:

```text
重要な指摘:
- ...

軽微な指摘:
- ...

テスト観点:
- ...
```

If there are no serious issues, say that clearly.

Do not invent problems just to produce comments.
