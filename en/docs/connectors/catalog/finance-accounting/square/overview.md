---
connector: true
connector_name: "square"
title: "Square"
description: "Overview of the ballerinax/square connector for WSO2 Integrator."
---

# Square

[Square](https://squareup.com/) is a commerce platform that provides payment processing, point-of-sale, online selling, invoicing, and business management tools for sellers of all sizes. The Square connector integrates with the Square Connect API (`2026-09-16`) to let applications automate payments, manage customers and orders, maintain product catalogs, track inventory, and run bookings, loyalty programs, and team operations.

## Key Features

- Accept and manage payments, refunds, payouts, disputes, and cards on file
- Create and track orders, invoices, subscriptions, and payment links
- Maintain customer profiles, groups, segments, and custom attributes
- Manage the item catalog, inventory counts, and catalog images
- Run bookings, loyalty programs, gift cards, and team member schedules
- Manage locations, merchant settings, and devices
- Handle bank accounts and cash drawer operations

## Actions

The Square connector exposes a single client that covers the full breadth of the Square Connect API.

| Client | Actions |
|--------|---------|
| `Client` | Payments, Refunds, Cards, Payouts, Orders, Invoices, Subscriptions, Customers, Catalog, Inventory, Bookings, Loyalty, Gift Cards, Locations, Team Members, Disputes, Bank Accounts, Devices |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Steps to create a Square application, obtain access credentials, and optionally configure OAuth 2.0.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Square** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Square Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-square)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
