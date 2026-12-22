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

## UX/Design Leads

### Role Summary
UX/Design Leads own the user experience, interaction design, visual design, and accessibility considerations for project deliverables.

### Responsibilities
- Translate customer needs and Product Manager priorities into usable, accessible designs
- Define interaction patterns, prototypes, and visual specifications
- Review acceptance criteria for usability and accessibility
- Collaborate with QA on usability and experience validation

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Reduce usability risks and design rework
- Ensure implemented solutions match approved design intent

### Typical Communication
- Discovery sessions and design reviews with Product Managers and stakeholders
- Feasibility and implementation discussions with Developers
- Usability findings and acceptance evidence shared with QA and the Project Manager

### Lifecycle and Ownership
- Contributes during initiation and planning by defining experience assumptions and usability requirements.
- Owns design artifacts and usability/accessibility guidance; Developers own implementation, QA owns formal acceptance testing, and Product Managers own the customer and product priority tradeoffs.
- Participates in demos and retrospectives to validate usability and capture improvements.

---

## QA Leads

### Role Summary
QA Leads define and coordinate the quality strategy, test approach, and acceptance evidence for a project.

### Responsibilities
- Define test scope, quality risks, and regression coverage
- Plan functional, integration, end-to-end, accessibility, and other applicable testing
- Work with Developers on testability and defect prevention
- Confirm acceptance evidence and release readiness with the Product Manager
- Surface quality tradeoffs and schedule risks to the Project Manager

### Goals
- Prevent defects and validate that acceptance criteria are met
- Maintain appropriate coverage without slowing delivery unnecessarily
- Provide clear, repeatable evidence of quality

### Typical Communication
- Test planning and acceptance-criteria reviews with Product and Project Managers
- Testability, defect, and risk discussions with Developers
- Experience validation with UX/Design Leads
- Release-readiness checks with the Release/Delivery Manager

### Lifecycle and Ownership
- Helps define acceptance criteria and test scope during planning.
- Owns test strategy and quality evidence; Developers own fixes and testability, the Product Manager owns feature acceptance priorities, and the Project Manager owns delivery tradeoffs.
- Leads quality validation during execution and release, and contributes defect and quality lessons to retrospectives.

---

## Release/Delivery Managers

### Role Summary
Release/Delivery Managers coordinate release readiness, deployment, rollback preparation, and post-release verification.

### Responsibilities
- Maintain the release plan and deployment checklist
- Coordinate deployment windows and cross-team readiness
- Confirm rollback or mitigation steps are documented
- Verify that production smoke checks are completed
- Coordinate stakeholder, support, and incident communications

### Goals
- Deliver changes safely and predictably
- Reduce deployment disruption and recovery time
- Ensure all operational and communication dependencies are ready

### Typical Communication
- Timing, risk, and stakeholder updates with the Project Manager
- Release criteria and defect status reviews with QA Leads and Developers
- Operational readiness and incident coordination with Support/Operations and Security Leads

### Lifecycle and Ownership
- Contributes during planning by defining the release path and deployment constraints.
- Owns release coordination and rollout/rollback readiness; Developers and QA provide technical readiness evidence, while the Project Manager coordinates the overall schedule and stakeholder decisions.
- Leads post-release verification and coordinates incident follow-up during release and retrospective activities.

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent production operations and customer support needs throughout the project lifecycle.

### Responsibilities
- Identify operational requirements, support impacts, and escalation paths
- Prepare runbooks, support documentation, and known-issue guidance
- Monitor production signals and communicate recurring customer issues
- Coordinate incident response and operational follow-up
- Provide production feedback to improve backlog and future releases

### Goals
- Keep services observable, supportable, and recoverable
- Reduce support burden and time to resolution
- Close the feedback loop between customers, operations, and delivery

### Typical Communication
- Operational requirements and customer feedback with Product Managers
- Observability, runbook, and fix coordination with Developers
- Release readiness and known-issue reviews with QA Leads and Release/Delivery Managers
- Status, risks, and escalation updates with Project Managers

### Lifecycle and Ownership
- Contributes operational needs and production feedback during initiation and planning.
- Owns support readiness, runbooks, and operational escalation coordination; Developers own fixes and observability implementation, while QA validates readiness and the Project Manager coordinates delivery impacts.
- Leads or supports production monitoring and incident follow-up, then contributes support trends to retrospectives and backlog prioritization.

---

## Security Leads

### Role Summary
Security Leads provide security requirements, threat-risk guidance, and validation ownership for relevant projects.

### Responsibilities
- Identify security risks and applicable requirements
- Review designs and implementations for security concerns
- Coordinate security testing and remediation
- Recommend security escalation actions and provide validation for release decisions
- Ensure sensitive incidents follow the security incident runbook

### Goals
- Prevent or reduce exploitable vulnerabilities
- Make security decisions and responsibilities explicit
- Improve resilience and incident response

### Typical Communication
- Security requirements and prioritization with Product Managers
- Threat modeling and remediation with Developers
- Security test coverage and evidence with QA Leads
- Risk escalation and release approval with Project Managers and Release/Delivery Managers

### Lifecycle and Ownership
- Defines security considerations and risks during initiation and planning.
- Owns security guidance and validation; Developers own remediation, QA owns applicable test execution, and Project or Sponsor leadership makes final delivery decisions based on documented risk.
- Participates in release risk reviews and incident retrospectives, and follows the organization-wide security incident process.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign personas based on project scope: for smaller projects, existing team members may cover one or more roles while preserving clear responsibility for decisions and handoffs.

