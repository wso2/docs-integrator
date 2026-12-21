---
connector: true
connector_name: "netsuite"
title: "Oracle NetSuite"
description: "Overview of the Oracle NetSuite connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite connector (v4.0.0) provides programmatic access to NetSuite through SuiteTalk REST web services, enabling you to read and write any standard or custom record, run SuiteQL queries and call RESTlets from your Choreo Integrator integrations.

## Key features

- Create, read, update, upsert and delete operations for every standard and custom record type, with the record type as a parameter
- Batch operations for up to 100 records in a request, processed as asynchronous jobs with an idempotency key
- Record transformations, for example a sales order to an invoice, and prefilled create, edit and transform forms
- SuiteQL queries with the result as a stream that fetches the pages as it needs them
- Metadata of the record types of the account, custom record types and custom fields included
- RESTlet calls for SuiteScript logic that is deployed in the account
- OAuth 2.0 client credentials (M2M) authentication with a certificate, and token-based authentication (TBA)

## Actions

Actions are operations you invoke on NetSuite from your integration, such as reading a customer, creating a sales order, running a query or starting a batch job. The Oracle NetSuite connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | Record operations, batch operations and asynchronous jobs, transformations and forms, attachments, SuiteQL, metadata, RESTlets |

See the **[Action Reference](actions.md)** for the full list of operations, parameters, and sample code for the client.

## Typed connectors for business areas

This connector takes the record type as a parameter and works with records as JSON. For typed records and named operations such as `createSalesOrder` and `getVendor`, use the connectors of the business areas, which are built on this one and take the same configuration:

| Connector | Records |
|-----------|---------|
| [Oracle NetSuite Sales](../netsuite.sales/connector-overview.md) | Customers, contacts, opportunities, estimates, sales orders, fulfillments, invoices, payments, refunds and returns |
| [Oracle NetSuite CRM](../netsuite.crm/connector-overview.md) | Campaigns, support cases, activities and messages |
| [Oracle NetSuite Purchasing](../netsuite.purchasing/connector-overview.md) | Vendors, purchase orders, receipts, vendor bills, payments, credits and returns |
| [Oracle NetSuite Inventory](../netsuite.inventory/connector-overview.md) | Items, bins, stock adjustments, counts and transfers |
| [Oracle NetSuite Manufacturing](../netsuite.manufacturing/connector-overview.md) | Bills of materials, routings, work orders and assembly builds |
| [Oracle NetSuite Finance](../netsuite.finance/connector-overview.md) | Accounts, journals, banking, budgets, currencies, taxes, payment instruments and revenue recognition |
| [Oracle NetSuite Billing](../netsuite.billing/connector-overview.md) | Billing accounts, schedules, charges, subscriptions, price plans and usage |
| [Oracle NetSuite HR](../netsuite.hr/connector-overview.md) | Employees, payroll, time tracking, time off and expenses |
| [Oracle NetSuite Projects](../netsuite.projects/connector-overview.md) | Projects, project tasks, resource allocations and construction contracts |
| [Oracle NetSuite Company](../netsuite.company/connector-overview.md) | Subsidiaries, departments, classes, locations and websites |

Batch operations, attachments, forms, SuiteQL queries, RESTlets and custom record types are available in this connector only.

## Documentation

* **[Setup Guide](setup-guide.md)**: Enable REST web services in NetSuite, create a role and an integration record, and get the credentials for OAuth 2.0 or token-based authentication.

* **[Action Reference](actions.md)**: Full reference for the client: configuration, operations, parameters, return types, and sample code.

* **[Example](example.md)**: Build an integration that gets a record from NetSuite with the connector in the low-code editor.

## Versions

Version 4.0.0 replaces the SOAP-based implementation of earlier versions. Oracle is removing SOAP web services from NetSuite (the 2020.2 endpoint that version 3.x uses is disabled with release 2027.2, and all SOAP endpoints with 2028.2), so version 4.0.0 is not backward compatible with 3.x. If you still need SOAP web services, use version 3.x of the connector ([3.3.0 on Ballerina Central](https://central.ballerina.io/ballerinax/netsuite/3.3.0)) until you move to version 4.0.0.

## How to contribute

As an open source project, Choreo Lab welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Oracle NetSuite Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-netsuite)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
