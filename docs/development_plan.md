# Development Plan by Phase

## Phase 0: Requirements & Architecture
- Define responsibilities, inputs, outputs, and state transitions for orchestrator, planning, coding, review, and final review agents.
- Document jj-based workspace strategy, including parallel plan execution and selection workflows.
- Identify compliance, security, and observability requirements.

## Phase 1: Common Infrastructure & CLI Abstraction
- Implement a unified wrapper layer for Gemini CLI, Claude Code, and Copilot CLI with shared authentication and request schemas.
- Add retry, rate limiting, and usage accounting utilities.
- Establish secure credential storage conventions.

## Phase 2: Task Modeling & Messaging Backbone
- Define data models for tasks, subtasks, and plans using JSON or YAML.
- Select and configure the message bus or queue for agent communication.
- Set up a persistent state store (e.g., SQLite/Postgres) for tracking task progression.

## Phase 3: jj Workspace Management
- Build a `WorkspaceManager` that provisions, syncs, and merges jj workspaces per task.
- Support N-way parallel workspace creation for competing plans.
- Design evaluation policies to select the best result among parallel branches.

## Phase 4: Planning Agent Implementation
- Craft prompt templates and control flow for decomposing incoming tasks.
- Integrate planning agent with jj workspace orchestration and task queue submission.
- Enable generation of multiple parallel plan variants.

## Phase 5: Coding Agent Pipeline
- Implement pipeline from instruction intake to CLI wrapper invocation and workspace update.
- Automate test and static analysis execution within each workspace.
- Add self-repair loops that analyze failures and trigger retries or escalations.

## Phase 6: Review Agents Suite
- Create automated review workflows for evaluating diffs via LLM-assisted checks.
- Implement feedback loops for requesting additional changes from coding agents.
- Automate successful merge operations using jj when criteria are met.

## Phase 7: Final Review & Orchestration Feedback
- Aggregate completion reports from all planning agents.
- Implement final review agent notifications to orchestrator for user-facing updates.
- Ensure traceability of plan completion across phases.

## Phase 8: Evaluation & Selection Logic Enhancements
- Develop quality scoring metrics (tests, static analysis, LLM evaluations).
- Define automated merge thresholds and human-in-the-loop escalation policies.
- Record evaluation outcomes for analytics.

## Phase 9: Observability & Operations
- Integrate logging, tracing, and metrics dashboards tracking cost and success metrics.
- Version control prompts and agent configurations for reproducibility.
- Establish alerting and reporting pipelines for operational health.

## Phase 10: Roadmap Execution & Scaling
- Stage deliverables: PoC loop (single task, Gemini CLI + jj), multi-model integration, review automation, parallelization, observability rollout.
- Prepare production-ready scheduling, alerting, and user notification systems.
- Plan continuous improvement cycles based on collected metrics.
