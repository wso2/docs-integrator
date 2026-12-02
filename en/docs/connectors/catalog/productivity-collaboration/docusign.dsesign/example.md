---
connector: true
connector_name: "docusign.dsesign"
title: "Example"
---

# Example

## What you'll build

Build an integration that retrieves the details of a DocuSign account. The integration uses the Get Account operation of the Docusign eSignature connector to call the DocuSign eSignature REST API and logs any error that occurs.

**Operations used:**
- **Get Account** : Retrieves the account information for the specified account.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Account]
    B --> C[Docusign eSignature Connector]
    C --> D((DocuSign eSignature API))
```

## Prerequisites

- A DocuSign developer or production account
- An access token for the DocuSign eSignature REST API
- The account ID of the DocuSign account to query

## Setting up the Docusign eSignature integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Docusign eSignature connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Docusign eSignature connector palette open before selection](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_01_palette.png)

### Step 2: Select the DocuSign DS eSign connector

1. Enter `docusign.dsesign` in the search field.
2. Select the **DocuSign DS eSign** connector card.

## Configuring the Docusign eSignature connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection parameter to a configurable variable.

- **Config** : The connector configuration, which holds the bearer token used to authenticate with the DocuSign eSignature API. Use the record expression that binds the token to a configurable variable.
- **Service Url** : The URL of the DocuSign eSignature REST API. Bind it to a configurable variable.

![Docusign Dsesign connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![Docusign Dsesign connection visible after saving](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The URL of the DocuSign eSignature REST API.
- **accessToken** (`string`) : The bearer token that authenticates the connection.
- **accountId** (`string`) : The ID of the DocuSign account to query.

## Configuring the Docusign eSignature Get Account operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Account operation

1. Select the empty node in the automation flow to add a step.
2. Expand **dsesignClient** to display its operations.

![Docusign Dsesign connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_04_operations_panel.png)

3. Select **Get Account** and enter its required values.

- **Account Id** : The ID of the DocuSign account to query. Bind it to the `accountId` configurable variable.

![Docusign Dsesign Get Account operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_05_operation_form.png)

4. Select **Save**.

The completed flow runs from **Start** to the **Get Account** operation, with the error handler attached.

![Completed Docusign Dsesign flow with the configured operation](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/ballerinax_docusign_dsesign_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/docusign.dsesign_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/docusign.dsesign_connector_sample)

## More code examples

The DocuSign eSignature connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-docusign.dsesign/tree/main/examples/), covering the following use cases:

1. [Send documents for esignatures](https://github.com/ballerina-platform/module-ballerinax-docusign.dsesign/tree/main/examples/send-documents-for-esignatures) - Send an envelope with a document to a recipient to add their eSignature, then list the envelope's documents.
2. [Create digital signatures](https://github.com/ballerina-platform/module-ballerinax-docusign.dsesign/tree/main/examples/create-digital-signatures) - Add a signature image for a DocuSign user, then list the user's signatures and read one back.
