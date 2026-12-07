---
connector: true
connector_name: "karbon"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Karbon and retrieves the list of contacts for a practice. The automation logs the returned contacts so you can confirm the connection and operation work end to end.

**Operations used:**
- **List Contacts** : Gets a list of contacts.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Contacts]
    B --> C[Karbon Connector]
    C --> D((Karbon))
```

## Prerequisites

- A Karbon account with API access enabled.
- An Application ID and an Access Key for your Karbon tenant. See the [Setup Guide](setup-guide.md).

## Setting up the Karbon integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Karbon connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Karbon connector palette open before selection](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_01_palette.png)

### Step 2: Select the Karbon connector

1. Enter `karbon` in the search field.
2. Select the **Karbon** connector card.

## Configuring the Karbon connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The Application ID and Access Key used to authorize requests.
- **Service Url** : The base URL of the Karbon API.

![Karbon connection form with all parameters bound before saving](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Karbon connection visible after saving](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiAuthorization** (`string`) : Your Karbon Application ID, used as a bearer token.
- **apiAccessKey** (`string`) : Your Karbon Access Key, from **Settings > Connected Apps**.
- **serviceUrl** (`string`) : The base URL of the Karbon API. Keep the default value.

## Configuring the Karbon List Contacts operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Contacts operation

1. Select **Add Step** in the automation flow.
2. Expand **karbonClient** to display its operations.

![Karbon connection expanded to display operations before selection](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_04_operations_panel.png)

3. Select **List Contacts**. This operation has no required parameters.

![Karbon List Contacts operation with all values entered before saving](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Contacts result

Add a log action for the returned value, then return to the visual flow.

![Completed Karbon flow with the configured operation](/img/connectors/catalog/erp-business/karbon/ballerinax_karbon_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/karbon_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/karbon_connector_sample)

## More code examples

The Karbon connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-karbon/tree/main/examples/), covering the following use cases:

1. [Client onboarding workflow](https://github.com/ballerina-platform/module-ballerinax-karbon/tree/main/examples/client_onboarding_workflow) - Creates a client organization, opens an onboarding work item for it and leaves a note for the team.
2. [Work item status report](https://github.com/ballerina-platform/module-ballerinax-karbon/tree/main/examples/work_item_status_report) - Pages through all work items, prints the latest ones in detail and lists the firm's teams.
