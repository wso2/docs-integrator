---
connector: true
connector_name: "storecove"
title: "Storecove"
description: "Overview of the ballerinax/storecove connector for WSO2 Integrator."
---

# Storecove

Storecove is a document exchange platform that sends and receives electronic business documents, such as invoices and credit notes, over networks like Peppol on behalf of its customers. The Storecove connector lets applications call the Storecove API to manage legal entities and their identifiers, discover trading partners on the network, submit documents and track their delivery, and fetch received documents and purchase invoices.

## Key Features

- Register and manage legal entities, their Peppol identifiers, and additional tax identifiers
- Discover whether trading partners exist on the Peppol network and which document types they can receive
- Submit invoices and other business documents and retrieve delivery evidence
- Retrieve received documents in JSON or the original format
- Manage C5 (Singapore IRAS) email and redirect activations for legal entities
- Access country-level identifier specifications to assist with recipient addressing
- Manage webhook instances for event-driven document receipt notifications
- Full lifecycle support, including create, read, update, and delete for all core resources

## Actions

The Storecove connector exposes a single client for interacting with the Storecove API.

| Client | Actions |
|--------|---------|
| `Client` | Legal entity management, Peppol identifier management, additional tax identifier management, document submission, document submission evidence, received document retrieval, Peppol recipient discovery, C5 activation/deactivation, webhook instance management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Storecove account and generate an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Storecove** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Storecove Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-storecove)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.