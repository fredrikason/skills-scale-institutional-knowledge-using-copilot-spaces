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

## Release Managers / Release Coordinators

### Role Summary
Release Managers or Release Coordinators plan, coordinate, and communicate production releases. They ensure that the team has a clear, validated, and supportable path from code readiness to deployment and stakeholder announcement.

### Responsibilities
- Plan release windows and coordinate deployment activities
- Validate that release, rollback, and communication plans are complete
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Coordinate post-deployment verification and release announcements

### Goals
- Reduce release risk and operational surprises
- Improve the predictability and observability of deployments
- Ensure customers and support teams are prepared for changes

### Typical Communication
- Release readiness reviews with Project Managers, Developers, and QA
- Deployment windows and rollback plans
- Release notes and stakeholder or support announcements

### Interactions with Existing Roles
- Works with **Developers** to confirm build, deployment, and rollback readiness.
- Works with **QA/Testing** to verify that acceptance and smoke testing are complete.
- Works with **Project Managers** to align release timing, risks, dependencies, and communications.
- Works with **Stakeholders** and support teams to communicate release scope, timing, and known impacts.

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs in the design and validation of product experiences. They translate research and usability insights into flows, interactions, and acceptance expectations.

### Responsibilities
- Research customer needs, behaviors, and usability concerns
- Define interaction flows, prototypes, and design specifications
- Validate designs and implemented experiences with users or usability feedback
- Incorporate accessibility and consistency requirements

### Goals
- Improve usability and accessibility
- Reduce implementation rework caused by unclear or unvalidated experiences
- Ensure solutions address real customer needs

### Typical Communication
- Research summaries and usability findings
- Design reviews and prototypes
- Collaboration with implementation and acceptance teams

### Interactions with Existing Roles
- Works with **Product Managers** to define user outcomes and validate solution direction.
- Works with **Developers** on feasibility, interaction specifications, and implementation details.
- Works with **QA/Testing** to establish experience, accessibility, and acceptance expectations.
- Works with **Stakeholders** to communicate customer insights and trade-offs.

---

## Business Analysts

### Role Summary
Business Analysts clarify requirements and connect business needs to actionable backlog items. They help teams maintain traceability across processes, decisions, dependencies, and acceptance criteria.

### Responsibilities
- Analyze business processes and stakeholder needs
- Document requirements, rules, assumptions, and edge cases
- Maintain traceability from business goals to backlog items and acceptance criteria
- Identify process dependencies and cross-functional impacts

### Goals
- Increase requirement completeness and shared understanding
- Reduce ambiguity and scope changes
- Improve alignment between business value and delivered behavior

### Typical Communication
- Requirements and process documentation
- Backlog refinement and dependency reviews
- Clarifications during planning and acceptance testing

### Interactions with Existing Roles
- Works with **Product Managers** to refine problems, priorities, outcomes, and scope.
- Works with **Developers** to clarify feasible solutions and technical constraints.
- Works with **QA/Testing** to ensure acceptance criteria cover requirements and edge cases.
- Works with **Project Managers** to document scope, dependencies, and delivery risks.

---

## Security Leads / Security Champions

### Role Summary
Security Leads or Security Champions provide security guidance throughout delivery. They identify risks, establish required controls, and coordinate remediation or incident response.

### Responsibilities
- Identify security risks and review threat models
- Define and promote secure design and implementation practices
- Coordinate security testing and remediation
- Support vulnerability triage and security incident escalation

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Embed security considerations into design and delivery
- Ensure risks and incidents have clear owners

### Typical Communication
- Threat-model and risk reviews
- Security findings and remediation plans
- Incident and escalation updates

### Interactions with Existing Roles
- Works with **Developers** on secure design, implementation, and remediation.
- Works with **QA/Testing** to define security test coverage and verify fixes.
- Works with **Project Managers** to track security risks, mitigation plans, and escalations.
- Works with **Product Managers** and **Stakeholders** to communicate security trade-offs and externally significant risks.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes are measured and interpreted. They turn success metrics into instrumentation, dashboards, and evidence for delivery decisions.

### Responsibilities
- Define measurement plans and success metrics
- Specify telemetry and data-quality requirements
- Build or maintain dashboards and analysis
- Interpret results and identify follow-up experiments or improvements

### Goals
- Ensure outcomes are measurable and data-informed
- Improve confidence in decisions and post-release evaluation
- Detect unexpected customer or operational impacts

### Typical Communication
- Measurement plans and data specifications
- Dashboard reviews and experiment analyses
- Outcome updates for retrospectives and stakeholder reporting

### Interactions with Existing Roles
- Works with **Product Managers** to agree on success metrics and evaluation methods.
- Works with **Developers** to implement telemetry and ensure data quality.
- Works with **QA/Testing** to validate instrumentation and critical event behavior.
- Works with **Project Managers** and **Stakeholders** to report progress and evaluate outcomes.

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads represent production readiness and the team's ability to support customers after release. They identify operational concerns and ensure runbooks, escalation paths, and support information are available.

### Responsibilities
- Assess operational readiness and supportability
- Define runbooks, monitoring needs, and escalation paths
- Prepare support teams for known changes and customer impacts
- Coordinate operational feedback and post-release issue triage

### Goals
- Improve system operability and customer support readiness
- Reduce incident resolution time
- Ensure operational risks are visible before release

### Typical Communication
- Operational readiness reviews
- Runbooks and escalation documentation
- Support and incident status updates

### Interactions with Existing Roles
- Works with **Release Managers** and **Developers** on deployment plans, runbooks, monitoring, and rollback procedures.
- Works with **QA/Testing** to confirm production-readiness and support scenarios.
- Works with **Project Managers** to track operational risks and stakeholder communications.
- Works with **Product Managers** and **Stakeholders** to report customer impact and prioritization needs.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

