---
connector: true
connector_name: "netsuite.hr"
title: "Example"
description: "Build an automation that gets a employee from Oracle NetSuite with the Oracle NetSuite HR connector."
keywords: ["netsuite.hr", "netsuite", "oracle", "erp", "example"]
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Example

## What you'll build

Build an Oracle NetSuite integration with the Oracle NetSuite HR connector in Choreo Integrator's low-code canvas. The integration connects to NetSuite with OAuth 2.0 client credentials bound to configurable variables, gets a employee by its internal ID, and logs it.

**Operations used:**
- **Get Employee**: Gets an employee.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Employee Operation]
    B --> C[Oracle NetSuite HR Connector]
    C --> D[(Oracle NetSuite)]
```

## Prerequisites

- An Oracle NetSuite account with REST web services enabled, an integration record, and a certificate mapping for OAuth 2.0 client credentials. See the [Setup Guide](setup-guide.md).
- The internal ID of a employee that the role of the integration can view.

## Setting up the Oracle NetSuite HR integration

> **New to Choreo Integrator?** Follow the [Create a New Integration](product://integrator/develop-and-test/create-workspace) guide to set up your integration first, then return here to add the connector.

## Adding the Oracle NetSuite HR connector

### Step 1: Open the add connection palette

On the integration's **Overview** page, select **+ Add Artifact** (on a new, empty integration, select **Add Artifact manually**), then select **Connection** under **Other Artifacts**. The **Add Connection** palette opens.

### Step 2: Search for and select the Oracle NetSuite HR connector

1. In the search box, type `netsuite.hr`.
2. Select the **Hr** card from the results.

<ThemedImage
    alt="Add Connection palette with netsuite.hr in the search box and the Hr card in the results"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_01_palette.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_01_palette.png'),
    }}
/>

## Configuring the Oracle NetSuite HR connection

### Step 3: Bind the connection parameters to configurable variables

The connection has one field, **Config**, which holds the NetSuite account ID and the credentials.

1. Create four `string` configurables from the field's helper panel (**Configurables** > **New Configurable**): `accountId`, `clientId`, `certificateId` and `privateKeyPath`. Leave their default values empty.
2. Switch **Config** to **Expression** and enter:

    ```ballerina
    {accountId: accountId, auth: {clientId: clientId, certificateId: certificateId, privateKey: {path: privateKeyPath}}}
    ```

3. Set **Connection Name** to `hrClient`.

<ThemedImage
    alt="Oracle NetSuite HR connection form with Config bound to configurable variables"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_02_connection_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_02_connection_form.png'),
    }}
/>

:::tip
To use token-based authentication instead, enter `{accountId: accountId, auth: {consumerKey: consumerKey, consumerSecret: consumerSecret, tokenId: tokenId, tokenSecret: tokenSecret}}` and create those configurables.
:::

### Step 4: Save the connection

Select **Save Connection**. The `hrClient` connection appears on the canvas and under **Connections** in the project tree.

<ThemedImage
    alt="Integration design view showing the hrClient connection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_03_connections_list.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_03_connections_list.png'),
    }}
/>

### Step 5: Set actual values for your configurables

1. In the left panel, select **Configurations** (at the bottom of the project tree).
2. Set a value for each configurable:

- **accountId** (`string`) : the NetSuite account ID, for example `1234567`, or `1234567_SB1` for a sandbox
- **clientId** (`string`) : the client ID of the integration record
- **certificateId** (`string`) : the certificate ID of the OAuth 2.0 client credentials mapping
- **privateKeyPath** (`string`) : the path of the PEM file that holds the private key of the certificate

## Configuring the Oracle NetSuite HR Get Employee operation

### Step 6: Add an automation entry point

On the **Overview** page, select **+ Add Artifact**, then select **Automation** and select **Create**. An automation flow is added with **Start** and **Error Handler** nodes.

### Step 7: Select and configure the Get Employee operation

1. Select the **+** button below **Start** to open the node panel.
2. Expand **hrClient** under **Connections** to see its operations.

<ThemedImage
    alt="hrClient connection expanded in the node panel showing its operations"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_04_operations_panel.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_04_operations_panel.png'),
    }}
/>

3. Select **Get Employee** and fill in the fields:

- **Id** : `212`, the internal ID of the employee
- **Result** : `employee`, the variable that holds the employee
- **Result Type** : `hr:Employee`, set by the operation

<ThemedImage
    alt="Get Employee operation form with the values entered"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_05_operation_filled.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_05_operation_filled.png'),
    }}
/>

4. Select **Save**.

### Step 8: Log the result

1. Select the **+** button below the **Get Employee** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `employee.toJsonString()`, and select **Save**.

<ThemedImage
    alt="Completed automation flow: Start, Get Employee, Log Info, Error Handler"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_06_completed_flow.png'),
        dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.hr/netsuite_hr_screenshot_06_completed_flow.png'),
    }}
/>

When the integration runs, it gets the employee and logs it as JSON.

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/netsuite.hr_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/netsuite.hr_connector_sample)
