---
connector: true
connector_name: "ebay.recommendation"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves Promoted Listings ad recommendations for a seller's active eBay listings using the Ebay Recommendation connector. It connects to the eBay Recommendation API, requests recommendations for a marketplace, and logs the result.

**Operations used:**
- **Find Listing Recommendations** : Returns Promoted Listings ad recommendations and trending bid percentages for a seller's active listings.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Find Listing Recommendations]
    B --> C[Ebay Recommendation Connector]
    C --> D((eBay Recommendation API))
```

## Prerequisites

- An eBay developer account with OAuth 2.0 access to the seller's inventory scope. Follow the [Setup Guide](setup-guide.md) to get the required credentials.

## Setting up the Ebay Recommendation integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Ebay Recommendation connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Ebay Recommendation connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_01_palette.png)

### Step 2: Select the Ebay Recommendation connector

1. Enter `ebay recommendation` in the search field.
2. Select the **Ebay Recommendation** connector card.

## Configuring the Ebay Recommendation connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable.

- **Auth** : The OAuth 2.0 refresh token credentials, bound to configurables for the client ID, client secret and refresh token.

![Ebay Recommendation connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Ebay Recommendation connection visible after saving](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **recommendationClientId** (`string`) : The client ID issued by eBay for your application.
- **recommendationClientSecret** (`string`) : The client secret issued by eBay for your application.
- **recommendationRefreshToken** (`string`) : The refresh token obtained from the eBay OAuth 2.0 authorization flow.

## Configuring the Ebay Recommendation Find Listing Recommendations operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Find Listing Recommendations operation

1. Select **Add Step** in the automation flow.
2. Expand **recommendationClient** to display its operations.

![Ebay Recommendation connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_04_operations.png)

3. Select **Find Listing Recommendations** and enter its required values.

- **Headers** : The marketplace ID header, set to the target eBay marketplace, such as `EBAY_US`.
- **Payload** : Leave empty to retrieve recommendations across all active listings.

![Ebay Recommendation Find Listing Recommendations operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Find Listing Recommendations result

Add a log action with a message confirming the recommendations were retrieved, then return to the visual flow.

![Completed Ebay Recommendation flow with the configured operation](/img/connectors/catalog/ecommerce/ebay.recommendation/ballerinax_ebay_recommendation_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.recommendation_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.recommendation_connector_sample)

## More code examples

The `Ebay Recommendation` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.recommendation/tree/main/examples/), covering the following use cases:

1. [Promoted listing picks](https://github.com/ballerina-platform/module-ballerinax-ebay.recommendation/blob/main/ballerina/examples/promoted_listing_picks/promoted_listing_picks.md) - Review selected listings and report those recommended for a Promoted Listings campaign.
2. [Ad rate benchmark](https://github.com/ballerina-platform/module-ballerinax-ebay.recommendation/blob/main/ballerina/examples/ad_rate_benchmark/ad_rate_benchmark.md) - Page through all active listings and compute the average trending ad rate.
