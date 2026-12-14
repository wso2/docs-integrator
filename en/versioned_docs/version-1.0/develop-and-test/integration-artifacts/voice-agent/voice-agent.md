---
sidebar_position: 1
title: Voice Agent
description: Expose an AI agent over a voice channel in Choreo Agent Builder by adding a Voice Chat trigger, then deploy it to Choreo Cloud so callers can talk to it.
slug: /develop-and-test/integration-artifacts/voice-agent
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Voice Agent

A **Voice Chat** trigger exposes an [AI agent](../agents/agents.md) over a voice channel. Choreo Agent Builder hosts the voice connection for you. Your agent receives the caller's speech as transcribed text and returns a text reply. Choreo Cloud converts that reply to speech and plays it back to the caller, so you never handle audio yourself.

In Choreo Agent Builder, voice is a trigger on an agent, just like a chat channel.

## How it differs from an Agent Chat trigger

| | Agent Chat trigger | Voice Chat trigger |
|---|---|---|
| Transport | HTTP (REST) | WebSocket |
| Listener | `ai:Listener` | `integration:CloudVoiceListener` |
| Service type | `ai:ChatService` | `integration:VoiceService` |
| Handler | `resource function post chat` | `remote function onChatMessage` |
| Input | `ai:ChatReqMessage` (the user's message, with a session ID) | `integration:ChatMessage` (the transcribed speech, with a session ID) |
| Output | `ai:ChatRespMessage` | `string`, spoken back to the caller through text-to-speech |

Both call the same [`ai:Agent`](../agents/agents.md#components-of-an-ai-agent). They differ only in the transport and message format.

## Before you start

Create the agent you want to expose over voice, and add an **Agent Chat** trigger to it. See [Creating an Agent](../agents/create-an-agent.md) for configuring the system prompt, [tools](../agents/tools.md), and [memory](../agents/memory.md). You then add the Voice Chat trigger next to the Agent Chat trigger, so the same agent answers both chat and voice.

:::warning Add an Agent Chat trigger first
A Voice Chat trigger doesn't work on its own. The agent must also have an **Agent Chat** trigger, and voice works only after you deploy the agent to Choreo Cloud. If the agent has only a Voice Chat trigger, callers can't talk to it.
:::

This example uses `customerSupportAgent`, a customer support agent that checks order status, explains the return policy, and creates support tickets. It already has an **Agent Chat** trigger at `/customer-support-agent`.

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

## Add a Voice Chat trigger

1. Under **Agents**, select the agent to open its canvas. Select **Add Trigger** on the left of the **AI Agent** node.

<ThemedImage
    alt="customerSupportAgent canvas with the /customer-support-agent Agent Chat trigger connected to the AI Agent node, and the Add Trigger button below it on the left."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/01-agent-canvas-add-trigger-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/01-agent-canvas-add-trigger-v1.0.png'),
    }}
/>

2. In the **Add Trigger** dialog, select **Voice Chat** under **Chat Channels**.

<ThemedImage
    alt="Add Trigger dialog with Voice Chat highlighted under Chat Channels, next to Agent Chat and Google Chat."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/02-add-trigger-voice-chat-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/02-add-trigger-voice-chat-v1.0.png'),
    }}
/>

3. In the **Voice Chat** form, attach the trigger to a new or existing cloud voice listener.

<ThemedImage
    alt="Voice Chat trigger form with Create New Listener selected, Listener Name set to voiceListener, and Port set to 8080 with a toggle between Number and Expression."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/03-voice-chat-trigger-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/03-voice-chat-trigger-v1.0.png'),
    }}
/>

| Field | Required | Description |
|---|---|---|
| **Listener Name** | Yes | Identifier for the voice listener, for example `voiceListener`. Select **Use existing** instead if you already have one. |
| **Port** | Yes | The port the listener runs on, as a number or an expression that shares a port with another WebSocket service. |

4. Select **Create**. The canvas now shows both triggers, **Agent Chat** and **Voice Chat** (labeled **Voice Chat Service**), connected to the same agent. The project explorer lists a **Voice Agent Integration** entry point with an `onChatMessage` event handler.

<ThemedImage
    alt="customerSupportAgent canvas with both the /customer-support-agent Agent Chat trigger and the Voice Chat Service Voice Chat trigger connected to the AI Agent node, and Voice Agent Integration with onChatMessage under Entry Points."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/04-agent-with-voice-chat-trigger-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/04-agent-with-voice-chat-trigger-v1.0.png'),
    }}
/>

## Review the onChatMessage handler

`onChatMessage` receives an `integration:ChatMessage` (the transcribed speech, with a session ID for the call) and returns the text to speak back to the caller. Choreo Agent Builder wires the agent into it for you, so there's no placeholder to replace.

Under **Entry Points**, expand **Voice Agent Integration** and select `onChatMessage`. The flow is **Start**, an **agent : run** node that calls `customerSupportAgent`, and a **Return** node that returns `response`.

<ThemedImage
    alt="onChatMessage flow showing Start connected to an agent run node calling customerSupportAgent and producing response, connected to a Return node that returns response."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/05-onchatmessage-flow-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/05-onchatmessage-flow-v1.0.png'),
    }}
/>

Select the **agent : run** node to see how it's configured: **Query** is bound to the incoming `message.message`, **Session ID** to the call's `message.sessionId`, and **Result** is named `response`.

<ThemedImage
    alt="AI Agent node configuration panel with Query set to message.message, Session ID set to message.sessionId, Context left at its default new record, and Result named response."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/06-ai-agent-config-panel-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/06-ai-agent-config-panel-v1.0.png'),
    }}
/>

Selecting **Voice Agent Integration** itself opens the **Voice Service** view, which shows the `voiceListener` listener and the `onChatMessage` event handler.

<ThemedImage
    alt="Voice Service view showing Listener: voiceListener and an Event Handlers section listing a single event named onChatMessage."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/07-voice-service-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/07-voice-service-v1.0.png'),
    }}
/>

The session ID is passed as the session key so the agent's memory tracks each call separately. Without it, every caller shares the same conversation history.

</TabItem>
<TabItem value="code" label="Ballerina Code">

Adding a **Voice Chat** trigger adds a `CloudVoiceListener` and a `VoiceService` to **`main.bal`**, next to the existing **Agent Chat** service:

```ballerina
import ballerina/ai;
import ballerina/http;
import ballerinax/ai.wso2.integration;

listener ai:Listener agentChatListener = new (listenOn = check http:getDefaultListener());

service /customer\-support\-agent on agentChatListener {
    resource function post chat(@http:Payload ai:ChatReqMessage request)
            returns ai:ChatRespMessage|error {
        string stringResult = check customerSupportAgent.run(request.message, sessionId = request.sessionId);
        return {message: stringResult};
    }
}

listener integration:CloudVoiceListener voiceListener = new (8080);

isolated service integration:VoiceService on voiceListener {
    isolated remote function onChatMessage(integration:ChatMessage message) returns string|error {
        string response = check customerSupportAgent.run(message.message, sessionId = message.sessionId);
        return response;
    }
}
```

`onChatMessage` receives an `integration:ChatMessage` (the transcribed speech, with a session ID for the call) and returns the text to speak back to the caller. Choreo Agent Builder wires the agent into it for you, so there's no placeholder to replace.

The session ID is passed as the session key so the agent's memory tracks each call separately. Without it, every caller shares the same conversation history.

</TabItem>
</Tabs>

## Deploy to Choreo Cloud

The voice listener only accepts calls once it's deployed. Select the **VoiceAgentIntegration** integration in the project explorer to open its **Overview**. The canvas shows both triggers, the **Agent Chat** (`POST /chat`) and the **Voice Chat** (`onChatMessage`), connected to `customerSupportAgent` with its model, memory, and three tools.

<ThemedImage
    alt="VoiceAgentIntegration overview canvas showing the /customer-support-agent Agent Chat trigger with POST /chat and the Voice Chat Service Voice Chat trigger with onChatMessage, both connected to the customerSupportAgent AI Agent with a model, memory, and 3 tools."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/08-integration-overview-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/08-integration-overview-v1.0.png'),
    }}
/>

Select **Deploy** at the top right. The **Deploy** panel lists the deployment targets (**Choreo Cloud**, **Self-Hosted Agent Manager**, **Docker Image**, and **Virtual Machine**) and the **Management** options (**Agent Manager Observability** and **Integration Control Plane**).

<ThemedImage
    alt="Deploy panel next to the overview canvas, with Self-Hosted Agent Manager expanded, listing Choreo Cloud, Self-Hosted Agent Manager, Docker Image, and Virtual Machine under Deploy, and Agent Manager Observability and Integration Control Plane under Management."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/09-deploy-panel-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/09-deploy-panel-v1.0.png'),
    }}
/>

Expand **Choreo Cloud**. If you aren't signed in, select **Sign In to Choreo Cloud** first. Then select **Deploy to Choreo Cloud**. Pick the organization and project, and connect a Git remote if the project doesn't have one yet. See [Deploy to Choreo Cloud from Choreo Integrator](product://integrator/deploy-and-run/deploy-to-choreo-cloud/push-from-ide) for the full walkthrough.

<ThemedImage
    alt="Deploy panel with Choreo Cloud expanded, describing it as a fully managed platform, with a Sign In to Choreo Cloud button."
    sources={{
        light: useBaseUrl('/img/genai/develop/voice-chat-v1.0/10-deploy-to-choreo-cloud-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/voice-chat-v1.0/10-deploy-to-choreo-cloud-v1.0.png'),
    }}
/>

Once deployed, enable voice for the integration in Choreo Cloud. Choreo Cloud runs the voice pipeline for you: callers connect over WebRTC, their speech is transcribed and sent to `onChatMessage`, and the reply is converted back to speech. You choose the speech-to-text and text-to-speech providers when you set it up. See [Voice Agents](https://docs.choreolabs.com/documentation/integration/cloud/manage/managed-ai-services/voice-agents/) in the Choreo Cloud documentation to configure and test the voice pipeline.

:::note
The voice pipeline is available only on Choreo Cloud. Deploying as a Docker image or on a virtual machine runs the service, but callers can't reach it by voice.

**Self-Hosted Agent Manager** doesn't support voice agents yet. Support is coming soon. Agent Manager needs an `asyncapi.yaml` to describe the Voice Chat trigger's WebSocket endpoint, but **Prepare Project** adds only an `openapi.yaml`. Until then, deploy voice agents to Choreo Cloud.
:::

## Common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| Caller hears long or garbled replies. | The agent's instructions allow Markdown, lists, or long answers. | Ask for short, plain-text replies (one or two sentences, no Markdown) in the agent's **Instructions**. |
| Agent forgets earlier turns in the same call. | No memory is attached to the agent, or the session ID isn't passed to `agent.run()`. | Attach a [memory store](../agents/memory.md) and keep **Session ID** bound to `message.sessionId`. |
| Voice doesn't work for the agent. | The agent has a Voice Chat trigger but no Agent Chat trigger. | Add an **Agent Chat** trigger to the same agent and redeploy to Choreo Cloud. |
| Callers can't reach an agent deployed to Self-Hosted Agent Manager. | Self-Hosted Agent Manager doesn't support voice agents yet (support is coming soon). **Prepare Project** adds only an `openapi.yaml`, and the Voice Chat trigger's WebSocket endpoint needs an `asyncapi.yaml`. | Deploy the agent to Choreo Cloud. |
| Callers can't connect to the agent. | The integration isn't deployed to Choreo Cloud, or voice isn't enabled for it. | Deploy to Choreo Cloud and [enable voice for the integration](https://docs.choreolabs.com/documentation/integration/cloud/manage/managed-ai-services/voice-agents/). |

## What's next

- **[Voice Agents on Choreo Cloud](https://docs.choreolabs.com/documentation/integration/cloud/manage/managed-ai-services/voice-agents/)** — Configure the voice pipeline and test the agent with your voice.
- **[Creating an Agent](../agents/create-an-agent.md)** — System prompt, tools, and memory shared by every agent type.
- **[Build a Hotel Finder Agent](../../../guides/how-to-guides/build-a-hotel-finder-agent.md)** — Build an agent with custom tools, step by step.
- **[Build a Customer Care Agent with MCP](../../../guides/business-use-cases/building-a-customer-care-agent-mcp.md)** — Build an agent that uses an MCP server as a tool.
- **[Tools](../agents/tools.md)** — Add functions, connectors, and integrations to the agent.
- **[Memory](../agents/memory.md)** — Configure conversational and persistent memory.
- **[Observability](../agents/observability.md)** — Monitor traces, logs, and execution details.
