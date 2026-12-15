---
connector: true
connector_name: "apideck.proxy"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Apideck's Unify Proxy API and forwards a GET request to a downstream service through a configured connection. The integration logs the response status code after the call completes.

**Operations used:**
- **Proxy Get** : Forwards a downstream GET request through Apideck's Unify Proxy.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Proxy Get]
    B --> C[Apideck Proxy Connector]
    C --> D((Downstream service))
```

## Prerequisites

- An Apideck account with an API key and an application ID.

## Setting up the Apideck Proxy integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Apideck Proxy connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Apideck Proxy connector palette open before selection](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_01_palette.png)

### Step 2: Select the Apideck Proxy connector

1. Enter `apideck.proxy` in the search field.
2. Select the **Apideck Proxy** connector card.

## Configuring the Apideck Proxy connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The authentication configuration for the connector, including the bearer token used to call Apideck Unify.
- **Service Url** : The base URL of the Apideck Unify API.

![Apideck Proxy connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Apideck Proxy connection visible after saving](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiKey** (`string`) : The Apideck API key used as the bearer token for authentication.
- **serviceUrl** (`string`) : The base URL of the Apideck Unify API.
- **appId** (`string`) : The Apideck application ID sent as the `x-apideck-app-id` header on each request.

## Configuring the Apideck Proxy Proxy Get operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Proxy Get operation

1. Select **Add Step** in the automation flow.
2. Expand **proxyClient** to display its operations.

![Apideck Proxy connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_04_operations_panel.png)

3. Select **Proxy Get** and enter its required values.

- **Headers** : Headers sent with the downstream request, including the `x-apideck-app-id` header bound to the `appId` configurable variable.

![Apideck Proxy Proxy Get operation with all values entered before saving](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Proxy Get result

Add a log action for the returned value, then return to the visual flow.

![Completed Apideck Proxy flow with the configured operation](/img/connectors/catalog/developer-tools/apideck.proxy/ballerinax_apideck_proxy_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.proxy_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.proxy_connector_sample)

## More code examples

The `Apideck Proxy` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/tree/main/examples/), covering the following use cases:

1. [Crm company onboarding](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/blob/main/examples/crm_company_onboarding/crm_company_onboarding.md) - Read the companies a downstream CRM holds and onboard a new one through the proxy.
2. [Crm company cleanup](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/blob/main/examples/crm_company_cleanup/crm_company_cleanup.md) - Check the methods a company endpoint supports, rename a company and optionally delete it.
