---
connector: true
connector_name: "apideck.proxy"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that forwards a GET request to a downstream SaaS service through Apideck Unify, using the consumer and service that Apideck Vault holds for that connection, and logs the status code of the response. The integration runs as an automation, so it starts when you run it and does not need an incoming request.

**Operations used:**
- **Proxy Get** : Forwards a GET request to the downstream service URL in the `x-apideck-downstream-url` header and returns the downstream response.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Proxy Get]
    B --> C[Apideck Proxy Connector]
    C --> D[Apideck Unify API]
```

## Prerequisites

- An Apideck account with a Unify application, an API key, an application ID, a consumer ID, and a service ID for a downstream service connected in Vault. See the [Apideck Proxy setup guide](../setup-guide.md).

## Setting up the Apideck Proxy integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Apideck Proxy connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Apideck Proxy connector palette open before selection](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_01_palette.png)

### Step 2: Select the Apideck Proxy connector

1. Enter `apideck.proxy` in the search field.
2. Select the **Apideck Proxy** connector card.

## Configuring the Apideck Proxy connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection fields to configurable variables so that no secret is stored in the flow.

- **Api Key Config** : The API keys for authorization. Set **Expression** to `{authorization: apiKey, xApideckAppId: appId}`, where `apiKey` is the Apideck API key and `appId` is the Unify application ID.
- **Config** : The connector configuration. Leave it at its default, `{}`.
- **Service Url** : The Apideck Unify service URL. Set it to the `serviceUrl` configurable.
- **Connection Name** : The name of the connection, `apideck`.

![Apideck Proxy connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![Apideck Proxy connection visible after saving](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The Apideck Unify service URL for your environment.
- **apiKey** (`string`) : Your secret Apideck API key.
- **appId** (`string`) : The ID of your Unify application.
- **consumerId** (`string`) : The ID of the consumer whose downstream service you want to call.
- **serviceId** (`string`) : The ID of the service connection for that consumer. Only needed when the consumer has more than one integration active.
- **downstreamUrl** (`string`) : The full URL of the downstream endpoint to call, for example a list endpoint of the SaaS service.

## Configuring the Apideck Proxy Get operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Proxy Get operation

1. Select **Add Step** in the automation flow.
2. Expand **apideck** to display its operations.

![Apideck Proxy connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_04_operations_panel.png)

3. Select **Proxy Get** and enter its values.

- **Headers** : The request headers, set through **Expression** to `{"x-apideck-consumer-id": consumerId, "x-apideck-service-id": serviceId, "x-apideck-downstream-url": downstreamUrl}`. These headers route the request to the consumer's downstream service.
- **Result** : The name of the variable that holds the response, `response`.

![Apideck Proxy Get operation with all values entered before saving](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the response status

Add a log step after the operation so that the status code is visible when the integration runs.

1. Select the **+** after **Proxy Get** in the flow.
2. Select **Logging**, then **Log Info**.
3. Set **Msg** to the expression `"Status: " + response.statusCode.toString()`.
4. Select **Save**.

![Completed Apideck Proxy flow with the Proxy Get operation and the log step](/img/connectors/catalog/developer-tools/apideck.proxy/apideck_proxy_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.proxy_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.proxy_connector_sample)

## More code examples

The `Apideck Proxy` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/tree/main/examples/), covering the following use cases:

1. [Crm company onboarding](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/blob/main/examples/crm_company_onboarding/crm_company_onboarding.md) - Read the companies a downstream CRM holds and onboard a new one through the proxy.
2. [Crm company cleanup](https://github.com/ballerina-platform/module-ballerinax-apideck.proxy/blob/main/examples/crm_company_cleanup/crm_company_cleanup.md) - Check the methods a company endpoint supports, rename a company and optionally delete it.
