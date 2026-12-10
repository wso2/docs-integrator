---
connector: true
connector_name: "webscraping.ai"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves WebScraping.AI account information, such as remaining API credits and concurrency limits, using the WebScraping AI connector, then logs the result.

**Operations used:**
- **Get Account** : Returns your WebScraping.AI account's remaining API credits, pay-as-you-go balance, concurrency limit, and next billing cycle reset time.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Account]
    B --> C[WebScraping AI Connector]
    C --> D[(WebScraping.AI API)]
```

## Prerequisites

- A WebScraping.AI account with an API key.

## Setting up the WebScraping AI integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the WebScraping AI connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![WebScraping AI connector palette open before selection](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_01_palette.png)

### Step 2: Select the WebScraping AI connector

1. Enter `WebScraping AI` in the search field.
2. Select the **WebScraping AI** connector card.

## Configuring the WebScraping AI connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The WebScraping.AI API key, sent as the `api_key` query parameter with every request.

![WebScraping AI connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![WebScraping AI connection visible after saving](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **aiApiKey** (`string`) : Your WebScraping.AI API key.

## Configuring the WebScraping AI Get Account operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Account operation

1. Select **Add Step** in the automation flow.
2. Expand **aiClient** to display its operations.

![WebScraping AI connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_04_operations.png)

3. Select **Get Account**. This operation has no required parameters.

![WebScraping AI Get Account operation with all values entered before saving](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Account result

Add a log action for the returned value, then return to the visual flow.

![Completed WebScraping AI flow with the configured operation](/img/connectors/catalog/developer-tools/webscraping.ai/ballerinax_webscraping_ai_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/webscraping.ai_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/webscraping.ai_connector_sample)

## More code examples

The `WebScraping.AI` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-webscraping.ai/tree/main/examples/), covering the following use cases:

1. [Page content summarizer](https://github.com/ballerina-platform/module-ballerinax-webscraping.ai/tree/main/examples/page_content_summarizer) - Check the account quota, convert a web page to Markdown and ask an LLM a question about it.
2. [Search result extractor](https://github.com/ballerina-platform/module-ballerinax-webscraping.ai/tree/main/examples/search_result_extractor) - Run a search query and extract a structured field from the top result.
