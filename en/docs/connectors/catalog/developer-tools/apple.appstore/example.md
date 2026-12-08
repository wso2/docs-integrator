---
connector: true
connector_name: "apple.appstore"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to App Store Connect and retrieves the list of apps available in your Apple Developer account. It demonstrates binding the connector's JWT-based authentication to configurable variables and logging the response from a connector operation.

**Operations used:**
- **listApps** : Retrieves a list of apps available in the authenticated user's App Store Connect account.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Apps]
    B --> C[Apple App Store Connector]
    C --> D[(App Store Connect)]
```

## Prerequisites

- An Apple Developer account with access to App Store Connect
- An App Store Connect API key and a signed JSON Web Token (JWT) for authentication

## Setting up the Apple App Store integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Apple App Store connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Apple App Store connector palette open before selection](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_01_palette.png)

### Step 2: Select the Apple App Store connector

1. Enter `Apple App Store` in the search field.
2. Select the **Apple App Store** connector card.

## Configuring the Apple App Store connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Service URL** : The base URL of the App Store Connect API, bound to the `serviceUrl` configurable variable.
- **Config** : The connection configuration record, bound to an expression that references the `appStoreConnectToken` configurable variable as the bearer JWT.

![Apple App Store connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Apple App Store connection visible after saving](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`configurable string`) : The base URL of the App Store Connect API.
- **appStoreConnectToken** (`configurable string`) : The signed JSON Web Token (JWT) used to authenticate with the App Store Connect API.

## Configuring the Apple App Store List Apps operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Apps operation

1. Select **Add Step** in the automation flow.
2. Expand **appstoreClient** to display its operations.

![Apple App Store connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_04_operations_panel.png)

3. Select **List Apps**. No required values need to be entered for this operation.

![Apple App Store List Apps operation with all values entered before saving](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the List Apps result

Add a log action for the returned value, then return to the visual flow.

![Completed Apple App Store flow with the configured operation](/img/connectors/catalog/developer-tools/apple.appstore/ballerinax_apple_appstore_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/apple.appstore_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/apple.appstore_connector_sample)

## More code examples

The `Apple App Store` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-apple.appstore/tree/main/examples/), covering the following use cases:

1. [Beta testing setup](https://github.com/ballerina-platform/module-ballerinax-apple.appstore/blob/main/examples/beta_testing_setup/beta_testing_setup.md) - Create a TestFlight beta group for an app and add a tester to it.
2. [App review insights](https://github.com/ballerina-platform/module-ballerinax-apple.appstore/blob/main/examples/app_review_insights/app_review_insights.md) - Summarise the latest customer reviews of an app.
