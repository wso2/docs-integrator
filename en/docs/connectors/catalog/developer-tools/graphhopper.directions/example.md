---
connector: true
connector_name: "graphhopper.directions"
title: "Example"
---

# Example

## What you'll build

This example shows how to connect to GraphHopper Directions from a WSO2 Integrator automation and calculate a route between two waypoints.

**Operations used:**
- **Get Route** : Calculates a route between two or more waypoints via a GET request, returning turn-by-turn instructions, total distance, travel time, and optional path details.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Route]
    B --> C[GraphHopper Directions Connector]
    C --> D[(GraphHopper Directions API)]
```

## Prerequisites

- A GraphHopper account with an API key generated for the Directions API.

## Setting up the GraphHopper Directions integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the GraphHopper Directions connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![GraphHopper Directions connector palette open before selection](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_01_palette.png)

### Step 2: Select the GraphHopper Directions connector

1. Enter `graphhopper.directions` in the search field.
2. Select the **GraphHopper Directions** connector card.

## Configuring the GraphHopper Directions connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The API key used to authenticate requests. Switch to **Expression** mode and enter `{'key: graphhopperDirectionsApiKey}`, binding `graphhopperDirectionsApiKey` to a new configurable.
- **Service Url** : URL of the target service. Bound to a new configurable `graphhopperDirectionsServiceUrl`, keeping the connector's own default value `https://graphhopper.com/api/1`.

![GraphHopper Directions connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![GraphHopper Directions connection visible after saving](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_03_saved_connection.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **graphhopperDirectionsApiKey** (`string`) : Your GraphHopper API key. Leave empty in source control and set it only in a local, untracked `Config.toml`.
- **graphhopperDirectionsServiceUrl** (`string`) : The GraphHopper Directions API base URL. Defaults to `https://graphhopper.com/api/1`.

## Configuring the GraphHopper Directions Get Route operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Route operation

1. Select **Add Step** in the automation flow.
2. Expand **directionsClient** to display its operations.

![GraphHopper Directions connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_04_expanded_operations.png)

3. Select **Get Route** and enter its required values.

- **Point** : Route waypoints in `latitude,longitude` format; specify at least two (start and destination). Switch to **Expression** mode and enter `["52.517037,13.388860", "52.529407,13.397634"]`.

![GraphHopper Directions Get Route operation with all values entered before saving](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_05_completed_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Route result

Add a log action for the returned value, then return to the visual flow.

![Completed GraphHopper Directions flow with the configured operation](/img/connectors/catalog/developer-tools/graphhopper.directions/ballerinax_graphhopper_directions_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/graphhopper.directions_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/graphhopper.directions_connector_sample)

## More code examples

The `GraphHopper Directions` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-graphhopper.directions/blob/main/examples), covering the following use cases:

1. [Route travel planner](https://github.com/ballerina-platform/module-ballerinax-graphhopper.directions/blob/main/examples/route_travel_planner/route_travel_planner.md) - Geocode two addresses, calculate the car route between them and compute the area reachable from the origin.
2. [Delivery route optimization](https://github.com/ballerina-platform/module-ballerinax-graphhopper.directions/blob/main/examples/delivery_route_optimization/delivery_route_optimization.md) - Submit a delivery optimization job for a van and poll until the optimized route is ready.
