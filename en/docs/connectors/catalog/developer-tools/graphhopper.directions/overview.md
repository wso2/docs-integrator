---
connector: true
connector_name: "graphhopper.directions"
title: "GraphHopper Directions"
description: "Overview of the ballerinax/graphhopper.directions connector for WSO2 Integrator."
---

# GraphHopper Directions

The GraphHopper Directions connector integrates with the GraphHopper Directions API to bring route planning, turn-by-turn navigation, travel time matrices, geocoding, map matching, route optimization, and location clustering into Ballerina applications. It authenticates with an API key and communicates with GraphHopper's [cloud service](https://graphhopper.com/api/1).

## Key Features

- Calculate routes between multiple points with turn-by-turn instructions using configurable vehicle profiles
- Compute travel time and distance matrices synchronously or as asynchronous jobs
- Solve vehicle routing problems (VRP) for delivery and service fleets, with asynchronous job support
- Group and cluster locations to optimize territory planning and dispatch
- Generate isochrones showing the area reachable within a given time or distance limit
- Search and reverse-geocode addresses and places
- Map-match GPX tracks to road network segments
- Create, manage, and delete custom routing profiles

## Actions

The connector exposes a single client that covers all GraphHopper Directions API capabilities.

| Client | Actions |
|--------|---------|
| `Client` | Route calculation, isochrone computation, matrix computation, route optimization (VRP), location clustering, geocoding, GPX map matching, custom routing profile management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a GraphHopper account and obtain the API key required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **GraphHopper Directions** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [GraphHopper Directions Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-graphhopper.directions)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.