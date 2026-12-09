---
connector: true
connector_name: "interzoid.weatherzip"
title: "Interzoid Weatherzip"
description: "Overview of the ballerinax/interzoid.weatherzip connector for WSO2 Integrator."
---

# Interzoid Weatherzip

The Interzoid Weatherzip connector enables applications to retrieve real-time weather conditions for any US zip code via the Interzoid Current Weather Zip Code API. It returns comprehensive weather data including temperature, wind speed and direction, humidity, visibility, precipitation, wind chill, and heat index for the city and state associated with a given zip code. Each response also reports the remaining credits on your Interzoid API license.

## Key Features

- Retrieve current weather conditions for any US zip code in a single API call
- Read temperature in both Fahrenheit and Celsius units
- Access wind speed, wind direction, and wind chill data
- Monitor relative humidity and visibility in miles
- Track hourly precipitation amounts
- Obtain heat index values when applicable
- View the city and state associated with each queried zip code
- Monitor remaining Interzoid API license credits with every response

## Actions

The connector exposes a single client for querying weather data by zip code.

| Client | Actions |
|--------|---------|
| `Client` | Retrieve current weather conditions by US zip code |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register for an Interzoid account and obtain an API license key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Interzoid Weatherzip** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Interzoid Weatherzip Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-interzoid.weatherzip)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.