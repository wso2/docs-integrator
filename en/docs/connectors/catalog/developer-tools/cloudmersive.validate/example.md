---
connector: true
connector_name: "cloudmersive.validate"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that validates the syntax of an email address using Cloudmersive Validate. The integration connects to Cloudmersive, checks whether the given email address is syntactically valid, and logs the result.

**Operations used:**
- **Validate Email Syntax** : Validates an email address for syntactic correctness only, without connecting to any mail server, and returns whether the domain uses a free or disposable email provider.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Validate Email Syntax]
    B --> C[Cloudmersive Validate Connector]
    C --> D[Cloudmersive]
```

## Prerequisites

- A [Cloudmersive](https://account.cloudmersive.com/) account with an API key

## Setting up the Cloudmersive Validate integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Cloudmersive Validate connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Cloudmersive Validate connector palette open before selection](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_01_palette.png)

### Step 2: Select the Cloudmersive Validate connector

1. Enter `Cloudmersive Validate` in the search field.
2. Select the **Cloudmersive Validate** connector card.

## Configuring the Cloudmersive Validate connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Keys Config** : API key credentials used to authenticate with the Cloudmersive API.
- **Service Url** : Base URL of the Cloudmersive REST API.

![Cloudmersive Validate connection form with all parameters bound before saving](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Cloudmersive Validate connection visible after saving](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_03_saved_connection.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apikey** (`string`) : Your Cloudmersive API key.
- **serviceUrl** (`string`) : Base URL of the Cloudmersive REST API.

## Configuring the Cloudmersive Validate Validate Email Syntax operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Validate Email Syntax operation

1. Select **Add Step** in the automation flow.
2. Expand **validateClient** to display its operations.

![Cloudmersive Validate connection expanded to display operations before selection](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_04_expanded_operations.png)

3. Select **Validate Email Syntax** and enter its required values.

- **Payload** : Email address to validate, e.g. `"support@cloudmersive.com"`. The input is a string so be sure to enclose it in double-quotes.

![Cloudmersive Validate Validate Email Syntax operation with all values entered before saving](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Validate Email Syntax result

Add a log action for the returned value, then return to the visual flow.

![Completed Cloudmersive Validate flow with the configured operation](/img/connectors/catalog/developer-tools/cloudmersive.validate/ballerinax_cloudmersive_validate_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.validate_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.validate_connector_sample)

## More code examples

The `Cloudmersive Validate` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.validate/tree/main/examples/), covering the following use cases:

- [signup_data_validation](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.validate/blob/main/examples/signup_data_validation/signup_data_validation.md) - Validate the email address, full name and phone number from a sign-up form.
- [request_threat_screening](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.validate/blob/main/examples/request_threat_screening/request_threat_screening.md) - Screen a web request by checking the client IP, referring URL and submitted text for threats.
