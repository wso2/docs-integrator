---
connector: true
connector_name: "listennotes"
title: "Listen Notes"
description: "Overview of the ballerinax/listennotes connector for WSO2 Integrator."
---

# Listen Notes

The Listen Notes connector integrates with the [Listen Notes API](https://www.listennotes.com/api/docs/) to enable Ballerina applications to search and explore podcasts and episodes, browse the podcast directory, and manage playlists. It supports full-text and typeahead search, batch metadata retrieval, recommendations, audience demographics, and playlist lifecycle management. The connector targets version 2 of the Listen Notes API.

## Key Features

- Search podcasts, episodes, and curated lists with full-text, typeahead, and episode-title search, plus trending and related search terms
- Browse the podcast directory by genre, region, and language, and fetch curated lists of podcasts
- Retrieve detailed metadata for podcasts and episodes individually or in batches, including audience demographics
- Get podcast and episode recommendations based on a given podcast or episode
- Create, update, and delete playlists, and add or remove episodes and podcasts from them
- Submit new podcasts to the Listen Notes database and refresh podcast RSS feeds
- Fetch podcasts published by a specific domain and discover a random episode via the just-listen endpoint

## Actions

The Listen Notes connector exposes a single client that covers the full Listen Notes API surface, including search, browsing, metadata retrieval, recommendations, playlist management, and podcast submission.

| Client | Actions |
|--------|---------|
| `Client` | Search & Discovery, Podcast Browsing, Episode Retrieval, Recommendations, Playlist Management, Podcast Submission |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Listen Notes account and obtain an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Listen Notes** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Listen Notes Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-listennotes)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.