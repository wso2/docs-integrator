---
connector: true
connector_name: "pocketsmith"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the authenticated user's PocketSmith profile using the Pocketsmith connector. It connects to the PocketSmith API using a developer key, requests the authorised user record, and logs the result.

**Operations used:**
- **Get Authorised User** : Returns the profile of the user that the developer key belongs to.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Authorised User]
    B --> C[Pocketsmith Connector]
    C --> D((PocketSmith API))
```

## Prerequisites

- A PocketSmith account and a developer key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Pocketsmith integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Pocketsmith connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Pocketsmith connector palette open before selection](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_01_palette.png)

### Step 2: Select the Pocketsmith connector

1. Enter `pocketsmith` in the search field.
2. Select the **Pocketsmith** connector card.

## Configuring the Pocketsmith connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Auth** : The PocketSmith developer key, bound to a configurable.

![Pocketsmith connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Pocketsmith connection visible after saving](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **pocketsmithDeveloperKey** (`string`) : The PocketSmith developer key used to authenticate the connection.

## Configuring the Pocketsmith Get Authorised User operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Authorised User operation

1. Select **Add Step** in the automation flow.
2. Expand **pocketsmithClient** to display its operations.

![Pocketsmith connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_04_operations.png)

3. Select **Get Authorised User**. It has no required values, so leave the optional Headers field empty and keep the pre-filled result.

- **Result** : Keep the pre-filled `user` variable, which stores the returned user profile.

![Pocketsmith Get Authorised User operation with all values entered before saving](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Authorised User result

Add a log action with a message confirming the authorised user was retrieved, then return to the visual flow.

![Completed Pocketsmith flow with the configured operation](/img/connectors/catalog/finance-accounting/pocketsmith/ballerinax_pocketsmith_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/pocketsmith_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/pocketsmith_connector_sample)

## More code examples

The `Pocketsmith` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-pocketsmith/tree/main/examples/), covering the following use cases:

1. [Monthly budget review](https://github.com/ballerina-platform/module-ballerinax-pocketsmith/blob/main/ballerina/examples/monthly_budget_review/monthly_budget_review.md) - lists a user's accounts and compares forecast and actual spending per category for a date range.
2. [Uncategorised transaction cleanup](https://github.com/ballerina-platform/module-ballerinax-pocketsmith/blob/main/ballerina/examples/uncategorised_transaction_cleanup/uncategorised_transaction_cleanup.md) - finds uncategorised transactions and optionally assigns them to a chosen category.
