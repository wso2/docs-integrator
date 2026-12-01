---
connector: true
connector_name: "microsoft.onenote"
title: "Microsoft Onenote"
description: "Overview of the ballerinax/microsoft.onenote connector for WSO2 Integrator."
---

# Microsoft Onenote

The Microsoft OneNote connector lets applications manage digital notebooks through Microsoft Graph, the unified API for Microsoft 365 services. It supports the full hierarchy of notebooks, section groups, sections, and pages for both the signed-in user and other users in the organization. The connector covers version 1.0 of the Microsoft Graph REST API.

## Key Features

- Create, read, update, and delete notebooks, section groups, sections, and pages for the signed-in user and for a user by ID
- Navigate the full notebook hierarchy, including parent notebooks and parent section groups of any section or page
- Read page content as HTML, replace it entirely, or apply targeted patch edits
- Copy notebooks, sections, and pages, and track the resulting long-running copy operations
- Find a notebook by its web URL and list recently opened notebooks
- Count and filter notebooks, section groups, sections, and pages with OData query parameters

## Actions

The Microsoft OneNote connector exposes a single `Client` that covers all OneNote operations available through Microsoft Graph.

| Client | Actions |
|--------|---------|
| `Client` | Notebook management, section group management, section management, page management, page content read and patch, resource retrieval, copy operations |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an application in Microsoft Entra ID, grant the required Microsoft Graph permissions, create a client secret, and obtain a refresh token for use with the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Microsoft Onenote Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-microsoft.onenote)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
