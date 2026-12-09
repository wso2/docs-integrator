---
connector: true
connector_name: "themoviedb"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to The Movie Database and retrieves the current TMDB API configuration, then logs the result.

**Operations used:**
- **Get Configuration** : Retrieves the API configuration details, including image base URLs and supported sizes.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Configuration]
    B --> C[The Movie DB Connector]
    C --> D[(TMDB)]
```

## Prerequisites

- A TMDB account with an API Read Access Token, as described in the [Setup Guide](../../../../en/docs/connectors/catalog/marketing-social/themoviedb/setup-guide.md).

## Setting up the TMDB integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the TMDB connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![The Movie DB connector palette open before selection](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_01_palette.png)

### Step 2: Select the TMDB connector

1. Enter `themoviedb` in the search field.
2. Select the **The Movie DB** connector card.

## Configuring the TMDB connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection's auth token and service URL to configurable variables.

- **Config** : The configurations to be used when initializing the connector, bound to the expression `{auth: {token: themoviedbToken}}` where `themoviedbToken` is a configurable variable.
- **Service Url** : The base URL of the TMDB API, bound to a configurable variable with the connector's own default value.

![The Movie DB connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![The Movie DB connection visible after saving](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **themoviedbToken** (`string`) : Your TMDB API Read Access Token.
- **themoviedbServiceUrl** (`string`) : The base URL of the TMDB API. Defaults to `https://api.themoviedb.org/3`.

## Configuring the Get Configuration operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Configuration operation

1. Select **Add Step** in the automation flow.
2. Expand **themoviedbClient** to display its operations.

![The Movie DB connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_04_operations_panel.png)

3. Select **Get Configuration**. This operation has no required parameters, so the default result variable can be used as is.

![The Movie DB Get Configuration operation with all values entered before saving](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Configuration result

Add a log action for the returned value, then return to the visual flow.

![Completed The Movie DB flow with the configured operation](/img/connectors/catalog/marketing-social/themoviedb/ballerinax_themoviedb_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/themoviedb_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/themoviedb_connector_sample)

## More code examples

The `The Movie Database` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-themoviedb/tree/main/examples/), covering the following use cases:

1. [Movie search and details](https://github.com/ballerina-platform/module-ballerinax-themoviedb/blob/main/examples/movie_search_details/movie_search_details.md) - Search for a movie by title, then fetch its details, cast and streaming providers.
2. [TV series episode guide](https://github.com/ballerina-platform/module-ballerinax-themoviedb/blob/main/examples/tv_series_episode_guide/tv_series_episode_guide.md) - Search for a TV series and list the episodes of a season.
