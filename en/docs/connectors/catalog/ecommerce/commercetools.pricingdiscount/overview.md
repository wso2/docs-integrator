---
connector: true
connector_name: "commercetools.pricingdiscount"
title: "Commercetools Pricing Discount"
description: "Overview of the ballerinax/commercetools.pricingdiscount connector for WSO2 Integrator."
---

# Commercetools Pricing Discount

The commercetools Pricing Discount connector enables applications to manage cart discounts, discount codes, product discounts, and tax categories within a commercetools Project. It integrates with the commercetools HTTP API v1, allowing merchants to run promotions, issue checkout codes, and maintain tax configurations across their composable commerce platform. Authentication is handled through the OAuth 2.0 client credentials grant using a commercetools API client.

## Key Features

- Create, query, update, and delete cart discounts by ID or by key
- Create, query, update, and delete discount codes that apply cart discounts at checkout
- Create, query, update, and delete product discounts by ID or by key
- Look up the product discount that matches a specific product price
- Create, query, update, and delete tax categories and their tax rates
- Support versioned update actions to protect against concurrent modifications
- Authenticate securely using OAuth 2.0 client credentials

## Actions

The connector exposes a single client for interacting with commercetools pricing and discount resources.

| Client | Actions |
|--------|---------|
| `Client` | Cart discount management, discount code management, product discount management, tax category management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a commercetools API client and obtain the credentials needed to connect.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: A step-by-step guide to listing the cart discounts of a commercetools project with the connector.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [commercetools Pricing Discount Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-commercetools.pricingdiscount)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.