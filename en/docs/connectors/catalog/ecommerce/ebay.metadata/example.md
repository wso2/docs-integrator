---
connector: true
connector_name: "ebay.metadata"
title: "Example"
---

# Example

## What you'll build

This example demonstrates how to retrieve category-level listing policies for a given eBay marketplace using the eBay Metadata connector. The integration calls the `getCategoryPolicies` operation and logs the returned policy data.

**Operations used:**
- **Get Category Policies** : Retrieves category-level listing policies for the specified eBay marketplace, including whether categories support auto pay, reserve prices, item variations, specific product identifiers (UPC, EAN, ISBN), B2B VAT, intangible goods, and other category-specific features.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Category Policies]
    B --> C[eBay Metadata Connector]
    C --> D[(eBay Metadata API)]
```

## Prerequisites

- An eBay developer account with a production application keyset (App ID and Cert ID). See the [Setup Guide](../../docs/connectors/catalog/ecommerce/ebay.metadata/setup-guide.md) for details.

## Setting up the eBay Metadata integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Metadata connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Metadata connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_01_palette.png)

### Step 2: Select the eBay Metadata connector

1. Enter `ebay metadata` in the search field.
2. Select the **eBay Metadata** connector card.

## Configuring the eBay Metadata connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Auth** : The OAuth2 client credentials grant configuration, bound to the `ebayAppId` (Client ID) and `ebayCertId` (Client Secret) configurable variables.

![eBay Metadata connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![eBay Metadata connection visible after saving](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **ebayAppId** (`string`) : Your eBay application's App ID (Client ID).
- **ebayCertId** (`string`) : Your eBay application's Cert ID (Client Secret).

## Configuring the eBay Metadata Get Category Policies operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Category Policies operation

1. Select **Add Step** in the automation flow.
2. Expand **metadataClient** to display its operations.

![eBay Metadata connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_04_operations_panel.png)

3. Select **Get Category Policies** and enter its required values.

- **Marketplace Id** : The eBay marketplace ID for which to retrieve category policies, for example `EBAY_US`.

![eBay Metadata Get Category Policies operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Category Policies result

Add a log action for the returned value, then return to the visual flow.

![Completed eBay Metadata flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.metadata/ballerinax_ebay_metadata_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.metadata_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.metadata_connector_sample)

## More code examples

The eBay Metadata connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.metadata/tree/main/examples/), covering the following use cases:

1. [Listing policy review](https://github.com/ballerina-platform/module-ballerinax-ebay.metadata/tree/main/examples/listing_policy_review) - Review the currency, category, item condition, listing structure and return policies that apply to one category.

2. [Shipping options overview](https://github.com/ballerina-platform/module-ballerinax-ebay.metadata/tree/main/examples/shipping_options_overview) - List the carriers, handling times and shipping services of a marketplace.
