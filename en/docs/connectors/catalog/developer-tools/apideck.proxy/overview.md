---
connector: true
connector_name: "apideck.proxy"
title: "Apideck Proxy"
description: "Overview of the ballerinax/apideck.proxy connector for WSO2 Integrator."
---

# Apideck Proxy

The Apideck Proxy connector lets applications forward HTTP requests to downstream SaaS services through the Apideck Unify platform. It injects the downstream credentials stored in Apideck Vault automatically, so you authenticate once with an Apideck API key instead of managing each service's tokens directly. All proxied requests and responses are logged by Apideck, giving you a unified audit trail without requiring Unify's data normalization.

## Key Features

- Forward GET, POST, PUT, PATCH, DELETE, and OPTIONS requests to any downstream service URL
- Automatic credential injection from Apideck Vault, so no downstream tokens are needed in your code
- Pass JSON objects, plain strings, or arrays of JSON objects as the forwarded request body
- Control downstream authorization, timeout, and redirect behavior per request using standard headers
- Route requests to any consumer and service by setting Apideck-specific headers at call time
- Authenticate once with a single Apideck API key and application ID across all downstream services
- Receive raw downstream responses with their original status codes, headers, and body formats (JSON, XML, CSV, binary, or empty)

## Actions

The connector exposes a single `Client` that covers all HTTP verbs supported by the Apideck Proxy API.

| Client | Actions |
|--------|---------|
| `Client` | Proxy GET requests, proxy POST requests, proxy PUT requests, proxy PATCH requests, proxy DELETE requests, proxy OPTIONS requests |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an Apideck account, obtain your API key and application ID, and connect a consumer to a downstream service in Apideck Vault.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Apideck Proxy** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Apideck Proxy Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.