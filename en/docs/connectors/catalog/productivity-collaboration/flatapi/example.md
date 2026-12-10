---
connector: true
connector_name: "flatapi"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the authenticated user's Flat profile using the Flatapi connector. It connects to the Flat API with an access token, requests the current user's details, and logs the result.

**Operations used:**
- **Get Authenticated User** : Returns the profile of the authenticated Flat user.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Authenticated User]
    B --> C[Flatapi Connector]
    C --> D((Flat API))
```

## Prerequisites

- A Flat account and an access token. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Flatapi integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Flatapi connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Flatapi connector palette open before selection](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_01_palette.png)

### Step 2: Select the Flatapi connector

1. Enter `flatapi` in the search field.
2. Select the **Flatapi** connector card.

## Configuring the Flatapi connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Config** : The Flat access token, bound to a configurable.

![Flatapi connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Flatapi connection visible after saving](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **flatAccessToken** (`string`) : The Flat access token used to authenticate the connection.

## Configuring the Flatapi Get Authenticated User operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Authenticated User operation

1. Select **Add Step** in the automation flow.
2. Expand **flatapiClient** to display its operations.

![Flatapi connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_04_operations.png)

3. Select **Get Authenticated User**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Keep the pre-filled `userDetails` variable, which stores the returned user details.

![Flatapi Get Authenticated User operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the user profile was retrieved

![Completed Flatapi flow with the configured operation](/img/connectors/catalog/productivity-collaboration/flatapi/ballerinax_flatapi_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/flatapi_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/flatapi_connector_sample)

## More code examples

The `Flatapi` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-flatapi/tree/main/examples/), covering the following use cases:

1. [Class assignment overview](https://github.com/ballerina-platform/module-ballerinax-flatapi/tree/main/examples/class_assignment_overview) - List the active classes of a teacher together with their assignments, and optionally create a class.
2. [Score feedback review](https://github.com/ballerina-platform/module-ballerinax-flatapi/tree/main/examples/score_feedback_review) - Print the collaborators and comments on recently updated scores, and optionally post a comment.
