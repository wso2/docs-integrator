---
connector: true
connector_name: "amadeus.flightcreateorders"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that creates a flight order through the Amadeus booking engine. The flow authenticates with the Amadeus Flight Create Orders connector, submits a flight order request for a single traveler, and logs the booking confirmation.

**Operations used:**
- **Create Flight Order** : Creates a flight order from a priced flight offer and traveler details.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Create Flight Order]
    B --> C[Amadeus Flight Create Orders Connector]
    C --> D((Amadeus Booking Engine))
```

## Prerequisites

- An Amadeus Enterprise account with access to the Flight Create Orders API, as described in the [Setup Guide](../setup-guide.md)

## Setting up the Amadeus Flight Create Orders integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Amadeus Flight Create Orders connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Amadeus Flight Create Orders connector palette open before selection](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_01_palette.png)

### Step 2: Select the Amadeus Flight Create Orders connector

1. Enter `amadeus flight create orders` in the search field.
2. Select the **Amadeus Flight Create Orders** connector card.

## Configuring the Amadeus Flight Create Orders connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Service Url** : The base URL of the Amadeus Flight Create Orders API.
- **Client Id** : The API key assigned to your Amadeus Enterprise application.
- **Client Secret** : The API secret assigned to your Amadeus Enterprise application.

![Amadeus Flight Create Orders connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_02_connection_config.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Amadeus Flight Create Orders connection visible after saving](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the Amadeus Flight Create Orders API.
- **clientId** (`string`) : The API key assigned to your Amadeus Enterprise application.
- **clientSecret** (`string`) : The API secret assigned to your Amadeus Enterprise application.

## Configuring the Amadeus Flight Create Orders Create Flight Order operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Create Flight Order operation

1. Select **Add Step** in the automation flow.
2. Expand **flightcreateordersClient** to display its operations.

![Amadeus Flight Create Orders connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_04_node_panel.png)

3. Select **Create Flight Order** and enter its required values.

- **Payload** : The flight order data, including the priced flight offer and traveler details.

![Amadeus Flight Create Orders Create Flight Order operation with all values entered before saving](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Create Flight Order result

Add a log action for the returned value, then return to the visual flow.

![Completed Amadeus Flight Create Orders flow with the configured operation](/img/connectors/catalog/ecommerce/amadeus.flightcreateorders/ballerinax_amadeus_flightcreateorders_screenshot_06_complete_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightcreateorders_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/amadeus.flightcreateorders_connector_sample)

## More code examples

The Amadeus Flight Create Orders connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightcreateorders/tree/main/examples/), covering the following use cases:

1. [Round trip flight booking](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightcreateorders/tree/main/examples/round_trip_flight_booking) - Book a round-trip flight order for one traveler with outbound and return itineraries and read back the booking references.

2. [Group trip flight booking](https://github.com/ballerina-platform/module-ballerinax-amadeus.flightcreateorders/tree/main/examples/group_trip_flight_booking) - Book a one-way flight order for a group of travelers with a shared contact and list the travelers recorded on the order.
