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

## QA Leads / Test Managers

### Role Summary
QA Leads / Test Managers own the quality strategy and coordinate evidence that features meet acceptance criteria before release.

### Responsibilities
- Define test strategies, coverage expectations, and quality entry and exit criteria
- Coordinate test planning, execution, and defect triage
- Identify quality risks and escalate unresolved release blockers
- Validate acceptance criteria with Product Managers and stakeholders
- Report release readiness and remaining quality risks

### Goals
- Prevent defects from reaching production
- Provide consistent, evidence-based release decisions
- Improve testability and defect feedback loops

### Typical Communication
- Test plans and quality reports
- Defect triage and release readiness reviews
- Acceptance discussions during planning and feature demonstrations

### Interactions with Existing Roles
- Partners with **Product Managers** to clarify acceptance criteria and customer impact.
- Works with **Developers** on testability, test coverage, and defect resolution.
- Supports **Project Managers** by identifying quality milestones, risks, and release blockers.
- Coordinates with stakeholders on acceptance decisions and known limitations.

### Decision Boundaries
The QA Lead owns the test strategy and quality evidence used for release decisions. Product Managers retain acceptance decisions, Project Managers retain delivery scope and schedule decisions, and unresolved quality blockers escalate to the team and Project Manager for a go/no-go recommendation.

### Project Lifecycle Involvement
QA Leads contribute test risks during initiation and planning, validate implementation and defects during execution, confirm release evidence before deployment, and support quality actions in retrospectives.

---

## Delivery Leads / Scrum Masters

### Role Summary
Delivery Leads / Scrum Masters improve team flow, facilitate delivery practices, and help remove impediments that affect commitments.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify, escalate, and help resolve delivery impediments
- Improve flow, predictability, and sustainable team practices
- Support capacity and backlog readiness discussions
- Follow up on retrospective improvements

### Goals
- Increase reliable delivery flow
- Reduce avoidable delays and recurring impediments
- Strengthen team ownership and continuous improvement

### Typical Communication
- Daily delivery ceremonies and backlog readiness reviews
- Impediment lists and flow metrics
- Retrospective action follow-up

### Interactions with Existing Roles
- Works with **Project Managers** on schedules, dependencies, and escalations.
- Partners with **Developers** on capacity, flow, and technical impediments.
- Supports **Product Managers** by ensuring backlog items are ready for delivery.
- Helps stakeholders understand team process and material delivery changes.

### Decision Boundaries
Delivery Leads own facilitation and process improvements. They do not decide scope or commitments; capacity constraints and unresolved cross-team impediments escalate to Project Managers and Product Managers for trade-off decisions.

### Project Lifecycle Involvement
Delivery Leads support kickoff and planning practices, facilitate progress and impediment resolution during execution, help coordinate release activities, and lead structured follow-up on retrospective actions.

---

## Release Managers / Deployment Owners

### Role Summary
Release Managers / Deployment Owners coordinate release readiness and accountable deployment activities across teams.

### Responsibilities
- Maintain release plans and deployment schedules
- Coordinate pre-release approvals and readiness checks
- Document rollback and mitigation plans
- Coordinate deployment execution and post-release verification
- Communicate release status to support and stakeholders

### Goals
- Make releases repeatable and low risk
- Ensure rollback and stakeholder communication plans are available
- Reduce coordination failures during deployment

### Typical Communication
- Release checklists and deployment plans
- Go/no-go meetings and status updates
- Release announcements and verification reports

### Interactions with Existing Roles
- Aligns with **Project Managers** and QA Leads on schedules and release readiness.
- Coordinates with **Developers** on deployment steps, validation, and rollback.
- Provides stakeholders and support teams with timely release information.
- Works with security and operations leads when releases require specialist approval or monitoring.

### Decision Boundaries
Release Managers own execution of the approved release plan and may stop or roll back a deployment when its documented checks fail. Release scope, final go/no-go approval, and stakeholder risk acceptance remain with the designated Project Manager, Product Manager, and approval authorities.

### Project Lifecycle Involvement
Release Managers contribute deployment considerations during planning, coordinate release rehearsals during execution, lead deployment and verification at release, and capture operational follow-up in retrospectives.

---

## Security Leads

### Role Summary
Security Leads establish security expectations and coordinate risk identification, remediation, and incident escalation.

### Responsibilities
- Define security requirements and review priorities
- Coordinate threat modeling and security assessments
- Track remediation plans and security exceptions
- Guide incident escalation and security communications
- Support secure implementation and release decisions

### Goals
- Reduce exploitable risk across project delivery
- Ensure security findings are resolved or explicitly accepted
- Improve the team's secure design practices

### Typical Communication
- Threat models and security risk reviews
- Findings, remediation plans, and exception records
- Security incident updates and post-incident actions

### Interactions with Existing Roles
- Works with **Developers** on secure design, implementation, and remediation.
- Partners with QA Leads on security testing and release evidence.
- Advises **Project Managers** on risks, deadlines, and escalation paths.
- Coordinates with **Product Managers** on trade-offs and with stakeholders on required approvals.

### Decision Boundaries
Security Leads determine security review scope and recommended mitigations. Product Managers own product trade-offs, Project Managers own schedule impacts, and risk acceptance or exceptions follow the organization's documented approval path.

### Project Lifecycle Involvement
Security Leads identify risks during initiation and planning, review implementation and findings during execution, confirm security readiness at release, and guide incident and remediation actions in retrospectives.

---

## SRE / Operations Leads

### Role Summary
SRE / Operations Leads ensure projects have the reliability, observability, and operational support needed for production use.

### Responsibilities
- Define service-level objectives and operational readiness criteria
- Coordinate monitoring, alerting, capacity planning, and runbooks
- Participate in incident response and operational risk reviews
- Validate support readiness and ownership before launch
- Track reliability improvements and recurring incidents

### Goals
- Improve availability and recovery time
- Make operational risks visible before release
- Create sustainable ownership after deployment

### Typical Communication
- Operational readiness reviews
- Dashboards, service objectives, and incident reports
- Runbooks and post-incident action items

### Interactions with Existing Roles
- Partners with **Developers** and QA Leads on observability and operational acceptance.
- Advises **Project Managers** and **Product Managers** on reliability risks and prioritization.
- Coordinates incident response and communications with stakeholders.
- Supports Release Managers with deployment monitoring and rollback readiness.

### Decision Boundaries
SRE / Operations Leads own operational readiness criteria and incident technical response. Scope and feature trade-offs remain with Product Managers, delivery sequencing remains with Project Managers, and critical production risk escalation follows the incident authority established for the project.

### Project Lifecycle Involvement
SRE / Operations Leads assess operational needs during initiation and planning, implement and validate observability during execution, monitor release health, and own reliability follow-up from retrospectives and incidents.

---

## UX / Product Designers

### Role Summary
UX / Product Designers represent users by defining, testing, and validating usable and consistent product experiences.

### Responsibilities
- Conduct or synthesize user research
- Create interaction designs, prototypes, and design specifications
- Validate usability and accessibility
- Maintain design patterns and consistency
- Incorporate feedback and design metrics into iteration decisions

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or unvalidated experiences
- Align implementation with user and business needs

### Typical Communication
- Research findings and design critiques
- Wireframes, prototypes, and design specifications
- Usability reviews and implementation check-ins

### Interactions with Existing Roles
- Collaborates with **Product Managers** on user needs, outcomes, and scope trade-offs.
- Works with **Developers** on feasible implementation and design quality.
- Partners with QA Leads on experience and accessibility acceptance.
- Incorporates stakeholder and customer feedback into design decisions.

### Decision Boundaries
UX / Product Designers own interaction and visual design within agreed product direction. Scope and outcome priorities remain with Product Managers, implementation feasibility remains a collaborative decision with Developers, and unresolved customer or policy constraints escalate to stakeholders.

### Project Lifecycle Involvement
UX / Product Designers conduct discovery during initiation and planning, refine and validate designs during execution, verify the released experience, and apply findings to retrospectives and future iterations.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes are measured and ensure teams use reliable evidence for decisions.

### Responsibilities
- Define measurement plans and success metrics
- Validate analytics requirements and data quality
- Build or review reporting for outcomes and operational signals
- Analyze experiments and product changes
- Communicate evidence, uncertainty, and recommendations

### Goals
- Make outcomes measurable and comparable
- Increase trust in project metrics
- Improve decisions through timely, relevant analysis

### Typical Communication
- Measurement plans and dashboards
- Experiment analyses and metric reviews
- Data quality findings and decision briefs

### Interactions with Existing Roles
- Partners with **Product Managers** to define success metrics and validate outcomes.
- Works with **Developers** to instrument features and resolve data gaps.
- Supports **Project Managers** by defining measurable milestones and reporting signals.
- Shares findings with stakeholders and recommends follow-up based on evidence.

### Decision Boundaries
Data / Analytics Leads own measurement validity and analytical interpretation. Product Managers own success criteria and outcome decisions, Project Managers own reporting milestones, and data changes that affect scope or delivery escalate for joint review.

### Project Lifecycle Involvement
Data / Analytics Leads define measurement plans during initiation and planning, validate instrumentation during execution, support release and adoption reporting, and contribute evidence-based actions to retrospectives.

---

## Customer Support / Customer Success Leads

### Role Summary
Customer Support / Customer Success Leads bring customer feedback and operational support needs into project planning and delivery.

### Responsibilities
- Represent recurring customer needs and support concerns
- Prepare and maintain help, training, and support materials
- Collect and summarize customer feedback and adoption issues
- Coordinate customer communication for incidents and releases
- Identify trends that should influence the roadmap

### Goals
- Improve the customer's experience during delivery and adoption
- Reduce avoidable support demand
- Ensure customer-impacting issues reach the right decision makers

### Typical Communication
- Customer feedback summaries and support trend reports
- Training and release readiness reviews
- Incident and release communications

### Interactions with Existing Roles
- Advises **Product Managers** and UX / Product Designers on customer needs and usability issues.
- Helps QA Leads identify common support scenarios and acceptance expectations.
- Coordinates with **Project Managers** and Release Managers on release communications and readiness.
- Escalates customer-impacting risks to stakeholders and operations leads.

### Decision Boundaries
Customer Support / Customer Success Leads own customer-facing readiness content and feedback prioritization recommendations. Product Managers decide roadmap and scope, Release Managers coordinate release communications, and service-impact decisions escalate to operations and stakeholder approval paths.

### Project Lifecycle Involvement
Customer-facing leads contribute customer needs during initiation and planning, prepare support materials and validate scenarios during execution, support adoption and incident communication at release, and provide feedback for retrospectives.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

