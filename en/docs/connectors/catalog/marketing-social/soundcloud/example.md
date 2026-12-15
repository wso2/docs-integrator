---
connector: true
connector_name: "soundcloud"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that retrieves the authenticated user's SoundCloud profile using the Soundcloud connector. It connects to the SoundCloud API with an access token, requests the current user's profile, and logs the result.

**Operations used:**
- **Get Me** : Returns the profile of the authenticated SoundCloud user.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Me]
    B --> C[Soundcloud Connector]
    C --> D((SoundCloud API))
```

## Prerequisites

- A SoundCloud account and an access token. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Soundcloud integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Soundcloud connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Soundcloud connector palette open before selection](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_01_palette.png)

### Step 2: Select the Soundcloud connector

1. Enter `soundcloud` in the search field.
2. Select the **Soundcloud** connector card.

## Configuring the Soundcloud connection

### Step 3: Bind the connection parameters to configurable variables

Bind the required connection field to a configurable variable.

- **Config** : The SoundCloud access token, bound to a configurable, under the `BearerTokenConfig` auth variant.

![Soundcloud connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Soundcloud connection visible after saving](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_03_connections.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **soundcloudAccessToken** (`string`) : The SoundCloud access token used to authenticate the connection.

## Configuring the Soundcloud Get Me operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Me operation

1. Select **Add Step** in the automation flow.
2. Expand **soundcloudClient** to display its operations.

![Soundcloud connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_04_operations.png)

3. Select **Get Me**. It has no required values, so leave the optional fields empty and set the result.

- **Result** : Keep the pre-filled `me` variable, which stores the returned user profile.

![Soundcloud Get Me operation with all values entered before saving](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Add a log action with a message confirming the profile was retrieved

![Completed Soundcloud flow with the configured operation](/img/connectors/catalog/marketing-social/soundcloud/ballerinax_soundcloud_screenshot_06_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/soundcloud_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/soundcloud_connector_sample)

## More code examples

The `Soundcloud` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-soundcloud/tree/main/examples/), covering the following use cases:

1. [Genre playlist builder](https://github.com/ballerina-platform/module-ballerinax-soundcloud/tree/main/examples/genre_playlist_builder) - Search tracks of a genre, collect them into a new playlist and read the playlist back.
2. [Track engagement workflow](https://github.com/ballerina-platform/module-ballerinax-soundcloud/tree/main/examples/track_engagement_workflow) - Review a track's likes and comments, then like and comment on it.
