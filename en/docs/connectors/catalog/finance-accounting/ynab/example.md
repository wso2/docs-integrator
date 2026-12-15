---
connector: true
connector_name: "ynab"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the authenticated user's YNAB account information using the Ynab connector. It connects to the YNAB REST API, requests the user info, and logs the result.

**Operations used:**
- **Get User** : Returns information about the authenticated YNAB user.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get User]
    B --> C[Ynab Connector]
    C --> D((YNAB API))
```

## Prerequisites

- A YNAB account and a personal access token. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Ynab integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Ynab connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Ynab connector palette open before selection](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_01_palette.png)

### Step 2: Select the Ynab connector

1. Enter `ynab` in the search field.
2. Select the **Ynab** connector card.

## Configuring the Ynab connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Auth** : The YNAB personal access token, bound to a configurable.

![Ynab connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Ynab connection visible after saving](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **ynabAccessToken** (`string`) : The YNAB personal access token used to authenticate the connection.

## Configuring the Ynab Get User operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get User operation

1. Select **Add Step** in the automation flow.
2. Expand **ynabClient** to display its operations.

![Ynab connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_04_operations.png)

3. Select **Get User**. It has no required values, so leave the optional Headers field empty and keep the pre-filled result.

- **Result** : Keep the pre-filled `userResponse` variable, which stores the returned user information.

![Ynab Get User operation with all values entered before saving](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get User result

Add a log action with a message confirming the user profile was retrieved, then return to the visual flow.

![Completed Ynab flow with the configured operation](/img/connectors/catalog/finance-accounting/ynab/ballerinax_ynab_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ynab_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ynab_connector_sample)

## More code examples

The `Ynab` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-ynab/tree/main/examples/), covering the following use cases:

1. [Monthly budget summary](https://github.com/ballerina-platform/module-ballerinax-ynab/blob/main/ballerina/examples/monthly_budget_summary/monthly_budget_summary.md) - lists open accounts and balances, summarises a month and flags overspent categories.
2. [Expense recording workflow](https://github.com/ballerina-platform/module-ballerinax-ynab/blob/main/ballerina/examples/expense_recording_workflow/expense_recording_workflow.md) - resolves an account and category by name and optionally records an expense.
