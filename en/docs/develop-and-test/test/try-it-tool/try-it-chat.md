---
sidebar_position: 3
title: Test Chat Agent
description: Test AI chat agents through the conversational chat panel in Choreo Integrator.
keywords: [choreo integrator, try-it, chat agent, test ai agent, conversational testing, tracing]
slug: /develop-and-test/test/try-it-tool/try-it-chat
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Test Chat Agent

AI chat agents respond to natural language rather than structured HTTP requests, so testing them requires a conversational interface. The **Chat** panel lets you send messages to your agent and inspect its responses directly from Choreo cloud editor, without deploying or setting up a separate client.

## Open the Chat panel

Open the chat agent in the flow canvas. In the toolbar at the top right of the diagram, select **Chat**.

<ThemedImage
    alt="Chat button in the AI agent service toolbar"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/chat-agent-button.png'),
        dark: useBaseUrl('/img/develop/test/try-it/chat-agent-button.png'),
    }}
/>

If the integration is not running, select **Run Integration** in the prompt to start it.

<ThemedImage
    alt="Prompt to run the integration before opening the chat panel"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/chat-agent-run-integration.png'),
        dark: useBaseUrl('/img/develop/test/try-it/chat-agent-run-integration.png'),
    }}
/>

When the integration starts, the **Agent Chat** panel opens on the right side.

<ThemedImage
    alt="Agent Chat panel opened beside the chat agent flow diagram"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/chat-agent-panel-opens.png'),
        dark: useBaseUrl('/img/develop/test/try-it/chat-agent-panel-opens.png'),
    }}
/>

Enter a message in the input field at the bottom of the panel and press **Enter** or select the send icon. Review the agent's response in the conversation.

<ThemedImage
    alt="Conversation showing questions and responses from the chat agent"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/chat-agent-conversation.png'),
        dark: useBaseUrl('/img/develop/test/try-it/chat-agent-conversation.png'),
    }}
/>

## Enable tracing

Select **Tracing: Off** in the toolbar to toggle tracing on. With tracing active, the panel shows the full execution path for each response: which tools the agent called, the inputs passed to each, and the outputs returned. Use tracing when an agent produces an unexpected response and you need to understand which step went wrong.

## What's next

- [Test MCP server](try-it-mcp.md) — invoke MCP tools directly from the inspector
- [Test HTTP service](try-it-http.md) — request builder for REST endpoints
- [Build an AI agent](../../../get-started/quickstarts/build-ai-agent.md) — create your first chat agent
