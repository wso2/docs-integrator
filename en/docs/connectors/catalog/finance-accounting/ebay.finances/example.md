---
connector: true
connector_name: "ebay.finances"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves a seller's recent eBay payouts and logs the result. It shows how to connect to the eBay Finances API, bind the connection's credentials to configurable variables, and configure the **List Payouts** operation for a specific marketplace.

**Operations used:**
- **List Payouts** : Retrieves a paginated list of seller payouts matching the specified filter criteria.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Payouts]
    B --> C[eBay Finances Connector]
    C --> D((eBay Finances API))
```

## Prerequisites

- An [eBay Developers Program](https://developer.ebay.com/) account with a user access token that grants the `sell.finances` scope.

## Setting up the eBay Finances integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Finances connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Finances connector palette open before selection](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_01_palette.png)

### Step 2: Select the eBay Finances connector

1. Enter `eBay Finances` in the search field.
2. Select the **eBay Finances** connector card.

## Configuring the eBay Finances connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The connection configuration, including the authentication token used to call the eBay Finances API.
- **Service Url** : The base URL for the eBay Finances API.

![eBay Finances connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![eBay Finances connection visible after saving](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **token** (`string`) : The user access token that grants the `sell.finances` scope.
- **serviceUrl** (`string`) : The base URL for the eBay Finances API.

## Configuring the eBay Finances List Payouts operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Payouts operation

1. Select **Add Step** in the automation flow.
2. Expand the connection to display its operations.

![eBay Finances connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_04_operations_panel.png)

3. Select **List Payouts** and enter its required values.

- **Headers** : The request headers, including the seller's eBay marketplace ID, for example `"EBAY_US"`.

![eBay Finances List Payouts operation with all values entered before saving](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Payouts result

Add a log action for the returned value, then return to the visual flow.

![Completed eBay Finances flow with the configured operation](/img/connectors/catalog/finance-accounting/ebay.finances/ballerinax_ebay_finances_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.finances_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay.finances_connector_sample)

## More code examples

The eBay Finances connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.finances/tree/main/examples/), covering the following use cases:

1. [Payout reconciliation report](https://github.com/ballerina-platform/module-ballerinax-ebay.finances/tree/main/examples/payout_reconciliation_report) - Lists recent payouts and totals the credits and debits of the transactions behind each one.
2. [Seller fee audit](https://github.com/ballerina-platform/module-ballerinax-ebay.finances/tree/main/examples/seller_fee_audit) - Combines the funds summary, a transaction summary and the billing activity for a date range to show where fees went.
