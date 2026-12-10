---
connector: true
connector_name: "soundcloud"
title: "Soundcloud"
description: "Overview of the ballerinax/soundcloud connector for WSO2 Integrator."
---

# Soundcloud

The Soundcloud connector enables Ballerina applications to interact with the SoundCloud Public API, an online audio platform where artists and listeners share, discover, and discuss music and other audio content. Using this connector, integrations can search and manage tracks, playlists, and users, read and post comments, and perform social actions such as liking, reposting, and following on behalf of an authenticated user. Authentication is handled through OAuth 2.0 using client credentials, authorization code, or a direct access token.

## Key Features

- Search tracks, playlists, and users by keyword, genre, and other filters
- Upload new tracks and manage track metadata and storefronts
- Create, update, and delete playlists and retrieve their tracks
- Read and post comments on tracks
- Like and unlike tracks and playlists on behalf of the authenticated user
- Repost and remove reposts of tracks and playlists
- Follow and unfollow users, and browse follower/following lists
- Access the authenticated user's feed, recently played tracks, and activity history

## Actions

The Soundcloud connector exposes a single client that covers all SoundCloud API resources, including tracks, playlists, users, comments, likes, reposts, and social connections.

| Client | Actions |
|--------|---------|
| `Client` | Track search, upload, retrieval, update, and deletion; playlist creation, search, retrieval, update, and deletion; user search and profile retrieval; comment listing and creation; track and playlist liking and unliking; track and playlist reposting; user following and unfollowing; authenticated user feed and activity access |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register a SoundCloud application and obtain the credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Soundcloud** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Soundcloud Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-soundcloud)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.