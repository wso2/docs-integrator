---
connector: true
connector_name: "ebay.inventory"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that retrieves an inventory item from the eBay Inventory API by its seller-defined SKU and logs the item details. The integration runs as an automation, so it starts when you run it and doesn't need an incoming request.

**Operations used:**
- **Get Inventory Item** : Retrieves an inventory item by its seller-defined SKU.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Inventory Item]
    B --> C[eBay Inventory Connector]
    C --> D((eBay Inventory API))
```

## Prerequisites

- An eBay developer account, a user access token with the Sell Inventory scope, and the SKU of an inventory item to retrieve. See the [eBay Inventory setup guide](../setup-guide.md).

## Setting up the eBay Inventory integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Inventory connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Inventory connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_01_palette.png)

### Step 2: Select the eBay Inventory connector

1. Enter `ebay.inventory` in the search field.
2. Select the **eBay Inventory** connector card.

## Configuring the eBay Inventory connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection field to a configurable variable so that no secret is stored in the flow.

- **Config** : The connector configuration. Create an access token configurable first, then select **Expression** and enter a record that passes that configurable as the bearer token in `auth`.
- **Service Url** : The eBay Inventory service URL. Bind it to a service URL configurable.
- **Connection Name** : The name of the connection. The operation steps use it to find the connection.

![eBay Inventory connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![eBay Inventory connection visible after saving](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The eBay Inventory service URL for your environment.
- **accessToken** (`string`) : Your eBay user access token with the Sell Inventory scope.
- **sku** (`string`) : The seller-defined SKU of the inventory item to retrieve.

## Configuring the eBay Inventory Get Inventory Item operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** in the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Inventory Item operation

1. Select the **+** below **Start** in the automation flow.
2. Expand **inventoryClient** to display its operations.

![eBay Inventory connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_04_operations_panel.png)

3. Select **Get Inventory Item** and enter its required values.

- **Sku** : The seller-defined SKU of the inventory item to retrieve. Bind it to the sku configurable.
- **Result** : The name of the variable that holds the inventory item. Keep the default name.

![eBay Inventory Get Inventory Item operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the inventory item details

Add a log action for the returned value, then return to the visual flow.

1. Select the **+** between **Get Inventory Item** and **Error Handler** in the flow.
2. Select **Logging**, then **Log Info**.
3. Select **Expression** for **Msg**, then enter `"Item: " + inventoryInventoryitemwithskulocalegroupid.toJsonString()`.
4. Select **Save**.

![Completed eBay Inventory flow with the Get Inventory Item operation and the log step](/img/connectors/catalog/ecommerce/ebay.inventory/ebay_inventory_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.inventory_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.inventory_connector_sample)

## More code examples

The `eBay Inventory` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.inventory/tree/main/examples/), covering the following use cases:

- [Listing publish workflow](https://github.com/ballerina-platform/module-ballerinax-ebay.inventory/blob/main/examples/listing_publish_workflow/listing_publish_workflow.md) - Create an inventory item, draft an offer, preview the listing fees and optionally publish the offer.
- [Stock offer audit](https://github.com/ballerina-platform/module-ballerinax-ebay.inventory/blob/main/examples/stock_offer_audit/stock_offer_audit.md) - Page through all inventory items and report the SKUs that have no published offer.
