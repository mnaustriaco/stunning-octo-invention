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

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts gather and clarify stakeholder needs, translate them into testable requirements, and maintain traceability from the problem statement through delivery.

### Responsibilities
- Elicit and document stakeholder needs and constraints
- Clarify requirements, assumptions, and dependencies
- Maintain requirements traceability and resolve requirement conflicts
- Work with Product Managers to refine outcomes and prioritize backlog items
- Work with Developers and QA/Testing to confirm feasibility and testability

### Goals
- Ensure the team builds against accurately understood requirements
- Reduce rework caused by ambiguous or conflicting needs
- Preserve a clear connection from stakeholder requests to acceptance criteria

### Typical Communication
- Discovery workshops and stakeholder interviews
- Requirements reviews and backlog refinement
- Requirement and acceptance-criteria clarifications with Product Managers, Developers, and QA/Testing

### Decision Ownership
The Business Analyst owns requirement clarity and traceability. Product Managers retain outcome and priority decisions, while Developers and QA/Testing retain technical feasibility and validation decisions.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters facilitate agile delivery ceremonies, coach the team on delivery practices, and help remove impediments while partnering with Project Managers on delivery health.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Coach teams on process, flow, and continuous improvement
- Identify, escalate, and help remove delivery impediments
- Maintain team focus on the agreed Definition of Done
- Partner with Project Managers on risks, dependencies, and delivery reporting

### Goals
- Improve team flow and predictable delivery
- Resolve impediments quickly
- Strengthen team accountability and psychological safety

### Typical Communication
- Daily team ceremonies and sprint planning
- Impediment and dependency discussions
- Delivery-health updates with Project Managers and delivery teams

### Decision Ownership
The Scrum Master owns facilitation and team process improvement. Project Managers own cross-project coordination and formal risk reporting; the delivery team owns commitments and implementation decisions.

---

## UX Designers / Researchers

### Role Summary
UX Designers and Researchers understand users, define usable experiences, and validate designs before and during implementation.

### Responsibilities
- Plan and conduct user research
- Create user flows, prototypes, and interface specifications
- Incorporate accessibility and usability requirements
- Collaborate with Product Managers on discovery and success measures
- Partner with Developers on feasible implementation and iterate with QA/Testing on acceptance

### Goals
- Improve usability and customer satisfaction
- Ground product decisions in evidence from users
- Reduce experience defects and rework

### Typical Communication
- Research sessions and design reviews
- Product discovery and backlog refinement
- Implementation reviews with Developers and QA/Testing

### Decision Ownership
UX Designers own experience recommendations and usability standards within approved product direction. Product Managers retain prioritization decisions, and Developers retain technical implementation decisions.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback preparation, and stakeholder communication for a planned release.

### Responsibilities
- Validate release scope and pre-release requirements
- Coordinate release windows and deployment sequencing
- Confirm rollback and mitigation plans
- Coordinate deployment verification with Developers and QA/Testing
- Provide release status and timing updates to Project Managers and stakeholders

### Goals
- Deliver releases safely and predictably
- Reduce deployment and rollback risk
- Ensure stakeholders receive timely, accurate release information

### Typical Communication
- Go/no-go and release-readiness reviews
- Deployment and smoke-test coordination
- Release announcements and post-deployment verification

### Decision Ownership
The Release Manager owns release coordination and records the go/no-go recommendation. Product Managers approve scope changes, Project Managers coordinate broader timing and stakeholder communication, and Developers execute and verify the deployment.

---

## Security Leads

### Role Summary
Security Leads define security requirements, assess project risks, guide secure implementation, and coordinate security incident escalation.

### Responsibilities
- Define applicable security requirements and controls
- Identify threats and recommend risk mitigations
- Review security-sensitive designs and changes
- Coordinate security testing and remediation
- Support incident response and escalation with Developers and Project Managers

### Goals
- Reduce security vulnerabilities and exposure
- Embed security practices into delivery
- Accelerate effective remediation and incident response

### Typical Communication
- Threat and risk reviews
- Security findings and remediation planning
- Incident triage and stakeholder escalation

### Decision Ownership
The Security Lead owns security guidance and risk recommendations. Project Managers coordinate organizational response, while Developers remain responsible for secure implementation and remediation.

---

## Data / Analytics Representatives

### Role Summary
Data and Analytics Representatives define how project outcomes will be measured, support instrumentation and reporting, and assess results after delivery.

### Responsibilities
- Define and validate success metrics and measurement plans
- Identify required events, data quality checks, and reporting dependencies
- Partner with Developers on instrumentation and observability
- Help Product Managers evaluate customer and business outcomes
- Help Project Managers report measurable delivery and adoption progress

### Goals
- Ensure outcomes are measurable and decisions use reliable evidence
- Detect implementation or adoption issues after release
- Close the loop between delivery and prioritization

### Typical Communication
- Metrics planning and success-review sessions
- Dashboard and reporting reviews
- Outcome retrospectives with Product and Project Managers

### Decision Ownership
The Data / Analytics Representative owns metric definitions, measurement feasibility, and interpretation of available evidence. Product Managers own outcome decisions and Project Managers own outcome reporting within project governance.

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads prepare production teams for a change, communicate known issues, and return operational feedback to delivery and product teams.

### Responsibilities
- Review operational readiness and support requirements
- Create or validate runbooks, support documentation, and escalation paths
- Coordinate support training and known-issue communication
- Review production health with Developers and QA/Testing
- Feed recurring incidents and customer feedback to Product and Project Managers

### Goals
- Enable stable operations and timely support
- Reduce support gaps and operational surprises
- Improve future prioritization through feedback

### Typical Communication
- Operational readiness and support handoff reviews
- Incident, support, and customer-feedback reports
- Post-release retrospectives and backlog follow-up

### Decision Ownership
The Operations / Support Lead owns operational readiness recommendations and support handoffs. Project Managers coordinate remediation and communication, while Developers own fixes and operational implementation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

