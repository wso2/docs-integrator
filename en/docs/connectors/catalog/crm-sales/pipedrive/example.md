---
connector: true
connector_name: "pipedrive"
title: "Example"
---

# Example

## What you'll build

This integration connects to Pipedrive and retrieves the sales pipelines of a Pipedrive account. An automation entry point runs the operation once and logs the returned pipelines.

**Operations used:**
- **Get Pipelines** : Gets all pipelines in the account

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Pipelines]
    B --> C[Pipedrive Connector]
    C --> D[(Pipedrive API)]
```

## Prerequisites

- A Pipedrive account. Follow the [Setup Guide](setup-guide.md) to get your personal API token.

## Setting up the Pipedrive integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Pipedrive connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Pipedrive connector palette open before selection](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_01_palette.png)

### Step 2: Select the Pipedrive connector

1. Enter `pipedrive` in the search field.
2. Select the **Pipedrive** connector card.

## Configuring the Pipedrive connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : Connection settings, with the API token set in the `auth` record. Switch the field to **Expression** and enter `{auth: {xApiToken: pipedriveApiToken}}`.
- **Service Url** : Set it to the `pipedriveServiceUrl` configurable.

![Pipedrive connection form with all parameters bound before saving](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **pipedriveClient** appears under **Connections** in the project tree and on the design canvas.

![Pipedrive connection visible after saving](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **pipedriveServiceUrl** (`string`) : Pipedrive API base URL. Defaults to `https://api.pipedrive.com/api/v2`.
- **pipedriveApiToken** (`string`) : Your personal Pipedrive API token.

## Configuring the Pipedrive Get Pipelines operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Pipelines operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **pipedriveClient** under **Connections** to display its operations.

![Pipedrive connection expanded to display operations before selection](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_04_operations_panel.png)

3. Select **Get Pipelines** and enter its values.

- **Result** : Set it to `pipelines`, the variable that stores the returned pipelines.

All other fields are optional and can be left empty.

![Pipedrive Get Pipelines operation with all values entered before saving](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Pipelines result

1. Select the **+** below the **Get Pipelines** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `pipelines.toString()`, and select **Save**.

![Completed Pipedrive flow with the configured operation](/img/connectors/catalog/crm-sales/pipedrive/ballerinax_pipedrive_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/pipedrive_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/pipedrive_connector_sample)

## More code examples

The `Pipedrive` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-pipedrive/tree/main/examples/), covering the following use cases:

1. [Lead to deal onboarding](https://github.com/ballerina-platform/module-ballerinax-pipedrive/tree/main/examples/lead_to_deal_onboarding) - Create an organization and contact person, open a deal for them and schedule the first follow-up activity.
2. [Pipeline deal summary](https://github.com/ballerina-platform/module-ballerinax-pipedrive/tree/main/examples/pipeline_deal_summary) - Summarise the open deals of every sales pipeline by stage, paging through all deals.
