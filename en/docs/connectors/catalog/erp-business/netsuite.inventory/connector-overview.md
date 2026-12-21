---
connector: true
connector_name: "netsuite.inventory"
title: "Oracle NetSuite Inventory"
description: "Overview of the Oracle NetSuite Inventory connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Inventory connector (v4.0.0) provides typed operations for the Inventory records of NetSuite through SuiteTalk REST web services: items, bins, stock adjustments, counts and transfers. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 289 typed operations for 48 record types: items, bins, stock adjustments, counts and transfers
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Transform operations that create a record from another, for example an invoice from a sales order
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Inventory connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 289 operations for 48 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Inventory Item | `InventoryItem` | Get, List, Create, Update, Upsert, Delete |
| Lot Numbered Inventory Item | `LotNumberedInventoryItem` | Get, List, Create, Update, Upsert, Delete |
| Serialized Inventory Item | `SerializedInventoryItem` | Get, List, Create, Update, Upsert, Delete |
| Assembly Item | `AssemblyItem` | Get, List, Create, Update, Upsert, Delete, Transform |
| Lot Numbered Assembly Item | `LotNumberedAssemblyItem` | Get, List, Create, Update, Upsert, Delete |
| Serialized Assembly Item | `SerializedAssemblyItem` | Get, List, Create, Update, Upsert, Delete |
| Kit Item | `KitItem` | Get, List, Create, Update, Upsert, Delete |
| Item Group | `ItemGroup` | Get, List, Create, Update, Upsert, Delete |
| Non Inventory Purchase Item | `NonInventoryPurchaseItem` | Get, List, Create, Update, Upsert, Delete |
| Non Inventory Resale Item | `NonInventoryResaleItem` | Get, List, Create, Update, Upsert, Delete |
| Non Inventory Sale Item | `NonInventorySaleItem` | Get, List, Create, Update, Upsert, Delete |
| Service Purchase Item | `ServicePurchaseItem` | Get, List, Create, Update, Upsert, Delete |
| Service Resale Item | `ServiceResaleItem` | Get, List, Create, Update, Upsert, Delete |
| Service Sale Item | `ServiceSaleItem` | Get, List, Create, Update, Upsert, Delete |
| Other Charge Purchase Item | `OtherChargePurchaseItem` | Get, List, Create, Update, Upsert, Delete |
| Other Charge Resale Item | `OtherChargeResaleItem` | Get, List, Create, Update, Upsert, Delete |
| Other Charge Sale Item | `OtherChargeSaleItem` | Get, List, Create, Update, Upsert, Delete |
| Description Item | `DescriptionItem` | Get, List, Create, Update, Upsert, Delete |
| Discount Item | `DiscountItem` | Get, List, Create, Update, Upsert, Delete |
| Markup Item | `MarkupItem` | Get, List, Create, Update, Upsert, Delete |
| Payment Item | `PaymentItem` | Get, List, Create, Update, Upsert, Delete |
| Subtotal Item | `SubtotalItem` | Get, List, Create, Update, Upsert, Delete |
| Download Item | `DownloadItem` | Get, List, Create, Update, Upsert, Delete |
| Gift Certificate Item | `GiftCertificateItem` | Get, List, Create, Update, Upsert, Delete |
| Gift Certificate | `GiftCertificate` | Get, List, Update, Upsert |
| Item Collection | `ItemCollection` | Get, List, Create, Update, Upsert, Delete |
| Item Revision | `ItemRevision` | Get, List, Create, Update, Upsert, Delete |
| Units Type | `UnitsType` | Get, List, Create, Update, Upsert, Delete |
| Price Level | `PriceLevel` | Get, List, Create, Update, Upsert, Delete |
| Pricing Group | `PricingGroup` | Get, List, Create, Update, Upsert, Delete |
| Cost Category | `CostCategory` | Get, List, Create, Update, Upsert, Delete |
| Merchandise Hierarchy Level | `MerchandiseHierarchyLevel` | Get, List, Create, Update, Upsert, Delete |
| Merchandise Hierarchy Node | `MerchandiseHierarchyNode` | Get, List, Create, Update, Upsert, Delete |
| Merchandise Hierarchy Version | `MerchandiseHierarchyVersion` | Get, List, Create, Update, Upsert, Delete |
| Commerce Category | `CommerceCategory` | Get, List, Create, Update, Upsert, Delete |
| Site Category | `SiteCategory` | Get, List, Create, Update, Upsert, Delete |
| Ship Item | `ShipItem` | Get, List, Create, Update, Upsert, Delete |
| Bin | `Bin` | Get, List, Create, Update, Upsert, Delete |
| Bin Transfer | `BinTransfer` | Get, List, Create, Update, Upsert, Delete |
| Bin Worksheet | `BinWorksheet` | Get, List, Create, Update, Upsert, Delete |
| Inventory Adjustment | `InventoryAdjustment` | Get, List, Create, Update, Upsert, Delete |
| Inventory Cost Revaluation | `InventoryCostRevaluation` | Get, List, Create, Update, Upsert, Delete |
| Inventory Count | `InventoryCount` | Get, List, Create, Update, Upsert, Delete |
| Inventory Number | `InventoryNumber` | Get, List, Update |
| Inventory Status | `InventoryStatus` | Get, List, Create, Update, Upsert, Delete |
| Inventory Transfer | `InventoryTransfer` | Get, List, Create, Update, Upsert, Delete |
| Transfer Order | `TransferOrder` | Get, List, Create, Update, Upsert, Delete, Transform |
| Intercompany Transfer Order | `IntercompanyTransferOrder` | Get, List, Create, Update, Upsert, Delete, Transform |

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
