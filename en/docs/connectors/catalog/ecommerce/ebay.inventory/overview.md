---
connector: true
connector_name: "ebay.inventory"
title: "eBay Inventory"
description: "Overview of the ballerinax/ebay.inventory connector for WSO2 Integrator."
---

# eBay Inventory

The eBay Inventory connector provides programmatic access to the eBay Sell Inventory API, enabling sellers to create and manage inventory items, product compatibility lists, inventory item groups, offers, and fulfillment locations. It supports both individual and bulk operations, covering up to 25 SKUs per call, and allows integrations to draft, preview, publish, and withdraw eBay marketplace listings. The connector works with eBay Sell Inventory API version 1.18.8.

## Key Features

- Create, replace, retrieve, and delete inventory items individually or in bulk (up to 25 SKUs per call)
- Manage product compatibility lists to associate vehicle or device fitment data with inventory items
- Organize multi-variation listings using inventory item groups
- Create, update, publish, and withdraw offers individually or by inventory item group
- Preview estimated listing fees before publishing an offer
- Bulk-update prices and available quantities across multiple offers at once
- Migrate existing active eBay listings into the Inventory API model in bulk
- Create, enable, disable, and manage fulfillment inventory locations and their SKU mappings

## Actions

The connector exposes a single client for all inventory and offer management operations against the eBay Sell Inventory API.

| Client | Actions |
|--------|---------|
| `Client` | Inventory item CRUD and bulk operations, product compatibility management, inventory item group management, offer lifecycle (create, update, publish, withdraw, fees), inventory location management, SKU location mappings, bulk listing migration |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an eBay developer application, configure OAuth scopes, and obtain the access token required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Inventory** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Inventory Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.inventory)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.