---
connector: true
connector_name: "botify"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Botify and lists the projects available to a user account. It retrieves the user's project list and logs the result for inspection.

**Operations used:**
- **List user projects** : Retrieves the list of projects that a user account can access.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List user projects]
    B --> C[Botify Connector]
    C --> D((Botify))
```

## Prerequisites

- A Botify account with an API token that has access to the projects you want to list.

## Setting up the Botify integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Botify connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Botify connector palette open before selection](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_01_palette.png)

### Step 2: Select the Botify connector

1. Enter `Botify` in the search field.
2. Select the **Botify** connector card.

## Configuring the Botify connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The authorization header value used to authenticate requests to the Botify API.
- **Service Url** : The base URL of the Botify API.

![Botify connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Botify connection visible after saving](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiToken** (`string`) : The authorization value used to authenticate with the Botify API.
- **serviceUrl** (`string`) : The base URL of the Botify API.
- **username** (`string`) : The identifier of the user whose projects you want to list.

## Configuring the Botify List user projects operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List user projects operation

1. Select **Add Step** in the automation flow.
2. Expand **botifyClient** to display its operations.

![Botify connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_04_operations_panel.png)

3. Select **Get User Projects** and enter its required values.

- **Username** : The identifier of the user whose projects you want to list.

![Botify List user projects operation with all values entered before saving](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List user projects result

Add a log action for the returned value, then return to the visual flow.

![Completed Botify flow with the configured operation](/img/connectors/catalog/marketing-social/botify/ballerinax_botify_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/botify_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/botify_connector_sample)

## More code examples

The Botify connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-botify/tree/main/examples/), covering the following use cases:

- [Site crawl health report](https://github.com/ballerina-platform/module-ballerinax-botify/tree/main/examples/site_crawl_health_report/site_crawl_health_report.md) - Collect a project's analyses and report crawl statistics and sitemap coverage for the latest one.
- [Crawl data export workflow](https://github.com/ballerina-platform/module-ballerinax-botify/tree/main/examples/crawl_data_export_workflow/crawl_data_export_workflow.md) - Validate fields against the datamodel, start a URL export and wait for it to finish.
