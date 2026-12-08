---
connector: true
connector_name: "onepassword"
title: "1Password"
description: "Overview of the ballerinax/onepassword connector for WSO2 Integrator."
---

# 1Password

The 1Password connector integrates with [1Password Connect](https://developer.1password.com/docs/connect/), a self-hosted server that exposes a REST API for the 1Password secrets platform. It enables applications to securely manage vaults, items, and attached files in a 1Password account without requiring a 1Password client. The connector supports version 1.7.1 of the 1Password Connect API.

## Key Features

- List vaults and retrieve vault details and metadata
- Create, read, update, patch, and delete items including their fields, sections, and URLs
- List files attached to items, read file details, and download file content
- Review API requests made against the Connect server
- Check server liveness via heartbeat and dependency health status
- Query server-exposed Prometheus metrics for observability

## Actions

The 1Password connector exposes a single client for all operations against the 1Password Connect server.

| Client | Actions |
|--------|---------|
| `Client` | Vault management, item CRUD and patch, file listing and download, API activity review, server health and metrics |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create and deploy a 1Password Connect server and generate an access token for use with the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, including operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **1Password** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [1Password Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-onepassword)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.