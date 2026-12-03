---
connector: true
connector_name: "commercetools.auditlog"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the change history of a commercetools project. The integration calls the commercetools Audit Log connector and returns the change records for the project, including who changed each resource and when.

**Operations used:**
- **List Change History** : Returns a paged list of change records for the resources of a commercetools project.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Change History]
    B --> C[commercetools Audit Log Connector]
    C --> D((commercetools API))
```

## Prerequisites

- A commercetools project and an API client with the **View audit log** scope (`view_audit_log`)
- The client ID and client secret of the API client

## Setting up the Commercetools Audit Log integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Commercetools Audit Log connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![commercetools Audit Log connector palette open before selection](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_01_palette.png)

### Step 2: Select the Commercetools Audit Log connector

1. Enter `commercetools Auditlog` in the search field.
2. Select the **commercetools Auditlog** connector card.

## Configuring the Commercetools Audit Log connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector. Bind the `clientId` and `clientSecret` fields of the `auth` record to configurable variables.
- **Service Url** : The base URL of the commercetools history API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `commercetoolsAuditlog`.

![commercetools Audit Log connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![commercetools Audit Log connection visible after saving](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the commercetools history API, for example `https://history.us-central1.gcp.commercetools.com`.
- **clientId** (`string`) : The client ID of the commercetools API client.
- **clientSecret** (`string`) : The client secret of the commercetools API client.

## Configuring the Commercetools Audit Log List Change History operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Configure the List Change History operation

1. Select the **+** icon below **Start** in the automation flow.
2. Expand **commercetoolsAuditlog** to display its operations.

![commercetools Audit Log connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_04_operations_panel.png)

3. Select **List Change History**. Then configure the parameters:
   - **Project Key** : The key of the commercetools project whose change history to read.
   - **Result** : The name of the variable that stores the returned page of change records. This example uses `changeHistoryPage`.

![commercetools Audit Log List Change History operation with the project key and result variable entered before saving](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_05_operation_form.png)

4. Select **Save**.

The automation flow now calls the connector to list the change history of the project.

![Completed commercetools Audit Log flow with the configured operation](/img/connectors/catalog/ecommerce/commercetools.auditlog/commercetools_auditlog_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.auditlog_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.auditlog_connector_sample)

## More code examples

The commercetools Audit Log connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-commercetools.auditlog/tree/main/examples/), covering the following use cases:

1. [Recent changes report](https://github.com/ballerina-platform/module-ballerinax-commercetools.auditlog/tree/main/examples/recent_changes_report) - Read the Project's change history for a recent time window, follow every page, and report how many changes each user made.

2. [Resource change trail](https://github.com/ballerina-platform/module-ballerinax-commercetools.auditlog/tree/main/examples/resource_change_trail) - Find the most recently changed resource of a type and print its full change trail.
