---
connector: true
connector_name: "cloudmersive.barcode"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that looks up product details for an EAN barcode value using the Cloudmersive Barcode connector. It connects to the Cloudmersive Barcode API, looks up the product record for a configured EAN value, and logs the result.

**Operations used:**
- **EAN Product Lookup** : Looks up product data for a given EAN barcode value, returning matching product records.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[EAN Product Lookup]
    B --> C[Cloudmersive Barcode Connector]
    C --> D((Cloudmersive Barcode API))
```

## Prerequisites

- A Cloudmersive account and an API key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Cloudmersive Barcode integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Cloudmersive Barcode connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Cloudmersive Barcode connector palette open before selection](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_01_palette.png)

### Step 2: Select the Cloudmersive Barcode connector

1. Enter `cloudmersive barcode` in the search field.
2. Select the **Cloudmersive Barcode** connector card.

## Configuring the Cloudmersive Barcode connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Apikey** : The Cloudmersive API key used to authenticate the connection.

![Cloudmersive Barcode connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Cloudmersive Barcode connection visible after saving](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for the configurable listed below before you run the integration.

- **barcodeApiKey** (`string`) : The Cloudmersive API key used to authenticate the connection.

## Configuring the Cloudmersive Barcode EAN Product Lookup operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the EAN Product Lookup operation

1. Select **Add Step** in the automation flow.
2. Expand **barcodeClient** to display its operations.

![Cloudmersive Barcode connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_04_operations.png)

3. Select **EAN Product Lookup** and enter its required values.

- **Payload** : The EAN barcode value to look up, for example `012345678905`.

![Cloudmersive Barcode EAN Product Lookup operation with all values entered before saving](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the EAN Product Lookup result

Add a **Log Info** action after the operation to log a completion message, then return to the visual flow.

![Completed Cloudmersive Barcode flow with the configured operation and log step](/img/connectors/catalog/developer-tools/cloudmersive.barcode/ballerinax_cloudmersive_barcode_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.barcode_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.barcode_connector_sample)

## More code examples

The `Cloudmersive Barcode` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.barcode/tree/main/examples/), covering the following use cases:

1. [product_label_generation](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.barcode/blob/main/ballerina/examples/product_label_generation/product_label_generation.md) - Look up a product by EAN and generate its barcode label image.
2. [barcode_image_lookup](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.barcode/blob/main/ballerina/examples/barcode_image_lookup/barcode_image_lookup.md) - Read a barcode from an image and look up the matching product.
