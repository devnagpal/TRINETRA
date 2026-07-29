# CONTRIBUTING.md

# Contributing to TRINETRA

First of all, thank you for contributing to **TRINETRA**.

This project is more than a software application—it is a Human-Centered Operational Intelligence platform designed to improve the safety, accessibility, efficiency, and management of large-scale pilgrimage ecosystems.

Every contribution should strengthen the platform while preserving the architectural vision established throughout the project.

---

# Before You Contribute

Every contributor **must** read the following documents in order:

1. `README.md`
2. `MASTER_CONTEXT.md`
3. `TEAM_IMPLEMENTATION_GUIDE.md`
4. `MODULE_OWNERSHIP.md`
5. `CONTRIBUTING.md`

Implementation shall only begin after these documents have been understood.

---

# Project Philosophy

TRINETRA follows a strict architecture-first development approach.

The implementation process is governed by the following hierarchy:

```
MASTER_CONTEXT.md
        ↓
TEAM_IMPLEMENTATION_GUIDE.md
        ↓
CONTRIBUTING.md
        ↓
Implementation
```

Implementation shall never redefine architecture.

Architecture shall guide implementation.

---

# The Single Source of Truth

`MASTER_CONTEXT.md` is the authoritative specification for the entire project.

It defines:

- Constitutional Principles
- Product Vision
- Domain Model
- Cognitive Manifesto
- System Architecture
- Software Architecture
- Data & Intelligence Architecture
- Engineering Standards
- Implementation Roadmap

If any implementation, documentation, AI recommendation, or engineering decision conflicts with `MASTER_CONTEXT.md`, the specification always takes precedence.

---

# Before Writing Code

Before implementing any feature, ensure that you understand:

- Your assigned module.
- Its responsibilities.
- Its boundaries.
- Its public interfaces.
- How it integrates with the rest of the platform.

Never begin implementation based solely on assumptions.

---

# Respect Module Ownership

Each contributor is responsible for one primary module.

Examples include:

- Backend
- Frontend
- Mobile
- AI
- IoT
- Digital Twin

Contributors shall:

- Implement responsibilities within their assigned module.
- Avoid duplicating functionality owned by another module.
- Communicate through documented interfaces.
- Minimize unnecessary dependencies.

Ownership of a module does **not** imply ownership of the architecture.

---

# Architecture Shall Not Be Redesigned

Contributors are encouraged to improve implementation—not redesign the platform.

Do **not** independently:

- Replace the architectural style.
- Introduce conflicting design patterns.
- Change module responsibilities.
- Bypass documented workflows.
- Create parallel operational models.

If architectural improvements are identified:

1. Document the proposal.
2. Explain its motivation.
3. Discuss it with the team.
4. Update `MASTER_CONTEXT.md` after approval.
5. Implement the approved change.

---

# Working with AI Assistants

AI coding assistants are encouraged.

Before requesting code generation, instruct the AI to:

- Read `MASTER_CONTEXT.md`.
- Read `TEAM_IMPLEMENTATION_GUIDE.md`.
- Read `MODULE_OWNERSHIP.md`
- Treat both documents as mandatory specifications.
- Preserve all architectural principles.

AI may recommend improvements.

AI shall **not** independently redesign the project architecture.

---

# Preserve the Digital Twin

The Digital Twin is the shared operational representation of the platform.

Accordingly:

- Do not create competing operational models.
- Do not duplicate authoritative operational state.
- Synchronize through documented interfaces.
- Respect ownership of operational information.

The Digital Twin remains the shared source of operational understanding.

---

# Preserve the Cognitive Lifecycle

All intelligence-driven workflows shall preserve the documented cognitive sequence.

```
Observation
      ↓
Context
      ↓
Understanding
      ↓
Prediction
      ↓
Simulation
      ↓
Recommendation
      ↓
Human Decision
      ↓
Execution
      ↓
Learning
```

No implementation shall bypass this lifecycle.

---

# Human-Centered Operational Intelligence

Every contribution shall preserve the project's central philosophy.

Artificial Intelligence:

- Observes.
- Understands.
- Predicts.
- Simulates.
- Recommends.

Human stakeholders:

- Evaluate.
- Authorize.
- Coordinate.
- Execute.
- Remain accountable.

AI augments operational decision-making.

It does not replace human authority.

---

# Offline-First Development

Every implementation shall support Offline-First operation wherever operationally required.

Contributors should always consider:

- Local operation.
- Temporary connectivity loss.
- Deferred synchronization.
- Operational continuity.

Offline capability is a constitutional architectural requirement.

---

# Accessibility

Accessibility is the responsibility of every contributor.

Every feature should consider users including:

- Families.
- Senior citizens.
- Children.
- Wheelchair users.
- Visually impaired pilgrims.
- Hearing-impaired pilgrims.
- Pregnant pilgrims.
- First-time visitors.
- Local devotees.

Accessibility shall be incorporated during implementation—not treated as a future enhancement.

---

# Security

Every contributor shares responsibility for protecting the platform.

Implementation shall preserve:

- Authentication.
- Authorization.
- Secure communication.
- Input validation.
- Auditability.
- Principle of least privilege.

Security shall be integrated into development from the beginning.

---

# Documentation

Documentation and implementation shall remain synchronized.

Whenever implementation introduces:

- New interfaces,
- New workflows,
- New assumptions,
- New integrations,
- Significant architectural considerations,

the corresponding documentation shall also be updated.

Undocumented architectural divergence is not permitted.

---

# Code Quality

Every contribution should prioritize:

- Readability.
- Simplicity.
- Maintainability.
- Modularity.
- Explainability.
- Consistency.
- Testability.

Write code that future contributors can understand without relying on undocumented knowledge.

---

# Commit Guidelines

Each commit should represent a single logical change.

Prefer clear, descriptive commit messages that explain the purpose of the change rather than simply listing modified files.

Examples:

```
feat: implement queue monitoring service

fix: resolve synchronization conflict handling

docs: update Digital Twin integration workflow

refactor: simplify incident processing module
```

Avoid combining unrelated changes into a single commit.

---

# Pull Request Guidelines

Before opening a Pull Request, verify that:

- The implementation satisfies its intended responsibility.
- Module boundaries remain intact.
- Documentation is updated where required.
- Existing functionality remains unaffected.
- Public interfaces remain stable unless intentionally evolved.
- The implementation has been reviewed and tested.

Clearly describe:

- What was implemented.
- Why it was implemented.
- Any assumptions made.
- Any integration considerations.

---

# Review Criteria

Contributions may be reviewed for:

- Architectural compliance.
- Engineering quality.
- Module responsibility.
- Readability.
- Maintainability.
- Security.
- Accessibility.
- Documentation consistency.
- Integration readiness.

The objective of review is to preserve long-term architectural quality rather than simply approve code.

---

# Reporting Issues

When reporting bugs or proposing improvements, include where applicable:

- A clear description of the problem.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Relevant logs or screenshots.
- Proposed solution (optional).
- Architectural impact (if any).

Clear issue reports improve collaboration and accelerate resolution.

---

# Community Expectations

Every contributor is expected to:

- Respect fellow contributors.
- Welcome constructive feedback.
- Prioritize collaboration over individual preference.
- Discuss significant changes openly.
- Protect the long-term quality of the project.

Engineering decisions should be driven by architectural reasoning and operational objectives rather than personal preference.

---

# Final Commitment

By contributing to TRINETRA, you agree to preserve:

- The Project Constitution.
- Human-Centered Operational Intelligence.
- The Cognitive Manifesto.
- The Digital Twin.
- Offline-First operation.
- Explainable AI.
- Modular Architecture.
- Engineering Standards.
- Long-term maintainability.

Every contribution should move the platform closer to its vision of providing a trustworthy, scalable, and intelligent operational infrastructure for pilgrimage management while maintaining architectural consistency for future evolution.