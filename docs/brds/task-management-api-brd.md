---
title: "Business Requirements Document: Task Management API"
description: "BRD for the Task Management API initiative, a lightweight RESTful task tracking service with a web-based front end for the Contoso internal tools portfolio."
author: "Sarah Chen, Senior Business Analyst"
ms.date: 2026-04-17
ms.topic: reference
---

## Executive Summary

Contoso Ltd. currently relies on a patchwork of spreadsheets, email threads, and sticky notes for day-to-day task tracking across its engineering and operations teams. This fragmented approach has led to missed deadlines, duplicated effort, and limited visibility into workload distribution.

The Task Management API initiative delivers a centralized, web-accessible task tracking service that enables individuals and small teams to create, organize, prioritize, and complete work items through a clean browser interface backed by a RESTful API. The solution replaces ad-hoc tracking methods with a single, lightweight application that any team member can access without additional software installation.

## Business Context and Background

### Current State

Contoso's 120-person engineering organization spans four product teams. Each team independently manages task tracking using a mix of personal tools:

- Approximately 60% of engineers use personal spreadsheets or text files
- 25% rely on email-based reminders and threads
- 15% use various free-tier SaaS tools with no organizational oversight

A recent internal survey (Q1 2026, n=94 respondents) revealed that 72% of engineers spend more than 30 minutes per week searching for task status information across these fragmented sources. The absence of a shared system also prevents managers from understanding team workload distribution without scheduling dedicated status meetings.

### Strategic Alignment

This initiative supports Contoso's FY2026 Operational Excellence pillar, specifically Objective 3.2: "Reduce friction in daily engineering workflows by consolidating common tooling." The Chief Technology Officer, Marcus Rivera, identified internal tools modernization as a top-three priority during the Q4 2025 leadership offsite.

### Regulatory and Compliance Context

No regulatory requirements directly govern this initiative. Standard Contoso data handling policies apply, as the application handles only internal task metadata (no customer data, no PII beyond the implicit association of tasks with authenticated users in future phases).

## Problem Statement and Business Drivers

### Problem Statement

Engineering teams at Contoso lack a unified, lightweight task tracking tool, resulting in lost productivity, missed deadlines, and an inability to assess workload distribution at the team level.

### Business Drivers

1. Productivity loss: Engineers collectively spend an estimated 240 person-hours per month on task status discovery and manual tracking overhead.
2. Missed commitments: The Q1 2026 retrospective identified 14 instances where deliverables slipped because task ownership or status was unclear.
3. Management visibility gap: Team leads currently schedule 2-3 weekly sync meetings solely to gather status updates, consuming approximately 80 person-hours per month across the organization.
4. Tool sprawl risk: Uncoordinated adoption of external SaaS tools creates data fragmentation and potential security exposure from ungoverned third-party accounts.

## Business Objectives and Success Metrics

### Objectives

| ID | Objective | Linked Driver |
|----|-----------|---------------|
| OBJ-001 | Provide a centralized task management capability accessible via web browser | Drivers 1, 4 |
| OBJ-002 | Enable task creation, retrieval, modification, and removal through a programmatic API | Driver 1 |
| OBJ-003 | Allow users to prioritize and organize tasks by urgency and due date | Driver 2 |
| OBJ-004 | Deliver a responsive, intuitive front-end experience requiring zero training | Driver 3 |

### Success Metrics

| KPI | Baseline | Target | Timeframe | Measurement Method |
|-----|----------|--------|-----------|--------------------|
| Weekly time spent on task status discovery per engineer | 30 min | 10 min | 8 weeks post-launch | Follow-up survey |
| Adoption rate among engineering staff | 0% | 70% | 12 weeks post-launch | Unique active users / total engineering headcount |
| Missed-deadline incidents per quarter | 14 | 5 or fewer | First full quarter post-launch | Retrospective tracking |
| Status-only meetings per team per week | 2.5 avg | 1 or fewer | 8 weeks post-launch | Calendar audit |

## Stakeholders and Roles

| Name | Role | Responsibility | Interest Level |
|------|------|----------------|----------------|
| Marcus Rivera | CTO / Executive Sponsor | Budget approval, strategic alignment, go/no-go decisions | High |
| Sarah Chen | Senior Business Analyst | Requirements gathering, BRD ownership, stakeholder coordination | High |
| David Park | Engineering Manager, Platform Team | Technical delivery oversight, resource allocation | High |
| Priya Sharma | Lead Developer | Architecture decisions, implementation leadership | High |
| Elena Vasquez | QA Lead | Test strategy, acceptance testing, quality sign-off | Medium |
| James Okonkwo | UX Designer | Front-end design review, usability validation | Medium |
| Aisha Patel | Director of Engineering | Cross-team adoption champion, change management | Medium |
| Tom Nakamura | DevOps Engineer | Deployment pipeline, environment management | Low |

## Scope

### In Scope

| Area | Description |
|------|-------------|
| RESTful API | A .NET-based web API exposing CRUD operations for task items over HTTP |
| Task data model | Tasks with title, optional description, completion status, creation timestamp, optional due date, and priority level (Low, Medium, High) |
| Web front end | A single-page HTML interface for creating, viewing, completing, and deleting tasks, served as static content from the API host |
| API documentation | Auto-generated OpenAPI specification available in development environments |
| In-memory data storage | An in-memory database suitable for demonstration, prototyping, and hands-on lab scenarios |
| Priority-based display | Tasks displayed sorted by priority (High to Low) in the web interface |

### Out of Scope

| Area | Rationale |
|------|-----------|
| User authentication and authorization | Planned for Phase 2; current scope targets single-user or trusted-network scenarios |
| Persistent database storage | In-memory storage meets the needs of the initial release; durable storage is a Phase 2 enhancement |
| Multi-user collaboration features | Deferred until authentication is in place |
| Mobile-native applications | The responsive web interface satisfies mobile access needs for this phase |
| Notification and alerting system | Low priority based on stakeholder feedback; reassess in Phase 2 |
| Reporting and analytics dashboards | Requires persistent storage and authentication; planned for Phase 3 |
| Cloud deployment infrastructure | Deployment topology is a separate operational concern addressed outside this BRD |

### Assumptions

1. Users access the application from modern web browsers (Chrome, Edge, Firefox, Safari current and previous major versions).
2. The development team has access to .NET 10 SDK and tooling.
3. The in-memory storage approach is acceptable for the initial release, with the understanding that data does not persist across application restarts.
4. The API will operate within a trusted network environment for this phase, removing the immediate need for authentication.

### Constraints

1. The solution must use .NET 10 and ASP.NET Core minimal APIs to align with Contoso's platform standardization initiative.
2. The front end must not require a separate build toolchain; it must be deployable as static files served by the API host.
3. The initial release timeline is four weeks from BRD approval to deployment readiness.
4. No additional infrastructure procurement budget is allocated; the solution must run on existing developer workstations or shared development servers.

### Dependencies

1. .NET 10 SDK availability on development machines.
2. Entity Framework Core InMemory provider compatibility with .NET 10.
3. Pico CSS CDN availability for front-end styling (graceful degradation acceptable if unavailable).

## Business Requirements

### Task Lifecycle Management

| ID | Requirement | Linked Objective | Priority | Acceptance Criteria |
|----|-------------|------------------|----------|---------------------|
| BR-001 | The system shall allow users to create a new task by providing a title, with optional description, priority, and due date | OBJ-001, OBJ-002 | High | A task created via the API or web form appears in the task list with correct field values and a system-generated creation timestamp |
| BR-002 | The system shall allow users to view all existing tasks in a single list | OBJ-001, OBJ-004 | High | The API returns all tasks, and the web interface renders them sorted by priority descending |
| BR-003 | The system shall allow users to view a single task by its identifier | OBJ-002 | Medium | A GET request with a valid task ID returns the complete task record; an invalid ID returns a 404 response |
| BR-004 | The system shall allow users to update any editable field of an existing task | OBJ-002, OBJ-003 | High | After an update operation, subsequent retrieval of the task reflects the changed values |
| BR-005 | The system shall allow users to delete a task permanently | OBJ-002 | Medium | After deletion, the task no longer appears in the task list or is retrievable by ID |
| BR-006 | The system shall allow users to mark a task as completed or revert it to incomplete | OBJ-001, OBJ-003 | High | Toggling completion status updates the task record and the web interface reflects the change immediately |

### Task Data Structure

| ID | Requirement | Linked Objective | Priority | Acceptance Criteria |
|----|-------------|------------------|----------|---------------------|
| BR-007 | Each task shall have a system-generated unique integer identifier | OBJ-002 | High | Task IDs are unique, assigned automatically, and never reused within a session |
| BR-008 | Each task shall require a non-empty title | OBJ-001 | High | The system rejects task creation or update requests with missing or empty titles |
| BR-009 | Each task shall support an optional free-text description | OBJ-001 | Medium | Tasks can be created and updated with or without a description |
| BR-010 | Each task shall track a completion status (completed or not completed), defaulting to not completed | OBJ-001, OBJ-003 | High | New tasks are created with completion status set to false |
| BR-011 | Each task shall record its creation timestamp automatically | OBJ-001 | Medium | The creation timestamp is set to the current UTC time at creation and is not modifiable by the user |
| BR-012 | Each task shall support an optional due date | OBJ-003 | Medium | Tasks can be created and displayed with or without a due date |
| BR-013 | Each task shall have a priority level of Low, Medium, or High, defaulting to Medium | OBJ-003 | High | New tasks without an explicit priority are assigned Medium; the web interface renders visual indicators for each level |

### API Design

| ID | Requirement | Linked Objective | Priority | Acceptance Criteria |
|----|-------------|------------------|----------|---------------------|
| BR-014 | The API shall expose task operations under a consistent resource path (`/api/tasks`) | OBJ-002 | High | All task endpoints use the `/api/tasks` base path with standard HTTP methods |
| BR-015 | The API shall use standard HTTP methods: GET for retrieval, POST for creation, PUT for updates, DELETE for removal | OBJ-002 | High | Each operation maps to the expected HTTP method and returns appropriate status codes (200, 201, 204, 404) |
| BR-016 | The API shall accept and return data in JSON format | OBJ-002 | High | Request and response bodies use `application/json` content type |
| BR-017 | The API shall provide an auto-generated OpenAPI specification in development environments | OBJ-002 | Low | The OpenAPI endpoint is accessible when the application runs in Development mode |

### Web Interface

| ID | Requirement | Linked Objective | Priority | Acceptance Criteria |
|----|-------------|------------------|----------|---------------------|
| BR-018 | The web interface shall provide a form for creating tasks with fields for title, description, priority, and due date | OBJ-001, OBJ-004 | High | The form validates that title is provided and submits task data to the API |
| BR-019 | The web interface shall display all tasks in a list sorted by priority (highest first) | OBJ-003, OBJ-004 | High | Tasks render in descending priority order with visual priority indicators (color-coded left borders) |
| BR-020 | The web interface shall provide controls to mark a task as completed or revert it | OBJ-004 | High | A "Done" button toggles to "Undo" when a task is completed; completed tasks display with strikethrough styling |
| BR-021 | The web interface shall provide a control to delete a task | OBJ-004 | Medium | A "Delete" button removes the task and refreshes the list |
| BR-022 | The web interface shall display task metadata including priority label, creation date, due date (when set), and completion status | OBJ-004 | Medium | Each task card shows the priority label, formatted creation date, due date if present, and a completion checkmark when applicable |
| BR-023 | The web interface shall be responsive and usable on both desktop and mobile screen sizes | OBJ-004 | Medium | The interface renders correctly on viewports from 320px to 1920px wide without horizontal scrolling |
| BR-024 | The web interface shall be served as static content from the same host as the API, requiring no separate web server | OBJ-001 | High | The `index.html` and associated assets are served via ASP.NET Core static file middleware |

### Technical Platform

| ID | Requirement | Linked Objective | Priority | Acceptance Criteria |
|----|-------------|------------------|----------|---------------------|
| BR-025 | The solution shall be built on .NET 10 using ASP.NET Core minimal API patterns | OBJ-002 | High | The project targets `net10.0` and uses top-level statements with `MapGet`, `MapPost`, `MapPut`, `MapDelete` |
| BR-026 | The solution shall use Entity Framework Core with an in-memory database provider for data storage | OBJ-001 | High | The application configures `UseInMemoryDatabase` and operates without external database infrastructure |
| BR-027 | The web front end shall use a classless CSS framework for styling without requiring a build toolchain | OBJ-004 | Medium | The front end references Pico CSS via CDN and achieves a clean, accessible appearance without custom CSS preprocessing |

## Current and Future Business Processes

### Current Process (As-Is)

1. Engineer identifies a task or receives one informally (email, chat, verbal).
2. Engineer records the task in a personal tracking tool (spreadsheet, text file, sticky note).
3. Engineer works on tasks in self-determined priority order.
4. Manager schedules a synchronous meeting to collect status updates from each team member.
5. Manager manually compiles status across the team, often in a separate spreadsheet.
6. Missed or forgotten tasks surface during retrospectives or when deadlines pass.

### Future Process (To-Be)

1. Engineer opens the Task Management web interface in their browser.
2. Engineer creates a task with a title, optional description, priority, and due date.
3. The system assigns an ID and records the creation timestamp automatically.
4. Engineer views all tasks sorted by priority, identifying the highest-priority items at a glance.
5. Engineer marks tasks as completed upon finishing; the interface reflects the change immediately.
6. Manager views the task list to understand current workload without scheduling a meeting.
7. Overdue or high-priority items are visible through due date and priority indicators.

## Data and Reporting Requirements

### Data Entities

| Entity | Fields | Storage | Retention |
|--------|--------|---------|-----------|
| TaskItem | Id (int, auto-generated), Title (string, required), Description (string, optional), IsCompleted (bool, default false), CreatedAt (DateTime, auto-set UTC), DueDate (DateTime, optional), Priority (enum: Low=0, Medium=1, High=2, default Medium) | In-memory database | Session lifetime (data resets on application restart) |

### Reporting

No formal reporting capabilities are included in this phase. The task list API endpoint (`GET /api/tasks`) serves as the primary data retrieval mechanism. Reporting and analytics are planned for Phase 3, contingent on persistent storage (Phase 2).

## Benefits and High-Level Economics

### Quantitative Benefits

| Benefit | Calculation | Annual Value |
|---------|-------------|--------------|
| Reduced task-tracking overhead | 120 engineers x 20 min saved/week x 50 weeks x $75/hr blended rate | $150,000 |
| Reduced status meetings | 4 teams x 1.5 fewer meetings/week x 4 attendees x 30 min x 50 weeks x $85/hr avg manager rate | $51,000 |
| Reduced missed-deadline rework | 9 fewer incidents/quarter x 8 hrs avg rework x $75/hr x 4 quarters | $21,600 |
| Total estimated annual benefit | | $222,600 |

### Qualitative Benefits

- Improved engineering satisfaction through reduced administrative friction
- Better workload visibility for managers without disruptive meetings
- Foundation for future collaboration and reporting capabilities (Phases 2 and 3)
- Reduced security risk from consolidating away from ungoverned third-party SaaS tools

### Investment Estimate

| Cost Category | Estimate | Notes |
|---------------|----------|-------|
| Development effort | 160 person-hours | 1 lead developer + 1 supporting developer over 4 weeks |
| QA and testing | 40 person-hours | Functional testing, cross-browser validation |
| UX review | 16 person-hours | Interface design review and usability feedback |
| Infrastructure | $0 | Runs on existing development infrastructure; no new procurement |
| Total investment | 216 person-hours (~$17,280 at $80/hr blended rate) | |

### Return on Investment

Estimated ROI: First-year net benefit of approximately $205,000 (annual benefit of $222,600 minus one-time investment of $17,280), yielding an ROI of approximately 1,188%. Payback period is less than one month after deployment.

## Risk Assessment

| ID | Risk | Likelihood | Impact | Mitigation |
|----|------|------------|--------|------------|
| R-001 | In-memory storage causes data loss if the application restarts unexpectedly | High | Medium | Document the limitation clearly; prioritize persistent storage in Phase 2 |
| R-002 | Lack of authentication allows unintended access in non-trusted networks | Medium | High | Deploy only within trusted network segments; prioritize authentication in Phase 2 |
| R-003 | Low adoption if the interface does not meet user expectations | Medium | Medium | Conduct usability review with 3-5 target users before launch; iterate on feedback |
| R-004 | CDN dependency for Pico CSS causes styling failures if CDN is unavailable | Low | Low | Application remains functional without CSS; consider bundling CSS locally as a fallback |

## Glossary

| Term | Definition |
|------|------------|
| CRUD | Create, Read, Update, Delete: the four basic data operations |
| Minimal API | An ASP.NET Core pattern for building HTTP APIs with minimal boilerplate using top-level statements and lambda-based route handlers |
| In-memory database | A database engine that stores data in application memory rather than on disk; data is lost when the application stops |
| OpenAPI | A specification standard for describing RESTful APIs, enabling auto-generated documentation and client tooling |
| Pico CSS | A classless CSS framework that styles semantic HTML elements without requiring custom class names |

## Approval

| Role | Name | Date | Status |
|------|------|------|--------|
| Executive Sponsor | Marcus Rivera | | Pending |
| Business Analyst | Sarah Chen | | Pending |
| Engineering Manager | David Park | | Pending |
| QA Lead | Elena Vasquez | | Pending |
