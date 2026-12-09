---
connector: true
connector_name: "spotify"
title: "Example"
---

# Example

## What you'll build

This example builds an automation that connects to Spotify and retrieves the current user's profile, then logs the result.

**Operations used:**
- **Get Current User Profile** : Retrieves detailed profile information about the current user, including their Spotify subscription level.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Current User Profile]
    B --> C[Spotify Connector]
    C --> D[(Spotify)]
```

## Prerequisites

- A Spotify account with an app registered in the Spotify Developer Dashboard and a valid OAuth 2.0 access token, as described in the [Setup Guide](../../../../en/docs/connectors/catalog/productivity-collaboration/spotify/setup-guide.md).

## Setting up the Spotify integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Spotify connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Spotify connector palette open before selection](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_01_palette.png)

### Step 2: Select the Spotify connector

1. Enter `spotify` in the search field.
2. Select the **Spotify** connector card.

## Configuring the Spotify connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection's auth token and service URL to configurable variables.

- **Config** : The configurations to be used when initializing the connector, bound to the expression `{auth: {token: spotifyToken}}` where `spotifyToken` is a configurable variable.
- **Service Url** : The base URL of the Spotify Web API, bound to a configurable variable with the connector's own default value.

![Spotify connection form with all parameters bound before saving](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Spotify connection visible after saving](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **spotifyToken** (`string`) : Your Spotify OAuth 2.0 access token.
- **spotifyServiceUrl** (`string`) : The base URL of the Spotify Web API. Defaults to `https://api.spotify.com/v1`.

## Configuring the Spotify Get Current User Profile operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Current User Profile operation

1. Select **Add Step** in the automation flow.
2. Expand **spotifyClient** to display its operations.

![Spotify connection expanded to display operations before selection](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_04_operations_panel.png)

3. Select **Get Current User Profile**. This operation has no required parameters, so the default result variable can be used as is.

![Spotify Get Current User Profile operation with all values entered before saving](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Current User Profile result

Add a log action for the returned value, then return to the visual flow.

![Completed Spotify flow with the configured operation](/img/connectors/catalog/productivity-collaboration/spotify/ballerinax_spotify_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/spotify_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/spotify_connector_sample)

## More code examples

The `Spotify` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-spotify/tree/main/examples/), covering the following use cases:

- [Listening taste profile](https://github.com/ballerina-platform/module-ballerinax-spotify/blob/main/examples/listening_taste_profile/listening_taste_profile.md) - Summarise the signed-in user's top artists, top tracks, and favourite genres.
- [Top tracks playlist builder](https://github.com/ballerina-platform/module-ballerinax-spotify/blob/main/examples/top_tracks_playlist_builder/top_tracks_playlist_builder.md) - Turn the user's top tracks into a new playlist.
