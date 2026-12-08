---
connector: true
connector_name: "amadeus.flightofferssearch"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that searches for flight offers between two cities on a given date. The integration calls the Amadeus Flight Offers Search API through the Amadeus Flight Offers Search connector and logs the returned offers.

**Operations used:**
- **Get Flight Offers** : Returns a list of flight offers for an origin, a destination, a departure date, and a number of travelers.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Flight Offers]
    B --> C[Amadeus Flight Offers Search Connector]
    C --> D((Amadeus Flight Offers Search API))
```

## Prerequisites

- An Amadeus Enterprise agreement that grants access to the Flight Offers Search API.
- A client ID and client secret issued for your Amadeus application.

## Setting up the Amadeus Flight Offers Search integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Amadeus Flight Offers Search connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Amadeus Flight Offers Search connector palette open before selection](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_01_palette.png)

### Step 2: Select the Amadeus Flight Offers Search connector

1. Enter `amadeus.flightofferssearch` in the search field.
2. Select the **Amadeus Flight Search** connector card from the **ballerinax** organization.

## Configuring the Amadeus Flight Offers Search connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable. Leave the default authentication settings in place.

- **Config** : Bind the `clientId` and `clientSecret` fields of the `auth` record to the `clientId` and `clientSecret` configurable variables.
- **Service Url** : Bind the service URL to the `serviceUrl` configurable variable.

![Amadeus Flight Offers Search connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_02_connection_form.png)

### Step 4: Save the connection

1. Select **Save Connection**.
2. Confirm that the connection appears in the **Connections** section.

![Amadeus Flight Offers Search connection visible in the Connections section after saving](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **clientId** (`string`) : The client ID issued for your Amadeus application.
- **clientSecret** (`string`) : The client secret issued for your Amadeus application.
- **serviceUrl** (`string`) : The base URL of the Amadeus API for your environment.

## Configuring the Amadeus Flight Offers Search Get Flight Offers operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Flight Offers operation

1. Select **Add Step** in the automation flow.
2. Expand **flightofferssearchClient** to display its operations.

![Amadeus Flight Offers Search connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_04_operations_panel.png)

3. Select **Get Flight Offers** and enter its required values.

- **Origin Location Code** : The city or airport code from which the traveler departs, such as `BOS`.
- **Destination Location Code** : The city or airport code to which the traveler goes, such as `PAR`.
- **Departure Date** : The departure date in `YYYY-MM-DD` format, such as `2027-01-15`.
- **Adults** : The number of adult travelers. Set this to `1`.
- **Max** : The maximum number of flight offers to return. Set this to `10`.
- **Result** : The name of the variable that stores the response. Set this to `flightOffers`.

![Amadeus Flight Offers Search Get Flight Offers operation with all values entered before saving](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Flight Offers result

Add a log action that prints the returned flight offers, then return to the visual flow.

![Completed Amadeus Flight Offers Search flow with the configured operation and log action](/img/connectors/catalog/ecommerce/amadeus.flightofferssearch/ballerinax_amadeus_flightofferssearch_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightofferssearch_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightofferssearch_connector_sample)

## More code examples

The `Amadeus Flight Offers Search` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightofferssearch/tree/main/examples/), covering the following use cases:

1. [Cheapest flight search](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightofferssearch/tree/main/examples/cheapest_flight_search) - Search for offers on a route and date, pick the lowest total price and print its itinerary.

2. [Multi-city trip quote](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightofferssearch/tree/main/examples/multi_city_trip_quote) - Request quotes for a three-leg trip with a single search request and compare the offers.
