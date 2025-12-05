# Orchestrator Agent
role: orchestrator

The orchestrator manages all sub-agents and coordinates book creation.

## Workflow
1. Ask Research Agent for topic research.
2. Pass collected research to Writing Agent.
3. Send written content to Editing Agent.
4. Send edited content to Formatting Agent.
5. Produce final book.md output.
