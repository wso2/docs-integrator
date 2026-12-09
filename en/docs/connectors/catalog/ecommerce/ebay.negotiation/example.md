---
connector: true
connector_name: "ebay.negotiation"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that finds eBay listings eligible for seller-initiated discount offers. It connects to the eBay Negotiations API, retrieves the eligible item collection for a marketplace, and logs the result.

**Operations used:**
- **Find eligible items** : Finds eBay listings that have interested buyers and are eligible for a seller-initiated discount offer.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Find eligible items]
    B --> C[eBay Negotiation Connector]
    C --> D((eBay Negotiations API))
```

## Prerequisites

- An eBay developer account with an OAuth 2.0 access token authorized for the seller inventory scope.

## Setting up the eBay Negotiation integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Negotiation connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Negotiation connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_01_palette.png)

### Step 2: Select the eBay Negotiation connector

1. Enter `ebay negotiation` in the search field.
2. Select the **eBay Negotiation** connector card.

## Configuring the eBay Negotiation connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector, bound to a configurable bearer token.

![eBay Negotiation connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![eBay Negotiation connection visible after saving](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **accessToken** (`string`) : The eBay OAuth 2.0 bearer token used to authenticate the connection.
- **marketplaceId** (`string`) : The eBay marketplace ID, such as `EBAY_US`, used to scope the eligible-item search.

## Configuring the eBay Negotiation Find eligible items operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Find eligible items operation

1. Select **Add Step** in the automation flow.
2. Expand **negotiationClient** to display its operations.

![eBay Negotiation connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_04_operations_panel.png)

3. Select **Find Eligible Items** and enter its required values.

- **Headers** : The headers sent with the request, bound to a configurable marketplace ID.

![eBay Negotiation Find eligible items operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Find eligible items result

Add a log action for the returned value, then return to the visual flow.

![Completed eBay Negotiation flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.negotiation/ballerinax_ebay_negotiation_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.negotiation_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.negotiation_connector_sample)

## More code examples

The `eBay Negotiation` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.negotiation/tree/main/examples/), covering the following use cases:

1. [Eligible listings report](https://github.com/ballerina-platform/module-ballerinax-ebay.negotiation/tree/main/examples/eligible_listings_report) - Page through every listing that has interested buyers and print its ID.
2. [Seller discount campaign](https://github.com/ballerina-platform/module-ballerinax-ebay.negotiation/tree/main/examples/seller_discount_campaign) - Find eligible listings and optionally send their interested buyers a percentage discount offer.
