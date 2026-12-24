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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators support an effective delivery rhythm, help teams improve their ways of working, and address impediments that prevent steady progress.

### Responsibilities
- Facilitate ceremonies such as planning, standups, reviews, and retrospectives
- Help teams identify and remove delivery impediments
- Coach the team on backlog readiness, flow, and continuous improvement
- Protect the team from avoidable interruptions while preserving stakeholder alignment
- Track actionable improvement items and confirm follow-through

### Goals
- Improve predictability and team flow
- Resolve team-level blockers quickly
- Encourage a psychologically safe, collaborative delivery culture

### Typical Communication and Interactions
- Partners with the Project Manager to distinguish team-level blockers from project risks or cross-team dependencies
- Works with Developers and the QA/Testing role to improve estimation, flow, and definition-of-done practices
- Coordinates with Product Managers to keep ceremonies focused on priority and expected outcomes
- Escalates persistent impediments or resource conflicts to the Project Manager

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads provide technical direction, ensure implementation choices support maintainability and scalability, and help the team manage engineering risk.

### Responsibilities
- Define and communicate architecture and technical approach
- Identify technical dependencies, integration risks, and trade-offs
- Lead design and code reviews and set engineering expectations
- Support Developers with difficult implementation decisions and mentor team members
- Coordinate technical readiness with Product Managers and Project Managers

### Goals
- Deliver reliable, maintainable solutions
- Make technical trade-offs explicit and data-informed
- Reduce production incidents and costly rework

### Typical Communication and Interactions
- Works with Product Managers to understand outcome constraints and with Developers to turn approved designs into shippable increments
- Partners with the Project Manager to surface technical risks, estimates, dependencies, and delivery impact
- Collaborates with UX/Design Leads on feasible experiences and with QA/Testing leads on testability
- Engages Security/Compliance Leads and Support/Operations Leads when designs introduce relevant risks or operational requirements

---

## UX / Design Leads

### Role Summary
UX and Design Leads ensure proposed solutions are usable, accessible, and consistent with customer needs and established product direction.

### Responsibilities
- Translate customer and stakeholder insights into user flows, designs, and prototypes
- Define usability, accessibility, and interaction expectations
- Validate designs and solutions through research, review, or testing
- Maintain consistency with approved design systems and experience standards

### Goals
- Improve customer value and usability
- Reduce design churn caused by late discovery
- Build consistent, accessible experiences

### Typical Communication and Interactions
- Partners with Product Managers to clarify problem statements, customer evidence, and desired outcomes
- Works with Developers and Technical Leads to review feasibility and resolve implementation questions
- Collaborates with QA/Testing to define acceptance evidence for accessibility and usability
- Provides progress and unresolved experience risks to the Project Manager

---

## QA / Test Leads

### Role Summary
QA and Test Leads define and coordinate quality practices across unit, integration, end-to-end, accessibility, and release testing.

### Responsibilities
- Define the test strategy and quality gates
- Coordinate automated and manual test coverage
- Validate acceptance criteria and escalate quality risks
- Report defect trends and release readiness
- Support teams in improving testability and defect prevention

### Goals
- Provide confidence that acceptance criteria are met
- Detect defects early and reduce release risk
- Maintain a proportionate, repeatable test approach

### Typical Communication and Interactions
- Works with Product Managers to confirm acceptance criteria and with Developers to improve test coverage
- Partners with UX/Design Leads on usability and accessibility validation
- Provides quality evidence and unresolved risks to the Project Manager and Product Manager before release decisions
- Coordinates with Security/Compliance and Support/Operations Leads for relevant quality and operational checks

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads help projects identify and address security, privacy, regulatory, and control requirements throughout delivery.

### Responsibilities
- Identify applicable security and compliance requirements
- Review designs, implementation changes, and dependencies for risk
- Advise on mitigations, controls, evidence, and residual risk
- Coordinate security findings and incident escalations
- Support teams in meeting release and audit requirements

### Goals
- Reduce security and compliance exposure
- Make required controls visible and actionable
- Enable secure delivery without avoidable delays

### Typical Communication and Interactions
- Advises Product Managers on regulatory constraints and Technical Leads or Developers on secure implementation
- Works with QA/Testing Leads to include security requirements and verification in the test plan
- Reports significant risks and approval needs to the Project Manager and Executive Sponsor
- Coordinates critical incidents with the Security on-call role and follows the organization's incident runbook

---

## Support / Operations Leads

### Role Summary
Support and Operations Leads ensure a solution is observable, supportable, and ready for production operation.

### Responsibilities
- Define operational readiness, support, monitoring, and maintenance needs
- Review runbooks, rollback plans, and release communications
- Prepare support teams for known changes and failure modes
- Coordinate incident response and provide production feedback
- Identify operational risks and ownership gaps

### Goals
- Improve production readiness and supportability
- Reduce time to detect, diagnose, and resolve incidents
- Create an effective feedback loop from operation to delivery

### Typical Communication and Interactions
- Works with Technical Leads and Developers on observability, diagnostics, deployment, and rollback requirements
- Reviews release plans and evidence with the Project Manager and QA/Testing Lead
- Provides customer and operational feedback to Product Managers for prioritization
- Coordinates release announcements and incident updates with the Project Manager and Executive Sponsor

---

## Stakeholders / Executive Sponsors

### Role Summary
Stakeholders and Executive Sponsors provide direction, sponsorship, and timely decisions for issues that affect project scope, priority, funding, or organizational impact.

### Responsibilities
- Confirm strategic alignment and major investment decisions
- Resolve priority or resource conflicts that exceed team authority
- Approve phase gates and high-impact scope or risk decisions
- Support organizational adoption and stakeholder communication
- Provide context that may affect product and delivery outcomes

### Goals
- Maintain alignment between project outcomes and organizational priorities
- Enable fast decisions on consequential trade-offs
- Provide sponsorship and remove cross-organizational barriers

### Typical Communication and Interactions
- Receives milestone updates, major risks, and decision requests from the Project Manager
- Receives product outcomes and prioritization recommendations from the Product Manager
- Provides approval or guidance to Technical Leads, UX/Design Leads, and QA/Testing Leads when decisions have broad organizational impact
- Resolves escalations that cannot be addressed through team, Project Manager, or Product Manager alignment

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

