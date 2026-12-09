---
connector: true
connector_name: "spotify"
title: "Spotify"
description: "Overview of the ballerinax/spotify connector for WSO2 Integrator."
---

# Spotify

The Spotify connector integrates with the Spotify Web API to let you search the Spotify catalog, manage a user's library and playlists, follow artists and users, and control playback on a user's devices. It gives your integrations access to millions of tracks, albums, podcasts, audiobooks, and personalized recommendations. Authentication is handled via OAuth 2.0 using a refresh token obtained through the Spotify authorization flow.

## Key Features

- Browse the Spotify catalog: albums, artists, tracks, shows, episodes, audiobooks, and chapters
- Search for any catalog item and fetch new releases, categories, and recommendations
- Create and update playlists, and add, reorder, or remove their items
- Manage a user's saved tracks, albums, shows, episodes, and audiobooks
- Manage the artists and users a user follows
- Read the user's listening history and top artists and tracks
- Inspect playback state and control playback on a user's devices
- Manage the playback queue and transfer playback between devices

## Actions

The Spotify connector exposes a single client that covers the full Spotify Web API surface area.

| Client | Actions |
|--------|---------|
| `Client` | Catalog browsing, search, playlist management, library management, following, playback control, user profile and history |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register a Spotify app and obtain the OAuth credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Spotify** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Spotify Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-spotify)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.