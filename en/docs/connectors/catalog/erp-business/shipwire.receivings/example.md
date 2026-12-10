---
connector: true
connector_name: "shipwire.receivings"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Shipwire Receivings and lists advance ship notices (receivings) in the account, then logs the result.

**Operations used:**
- **List Receivings** : Retrieves a list of advance ship notices (receivings) for the account.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Receivings]
    B --> C[Shipwire Receivings Connector]
    C --> D[(Shipwire Platform)]
```

## Prerequisites

- A Shipwire account with API access enabled, and the username and password for HTTP Basic Authentication.

## Setting up the Shipwire Receivings integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Shipwire Receivings connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Shipwire Receivings connector palette open before selection](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_01_palette.png)

### Step 2: Select the Shipwire Receivings connector

1. Enter `Shipwire Receivings` in the search field.
2. Select the **Shipwire Receivings** connector card.

## Configuring the Shipwire Receivings connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : the connection configuration record, bound to an expression that references the `shipwireUsername` and `shipwirePassword` configurables for HTTP Basic Authentication (`{auth: {username: shipwireUsername, password: shipwirePassword}}`).
- **Service Url** : the base URL of the Shipwire API, bound to the `shipwireServiceUrl` configurable.

![Shipwire Receivings connection form with all parameters bound before saving](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Shipwire Receivings connection visible after saving](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **shipwireUsername** (`string`) : your Shipwire account username.
- **shipwirePassword** (`string`) : your Shipwire account password.
- **shipwireServiceUrl** (`string`) : the base URL of the Shipwire API, for example `https://api.shipwire.com/api`.

## Configuring the Shipwire Receivings List Receivings operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Receivings operation

1. Select **Add Step** in the automation flow.
2. Expand **receivingsClient** to display its operations.

![Shipwire Receivings connection expanded to display operations before selection](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_04_operations_panel.png)

3. Select **List Receivings**. This operation has no required parameters, so the default settings can be used as is.

![Shipwire Receivings List Receivings operation with all values entered before saving](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Receivings result

Add a log action for the returned value, then return to the visual flow.

![Completed Shipwire Receivings flow with the configured operation](/img/connectors/catalog/erp-business/shipwire.receivings/ballerinax_shipwire_receivings_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/shipwire.receivings_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/shipwire.receivings_connector_sample)

## More code examples

The `Shipwire Receivings` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-shipwire.receivings/tree/main/examples/), covering the following use cases:

1. [Receiving status report](https://github.com/ballerina-platform/module-ballerinax-shipwire.receivings/blob/main/examples/receiving_status_report/receiving_status_report.md) - Retrieve a receiving order together with its items and holds.
2. [Advance notice lifecycle](https://github.com/ballerina-platform/module-ballerinax-shipwire.receivings/blob/main/examples/advance_notice_lifecycle/advance_notice_lifecycle.md) - Create an advance ship notice and optionally cancel it.
