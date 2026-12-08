---
connector: true
connector_name: "weaviate"
title: "Example"
---

# Example

## What you'll build

Build an integration that lists the collections in a Weaviate instance. The integration uses the List Collections operation of the Weaviate connector to call the Weaviate REST API, logs the returned schema, and logs any error that occurs.

**Operations used:**
- **List Collections** : Retrieves the definitions of all collections in the Weaviate instance.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Collections]
    B --> C[Weaviate Connector]
    C --> D[(Weaviate instance)]
```

## Prerequisites

- A running Weaviate instance, with its base URL
- An API key for the Weaviate instance

## Setting up the Weaviate integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Weaviate connector

### Step 1: Open the connector palette

1. Select **Add Artifact** on the integration overview.
2. Select **Connection**.

![Weaviate connector palette open before selection](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_01_palette.png)

### Step 2: Select the Weaviate connector

1. Enter `weaviate` in the search field.
2. Select the **Weaviate** connector card.

## Configuring the Weaviate connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable. Keep the default connection name, `weaviateClient`.

- **Config** : The connector configuration that holds the API key for the Weaviate instance. Select **Expression** and enter the record `{auth: {token: apiKey}}`.
- **Service Url** : The base URL of the Weaviate instance. Bind it to the `serviceUrl` configurable variable.

![Weaviate connection form with all parameters bound before saving](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![Weaviate connection visible after saving](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the Weaviate instance.
- **apiKey** (`string`) : The API key of the Weaviate instance.

## Configuring the Weaviate List Collections operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the default settings.

### Step 7: Expand the connection and configure the List Collections operation

1. Select the add node control in the automation flow to open the node panel.
2. Expand **weaviateClient** to display its operations.

![Weaviate connection expanded to display operations before selection](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_04_operations_panel.png)

3. Select **List Collections**. The operation has no required parameters, so keep the default result variable, `weaviateSchema`.

![Weaviate List Collections operation with all values entered before saving](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the collection schema

Add a **Log Info** step under **Logging** after the operation. Select **Expression** for the message and enter `weaviateSchema.toString()`, and then select **Save**.

![Completed Weaviate flow with the configured operation](/img/connectors/catalog/ai-ml/weaviate/ballerinax_weaviate_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/weaviate_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/weaviate_connector_sample)

## More code examples

The Weaviate connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-weaviate/tree/main/examples/), covering the following use cases:

1. [Collection data management](https://github.com/ballerina-platform/module-ballerinax-weaviate/tree/main/examples/collection_data_management) - Create a collection, add a property, import a batch of objects, list them and delete the objects that match a filter.

2. [Access role setup](https://github.com/ballerina-platform/module-ballerinax-weaviate/tree/main/examples/access_role_setup) - Create a read-only role, create a database user, assign the role to the user and read back the user's roles.
