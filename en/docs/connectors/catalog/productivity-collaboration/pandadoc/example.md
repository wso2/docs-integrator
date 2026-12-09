---
connector: true
connector_name: "pandadoc"
title: "Example"
---

# Example

## What you'll build

Build an integration that lists the documents in your PandaDoc workspace. The integration uses the List Documents operation of the PandaDoc connector to call the PandaDoc API, logs the returned document list, and logs any error that occurs.

**Operations used:**
- **List Documents** : Retrieves the documents in your PandaDoc workspace.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Documents]
    B --> C[PandaDoc Connector]
    C --> D((PandaDoc API))
```

## Prerequisites

- A PandaDoc account with API access
- A PandaDoc access token for the account
- Network access to the PandaDoc API, which is `https://api.pandadoc.com` by default

## Setting up the PandaDoc integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the PandaDoc connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![PandaDoc connector palette open before selection](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_01_palette.png)

### Step 2: Select the PandaDoc connector

1. Enter `pandadoc` in the search field.
2. Select the **PandaDoc** connector card.

## Configuring the PandaDoc connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable.

- **Config** : The connector configuration, which holds the bearer token used to authenticate with the PandaDoc API. Select **Expression** and enter the record `{auth: {token: accessToken}}`.
- **Service Url** : The base URL of the PandaDoc API. Bind it to the `serviceUrl` configurable variable.

![PandaDoc connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![PandaDoc connection visible after saving](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree, below **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the PandaDoc API, for example `https://api.pandadoc.com`.
- **accessToken** (`string`) : The PandaDoc access token for your account.

## Configuring the PandaDoc List Documents operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the default settings.

### Step 7: Expand the connection and configure the List Documents operation

1. Select the add node control in the automation flow to open the node panel.
2. Expand **pandadocClient** to display its operations.

![PandaDoc connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_04_operations_panel.png)

3. Select **List Documents**. The operation has no required parameters, so keep the default result variable, `pandadocDocumentlistresponse`.

![PandaDoc List Documents operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the document list

Add a **Log Info** step under **Logging** after the operation, and set its message to the document list by entering the expression `pandadocDocumentlistresponse.toString()`. Select **Save**, then return to the visual flow.

![Completed PandaDoc flow with the configured operation](/img/connectors/catalog/productivity-collaboration/pandadoc/ballerinax_pandadoc_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/pandadoc_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/pandadoc_connector_sample)

## More code examples

The `PandaDoc` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-pandadoc/blob/main/examples), covering the following use cases:

1. [Contract send workflow](https://github.com/ballerina-platform/module-ballerinax-pandadoc/blob/main/examples/contract_send_workflow/contract_send_workflow.md) - Create a document from a template, wait until it is ready, optionally send it for signature and read back its details.
2. [Webhook subscription setup](https://github.com/ballerina-platform/module-ballerinax-pandadoc/blob/main/examples/webhook_subscription_setup/webhook_subscription_setup.md) - Make sure a webhook subscription exists, read it back and optionally remove it.
