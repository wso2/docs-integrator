---
connector: true
connector_name: "storecove"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Storecove and discovers the identifier formats that different countries support for Peppol recipients. The automation logs the returned country specifications so you can inspect the result.

**Operations used:**
- **Discover Identifiers** : Retrieves the country-specific identifier types that Storecove supports for Peppol recipient discovery.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Discover Identifiers]
    B --> C[Storecove Connector]
    C --> D((Storecove API))
```

## Prerequisites

- A Storecove account and an API bearer token.

## Setting up the Storecove integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Storecove connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Storecove connector palette open before selection](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_01_palette.png)

### Step 2: Select the Storecove connector

1. Enter `storecove` in the search field.
2. Select the **Storecove** connector card.

## Configuring the Storecove connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Config** : The connection configuration, including the authentication details used to initialize the connector.

![Storecove connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Storecove connection visible after saving](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiKey** (`string`) : The bearer token used to authenticate with the Storecove API.

## Configuring the Storecove Discover Identifiers operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Discover Identifiers operation

1. Select **Add Step** in the automation flow.
2. Expand **storecoveClient** to display its operations.

![Storecove connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_04_operations_panel.png)

3. Select **Discover Identifiers**. This operation has no required parameters.

![Storecove Discover Identifiers operation with all values entered before saving](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Discover Identifiers result

Add a log action for the returned value, then return to the visual flow.

![Completed Storecove flow with the configured operation](/img/connectors/catalog/finance-accounting/storecove/ballerinax_storecove_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/storecove_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/storecove_connector_sample)

## More code examples

The `Storecove` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-storecove/tree/main/examples/), covering the following use cases:

1. [Legal entity onboarding](https://github.com/ballerina-platform/module-ballerinax-storecove/blob/main/examples/legal_entity_onboarding/legal_entity_onboarding.md) - Create a legal entity, register its Peppol and additional tax identifiers, and read it back.
2. [Peppol recipient discovery](https://github.com/ballerina-platform/module-ballerinax-storecove/blob/main/examples/peppol_recipient_discovery/peppol_recipient_discovery.md) - Check whether a recipient exists on the Peppol network and which document types it can receive.
