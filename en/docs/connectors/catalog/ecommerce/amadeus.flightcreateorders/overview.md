---
connector: true
connector_name: "amadeus.flightcreateorders"
title: "Amadeus Flight Create Orders"
description: "Overview of the ballerinax/amadeus.flightcreateorders connector for WSO2 Integrator."
---

# Amadeus Flight Create Orders

The Amadeus Flight Create Orders connector lets Ballerina applications book flights through the Amadeus booking engine. It integrates with the Amadeus Flight Create Orders API (v1.10.0) to create flight orders from priced flight offers returned by the Amadeus Flight Offers Price API. The connector authenticates using the OAuth 2.0 client credentials grant and targets the production Amadeus Enterprise environment by default.

## Key Features

- Create flight orders from priced flight offers returned by the Flight Offers Price API
- Attach traveler identity, date of birth, name, and contact details to a booking
- Associate loyalty program memberships with individual travelers
- Provide a shared contact and group-level details for multi-traveler orders
- Include ticketing agreements and free-text remarks with an order
- Supply forms of payment where the Amadeus Enterprise account supports them
- Authenticate using the OAuth 2.0 client credentials grant
- Target both the production and test Amadeus API environments

## Actions

The connector exposes a single client for submitting flight order requests to the Amadeus booking engine.

| Client | Actions |
|--------|---------|
| `Client` | Flight order creation |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain Amadeus Enterprise API credentials required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Amadeus Flight Create Orders** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Amadeus Flight Create Orders Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightcreateorders)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.