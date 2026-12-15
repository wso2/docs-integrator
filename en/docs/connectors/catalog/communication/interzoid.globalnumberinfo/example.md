---
connector: true
connector_name: "interzoid.globalnumberinfo"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves geographic and device information for an international phone number using the Interzoid Global Number Info connector. It connects to the Interzoid API, requests information for a given number, and logs the result.

**Operations used:**
- **Get Global Number Info** : Returns country, region, city, language, and mobile device information for a phone number.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Global Number Info]
    B --> C[Interzoid Global Number Info Connector]
    C --> D((Interzoid API))
```

## Prerequisites

- An Interzoid API account and a license key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Interzoid Global Number Info integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Interzoid Global Number Info connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Interzoid Globalnumberinfo connector palette open before selection](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_01_palette.png)

### Step 2: Select the Interzoid Global Number Info connector

1. Enter `interzoid.globalnumberinfo` in the search field.
2. Select the **Interzoid Globalnumberinfo** connector card.

## Configuring the Interzoid Global Number Info connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Interzoid API license key, bound to a configurable.

![Interzoid Globalnumberinfo connection form with all parameters bound before saving](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Interzoid Globalnumberinfo connection visible after saving](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **interzoidLicenseKey** (`string`) : The Interzoid API license key used to authenticate the connection.
- **internationalNumber** (`string`) : The international phone number, with country code, to look up.

## Configuring the Interzoid Global Number Info Get Global Number Info operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Global Number Info operation

1. Select **Add Step** in the automation flow.
2. Expand **globalnumberinfoClient** to display its operations.

![Interzoid Globalnumberinfo connection expanded to display operations before selection](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_04_operations.png)

3. Select **Get Global Number Info**. Bind **Intlnumber** to the `internationalNumber` configurable and set the result.

- **Result** : Keep the pre-filled `globalnumberinfoGlobalnumberinfo` variable, which stores the returned number information.

![Interzoid Globalnumberinfo Get Global Number Info operation with all values entered before saving](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the number information was retrieved

![Completed Interzoid Globalnumberinfo flow with the configured operation](/img/connectors/catalog/communication/interzoid.globalnumberinfo/ballerinax_interzoid_globalnumberinfo_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.globalnumberinfo_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.globalnumberinfo_connector_sample)

## More code examples

The `Interzoid Globalnumberinfo` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-interzoid.globalnumberinfo/blob/main/ballerina/examples), covering the following use cases:

1. [Phone number geolocation](https://github.com/ballerina-platform/module-ballerinax-interzoid.globalnumberinfo/blob/main/ballerina/examples/phone_number_geolocation/phone_number_geolocation.md) - Look up the city, country and primary language of a telephone number.
2. [Mobile number screening](https://github.com/ballerina-platform/module-ballerinax-interzoid.globalnumberinfo/blob/main/ballerina/examples/mobile_number_screening/mobile_number_screening.md) - Screen a list of numbers and report which ones are mobile.
