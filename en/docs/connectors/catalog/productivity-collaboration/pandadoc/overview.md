---
connector: true
connector_name: "pandadoc"
title: "PandaDoc"
description: "Overview of the ballerinax/pandadoc connector for WSO2 Integrator."
---

# PandaDoc

PandaDoc is a document automation platform for creating, sending, e-signing, and tracking proposals, quotes, and contracts. The PandaDoc connector integrates with the PandaDoc Public API (v8.20.0), enabling Ballerina applications to manage the full document lifecycle, from template-based creation through signature collection and workspace administration.

## Key Features

- Create documents from templates, uploaded files, or content library items and send them for e-signature
- Track document status and retrieve detailed audit trails throughout the signing lifecycle
- Manage templates, content library items, and the folders that organize them
- Add, update, reassign, and remove document recipients, fields, and attachments
- Subscribe to document and template events via webhook subscriptions and read event history
- Administer workspaces, users, workspace members, and API keys
- Manage the product catalog and update quotes on documents
- Handle notarization requests and retrieve notary information

## Actions

The PandaDoc connector exposes a single client that covers all PandaDoc Public API resources.

| Client | Actions |
|--------|---------|
| `Client` | Documents, Templates, Content Library Items, Forms, Folders, Contacts, Members, Webhooks, Notarization, Product Catalog, Workspaces, Users, Quotes, API Keys, API Logs |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a PandaDoc API key or OAuth 2.0 credentials to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **PandaDoc** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [PandaDoc Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-pandadoc)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.