---
sidebar_position: 1
title: Test HTTP Service
description: Test HTTP REST API endpoints interactively using the built-in Try-It tool or Choreo Integrator Copilot during development.
keywords: [choreo integrator, try-it, http service, test rest api, test endpoint, copilot]
slug: /develop-and-test/test/try-it-tool/try-it-http
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Test HTTP Service

The Try-It tool lets you test your HTTP REST API endpoints without leaving Choreo cloud editor. You can interact with the request form directly to explore and verify each endpoint, or describe what you want to test in natural language and let [Choreo Integrator Copilot](../../../editor/copilot/capabilities.md) handle the execution for you.

## Open the Try-It tool

Access the Try-It tool from any of the following entry points:

- **Service Designer**: select the dropdown arrow next to the **Configure** button in the service header toolbar, then select **Try It**.
- **Flow canvas**: open a specific resource in the flow canvas, then select the dropdown arrow next to the **Configure** button and select **Try It**.

## Try it with the UI

The Try-It panel lists the resources defined in your HTTP service. Expand a resource to view its request details.

<ThemedImage
    alt="Try-It panel displaying POST and GET HTTP resources"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/tryit-side-pane.png'),
        dark: useBaseUrl('/img/develop/test/try-it/tryit-side-pane.png'),
    }}
/>

### Compose a request

1. Expand the resource that you want to test. For example, expand **POST /patients/register**.
2. Replace the sample request body with the payload for your test scenario.
3. Select the run icon next to the request.

<ThemedImage
    alt="POST patient registration request with a payload and run icon"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/add-payload-and-click-run-button.png'),
        dark: useBaseUrl('/img/develop/test/try-it/add-payload-and-click-run-button.png'),
    }}
/>

1. For a path parameter, replace the placeholder in the path with the value that you want to send. For example, replace `PAT-1` in `/patients/PAT-1`.

<ThemedImage
    alt="GET patient request with a path parameter and 200 OK response"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/path-param.png'),
        dark: useBaseUrl('/img/develop/test/try-it/path-param.png'),
    }}
/>

2. For a query parameter, enter the value in the **Query Parameters** section. The request URL updates to include the parameter.

<ThemedImage
    alt="GET doctor list request with a hospitalName query parameter and 200 OK response"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/query-param.png'),
        dark: useBaseUrl('/img/develop/test/try-it/query-param.png'),
    }}
/>

### Read the response

After the request completes, review the response in the Try-It panel:

- The **status** shows the HTTP response code, such as `201 Created` or `404 Not Found`.
- The **response body** shows the data returned by the service.
- The elapsed time indicates how long the request took.

<ThemedImage
    alt="Successful POST response showing status 201 Created and the registered patient"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/run-result.png'),
        dark: useBaseUrl('/img/develop/test/try-it/run-result.png'),
    }}
/>

### Stop the server

After you finish testing, stop the running integration by selecting the stop icon in the editor toolbar.

<ThemedImage
    alt="Stop server toolbar control after testing an HTTP service"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/stop-server-after-test.png'),
        dark: useBaseUrl('/img/develop/test/try-it/stop-server-after-test.png'),
    }}
/>

## Try it with AI

Choreo Integrator Copilot can test your HTTP service for you.

<ThemedImage
    alt="Try It with AI menu option in the HTTP service header"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/tryit-with-ai.png'),
        dark: useBaseUrl('/img/develop/test/try-it/tryit-with-ai.png'),
    }}
/>

1. Select the dropdown arrow next to **Try It**.
2. Select **Try It with AI**.
3. Enter a natural-language description of the scenario that you want to test in the Copilot chat panel.
4. Send the prompt. Copilot starts the service, sends the requested HTTP calls, and presents the results in the chat and finally stops the server.

<ThemedImage
    alt="Copilot testing HTTP requests and showing request responses"
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/trywithai-results.png'),
        dark: useBaseUrl('/img/develop/test/try-it/trywithai-results.png'),
    }}
/>

## What's next

- [Test GraphQL service](try-it-graphql.md) — built-in GraphiQL editor for testing GraphQL operations
- [Test Explorer](../test-explorer/test-explorer.md) — create and run automated test cases from the editor
- [Write unit tests](../test-explorer/unit-testing.md) — automated tests with assertions for repeatable verification
- [Execute tests](../test-explorer/execute-tests.md) — CLI options for filtering and running tests
