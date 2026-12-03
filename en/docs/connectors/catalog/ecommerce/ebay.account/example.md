---
connector: true
connector_name: "ebay.account"
title: "Example"
---

# Example

## What you'll build

Build an integration that retrieves the seller privileges of an eBay seller account. The integration uses the Get Privileges operation of the eBay Account connector to call the eBay Account API, logs the returned privileges, and logs any error that occurs.

**Operations used:**
- **Get Privileges** : Retrieves the seller privileges of the eBay seller account that the access token authorizes.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Privileges]
    B --> C[eBay Account Connector]
    C --> D((eBay Account API))
```

## Prerequisites

- An eBay developer account
- An eBay application keyset with a user access token for a seller account that grants read access to the Sell Account API
- Network access to the eBay Account API, which is `https://api.ebay.com/sell/account/v1` by default

## Setting up the eBay Account integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the eBay Account connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![eBay Account connector palette open before selection](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_01_palette.png)

### Step 2: Select the eBay Account connector

1. Enter `ebay.account` in the search field.
2. Select the **eBay Account** connector card.

## Configuring the eBay Account connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable. Keep the default connection name, `accountClient`.

- **Config** : The connector configuration that holds the user access token for the eBay Account API. Select **Expression** and enter the record `{auth: {token: accessToken}}`.
- **Service Url** : The base URL of the eBay Account API. Select **Text** and bind it to the `serviceUrl` configurable variable.

![eBay Account connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![eBay Account connection visible after saving](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the eBay Account API, for example `https://api.ebay.com/sell/account/v1`.
- **accessToken** (`string`) : The user access token of the eBay seller account.

## Configuring the eBay Account Get Privileges operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the default settings.

### Step 7: Expand the connection and configure the Get Privileges operation

1. Select the add node control in the automation flow to open the node panel.
2. Expand **accountClient** to display its operations.

![eBay Account connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_04_operations_panel.png)

3. Select **Get Privileges**. The operation has no required parameters, so keep the default result variable, `accountSellingprivileges`.

![eBay Account Get Privileges operation with all values entered before saving](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the seller privileges

Add a **Log Info** step under **Logging** after the operation. Select **Expression** for the message, enter `accountSellingprivileges.toString()`, and then select **Save**.

![Completed eBay Account flow with the configured operation and log step](/img/connectors/catalog/ecommerce/ebay.account/ballerinax_ebay_account_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay_account_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ebay_account_connector_sample)

## More code examples

The eBay Account connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ebay.account/tree/main/examples/), covering the following use cases:

1. [Seller policy setup](https://github.com/ballerina-platform/module-ballerinax-ebay.account/tree/main/examples/seller_policy_setup) - List the fulfillment, payment and return policies of a marketplace and create any that are missing.

2. [Sales tax table update](https://github.com/ballerina-platform/module-ballerinax-ebay.account/tree/main/examples/sales_tax_table_update) - Review the sales tax table of a country, set the rate of one jurisdiction and read it back.
