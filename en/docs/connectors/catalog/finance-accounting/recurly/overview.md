---
connector: true
connector_name: "recurly"
title: "Recurly"
description: "Overview of the ballerinax/recurly connector for WSO2 Integrator."
---

# Recurly

Recurly is a subscription management and recurring billing platform that handles customer accounts, billing information, plans, subscriptions, invoices, coupons, and payment collection for subscription businesses. The Recurly connector lets applications manage the full billing lifecycle through the Recurly V3 REST API (version `v2021-02-25`). It supports both the US region (`https://v3.recurly.com`) and the EU region (`https://v3.eu.recurly.com`).

## Key Features

- Create and maintain customer accounts, billing information, shipping addresses, and account notes
- Define plans, add-ons, items, and price segments, and manage subscriptions including pause, cancel, reactivate, and plan changes
- Generate, collect, refund, and void invoices, and track line items, credit payments, and transactions
- Create coupons, unique coupon codes, gift cards, and redemptions
- Manage external subscriptions, external products, and external invoices for app-store billing
- Export data and review usage, entitlements, dunning campaigns, and business entities

## Actions

The Recurly connector exposes a single client that covers the entire Recurly V3 API surface.

| Client | Actions |
|--------|---------|
| `Client` | Account management, subscription lifecycle, plan and add-on configuration, invoice and payment collection, coupon and gift card management, external billing, usage tracking, data export |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to sign in to Recurly, select a site, and generate a private API key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Recurly** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Recurly Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-recurly)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
