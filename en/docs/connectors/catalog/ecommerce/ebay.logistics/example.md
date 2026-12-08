---
connector: true
connector_name: "ebay.logistics"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that retrieves a shipment from the eBay Logistics API by its shipment ID and logs the shipment details. The integration runs as an automation, so it starts when you run it and doesn't need an incoming request.

**Operations used:**
- **Get Shipment** : Retrieves the details of a shipment by its shipment ID.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Shipment]
    B --> C[eBay Logistics Connector]
    C --> D((eBay Logistics API))
```

## Prerequisites

- An eBay developer account approved for the Logistics API, a user access token with the Logistics scope, and the ID of a shipment to retrieve. See the [eBay Logistics setup guide](../setup-guide.md).

## Setting up the eBay Logistics integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Logistics connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Logistics connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_01_palette.png)

### Step 2: Select the eBay Logistics connector

1. Enter `ebay.logistics` in the search field.
2. Select the **eBay Logistics** connector card.

## Configuring the eBay Logistics connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection field to a configurable variable so that no secret is stored in the flow.

- **Config** : The connector configuration. Create an access token configurable first, then select **Expression** and enter a record that passes that configurable as the bearer token in `auth`.
- **Service Url** : The eBay Logistics service URL. Bind it to a service URL configurable.
- **Connection Name** : The name of the connection. The operation steps use it to find the connection.

![eBay Logistics connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![eBay Logistics connection visible after saving](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The eBay Logistics service URL for your environment.
- **accessToken** (`string`) : Your eBay user access token with the Logistics scope.
- **shipmentId** (`string`) : The ID of the shipment to retrieve.

## Configuring the eBay Logistics Get Shipment operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** in the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Shipment operation

1. Select the **+** below **Start** in the automation flow.
2. Expand **ebay** to display its operations.

![eBay Logistics connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_04_operations_panel.png)

3. Select **Get Shipment** and enter its required values.

- **Shipment Id** : The ID of the shipment to retrieve. Bind it to the shipment ID configurable.
- **Result** : The name of the variable that holds the shipment. Keep the default name.

![eBay Logistics Get Shipment operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the shipment details

Add a log action for the returned value, then return to the visual flow.

1. Select the **+** below **Get Shipment** in the flow.
2. Select **Logging**, then **Log Info**.
3. Select **Expression** for **Msg**, then enter `"Shipment: " + logisticsShipment.toJsonString()`.
4. Select **Save**.

![Completed eBay Logistics flow with the Get Shipment operation and the log step](/img/connectors/catalog/ecommerce/ebay.logistics/ebay_logistics_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.logistics_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.logistics_connector_sample)

## More code examples

The `eBay Logistics` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.logistics/tree/main/examples/), covering the following use cases:

1. [Shipping label purchase](https://github.com/ballerina-platform/module-ballerinax-ebay.logistics/tree/main/examples/shipping_label_purchase) - Request shipping rates for an order, buy the cheapest rate for the buyer's selected shipping service and download the shipping label.
2. [Shipment cancellation review](https://github.com/ballerina-platform/module-ballerinax-ebay.logistics/tree/main/examples/shipment_cancellation_review) - Review a purchased shipment against its original quote and cancel it when requested.
