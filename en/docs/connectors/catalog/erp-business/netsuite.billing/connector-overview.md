---
connector: true
connector_name: "netsuite.billing"
title: "Oracle NetSuite Billing"
description: "Overview of the Oracle NetSuite Billing connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Billing connector (v4.0.0) provides typed operations for the Billing records of NetSuite through SuiteTalk REST web services: billing accounts, schedules, charges, subscriptions, price plans and usage. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 72 typed operations for 12 record types: billing accounts, schedules, charges, subscriptions, price plans and usage
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Billing connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 72 operations for 12 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Billing Account | `BillingAccount` | Get, List, Create, Update, Upsert, Delete |
| Billing Schedule | `BillingSchedule` | Get, List, Create, Update, Upsert, Delete |
| Billing Revenue Event | `BillingRevenueEvent` | Get, List, Create, Update, Upsert, Delete |
| Charge | `Charge` | Get, List, Create, Update, Upsert, Delete |
| Subscription | `Subscription` | Get, List, Create, Update, Upsert, Delete |
| Subscription Change Order | `SubscriptionChangeOrder` | Get, List, Create, Update, Upsert, Delete |
| Subscription Line | `SubscriptionLine` | Get, List, Create, Update, Upsert, Delete |
| Subscription Plan | `SubscriptionPlan` | Get, List, Create, Update, Upsert, Delete |
| Subscription Term | `SubscriptionTerm` | Get, List, Create, Update, Upsert, Delete |
| Price Book | `PriceBook` | Get, List, Create, Update, Upsert, Delete |
| Price Plan | `PricePlan` | Get, List, Create, Update, Upsert, Delete |
| Usage | `Usage` | Get, List, Create, Update, Upsert, Delete |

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
