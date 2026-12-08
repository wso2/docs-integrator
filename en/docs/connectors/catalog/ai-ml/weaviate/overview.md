---
connector: true
connector_name: "weaviate"
title: "Weaviate"
description: "Overview of the ballerinax/weaviate connector for WSO2 Integrator."
---

# Weaviate

Weaviate is an open-source, AI-native vector database that stores objects alongside their vector embeddings, enabling semantic, keyword, and hybrid searches across your data. The Weaviate connector lets Ballerina applications manage collections and objects, run vector and text searches, and administer users, roles, tenants, backups, and replication — all through the Weaviate REST API v1.

## Key Features

- Create, inspect, update, and delete collections and their properties
- Import objects in batches and read, patch, replace, or delete them individually
- Search collections using near-text, near-object, BM25, hybrid, and GraphQL queries
- Aggregate data across collections with flexible filter and grouping options
- Manage multi-tenancy with per-tenant lifecycle controls (activate, deactivate, suspend)
- Administer collection aliases, namespaces, and shard configurations
- Manage backups and exports to filesystem, GCS, S3, and Azure backends
- Administer database users, roles, permissions, and replication operations

## Actions

The Weaviate connector exposes a single client that covers the full Weaviate REST API v1.

| Client | Actions |
|--------|---------|
| `Client` | Collections, Objects, Search, Tenants, Users & Roles, Backups, Exports, Replication, Aliases, Namespaces, Classifications, Cluster |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to provision a Weaviate instance and obtain an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Weaviate** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Weaviate Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-weaviate)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.