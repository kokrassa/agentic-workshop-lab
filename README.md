---
title: "Hands-On Lab: Building a Task Management API with HVE RPI"
description: "Self-paced workshop guide demonstrating the Research, Plan, Implement workflow of Hyper Velocity Engineering (HVE) to build a C# ASP.NET Core Task Management API from a Business Requirements Document."
author: Microsoft
ms.date: 2026-04-17
ms.topic: tutorial
keywords:
  - hve
  - rpi
  - workshop
  - hands-on lab
  - task management
  - copilot agents
estimated_reading_time: 45
---

## Workshop Overview

| Detail        | Value                                                                     |
|---------------|---------------------------------------------------------------------------|
| Duration      | ~45 minutes                                                               |
| Audience      | Developers familiar with C# and ASP.NET Core                             |
| Difficulty    | Beginner                                                                  |
| Goal          | Build a complete Task Management API using the HVE RPI workflow           |
| Starting point| Empty repository containing only a Business Requirements Document (BRD)   |
| End result    | A working C# ASP.NET Core minimal API with CRUD endpoints, in-memory storage, and an HTML frontend |

This hands-on lab walks you through the three phases of the HVE **RPI workflow** (Research, Plan, Implement) to build a Task Management API from scratch. You will start with nothing but a Business Requirements Document and let HVE agents guide each phase, producing auditable artifacts along the way.

### What You Will Learn

* How to use the HVE Research agent to evaluate technology options before writing code
* How to use the HVE Plan agent to create phased, file-level implementation specifications
* How to use the HVE Implement agent to generate production-quality code from a plan
* How to use the HVE Review agent to validate implementation quality
* How the RPI artifact chain creates a fully auditable development trail

### What You Will Build

A RESTful Task Management API built on .NET 10 and ASP.NET Core minimal APIs that includes:

* CRUD endpoints under `/api/tasks` for managing task items
* An Entity Framework Core in-memory database for storage
* A single-page HTML frontend styled with Pico CSS
* Priority levels (Low, Medium, High), due dates, and completion tracking

## Prerequisites

Before starting the lab, verify that you have the following installed and configured.

### Required Software

| Software                     | Minimum Version | Verification Command         |
|------------------------------|-----------------|------------------------------|
| VS Code                     | 1.106.1         | `code --version`             |
| .NET SDK                    | 10.0            | `dotnet --version`           |
| Git                         | 2.39+           | `git --version`              |
| GitHub Copilot (extension)  | Latest          | Check VS Code Extensions panel |

### Required VS Code Extensions

| Extension                        | Extension ID                               |
|----------------------------------|--------------------------------------------|
| GitHub Copilot                   | `GitHub.copilot`                           |
| GitHub Copilot Chat              | `GitHub.copilot-chat`                      |
| HVE Core All-in-One             | `ise-hve-essentials.hve-core-all`          |
| C# Dev Kit                      | `ms-dotnettools.csdevkit`                  |

> [!TIP]
> You can install the HVE extension from the VS Code Marketplace by searching for "HVE Core" or by running `code --install-extension ise-hve-essentials.hve-core-all` from your terminal.

### Verify Your Environment

Open a terminal and confirm the .NET SDK is available:

```bash
dotnet --version
```

The output should show `10.0.x` or later.

## Lab Setup: Prepare the Empty Repository

This section creates the starting state for the lab: an empty Git repository containing only the Business Requirements Document.

### Step 1: Create the Workspace Folder

Create a new, empty folder and open it in VS Code:

```bash
mkdir task-management-lab
cd task-management-lab
git init
code .
```

### Step 2: Add the Business Requirements Document

Create the folder structure and add the BRD file:

```text
task-management-lab/
└── docs/
    └── brds/
        └── task-management-api-brd.md
```

Copy the provided BRD file (`task-management-api-brd.md`) into the `docs/brds/` directory. This document describes the Contoso Task Management API requirements: CRUD endpoints, task data model, priority levels, in-memory storage, and an HTML frontend.

> [!IMPORTANT]
> The BRD is the only file in the repository at this point. Do not create any source code files, project files, or other artifacts. The RPI agents will produce everything from scratch.

### Step 3: Commit the Initial State

```bash
git add .
git commit -m "docs: add task management API business requirements document"
```

### Step 4: Confirm Extension Activation

Open the Copilot Chat panel (`Ctrl+Shift+I`) and verify that HVE prompts are available. Type `/` in the chat input and confirm you see entries such as `/task-research`, `/task-plan`, and `/task-implement` in the autocomplete list.

You are now ready to begin the RPI workflow.

---

## Phase 1: Research (~10 minutes)

The Research phase evaluates technology options, identifies constraints, and produces an evidence-based recommendation document. This ensures you do not commit to an approach without exploring alternatives first.

### What This Phase Produces

* A research document in `.copilot-tracking/research/` containing scope analysis, technology evaluation with alternatives, the recommended approach, and follow-up research topics

### Step 1.1: Launch the Research Agent

Open Copilot Chat and enter the following prompt. Attach the BRD file (`docs/brds/task-management-api-brd.md`) to the chat context before submitting:

```text
/task-research topic=design a REST API task management service with C# ASP.NET Core, including CRUD endpoints, in-memory storage, and a simple HTML frontend
```

> [!NOTE]
> Attaching the BRD gives the research agent access to the full business requirements, constraints, and acceptance criteria. This produces a more targeted research output than a topic description alone.

The research agent will analyze the BRD, evaluate technology approaches (minimal APIs vs. controllers, EF Core InMemory vs. alternatives, CSS framework options), and generate a research document.

### Step 1.2: Review the Research Document

Once the agent completes, open the generated file in `.copilot-tracking/research/`. Review the following sections:

| Section                  | What to Look For                                                        |
|--------------------------|-------------------------------------------------------------------------|
| Scope Analysis           | Confirms understanding of CRUD operations, task data model, and HTML UI |
| Technology Evaluation    | Compares at least two approaches for API style, storage, and frontend   |
| Selected Approach        | Justifies the chosen stack with rationale tied to BRD constraints       |
| Follow-Up Research       | Identifies areas deferred to future phases (auth, persistence)          |

> [!TIP]
> If the research output misses key BRD requirements, you can re-run the prompt with additional context. Use `/clear` first to reset the chat window.

### Step 1.3: Commit the Research Artifact

```bash
git add .copilot-tracking/
git commit -m "docs: add task management API research document"
```

---

## Phase 2: Plan (~5 minutes)

The Plan phase consumes the research output and produces a phased implementation plan with file-level specifications, success criteria, and dependency tracking.

### What This Phase Produces

* An implementation plan in `.copilot-tracking/plans/`
* Implementation details with file-level specifications in `.copilot-tracking/details/`
* A planning log that tracks discrepancies between research and plan in `.copilot-tracking/plans/logs/`

### Step 2.1: Launch the Plan Agent

Clear the chat context with `/clear`. Attach the research document generated in Phase 1, then enter:

```text
/task-plan Prepare the implementation plan for a REST API task management service with a simple HTML frontend based on the attached research
```

The plan agent reads the research findings, structures the work into ordered phases, and produces file-level specifications for each source file.

### Step 2.2: Review the Plan

Open the generated plan files and verify the following:

| Artifact             | What to Look For                                                              |
|----------------------|-------------------------------------------------------------------------------|
| Implementation Plan  | Ordered phases with clear boundaries (project setup, models, data, API, UI)   |
| Implementation Details | File paths, class names, method signatures, and expected behaviors per file  |
| Planning Log         | Any discrepancies between research recommendations and plan decisions noted   |

The plan should include the following implementation areas at minimum:

* .NET project creation targeting `net10.0` with the `Microsoft.EntityFrameworkCore.InMemory` package
* `TaskItem` model with Id, Title, Description, IsCompleted, CreatedAt, DueDate, and Priority fields
* `Priority` enum (Low, Medium, High)
* `TaskDb` DbContext with a `Tasks` DbSet
* `Program.cs` with minimal API endpoints mapped under `/api/tasks`
* `wwwroot/index.html` with a task creation form and task list display

> [!NOTE]
> The plan may include parallelization markers indicating which phases can execute concurrently. For this lab, you will execute them sequentially through the implement agent.

### Step 2.3: Commit the Plan Artifacts

```bash
git add .copilot-tracking/
git commit -m "docs: add task management API implementation plan"
```

---

## Phase 3: Implement (~10 minutes)

The Implement phase executes the plan phase by phase, creating source files and applying coding standards from HVE instruction files automatically. Every file created or modified is tracked in a changes log.

### What This Phase Produces

* All source code files for the Task Management API
* A changes log in `.copilot-tracking/changes/` tracking every file operation

### Step 3.1: Launch the Implement Agent

Clear the chat context with `/clear`. Attach the implementation plan generated in Phase 2, then enter:

```text
/task-implement Implement the attached plan for creating a REST API task management service with a simple HTML frontend
```

The implement agent reads the plan and begins creating files in order. Watch the workspace explorer as files appear.

### Step 3.2: Monitor Implementation Progress

As the agent works, observe the following files being created:

| File                               | Purpose                                                    |
|------------------------------------|------------------------------------------------------------|
| `TaskManagementApi.csproj`         | .NET 10 project file with EF Core InMemory package         |
| `Models/TaskItem.cs`               | Task entity with properties and Priority enum              |
| `Data/TaskDb.cs`                   | EF Core DbContext for in-memory storage                    |
| `Program.cs`                       | Minimal API with CRUD route handlers                       |
| `wwwroot/index.html`              | HTML frontend with task form and list                      |
| `Properties/launchSettings.json`  | Development server configuration                          |
| `appsettings.json`                | Application configuration                                 |
| `appsettings.Development.json`    | Development-specific configuration                        |

The changes log in `.copilot-tracking/changes/` updates progressively as each file is created.

### Step 3.3: Verify the Build

Once implementation completes, build the project to confirm it compiles:

```bash
cd TaskManagementApi
dotnet build
```

A successful build confirms the generated code is syntactically correct and all dependencies resolve.

### Step 3.4: Run the Application

Start the application and verify it works:

```bash
dotnet run
```

Open `http://localhost:5094` in your browser. You should see the Task Management interface with:

* A "Create Task" form with fields for title, description, priority, and due date
* An empty task list with the message "No tasks yet. Create one above!"

Try creating a task, marking it as completed, and deleting it to verify all CRUD operations work through the UI.

### Step 3.5: Commit the Implementation

Stop the running application (`Ctrl+C`), then commit:

```bash
cd ..
git add .
git commit -m "feat: add task management API with CRUD endpoints and HTML frontend"
```

---

## Phase 4: Review (~8 minutes)

The Review phase performs multi-layer validation across code quality, plan compliance, security considerations, and test coverage. It catches issues before they reach a pull request.

### What This Phase Produces

* Review findings in `.copilot-tracking/reviews/` with severity-graded recommendations

### Step 4.1: Launch the Review Agent

Clear the chat context with `/clear`. Attach the changes log from `.copilot-tracking/changes/`, then enter:

```text
/task-review
```

The review agent examines the implemented code against the plan specifications and coding standards.

### Step 4.2: Review the Findings

Open the review output and examine the findings. Each finding is categorized by severity:

| Severity   | Meaning                                                 |
|------------|---------------------------------------------------------|
| Critical   | Must be fixed before merging; functional or security defect |
| Warning    | Should be addressed; potential quality or maintainability issue |
| Info       | Suggestion for improvement; not blocking                |

Common findings for this codebase may include:

* Missing input validation on the title field (the API should reject empty titles per BR-008)
* No error handling for malformed JSON request bodies
* Test coverage recommendations
* Documentation suggestions

### Step 4.3: Commit the Review Artifacts

```bash
git add .copilot-tracking/
git commit -m "docs: add implementation review findings"
```

---

## Phase 5: Finalize (~2 minutes)

Generate a commit message and pull request description from the implementation artifacts.

### Step 5.1: Generate a Commit Message

Enter the following in Copilot Chat:

```text
/git-commit
```

The commit agent reads the `commit-message.instructions.md` and produces a conventional commit message based on the changes made.

### Step 5.2: Generate a Pull Request Description

Enter the following in Copilot Chat:

```text
/pull-request
```

The PR agent builds a structured description from the diffs and tracking artifacts, including what changed, why, and how to verify it.

---

## Verify Your Results

After completing all phases, your repository should contain the following structure:

```text
task-management-lab/
├── .copilot-tracking/
│   ├── research/          # Phase 1 output
│   ├── plans/             # Phase 2 output (plan + log)
│   ├── details/           # Phase 2 output (file specs)
│   ├── changes/           # Phase 3 output (change log)
│   └── reviews/           # Phase 4 output (findings)
├── docs/
│   └── brds/
│       └── task-management-api-brd.md
└── TaskManagementApi/
    ├── TaskManagementApi.csproj
    ├── Program.cs
    ├── appsettings.json
    ├── appsettings.Development.json
    ├── Data/
    │   └── TaskDb.cs
    ├── Models/
    │   └── TaskItem.cs
    ├── Properties/
    │   └── launchSettings.json
    └── wwwroot/
        └── index.html
```

### API Endpoints

| Method   | Path             | Description                  | Success Code |
|----------|------------------|------------------------------|--------------|
| `GET`    | `/api/tasks`     | Retrieve all tasks           | 200          |
| `GET`    | `/api/tasks/{id}`| Retrieve a single task by ID | 200 / 404    |
| `POST`   | `/api/tasks`     | Create a new task            | 201          |
| `PUT`    | `/api/tasks/{id}`| Update an existing task      | 204 / 404    |
| `DELETE` | `/api/tasks/{id}`| Delete a task                | 204 / 404    |

### Quick Smoke Test

With the application running, execute these commands to verify API functionality:

```bash
# Create a task
curl -X POST http://localhost:5094/api/tasks -H "Content-Type: application/json" -d "{\"title\":\"Lab complete\",\"priority\":2}"

# List all tasks
curl http://localhost:5094/api/tasks
```

---

## RPI Artifact Summary

Every phase of the RPI workflow produces auditable, version-controlled artifacts. This table summarizes the full artifact chain:

| Phase     | Artifact             | Location                             | Purpose                     |
|-----------|----------------------|--------------------------------------|-----------------------------|
| Research  | Research document    | `.copilot-tracking/research/`        | Technology evaluation       |
| Plan      | Implementation plan  | `.copilot-tracking/plans/`           | Phased implementation steps |
| Plan      | Implementation details | `.copilot-tracking/details/`       | File-level specifications   |
| Plan      | Planning log         | `.copilot-tracking/plans/logs/`      | Discrepancy tracking        |
| Implement | Changes log          | `.copilot-tracking/changes/`         | File operation audit trail  |
| Review    | Review findings      | `.copilot-tracking/reviews/`         | Quality validation          |

---

## Troubleshooting

| Situation                              | Resolution                                                                                    |
|----------------------------------------|-----------------------------------------------------------------------------------------------|
| Agent produces unexpected output       | Clear context with `/clear` and re-run the prompt with the correct file attached              |
| HVE prompts not appearing in chat      | Verify the HVE Core extension is installed and enabled; restart VS Code                       |
| Implementation diverges from plan      | Run `/task-review` to identify discrepancies, then re-run `/task-implement` with corrections  |
| Chat context becomes too long          | Use `/clear` between phases; this is built into the workflow                                  |
| Build fails after implementation       | Check the review findings for missing dependencies or syntax issues; re-run the implement agent |
| Application does not start             | Verify .NET 10 SDK is installed; check `launchSettings.json` for the correct port             |
| Tasks disappear after restart          | Expected behavior; the in-memory database resets when the application stops                   |

---

## Key Takeaways

* Research first: 10 minutes of structured research avoids hours of rework from choosing the wrong approach
* Plans enable quality: file-level specifications give the implement agent precise targets, reducing ad-hoc code generation
* Review catches issues early: automated multi-layer review finds problems before they reach human reviewers
* File-as-interface: every phase reads and writes markdown files in `.copilot-tracking/`, making the workflow auditable, diffable, and version-controlled
* Artifacts compound: each phase builds on the previous one, creating a traceable chain from business requirements to working code
