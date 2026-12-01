---
sidebar_position: 2
title: Test GraphQL Service
description: Test GraphQL queries and mutations using the built-in GraphiQL editor in Choreo Integrator.
keywords: [choreo integrator, try-it, graphql, graphiql, test graphql service]
slug: /develop-and-test/test/try-it-tool/try-it-graphql
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Test GraphQL Service

The Try-It tool for GraphQL services opens a built-in GraphiQL editor where you can browse your schema, write queries and mutations, and execute them against your running service. The Choreo cloud editor supports Query and Mutation operations.

## Open GraphiQL editor

1. Select **Run** in the integration header to start the integration.

<ThemedImage
    alt="Run button in the integration header"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-run-integration.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-run-integration.png'),
    }}
/>

2. When the integration starts, select **Test** in the notification to open the Try-It tool.

<ThemedImage
    alt="Integration started notification with the Test button"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-server-started.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-server-started.png'),
    }}
/>

3. If the integration has multiple services, select the GraphQL service from the **Available Services** list.

<ThemedImage
    alt="Available Services list with the GraphQL service selected"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-select-service.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-select-service.png'),
    }}
/>

4. If the GraphQL service has multiple ports, select the port configured for its listener. For example, select **Port 9090** when the GraphQL listener uses port `9090`.

<ThemedImage
    alt="Select Port dialog with Port 9090 selected for the GraphQL service"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-select-port.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-select-port.png'),
    }}
/>

:::note
If you select a port that the service does not run on, the Explorer shows **No Schema Available** and queries fail with a `404 Not Found` error. Close the editor and open it again with the correct port.
:::

<ThemedImage
    alt="GraphiQL editor opened for a GraphQL service in the cloud editor"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-try-it-cloud.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-try-it-cloud.png'),
    }}
/>

## The GraphiQL editor

<ThemedImage
    alt="GraphiQL editor with Explorer, query editor, Variables and Headers tabs"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-tryit-panel.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-tryit-panel.png'),
    }}
/>

The editor is divided into the following areas:

### 1. Explorer

The **Explorer** panel on the left lists the fields of your service's schema. By default, it shows the query fields. Expand a node to see its fields and select fields to automatically add them to the query editor. This is the fastest way to discover what your service exposes without reading the schema manually.

At the bottom of the Explorer, choose **Query** or **Mutation** next to **Add new**, then select **+** to scaffold an operation in the editor. The fields for that operation type then appear in the Explorer. The cloud editor supports these two operation types.

### 2. Query editor

The center editor is where you write or review your GraphQL operations. Three action icons appear on the right side of the editor:

| Icon | Action |
|---|---|
| Prettify | Formats and re-indents the query and variables for readability. |
| Merge | Merges query fragments into a single operation. |
| Copy | Copies the current query to the clipboard. |

### 3. Variables and headers

The bottom panel has two tabs:

- **Variables**: pass input values for parameterized queries and mutations in JSON format, for example `{"id": 1}`.
- **Headers**: add or override request headers such as `Authorization` or `Content-Type`, as a single JSON object. By default, it contains `{"Content-Type": "application/json"}`.

:::note
The **Headers** tab must contain a valid JSON object. If it is empty, queries fail with an `Unexpected end of JSON input` error. Enter `{}` or `{"Content-Type": "application/json"}` to fix it.
:::

:::note
The Explorer shows **No Schema Available** if schema introspection is disabled in your service configuration. You can still write and execute queries manually in the query editor. If you change the introspection setting while the editor is open, close and reopen the GraphiQL editor to load the schema again.
:::

## Run GraphiQL query

When your query and variables are ready, select the pink **play** button or press `Ctrl+Enter`. GraphiQL runs the query or mutation against the running service and displays the response in the panel on the right.

<ThemedImage
    alt="Executed GraphQL query and its response in the results panel"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/graphql-results.png'),
        dark: useBaseUrl('/img/develop/test/try-it/graphql-results.png'),
    }}
/>

You can use the **+** above the editor to open a new query tab, so you can keep several operations open at the same time.

## What's next

- [Test HTTP service](try-it-http.md) — request builder for REST endpoints
- [Test Chat agent](try-it-chat.md) — conversational testing for AI agents
- [Test Explorer](../test-explorer/test-explorer.md) — create and run automated test cases from the editor
