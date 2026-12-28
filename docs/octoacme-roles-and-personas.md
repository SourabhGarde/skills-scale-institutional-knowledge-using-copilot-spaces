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

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback plans, and post-deployment verification.

### Responsibilities
- Maintain the release checklist and confirm that acceptance criteria, CI, security scans, and smoke tests are complete
- Schedule deployment windows and coordinate communication about releases
- Prepare rollback and mitigation plans with delivery teams
- Track post-deployment verification and handoff to support and operations

### Goals
- Reduce release risk and disruption
- Make release readiness and rollback ownership explicit
- Provide consistent, timely release communications

### Typical Communication
- Release-readiness summaries and go/no-go decisions
- Deployment windows, status updates, and rollback notifications
- Post-release verification and production handoff reports

### Ownership and Decision Inputs
The Release Manager is primary for release coordination and rollback planning. Go/no-go decisions use evidence owned by other roles, including merged acceptance criteria, passing CI and security scans, smoke-test results, and operational readiness.

### Interactions with Existing Roles
- Work with Project Managers on schedule, risk, and stakeholder communications
- Coordinate with Developers on release candidates and deployment verification
- Partner with QA/Testing on acceptance and smoke-test evidence
- Coordinate with Support and Operations Leads on rollout and incident handoff

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow by facilitating ceremonies, resolving impediments, and reinforcing agreed delivery practices.

### Responsibilities
- Facilitate planning, standups, retrospectives, and other agreed team ceremonies
- Identify and help remove delivery impediments
- Encourage transparent progress, healthy team norms, and continuous improvement
- Support backlog readiness and team working agreements

### Goals
- Improve predictability and team collaboration
- Reduce recurring blockers and unplanned interruptions
- Create psychological safety for candid feedback

### Typical Communication
- Ceremony facilitation, team working agreements, and impediment updates
- Retrospective themes and continuous-improvement follow-up
- Capacity and blocker context for delivery planning

### Ownership and Decision Inputs
The facilitator owns the effectiveness of team ceremonies and escalation of delivery impediments. They do not own product priorities or technical decisions, which remain with the Product Manager and delivery team.

### Interactions with Existing Roles
- Help Project Managers understand team capacity and delivery impediments
- Enable Developers and QA/Testing to raise dependencies and quality concerns
- Coordinate with Product Managers so backlog priorities and acceptance criteria are understood

---

## Engineering Leads / Technical Leads

### Role Summary
Engineering Leads or Technical Leads provide technical direction and ensure implementation choices support maintainability, reliability, and project goals.

### Responsibilities
- Guide technical design and architectural decisions
- Identify integration, scalability, and operational risks
- Coordinate code reviews and technical mentoring
- Support estimation and sequencing of complex work

### Goals
- Deliver maintainable, reliable, and observable solutions
- Resolve technical ambiguity early
- Improve engineering consistency and quality

### Typical Communication
- Technical design reviews and architecture decision records
- Integration, scalability, and operational risk updates
- Estimation and implementation guidance for complex work

### Ownership and Decision Inputs
The Engineering Lead is primary for technical direction within agreed product constraints. Architecture and implementation decisions may be shared with Developers, while scope and business-priority trade-offs remain with the Product Manager.

### Interactions with Existing Roles
- Partner with Product Managers on feasible outcomes and technical trade-offs
- Support Project Managers with dependency mapping and technical risk updates
- Collaborate with Developers on design, implementation, and testability
- Coordinate with QA/Testing and Security Leads on quality and security expectations

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs and usability throughout discovery, delivery, and validation.

### Responsibilities
- Translate customer and business needs into usable workflows
- Research, prototype, and test proposed solutions
- Define interaction requirements and usability acceptance criteria
- Validate implementations against user needs

### Goals
- Improve usability and customer value
- Reduce rework caused by unclear or unvalidated requirements
- Ensure accessibility and consistent experience

### Typical Communication
- Research findings and prioritized usability evidence
- Prototype reviews and interaction specifications
- Usability validation and acceptance feedback

### Ownership and Decision Inputs
UX Designers and User Researchers own usability findings and interaction recommendations. They inform priorities and acceptance criteria, while Product Managers own the final product outcome and trade-offs.

### Interactions with Existing Roles
- Work with Product Managers to clarify outcomes and incorporate user evidence
- Collaborate with Developers on implementation details and edge cases
- Partner with QA/Testing on usability and acceptance validation
- Share findings with Project Managers and stakeholders to inform scope and priorities

---

## Business Stakeholders / Business Analysts

### Role Summary
Business Stakeholders and Business Analysts provide operational context and ensure proposed solutions satisfy real business needs.

### Responsibilities
- Clarify business requirements and process constraints
- Represent affected business teams and customer groups
- Help prioritize requirements and validate outcomes
- Resolve requirement ambiguity and document decisions

### Goals
- Increase alignment between business needs and delivered solutions
- Surface operational impacts early
- Improve acceptance and adoption

### Typical Communication
- Business requirements and process-impact summaries
- Requirement clarifications and approval records
- Stakeholder and adoption feedback

### Ownership and Decision Inputs
Business Stakeholders own the operational need and are primary approvers for business acceptance. Business Analysts own requirement clarity and traceability; final scope and roadmap priorities remain with the Product Manager.

### Interactions with Existing Roles
- Provide priorities and requirements to Product Managers
- Clarify process and policy needs for Developers and QA/Testing
- Support Project Managers with approvals, stakeholder alignment, and decision records
- Coordinate with UX roles to validate that workflows meet operational needs

---

## Security Leads / Security Champions

### Role Summary
Security Leads or Security Champions establish security expectations and help teams identify and remediate security risks throughout delivery.

### Responsibilities
- Define applicable security requirements and review expectations
- Support threat modeling and security-risk assessment
- Coordinate security findings, remediation, and verification
- Promote secure-by-default practices and escalation for security incidents

### Goals
- Reduce preventable security risk
- Integrate security checks into delivery rather than adding only late-stage gates
- Ensure timely, accountable remediation

### Typical Communication
- Threat models and security-risk assessments
- Security findings, remediation status, and release-blocking escalations
- Incident notifications and security handoff records

### Ownership and Decision Inputs
Security Leads or Champions are primary for security requirements and risk guidance. Developers own remediation implementation; release approval remains shared with Release Managers and the Project Manager for schedule and risk trade-offs.

### Interactions with Existing Roles
- Advise Engineering Leads and Developers on secure design and implementation
- Partner with QA/Testing on security test coverage
- Coordinate with Project Managers and Release Managers on release blocking issues
- Escalate incidents through established security channels

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads represent production readiness, supportability, and ongoing operational outcomes.

### Responsibilities
- Identify operational, support, monitoring, and maintenance requirements
- Prepare support documentation and escalation procedures
- Validate observability and incident-response readiness
- Provide production feedback and customer-impact information

### Goals
- Improve operational readiness and system reliability
- Reduce support delays and recurring incidents
- Ensure smooth handoff from delivery to production operations

### Typical Communication
- Operational readiness and supportability reviews
- Monitoring, escalation, and incident-handoff plans
- Production trends and customer-impact summaries

### Ownership and Decision Inputs
Support and Operations Leads own production support readiness and operational escalation inputs. Release Managers coordinate rollout, while Developers and Engineering Leads own implementation fixes and observability changes.

### Interactions with Existing Roles
- Work with Release Managers on rollout, rollback, monitoring, and handoff
- Partner with Developers and Engineering Leads on observability and incident fixes
- Share customer-impact trends with Product Managers and stakeholders
- Coordinate with Project Managers on operational risks and deployment decisions

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

