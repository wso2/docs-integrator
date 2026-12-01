---
connector: true
connector_name: "weaviate"
title: "Weaviate"
description: "Overview of the ballerinax/weaviate connector for WSO2 Integrator."
---

# Weaviate

Weaviate is an open-source, AI-native vector database that stores objects alongside their vector embeddings, enabling semantic, keyword, and hybrid search over data. The Weaviate connector lets applications manage collections, import and query objects, run vector and keyword searches, and administer users, roles, tenants, backups, and replication, all via version 1 of the Weaviate REST API.

## Key Features

- Create, inspect, update, and delete collections and their properties
- Import objects in batches and read, patch, replace, or delete them individually
- Search collections with near-text, near-object, BM25, and hybrid queries
- Execute raw GraphQL queries and batched GraphQL requests against Weaviate
- Manage multi-tenancy: create, update, list, and remove tenants
- Administer database users, roles, and permissions
- Create and restore backups, and export data to external storage backends
- Monitor cluster nodes, shards, replication operations, and distributed tasks

## Actions

The Weaviate connector exposes a single client that covers all REST API operations across collections, objects, search, administration, and infrastructure management.

| Client | Actions |
|--------|---------|
| `Client` | Collections management, object CRUD and batch operations, BM25/hybrid/near-text/near-object search, GraphQL queries, user and role administration, tenant management, alias and namespace management, backup and export operations, replication and cluster monitoring |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to provision a Weaviate instance and obtain an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Weaviate Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-weaviate)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
