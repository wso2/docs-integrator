---
connector: true
connector_name: "themoviedb"
title: "The Movie DB"
description: "Overview of the ballerinax/themoviedb connector for WSO2 Integrator."
---

# The Movie DB

The Movie Database (TMDB) connector gives your integrations programmatic access to the TMDB community catalogue of movies, TV series, people, and images. Using version 3 of the TMDB API, you can search and browse the full catalogue, retrieve detailed metadata, and manage account-level features such as favorites, watchlists, ratings, and custom lists.

## Key Features

- Search and discover movies, TV series, people, collections, companies, and keywords
- Retrieve detailed metadata including credits, images, videos, reviews, and translations for movies, TV series, seasons, and episodes
- Find streaming, rental, and purchase providers for a title by region
- Manage account favorites, watchlists, ratings, and custom lists
- Create and manage guest sessions and user sessions via request token flow
- Track trending movies, TV series, and people over daily or weekly windows
- Access official genre lists, content certifications, and configuration data

## Actions

The connector exposes a single client that covers the full TMDB API surface.

| Client | Actions |
|--------|---------|
| `Client` | Authentication, Account management, Movies, TV series, Seasons & episodes, People, Collections, Companies, Networks, Keywords, Custom lists, Reviews, Search, Trending, Watch providers, Configuration |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a TMDB account and obtain an API Read Access Token.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **The Movie DB** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [The Movie DB Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-themoviedb)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.