---
connector: true
connector_name: "azure.datalake"
title: "Example"
---

# Example

## What you'll build

This integration connects to Azure Datalake and lists the filesystems in a storage account. An automation entry point runs the operation once and logs the returned list.

**Operations used:**
- **List Filesystems** : Lists the filesystems in the storage account

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Filesystems]
    B --> C[Azure Datalake Connector]
    C --> D[(Azure Data Lake Storage)]
```

## Prerequisites

- An Azure storage account with a hierarchical namespace, a Microsoft Entra application with the Azure Storage `user_impersonation` permission, and a user with the Storage Blob Data Reader role or higher.
- The client ID, client secret, tenant ID and a refresh token. Follow the [Setup Guide](setup-guide.md) to get them.

## Setting up the Azure Datalake integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Azure Datalake connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Azure Datalake connector palette open before selection](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_01_palette.png)

### Step 2: Select the Azure Datalake connector

1. Enter `azure.datalake` in the search field.
2. Select the **Azure Datalake** connector card.

## Configuring the Azure Datalake connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Auth** : The OAuth 2.0 refresh token credentials. Switch the field to **Expression** and enter ``{clientId: datalakeClientId, clientSecret: datalakeClientSecret, refreshToken: datalakeRefreshToken, refreshUrl: string `https://login.microsoftonline.com/${datalakeTenantId}/oauth2/v2.0/token`, scopes: ["https://storage.azure.com/user_impersonation", "offline_access"]}``.
- **Service Url** : Switch the field to **Expression** and enter `` string `https://${datalakeStorageAccount}.dfs.core.windows.net` ``.

![Azure Datalake connection form with all parameters bound before saving](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **datalakeClient** appears under **Connections** in the project tree and on the design canvas.

![Azure Datalake connection visible after saving](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **datalakeStorageAccount** (`string`) : The name of the storage account with the hierarchical namespace enabled.
- **datalakeTenantId** (`string`) : The directory (tenant) ID of the Microsoft Entra application.
- **datalakeClientId** (`string`) : The application (client) ID of the Microsoft Entra application.
- **datalakeClientSecret** (`string`) : The client secret value of the application.
- **datalakeRefreshToken** (`string`) : The refresh token obtained in the setup guide.

## Configuring the Azure Datalake List Filesystems operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Filesystems operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **datalakeClient** under **Connections** to display its operations.

![Azure Datalake connection expanded to display operations before selection](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_04_operations_panel.png)

3. Select **List Filesystems**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Set it to `filesystems`, the variable that stores the returned filesystem list.

![Azure Datalake List Filesystems operation with all values entered before saving](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Filesystems result

1. Select the **+** below the **List Filesystems** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `filesystems.toString()`, and select **Save**.

![Completed Azure Datalake flow with the configured operation](/img/connectors/catalog/storage-file/azure.datalake/ballerinax_azure_datalake_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/azure.datalake_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/azure.datalake_connector_sample)

## More code examples

The `Azure Data Lake` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-azure.datalake/tree/main/examples/), covering the following use cases:

1. [Daily extract ingestion](https://github.com/ballerina-platform/module-ballerinax-azure.datalake/tree/main/examples/daily_extract_ingestion) - Upload a local extract into a dated directory in chunks, then list the directory and read the file back.
