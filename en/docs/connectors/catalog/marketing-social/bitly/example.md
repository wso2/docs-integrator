---
connector: true
connector_name: "bitly"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that shortens a long URL into a Bitlink using the Bitly connector. The integration creates a connection to Bitly, runs the shorten operation, and logs the resulting short link.

**Operations used:**
- **createBitlink** : Shortens a long URL into a Bitlink, optionally specifying the domain and group to create the link in.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[createBitlink]
    B --> C[Bitly Connector]
    C --> D[(Bitly)]
```

## Prerequisites

- A Bitly personal access token. See the [setup guide](setup-guide.md) for the steps to generate one.

## Setting up the Bitly integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Bitly connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Bitly connector palette open before selection](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_01_palette.png)

### Step 2: Select the Bitly connector

1. Enter `bitly` in the search field.
2. Select the **Bitly** connector card.

## Configuring the Bitly connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The connection configuration, including the Bitly personal access token used for authentication.
- **Service Url** : The base URL of the Bitly API.

![Bitly connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Bitly connection visible after saving](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **token** (`string`) : Your Bitly personal access token.
- **serviceUrl** (`string`) : The base URL of the Bitly API.

## Configuring the Bitly createBitlink operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the createBitlink operation

1. Select **Add Step** in the automation flow.
2. Expand **bitlyClient** to display its operations.

![Bitly connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_04_operations_panel.png)

3. Select **createBitlink** and enter its required values.

- **Payload** : The long URL to shorten, with optional domain and group.

![Bitly createBitlink operation with all values entered before saving](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the createBitlink result

Add a log action for the returned value, then return to the visual flow.

![Completed Bitly flow with the configured operation](/img/connectors/catalog/marketing-social/bitly/ballerinax_bitly_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/bitly_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/bitly_connector_sample)

## More code examples

The `Bitly` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-bitly/tree/main/examples/), covering the following use cases:

- [short_link_lifecycle](https://github.com/ballerina-platform/module-ballerinax-bitly/blob/main/examples/short_link_lifecycle/short_link_lifecycle.md) - Create a Bitlink, tag it and read its click summary.
- [group_link_analytics](https://github.com/ballerina-platform/module-ballerinax-bitly/blob/main/examples/group_link_analytics/group_link_analytics.md) - List the Bitlinks of a group and report the top countries for each.
