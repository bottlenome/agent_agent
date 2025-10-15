# Agent Agent Toolkit

Agent Agent Toolkit manages a suite of tools that empower one agent to orchestrate and drive other agents through coding workflows. It wraps Gemini CLI, Claude Code, Copilot CLI, and related tooling while coordinating workspaces with `jj` to execute user-directed development tasks automatically.

## Overview
- **Workflow Roles:** Orchestrator, planning, coding, review, and final review agents collaborate to deliver tasks end-to-end.
- **Parallel Execution:** Planning leverages `jj` workspaces to spawn multiple parallel implementations and select the best results.
- **Automation:** Coding agents invoke model-specific CLIs via a unified abstraction layer, run tests, and feed outputs back into review agents.

## Documentation
- [Development Plan](docs/development_plan.md): Phase-by-phase roadmap for building the platform.
- [Development Status](docs/development.md): Current progress updates.

## Getting Started
1. Review the development plan to understand the phased rollout strategy.
2. Align team members to upcoming milestones and responsibilities.
3. Implement Phase 0 deliverables before proceeding to infrastructure and agent automation.

## License
See [LICENSE](LICENSE) for licensing details.
