---
connector: true
connector_name: "ebay.account"
title: "eBay Account"
description: "Overview of the ballerinax/ebay.account connector for WSO2 Integrator."
---

# eBay Account

The eBay Account connector enables applications to integrate with the [eBay Account API](https://developer.ebay.com/api-docs/sell/account/overview.html), allowing sellers to configure their eBay seller accounts programmatically. It supports managing business policies (fulfillment, payment, and return), seller-defined custom policies, seller program enrollment, sales tax tables, and account information such as privileges, subscriptions, and KYC status.

## Key Features

- Create, read, update, and delete fulfillment, payment, and return business policies
- Manage seller-defined custom policies across eBay marketplaces
- Opt in to and out of eBay seller programs and list enrolled programs
- Maintain per-jurisdiction sales tax tables with individual and bulk update support
- Retrieve seller privileges, subscriptions, and shipping rate tables
- Check seller KYC status and advertising eligibility
- Query payments program status and onboarding progress

## Actions

The eBay Account connector provides a single client for interacting with the eBay Account API.

| Client | Actions |
|--------|---------|
| `Client` | Custom policies, Fulfillment policies, Payment policies, Return policies, Sales tax management, Seller programs, Privileges, Subscriptions, KYC status, Advertising eligibility |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer application, configure OAuth settings, and obtain the credentials needed to connect.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Account** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Account Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.account)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.