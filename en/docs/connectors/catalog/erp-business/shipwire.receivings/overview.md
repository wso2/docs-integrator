---
connector: true
connector_name: "shipwire.receivings"
title: "Shipwire Receivings"
description: "Overview of the ballerinax/shipwire.receivings connector for WSO2 Integrator."
---

# Shipwire Receivings

The Shipwire Receivings connector enables Ballerina applications to manage receiving orders (advance ship notices) in [Shipwire](https://www.shipwire.com/), an order fulfillment and logistics platform. It integrates with version 3 of the Shipwire Receivings API to create, update, list, cancel, and complete receivings. Applications can also inspect associated items, holds, shipments, trackings, labels, and instruction recipients.

## Key Features

- Create and update advance ship notices for Shipwire and Shipwire Anywhere warehouses
- List and retrieve receiving orders with optional filters and expanded data
- Cancel receiving orders and their associated labels
- Mark receiving orders as complete
- Retrieve items, holds, shipments, and tracking details for a receiving
- Access receiving labels and instruction recipient contact details
- Read extended attributes attached to a receiving order

## Actions

The `Client` provides direct access to all Shipwire Receivings API operations, covering the full lifecycle of advance ship notices.

| Client | Actions |
|--------|---------|
| `Client` | Listing and retrieving receivings, creating and updating advance ship notices, cancelling receivings and labels, marking receivings complete, reading items, holds, shipments, trackings, labels, extended attributes, and instruction recipients |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a Shipwire account and credentials needed to authenticate with the API.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Shipwire Receivings** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Shipwire Receivings Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-shipwire.receivings)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
