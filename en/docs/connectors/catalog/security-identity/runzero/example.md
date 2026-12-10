---
connector: true
connector_name: "runzero"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves discovered network assets using the Runzero connector. It connects to the runZero API using a bearer token, requests the asset inventory, and logs the result.

**Operations used:**
- **Get Assets** : Returns the assets discovered by runZero scans.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Assets]
    B --> C[Runzero Connector]
    C --> D((runZero API))
```

## Prerequisites

- A runZero account and an API token. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Runzero integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Runzero connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Runzero connector palette open before selection](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_01_palette.png)

### Step 2: Select the Runzero connector

1. Enter `runzero` in the search field.
2. Select the **Runzero** connector card.

## Configuring the Runzero connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Config** : The runZero API token, bound to a configurable, under the `BearerTokenConfig` auth variant.

![Runzero connection form with all parameters bound before saving](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Runzero connection visible after saving](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **runzeroApiToken** (`string`) : The runZero API token used to authenticate the connection.

## Configuring the Runzero Get Assets operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Assets operation

1. Select **Add Step** in the automation flow.
2. Expand **runzeroClient** to display its operations.

![Runzero connection expanded to display operations before selection](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_04_operations.png)

3. Select **Get Assets**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Keep the pre-filled `asset` variable, which stores the returned asset list.

![Runzero Get Assets operation with all values entered before saving](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the assets were retrieved

![Completed Runzero flow with the configured operation](/img/connectors/catalog/security-identity/runzero/ballerinax_runzero_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/runzero_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/runzero_connector_sample)

## More code examples

The `Runzero` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-runzero/tree/main/examples/), covering the following use cases:

1. [Site asset inventory](https://github.com/ballerina-platform/module-ballerinax-runzero/blob/main/ballerina/examples/site_asset_inventory/site_asset_inventory.md) - List the live assets discovered in a site.
2. [Explorer task monitoring](https://github.com/ballerina-platform/module-ballerinax-runzero/blob/main/ballerina/examples/explorer_task_monitoring/explorer_task_monitoring.md) - Check explorer connectivity and review tasks by status.
