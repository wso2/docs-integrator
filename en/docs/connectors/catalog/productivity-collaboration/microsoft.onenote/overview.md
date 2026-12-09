---
connector: true
connector_name: "microsoft.onenote"
title: "Microsoft OneNote"
description: "Overview of the ballerinax/microsoft.onenote connector for WSO2 Integrator."
---

# Microsoft OneNote

The Microsoft OneNote connector enables Ballerina applications to manage digital notebooks through the Microsoft Graph v1.0 REST API. It supports organizing content into notebooks, section groups, sections, and pages for both the signed-in user and other users in the organization. Applications can read and update page HTML content, copy notebook items, and track long-running operations.

## Key Features

- Create, read, update, and delete notebooks, section groups, sections, and pages for the signed-in user and for a user by ID
- Navigate the full notebook hierarchy, including parent notebooks and parent section groups of any section or page
- Read page content as HTML, replace it entirely, or apply targeted patch edits
- Copy notebooks, sections, and pages, and track long-running copy operations
- Find a notebook by its web URL and list recently opened notebooks
- Count notebooks, sections, section groups, and pages, and shape results with OData query parameters
- Access resources (embedded media) attached to OneNote pages

## Actions

The connector exposes a single client for all Microsoft Graph OneNote operations, covering both the signed-in user's scope and per-user operations.

| Client | Actions |
|--------|---------|
| `Client` | Notebook management, section group management, section management, page management, page content read and update, copy operations, long-running operation tracking |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an application in Microsoft Entra ID, configure API permissions, create a client secret, and obtain a refresh token for OAuth 2.0 access.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Microsoft OneNote** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Microsoft OneNote Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-microsoft.onenote)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.