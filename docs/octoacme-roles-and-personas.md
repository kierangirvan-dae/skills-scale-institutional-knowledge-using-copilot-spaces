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
Release Managers coordinate release readiness and delivery across teams. They establish clear ownership for schedules, approvals, deployment execution, and release communications.

### Responsibilities
- Coordinate release schedules, deployment windows, and approval requirements
- Confirm that release readiness criteria, rollback plans, and release notes are complete
- Coordinate deployments and post-release verification with delivery teams
- Communicate release status, impacts, and timing to stakeholders and support

### Goals
- Deliver predictable, low-risk releases
- Ensure teams have clear readiness, rollback, and communication plans
- Reduce release delays and avoidable production incidents

### Typical Communication
- Release readiness reviews with Project Managers, Developers, and QA
- Deployment plans and status updates for stakeholders and support
- Post-deployment verification and incident handoffs

### Interactions with Existing Roles
- Complements the Project Manager by owning release coordination while the Project Manager manages broader delivery plans and risks.
- Works with Developers on deployment details and rollback readiness, and with QA on release acceptance and smoke testing.
- Provides clear, timely information to Stakeholders and support teams rather than duplicating their approval or delivery responsibilities.

---

## QA Lead

### Role Summary
QA Leads define and coordinate quality expectations for a project. They ensure that test coverage, quality gates, and unresolved quality risks are visible and acted upon.

### Responsibilities
- Define the test strategy and quality gates for features and releases
- Coordinate test planning, coverage, defect triage, and final quality sign-off
- Clarify acceptance criteria and testability risks with delivery teams
- Track unresolved defects and quality risks through project reporting

### Goals
- Provide consistent, evidence-based quality decisions
- Increase test coverage for critical and high-risk behavior
- Prevent unresolved quality risks from being mistaken for release readiness

### Typical Communication
- Test planning and defect reviews with Developers
- Acceptance-criteria and quality-risk discussions with Product Managers
- Quality-status reporting and escalation through Project Managers

### Interactions with Existing Roles
- Complements QA/Testing activities by providing quality leadership and coordination; individual testers may perform the detailed test work.
- Works with Developers to improve testability and resolve defects, and with Product Managers to confirm that acceptance criteria are measurable.
- Partners with Project Managers and Release Managers on quality gates, dependencies, and release readiness.

---

## Business / Domain Analyst

### Role Summary
Business / Domain Analysts clarify business needs and translate them into consistent, actionable requirements. They help connect stakeholder decisions to delivery and acceptance criteria.

### Responsibilities
- Elicit requirements, workflows, constraints, and business rules
- Maintain traceability between business needs, backlog items, and acceptance criteria
- Identify impacts across processes, data, users, and integrations
- Facilitate requirement validation with stakeholders and delivery teams

### Goals
- Reduce ambiguity and prevent conflicting interpretations of requirements
- Connect delivered features to the stated business need
- Surface cross-functional impacts early

### Typical Communication
- Requirements and prioritization workshops with Product Managers and stakeholders
- Backlog and acceptance-criteria refinement with Developers and QA
- Impact analysis and decision updates with Project Managers

### Interactions with Existing Roles
- Supports the Product Manager's outcome and prioritization ownership by providing detailed analysis rather than setting product direction.
- Helps Developers and QA interpret domain rules and test scenarios, without taking over implementation or quality sign-off.
- Uses Project Managers to expose cross-team dependencies and keeps Stakeholders engaged in validating real-world needs.

---

## Technical Lead / Architect

### Role Summary
Technical Leads / Architects guide significant technical decisions and help delivery teams balance maintainability, feasibility, performance, security, and delivery constraints.

### Responsibilities
- Establish and review technical direction and architectural approaches
- Identify technical risks, dependencies, constraints, and integration concerns
- Review significant designs and promote reusable patterns and standards
- Support estimates and technical trade-off discussions

### Goals
- Deliver maintainable, scalable, and reliable solutions
- Surface technical dependencies before they become delivery blockers
- Improve consistency across implementation approaches

### Typical Communication
- Design reviews and technical planning with Developers
- Feasibility and trade-off discussions with Product Managers
- Dependency and risk reporting with Project Managers

### Interactions with Existing Roles
- Complement rather than replace Developers: Developers implement and review the code, while the Technical Lead / Architect provides broader technical direction.
- Partners with Project Managers on technical dependencies and delivery risks, and with Product Managers on feasible scope and trade-offs.
- Works with the QA Lead and Security Champion to incorporate testability and security considerations into design decisions.

---

## Change / Enablement Lead

### Role Summary
Change / Enablement Leads prepare people, processes, and support functions for a successful rollout. They turn project outcomes into usable adoption plans.

### Responsibilities
- Assess stakeholder and user readiness for a change
- Coordinate training, documentation, communications, and enablement activities
- Capture adoption feedback and identify additional support needs
- Plan rollout sequencing and operational readiness

### Goals
- Improve user adoption and effective use of delivered changes
- Reduce disruption during rollout
- Establish feedback loops after launch

### Typical Communication
- Adoption and messaging planning with Product Managers
- Rollout timing and risk reviews with Project Managers
- Training, documentation, and support coordination with Stakeholders

### Interactions with Existing Roles
- Supports the Product Manager's customer-value goals by planning how users adopt the solution, rather than defining product scope.
- Coordinates rollout timing with Project Managers and Release Managers and provides readiness information to Stakeholders.
- Collaborates with Developers and QA to ensure documentation, known limitations, and support details are accurate.

---

## Security Champion

### Role Summary
Security Champions embed security considerations into normal project delivery and connect the delivery team with formal security expertise.

### Responsibilities
- Promote secure design, coding, dependency, and operational practices
- Coordinate threat and risk reviews and track security actions
- Advocate for appropriate security testing and remediation
- Liaise with the security team and escalate material risks

### Goals
- Identify and reduce security risks earlier in delivery
- Maintain clear ownership of security findings and remediation
- Improve the team's consistent use of security requirements

### Typical Communication
- Design and implementation reviews with Developers and Technical Leads
- Security test coverage and defect triage with QA
- Security dependencies and escalations with Project Managers and the security team

### Interactions with Existing Roles
- Supports Developers in secure implementation and complements formal security expertise rather than replacing it.
- Works with QA Leads on security testing and with Technical Leads / Architects on risk and design decisions.
- Helps Project Managers communicate security dependencies and escalations to Product Managers and Stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

