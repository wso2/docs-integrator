---
sidebar_position: 1
title: Test HTTP Service
description: Test HTTP REST API endpoints interactively using the built-in Try-It tool or Choreo Agent Builder Copilot during development.
keywords: [choreo agent builder, try-it, http service, test rest api, test endpoint, copilot]
slug: /develop-and-test/test/try-it-tool/try-it-http
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Test HTTP Service

The Try-It tool lets you test your HTTP REST API endpoints without leaving Choreo Agent Builder. You can interact with the request form directly to explore and verify each endpoint, or describe what you want to test in natural language and let [Choreo Agent Builder Copilot](../../../editor/copilot/capabilities.md) handle the execution for you.

## Open the Try-It tool

Access the Try-It tool from any of the following entry points:

- **Service Designer**: select the dropdown arrow next to the **Configure** button in the service header toolbar, then select **Try It**.
- **Flow diagram**: open a specific resource in the flow diagram, then select the dropdown arrow next to the **Configure** button and select **Try It**.
- **Code editor (CodeLens)**: a CodeLens action bar appears above the service declaration in source code showing **Run | Debug | Visualize | Try it**. Select **Try it** to open the panel without leaving the editor.

## Try it with the UI

The examples on this page use an expense validation service, an agentic integration where an HTTP service passes each expense to an AI agent that checks it against company policy and returns a decision.

The UI Try-It tool opens a **TryIt.hurl** file that lists all resources defined in your service. Each resource appears under a heading showing its HTTP method and path, with a request you can edit before sending.

1. In the Service Designer, select the dropdown arrow next to the **Configure** button in the service header toolbar, then select **Try It**.
2. If the service isn't running, Choreo Agent Builder asks whether to run the integration. Select **Run Integration**. The service starts in the terminal.

    <ThemedImage
        alt="The Service Designer for HTTP Service - /expenses with Try It highlighted in the header toolbar, and the prompt asking to run the integration with Run Integration highlighted."
        sources={{
            light: useBaseUrl('/img/develop/test/try-it/http-try-it-01-run-integration.png'),
            dark: useBaseUrl('/img/develop/test/try-it/http-try-it-01-run-integration.png'),
        }}
    />

3. The **TryIt.hurl** file opens beside the Service Designer, with one request for each resource, for example `POST /{employeeId}/validate`.

    <ThemedImage
        alt="The TryIt.hurl file open beside the Service Designer, highlighted, showing the POST /{employeeId}/validate request with its employeeId path parameter, X-Department header, and a sample JSON body, with the service running in the terminal below."
        sources={{
            light: useBaseUrl('/img/develop/test/try-it/http-try-it-02-tryit-file.png'),
            dark: useBaseUrl('/img/develop/test/try-it/http-try-it-02-tryit-file.png'),
        }}
    />

4. Edit the request if needed, for example to set a path parameter, a header value, or the request body.
5. Select the run icon to the left of the request.

    <ThemedImage
        alt="The TryIt.hurl file with the POST /expenses/EMP-1084/validate request filled in with an X-Department header and an expense JSON body, and the run icon to the left of the request highlighted."
        sources={{
            light: useBaseUrl('/img/develop/test/try-it/http-try-it-03-run-request.png'),
            dark: useBaseUrl('/img/develop/test/try-it/http-try-it-03-run-request.png'),
        }}
    />

6. The response appears under the request, with the status code (for example, `200 OK`), the response body, and the time the request took.

    <ThemedImage
        alt="The POST request in the TryIt.hurl file with its response highlighted: Status 200 OK, a JSON body with the decision APPROVED, a risk score of 0.1, the policy code POL-TRV-01, and a reason, and Request (4684ms)."
        sources={{
            light: useBaseUrl('/img/develop/test/try-it/http-try-it-04-response.png'),
            dark: useBaseUrl('/img/develop/test/try-it/http-try-it-04-response.png'),
        }}
    />

### Compose a request

| Field | Description |
|---|---|
| **URL** | The endpoint URL with the method shown. Edit the URL directly to set path parameters and query parameters, for example change `/orders/{id}` to `/orders/42` or append `?status=pending`. |
| **Headers** | Add `Authorization`, `Content-Type`, or any custom header your service requires. |
| **Request body** | Available for `POST`, `PUT`, and `PATCH` resources. A sample payload is auto-generated based on your resource's parameter types. Edit it to match your test scenario. |

Select the run icon next to the endpoint to dispatch the request.

### Read the response

| Field | Description |
|---|---|
| **Status code** | The HTTP status code returned, for example `200 OK` or `404 Not Found`. |
| **Response body** | Formatted JSON, XML, or plain text with syntax highlighting. |
| **Elapsed time** | How long the request took in milliseconds. |

## Try it with AI

Choreo Agent Builder Copilot can test your HTTP service for you. Open the Copilot panel and describe the endpoint you want to test in natural language. For example, tell Copilot which method you want to try and it compiles the service, sends the request, and presents the response directly in the chat.

<ThemedImage
    alt="Copilot testing the POST /expenses/{employeeId}/validate endpoint beside the project overview, showing one HTTP request with a 200 response, the request and response bodies, and a summary of the agent's APPROVED decision."
    sources={{
        light: useBaseUrl('/img/develop/test/try-it/http-ai-try-it.png'),
        dark: useBaseUrl('/img/develop/test/try-it/http-ai-try-it.png'),
    }}
/>

Copilot starts the service in the background for the test and stops it when the test is done.

## What's next

- [Test Chat agent](try-it-chat.md) — conversational testing for AI agents
- [Test Explorer](../test-explorer/test-explorer.md) — create and run automated test cases from the editor
- [Write unit tests](../test-explorer/unit-testing.md) — automated tests with assertions for repeatable verification
- [Execute tests](../test-explorer/execute-tests.md) — CLI options for filtering and running tests
