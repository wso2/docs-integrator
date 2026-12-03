---
connector: true
connector_name: "amadeus.flightofferssearch"
title: "Amadeus Flight Offers Search"
description: "Overview of the ballerinax/amadeus.flightofferssearch connector for WSO2 Integrator."
---

# Amadeus Flight Offers Search

The Amadeus Flight Offers Search connector integrates with [Amadeus](https://amadeus.com/), a global travel technology company, to search and price flight offers via the [Flight Offers Search API](https://developers.amadeus.com/self-service/category/flights/api-doc/flight-offers-search). It enables applications to retrieve available flights for a given route, date, and set of travellers, supporting both simple one-way or round-trip searches and complex multi-city itineraries. This connector supports version 2.9.1 of the Amadeus Flight Offers Search API.

## Key Features

- Search flight offers by origin, destination, departure date, and number of travellers
- Filter results by travel class, preferred airlines, non-stop preference, currency, and maximum price
- Run advanced multi-city searches by posting a full structured search request body
- Retrieve priced itinerary details including airline codes, flight numbers, and departure and arrival times
- Access supplementary dictionaries for carriers, aircraft types, locations, and currencies alongside search results
- Authenticate using the OAuth 2.0 client credentials grant with automatic token fetching and refresh

## Actions

The `Client` provides remote operations for retrieving and pricing flight offers from the Amadeus Flight Offers Search API.

| Client | Actions |
|--------|---------|
| `Client` | Flight offer search by query parameters, advanced flight offer search by POST request |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain Amadeus Enterprise API credentials required to use the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Amadeus Flight Offers Search** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Amadeus Flight Offers Search Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightofferssearch)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.