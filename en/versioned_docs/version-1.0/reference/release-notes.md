---
title: Release Notes
description: Version history and new features in Choreo Agent Builder.
sidebar_position: 8
slug: /reference/release-notes
---

# Release Notes

## Agent Builder 1.0

### Accelerating Agent Building

AI agents are transforming how enterprises build and operate business applications and processes. However, building enterprise-ready agents requires more than intelligence and autonomy. Agents must connect to enterprise systems, orchestrate business processes, handle data reliably, and operate within enterprise-defined security and governance boundaries.

**Integration is not an add-on to enterprise agents; it is foundational.**

Agent Builder brings together enterprise integration capabilities, agent intelligence and orchestration, and centralized governance to provide an integration-first approach to agent building. It enables agents to connect with enterprise applications, APIs, services, and MCP servers; orchestrate both short-running interactions and long-running business processes; and operate reliably with the necessary controls and human oversight.

With support for natural language, no-code, low-code, and pro-code development, Agent Builder empowers both domain experts and technical experts to participate in building the agentic enterprise. It combines the flexibility to build autonomous agents with the security, governance, and operational capabilities required to run them in real enterprise environments.

### What's Included in 1.0

The following sections outline the key capabilities included in the 100% open source Choreo Agent Builder 1.0.

### Build – Accelerate agent development

Create intelligent agents using a visual development experience, with the flexibility to transition to pro-code development as solutions grow in complexity.

- Standalone, lightweight, VS Code-based development environment designed for agent development.
- Visual agent development with configurable instructions, tools, knowledge, memory, and triggers.
- AI-assisted agent development using Copilot and natural language.
- Pro-code development for implementing custom logic and advanced agent behavior.
- Ability to move between visual and code-based development within the same agent project.
- Pre-built agents, templates, and samples to accelerate development.

### Connect – Connect agents to the world

Connect agents to enterprise applications, data, services, AI models, and business processes using the native integration capabilities of Choreo Agent Builder.

- A wide variety of triggers for interacting with agents, including voice-based interactions.
- Pre-built tools to extend agent capabilities.
- Ability to discover and connect to MCP endpoints.
- Seamless connectivity to various model providers and AI gateways.
- Access 600+ connectors across enterprise applications, databases, cloud services, and messaging systems.
- Build custom agent tools by combining multiple system interactions, data transformations, business logic, and error handling.
- Reuse existing APIs, services, and integrations as agent tools.
- Discover and connect to external MCP servers.
- Support conversational, API-driven, scheduled, file-based, and event-driven agent interactions, including voice.
- Connect to a wide range of AI model providers, AI gateways, and locally hosted models.

### Orchestrate – Build collaborative and durable agents

Build agents that go beyond individual conversations and short-running tasks to support complex, long-running enterprise business processes.

- Support for multi-agent composition, including sequential execution and delegation to specialist agents.
- Durable agent execution for long-running business processes.
- Preservation of execution state across interruptions.
- Ability to suspend and resume agent execution based on human decisions or external events.
- Support for combining AI-driven decisions with deterministic business logic and workflows.
- Synchronous and asynchronous human-in-the-loop interactions.

### Test and Evaluate – Validate and improve agent quality

Test agent behavior during development and continuously evaluate agent quality to prevent regressions.

- Test agent behavior, measure quality, and iteratively improve agent implementations before deploying them to production.
- Built-in interactive tools to test agents during development.
- Offline evaluations using representative test scenarios.
- Regression detection when modifying agent instructions, tools, models, or implementations.
- Iterative experimentation and refinement of agent behavior through evaluations.

### Deploy – Deploy agents across environments

Simplify the deployment of agents across different environments and agent platforms.

- First-class, integrated deployment experience with Choreo Integration and Choreo Agent Manager.
- Integrated deployment experience with AWS Bedrock AgentCore.
- Integrated deployment experience with Microsoft Foundry.
- Deploy in any environment, including fully self-managed air-gapped environments.

### Observe & Govern – Ensure visibility, security, and control

Gain visibility into agent execution while ensuring enterprise-grade security, governance, and control across agent operations.

- Development-time and runtime tracing support through OpenTelemetry (OTel).
- Built-in AgentID support for administration, authentication, authorization, and auditing.
- Support for synchronous and asynchronous human-in-the-loop (HITL) interactions.
- HITL capabilities through gated policies and durable agent execution for advanced use cases.

### Knowledge and Memory – Build context-aware agents

Enable agents to retain context across interactions and leverage enterprise knowledge to provide more relevant and informed responses.

- Ground agents in enterprise knowledge and enable them to retain relevant context across interactions.
- Built-in short-term memory for maintaining conversational context.
- Long-term memory for retaining and retrieving relevant information across interactions.
- Knowledge Bases with no-code data ingestion pipelines supporting a variety of data sources and destinations.
- Seamless connectivity between cloud-based knowledge bases and on-premises code-based integrations.

### Model Context Protocol (MCP) & Agent-to-Agent (A2A) – Extend agent connectivity

Enable agents to interact with external tools and systems through MCP and communicate with other agents through A2A.

- MCP server creation from scratch.
- Ability to generate MCP servers from existing MCP tools.
- Built-in tools to interact with and test MCP servers.
- Ability to expose any existing agent as an A2A-compatible agent.

---

Agent Builder 1.0 marks an important milestone in the evolution of integration towards the agentic enterprise. By bringing together enterprise integration, agent intelligence and orchestration, inclusive development experiences, and governed autonomy, it provides a comprehensive foundation for building and operating enterprise-ready AI agents.

**Integration is foundational. Agent Builder brings it all together.**
