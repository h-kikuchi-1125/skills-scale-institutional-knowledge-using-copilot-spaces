# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas (proposed)

Below are concise additions to cover gaps in operational ownership, release coordination, reliability, security, analytics, and customer-facing workflows. Add each as a short section here and include a 1–3 bullet responsibilities and a short "How they interact" subsection that references existing docs (e.g., Release & Deployment, Risk Management).

### Technical Program Manager (TPM)
Responsibilities:
- Coordinate complex technical initiatives spanning multiple teams.
- Drive cross-team planning, milestone alignment, and dependency resolution.
- Maintain program-level risks and escalation paths.
How they interact:
- Works with PM to translate business priorities into coordinated delivery plans.
- Coordinates with Engineering Managers and Tech Leads on capacity and technical approach.
- Escalates cross-team blockers to Product Lead when needed.

### Tech Lead
Responsibilities:
- Provide technical direction and architecture decisions for a feature or component.
- Own code quality, design reviews, and implementation approaches.
How they interact:
- Partners with Developers to ensure implementation aligns to design and Definition of Done.
- Communicates technical trade-offs to PM/PdM and surfaces risks.
- Works with QA and SRE to ensure testability and operability.

### Site Reliability Engineer (SRE) / Platform Engineer
Responsibilities:
- Ensure service reliability, monitoring, and incident response readiness.
- Define and maintain runbooks, SLIs/SLOs, and operational automation.
How they interact:
- Works with Developers and Tech Leads on observability and deployment automation.
- Participates in release planning to identify operational risks.
- Coordinates with PM for operational readiness before production rollout.

### Release Manager
Responsibilities:
- Coordinate release windows, release notes, and rollback plans.
- Ensure pre-release checks (CI, security scans, smoke tests) are completed.
How they interact:
- Works with Developers, QA, and SRE to confirm readiness.
- Notifies stakeholders and support of release schedules and post-release verifications.

### Security Liaison
Responsibilities:
- Advocate for security considerations in design and delivery.
- Triage security findings and coordinate remediation with teams.
How they interact:
- Works with Developers and Tech Leads on secure design and threat modeling.
- Escalates critical security issues to Product Lead and Security on-call.

### Data Analyst / Analytics Engineer
Responsibilities:
- Define success metrics, create dashboards, and validate data quality.
- Support measurement of feature impact and experimentation analysis.
How they interact:
- Collaborates with PdM on success metrics and instrumentation requirements.
- Provides insights to PM/PdM and stakeholders to guide prioritization.

### Support / Customer Success Lead
Responsibilities:
- Serve as voice of customer, gather feedback and surface production issues.
- Coordinate customer communications for incidents and releases.
How they interact:
- Works with PM and Release Manager on user communications and known issues.
- Provides prioritized customer-impact inputs to the backlog.

### QA Lead (if separate from QA/Testers)
Responsibilities:
- Define test strategy, coordinate regression and acceptance testing.
- Maintain QA automation priorities and test coverage metrics.
How they interact:
- Works with Developers and Tech Leads to ensure acceptance criteria are testable.
- Reports readiness to PM and Release Manager.

---

Notes on usage:
- Add these personas as short sections under the existing "Personas" doc with responsibilities and a short subsection "How they interact with existing roles".
- Keep descriptions concise (1–3 bullets each) and include links to relevant process sections (e.g., Release & Deployment, Risk Management).
- When a role is used in process documents (e.g., Release, Risk), reference the role explicitly in that process doc (e.g., "Release Manager: coordinate release window").
