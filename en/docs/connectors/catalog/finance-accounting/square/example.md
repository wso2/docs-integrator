---
connector: true
connector_name: "square"
title: "Example"
---

# Example

## What you'll build

This integration connects to Square and retrieves the business locations of the seller that owns the access token. An automation entry point runs the operation once and logs the returned locations.

**Operations used:**
- **List Locations** : Retrieves the locations of the seller

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Locations]
    B --> C[Square Connector]
    C --> D[(Square API)]
```

## Prerequisites

- A Square account and an application registered in the Square Developer Console.
- The access token for the Sandbox or Production environment. Follow the [Setup Guide](setup-guide.md) to get it.

## Setting up the Square integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Square connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Square connector palette open before selection](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_01_palette.png)

### Step 2: Select the Square connector

1. Enter `square` in the search field.
2. Select the **Square** connector card.

## Configuring the Square connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : Connection settings, with the bearer token set in the `auth` record. Switch the field to **Expression** and enter `{auth: {token: squareAccessToken}}`.
- **Service Url** : Set it to the `squareServiceUrl` configurable.

![Square connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **squareClient** appears under **Connections** in the project tree and on the design canvas.

![Square connection visible after saving](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **squareAccessToken** (`string`) : The access token from the Square Developer Console.
- **squareServiceUrl** (`string`) : Square API base URL. Defaults to `https://connect.squareup.com`. Use `https://connect.squareupsandbox.com` for the Sandbox.

## Configuring the Square List Locations operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Locations operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **squareClient** under **Connections** to display its operations.

![Square connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_04_operations_panel.png)

3. Select **List Locations** and enter its values.

- **Result** : Set it to `locations`, the variable that stores the returned locations.

![Square List Locations operation with all values entered before saving](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Locations result

1. Select the **+** below the **List Locations** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `locations.toString()`, and select **Save**.

![Completed Square flow with the configured operation](/img/connectors/catalog/finance-accounting/square/ballerinax_square_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/square_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/square_connector_sample)

## More code examples

The Square connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-square/tree/main/examples/), covering the following use cases:

1. [Customer order payment](https://github.com/ballerina-platform/module-ballerinax-square/tree/main/examples/customer_order_payment) - Create a customer, place an order for them, pay for it and read the payment back to confirm its status.

2. [Catalog item management](https://github.com/ballerina-platform/module-ballerinax-square/tree/main/examples/catalog_item_management) - Publish a catalog item, read it back, find it across all catalog pages and optionally delete it.
