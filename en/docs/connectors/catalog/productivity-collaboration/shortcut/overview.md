---
connector: true
connector_name: "shortcut"
title: "Shortcut"
description: "Overview of the ballerinax/shortcut connector for WSO2 Integrator."
---

# Shortcut

[Shortcut](https://shortcut.com/) is a project management platform for software teams that organizes work into stories, epics, iterations, and objectives. The Shortcut connector enables applications to programmatically manage projects, plan work, search across the workspace, and automate team workflows through the Shortcut REST API v3.

## Key Features

- Create, update, search, and delete stories, tasks, comments, and story links
- Plan work with epics, iterations, milestones, objectives, and categories
- Organize work using labels, groups, projects, and custom fields
- Read workspace members, workflows, and repositories
- Manage files, linked files, documents, and entity templates
- Search across stories and epics with flexible query filters

## Actions

The Shortcut connector exposes a single `Client` that provides full access to all Shortcut REST API resources.

| Client | Actions |
|--------|---------|
| `Client` | Stories, Epics, Iterations, Workflows, Categories, Labels, Groups, Projects, Members, Documents, Files, Milestones, Objectives, Entity Templates |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a Shortcut API token and configure authentication.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Step-by-step guide to listing categories in a Shortcut workspace with the Shortcut connector.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Shortcut Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-shortcut)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.