---
connector: true
connector_name: "netsuite.projects"
title: "Oracle NetSuite Projects"
description: "Overview of the Oracle NetSuite Projects connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Projects connector (v4.0.0) provides typed operations for the Projects records of NetSuite through SuiteTalk REST web services: projects, project tasks, resource allocations and construction contracts. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 52 typed operations for 8 record types: projects, project tasks, resource allocations and construction contracts
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Transform operations that create a record from another, for example an invoice from a sales order
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Projects connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 52 operations for 8 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Job | `Job` | Get, List, Create, Update, Upsert, Delete, Transform |
| Job Status | `JobStatus` | Get, List, Create, Update, Upsert, Delete |
| Job Type | `JobType` | Get, List, Create, Update, Upsert, Delete |
| Project Task | `ProjectTask` | Get, List, Create, Update, Upsert, Delete |
| Resource Allocation | `ResourceAllocation` | Get, List, Create, Update, Upsert, Delete |
| Resource Group | `ResourceGroup` | Get, List, Create, Update, Upsert, Delete |
| Construction Contract | `ConstructionContract` | Get, List, Create, Update, Upsert, Delete |
| Construction Estimate | `ConstructionEstimate` | Get, List, Create, Update, Upsert, Delete |

See the **[Action Reference](actions.md)** for the full list of operations, parameters, and sample code for the client.

For custom record types, batch operations, SuiteQL queries and RESTlets, use the [Oracle NetSuite](../netsuite/connector-overview.md) connector, which this connector is built on.

## Documentation

* **[Setup Guide](setup-guide.md)**: Set up NetSuite for the connector: the features, the role and the credentials.

* **[Action Reference](actions.md)**: Full reference for the client: configuration, operations, parameters, return types, and sample code.

* **[Example](example.md)**: Build an integration that gets a record from NetSuite with the connector in the low-code editor.

## How to contribute

As an open source project, Choreo Lab welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Oracle NetSuite Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-netsuite)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
