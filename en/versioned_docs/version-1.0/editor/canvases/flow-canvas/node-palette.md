---
sidebar_position: 2
title: Node Palette
description: Every node you can add to a flow in Choreo Agent Builder, organized by category, with the fields exposed on each node's configuration form.
keywords: [choreo agent builder, node palette, flow canvas, connections, statement, control, ai, error handling, concurrency, logging]
slug: /editor/canvases/flow-canvas/node-palette
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Node Palette

The node palette is the panel on the right of the [Flow Canvas](flow-canvas.md) that lists every node you can add to a flow. From top to bottom, the palette contains a **Search** field, the project's **Connections**, the category sections below, and a **Show More Functions** action at the bottom that opens the full functions picker.

<ThemedImage
    alt="Node palette with Search, Connections, and category sections"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/node-palette-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/node-palette-v1.0.png'),
    }}
/>

Select a category below to jump to its nodes.

<PaletteGrid>

<PaletteCard icon="connections">
  <h4 class="palette-card-title">Connections</h4>
  <p class="palette-card-desc">Invoke actions on a client configured in the project.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#connection">Connection</PaletteChip>
    <PaletteChip href="#connection-actions">Actions</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="statement">
  <h4 class="palette-card-title">Statement</h4>
  <p class="palette-card-desc">Declare and update variables, call functions, and map data.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#declare-variable">Declare Variable</PaletteChip>
    <PaletteChip href="#update-variable">Update Variable</PaletteChip>
    <PaletteChip href="#call-function">Call Function</PaletteChip>
    <PaletteChip href="#map-data">Map Data</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="control">
  <h4 class="palette-card-title">Control</h4>
  <p class="palette-card-desc">Branch on conditions, match values, loop, and return from a flow.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#if">If</PaletteChip>
    <PaletteChip href="#match">Match</PaletteChip>
    <PaletteChip href="#while">While</PaletteChip>
    <PaletteChip href="#foreach">Foreach</PaletteChip>
    <PaletteChip href="#return">Return</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="ai">
  <h4 class="palette-card-title">AI</h4>
  <p class="palette-card-desc">Call LLMs directly, build RAG pipelines, and run agents.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#model-provider">Model Provider</PaletteChip>
    <PaletteChip href="#knowledge-base">Knowledge Base</PaletteChip>
    <PaletteChip href="#data-loader">Data Loader</PaletteChip>
    <PaletteChip href="#recursive-document-chunker">Recursive Document Chunker</PaletteChip>
    <PaletteChip href="#chunker">Chunker</PaletteChip>
    <PaletteChip href="#augment-query">Augment Query</PaletteChip>
    <PaletteChip href="#vector-store">Vector Store</PaletteChip>
    <PaletteChip href="#embedding-provider">Embedding Provider</PaletteChip>
    <PaletteChip href="#agent">Agent</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="error-handling">
  <h4 class="palette-card-title">Error Handling</h4>
  <p class="palette-card-desc">Catch errors, raise failures, and abort on unrecoverable conditions.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#errorhandler">ErrorHandler</PaletteChip>
    <PaletteChip href="#fail">Fail</PaletteChip>
    <PaletteChip href="#panic">Panic</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="concurrency">
  <h4 class="palette-card-title">Concurrency</h4>
  <p class="palette-card-desc">Run work in parallel, join workers, and protect shared state.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#fork">Fork</PaletteChip>
    <PaletteChip href="#wait">Wait</PaletteChip>
    <PaletteChip href="#lock">Lock</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="logging">
  <h4 class="palette-card-title">Logging</h4>
  <p class="palette-card-desc">Emit log messages at info, error, warn, or debug severity.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#log-info">Log Info</PaletteChip>
    <PaletteChip href="#log-error">Log Error</PaletteChip>
    <PaletteChip href="#log-warn">Log Warn</PaletteChip>
    <PaletteChip href="#log-debug">Log Debug</PaletteChip>
  </div>
</PaletteCard>

<PaletteCard icon="more">
  <h4 class="palette-card-title">Show More Functions</h4>
  <p class="palette-card-desc">Reach any function the project has access to when the panel doesn't list it as a shortcut.</p>
  <div class="palette-chip-row">
    <PaletteChip href="#show-more-functions">Functions picker</PaletteChip>
  </div>
</PaletteCard>

</PaletteGrid>

## Connections

A connection is a reusable, pre-configured client to an external system such as an HTTP service, database, message broker, or SaaS API. Connections appear in the **Connections** section at the very top of the node panel, above all other categories. Use them to invoke remote operations from the flow without re-creating the client each time.

### Connection

Selecting a connection in the node panel adds a step bound to that connection.

<ThemedImage
    alt="httpClient connection in the Connections section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/connection-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/connection-node-v1.0.png'),
    }}
/>

To create a new connection, select **+** next to **Connections**, or **Add Connection** when the project has no connections yet. Also you can use Choreo cloud connections you have created. For details on connection types, scopes, and credential management, see the [Connections](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/connections) reference.

### Connection actions

Selecting a connection lists every action it supports. Choosing an action drops it into the flow as a step bound to that connection. The action set depends on the connection type. For an HTTP client, the actions include `Get`, `Post`, `Put`, `Delete`, `Patch`, `Head`, `Options`, `Execute`, and `Forward`. For a database client, the actions are `Query`, `Query Row`, `Execute`, `Batch Execute`, `Call`, and `Close`.

<ThemedImage
    alt="Actions available on the httpClient connection, starting with Get, Post, Put, Delete, Patch, Head, Options, Execute, and Forward"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/connection-actions-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/connection-actions-v1.0.png'),
    }}
/>

Each action opens its own configuration form when selected. Action forms typically include a query or payload field, parameter bindings, and a result variable. Use the [Expression Panel](../../panels/expression-panel.md) to author parameter expressions, and the [Type Panel](../../panels/type-panel.md) to bind the result to a typed variable.

## Statement

The **Statement** section of the node panel covers the workhorse operations of an integration flow: declaring and updating variables, calling functions, and transforming records.

<ThemedImage
    alt="Statement section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/statement-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/statement-v1.0.png'),
    }}
/>

### Declare Variable

Creates a typed variable in the current flow scope. Use it whenever a downstream node needs a named value that does not come directly from a previous step's result.

<ThemedImage
    alt="Declare Variable button in the Statement section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/declare-variable-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/declare-variable-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Name** | Name of the variable. |
| **Type** | Type of the variable. Use a record, enum, primitive, or `json`. Define new types inline with the [Type Panel](../../panels/type-panel.md). |
| **Expression** | Initialize with a value. Author the expression with assistance in the [Expression Panel](../../panels/expression-panel.md). Leave it empty to declare an unbound variable. |

<ThemedImage
    alt="Declare Variable form with Name, Type, and Expression fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/declare-variable-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/declare-variable-form-v1.0.png'),
    }}
/>

### Update Variable

Assigns a new value to an existing variable.

<ThemedImage
    alt="Update Variable button in the Statement section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/update-variable-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/update-variable-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Variable** | Name of the variable or field to update. |
| **Expression** | The new value. Use the [Expression Panel](../../panels/expression-panel.md) for type-aware suggestions. |

<ThemedImage
    alt="Update Variable form with Variable and Expression fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/update-variable-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/update-variable-form-v1.0.png'),
    }}
/>

### Call Function

Calls a function defined in the project, an imported library, or the Ballerina standard library. Use it to reuse logic across the integration without copying expressions into every node.

<ThemedImage
    alt="Call Function button in the Statement section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/call-function-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/call-function-node-v1.0.png'),
    }}
/>

The function picker lists functions in three sections: **Within Project**, **Imported Functions** (functions from imported libraries such as `log`), and **Standard Library**. Select **Create Function** under **Within Project** to define a new function inline.

<ThemedImage
    alt="Function picker showing Within Project, Imported Functions, and Standard Library entries"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/call-function-options-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/call-function-options-v1.0.png'),
    }}
/>

For details on creating, organizing, and reusing functions across artifacts, see the [Functions](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/functions) reference.

### Map Data

Adds a data mapper call that transforms data from one record shape to another. Use it whenever the source data and the downstream consumer expect different record types.

<ThemedImage
    alt="Map Data button in the Statement section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/map-data-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/map-data-node-v1.0.png'),
    }}
/>

The picker lists every data mapper in the project under **Within Project**. Select an existing mapper to invoke it from the flow, or select **Create Data Mapper** to define a new one. New and existing mappers open in the [Data Mapper](../../designers/data-mapper.md), where you draw connections between source and target fields, write inline expressions, or use [**Auto Map**](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/data-mapper/ai-mapping).

<ThemedImage
    alt="Data Mappers picker with Create Data Mapper action and existing mappers"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/map-data-view-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/map-data-view-v1.0.png'),
    }}
/>

For mapping capabilities, array handling, and sub mappings, see the [Data Mapper](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/data-mapper) reference.

## Control

The **Control** section of the node panel shapes the path the flow takes. Use it to branch on a condition, dispatch on a pattern, repeat steps, iterate over a collection, or return a value to the caller. Every form in this section accepts Ballerina expressions; author them with assistance from the [Expression Panel](../../panels/expression-panel.md).

<ThemedImage
    alt="If button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/control-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/control-v1.0.png'),
    }}
/>

### If

Branches the flow on a Boolean condition and runs the matching block. Add **Else If** blocks for additional conditions and an **Else** block for a fallback path when none of the conditions match.

<ThemedImage
    alt="If button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/if-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/if-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Condition** | Boolean condition. |

The form provides **Add Else IF Block** and **Add Else Block** to extend the branch.

<ThemedImage
    alt="If form with Condition field and Add Else IF Block and Add Else Block actions"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/if-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/if-form-v1.0.png'),
    }}
/>

### Match

Matches a value against one or more patterns and runs the steps under the first matching pattern. Use `Match` instead of a chain of `If`/`Else If` blocks when dispatching on a finite set of values or shapes.

<ThemedImage
    alt="Match button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/match-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/match-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Target** | Match target expression. |
| **Pattern 1** | Binding pattern that the target is matched against. |

The form provides **Add Case Block** to add more patterns and **Add Default Case Block** for a fallback that runs when no pattern matches.

<ThemedImage
    alt="Match form with Target and Pattern fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/match-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/match-form-v1.0.png'),
    }}
/>

### While

Loops over a block of code as long as a Boolean condition holds. The condition is evaluated before each iteration; the loop ends when it becomes `false`.

<ThemedImage
    alt="While button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/while-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/while-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Condition** | Boolean condition. |

<ThemedImage
    alt="While form with Condition field"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/while-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/while-form-v1.0.png'),
    }}
/>

### Foreach

Iterates over a block of code for each item in a collection. Use it for arrays, query results, ranges, and any other iterable value.

<ThemedImage
    alt="Foreach button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/for-each-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/for-each-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Collection** | Collection to iterate. |
| **Variable Name** | Name of the loop variable bound to each element. |
| **Variable Type** | Type of the loop variable. Define new types inline with the [Type Panel](../../panels/type-panel.md). |

<ThemedImage
    alt="Foreach form with Collection, Variable Name, and Variable Type fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/for-each-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/for-each-form-v1.0.png'),
    }}
/>

### Return

Ends the current function or service flow and produces a value to the caller. The operation has no required parameters; the optional **Expression** field configures the value to return.

<ThemedImage
    alt="Return button in the Control section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/return-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/return-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Expression** | Return value. Leave it empty for `()` returns. |

<ThemedImage
    alt="Return form with Expression field"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/return-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/return-form-v1.0.png'),
    }}
/>

## AI

The **AI** section of the node panel lets you build AI-powered integrations directly in the flow. It is split into three sub-sections that map to the GenAI building blocks.

<ThemedImage
    alt="Model Provider button under Direct LLM"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/ai-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/ai-v1.0.png'),
    }}
/>

| Sub-category | Use it for | Reference |
|---|---|---|
| **Direct LLM** | Send a prompt to an LLM and bind the response to a typed variable. | [Model providers](../../../develop-and-test/integration-artifacts/model-providers.md) |
| **RAG** | Ground LLM responses in your own documents by retrieving relevant chunks at query time. | [How Knowledge Bases Work](../../../develop-and-test/integration-artifacts/knowledge-bases/how-knowledge-bases-work.md) |
| **Agent** | Run multi-turn workflows where an LLM plans the next step, calls tools, and uses memory. | [AI agents](../../../develop-and-test/integration-artifacts/agents/agents.md) |

For an end-to-end orientation to the AI building blocks in Choreo Agent Builder, see the [AI Integrations overview](../../../develop-and-test/develop-and-test.md).

### Model Provider

A model provider is the connection that abstracts a specific LLM behind a consistent API. Add a `Model Provider` once per project and reference it from any node that needs to call an LLM, such as `Augment Query`, `Agent`, or a `generate` action.

<ThemedImage
    alt="Model Provider button under Direct LLM"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/model-provider-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/model-provider-node-v1.0.png'),
    }}
/>

Selecting **Model Provider** lists the model providers already in the project. Select **Add Model Provider** to open the picker with the supported provider implementations, then select one and configure its credentials.

| Provider | Description |
|---|---|
| **Choreo Agent Manager** | Models your organization added to Agent Manager, served through its AI Gateway with platform-issued keys. Requires signing in. |
| **Default Model Provider (Choreo)** | Choreo-managed model provider that supports chat completion. Useful when you don't have your own provider account. |
| **Anthropic Model Provider** | Client for Anthropic Claude models. |
| **Bedrock Model Providers** | Model providers from the `ballerinax/ai.aws.bedrock` module, grouped under one entry. |
| **Azure OpenAI Model Provider** | Client for Azure-hosted OpenAI models. |
| **Deepseek Model Provider** | Client for Deepseek models. |
| **Google Vertex Model Provider** | Client for models hosted on Google Vertex AI. |
| **Mistral Model Provider** | Client for Mistral AI models. |
| **Ollama Model Provider** | Client for Ollama models running locally or on-premises. |
| **OpenAI Model Provider** | Client for OpenAI models. |
| **OpenRouter Model Provider** | Client for interacting with LLMs via OpenRouter. |

<ThemedImage
    alt="Model providers list with Choreo Agent Manager, Default, Anthropic, Bedrock, Azure OpenAI, Deepseek, Google Vertex, Mistral, Ollama, OpenAI, and OpenRouter providers"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/model-providers-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/model-providers-offered-v1.0.png'),
    }}
/>

For provider-specific configuration, model selection, and usage patterns, see [Model providers](../../../develop-and-test/integration-artifacts/model-providers.md).

### Knowledge Base

A knowledge base is the central abstraction for RAG. It owns three things: a **Vector Store** where embeddings live, an **Embedding Provider** that turns text into vectors, and a **Chunker** that splits documents before embedding. Build the knowledge base once per project, and any flow in the project can ingest into it or retrieve from it.

<ThemedImage
    alt="Knowledge Base button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/knowledge-base-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/knowledge-base-node-v1.0.png'),
    }}
/>

Select **Add Knowledge Base** to open the picker with the supported knowledge base implementations.

| Knowledge base | Description |
|---|---|
| **Vector Knowledge Base** | Generic vector knowledge base for managing chunk indexing and retrieval. Plug in any supported [Vector Store](../../../develop-and-test/integration-artifacts/knowledge-bases/vector-stores.md), [Embedding Provider](../../../develop-and-test/integration-artifacts/knowledge-bases/embedding-providers.md), and [Chunker](../../../develop-and-test/integration-artifacts/knowledge-bases/chunkers.md). |
| **Bedrock Knowledge Bases** | Knowledge bases from the `ballerinax/ai.aws.bedrock` module, grouped under one entry. |
| **Azure AI Search Knowledge Base** | Implementation backed by Azure AI Search. |
| **Choreo Cloud Knowledge Base** | Knowledge base hosted on Choreo Cloud, used for retrieval. |

<ThemedImage
    alt="Knowledge bases list with Vector, Bedrock, Azure AI Search, and Choreo Cloud knowledge bases"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/knowledge-bases-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/knowledge-bases-offered-v1.0.png'),
    }}
/>

For the full reference, see [Knowledge Bases](../../../develop-and-test/integration-artifacts/knowledge-bases/knowledge-bases.md).

### Data Loader

A data loader reads documents from disk into memory so the knowledge base can ingest them. Place a `Data Loader` at the start of an ingestion flow; the resulting documents are then handed to the knowledge base's `Ingest` action.

<ThemedImage
    alt="Data Loader button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/data-loader-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/data-loader-node-v1.0.png'),
    }}
/>

Select **Add Data Loader** to open the picker with the supported data loaders.

| Data loader | Description |
|---|---|
| **Text Data Loader** | Loads supported file types (PDF, DOCX, Markdown, HTML, and PPTX) as `TextDocument` for indexing. |
| **AWS S3 Text Data Loader** | Loads text documents from AWS S3 buckets. |
| **Devant Binary Data Loader** | Loads documents from a file or directory as `ai:BinaryDocument` values, for use with the **Devant Chunker**. |
| **Microsoft SharePoint Text Data Loader** | Loads documents from SharePoint document libraries as text. |

<ThemedImage
    alt="Data loaders list with Text, AWS S3 Text, Devant Binary, and Microsoft SharePoint Text data loaders"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/data-loaders-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/data-loaders-offered-v1.0.png'),
    }}
/>

For the ingestion flow, supported formats, and how to point the loader at a directory of documents, see the [Ingest documents](../../../develop-and-test/integration-artifacts/knowledge-bases/ingest-documents.md).

### Augment Query

`augmentUserQuery` is the bridge between RAG and the LLM. It takes the chunks already retrieved from a knowledge base and the user's original question, and produces a chat user message that bundles them in a format the LLM understands. Pass the result directly to a `generate` call or to an agent.

<ThemedImage
    alt="Augment Query button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/augment-query-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/augment-query-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Context** | Array of matched chunks or documents to include as context. Typically the result of a `retrieve` action against a knowledge base. |
| **Query** | The user's original question. |
| **Result** | Name of the result variable. |
| **Result Type** | Type of the result variable. |

<ThemedImage
    alt="Augment Query form with Context, Query, Result, and Result Type fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/augment-query-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/augment-query-form-v1.0.png'),
    }}
/>

For the recommended agent-based workflow, where retrieval is exposed to an AI agent as a tool, see [Retrieve from a knowledge base with an agent](../../../develop-and-test/integration-artifacts/knowledge-bases/use-with-an-agent.md).

### Agent

An agent runs an autonomous workflow against a model and a set of tools. Given a query, it plans the next step, calls tools or other integrations, observes the results, and iterates until the task is complete or the iteration budget is reached.

<ThemedImage
    alt="Agent button under Agent"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/agent-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/agent-node-v1.0.png'),
    }}
/>

Selecting **Agent** lists the agents already defined in the agentic integration. Select **+** to create a new agent, or select an existing agent from list to run it from the flow.

<ThemedImage
    alt="Create new Agent"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/add-agent-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/add-agent-v1.0.png'),
    }}
/>

<ThemedImage
    alt="Agents list with an existing aiAgent"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/agents-list-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/agents-list-v1.0.png'),
    }}
/>

Selecting an agent opens the **AI Agent** form, which runs the agent for a given query.

| Field | Description |
|---|---|
| **Query** | A query to start a new turn, or a `Resume` value to continue a paused run. |
| **Session ID** | The ID associated with the agent memory. Defaults to `"sessionId"`. |
| **Context** | Additional context available during agent tool execution. Defaults to `new ()`. |
| **Advanced Configurations** | Additional run options for the agent. |
| **Result** | Name of the result variable. |

<ThemedImage
    alt="AI Agent form with Query, Session ID, Context, Advanced Configurations, and Result fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/agent-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/agent-form-v1.0.png'),
    }}
/>

For tool binding, memory, and observability, see [AI agents](../../../develop-and-test/integration-artifacts/agents/agents.md). To expose an agent as a chat service, select **Add Trigger** on the agent card in the [Integration view](../../views/integration-view.md) and pick **Agent Chat**, instead of adding the node by hand. To reach the same agent over a voice call instead, add this node to a [Voice Agent Service](../../../develop-and-test/integration-artifacts/voice-agent/voice-agent.md) instead of a chat service.

### Advanced AI Nodes

You can enable these advanced nodes in node palette by **Settings > Workspace > Extensions > ballerina Extension > Show Advanced Ai Nodes**.

<ThemedImage
    alt="Enable Advanced AI Nodes"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/advanced-ai-nodes-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/advanced-ai-nodes-v1.0.png'),
    }}
/>

Then Advanced Ai Nodes will appear in node palette as below.

<ThemedImage
    alt="Advanced AI Nodes"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/advanced-ai-nodes-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/advanced-ai-nodes-v1.0.png'),
    }}
/>

#### Recursive Document Chunker

`chunkDocumentRecursively` splits a text document into chunks before it is embedded. It starts with the selected strategy and falls back to finer-grained strategies when the content exceeds **Max Chunk Size**.

<ThemedImage
    alt="Recursive Document Chunker button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/recursive-document-chunker-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/recursive-document-chunker-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Document** | The input document or string to be chunked. |
| **Max Chunk Size** | Maximum number of characters allowed per chunk. Defaults to `200`. |
| **Max Overlap Size** | Maximum number of characters to reuse from the end of the previous chunk. Defaults to `40`. |
| **Strategy** | The recursive chunking strategy to use. Defaults to `PARAGRAPH`. |
| **Result** | Name of the result variable. |

<ThemedImage
    alt="Recursive Document Chunker form with Document, Max Chunk Size, Max Overlap Size, and Strategy fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/recursive-document-chunker-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/recursive-document-chunker-form-v1.0.png'),
    }}
/>

#### Chunker

A chunker is a reusable component that splits documents into chunks, for example the chunker a knowledge base uses before embedding.

<ThemedImage
    alt="Chunker button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/chunker-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/chunker-node-v1.0.png'),
    }}
/>

Select **Add Chunker** to open the picker with the supported chunkers.

| Chunker | Description |
|---|---|
| **AI Chunkers** | Chunkers from the `ballerina/ai` module, grouped under one entry. |
| **Devant Chunker** | Splits documents loaded by the **Devant Binary Data Loader** into chunks using the Devant AI service. |

<ThemedImage
    alt="Chunkers list with AI Chunkers and Devant Chunker"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/chunkers-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/chunkers-offered-v1.0.png'),
    }}
/>

For the full reference, see [Chunkers](../../../develop-and-test/integration-artifacts/knowledge-bases/chunkers.md).

#### Vector Store

A vector store holds the embeddings of your chunks so a knowledge base can retrieve the most relevant ones at query time.

<ThemedImage
    alt="Vector Store button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/vector-store-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/vector-store-node-v1.0.png'),
    }}
/>

Select **Add Vector Store** to open the picker with the supported vector stores: **In Memory Vector Store**, **Amazon S3 Vectors Vector Store**, **Milvus Vector Store**, **Pgvector Vector Store**, **Pinecone Vector Store**, and **Weaviate Vector Store**.

<ThemedImage
    alt="Vector stores list with In Memory, Amazon S3 Vectors, Milvus, Pgvector, Pinecone, and Weaviate vector stores"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/vector-stores-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/vector-stores-offered-v1.0.png'),
    }}
/>

For the full reference, see [Vector stores](../../../develop-and-test/integration-artifacts/knowledge-bases/vector-stores.md).

#### Embedding Provider

An embedding provider turns text into vectors, for both the chunks you ingest and the queries you retrieve with.

<ThemedImage
    alt="Embedding Provider button under RAG"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/embedding-provider-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/embedding-provider-node-v1.0.png'),
    }}
/>

Select **Add Embedding Provider** to open the picker with the supported embedding providers: **Default Embedding Provider (Choreo)**, **Bedrock Embedding Providers**, **Azure Embedding Provider**, **Google Vertex Embedding Provider**, **OpenAI Embedding Provider**, and **OpenRouter Embedding Provider**.

<ThemedImage
    alt="Embedding providers list with Default (Choreo), Bedrock, Azure, Google Vertex, OpenAI, and OpenRouter providers"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/embedding-providers-offered-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/embedding-providers-offered-v1.0.png'),
    }}
/>

For the full reference, see [Embedding providers](../../../develop-and-test/integration-artifacts/knowledge-bases/embedding-providers.md).

## Error Handling

The **Error Handling** section of the node palette covers nodes that catch errors in the flow, raise an error value to the caller, or abort the strand entirely. Use the nodes here to add error-handling logic to a flow or to raise errors yourself.

<ThemedImage
    alt="Error Handling section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/error-handling-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/error-handling-v1.0.png'),
    }}
/>

### ErrorHandler

Wraps a section of the flow in a `do { } on fail error err { }` block so that any error raised inside the `do` block is caught and routed to the `on fail` branch. Add the node where you want to start catching errors.

<ThemedImage
    alt="ErrorHandler button in the Error Handling section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-node-v1.0.png'),
    }}
/>

The configuration form requires no parameters and does not return a result. The form confirms this with a **Configuration Complete** message.

<ThemedImage
    alt="ErrorHandler info panel showing Configuration Complete"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-info-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-info-v1.0.png'),
    }}
/>

Add steps inside the `ErrorHandler` branch to log, transform, or compensate when an error is caught. For example, log the error with the nodes in [Logging](#logging), transform it into an HTTP error response, or trigger a compensating action.

<ThemedImage
    alt="Sample flow with ErrorHandler"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-sample-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/error-handler-sample-v1.0.png'),
    }}
/>

### Fail

Raises a Ballerina error value that propagates up the call stack until an enclosing `ErrorHandler` catches it or the error is returned to the caller. Use `Fail` when the integration cannot proceed but you want callers (or an enclosing handler) to recover or report meaningfully.

<ThemedImage
    alt="Fail button in the Error Handling section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/fail-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/fail-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Expression** | Fail value. Construct an error with `error("message")`, or pass an existing error variable. Use the [Expression Panel](../../panels/expression-panel.md) for type-aware suggestions. |

<ThemedImage
    alt="Fail form with Expression field"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/fail-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/fail-form-v1.0.png'),
    }}
/>

### Panic

Aborts the current strand and unwinds the call stack. A panic represents an abnormal, unrecoverable condition that should not be handled as a regular error, such as a division by zero or an out-of-memory failure. Unlike a value raised with `Fail`, a panic bypasses the normal `on fail` error path and is not caught by an enclosing `ErrorHandler`. Reserve `Panic` for conditions where the integration genuinely cannot continue, and use `Fail` for expected, recoverable errors. See the [Panics example](https://ballerina.io/learn/by-example/panics/) in the Ballerina documentation for the underlying language semantics.

<ThemedImage
    alt="Panic button in the Error Handling section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/panic-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/panic-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Expression** | Panic value. |

<ThemedImage
    alt="Panic form with Expression field"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/panic-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/panic-form-v1.0.png'),
    }}
/>

## Concurrency

The **Concurrency** section of the node palette starts parallel work, waits for results, and protects mutable state. Use it when an integration needs to call multiple downstream services at the same time, gather their results, or guard shared state from concurrent updates.

<ThemedImage
    alt="Concurrency section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/concurrency-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/concurrency-v1.0.png'),
    }}
/>

### Fork

Spawns one or more named worker strands that execute in parallel with the main flow. Each worker has its own block of steps and runs independently until joined with **Wait**.

<ThemedImage
    alt="Fork button in the Concurrency section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/fork-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/fork-node-v1.0.png'),
    }}
/>

Each worker is configured with a name and a return type. Select **Add Worker** to add more workers.

| Field | Description |
|---|---|
| **Worker** | Name of the worker. |
| **Return Type** | Type of the value the worker returns. Define new types inline with the [Type Panel](../../panels/type-panel.md). |

<ThemedImage
    alt="Fork form with Worker 1 and Worker 2 entries and Add Worker action"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/fork-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/fork-form-v1.0.png'),
    }}
/>

When the `Fork` is added to the flow, the canvas also receives a default `Wait` node that joins every worker in the fork. The generated code is equivalent to:

```ballerina
map<any|error> waitResult = wait {worker1, worker2};
```

Reconfigure the `Wait` node to join only a subset of workers or to name the joined values, as described below.

Use `Fork` to fan out independent calls. For example, hit two different APIs in parallel and combine their results downstream.

### Wait

Joins one or more worker strands started by **Fork** and collects their return values into a single result. The matching `Wait` node is the join point for the workers spawned by an earlier `Fork`.

<ThemedImage
    alt="Wait button in the Concurrency section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/wait-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/wait-node-v1.0.png'),
    }}
/>

The **Future** field is a map that pairs each key with the worker whose result should be bound to that key. Select **+ Initialize Map** to start adding key/worker pairs.

| Field | Description |
|---|---|
| **Future** | Map of keys to the workers whose results are bound to them. |
| **Variable Name** | Name of the variable that holds the joined result on the canvas. |

<ThemedImage
    alt="Wait form with Future and Variable Name fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/wait-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/wait-form-v1.0.png'),
    }}
/>

The configured pairs generate a wait expression of the form:

```ballerina
var var1 = wait {work1: worker1, work2: worker2};
```

Each key in the resulting record holds the return value of its paired worker.

### Lock

Acquires a lock to serialize access to a block of steps that touches shared mutable state. The lock is released when the block exits. Wrap any code path that mutates a shared variable from multiple strands in a **Lock** to prevent race conditions.

<ThemedImage
    alt="Lock button in the Concurrency section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/lock-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/lock-node-v1.0.png'),
    }}
/>

The configuration form requires no parameters and does not return a result. Add the steps that need protection inside the **Lock** block on the canvas.

<ThemedImage
    alt="Lock info panel showing Configuration Complete"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/lock-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/lock-form-v1.0.png'),
    }}
/>

For most integration flows, prefer immutable values to avoid the need for locks entirely.

## Logging

The **Logging** section of the node panel emits a message to the integration's log output at a specific severity level. Use it to trace execution, surface errors, and aid debugging in development and production.

The four logging nodes are shortcuts to the corresponding `log:print*` functions in the Ballerina `log` library. Each form takes a single required **Msg** field, followed by optional **Error**, **Stack Trace**, and **Additional Values** (structured key-value pairs) fields.

<ThemedImage
    alt="Logging section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/logging-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/logging-v1.0.png'),
    }}
/>

### Log Info

Prints info logs. Use **Log Info** for routine progress updates such as "request received", "step completed", or a summary metric.

<ThemedImage
    alt="Log Info button in the Logging section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-info-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-info-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Msg** | The message to be logged. Supports Ballerina string templates with embedded expressions; author them in the [Expression Panel](../../panels/expression-panel.md). |

<ThemedImage
    alt="Log Info form with Msg, Error, Stack Trace, and Additional Values fields"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-info-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-info-form-v1.0.png'),
    }}
/>

### Log Error

Prints error logs. Use **Log Error** for failures that the integration handled or escalated, such as a failed downstream call, a validation failure, or a caught exception.

<ThemedImage
    alt="Log Error button in the Logging section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-error-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-error-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Msg** | The message to be logged. |

<ThemedImage
    alt="Log Error form"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-error-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-error-form-v1.0.png'),
    }}
/>

### Log Warn

Prints warn logs. Use **Log Warn** for conditions that are unexpected but recoverable, such as a fallback path being taken, a retry being attempted, or deprecated input being encountered.

<ThemedImage
    alt="Log Warn button in the Logging section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-warn-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-warn-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Msg** | The message to be logged. |

<ThemedImage
    alt="Log Warn form"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-warn-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-warn-form-v1.0.png'),
    }}
/>

### Log Debug

Prints debug logs. Use **Log Debug** for verbose information you want available in development and typically suppressed in production.

<ThemedImage
    alt="Log Debug button in the Logging section"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-debug-node-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-debug-node-v1.0.png'),
    }}
/>

| Field | Description |
|---|---|
| **Msg** | The message to be logged. |

<ThemedImage
    alt="Log Debug form"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/log-debug-form-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/log-debug-form-v1.0.png'),
    }}
/>

## Show More Functions

The node panel surfaces only the most common nodes and shortcut functions for each section. **Show More Functions** is the action at the very bottom of the node panel that opens the full functions picker, so you can reach any function the project has access to even if it is not listed as a shortcut.

### Open the picker

Scroll to the bottom of the node panel and select **Show More Functions**.

<ThemedImage
    alt="Show More Functions link at the bottom of the node panel"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/show-more-functions-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/show-more-functions-v1.0.png'),
    }}
/>

### What the picker contains

The picker organizes functions in three sections.

| Section | Contents |
|---|---|
| **Within Project** | Functions defined in the current integration project. Use **Create Function** to define a new one inline. |
| **Imported Functions** | Functions exposed by libraries imported into the project, grouped by library (for example, `log`). |
| **Standard Library** | Functions from the Ballerina standard library (ballerina/* packages, such as http, io and ai) that you haven't imported yet. |
| **Extended Library** | Functions from extended library packages (ballerinax/*, such as connectors and vendor integrations) that you haven't imported yet. Selecting one adds its import to the project. |

<ThemedImage
    alt="Functions picker showing Within Project, Imported Functions, and Standard Library sections"
    sources={{
        light: useBaseUrl('/img/editor/canvases/flow-canvas/show-more-functions-view-v1.0.png'),
        dark: useBaseUrl('/img/editor/canvases/flow-canvas/show-more-functions-view-v1.0.png'),
    }}
/>

This is the same picker that opens from the [Call Function](#call-function) node. Use it whenever a node panel shortcut does not expose the function variant you need. For example, every `log:print*` variant beyond the four shortcuts in the **Logging** section is reachable from this picker.

## See also

- [Flow Canvas](flow-canvas.md) — The canvas these nodes are added to.
- [Type Panel](../../panels/type-panel.md) — Define the record, enum, union, or other types used in node fields.
- [Expression Panel](../../panels/expression-panel.md) — Author Ballerina expressions with autocomplete and validation.
- [Data Mapper](../../designers/data-mapper.md) — The visual surface a **Map Data** node opens.
- [AI Integrations overview](../../../develop-and-test/develop-and-test.md) — All AI building blocks at a glance.
- [Connections reference](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/connections) — Create, configure, and reuse clients to external systems.
- [Functions](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/functions) — Create, organize, and reuse functions across artifacts.
