---
connector: true
connector_name: "ebay.listing"
title: "Example"
---

# Example

## What you'll build

Build an integration that creates an eBay listing draft from item details. The integration uses the Create Item Draft operation of the eBay Listing connector to submit the item to the eBay Listing API, logs the returned draft, and logs any error that occurs.

**Operations used:**
- **Create Item Draft** : Creates an eBay listing draft from the item details that you provide.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Create Item Draft]
    B --> C[eBay Listing Connector]
    C --> D((eBay Listing API))
```

## Prerequisites

- An eBay developer account that is approved for access to the Listing API
- An OAuth 2.0 user access token for the seller account, with the `https://api.ebay.com/oauth/api_scope/sell.item.draft` scope
- The eBay marketplace ID to target, for example `EBAY_US`

## Setting up the eBay Listing integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Listing connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Listing connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_01_palette.png)

### Step 2: Select the eBay Listing connector

1. Enter `ebay.listing` in the search field.
2. Select the **eBay Listing** connector card.

## Configuring the eBay Listing connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable.

- **Config** : The connector configuration, which holds the bearer token used to authenticate with the eBay Listing API. Select **Expression** and enter the record `{auth: {token: accessToken}}`.
- **Service Url** : The base URL of the eBay Listing API. Bind it to the `serviceUrl` configurable variable.

![eBay Listing connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![eBay Listing connection visible after saving](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree, below **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the eBay Listing API, for example `https://api.ebay.com/sell/listing/v1_beta`.
- **accessToken** (`string`) : The OAuth 2.0 user access token for the seller account.

## Configuring the eBay Listing Create Item Draft operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the default settings.

### Step 7: Expand the connection and configure the Create Item Draft operation

1. Select the add node control in the automation flow to open the node panel.
2. Expand **listingClient** to display its operations.

![eBay Listing connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_04_operations_panel.png)

3. Select **Create Item Draft** and enter its required values.

- **Headers** : The request headers. Enter `{xEBAYCMARKETPLACEID: "EBAY_US"}` to target the US marketplace.
- **Payload** : The item details. Enter `{condition: "NEW", format: "FIXED_PRICE"}` to create a new item listed at a fixed price.
- **Result** : Keep the default variable name, `listingItemdraftresponse`.

![eBay Listing Create Item Draft operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the draft response

Add a **Log Info** step under **Logging** after the operation, and set its message to the draft response by entering the expression `listingItemdraftresponse.toString()`. Select **Save**, then return to the visual flow.

![Completed eBay Listing flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.listing/ballerinax_ebay_listing_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.listing_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.listing_connector_sample)

## More code examples

The `eBay Listing` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.listing/tree/main/examples/), covering the following use cases:

- [partner_item_listing_draft](https://github.com/ballerina-platform/module-ballerinax-ebay.listing/tree/main/examples/partner_item_listing_draft) - Create a draft from a partner site item and print the URL the seller follows to publish it.
- [charity_catalog_drafts](https://github.com/ballerina-platform/module-ballerinax-ebay.listing/tree/main/examples/charity_catalog_drafts) - Create charity linked auction drafts for several catalog items.
