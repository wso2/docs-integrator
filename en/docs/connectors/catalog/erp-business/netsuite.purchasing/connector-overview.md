---
connector: true
connector_name: "netsuite.purchasing"
title: "Oracle NetSuite Purchasing"
description: "Overview of the Oracle NetSuite Purchasing connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Purchasing connector (v4.0.0) provides typed operations for the Purchasing records of NetSuite through SuiteTalk REST web services: vendors, purchase orders, receipts, vendor bills, payments, credits and returns. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 110 typed operations for 16 record types: vendors, purchase orders, receipts, vendor bills, payments, credits and returns
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Transform operations that create a record from another, for example an invoice from a sales order
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Purchasing connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 110 operations for 16 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Vendor | `Vendor` | Get, List, Create, Update, Upsert, Delete, Transform |
| Vendor Category | `VendorCategory` | Get, List, Create, Update, Upsert, Delete |
| Vendor Subsidiary Relationship | `VendorSubsidiaryRelationship` | Get, List, Create, Update, Upsert, Delete |
| Purchase Requisition | `PurchaseRequisition` | Get, List, Create, Update, Upsert, Delete, Transform |
| Purchase Contract | `PurchaseContract` | Get, List, Create, Update, Upsert, Delete |
| Blanket Purchase Order | `BlanketPurchaseOrder` | Get, List, Create, Update, Upsert, Delete |
| Purchase Order | `PurchaseOrder` | Get, List, Create, Update, Upsert, Delete, Transform |
| Inbound Shipment | `InboundShipment` | Get, List, Create, Update, Upsert, Delete |
| Item Receipt | `ItemReceipt` | Get, List, Create, Update, Upsert, Delete |
| Vendor Bill | `VendorBill` | Get, List, Create, Update, Upsert, Delete, Transform |
| Vendor Payment | `VendorPayment` | Get, List, Create, Update, Upsert, Delete |
| Vendor Prepayment | `VendorPrepayment` | Get, List, Create, Update, Upsert, Delete, Transform |
| Vendor Prepayment Application | `VendorPrepaymentApplication` | Get, List, Create, Update, Upsert, Delete |
| Vendor Credit | `VendorCredit` | Get, List, Create, Update, Upsert, Delete |
| Vendor Return Authorization | `VendorReturnAuthorization` | Get, List, Create, Update, Upsert, Delete, Transform |
| Payment Run | `PaymentRun` | Get, List, Create, Update, Upsert, Delete |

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
