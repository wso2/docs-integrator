---
connector: true
connector_name: "commercetools.auditlog"
title: "Commercetools Audit Log"
description: "Overview of the ballerinax/commercetools.auditlog connector for WSO2 Integrator."
---

# Commercetools Audit Log

The commercetools Audit Log connector lets applications query the Change History API of a commercetools Project, providing a complete record of every change made to its resources — including who changed what and when. The connector supports both REST-style queries for listing change records and GraphQL queries for retrieving exactly the fields an application needs. It integrates with commercetools version 1 of the Change History API using OAuth 2.0 client credentials authentication.

## Key Features

- List the full change history across all resources of a commercetools Project
- Read the change trail of a specific resource type, such as products or orders
- Retrieve the complete change history of a single resource by its type and ID
- Query the change history using GraphQL to fetch only the fields you need
- Filter changes by time range, user, resource ID, change type, store, and origin
- Paginate through large sets of change records with offset and limit controls
- Authenticate securely with the OAuth 2.0 client credentials grant

## Actions

The connector exposes a single client for interacting with the commercetools Change History API.

| Client | Actions |
|--------|---------|
| `Client` | List project change history, list resource-type change history, get single-resource change history, query change history with GraphQL |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a commercetools API client with the correct scopes and collect the credentials needed to connect.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Build an integration that lists the change history of a commercetools project.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [commercetools Audit Log Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-commercetools.auditlog)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.