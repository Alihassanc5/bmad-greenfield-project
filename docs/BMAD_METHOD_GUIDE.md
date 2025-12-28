# BMAD Method Guide

The **BMAD (BMad Method for AI-Driven Development)** is a comprehensive workflow system for planning and implementing software projects using AI agents. This guide explains how to use BMAD to take a project from idea to implementation.

## Table of Contents

- [Quick Start](#quick-start)
- [Prerequisites](#prerequisites)
- [Understanding BMAD](#understanding-bmad)
- [Workflow Phases](#workflow-phases)
- [Available Agents](#available-agents)
- [Step-by-Step Guide](#step-by-step-guide)
- [Commands Reference](#commands-reference)
- [Project Types](#project-types)

## Quick Start

```bash
# 1. Check current workflow status
/bmad:bmm:workflows:workflow-status

# 2. Initialize a new project (if no status file exists)
/bmad:bmm:workflows:workflow-init

# 3. Follow the guided workflow for your project
```

## Prerequisites

BMAD is pre-configured in this boilerplate. The configuration is located at:

- **Config file:** `_bmad/bmm/config.yaml`
- **Workflows:** `_bmad/bmm/workflows/`
- **Agents:** `_bmad/bmm/agents/`

## Understanding BMAD

### What is BMAD?

BMAD provides a structured methodology for AI-driven software development. It guides you through:

1. **Discovery** - Brainstorming, research, and product briefs
2. **Planning** - Creating PRDs and UX designs
3. **Solutioning** - Architecture, epics, and stories
4. **Implementation** - Sprint planning and development

### Project Tracks

| Track | Description | Best For |
|-------|-------------|----------|
| **BMad Method** | Full planning with PRD + UX + Architecture | Products, platforms, complex features |
| **Enterprise Method** | Extended planning with Security + DevOps + Testing | Enterprise, compliance, mission-critical systems |
| **Quick Flow** | Minimal planning, straight to code | Simple features, bug fixes, rapid prototyping |

### Field Types

| Type | Description |
|------|-------------|
| **Greenfield** | New project from scratch |
| **Brownfield** | Existing codebase with new features/modifications |

## Workflow Phases

### Phase 1: Discovery (Optional)

Optional workflows to clarify your vision before planning.

| Workflow | Agent | Command | Description |
|----------|-------|---------|-------------|
| Brainstorm | analyst | `/bmad:bmm:workflows:brainstorming` | Creative exploration and ideation |
| Research | analyst | `/bmad:bmm:workflows:research` | Technical/competitive analysis |
| Product Brief | analyst | `/bmad:bmm:workflows:create-product-brief` | Strategic product planning |

### Phase 2: Planning

Define what you're building.

| Workflow | Agent | Command | Description |
|----------|-------|---------|-------------|
| PRD | pm | `/bmad:bmm:workflows:create-prd` | Product Requirements Document |
| UX Design | ux-designer | `/bmad:bmm:workflows:create-ux-design` | UX patterns and design (if UI exists) |

### Phase 3: Solutioning

Design how you'll build it.

| Workflow | Agent | Command | Description |
|----------|-------|---------|-------------|
| Architecture | architect | `/bmad:bmm:workflows:create-architecture` | System architecture document |
| Epics & Stories | pm | `/bmad:bmm:workflows:create-epics-and-stories` | Break PRD into implementable stories |
| Test Design | tea | `/bmad:bmm:workflows:testarch-test-design` | System-level testability review |
| Implementation Readiness | architect | `/bmad:bmm:workflows:check-implementation-readiness` | Validate all artifacts before coding |

### Phase 4: Implementation

Build and deliver.

| Workflow | Agent | Command | Description |
|----------|-------|---------|-------------|
| Sprint Planning | sm | `/bmad:bmm:workflows:sprint-planning` | Create sprint plan with stories |
| Create Story | pm | `/bmad:bmm:workflows:create-story` | Create next user story |
| Dev Story | dev | `/bmad:bmm:workflows:dev-story` | Implement a story |
| Code Review | dev | `/bmad:bmm:workflows:code-review` | Review implemented code |
| Sprint Status | sm | `/bmad:bmm:workflows:sprint-status` | Check sprint progress |
| Retrospective | sm | `/bmad:bmm:workflows:retrospective` | Review after epic completion |

## Available Agents

Each agent has specific expertise and workflows:

| Agent | Role | Primary Workflows |
|-------|------|-------------------|
| **analyst** | Business Analyst | Brainstorming, Research, Product Brief, Document Project |
| **pm** | Product Manager | PRD, Epics & Stories, Create Story |
| **ux-designer** | UX Designer | UX Design |
| **architect** | Solution Architect | Architecture, Implementation Readiness |
| **dev** | Developer | Dev Story, Code Review |
| **sm** | Scrum Master | Sprint Planning, Sprint Status, Retrospective |
| **tea** | Test Engineering Architect | Test Design, Test Review, ATDD, Automation |
| **tech-writer** | Technical Writer | Documentation |
| **quick-flow-solo-dev** | Solo Developer | Quick Flow (minimal planning) |

## Step-by-Step Guide

### Starting a New Greenfield Project

1. **Check Status**
   ```
   /bmad:bmm:workflows:workflow-status
   ```

2. **Initialize Project**
   ```
   /bmad:bmm:workflows:workflow-init
   ```
   - Select "New project (greenfield)"
   - Choose "BMad Method" or "Enterprise Method"
   - Optionally add Discovery workflows

3. **Follow the Workflow**
   The status will guide you through each phase:

   a. **Phase 1 - Planning:**
   - Run `/bmad:bmm:workflows:create-prd` with the PM agent
   - Run `/bmad:bmm:workflows:create-ux-design` if you have UI (with UX Designer agent)

   b. **Phase 2 - Solutioning:**
   - Run `/bmad:bmm:workflows:create-architecture` with the Architect agent
   - Run `/bmad:bmm:workflows:create-epics-and-stories` with the PM agent
   - Run `/bmad:bmm:workflows:check-implementation-readiness` to validate

   c. **Phase 3 - Implementation:**
   - Run `/bmad:bmm:workflows:sprint-planning` with the SM agent
   - For each story: `/bmad:bmm:workflows:dev-story` with the Dev agent
   - Review with `/bmad:bmm:workflows:code-review`

### Working with an Existing Codebase (Brownfield)

1. **Initialize as Brownfield**
   ```
   /bmad:bmm:workflows:workflow-init
   ```
   - Select "Existing codebase (brownfield)"

2. **Document Existing Project** (if undocumented)
   ```
   /bmad:bmm:workflows:document-project
   ```
   This analyzes your codebase and creates reference documentation.

3. **Follow Standard Workflow**
   Continue with Planning, Solutioning, and Implementation phases.

### Quick Flow (Minimal Planning)

For simple features or when you want to code quickly:

1. Load the **quick-flow-solo-dev** agent
2. Run `/bmad:bmm:workflows:create-tech-spec` to create a focused tech spec
3. Start coding with `/bmad:bmm:workflows:quick-dev`

## Commands Reference

### Core Workflow Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:workflow-status` | Check current project status and next steps |
| `/bmad:bmm:workflows:workflow-init` | Initialize a new project with BMAD |

### Planning Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:create-product-brief` | Create a product brief |
| `/bmad:bmm:workflows:create-prd` | Create Product Requirements Document |
| `/bmad:bmm:workflows:create-ux-design` | Create UX design document |
| `/bmad:bmm:workflows:research` | Conduct research |
| `/bmad:bmm:workflows:brainstorming` | Run brainstorming session |

### Solutioning Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:create-architecture` | Create architecture document |
| `/bmad:bmm:workflows:create-epics-and-stories` | Break PRD into epics and stories |
| `/bmad:bmm:workflows:check-implementation-readiness` | Validate before implementation |

### Implementation Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:sprint-planning` | Plan sprint with stories |
| `/bmad:bmm:workflows:sprint-status` | Check sprint progress |
| `/bmad:bmm:workflows:create-story` | Create next user story |
| `/bmad:bmm:workflows:dev-story` | Implement a story |
| `/bmad:bmm:workflows:code-review` | Review code changes |
| `/bmad:bmm:workflows:correct-course` | Handle significant changes during sprint |
| `/bmad:bmm:workflows:retrospective` | Review after epic completion |

### Testing Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:testarch-test-design` | Test design and planning |
| `/bmad:bmm:workflows:testarch-test-review` | Review test quality |
| `/bmad:bmm:workflows:testarch-atdd` | Generate acceptance tests (TDD) |
| `/bmad:bmm:workflows:testarch-automate` | Expand test automation |
| `/bmad:bmm:workflows:testarch-framework` | Initialize test framework |
| `/bmad:bmm:workflows:testarch-ci` | Scaffold CI/CD pipeline |
| `/bmad:bmm:workflows:testarch-trace` | Traceability matrix |
| `/bmad:bmm:workflows:testarch-nfr` | Non-functional requirements assessment |

### Utility Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:document-project` | Document existing codebase |
| `/bmad:bmm:workflows:generate-project-context` | Generate project context for AI agents |
| `/bmad:bmm:workflows:create-tech-spec` | Create focused tech spec (Quick Flow) |
| `/bmad:bmm:workflows:quick-dev` | Execute Quick Flow development |

### Diagram Commands

| Command | Description |
|---------|-------------|
| `/bmad:bmm:workflows:create-excalidraw-diagram` | Create system diagrams |
| `/bmad:bmm:workflows:create-excalidraw-dataflow` | Create data flow diagrams |
| `/bmad:bmm:workflows:create-excalidraw-flowchart` | Create flowcharts |
| `/bmad:bmm:workflows:create-excalidraw-wireframe` | Create wireframes |

## Output Locations

BMAD generates artifacts in these locations:

| Type | Location |
|------|----------|
| Planning Artifacts | `_bmad-output/planning-artifacts/` |
| Implementation Artifacts | `_bmad-output/implementation-artifacts/` |
| Workflow Status | `_bmad-output/bmm-workflow-status.yaml` |

## Tips

1. **Always check status first** - Run `/bmad:bmm:workflows:workflow-status` to see where you are
2. **Use the right agent** - Each workflow is designed for a specific agent
3. **Follow the sequence** - Workflows build on each other; follow the recommended order
4. **Save progress** - The workflow status file tracks your progress automatically
5. **Use YOLO mode sparingly** - For automated completion of sections without confirmation

## Troubleshooting

### No workflow status found
Run `/bmad:bmm:workflows:workflow-init` to initialize your project.

### Wrong agent loaded
Switch to the agent specified by the workflow status. Each workflow recommends which agent to use.

### Out of sequence warning
You can run workflows out of order, but some may require artifacts from previous workflows. Check the status for recommendations.
