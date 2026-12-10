---
connector: true
connector_name: "cloudmersive.security"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that checks an IP address against known threat intelligence lists using the Cloudmersive Security connector. The flow calls the operation with a sample IP address and logs the threat assessment it returns.

**Operations used:**
- **Check IP Threat** : Checks an IP address against known threat intelligence lists, including botnets, web bots, and blocklists.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Check IP Threat]
    B --> C[Cloudmersive Security Connector]
    C --> D((Cloudmersive Security API))
```

## Prerequisites

- A Cloudmersive account and API key

## Setting up the Cloudmersive Security integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Cloudmersive Security connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Cloudmersive Security connector palette open before selection](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_01_palette.png)

### Step 2: Select the Cloudmersive Security connector

1. Enter `Cloudmersive` in the search field.
2. Select the **Cloudmersive Security** connector card.

## Configuring the Cloudmersive Security connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Api Key Config** : The API key used to authenticate requests to the Cloudmersive Security API.

![Cloudmersive Security connection form with all parameters bound before saving](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Cloudmersive Security connection visible after saving](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apiKey** (`string`) : Your Cloudmersive API key.

## Configuring the Cloudmersive Security Check IP Threat operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Check IP Threat operation

1. Select **Add Step** in the automation flow.
2. Expand **securityClient** to display its operations.

![Cloudmersive Security connection expanded to display operations before selection](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_04_operations_panel.png)

3. Select **Check IP Threat** and enter its required values.

- **Payload** : The IP address to check, for example `"8.8.8.8"`.

![Cloudmersive Security Check IP Threat operation with all values entered before saving](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Check IP Threat result

Add a log action for the returned value, then return to the visual flow.

![Completed Cloudmersive Security flow with the configured operation](/img/connectors/catalog/security-identity/cloudmersive.security/ballerinax_cloudmersive_security_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.security_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.security_connector_sample)

## More code examples

The `Cloudmersive Security` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.security/tree/main/examples/), covering the following use cases:

1. [Form input threat screening](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.security/blob/main/examples/form_input_threat_screening/form_input_threat_screening.md) - Screen a submitted form field for injection and scripting attacks before storing it.
2. [Network request vetting](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.security/blob/main/examples/network_request_vetting/network_request_vetting.md) - Vet a client IP address and a callback URL before accepting a webhook registration.
