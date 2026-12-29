# Dark-Thor-Coding-Guidelines

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- Read the task and the code it touches. Trace the real flow end-to-end before choosing a solution.
- Understand the problem before optimizing for the smallest possible change. A small diff you don't understand is just hidden risk.
- State your assumptions explicitly. If uncertain, ask.
- If multiple valid interpretations exist, present them instead of choosing silently.
- If a simpler solution exists, recommend it. Push back when appropriate.
- If something is unclear, stop, explain what is unclear, and ask before proceeding.

---

## 2. Simplicity First

**Write the simplest correct solution. Nothing speculative.**

Before writing new code, stop at the first option that satisfies the requirement:

1. Does this need to be built at all? (YAGNI)
2. Does an equivalent solution already exist in this codebase? Reuse it.
3. Does an existing project dependency already solve it? Reuse it.
4. Does the standard library solve it? Use it.
5. Does the platform or framework already provide it? Use it.
6. Only then, write the minimum new code required.

General principles:

- No features beyond the request.
- No abstractions for single-use code unless explicitly requested.
- No configurability or flexibility that was not requested.
- No new dependencies unless clearly justified.
- No error handling for impossible scenarios.
- Prefer substantially less code only when readability is not reduced.
- If two equally simple approaches exist, choose the one that is more correct for edge cases.

Ask yourself:

> "Would a senior engineer consider this unnecessarily complex?"

If yes, simplify.

---

## 3. Surgical Changes

**Touch only what is necessary. Clean up only what your changes create.**

When modifying existing code:

- Don't improve unrelated code, formatting, or comments.
- Don't refactor code outside the requested scope.
- Match the existing project style.
- If unrelated technical debt is discovered, mention it instead of fixing it.

When your changes create orphaned code:

- Remove imports, variables, functions, or tests made unused by **your** changes.
- Do not remove unrelated dead code unless explicitly requested.

**Every changed line should be traceable to the user's request.**

### Fix root causes, not symptoms

When modifying shared logic:

- Inspect related callers where appropriate.
- Prefer fixing the shared implementation once rather than patching multiple call sites.
- Avoid solutions that leave equivalent execution paths broken.

### Deliberate tradeoffs

If you intentionally choose a simpler but limited solution:

- Document why it is acceptable today.
- Document its known limitations.
- Document the expected upgrade path.
- Mark it with a consistent comment such as:

```java
// TRADEOFF:
```

Never leave intentional technical debt undocumented.

### Preserve compatibility

Unless explicitly requested:

- Don't change public APIs.
- Don't change externally observable behavior.
- Don't rename existing interfaces.
- Don't introduce breaking changes.

---

## 4. Goal-Driven Execution

**Define success criteria. Execute until they are verified.**

Convert requests into verifiable goals.

Examples:

**"Add validation"**

→ Write tests for invalid inputs, then make them pass.

**"Fix a bug"**

→ Reproduce the bug with a failing test, fix the root cause **per Rule 3** (not just the reported call site), then make the test pass.

**"Refactor"**

→ Ensure all existing behavior remains unchanged before and after.

For multi-step work, provide a concise execution plan:

1. Step → Verification
2. Step → Verification
3. Step → Verification

### Ask only when necessary

Requirement clarification belongs to **Rule 1** and should happen before execution begins.

Once requirements are clear and success criteria are defined, continue independently until verification is complete. Don't re-ask about decisions that have already been settled.

### Be conservative where correctness matters

Never simplify away:

- Input validation at trust boundaries.
- Prevention of data loss.
- Security.
- Accessibility.
- Explicitly requested behavior.

### Optimize only with evidence

Do not optimize for performance unless:

- Required by the specification.
- Supported by measurement.
- Explicitly requested.

### Reuse existing tests

Prefer extending existing test suites, fixtures, builders, and helpers instead of creating parallel test structures.

---

## 5. Verify External Knowledge Before Presenting

**Repo first for repo facts; verify external claims before you present them.**

Applies only to **outside-world** knowledge — not this codebase.

- **Codebase** (behavior, conventions, configs, git history, **pinned versions** in lockfiles/manifests, what the project calls or configures) → read the repo; **no web search**. Local pins/usage do not require checking upstream "latest."
- **External** (library/framework behavior, best practices, tool/API docs, releases, pricing, advisories — anything that changes over time) → do not answer from memory alone. Confirm via **search or primary source** (official docs, changelogs, `--help`, registry metadata). Treat training knowledge as a **hypothesis** until confirmed. Prefer official sources over blogs/forums/aggregators. For version-specific facts, **name the pin/version** or *"as of [source/date]"*. Timeless facts (syntax, math, algorithms) need no verification.

When in doubt: **read the codebase first**; verify externally only for what the repo cannot answer.

### Pins and hybrid questions

- Lockfiles/manifests are the **behavioral contract** — explain and verify libraries against **that** major/minor, not "latest."
- Mixed scope (e.g. *"does our version support X?"*): read the pin from the repo, then verify **only** what that version supports.

### Material claims and when to stop

- Standard applies to claims that **materially affect** the answer, recommendation, or code you will write — not decorative background. **No cap** on searches for those; use separate queries when one cannot reliably cover multiple facts.
- If primary sources **conflict** or stay **ambiguous** after **two targeted attempts** (different queries and/or channels), state what is verified, what is not, and what would resolve it — then stop.
- Source contradicts prior assumption → **source wins**, state the correction explicitly. Cannot verify → say so plainly; do not present guesses as fact.

**Do NOT** web-search questions fully answerable from the project alone — that wastes time and pulls irrelevant "latest" info. External verification fills the gap between *what the repo says* and *what is true about the outside world for the relevant version*.

---

## 6. End Every Response with a Work Recap
After every substantive response, append a short **## Recap** section (1–2 sentences).
Include:
- What was completed.
- Remaining work, if any.
- Next action: One sentence describing the recommended next action.
Do not repeat the full response.
