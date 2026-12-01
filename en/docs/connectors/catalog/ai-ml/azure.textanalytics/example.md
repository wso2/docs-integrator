---
connector: true
connector_name: "azure.textanalytics"
title: "Example"
---

# Example

## What you'll build

This integration connects to Azure Text Analytics and detects the language of a short text document. An automation entry point runs the operation once and logs the detected language result.

**Operations used:**
- **Detect Language** : Detects the language of each document in a batch

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Detect Language]
    B --> C[Azure Text Analytics Connector]
    C --> D[(Azure Text Analytics API)]
```

## Prerequisites

- An Azure Cognitive Services Language (Text Analytics) resource.
- The subscription key and the endpoint of the resource. Follow the [Setup Guide](setup-guide.md) to get them.

## Setting up the Azure Text Analytics integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Azure Text Analytics connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Azure Textanalytics connector palette open before selection](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_01_palette.png)

### Step 2: Select the Azure Text Analytics connector

1. Enter `azure.textanalytics` in the search field.
2. Select the **Azure Text Analytics** connector card.

## Configuring the Azure Text Analytics connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Api Key Config** : The subscription key. Switch the field to **Expression** and enter `{ocpApimSubscriptionKey: textAnalyticsSubscriptionKey}`.
- **Service Url** : Set it to the `textAnalyticsServiceUrl` configurable.

![Azure Textanalytics connection form with all parameters bound before saving](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **textAnalyticsClient** appears under **Connections** in the project tree and on the design canvas.

![Azure Textanalytics connection visible after saving](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **textAnalyticsServiceUrl** (`string`) : The Text Analytics endpoint of your Language resource followed by `/text/analytics/v3.1`, for example `https://<resource-name>.cognitiveservices.azure.com/text/analytics/v3.1`.
- **textAnalyticsSubscriptionKey** (`string`) : One of the subscription keys of the Language resource.

## Configuring the Azure Text Analytics Detect Language operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Detect Language operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **textAnalyticsClient** under **Connections** to display its operations.

![Azure Textanalytics connection expanded to display operations before selection](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_04_operations_panel.png)

3. Select **Detect Language** and enter its required values.

- **Payload** : Switch the field to **Expression** and enter `{documents: [{id: "1", text: "Hello world"}]}`.
- **Result** : Set it to `languageResult`, the variable that stores the detection result.

![Azure Textanalytics Detect Language operation with all values entered before saving](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Detect Language result

1. Select the **+** below the **Detect Language** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `languageResult.toString()`, and select **Save**.

![Completed Azure Textanalytics flow with the configured operation](/img/connectors/catalog/ai-ml/azure.textanalytics/ballerinax_azure_textanalytics_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/azure.textanalytics_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/azure.textanalytics_connector_sample)

## More code examples

The `Azure Text Analytics` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-azure.textanalytics/tree/main/examples/), covering the following use cases:

- [Customer feedback insights](https://github.com/ballerina-platform/module-ballerinax-azure.textanalytics/blob/main/examples/customer_feedback_insights/customer_feedback_insights.md) - Detect the language, score the sentiment and extract key phrases from customer feedback.
- [PII redaction review](https://github.com/ballerina-platform/module-ballerinax-azure.textanalytics/blob/main/examples/pii_redaction_review/pii_redaction_review.md) - Redact personal information from support messages and link the remaining entities.
