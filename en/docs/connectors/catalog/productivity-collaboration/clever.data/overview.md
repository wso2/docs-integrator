---
connector: true
connector_name: "clever.data"
title: "Clever Data"
description: "Overview of the ballerinax/clever.data connector for WSO2 Integrator."
---

# Clever Data

Clever Data is a platform that securely connects education applications with the roster data held by school districts. The Clever Data connector lets you read and manage education data through the Clever Data API (v3.1), covering districts, schools, terms, courses, sections, students, teachers, assignments, submissions, attendance records, and change events.

## Key Features

- Browse districts, schools, academic terms, courses, and sections
- Look up students, teachers, staff, and contacts alongside their linked sections and resources
- Retrieve attendance records for schools and sections
- Create, update, and delete assignments within sections
- Review and grade student submissions with support for pagination
- Retrieve data change events to track roster updates
- Authenticate with a bearer access token (OAuth 2.0)
- Paginate large result sets using cursor-based navigation

## Actions

The Clever Data connector exposes a single client that covers all roster, assignment, and event operations through the Clever Data API.

| Client | Actions |
|--------|---------|
| `Client` | Districts, Schools, Terms, Courses, Sections, Users, Resources, Assignments, Submissions, Attendance, Events |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an application on the Clever Dashboard and obtain a bearer access token for the API.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Clever Data** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Clever Data Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-clever.data)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.