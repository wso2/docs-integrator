---
connector: true
connector_name: "bintable"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that checks the remaining balance and expiry of a Bintable API key using the Bintable connector. It connects to the Bintable API, requests the account balance, and logs the result.

**Operations used:**
- **Get Balance** : Returns the remaining balance and expiry of the API key account.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Balance]
    B --> C[Bintable Connector]
    C --> D((Bintable API))
```

## Prerequisites

- A Bintable account and an API key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Bintable integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Bintable connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Bintable connector palette open before selection](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_01_palette.png)

### Step 2: Select the Bintable connector

1. Enter `bintable` in the search field.
2. Select the **Bintable** connector card.

## Configuring the Bintable connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Bintable API key, bound to a configurable.

![Bintable connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Bintable connection visible after saving](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **bintableApiKey** (`string`) : The Bintable API key used to authenticate the connection.

## Configuring the Bintable Get Balance operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Balance operation

1. Select **Add Step** in the automation flow.
2. Expand **bintableClient** to display its operations.

![Bintable connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_04_operations.png)

3. Select **Get Balance**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Keep the pre-filled `responseItem` variable, which stores the returned balance information.

![Bintable Get Balance operation with all values entered before saving](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the balance was retrieved

![Completed Bintable flow with the configured operation](/img/connectors/catalog/finance-accounting/bintable/ballerinax_bintable_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/bintable_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/bintable_connector_sample)

## More code examples

The `Bintable` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-bintable/tree/main/examples/), covering the following use cases:

1. [Card BIN verification](https://github.com/ballerina-platform/module-ballerinax-bintable/tree/main/examples/card_bin_verification) - Check the account balance, then look up the card details of a BIN.
2. [Account balance monitoring](https://github.com/ballerina-platform/module-ballerinax-bintable/tree/main/examples/account_balance_monitoring) - Report the account balance and verify that the key can serve lookups.
