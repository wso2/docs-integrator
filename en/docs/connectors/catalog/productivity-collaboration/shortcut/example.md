---
connector: true
connector_name: "shortcut"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the categories in your Shortcut workspace. The integration calls the Shortcut connector and logs the result after the call completes.

**Operations used:**
- **List Categories** : Retrieves the categories configured in your Shortcut workspace.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Categories]
    B --> C[Shortcut Connector]
    C --> D((Shortcut API))
```

## Prerequisites

- A Shortcut account with access to the workspace you want to query
- A Shortcut API token generated from your account settings
- The base URL of the Shortcut REST API

## Setting up the Shortcut integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Shortcut connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Shortcut connector palette open before selection](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_01_palette.png)

### Step 2: Select the Shortcut connector

1. Enter `Shortcut` in the search field.
2. Select the **Shortcut** connector card.

## Configuring the Shortcut connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The API token configuration. Bind the `shortcutToken` field to a configurable variable.
- **Service Url** : The base URL of the Shortcut REST API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `shortcutClient`.

![Shortcut connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Shortcut connection visible after saving](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree, below **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the Shortcut REST API.
- **shortcutToken** (`string`) : The API token generated from your Shortcut account settings.

## Configuring the Shortcut List Categories operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Categories operation

1. Select **Add Step** in the automation flow.
2. Expand **shortcutClient** to display its operations.

![Shortcut connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_04_operations_panel.png)

3. Select **List Categories**. This operation has no required parameters.

- **Headers** : Optional headers to send with the request. Leave this empty.
- **Result** : The name of the variable that stores the returned categories. This example uses `shortcutCategory`.

![Shortcut List Categories operation with the result variable configured before saving](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Categories result

1. Select **Add Step** after the **Error Handler**.
2. Select **Logging**, then select **Log Info**.
3. Enter `Shortcut categories listed` as the message.
4. Select **Save**, then return to the visual flow.

![Completed Shortcut flow with the configured operation](/img/connectors/catalog/productivity-collaboration/shortcut/shortcut_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/shortcut_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/shortcut_connector_sample)

## More code examples

The `Shortcut` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-shortcut/tree/main/examples/), covering the following use cases:

1. [Iteration story planning](https://github.com/ballerina-platform/module-ballerinax-shortcut/tree/main/examples/iteration_story_planning) - Create an iteration, add a story to it and set its estimate.
2. [Epic progress report](https://github.com/ballerina-platform/module-ballerinax-shortcut/tree/main/examples/epic_progress_report) - Report story progress for every epic and search stories.
