---
connector: true
connector_name: "interzoid.weatherzip"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the current weather conditions for a US zip code using the Interzoid Weatherzip connector, then logs the result.

**Operations used:**
- **Retrieve Current Weather by Zip Code** : Retrieves real-time weather conditions for a US zip code, including temperature, wind, humidity, and precipitation data.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Retrieve Current Weather by Zip Code]
    B --> C[Interzoid Weatherzip Connector]
    C --> D[(Interzoid Weather API)]
```

## Prerequisites

- An Interzoid account with an active API license key.

## Setting up the Interzoid Weatherzip integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Interzoid Weatherzip connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Interzoid Weatherzip connector palette open before selection](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_01_palette.png)

### Step 2: Select the Interzoid Weatherzip connector

1. Enter `Interzoid Weatherzip` in the search field.
2. Select the **Interzoid Weatherzip** connector card.

## Configuring the Interzoid Weatherzip connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The Interzoid API license key, sent as the `license` query parameter with every request.
- **Service Url** : The base URL of the Interzoid Current Weather Zip Code API.

![Interzoid Weatherzip connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Interzoid Weatherzip connection visible after saving](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **weatherzipLicense** (`string`) : Your Interzoid API license key.
- **weatherzipServiceUrl** (`string`) : The base URL of the Interzoid Current Weather Zip Code API. Defaults to `https://api.interzoid.com`.

## Configuring the Get Weather By Zip Code operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Weather By Zip Code operation

1. Select **Add Step** in the automation flow.
2. Expand **weatherzipClient** to display its operations.

![Interzoid Weatherzip connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_04_operations_panel.png)

3. Select **Get Weather By Zip Code** and enter its required values.

- **Zip** : The US zip code for which weather data is retrieved.

![Interzoid Weatherzip Get Weather By Zip Code operation with all values entered before saving](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Weather By Zip Code result

Add a log action for the returned value, then return to the visual flow.

![Completed Interzoid Weatherzip flow with the configured operation](/img/connectors/catalog/developer-tools/interzoid.weatherzip/ballerinax_interzoid_weatherzip_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.weatherzip_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.weatherzip_connector_sample)

## More code examples

The `Interzoid Weather Zip` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-interzoid.weatherzip/tree/main/examples/), covering the following use cases:

1. [City weather report](https://github.com/ballerina-platform/module-ballerinax-interzoid.weatherzip/tree/main/examples/city_weather_report) - Look up the current weather for a list of US zip codes and print a summary line for each.
2. [Weather alert monitor](https://github.com/ballerina-platform/module-ballerinax-interzoid.weatherzip/tree/main/examples/weather_alert_monitor) - Flag zip codes whose wind speed or temperature crosses configured thresholds.
