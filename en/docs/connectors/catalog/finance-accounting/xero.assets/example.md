---
connector: true
connector_name: "xero.assets"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that retrieves the fixed asset settings of a Xero organisation. The integration calls the Xero Assets connector and returns the settings of the organisation, such as the asset number prefix and the last depreciation date, then logs them.

**Operations used:**
- **Get Settings** : Returns the fixed asset settings of a Xero organisation.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Settings]
    B --> C[Xero Assets Connector]
    C --> D((Xero Assets API))
```

## Prerequisites

- A Xero account with at least one organisation
- A Xero app with the `assets.read` scope, its client ID and client secret
- A refresh token for the app and the tenant ID of the Xero organisation

## Setting up the Xero Assets integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Xero Assets connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Xero Assets connector palette open before selection](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_01_palette.png)

### Step 2: Select the Xero Assets connector

1. Enter `xero.assets` in the search field.
2. Select the **Xero Assets** connector card.

## Configuring the Xero Assets connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector. Bind the `clientId`, `clientSecret`, and `refreshToken` fields of the `auth` record to configurable variables.
- **Service Url** : The base URL of the Xero Assets API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `assetsClient`.

![Xero Assets connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![Xero Assets connection visible after saving](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the Xero Assets API, `https://api.xero.com/assets.xro/1.0`.
- **clientId** (`string`) : The client ID of the Xero app.
- **clientSecret** (`string`) : The client secret of the Xero app.
- **refreshToken** (`string`) : The refresh token obtained for the Xero app.
- **tenantId** (`string`) : The tenant ID of the Xero organisation to query.

## Configuring the Xero Assets Get Settings operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Configure the Get Settings operation

1. Select the **+** icon below **Start** in the automation flow.
2. Expand **assetsClient** to display its operations.

![Xero Assets connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_04_operations_panel.png)

3. Select **Get Settings**. Then configure the parameters:
   - **Headers** : The headers sent with the request. Switch to **Expression** and enter `{xeroTenantId: tenantId}` so that the request targets the organisation identified by the `tenantId` configurable.
   - **Result** : The name of the variable that stores the returned settings. The default name is `assetsSetting`.

![Xero Assets Get Settings operation with the headers and result variable entered before saving](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_05_operation_form.png)

4. Select **Save**.

The automation flow now calls the connector to retrieve the fixed asset settings of the organisation.

![Completed Xero Assets flow with the configured operation](/img/connectors/catalog/finance-accounting/xero.assets/xero_assets_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/xero.assets_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/xero.assets_connector_sample)

## More code examples

The `Xero Assets` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-xero.assets/tree/main/examples/), covering the following use cases:

1. [Asset register review](https://github.com/ballerina-platform/module-ballerinax-xero.assets/tree/main/examples/asset_register_review) - Page through every registered fixed asset, total the purchase price and book value, and inspect the latest purchase.

2. [Asset type onboarding](https://github.com/ballerina-platform/module-ballerinax-xero.assets/tree/main/examples/asset_type_onboarding) - Create a fixed asset type if it is missing, record a new asset against it and confirm the numbering settings.
