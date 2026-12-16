---
connector: true
connector_name: "apideck.lead"
title: "Example"
---

# Example

## What you'll build

This example lists the sales leads available to an Apideck Unify consumer and logs the result.

**Operations used:**
- **List Leads** : Retrieve the leads visible to a consumer's connected CRM integration.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Leads]
    B --> C[Apideck Lead Connector]
    C --> D[(Apideck Unify)]
```

## Prerequisites

- An Apideck account with a Unify application, an API key, and a consumer that has activated a CRM integration.

## Setting up the Apideck Lead integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Apideck Lead connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Apideck Lead connector palette open before selection](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_01_palette.png)

### Step 2: Select the Apideck Lead connector

1. Enter `Apideck Lead` in the search field.
2. Select the **Apideck Lead** connector card.

## Configuring the Apideck Lead connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection fields to configurable variables.

- **Config** : Switch to **Expression** mode and enter `{auth: {token: apiKey}}`, referencing the `apiKey` configurable that holds your Apideck Unify application's secret API key.
- **Service Url** : Bind to the configurable `serviceUrl`, which holds the URL of the target Apideck Unify service.

![Apideck Lead connection form with all parameters bound before saving](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section as `leadClient`.

![Apideck Lead connection visible after saving](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiKey** (`string`) : Your Apideck Unify application's secret API key, used to authenticate the connection.
- **serviceUrl** (`string`) : The URL of the target Apideck Unify service. Leave empty to use the connector's default.
- **appId** (`string`) : Your Apideck Unify application ID.
- **consumerId** (`string`) : The ID of the consumer whose CRM leads you want to list.

## Configuring the Apideck Lead List Leads operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Leads operation

1. Select **Add Step** in the automation flow.
2. Expand **leadClient** to display its operations.

![Apideck Lead connection expanded to display operations before selection](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_04_operations_panel.png)

3. Select **List Leads** and enter its required values.

- **Headers** : Switch to **Expression** mode and enter `{xApideckConsumerId: consumerId, xApideckAppId: appId}`, referencing the `consumerId` and `appId` configurables.

![Apideck Lead List Leads operation with all values entered before saving](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Leads result

Add a **Log Info** action after the operation with the message `Leads: ${leadGetleadsresponse.toString()}`, then return to the visual flow.

![Completed Apideck Lead flow with the configured operation](/img/connectors/catalog/crm-sales/apideck.lead/ballerinax_apideck_lead_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.lead_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.lead_connector_sample)

## More code examples

The `Apideck Lead` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-apideck.lead/tree/main/examples/), covering the following use cases:

- [lead_capture_workflow](https://github.com/ballerina-platform/module-ballerinax-apideck.lead/tree/main/examples/lead_capture_workflow) - Capture a new lead, read it back and move it to the Contacted status.
- [stale_lead_cleanup](https://github.com/ballerina-platform/module-ballerinax-apideck.lead/tree/main/examples/stale_lead_cleanup) - List leads and remove those in a stale status, with a dry-run by default.
