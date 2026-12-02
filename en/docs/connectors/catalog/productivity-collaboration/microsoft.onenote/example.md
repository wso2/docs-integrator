---
connector: true
connector_name: "microsoft.onenote"
title: "Example"
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Example

## What you'll build

This example builds an automation that retrieves the OneNote details of the signed-in Microsoft user and logs them. The automation uses the Microsoft OneNote connector to call Microsoft Graph with an OAuth 2.0 access token that you supply through a configurable variable.

**Operations used:**
- **Get Onenote** : Retrieves the OneNote resource for the signed-in user.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Onenote operation]
    B --> C[Microsoft OneNote connector]
    C --> D((Microsoft Graph OneNote API))
```

## Prerequisites

- A Microsoft 365 account with access to OneNote.
- An OAuth 2.0 access token with permission to read the signed-in user's OneNote resources, such as `Notes.Read`.

## Setting up the Microsoft OneNote integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Microsoft OneNote connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

<ThemedImage
    alt="Microsoft OneNote connector palette open before selection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_01_palette.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_01_palette.png'),
    }}
/>

### Step 2: Select the Microsoft OneNote connector

1. Enter `onenote` in the search field.
2. Select the **Microsoft Onenote** connector card.

## Configuring the Microsoft OneNote connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable so that no credential is stored in the integration.

- **Config** : The connector configuration record. Enter the access token through the configurable variable.
- **Service Url** : The base URL of the Microsoft Graph service. The default value is used when the field is empty.
- **Connection Name** : The name of the connection. Keep the default name.

<ThemedImage
    alt="Microsoft OneNote connection form with parameters bound to configurable variables before saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_02_connection_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_02_connection_form.png'),
    }}
/>

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

<ThemedImage
    alt="Microsoft OneNote connection visible in the Connections section after saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_03_connections_list.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_03_connections_list.png'),
    }}
/>

### Step 5: Set actual values for your configurables

1. Select **Configurations** in the project tree.
2. Enter a value for each configurable listed below before you run the integration.

- **onenoteToken** (`string`) : The OAuth 2.0 access token used to call Microsoft Graph.
- **onenoteServiceUrl** (`string`) : The base URL of Microsoft Graph. Keep the default value unless you use a different endpoint.

## Configuring the Microsoft OneNote Get Onenote operation

### Step 6: Add an automation entry point

1. Select **Add Artifact**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Onenote operation

1. Select the **+** node below **Start** in the automation flow.
2. Expand **onenoteClient** to display its operations.

<ThemedImage
    alt="Microsoft OneNote connection expanded to display its operations before selection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_04_operations_panel.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_04_operations_panel.png'),
    }}
/>

3. Select **Get Onenote**. This operation has no required parameters.
4. Enter `onenoteInfo` in the result variable field.

- **Result** : The name of the variable that stores the returned OneNote resource.

<ThemedImage
    alt="Microsoft OneNote Get Onenote operation with the result variable set before saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_05_operation_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_05_operation_form.png'),
    }}
/>

5. Select **Save**.

### Step 8: Log the Get Onenote result

1. Select the **+** node below the **onenote : getOnenote** step.
2. Select **Log Info** under **Logging**.
3. Select **Expression** for **Msg**, and enter `onenoteInfo.toString()`.
4. Select **Save**, and return to the visual flow.

<ThemedImage
    alt="Completed Microsoft OneNote flow with the Get Onenote operation and log step"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_06_completed_flow.png'),
        dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/ballerinax_microsoft_onenote_screenshot_06_completed_flow.png'),
    }}
/>
