---
connector: true
connector_name: "ebay.analytics"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves a seller's eBay listing traffic report and logs the result. It shows how to connect to the eBay Analytics API, bind the connection's credentials to configurable variables, and configure the **Get Traffic Report** operation.

**Operations used:**
- **Get Traffic Report** : Returns data showing how buyers are engaging with the seller's listings, including impressions, engagement rates, listing views, and transaction counts.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Traffic Report]
    B --> C[eBay Analytics Connector]
    C --> D((eBay Analytics API))
```

## Prerequisites

- An [eBay Developers Program](https://developer.ebay.com/) account with a user access token that grants the `sell.analytics.readonly` scope.

## Setting up the eBay Analytics integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Analytics connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Analytics connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_01_palette.png)

### Step 2: Select the eBay Analytics connector

1. Enter `eBay Analytics` in the search field.
2. Select the **eBay Analytics** connector card.

## Configuring the eBay Analytics connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The connection configuration, including the authentication token used to call the eBay Analytics API.
- **Service Url** : The base URL for the eBay Analytics API.

![eBay Analytics connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![eBay Analytics connection visible after saving](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_03_saved_connection.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **analyticsToken** (`string`) : The user access token that grants the `sell.analytics.readonly` scope.
- **serviceUrl** (`string`) : The base URL for the eBay Analytics API.

## Configuring the eBay Analytics Get Traffic Report operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Traffic Report operation

1. Select **Add Step** in the automation flow.
2. Expand **analyticsClient** to display its operations.

![eBay Analytics connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_04_operations_panel.png)

3. Select **Get Traffic Report**. The operation has no required parameters, so leave its fields as they are.

![eBay Analytics Get Traffic Report operation with its result configured before saving](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Traffic Report result

Add a log action for the returned value, then return to the visual flow.

![Completed eBay Analytics flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.analytics/ballerinax_ebay_analytics_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.analytics_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.analytics_connector_sample)

## More code examples

The `eBay Analytics` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.analytics/tree/main/examples/), covering the following use cases:

1. [Seller standards review](https://github.com/ballerina-platform/module-ballerinax-ebay.analytics/blob/main/examples/seller_standards_review/seller_standards_review.md) - List the seller's standards profiles and inspect the current cycle of each program.
2. [Traffic performance report](https://github.com/ballerina-platform/module-ballerinax-ebay.analytics/blob/main/examples/traffic_performance_report/traffic_performance_report.md) - Pull a daily traffic report and compare it with the item-not-as-described customer service rating.
