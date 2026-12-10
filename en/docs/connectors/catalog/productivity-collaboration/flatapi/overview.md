---
connector: true
connector_name: "flatapi"
title: "Flatapi"
description: "Overview of the ballerinax/flatapi connector for WSO2 Integrator."
---

# Flatapi

The Flatapi connector integrates with [Flat](https://flat.io), a collaborative music notation platform for creating, sharing, and teaching music. It enables Ballerina programs to manage music scores, collections, comments, and collaborators, as well as drive Flat's education features such as classes, groups, assignments, and student submissions. The connector also exposes optical music recognition (OMR) capabilities for converting scanned sheet music into editable digital scores.

## Key Features

- Create, import, update, delete, and export music scores in multiple formats (MusicXML, MIDI, MP3, WAV, and more)
- Manage score collaborators and inline comments, including resolving and unresolving threads
- Organize scores into collections and retrieve liked or user-owned scores
- Manage education classes, rosters, assignments, and student submissions with grade export
- Administer organization users, invitations, delegated access tokens, and sign-in links
- Create and manage education resource libraries and LTI 1.1/1.3 configurations
- Run optical music recognition (OMR) jobs to convert scanned sheet music to editable scores
- Track asynchronous export tasks for audio and other long-running operations

## Actions

The Flatapi connector exposes a single client that covers all areas of the Flat REST API v2.

| Client | Actions |
|--------|---------|
| `Client` | Scores, Collections, Comments, Collaborators, Tracks, Revisions, Classes, Assignments, Submissions, Groups, Education Resources, Organizations, OMR Jobs, Tasks, Users, Billing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Flat developer app and obtain an OAuth 2.0 access token for the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Flatapi** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Flatapi Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-flatapi)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.