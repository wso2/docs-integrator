---
sidebar_position: 2
title: "Build a Customer Care Agent with MCP"
description: Build an AI agent that connects to a live MCP server to answer product and order questions via natural language.
keywords: [choreo agent builder, mcp, ai agent, mcp toolkit, customer care, tutorial]
slug: /guides/business-use-cases/building-a-customer-care-agent-mcp
card_icon: mcp
card_summary: An agent backed by an MCP server
card_keywords: [model context protocol, chatbot, tool calling, customer support]
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Build a Customer Care Agent with MCP

## What you'll build

<ThemedImage
    alt="Architecture: a customer sends chat messages over HTTP to the Agent Chat trigger at /customer-care-agent, which runs CustomerCareAgent with the Default Choreo Model Provider; the agent calls the ShopEasy MCP server at localhost:8080/mcp through an MCP toolkit, using the searchProducts, getOrderStatus, and submitReturnRequest tools"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/architecture-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/architecture-v1.0.png'),
    }}
/>

A customer care agent that connects to a ShopEasy MCP server and answers product availability, order status, and return questions over a chat API.

This tutorial shows how to build an agent that uses an external MCP server through an MCP toolkit. You don't build the MCP server here; you run a provided sample instead. Your job is to connect the agent to it, write the system prompt, and expose a chat endpoint.

The agent receives customer messages over HTTP, reasons about which tool to call, invokes the MCP server, and returns a natural language answer.



:::info Prerequisites
- A model provider for the agent. This tutorial uses the **Default Choreo Model Provider**. For other options, see [Model providers for LLMs](../../develop-and-test/integration-artifacts/model-providers.md).
- The **ShopEasy MCP server** running locally. Clone the repo and follow its README to start it: [github.com/wso2/integration-samples](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/samples/customer-care-agent/mcp).
:::

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

## Step 1: Create and configure the agent

1. Open Choreo Agent Builder and create or open your project.
2. On the project home page, under **Or start from scratch**, select **Add Agent**.
3. In the **Add Agent** dialog, under **Create New Agent**, select **Agent**.

<ThemedImage
    alt="The Add Agent dialog with Agent and Durable Agent under Create New Agent, and Browse Agent Definitions under Start from a Definition"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/01-create-agent-1-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/01-create-agent-1-v1.0.png'),
    }}
/>

4. In the **Create Agent** form, set:
   - **Agent Name** to `CustomerCareAgent`.
   - **Model** to **Default Choreo Model Provider**.
   - **Role** to `Customer Support Agent`.
   - **Instructions** to:

```
You are a helpful customer support agent for ShopEasy, an online retailer.
Help customers with product availability, order tracking, and return requests.
Always use the available tools to look up accurate information. Never guess.
Keep responses friendly and concise. Include relevant IDs (order ID, return ID) in your responses.
```

<ThemedImage
    alt="The Create Agent form with Agent Name set to CustomerCareAgent, Model set to Default Choreo Model Provider, Role set to Customer Support Agent, and the ShopEasy instructions in Instructions"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/02-create-agent-2-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/02-create-agent-2-v1.0.png'),
    }}
/>

5. Leave the fields under **Advanced Configurations** (**Maximum Iterations**, **Verbose**, **Tool Loading Strategy**, **Execute Tool Calls In Parallel**, and **Agent Credential**) at their defaults.

:::info Why leave Maximum Iterations at its default?
`INFER_TOOL_COUNT` resolves to `max(number of tools, 10)`: at least 10 reasoning-action cycles, or more if the agent has more tools available. Once the MCP toolkit is attached in Step 2, this default already gives the agent enough room to reason, call a tool, and respond, without needing a manual override.
:::

6. Select **Create Agent**.

<ThemedImage
    alt="The lower part of the Create Agent form with Maximum Iterations (INFER_TOOL_COUNT), Verbose (False), Tool Loading Strategy (NO_FILTER), Execute Tool Calls In Parallel (True), and Agent Credential at their defaults, and the Create Agent button"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/03-create-agent-3-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/03-create-agent-3-v1.0.png'),
    }}
/>

Choreo Agent Builder adds the `CustomerCareAgent` agent under **Agents** and opens the agent canvas, where the **AI Agent** node connects to the default Choreo model provider.

7. Select **Add Trigger** to the left of the **AI Agent** node.
8. In the **Add Trigger** dialog, under **Chat Channels**, select **Agent Chat**.
9. Leave **Service Path** as `/customer-care-agent` and select **Create**.

The **Agent Chat** trigger connects to the **AI Agent** node, and an **AI Agent Services - /customer-care-agent** entry point with a `chat` resource appears under **Entry Points**. The **AI Agent** node has a **+ Add Memory** button and an **Add Tool** button at its bottom-right corner.

<ThemedImage
    alt="The CustomerCareAgent canvas with the /customer-care-agent Agent Chat trigger connected to the AI Agent node, which connects to the Default Choreo Model Provider and shows Add Memory, Add Trigger, and Add Tool. The sidebar lists AI Agent Services - /customer-care-agent with a chat resource under Entry Points."
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/04-create-agent-4-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/04-create-agent-4-v1.0.png'),
    }}
/>

## Step 2: Add the MCP server as a tool

### 2.1 Select the tool type

Select **Add Tool** at the bottom-right corner of the **AI Agent** node. The **Add Tool** panel opens, listing **Use Connector**, **Use Function**, **Use Agent**, **Use MCP Server**, **Use Knowledge Base**, and **Create Custom Tool**. Select **Use MCP Server**.

<ThemedImage
    alt="The Add Tool panel listing Use Connector, Use Function, Use Agent, Use MCP Server (highlighted), Use Knowledge Base, and Create Custom Tool, each with a short description"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/05-add-mcp-1-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/05-add-mcp-1-v1.0.png'),
    }}
/>

### 2.2 Configure the server URL

1. Select **Connect Manually**. (The other option, **Choreo Agent Manager**, lists MCP servers that your organization added to Choreo Agent Manager.)
2. Set **ServerUrl** to `http://localhost:8080/mcp`.
3. Leave **Requires Authentication** off.

<ThemedImage
    alt="The Add Tool - Use MCP Server panel with ServerUrl set to http://localhost:8080/mcp, Requires Authentication unchecked, Tools to Include set to All, a collapsed Advanced Configurations section, and Result set to shopEasyMcpServer"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/06-add-mcp-2-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/06-add-mcp-2-v1.0.png'),
    }}
/>

The panel also shows **Tools to Include** (defaults to **All**) and a collapsed **Advanced Configurations** section. It holds **Info** (the MCP client identity sent to the server) and HTTP client options such as timeout, redirects, pooling, caching, compression, circuit breaker, retries, and TLS. Leave these at their defaults for this tutorial.

4. Leave **Result** as the default `shopEasyMcpServer` and select **Save**. Choreo Agent Builder fills in this name from the MCP server once you enter the URL.

The MCP toolkit appears as **ShopEasy MCP Server** (the name the server reports) attached to the agent node, connected by a dashed line. The agent discovers the available tools from the server at startup.

<ThemedImage
    alt="The completed agent canvas with the Agent Chat trigger, the AI Agent node connected to the Default Choreo Model Provider, and the ShopEasy MCP Server toolkit attached to the AI Agent node by a dashed line"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/07-add-mcp-3-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/07-add-mcp-3-v1.0.png'),
    }}
/>

## Step 3: Run and test

Make sure the ShopEasy MCP server is running, then select **Run**. Choreo Agent Builder compiles and starts the service, with progress shown in the integrated terminal.

<ThemedImage
    alt="The chat resource flow with Start, an agent:run node for CustomerCareAgent with an Open Agent button, and Return, above the integrated terminal showing bal run compiling customer_care_agent and Running executable"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/08-run-and-test-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/08-run-and-test-v1.0.png'),
    }}
/>

Once it's running, open the `chat` resource under **Entry Points** > **AI Agent Services**. Its flow shows **Start**, an `agent:run` node (with an **Open Agent** link back to the `CustomerCareAgent` canvas), and **Return**. Select **Chat** in the toolbar (next to **Tracing**) to open the **Agent Chat** panel. Type your message in the input field and press **Enter** to send it.

When the service starts, a pop-up also offers to test it with the Try It client. Selecting **Test** there opens the same **Agent Chat** panel.

Try the following messages to exercise all three tools:

- *"Do you have any wireless headphones in stock?"*
- *"What is the status of my order ORD-042?"*
- *"I want to return ORD-001. The item arrived damaged."*

<ThemedImage
    alt="The chat resource next to the Agent Chat panel, where the agent answers that SoundPro X200 Wireless Headphones are in stock, that order ORD-042 is out for delivery, and that the return for ORD-001 is accepted with return ID RET-001"
    sources={{
        light: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/09-run-and-test-v1.0.png'),
        dark: useBaseUrl('/img/genai/tutorials/customer-care-agent-mcp-v5.1/09-run-and-test-v1.0.png'),
    }}
/>

</TabItem>
<TabItem value="code" label="Ballerina Code">

**`connections.bal`** creates the MCP toolkit:

```ballerina
final ShopEasyMcpServerToolkit shopEasyMcpServer = check new ("http://localhost:8080/mcp");
```

The model provider is initialized inline with `ai:getDefaultModelProvider()` in `agents.bal`, so no separate connection is needed for the default Choreo model provider.

**`agents.bal`** defines the agent and the toolkit class:

```ballerina
import ballerina/ai;
import ballerina/mcp.v2 as mcpv2;

final ai:Agent CustomerCareAgent = check new (
    systemPrompt = {
        role: string `Customer Support Agent`,
        instructions: string `You are a helpful customer support agent for ShopEasy, an online retailer.
Help customers with product availability, order tracking, and return requests.
Always use the available tools to look up accurate information. Never guess.
Keep responses friendly and concise. Include relevant IDs (order ID, return ID) in your responses.`
    }, model = check ai:getDefaultModelProvider(), tools = [shopEasyMcpServer]
);

@display {label: "ShopEasy MCP Server"}
isolated class ShopEasyMcpServerToolkit {
    *ai:McpBaseToolKit;
    private final mcpv2:StreamableHttpClient mcpClient;
    private final readonly & ai:ToolConfig[] tools;

    public isolated function init(string serverUrl, mcpv2:Implementation info = {name: "MCP", version: "1.0.0"},
            *mcpv2:StreamableHttpClientConfig config) returns ai:Error? {
        do {
            self.mcpClient = check new mcpv2:StreamableHttpClient(serverUrl, config);
            self.tools = check ai:getPermittedMcpToolConfigs(self.mcpClient, info, self.callTool).cloneReadOnly();
        } on fail error e {
            return error ai:Error("Failed to initialize MCP toolkit", e);
        }
    }

    public isolated function getTools() returns ai:ToolConfig[] => self.tools;

    @ai:AgentTool
    public isolated function callTool(mcpv2:CallToolParams params) returns mcpv2:CallToolResult|error {
        return self.mcpClient->callTool(params);
    }
}
```

**`main.bal`** defines the chat service:

```ballerina
import ballerina/ai;
import ballerina/http;

listener ai:Listener agentChatListener = new (listenOn = check http:getDefaultListener());

service /customer\-care\-agent on agentChatListener {
    resource function post chat(@http:Payload ai:ChatReqMessage request)
            returns ai:ChatRespMessage|error {
        string stringResult = check CustomerCareAgent.run(request.message, sessionId = request.sessionId);
        return {message: stringResult};
    }
}
```

To run and test the agent, follow the same steps in the **Visual Designer** tab under [Step 3: Run and test](#step-3-run-and-test).

</TabItem>
</Tabs>

## What you built

- Connected an agent to a live MCP server through an MCP toolkit
- Let the agent discover three tools (`searchProducts`, `getOrderStatus`, `submitReturnRequest`) at startup, with no hardcoded tool definitions
- Exposed the agent as an HTTP chat service with session-scoped memory

## What's next

- [Exposing a service as an MCP server](../../develop-and-test/integration-artifacts/mcp/exposing-as-mcp.md) — Build your own MCP server like the one used in this tutorial
- [Consuming MCP from an agent](../../develop-and-test/integration-artifacts/mcp/consuming-mcp-from-agent.md) — Reference for the MCP toolkit options
- [Adding memory to an agent](../../develop-and-test/integration-artifacts/agents/memory.md) — Persist conversation history across sessions
- [AI agent observability](../../develop-and-test/integration-artifacts/agents/observability.md) — Trace tool calls and monitor agent performance
