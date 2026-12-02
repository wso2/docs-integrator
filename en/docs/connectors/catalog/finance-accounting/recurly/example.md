---
connector: true
connector_name: "recurly"
title: "Example"
---

# Example

## What you'll build

This integration connects to Recurly and retrieves the first page of accounts from a Recurly site. An automation entry point runs the operation once and logs the returned account list.

**Operations used:**
- **List Accounts** : Lists the accounts of the site

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Accounts]
    B --> C[Recurly Connector]
    C --> D[(Recurly API)]
```

## Prerequisites

- A Recurly site with permission to create private API keys.
- A private API key for the site. Follow the [Setup Guide](setup-guide.md) to create one.

## Setting up the Recurly integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Recurly connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Recurly connector palette open before selection](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_01_palette.png)

### Step 2: Select the Recurly connector

1. Enter `recurly` in the search field.
2. Select the **Recurly** connector card.

## Configuring the Recurly connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : Connection settings, with the private API key set as the basic auth username and a single space as the password. Switch the field to **Expression** and enter `{auth: {username: recurlyApiKey, password: " "}}`.
- **Service Url** : Set it to the `recurlyServiceUrl` configurable.

![Recurly connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **recurlyClient** appears under **Connections** in the project tree and on the design canvas.

![Recurly connection visible after saving](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **recurlyServiceUrl** (`string`) : Recurly API base URL. Defaults to `https://v3.recurly.com`. Use `https://v3.eu.recurly.com` for sites in the EU region.
- **recurlyApiKey** (`string`) : The private API key of your Recurly site.

## Configuring the Recurly List Accounts operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Accounts operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **recurlyClient** under **Connections** to display its operations.

![Recurly connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_04_operations_panel.png)

3. Select **List Accounts** and enter its values.

- **Headers** : Switch the field to **Expression** and enter `{"Accept": "application/vnd.recurly.v2021-02-25+json"}`.
- **Limit** : Set it to `10`.
- **Result** : Set it to `accountList`, the variable that stores the returned account list.

![Recurly List Accounts operation with all values entered before saving](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Accounts result

1. Select the **+** below the **List Accounts** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `accountList.toString()`, and select **Save**.

![Completed Recurly flow with the configured operation](/img/connectors/catalog/finance-accounting/recurly/ballerinax_recurly_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/recurly_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/recurly_connector_sample)

## More code examples

The Recurly connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-recurly/tree/main/examples/), covering the following use cases:

1. [Subscription onboarding](https://github.com/ballerina-platform/module-ballerinax-recurly/tree/main/examples/subscription_onboarding) - Verify a plan, create an account, subscribe it to the plan and read its balance.

2. [Invoice collection review](https://github.com/ballerina-platform/module-ballerinax-recurly/tree/main/examples/invoice_collection_review) - List an account's past due invoices, review their balances and optionally collect them.
