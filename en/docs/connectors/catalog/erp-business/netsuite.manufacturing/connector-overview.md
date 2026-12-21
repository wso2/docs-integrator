---
connector: true
connector_name: "netsuite.manufacturing"
title: "Oracle NetSuite Manufacturing"
description: "Overview of the Oracle NetSuite Manufacturing connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Manufacturing connector (v4.0.0) provides typed operations for the Manufacturing records of NetSuite through SuiteTalk REST web services: bills of materials, routings, work orders and assembly builds. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 77 typed operations for 12 record types: bills of materials, routings, work orders and assembly builds
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Transform operations that create a record from another, for example an invoice from a sales order
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Manufacturing connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 77 operations for 12 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Bom | `Bom` | Get, List, Create, Update, Upsert, Delete |
| Bom Revision | `BomRevision` | Get, List, Create, Update, Upsert, Delete |
| Manufacturing Cost Template | `ManufacturingCostTemplate` | Get, List, Create, Update, Upsert, Delete |
| Manufacturing Routing | `ManufacturingRouting` | Get, List, Create, Update, Upsert, Delete |
| Manufacturing Operation Task | `ManufacturingOperationTask` | Get, List, Create, Update, Upsert, Delete |
| Work Order | `WorkOrder` | Get, List, Create, Update, Upsert, Delete, Transform |
| Work Order Issue | `WorkOrderIssue` | Get, List, Create, Update, Upsert, Delete |
| Work Order Completion | `WorkOrderCompletion` | Get, List, Create, Update, Upsert, Delete |
| Work Order Close | `WorkOrderClose` | Get, List, Create, Update, Upsert, Delete |
| Assembly Build | `AssemblyBuild` | Get, List, Create, Update, Upsert, Delete, Transform |
| Assembly Unbuild | `AssemblyUnbuild` | Get, List, Create, Update, Upsert, Delete |
| Item Supply Plan | `ItemSupplyPlan` | Get, List, Create, Update, Upsert, Delete |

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
