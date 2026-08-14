---
id: code-reviews-and-engineering-best-practices
title: Code Reviews and Engineering Best Practices
owner: Engineering Leadership
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Engineers
  - Tech Leads
  - Engineering Managers
  - QA Engineers
  - Platform Engineers
tags:
  - engineering
  - code-review
  - best-practices
  - quality
  - delivery
---

# Code Reviews and Engineering Best Practices

## 1. Purpose

This document defines the standards, process, and best practices for code reviews and engineering quality.

Its goal is to help teams:

- Improve software quality
- Share knowledge across the team
- Reduce production defects
- Maintain consistent engineering standards
- Improve maintainability and readability
- Create a healthy feedback culture
- Reduce risk during continuous delivery

---

## 2. Scope

This guide applies to:

- Application code
- Infrastructure-as-code
- Database migrations
- Configuration changes
- API changes
- Test code
- Documentation
- CI/CD pipeline changes
- Dependency upgrades
- Feature flags
- Observability changes

---

## 3. Core Principles

### 3.1 Review the code, not the person

Feedback should be about the change, not the author.

Use:

- “This function may be easier to read if…”
- “Can we consider handling the null case here?”
- “This could introduce a performance issue because…”

Avoid:

- “You wrote this wrong.”
- “This is bad code.”
- “Why would anyone do this?”

### 3.2 Optimize for learning and quality

Code reviews are not only quality gates. They are also a mechanism for:

- Knowledge sharing
- Mentoring
- Alignment on architecture
- Consistency across the codebase
- Collective code ownership

### 3.3 Keep changes small

Small pull requests are easier to review, safer to merge, and faster to deliver.

Recommended size:

- Ideal: less than 200 changed lines
- Acceptable: less than 400 changed lines
- Avoid: more than 600 changed lines unless justified

Large changes should be split into:

- Refactoring-only changes
- Behavior changes
- Test additions
- Documentation updates
- Migration steps
- Feature flag enablement steps

### 3.4 Automate what can be automated

Automated checks should catch mechanical issues so humans can focus on design and correctness.

Automate:

- Formatting
- Linting
- Unit tests
- Integration tests
- Static analysis
- Security scanning
- Dependency vulnerability scanning
- Build validation
- API contract validation
- Migration checks

### 3.5 Prefer clear feedback

Review comments should be explicit, actionable, and categorized.

Examples:

- `[blocking]` Must be fixed before merge.
- `[non-blocking]` Suggestion that can be addressed later.
- `[question]` Request for clarification.
- `[nit]` Minor style or readability comment.
- `[praise]` Positive feedback.
- `[follow-up]` Work to be done in another ticket.

---

## 4. Code Review Process

### 4.1 Author Responsibilities

Before requesting review, the author should:

- Verify the change solves the intended problem
- Run local tests
- Check linting and formatting
- Add or update tests
- Add or update documentation
- Keep the pull request small
- Provide a clear description
- Include screenshots or evidence when relevant
- Identify risks and rollback steps
- Link the related ticket or issue
- Call out areas that need special attention

### 4.2 Reviewer Responsibilities

Reviewers should:

- Review the code within the agreed SLA
- Understand the intent of the change
- Check correctness, readability, tests, and risks
- Ask clarifying questions
- Provide constructive feedback
- Distinguish blocking from non-blocking feedback
- Approve only when the change is safe to merge
- Escalate architectural or cross-team concerns when needed

### 4.3 Maintainer or Tech Lead Responsibilities

Maintainers or tech leads should:

- Ensure the process is followed
- Resolve review disagreements when needed
- Monitor review quality and cycle time
- Identify repeated issues that need training or tooling
- Keep the review process healthy and efficient

---

## 5. Review SLA

| Review Priority | Expected First Response | Target Completion |
|---|---:|---:|
| Critical production fix | 1 hour | Same day |
| High priority | 4 business hours | 1 business day |
| Normal priority | 1 business day | 2 business days |
| Low priority | 2 business days | 5 business days |

If a pull request is blocked for more than the target completion time, the author should notify the team or request another reviewer.

---

## 6. Pull Request Standards

### 6.1 Pull Request Title

Use a clear and descriptive title.

Recommended format:

```text
[TICKET-ID] Short summary of the change
[PAY-123] Add idempotency key to payment creation API
[SEC-456] Remove secret from application logs
[INFRA-789] Add timeout and retry policy to order service client
```
