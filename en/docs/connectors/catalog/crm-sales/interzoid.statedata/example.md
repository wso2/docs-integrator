---
connector: true
connector_name: "interzoid.statedata"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that standardizes a free-form state or province name and returns its official two-letter abbreviation using the Interzoid Statedata connector. It connects to the Interzoid API with a license key, standardizes a sample input, and logs the result.

**Operations used:**
- **Get State Abbreviation** : Standardizes a state or province name and returns its two-letter abbreviation.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get State Abbreviation]
    B --> C[Interzoid Statedata Connector]
    C --> D((Interzoid API))
```

## Prerequisites

- An Interzoid account and an API license key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Interzoid Statedata integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Interzoid Statedata connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Interzoid Statedata connector palette open before selection](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_01_palette.png)

### Step 2: Select the Interzoid Statedata connector

1. Enter `interzoid` in the search field.
2. Select the **Interzoid Statedata** connector card.

## Configuring the Interzoid Statedata connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Interzoid API license key, bound to a configurable.

![Interzoid Statedata connection form with all parameters bound before saving](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Interzoid Statedata connection visible after saving](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **interzoidLicenseKey** (`string`) : The Interzoid API license key used to authenticate the connection.

## Configuring the Interzoid Statedata Get State Abbreviation operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get State Abbreviation operation

1. Select **Add Step** in the automation flow.
2. Expand **statedataClient** to display its operations.

![Interzoid Statedata connection expanded to display operations before selection](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_04_operations.png)

3. Select **Get State Abbreviation** and enter the following values.

- **State** : `Ohio`
- **Algorithm** : `ai-medium`
- **Result** : Keep the pre-filled `statedataStateabbreviationresponse` variable, which stores the returned abbreviation.

![Interzoid Statedata Get State Abbreviation operation with all values entered before saving](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the state abbreviation was retrieved

![Completed Interzoid Statedata flow with the configured operation](/img/connectors/catalog/crm-sales/interzoid.statedata/ballerinax_interzoid_statedata_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.statedata_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.statedata_connector_sample)

## More code examples

The `Interzoid Statedata` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-interzoid.statedata/tree/main/examples/), covering the following use cases:

1. [Standardize customer states](https://github.com/ballerina-platform/module-ballerinax-interzoid.statedata/tree/main/examples/standardize_customer_states) - Standardize raw state names and print their two-letter abbreviations.
2. [Validate state inputs](https://github.com/ballerina-platform/module-ballerinax-interzoid.statedata/tree/main/examples/validate_state_inputs) - Report state inputs that differ from their standardized names.
