---
connector: true
connector_name: "clever.data"
title: "Example"
---

# Example

## What you'll build

This example shows how to connect to Clever Data from a WSO2 Integrator automation and retrieve the list of school districts available to your application.

**Operations used:**
- **Get Districts** : Retrieves the list of districts accessible to the application.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Districts]
    B --> C[Clever Data Connector]
    C --> D[(Clever Data API)]
```

## Prerequisites

- A Clever developer account with an application configured for API access, and a corresponding API token.

## Setting up the Clever Data integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Clever Data connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Clever Data connector palette open before selection](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_01_palette.png)

### Step 2: Select the Clever Data connector

1. Enter `clever.data` in the search field.
2. Select the **Clever Data** connector card.

## Configuring the Clever Data connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations to be used when initializing the connector, including the authentication token. Switch to **Expression** mode and enter `{auth: {token: cleverDataToken}}`, binding `cleverDataToken` to a new configurable.
- **Service Url** : URL of the target service. Bound to a new configurable `cleverDataServiceUrl`, keeping the connector's own default value `https://api.clever.com/v3.1`.

![Clever Data connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Clever Data connection visible after saving](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **cleverDataToken** (`string`) : Your Clever API token. Leave empty in source control and set it only in a local, untracked `Config.toml`.
- **cleverDataServiceUrl** (`string`) : The Clever Data API base URL. Defaults to `https://api.clever.com/v3.1`.

## Configuring the Clever Data Get Districts operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Districts operation

1. Select **Add Step** in the automation flow.
2. Expand **dataClient** to display its operations.

![Clever Data connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_04_operations_panel.png)

3. Select **Get Districts**. This operation has no required parameters; the generated result variable `dataDistrictsresponse` captures the response.

![Clever Data Get Districts operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Districts result

Add a log action for the returned value, then return to the visual flow.

![Completed Clever Data flow with the configured operation](/img/connectors/catalog/productivity-collaboration/clever.data/ballerinax_clever_data_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/clever.data_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/clever.data_connector_sample)

## More code examples

The `Clever Data` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-clever.data/tree/main/examples/), covering the following use cases:

1. [School roster overview](https://github.com/ballerina-platform/module-ballerinax-clever.data/tree/main/examples/school_roster_overview) - List the districts, the schools in them and the sections taught at each school.
2. [Assignment grading workflow](https://github.com/ballerina-platform/module-ballerinax-clever.data/tree/main/examples/assignment_grading_workflow) - Create an assignment in a section, update it and review or grade the student submissions.
