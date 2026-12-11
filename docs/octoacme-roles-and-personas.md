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

## UX / Design

### Role Summary
UX and Design translate customer needs into usable workflows, interaction patterns, and visual specifications.

### Responsibilities
- Conduct or synthesize user research
- Define information architecture, interaction flows, and prototypes
- Review usability and accessibility requirements
- Collaborate with Product Managers on problem framing and success measures

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Validate designs with users and data before and after release

### Typical Communication
- Design reviews with Product Managers and developers
- Handoff notes and prototypes with acceptance criteria
- Usability findings in planning and retrospective sessions

### Interactions
- Partners with the Product Manager on customer outcomes and requirements
- Works with developers to ensure implementation fidelity and address constraints
- Provides QA/Testing with usability and accessibility acceptance criteria

---

## QA / Quality Lead

### Role Summary
The QA/Quality Lead defines quality expectations and coordinates test activities across the project.

### Responsibilities
- Define and maintain the test strategy
- Review acceptance criteria for testability
- Coordinate manual and automated testing
- Report quality risks and release-readiness status

### Goals
- Prevent defects from reaching production
- Keep quality measures visible and actionable

### Typical Communication
- Planning reviews and test-plan updates
- Quality findings in delivery syncs
- Go/no-go recommendations before release

### Interactions
- Advises developers on testability and shared quality practices
- Confirms acceptance with the Product Manager
- Coordinates smoke testing and release verification with Release/Operations

---

## Security / Compliance

### Role Summary
Security and Compliance ensure the project meets security, privacy, and regulatory requirements.

### Responsibilities
- Review threat models and sensitive data handling
- Define required security and compliance checks
- Advise on incident response and remediation
- Approve or escalate exceptions for review

### Goals
- Reduce security and compliance risk
- Make required controls clear early in delivery

### Typical Communication
- Security reviews during planning and before release
- Risk and exception updates in stakeholder reports
- Incident communications through the security on-call process

### Interactions
- Partners with developers on secure design and implementation
- Advises the PM on security risks, dependencies, and decision timing
- Provides release readiness input to the Product Manager and Release/Operations

---

## Release / Operations / Support

### Role Summary
Release, Operations, and Support teams prepare the service for production and provide operational and customer support readiness.

### Responsibilities
- Plan deployment windows and runbooks
- Configure monitoring, alerts, backup, and rollback procedures
- Prepare support documentation and escalation paths
- Verify operational readiness and assist with production incidents

### Goals
- Deliver safe, observable releases
- Reduce time to detect and resolve production issues

### Typical Communication
- Release planning and readiness reviews
- On-call and incident updates
- Post-release verification and handoff summaries

### Interactions
- Reviews deployment and rollback plans with developers
- Confirms support and monitoring readiness with the PM and PdM
- Coordinates incident communication and follow-up actions with Security/Compliance when applicable

---

## Decision and Interaction Guidelines

Use the following lightweight ownership model to prevent gaps and duplicate decisions:

| Decision / outcome | Accountable owner | Required consultation |
|---|---|---|
| Customer problem and success metrics | Product Manager | Stakeholders, UX/Design, delivery team |
| Scope and priority | Product Manager | Project Manager, relevant technical leads |
| Delivery plan, schedule, and dependencies | Project Manager | Product Manager, developers, QA |
| Technical implementation approach | Developers / technical lead | Product Manager, QA, Security/Compliance |
| Quality acceptance | QA/Quality Lead | Product Manager, developers |
| Release readiness | Product Manager | Project Manager, QA, developers, Release/Operations |
| Production operations and incident response | Release/Operations | Developers, Security/Compliance, PM |

The accountable owner makes the decision after consulting the required parties and records material decisions in the project decision log. If consultation cannot resolve a conflict, escalate to the PM and Product Lead; business-impacting or sponsor-level decisions continue through the stakeholder escalation path.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

