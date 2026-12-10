---
connector: true
connector_name: "listennotes"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that searches podcasts and episodes using the Listen Notes connector. It connects to the Listen Notes API, runs a search query, and logs the matching results.

**Operations used:**
- **Search** : Searches podcasts, episodes, and curated lists matching a query.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Search]
    B --> C[Listen Notes Connector]
    C --> D((Listen Notes API))
```

## Prerequisites

- A Listen Notes account and an API key. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Listen Notes integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Listen Notes connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Listennotes connector palette open before selection](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_01_palette.png)

### Step 2: Select the Listen Notes connector

1. Enter `listennotes` in the search field.
2. Select the **Listennotes** connector card.

## Configuring the Listen Notes connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Api Key Config** : The Listen Notes API key, bound to a configurable.

![Listennotes connection form with all parameters bound before saving](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Listennotes connection visible after saving](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **listenNotesApiKey** (`string`) : The Listen Notes API key used to authenticate the connection.
- **searchQuery** (`string`) : The search term to look up podcasts and episodes for.

## Configuring the Listen Notes Search operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Search operation

1. Select **Add Step** in the automation flow.
2. Expand **listennotesClient** to display its operations.

![Listennotes connection expanded to display operations before selection](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_04_operations.png)

3. Select **Search**. Bind **Q** to the `searchQuery` configurable and set the result.

- **Result** : Keep the pre-filled `searchResponse` variable, which stores the returned search response.

![Listennotes Search operation with all values entered before saving](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Search result

Add a log action with a message confirming the search results were retrieved, then return to the visual flow.

![Completed Listennotes flow with the configured operation](/img/connectors/catalog/communication/listennotes/ballerinax_listennotes_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/listennotes_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/listennotes_connector_sample)

## More code examples

The Listen Notes connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-listennotes/tree/main/examples/), covering the following use cases:

1. [Genre podcast report](https://github.com/ballerina-platform/module-ballerinax-listennotes/tree/main/examples/genre_podcast_report) - Finds the best podcasts in a genre and lists the most recent episodes of each.
2. [Podcast playlist builder](https://github.com/ballerina-platform/module-ballerinax-listennotes/tree/main/examples/podcast_playlist_builder) - Searches for episodes on a topic, collects them in a new playlist and reads the playlist back.
