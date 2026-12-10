---
connector: true
connector_name: "interzoid.emailinfo"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that validates an email address and retrieves domain intelligence using the Interzoid Email Info connector. It connects to the Interzoid Email Address Validation Demographics API, requests information for a given email address, and logs the result.

**Operations used:**
- **Get Email Info** : Validates an email address and returns deliverability status and organizational enrichment data.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Email Info]
    B --> C[Interzoid Email Info Connector]
    C --> D((Interzoid API))
```

## Prerequisites

- An Interzoid API account and a license key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Interzoid Email Info integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Interzoid Email Info connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Interzoid Emailinfo connector palette open before selection](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_01_palette.png)

### Step 2: Select the Interzoid Email Info connector

1. Enter `interzoid.emailinfo` in the search field.
2. Select the **Interzoid Emailinfo** connector card.

## Configuring the Interzoid Email Info connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Interzoid API license key, bound to a configurable.

![Interzoid Emailinfo connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Interzoid Emailinfo connection visible after saving](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **interzoidLicenseKey** (`string`) : The Interzoid API license key used to authenticate the connection.
- **emailAddress** (`string`) : The email address to validate and look up.

## Configuring the Interzoid Email Info Get Email Info operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Email Info operation

1. Select **Add Step** in the automation flow.
2. Expand **emailinfoClient** to display its operations.

![Interzoid Emailinfo connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_04_operations.png)

3. Select **Get Email Info**. Bind **Email** to the `emailAddress` configurable and set the result.

- **Result** : Keep the pre-filled `emailinfoEmailinfo` variable, which stores the returned email information.

![Interzoid Emailinfo Get Email Info operation with all values entered before saving](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Email Info result

Add a log action with a message confirming the email info was retrieved, then return to the visual flow.

![Completed Interzoid Emailinfo flow with the configured operation](/img/connectors/catalog/marketing-social/interzoid.emailinfo/ballerinax_interzoid_emailinfo_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.emailinfo_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/interzoid.emailinfo_connector_sample)

## More code examples

The `Interzoid Emailinfo` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-interzoid.emailinfo/tree/main/examples/), covering the following use cases:

1. [signup_email_validation](https://github.com/ballerina-platform/module-ballerinax-interzoid.emailinfo/blob/main/ballerina/examples/signup_email_validation/signup_email_validation.md) - Validate a new sign-up email address and reject disposable ones.
2. [lead_company_enrichment](https://github.com/ballerina-platform/module-ballerinax-interzoid.emailinfo/blob/main/ballerina/examples/lead_company_enrichment/lead_company_enrichment.md) - Enrich a sales lead with the organization behind its email address.
