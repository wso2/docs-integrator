---
connector: true
connector_name: "cloudmersive.currency"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the list of currencies supported by the Cloudmersive Currency API using the Cloudmersive Currency connector. It connects to the API with an API key, requests the available currencies, and logs the result.

**Operations used:**
- **List Available Currencies** : Returns all currencies and countries supported by the API.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Available Currencies]
    B --> C[Cloudmersive Currency Connector]
    C --> D((Cloudmersive API))
```

## Prerequisites

- A Cloudmersive account and an API key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Cloudmersive Currency integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Cloudmersive Currency connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Cloudmersive Currency connector palette open before selection](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_01_palette.png)

### Step 2: Select the Cloudmersive Currency connector

1. Enter `cloudmersive.currency` in the search field.
2. Select the **Cloudmersive Currency** connector card.

## Configuring the Cloudmersive Currency connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Cloudmersive API key, bound to a configurable.

![Cloudmersive Currency connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Cloudmersive Currency connection visible after saving](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **cloudmersiveApiKey** (`string`) : The Cloudmersive API key used to authenticate the connection.

## Configuring the Cloudmersive Currency List Available Currencies operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Available Currencies operation

1. Select **Add Step** in the automation flow.
2. Expand **currencyClient** to display its operations.

![Cloudmersive Currency connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_04_operations.png)

3. Select **List Available Currencies**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Keep the pre-filled `currencyAvailablecurrencyresponse` variable, which stores the returned currency list.

![Cloudmersive Currency List Available Currencies operation with all values entered before saving](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the currency list was retrieved

![Completed Cloudmersive Currency flow with the configured operation](/img/connectors/catalog/finance-accounting/cloudmersive.currency/ballerinax_cloudmersive_currency_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.currency_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.currency_connector_sample)

## More code examples

The `Cloudmersive Currency` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.currency/tree/main/examples/), covering the following use cases:

1. [currency_price_conversion](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.currency/blob/main/ballerina/examples/currency_price_conversion/currency_price_conversion.md) - Validate a currency pair against the supported list and convert a price.
2. [exchange_rate_lookup](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.currency/blob/main/ballerina/examples/exchange_rate_lookup/exchange_rate_lookup.md) - Look up exchange rates from a base currency to several targets.
