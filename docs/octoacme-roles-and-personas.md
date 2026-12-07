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

## Release Manager

### Role Summary
Release Managers plan and coordinate release activities, approvals, dependencies, and communications so changes reach production safely and predictably.

### Responsibilities
- Maintain the release calendar and coordinate deployment windows
- Verify that acceptance criteria, CI, security scans, and rollback plans are complete
- Coordinate staging, production deployment, smoke tests, and post-release verification
- Prepare and deliver release announcements and known-issue summaries
- Trigger rollback or incident escalation when a release is unsuccessful

### Goals
- Reduce release risk and deployment disruptions
- Improve release readiness, visibility, and predictability
- Coordinate safe, observable releases across teams

### Typical Communication
- Align with Project Managers on schedules, dependencies, and risks
- Confirm implementation readiness with Developers and quality sign-off with QA
- Coordinate release notices and support preparation with Support and stakeholders

---

## Risk and Compliance Lead

### Role Summary
Risk and Compliance Leads identify operational, security, regulatory, and delivery risks and coordinate the actions needed to address or document them.

### Responsibilities
- Maintain risk and compliance registers and escalation records
- Assess impact, likelihood, controls, owners, and mitigation deadlines
- Coordinate required security, legal, privacy, or regulatory reviews
- Track mitigation work and unresolved exceptions
- Escalate blocked or high-impact risks through the agreed governance path

### Goals
- Increase proactive risk identification and treatment
- Prevent avoidable compliance or operational surprises
- Make risk ownership and status transparent

### Typical Communication
- Work with Project Managers to maintain risk registers and schedules
- Collaborate with Developers on technical controls and remediation evidence
- Coordinate approvals and incident escalation with Security, Legal, and other stakeholders

---

## UX and Research Lead

### Role Summary
UX and Research Leads represent users throughout discovery and delivery, translating research and usability findings into actionable product and design decisions.

### Responsibilities
- Plan and conduct user, usability, and accessibility research
- Translate findings into user flows, design guidance, and prioritized opportunities
- Review designs and releases for usability and accessibility considerations
- Help define user-focused acceptance criteria and validation methods
- Share research insights and limitations with delivery teams

### Goals
- Improve product usability, accessibility, and customer value
- Reduce the risk of building solutions without validated user needs
- Keep research evidence connected to product and delivery decisions

### Typical Communication
- Align with Product Managers on problem statements, priorities, and success metrics
- Collaborate with Developers on implementation constraints and technical feasibility
- Work with QA on usability and accessibility acceptance validation

---

## Customer Support and Success Representative

### Role Summary
Customer Support and Success Representatives bring customer impact and operational readiness into planning and delivery, while preparing teams and customers for changes.

### Responsibilities
- Gather and communicate recurring customer needs and production issues
- Prepare support documentation, known-issue guidance, and escalation paths
- Assess supportability, training, and change-adoption needs
- Feed validated customer feedback and incident themes into backlog discussions
- Support release communication and post-release feedback collection

### Goals
- Improve customer readiness and operational support
- Surface customer impact early in planning and delivery
- Reduce support friction and repeat incidents

### Typical Communication
- Share customer needs and feedback with Product Managers
- Coordinate readiness, communication plans, and release impacts with Project Managers
- Help Developers reproduce issues and clarify support boundaries, workarounds, and known limitations

---

## Security Lead

### Role Summary
Security Leads define and coordinate security expectations across planning, implementation, release, and incident response.

### Responsibilities
- Lead threat modeling and security reviews
- Recommend and verify security controls and testing
- Coordinate vulnerability remediation and security incident escalation
- Confirm that release and operational security requirements are met
- Maintain relevant security guidance and exception processes

### Goals
- Reduce security risk across delivery and operations
- Ensure timely handling of vulnerabilities and incidents
- Integrate security practices into normal project workflows

### Typical Communication
- Work with Developers on secure design, implementation, and remediation
- Align with Project Managers on risk, schedule impacts, and required reviews
- Coordinate security gates and release decisions with Release Managers
- Engage Security on-call and incident stakeholders for critical events

---

## Data and Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes and operational signals will be measured, instrumented, analyzed, and reported.

### Responsibilities
- Develop measurement plans and success-metric definitions
- Coordinate telemetry and analytics instrumentation
- Define dashboards, baselines, reports, and evaluation methods
- Validate data quality and interpretation
- Assess outcomes and recommend evidence-based adjustments

### Goals
- Ensure decisions are based on reliable, relevant evidence
- Close the loop between delivery activity and measured outcomes
- Improve observability and evaluation of project impact

### Typical Communication
- Align with Product Managers on metrics, experiments, and success criteria
- Coordinate event design, logging, and telemetry with Developers
- Provide reporting plans and outcome updates to Project Managers

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
