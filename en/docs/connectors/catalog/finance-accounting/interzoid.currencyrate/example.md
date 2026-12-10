---
connector: true
connector_name: "interzoid.currencyrate"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the live exchange rate for a currency symbol using the Interzoid Currency Rate connector. The automation calls the connector, then logs the returned rate details.

**Operations used:**
- **Get Currency Rate** : Retrieves the live currency exchange rate, currency name, country, and remaining API credits for a given currency symbol

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Currency Rate]
    B --> C[Interzoid Currency Rate Connector]
    C --> D[(Interzoid API)]
```

## Prerequisites

- An Interzoid account with a license key for the Live Currency Exchange Rates API

## Setting up the Interzoid Currency Rate integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Interzoid Currency Rate connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Interzoid Currency Rate connector palette open before selection](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_01_palette.png)

### Step 2: Select the Interzoid Currency Rate connector

1. Enter `interzoid.currencyrate` in the search field.
2. Select the **Interzoid Currency Rate** connector card.

## Configuring the Interzoid Currency Rate connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The API keys used for authorization, composed as a record containing the license key
- **Service Url** : The URL of the target service

![Interzoid Currency Rate connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Interzoid Currency Rate connection visible after saving](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **interzoidServiceUrl** (`configurable string`) : The base URL of the Interzoid API
- **licenseKey** (`configurable string`) : Your Interzoid license key

## Configuring the Interzoid Currency Rate Get Currency Rate operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Currency Rate operation

1. Select **Add Step** in the automation flow.
2. Expand **currencyrateClient** to display its operations.

![Interzoid Currency Rate connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_04_operations_panel.png)

3. Select **Get Currency Rate** and enter its required values.

- **Symbol** : The currency symbol for which the exchange rate is retrieved, such as EUR or USD

![Interzoid Currency Rate Get Currency Rate operation with all values entered before saving](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Currency Rate result

Add a log action for the returned value, then return to the visual flow.

![Completed Interzoid Currency Rate flow with the configured operation](/img/connectors/catalog/finance-accounting/interzoid.currencyrate/ballerinax_interzoid_currencyrate_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.currencyrate_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.currencyrate_connector_sample)

## More code examples

The `Interzoid Currency Rate` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-interzoid.currencyrate/tree/main/examples/), covering the following use cases:

1. [Currency rate lookup](https://github.com/ballerina-platform/module-ballerinax-interzoid.currencyrate/tree/main/examples/currency_rate_lookup) - Look up the live exchange rate for a single currency and check the call succeeded.
2. [Multi-currency rate report](https://github.com/ballerina-platform/module-ballerinax-interzoid.currencyrate/tree/main/examples/multi_currency_rate_report) - Build a rate report for a list of currencies, stopping early if the API credits run out.
