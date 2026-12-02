---
connector: true
connector_name: "zuora.revenue"
title: "Example"
---

# Example

## What you'll build

This integration connects to Zuora Revenue and lists the accounting transfer batches of a tenant. An automation entry point runs the operation once and logs the returned batch list.

**Operations used:**
- **List Transfer Batches** : Lists the accounting transfer batches

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Transfer Batches]
    B --> C[Zuora Revenue Connector]
    C --> D[(Zuora Revenue API)]
```

## Prerequisites

- A Zuora Revenue tenant with an API user that has an API role. Follow the [Setup Guide](setup-guide.md) to get the username, password, service URL and authentication token.

## Setting up the Zuora Revenue integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Zuora Revenue connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Zuora Revenue connector palette open before selection](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_01_palette.png)

### Step 2: Select the Zuora Revenue connector

1. Enter `zuora.revenue` in the search field.
2. Select the **Zuora Revenue** connector card.

## Configuring the Zuora Revenue connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : Connection settings, with the HTTP basic credentials set in the `auth` record. Switch the field to **Expression** and enter `{auth: {username: revenueUsername, password: revenuePassword}}`.
- **Service Url** : Set it to the `revenueServiceUrl` configurable.

![Zuora Revenue connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **revenueClient** appears under **Connections** in the project tree and on the design canvas.

![Zuora Revenue connection visible after saving](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **revenueServiceUrl** (`string`) : Zuora Revenue API base URL, in the form `https://<host>/api/integration`.
- **revenueUsername** (`string`) : The username of the Zuora Revenue API user.
- **revenuePassword** (`string`) : The password of the Zuora Revenue API user.
- **revenueToken** (`string`) : The authentication token returned by the Authentication operation. It is valid for 30 minutes by default.

## Configuring the Zuora Revenue List Transfer Batches operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Transfer Batches operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **revenueClient** under **Connections** to display its operations.

![Zuora Revenue connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_04_operations_panel.png)

3. Select **List Transfer Batches** and enter its required values.

- **Headers** : Switch the field to **Expression** and enter `{token: revenueToken}`.
- **Result** : Set it to `transferBatches`, the variable that stores the returned batch list.

![Zuora Revenue List Transfer Batches operation with all values entered before saving](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Transfer Batches result

1. Select the **+** below the **List Transfer Batches** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `transferBatches.toString()`, and select **Save**.

![Completed Zuora Revenue flow with the configured operation](/img/connectors/catalog/finance-accounting/zuora.revenue/ballerinax_zuora_revenue_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/zuora.revenue_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/zuora.revenue_connector_sample)

## More code examples

The `Zuora Revenue` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-zuora.revenue/tree/main/examples/), covering the following use cases:

1. [Report signed URLs](https://github.com/ballerina-platform/module-ballerinax-zuora.revenue/tree/main/examples/report_signed_urls) - List the reports created on a date and fetch a signed download URL for each.
2. [Revenue program run](https://github.com/ballerina-platform/module-ballerinax-zuora.revenue/tree/main/examples/revenue_program_run) - Confirm a revenue program exists, submit it and poll the resulting job until it finishes.
