---
connector: true
connector_name: "cloudmersive.virusscan"
title: "Example"
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Example

## What you'll build

You'll build an integration that scans a website URL for malware, phishing, and forced downloads with the Cloudmersive Virus Scan connector, and logs the scan result. The integration runs as an automation, so it starts when you run it and doesn't need an incoming request.

**Operations used:**
- **Scan Website** : Scans a website URL for malicious content and returns the threat type and the HTTP response code.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Scan Website]
    B --> C[Cloudmersive Virus Scan Connector]
    C --> D((Cloudmersive Virus Scan API))
```

## Prerequisites

- A Cloudmersive account and an API key. See the [Cloudmersive Virus Scan setup guide](setup-guide.md).
- The URL of the website to scan, beginning with `http://` or `https://`.

## Setting up the Cloudmersive Virus Scan integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](product://integrator/develop-and-test/create-workspace) guide to set up your integration first, then return here to add the connector.

## Adding the Cloudmersive Virus Scan connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

<ThemedImage
    alt="Cloudmersive Virus Scan connector palette open before selection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_01_palette.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_01_palette.png'),
    }}
/>

### Step 2: Select the Cloudmersive Virus Scan connector

1. Enter `cloudmersive.virusscan` in the search field.
2. Select the **Cloudmersive Virus Scan** connector card.

## Configuring the Cloudmersive Virus Scan connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection fields to configurable variables so that no secret is stored in the flow.

- **Api Key Config** : The API key credentials. Create an API key configurable first, then select **Expression** and enter a record that passes that configurable as the `apikey` field.
- **Config** : The HTTP client settings. Keep the default value.
- **Service Url** : The Cloudmersive Virus Scan service URL. Bind it to a service URL configurable.
- **Connection Name** : The name of the connection. The operation steps use it to find the connection.

<ThemedImage
    alt="Cloudmersive Virus Scan connection form with all parameters bound before saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_02_connection_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_02_connection_form.png'),
    }}
/>

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

<ThemedImage
    alt="Cloudmersive Virus Scan connection visible after saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_03_connections_list.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_03_connections_list.png'),
    }}
/>

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree.
2. Enter a value for each configurable listed below before you run the integration.

- **apiKey** (`string`) : Your Cloudmersive API key.
- **serviceUrl** (`string`) : The Cloudmersive Virus Scan service URL. It defaults to the public endpoint.
- **websiteUrl** (`string`) : The URL of the website to scan.

## Configuring the Cloudmersive Virus Scan Scan Website operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** in the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Scan Website operation

1. Select the **+** below **Start** in the automation flow.
2. Expand **virusscanClient** to display its operations.

<ThemedImage
    alt="Cloudmersive Virus Scan connection expanded to display operations before selection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_04_operations_panel.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_04_operations_panel.png'),
    }}
/>

3. Select **Scan Website** and enter its required values.

- **Payload** : The website to scan. Select **Expression** and enter a record that passes the website URL configurable as the `url` field.
- **Result** : The name of the variable that holds the scan result. Keep the default name.

<ThemedImage
    alt="Cloudmersive Virus Scan Scan Website operation with all values entered before saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_05_operation_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_05_operation_form.png'),
    }}
/>

4. Select **Save**.

### Step 8: Log the Scan Website result

Add a log action for the returned value, then return to the visual flow.

1. Select the **+** below **Scan Website** in the flow.
2. Select **Logging**, then **Log Info**.
3. Select **Expression** for **Msg**, then enter `websiteScanResult.toString()`.
4. Select **Save**.

<ThemedImage
    alt="Completed Cloudmersive Virus Scan flow with the Scan Website operation and the log step"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_06_completed_flow.png'),
        dark: useBaseUrl('/img/connectors/catalog/security-identity/cloudmersive.virusscan/ballerinax_cloudmersive_virusscan_screenshot_06_completed_flow.png'),
    }}
/>

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.virusscan_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/cloudmersive.virusscan_connector_sample)

## More code examples

The Cloudmersive Virus Scan connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.virusscan/tree/main/examples/), covering the following use cases:

1. [Upload threat screening](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.virusscan/tree/main/examples/upload_threat_screening) - Scans an uploaded file with the basic and advanced scans, reports threats, and checks the linked website.
2. [Cloud blob batch scan](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.virusscan/tree/main/examples/cloud_blob_batch_scan) - Starts an advanced Azure Blob scan as a batch job and polls its status until it completes.
