---
connector: true
connector_name: "xero.projects"
title: "Example"
---

# Example

## What you'll build

This integration connects to Xero Projects and lists the projects of a Xero organisation. An automation entry point runs the operation once and logs the returned project list.

**Operations used:**
- **List Projects** : Lists the projects of the organisation

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Projects]
    B --> C[Xero Projects Connector]
    C --> D[(Xero Projects API)]
```

## Prerequisites

- A Xero account with access to at least one organisation.
- A Xero app with the `projects.read` and `offline_access` scopes. Follow the [Setup Guide](setup-guide.md) to get the client ID, client secret, refresh token and tenant ID.

## Setting up the Xero Projects integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Xero Projects connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Xero Projects connector palette open before selection](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_01_palette.png)

### Step 2: Select the Xero Projects connector

1. Enter `xero.projects` in the search field.
2. Select the **Xero Projects** connector card.

## Configuring the Xero Projects connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : Connection settings, with the OAuth 2.0 refresh token credentials set in the `auth` record. Switch the field to **Expression** and enter `{auth: {clientId: projectsClientId, clientSecret: projectsClientSecret, refreshToken: projectsRefreshToken}}`.
- **Service Url** : Set it to the `projectsServiceUrl` configurable.

![Xero Projects connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **projectsClient** appears under **Connections** in the project tree and on the design canvas.

![Xero Projects connection visible after saving](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **projectsServiceUrl** (`string`) : Xero Projects API base URL. Defaults to `https://api.xero.com/projects.xro/2.0`.
- **projectsClientId** (`string`) : The client ID of your Xero app.
- **projectsClientSecret** (`string`) : The client secret of your Xero app.
- **projectsRefreshToken** (`string`) : The OAuth 2.0 refresh token that grants the projects scopes.
- **projectsTenantId** (`string`) : The ID of the Xero organisation to query.

## Configuring the Xero Projects List Projects operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Projects operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **projectsClient** under **Connections** to display its operations.

![Xero Projects connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_04_operations_panel.png)

3. Select **List Projects** and enter its required values.

- **Headers** : Switch the field to **Expression** and enter `{xeroTenantId: projectsTenantId}`.
- **Result** : Set it to `projectList`, the variable that stores the returned projects.

![Xero Projects List Projects operation with all values entered before saving](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Projects result

1. Select the **+** below the **List Projects** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `projectList.toString()`, and select **Save**.

![Completed Xero Projects flow with the configured operation](/img/connectors/catalog/finance-accounting/xero.projects/ballerinax_xero_projects_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/xero.projects_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/xero.projects_connector_sample)

## More code examples

The `Xero Projects` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-xero.projects/blob/main/examples), covering the following use cases:

1. [Project time logging](https://github.com/ballerina-platform/module-ballerinax-xero.projects/blob/main/examples/project_time_logging/project_time_logging.md) - Create a project for a contact, add a chargeable task, log time against it and read the entries back.

2. [Project progress report](https://github.com/ballerina-platform/module-ballerinax-xero.projects/blob/main/examples/project_progress_report/project_progress_report.md) - Compare the estimated and logged minutes of every in-progress project.
