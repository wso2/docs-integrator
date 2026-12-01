---
connector: true
connector_name: "pandadoc"
title: "Pandadoc"
description: "Overview of the ballerinax/pandadoc connector for WSO2 Integrator."
---

# Pandadoc

PandaDoc is a document automation platform for creating, sending, e-signing, and tracking proposals, quotes, and contracts from reusable templates. The Pandadoc connector lets applications interact with the PandaDoc Public API (version 8.20.0), covering the full document lifecycle from creation through signature collection, as well as workspace and product catalog administration.

## Key Features

- Create documents from templates, file uploads, or content library items and send them for e-signature
- Track document status, retrieve audit trails, and manage document settings and auto-reminders
- Manage templates including duplication, sharing settings, and embedded editing sessions
- Organize documents and templates with folders and move documents between them
- Add, update, reassign, and remove document recipients and fields
- Subscribe to and query webhook events for document and template activity
- Administer workspaces, users, workspace members, and API keys
- Manage product catalog items and update document quotes

## Actions

The Pandadoc connector exposes a single client that covers all PandaDoc API capabilities.

| Client | Actions |
|--------|---------|
| `Client` | Documents, Templates, Content Library Items, Folders, Forms, Contacts, Members, Webhooks, Notarization, Product Catalog, Workspaces, Users, Quotes |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain API credentials (an API key or OAuth 2.0 tokens) from the PandaDoc Developer Dashboard.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Pandadoc Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-pandadoc)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
