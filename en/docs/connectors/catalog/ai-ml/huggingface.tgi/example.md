---
connector: true
connector_name: "huggingface.tgi"
title: "Example"
---

# Example

## What you'll build

This example shows how to generate text from a prompt using a Hugging Face Text Generation Inference (TGI) server. The integration sends a text prompt to the server and logs the generated response.

**Operations used:**
- **Generate Tokens** : Generates text from an input prompt using the configured model.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Generate Tokens]
    B --> C[Hugging Face TGI Connector]
    C --> D[(Hugging Face TGI Server)]
```

## Prerequisites

- A running Hugging Face Text Generation Inference (TGI) server and its service URL.
- A bearer token for the TGI server, if authentication is enabled.

## Setting up the Hugging Face TGI integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Hugging Face TGI connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Hugging Face TGI connector palette open before selection](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_01_palette.png)

### Step 2: Select the Hugging Face TGI connector

1. Enter `huggingface.tgi` in the search field.
2. Select the **Tgi** connector card.

## Configuring the Hugging Face TGI connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The bearer token used to authenticate with the TGI server, bound to a configurable string.
- **Service Url** : The base URL of the TGI server, bound to a configurable string.

![Hugging Face TGI connection form with all parameters bound before saving](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Hugging Face TGI connection visible after saving](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **hfToken** (`configurable string`) : The bearer token for the TGI server.
- **serviceUrl** (`configurable string`) : The base URL of the TGI server.

## Configuring the Hugging Face TGI Generate Tokens operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Generate Tokens operation

1. Select **Add Step** in the automation flow.
2. Expand the connection to display its operations.

![Hugging Face TGI connection expanded to display operations before selection](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_04_operations_panel.png)

3. Select **Generate Tokens** and enter its required values.

- **Payload** : The input text and generation parameters, for example a record containing the prompt.

![Hugging Face TGI Generate Tokens operation with all values entered before saving](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Generate Tokens result

Add a log action for the returned value, then return to the visual flow.

![Completed Hugging Face TGI flow with the configured operation](/img/connectors/catalog/ai-ml/huggingface.tgi/ballerinax_huggingface_tgi_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/huggingface.tgi_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/huggingface.tgi_connector_sample)

## More code examples

The `Hugging Face TGI` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-huggingface.tgi/tree/main/examples/), covering the following use cases:

1. [Text generation with a health check](https://github.com/ballerina-platform/module-ballerinax-huggingface.tgi/blob/main/examples/text_generation_health_check/text_generation_health_check.md) - Check the health of a TGI server, read the model information and generate text from a prompt.

2. [Chat assistant with tokenization](https://github.com/ballerina-platform/module-ballerinax-huggingface.tgi/blob/main/examples/chat_assistant_tokenization/chat_assistant_tokenization.md) - Count the tokens of a templated chat prompt and ask the served model for a chat completion.
