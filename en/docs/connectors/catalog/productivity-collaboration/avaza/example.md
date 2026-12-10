---
connector: true
connector_name: "avaza"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Avaza and retrieves the list of projects in your workspace, then logs the result.

**Operations used:**
- **List Projects** : Retrieves a paginated list of projects with details including status, billing type, budget, category, and date range.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Projects]
    B --> C[Avaza Connector]
    C --> D[(Avaza)]
```

## Prerequisites

- An Avaza account with a personal access token or an OAuth 2.0 application, as described in the [Setup Guide](../../../../en/docs/connectors/catalog/productivity-collaboration/avaza/setup-guide.md).

## Setting up the Avaza integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Avaza connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Avaza connector palette open before selection](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_01_palette.png)

### Step 2: Select the Avaza connector

1. Enter `avaza` in the search field.
2. Select the **Avaza** connector card.

## Configuring the Avaza connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection's auth token to a configurable variable.

- **Config** : The configurations to be used when initializing the connector, bound to the expression `{auth: {token: avazaToken}}` where `avazaToken` is a configurable variable.

![Avaza connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Avaza connection visible after saving](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **avazaToken** (`string`) : Your Avaza personal access token or OAuth 2.0 access token.

## Configuring the Avaza List Projects operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Projects operation

1. Select **Add Step** in the automation flow.
2. Expand **avazaClient** to display its operations.

![Avaza connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_04_operations_panel.png)

3. Select **List Projects**. This operation has no required parameters, so the default result variable can be used as is.

![Avaza List Projects operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Projects result

Add a log action for the returned value, then return to the visual flow.

![Completed Avaza flow with the configured operation](/img/connectors/catalog/productivity-collaboration/avaza/ballerinax_avaza_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/avaza_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/avaza_connector_sample)

## More code examples

The `Avaza` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-avaza/tree/main/examples/), covering the following use cases:

1. [Project kickoff setup](https://github.com/ballerina-platform/module-ballerinax-avaza/blob/main/examples/project_kickoff_setup/project_kickoff_setup.md) - Create a project for an existing customer, add a kickoff section and task, and confirm the result.
2. [Weekly timesheet summary](https://github.com/ballerina-platform/module-ballerinax-avaza/blob/main/examples/weekly_timesheet_summary/weekly_timesheet_summary.md) - Page through the timesheet entries of a date range and total the hours logged per project.
