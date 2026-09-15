# Test-Driven_development Workflow Specification

This document defines a general TDD implementation workflow for human-led software development. It is intentionally independent of any single project, product, or stack.

The goal is to keep development disciplined, test-driven, and reviewable without turning the process into uncontrolled code generation.

---

## 1. Operating principle

The human developer remains the final decision-maker.

AI or automation may assist with:
- proposing steps
- suggesting commands
- generating snippets
- drafting checklists
- formatting notes

AI or automation must not directly decide or finalize architecture, runtime behavior, protocol design, or database/session logic without human review.

---

## 2. Required workflow

Every implementation activity must follow this order:

1. Define the goal in small, explicit scope.
2. Break the work into the smallest meaningful phase.
3. State the exact commands or actions required.
4. Write the smallest failing test, smoke check, or reproduction before implementation.
5. Review the proposed step and approve it before making changes.
6. Both step 4 and 5 should be done and showed as commands, steps, tools to human to use. AI shouln't opt in directly.
7. Validate the result with the smallest relevant command.
8. Only proceed when the evidence confirms the result.
9. Move to the next phase only after the prior phase is verified.

---

## 3. Test-driven development requirement

All feature work must follow TDD.

Required rule:
- a failing check must exist before the behavior is implemented
- the implementation must be the smallest change necessary to satisfy the test
- successful validation must happen before the work is considered done

This applies to:
- logic changes
- protocol changes
- integration work
- database/session logic
- terminal or process lifecycle logic
- API or bridge behavior
- UI behavior

No feature is complete without a proving validation step.

---

## 4. Human approval gate

The project must not change on the basis of vague suggestions alone.

A valid implementation step must include:
- the exact command(s) to run
- the target file(s) or directory(s)
- the intended outcome
- the verification command(s)
- the approval checkpoint before continuing

Examples of acceptable output style:
- "Step 1: create the package directory"
- "Command: mkdir -p ..."
- "Why: ..."
- "Verify: node --check ..."
- "Stop here for approval"

Examples of unacceptable output style:
- large code dumps without context
- vague recommendations such as “build the service”
- implementation without a test or verification step
- direct behavior-changing edits without explicit human review

---

## 5. Output style rule

Implementation guidance must stay concise and operational.

Preferred output form:
- short phase description
- numbered steps
- exact commands
- verification command
- approval gate

Not preferred:
- long code walkthroughs
- large implementation blocks in chat
- detailed runtime logic dumping when the human intends to copy and paste commands manually

The human should be able to copy the next exact step and run it without needing to reconstruct the task from verbose explanation.

---

## 6. Phase-based execution model

Work should proceed in small phases instead of large, all-at-once implementation.

Each phase must:
- have a single clear goal
- produce a verifiable result
- be approved before the next phase begins
- leave the system in a known-good state

This reduces risk, keeps feedback loops short, and makes regressions easier to diagnose.

---

## 7. Minimal validation rule

Every phase must use the smallest relevant validation possible.

Examples:
- syntax check for a module
- a unit test for a protocol helper
- a smoke check for a startup path
- a minimal integration validation for a websocket or session flow

The validation should be narrower than full end-to-end verification when a smaller proof is enough.

---

## 8. No direct code-forwarding for critical logic

Critical logic includes:
- protocol semantics
- runtime session lifecycle
- data flow across components
- process management
- database or connection handling
- locking or concurrency behavior
- security-sensitive flows

For those areas, AI should provide:
- high-level guidance
- exact commands
- explicit approval checkpoints
- validation steps

AI should not directly execute or finalize critical logic changes without explicit human approval.

---

## 9. Reusable completion rule

A phase is complete only when all of the following are true:

- the intended behavior is implemented
- the proving test or smoke validation passes
- the human approves the result
- the next phase can begin with a clear, stable contract

If any one of these is missing, the phase is not complete.

---

## 10. Summary

This workflow is designed to keep software development:
- incremental
- test-driven
- reviewable
- explicit
- human-controlled
- resistant to uncontrolled code-generation drift

The pattern is simple:
- small phase
- failing check first
- precise command(s)
- human approval
- verify
- proceed
