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

## QA/Testing

### Role Summary
QA/Testing validates that features meet quality standards and acceptance criteria before release.

### Responsibilities
- Define test approaches and acceptance verification
- Execute manual and automated testing
- Identify, reproduce, and track defects
- Verify fixes and release readiness

### Goals
- Prevent defects from reaching production
- Maintain confidence in quality and test coverage
- Provide clear, timely feedback on readiness

### Typical Communication
- Test plans and defect reports
- Readiness reviews with Developers and Project Managers
- Release verification with the Release Manager / Release Coordinator

### Interactions with Other Roles
- Works with Product Managers to clarify acceptance criteria.
- Works with Developers to validate implementations and resolve defects.
- Works with Project Managers on risk, schedule, and release readiness.
- Works with UX / Design Leads on usability and accessibility validation.
- Works with Security Leads on security testing requirements and findings.

---

## Release Manager / Release Coordinator

### Role Summary
Coordinates releases from readiness through deployment, verification, and stakeholder communication.

### Responsibilities
- Maintain release schedules and deployment checklists
- Confirm acceptance criteria, CI, security scans, and smoke-test readiness
- Coordinate rollback and mitigation plans
- Publish release notes and stakeholder announcements
- Verify post-deployment health and close the release

### Goals
- Make releases repeatable and low-risk
- Keep stakeholders informed and prepared
- Ensure ownership of release readiness and rollback decisions

### Typical Communication
- Release readiness reviews and go/no-go coordination
- Deployment status updates
- Rollback decisions and post-release verification reports

### Interactions with Other Roles
- Coordinates with Project Managers on timing, risks, and dependencies.
- Confirms implementation and defect status with Developers and QA/Testing.
- Works with DevOps / Platform Engineers on deployment execution and observability.
- Works with Security Leads on security approvals and incident triggers.
- Works with Support / Customer Success on known issues and customer communications.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Facilitates delivery ceremonies, improves team flow, and removes or escalates team-level impediments.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Identify impediments and support their resolution
- Protect team focus and encourage healthy, sustainable delivery
- Promote continuous improvement and follow-through on action items

### Goals
- Improve team flow and predictability
- Reduce avoidable blockers and meeting friction
- Build a psychologically safe, continuously improving team

### Typical Communication
- Daily delivery facilitation
- Retrospective summaries and improvement tracking
- Dependency and impediment escalation

### Interactions with Other Roles
- Works with Project Managers on dependencies, reporting, and escalations.
- Works with Product Managers to ensure backlog readiness and clear priorities.
- Works with Developers and QA/Testing on capacity, flow, and delivery commitments.
- Partners with UX / Design Leads and stakeholders when cross-functional input is needed for planning.

---

## UX / Design Lead

### Role Summary
Leads experience strategy and design quality, ensuring solutions are usable, accessible, and aligned with customer needs.

### Responsibilities
- Define user flows, interaction patterns, and design standards
- Validate usability and accessibility needs
- Collaborate on prototypes and acceptance criteria
- Incorporate user research and stakeholder feedback

### Goals
- Create consistent, understandable, and accessible experiences
- Reduce rework by resolving design decisions early
- Improve customer outcomes through evidence-based design

### Typical Communication
- Design reviews and research readouts
- Early backlog and acceptance-criteria discussions
- Usability findings and implementation handoffs

### Interactions with Other Roles
- Works with Product Managers to frame problems and validate outcomes.
- Partners with Developers on feasible implementation and design handoffs.
- Works with QA/Testing on usability and accessibility acceptance checks.
- Coordinates with Project Managers on design dependencies and milestones.
- Incorporates stakeholder feedback while preserving a clear, prioritized design direction.

---

## Data / Business Analyst

### Role Summary
Clarifies data and business requirements and ensures success metrics are measurable and supported by reliable information.

### Responsibilities
- Translate stakeholder needs into documented requirements
- Define and validate metrics, baselines, and reporting needs
- Analyze results and identify implementation or data gaps
- Support discovery and decision-making with evidence

### Goals
- Improve requirement precision and traceability
- Enable consistent, trustworthy measurement
- Help teams make informed prioritization decisions

### Typical Communication
- Requirements and metric definitions
- Data analysis and outcome reviews
- Stakeholder discovery sessions

### Interactions with Other Roles
- Works with Product Managers to define success metrics and validate outcomes.
- Works with Developers on data models, instrumentation, and integration requirements.
- Works with QA/Testing to verify data accuracy and expected results.
- Supports Project Managers with estimates, dependencies, and decision records.
- Presents findings and trade-offs to stakeholders.

---

## DevOps / Platform Engineer

### Role Summary
Provides and maintains CI/CD, environments, infrastructure, developer tooling, and operational observability.

### Responsibilities
- Operate CI/CD pipelines and deployment environments
- Manage infrastructure and platform reliability
- Improve developer tooling and automated quality checks
- Establish monitoring, alerting, and post-deployment visibility

### Goals
- Increase delivery speed and deployment reliability
- Improve service observability and recovery
- Reduce operational toil and environment-related rework

### Typical Communication
- Platform plans and service-level risks
- Pipeline and environment status
- Operational readiness reviews and incident updates

### Interactions with Other Roles
- Works with Developers on build, deployment, and runtime needs.
- Works with QA/Testing on reliable test environments and automation.
- Works with Release Managers / Release Coordinators on deployment execution and verification.
- Works with Security Leads on secure pipelines and operational controls.
- Works with Project Managers on environment availability and operational dependencies.

---

## Security Lead

### Role Summary
Defines security requirements, evaluates risk, and coordinates security review and incident response activities.

### Responsibilities
- Identify threats and recommend risk treatments
- Define security acceptance requirements
- Coordinate security scanning, review, and remediation
- Support incident response and post-incident follow-up

### Goals
- Reduce exploitable risk and security incidents
- Integrate security controls into normal delivery flow
- Make security decisions and residual risks explicit

### Typical Communication
- Threat assessments and security findings
- Security readiness reviews
- Incident triage and risk escalation

### Interactions with Other Roles
- Works with Developers on secure design and remediation.
- Works with QA/Testing on security validation and verification.
- Works with DevOps / Platform Engineers on secure pipelines and environments.
- Works with Project Managers on risk treatment, blockers, and sponsor escalation.
- Works with Release Managers / Release Coordinators on release approval and incident procedures.
- Advises stakeholders on risk decisions and residual exposure.

---

## Support / Customer Success Representative

### Role Summary
Represents customer needs, operational feedback, and adoption concerns across planning, release, and incident handling.

### Responsibilities
- Aggregate customer-reported issues and recurring themes
- Help reproduce, prioritize, and communicate defects
- Prepare users and support teams for releases
- Communicate incident status and expected resolution

### Goals
- Improve customer experience and adoption
- Accelerate feedback and defect resolution
- Ensure customers receive accurate and timely communications

### Typical Communication
- Customer feedback summaries and release impact updates
- Incident communications and known-issue reports
- Support readiness reviews

### Interactions with Other Roles
- Works with Product Managers to communicate customer needs and outcome evidence.
- Works with Developers and QA/Testing on reproduction, severity, and validation.
- Works with Project Managers on escalations and dependency risks.
- Works with Release Managers / Release Coordinators on release impacts and announcements.
- Provides stakeholders with clear operational and customer-facing context.

---

## Responsibility and Interaction Matrix

| Phase | Primary accountability | Key interactions |
|---|---|---|
| Initiation | Product Manager, Project Manager | Stakeholders; Data / Business Analyst; UX / Design Lead; Security Lead |
| Planning | Project Manager and Delivery Facilitator | Product Manager; Developers; QA/Testing; UX / Design; DevOps / Platform; Security |
| Execution | Developers and QA/Testing | Scrum Master / Delivery Facilitator; Product Manager; UX / Design; DevOps / Platform; Data / Business Analyst |
| Release | Release Manager / Release Coordinator | Developers; QA/Testing; DevOps / Platform; Security Lead; Support / Customer Success; stakeholders |
| Retrospective | Scrum Master / Delivery Facilitator | Project Manager; Product Manager; Developers; QA/Testing; UX / Design; Support / Customer Success |

This matrix supplements the existing persona definitions. Decision boundaries and project-specific ownership should be recorded in the project charter and risk or decision logs.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Clarify project-specific ownership in the Project Charter / One-pager and revisit it during planning and release reviews.
