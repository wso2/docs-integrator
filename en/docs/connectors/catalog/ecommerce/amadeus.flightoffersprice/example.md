---
connector: true
connector_name: "amadeus.flightoffersprice"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that submits flight offers to the Amadeus Flight Offers Price API to confirm their final price and availability. The integration calls the Amadeus Flight Offers Price connector and logs the confirmed fares.

**Operations used:**
- **Quote Air Offers** : Confirms the price and availability of one or more flight offers.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Quote Air Offers]
    B --> C[Amadeus Flight Offers Price Connector]
    C --> D((Amadeus Flight Offers Price API))
```

## Prerequisites

- An Amadeus Enterprise agreement with access to the Flight Offers Price API
- The API key and API secret issued for your registered application
- The API base URL for your environment

## Setting up the Amadeus Flight Offers Price integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Amadeus Flight Offers Price connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Amadeus Flight Offers Price connector palette open before selection](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_01_palette.png)

### Step 2: Select the Amadeus Flight Offers Price connector

1. Enter `Amadeus Flight Price` in the search field.
2. Select the **Amadeus Flight Price** connector card.

## Configuring the Amadeus Flight Offers Price connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The connection configuration. Bind the client ID and client secret to configurable variables.
- **Service Url** : The API base URL for your environment. Bind it to a configurable variable.

![Amadeus Flight Offers Price connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Amadeus Flight Offers Price connection visible after saving](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The API base URL for your Amadeus environment.
- **clientId** (`string`) : The API key issued for your registered application.
- **clientSecret** (`string`) : The API secret issued for your registered application.

## Configuring the Amadeus Flight Offers Price Quote Air Offers operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Quote Air Offers operation

1. Select **Add Step** in the automation flow.
2. Expand **flightofferspriceClient** to display its operations.

![Amadeus Flight Offers Price connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_04_operations_panel.png)

3. Select **Quote Air Offers** and enter its required values.

- **Payload** : The list of criteria to confirm the price of the flight offers. This example uses an empty `flightOffers` list, so replace it with offers returned from a flight search before you run the integration.
- **Headers** : Optional headers to send with the request. Leave the default empty record.
- **Force Class** : Whether to force pricing with the booking class specified in the offer. Leave it as **False** to get the best available price.

![Amadeus Flight Offers Price Quote Air Offers operation with all values entered before saving](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Quote Air Offers result

1. Select **Add Step** after the operation.
2. Select **log**, then select **printInfo**.
3. Enter `Flight offers priced` as the message, and set **response** to the result variable.
4. Select **Save**, then return to the visual flow.

![Completed Amadeus Flight Offers Price flow with the configured operation](/img/connectors/catalog/ecommerce/amadeus.flightoffersprice/amadeus_flightoffersprice_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightoffersprice_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightoffersprice_connector_sample)

## More code examples

The `Amadeus Flight Offers Price` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightoffersprice/tree/main/examples/), covering the following use cases:

1. [Round trip fare quote](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightoffersprice/tree/main/examples/round_trip_fare_quote) - Confirm the price of a round-trip flight offer and print the fare per offer and traveler.

2. [Baggage cost comparison](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightoffersprice/tree/main/examples/baggage_cost_comparison) - Price one flight offer with and without extra bag options and compare the cost of checked baggage.
