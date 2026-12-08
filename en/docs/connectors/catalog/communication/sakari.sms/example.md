---
connector: true
connector_name: "sakari.sms"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the current balance of a Sakari account. The integration connects to Sakari, fetches the balance, and logs the result.

**Operations used:**
- **Get Balance** : Retrieves the current balance of a Sakari account, including the remaining message segments that the balance can pay for.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Balance]
    B --> C[Sakari Sms Connector]
    C --> D[Sakari]
```

## Prerequisites

- A [Sakari](https://sakari.io) account with OAuth 2.0 API credentials and an account ID

## Setting up the Sakari Sms integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Sakari Sms connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Sakari Sms connector palette open before selection](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_01_palette.png)

### Step 2: Select the Sakari Sms connector

1. Enter `Sakari Sms` in the search field.
2. Select the **Sakari Sms** connector card.

## Configuring the Sakari Sms connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Client Id** : OAuth 2.0 client ID issued for your Sakari API credentials.
- **Client Secret** : OAuth 2.0 client secret issued for your Sakari API credentials.
- **Service Url** : Base URL of the Sakari REST API.

![Sakari Sms connection form with all parameters bound before saving](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Sakari Sms connection visible after saving](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **clientId** (`string`) : Your Sakari OAuth 2.0 client ID.
- **clientSecret** (`string`) : Your Sakari OAuth 2.0 client secret.
- **serviceUrl** (`string`) : Base URL of the Sakari REST API.
- **accountId** (`string`) : The ID of the Sakari account to retrieve the balance for.

## Configuring the Sakari Sms Get Balance operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Balance operation

1. Select **Add Step** in the automation flow.
2. Expand **smsClient** to display its operations.

![Sakari Sms connection expanded to display operations before selection](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_04_operations_panel.png)

3. Select **Get Balance** and enter its required values.

- **Account Id** : Account to apply operations to.

![Sakari Sms Get Balance operation with all values entered before saving](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Balance result

Add a log action for the returned value, then return to the visual flow.

![Completed Sakari Sms flow with the configured operation](/img/connectors/catalog/communication/sakari.sms/ballerinax_sakari_sms_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/sakari.sms_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/sakari.sms_connector_sample)

## More code examples

The `Sakari SMS` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-sakari.sms/tree/main/examples/), covering the following use cases:

1. [Welcome message campaign](https://github.com/ballerina-platform/module-ballerinax-sakari.sms/blob/main/examples/welcome_message_campaign/welcome_message_campaign.md) - Add a customer, save a welcome template and optionally send the welcome text.
2. [Inbox activity review](https://github.com/ballerina-platform/module-ballerinax-sakari.sms/blob/main/examples/inbox_activity_review/inbox_activity_review.md) - Check the balance and review the latest messages of recent conversations.
