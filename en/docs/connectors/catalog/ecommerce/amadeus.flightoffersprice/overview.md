---
connector: true
connector_name: "amadeus.flightoffersprice"
title: "Amadeus Flight Offers Price"
description: "Overview of the ballerinax/amadeus.flightoffersprice connector for WSO2 Integrator."
---

# Amadeus Flight Offers Price

The Amadeus Flight Offers Price connector integrates with the [Amadeus Flight Offers Price API](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-price), which confirms the final price and availability of flight offers before they are booked. It allows applications to submit one or more flight offers returned from a flight search and receive back confirmed fares, booking requirements, and optional ancillary services. Authentication is handled automatically using the OAuth 2.0 client credentials grant.

## Key Features

- Confirm the price and availability of one or more flight offers before booking
- Include optional extras such as extra bags and other ancillary services in the pricing response
- Retrieve detailed fare rules alongside the confirmed price
- Force the use of a specific booking class when pricing a flight offer
- Obtain traveler-level fare breakdowns within a single pricing call
- Authenticate automatically using OAuth 2.0 client credentials, with tokens fetched and refreshed without manual intervention

## Actions

The connector exposes a single client for interacting with the Amadeus Flight Offers Price API.

| Client | Actions |
|--------|---------|
| `Client` | Flight offer pricing, fare confirmation, ancillary service pricing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain Amadeus Enterprise API credentials and configure the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Step-by-step guide to confirming flight offer prices with the Amadeus Flight Offers Price connector.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Amadeus Flight Offers Price Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightoffersprice)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.