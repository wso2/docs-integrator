---
connector: true
connector_name: "ebay.browse"
title: "Example"
---

# Example

## What you'll build

Build an integration that searches eBay listings by keyword. The integration uses the Search Items operation of the eBay Browse connector to call the eBay Buy Browse API, logs the returned search results, and logs any error that occurs.

**Operations used:**
- **Search Items** : Searches eBay listings by keyword, category, GTIN, ePID, charity, or aspect filters, with sorting and pagination.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Search Items]
    B --> C[eBay Browse Connector]
    C --> D((eBay Buy Browse API))
```

## Prerequisites

- An eBay developer account
- An eBay application keyset with OAuth 2.0 client credentials
- Network access to the eBay Buy Browse API, which is `https://api.ebay.com/buy/browse/v1` by default

## Setting up the eBay Browse integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Browse connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Browse connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_01_palette.png)

### Step 2: Select the eBay Browse connector

1. Enter `ebay.browse` in the search field.
2. Select the **eBay Browse** connector card.

## Configuring the eBay Browse connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable.

- **Config** : The connector configuration that holds the OAuth 2.0 client credentials for the eBay Buy Browse API.
- **Service Url** : The base URL of the eBay Buy Browse API.

1. Select **Expression** for **Config**, and enter a record that uses the `auth` key with the `clientId` and `clientSecret` configurable variables.
2. Select **Text** for **Service Url**, and bind it to the `serviceUrl` configurable variable.

![eBay Browse connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![eBay Browse connection visible after saving](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree, below **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the eBay Buy Browse API, for example `https://api.ebay.com/buy/browse/v1`.
- **clientId** (`string`) : The client ID (App ID) of your eBay application keyset.
- **clientSecret** (`string`) : The client secret (Cert ID) of your eBay application keyset.

## Configuring the eBay Browse Search Items operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the default settings.

### Step 7: Expand the connection and configure the Search Items operation

1. Select the add node control in the automation flow to open the node panel.
2. Expand **browseClient** to display its operations.

![eBay Browse connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_04_operations_panel.png)

3. Select **Search Items**. The operation has no required parameters, so keep the default result variable, `browseSearchpagedcollection`.

![eBay Browse Search Items operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the search results

Add a **Log Info** step under **Logging** after the operation. Enter the expression `browseSearchpagedcollection.toString()` as the message, and then select **Save**.

![Completed eBay Browse flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.browse/ballerinax_ebay_browse_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay_browse_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay_browse_connector_sample)

## More code examples

The eBay Browse connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.browse/tree/main/examples/), covering the following use cases:

1. [Price comparison report](https://github.com/ballerina-platform/module-ballerinax-ebay.browse/tree/main/examples/price_comparison_report) - Search for a product and print a price report of the cheapest listings.

2. [Legacy item compatibility](https://github.com/ballerina-platform/module-ballerinax-ebay.browse/tree/main/examples/legacy_item_compatibility) - Resolve a legacy item ID, list the variations of its item group and check its compatibility with a product.
