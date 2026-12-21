---
connector: true
connector_name: "netsuite.sales"
title: "Oracle NetSuite Sales"
description: "Overview of the Oracle NetSuite Sales connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Sales connector (v4.0.0) provides typed operations for the Sales records of NetSuite through SuiteTalk REST web services: customers, contacts, opportunities, estimates, sales orders, fulfillments, invoices, payments, refunds and returns. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 230 typed operations for 34 record types: customers, contacts, opportunities, estimates, sales orders, fulfillments, invoices, payments, refunds and returns
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Transform operations that create a record from another, for example an invoice from a sales order
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Sales connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 230 operations for 34 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Customer | `Customer` | Get, List, Create, Update, Upsert, Delete, Transform |
| Contact | `Contact` | Get, List, Create, Update, Upsert, Delete |
| Opportunity | `Opportunity` | Get, List, Create, Update, Upsert, Delete, Transform |
| Estimate | `Estimate` | Get, List, Create, Update, Upsert, Delete, Transform |
| Sales Order | `SalesOrder` | Get, List, Create, Update, Upsert, Delete, Transform |
| Item Fulfillment | `ItemFulfillment` | Get, List, Create, Update, Upsert, Delete |
| Fulfillment Request | `FulfillmentRequest` | Get, List, Create, Update, Upsert, Delete |
| Invoice | `Invoice` | Get, List, Create, Update, Upsert, Delete, Transform |
| Cash Sale | `CashSale` | Get, List, Create, Update, Upsert, Delete, Transform |
| Cash Refund | `CashRefund` | Get, List, Create, Update, Upsert, Delete, Transform |
| Customer Payment | `CustomerPayment` | Get, List, Create, Update, Upsert, Delete, Transform |
| Customer Deposit | `CustomerDeposit` | Get, List, Create, Update, Upsert, Delete, Transform |
| Deposit Application | `DepositApplication` | Get, List, Update, Delete |
| Customer Refund | `CustomerRefund` | Get, List, Create, Update, Upsert, Delete |
| Credit Memo | `CreditMemo` | Get, List, Create, Update, Upsert, Delete, Transform |
| Return Authorization | `ReturnAuthorization` | Get, List, Create, Update, Upsert, Delete, Transform |
| Customer Category | `CustomerCategory` | Get, List, Create, Update, Upsert, Delete |
| Customer Status | `CustomerStatus` | Get, List, Create, Update, Upsert, Delete |
| Customer Message | `CustomerMessage` | Get, List, Create, Update, Upsert, Delete |
| Customer Subsidiary Relationship | `CustomerSubsidiaryRelationship` | Get, List, Create, Update, Upsert, Delete |
| Customer Health Overview | `CustomerHealthOverview` | Get, List, Update, Upsert |
| Customer Health Score | `CustomerHealthScore` | Get, List, Update, Upsert |
| Contact Category | `ContactCategory` | Get, List, Create, Update, Upsert, Delete |
| Contact Role | `ContactRole` | Get, List, Create, Update, Upsert, Delete |
| Partner | `Partner` | Get, List, Create, Update, Upsert, Delete |
| Partner Category | `PartnerCategory` | Get, List, Create, Update, Upsert, Delete |
| Competitor | `Competitor` | Get, List, Create, Update, Upsert, Delete |
| Lead Source | `LeadSource` | Get, List, Create, Update, Upsert, Delete |
| Sales Role | `SalesRole` | Get, List, Create, Update, Upsert, Delete |
| Win Loss Reason | `WinLossReason` | Get, List, Create, Update, Upsert, Delete |
| Promotion Code | `PromotionCode` | Get, List, Create, Update, Upsert, Delete |
| Coupon Code | `CouponCode` | Get, List, Create, Update, Upsert, Delete |
| Sales Price Rule | `SalesPriceRule` | Get, List, Create, Update, Upsert, Delete |
| Sales Price Rule Entry | `SalesPriceRuleEntry` | Get, List, Create, Update, Upsert, Delete |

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
