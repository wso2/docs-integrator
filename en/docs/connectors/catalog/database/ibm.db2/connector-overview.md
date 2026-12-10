---
connector: true
connector_name: "ibm.db2"
title: "IBM Db2"
description: "Overview of the Choreo Lab's ibm.db2 connector for Choreo Integrator."
---

# Overview

IBM Db2 is a relational database management system used for transactional and analytical workloads on Linux, UNIX, Windows, z/OS and IBM i. The Choreo Lab's ibm.db2 connector (v1.0.0) provides programmatic access to Db2 databases through SQL queries, parameterized statements, batch operations and stored procedure calls, enabling you to integrate Db2 data into your Choreo Integrator integrations.

## Key features

- Execute parameterized SQL queries with compile-time checks and SQL injection protection
- Single-row retrieval via `queryRow` for efficient lookups
- Batch execution for high-throughput bulk INSERT, UPDATE, and DELETE operations
- Stored procedure calls with IN, OUT, and INOUT parameters and multiple result sets
- Db2 data type support, including `DECFLOAT`, `XML`, `BLOB`, `CLOB`, `GRAPHIC`, and `TIMESTAMP` values with up to nanosecond precision
- Local transactions and XA (distributed) transactions across databases
- SSL/TLS encryption with trust store and key store configuration, host name verification, and TLS client certificate authentication
- Configurable login, socket, and query timeouts, default schema, and DRDA security mechanism

## Actions

Actions are operations you invoke on Db2 from your integration, including querying tables, inserting records, running batch operations, calling stored procedures, and more. The IBM Db2 connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | SQL queries, single-row retrieval, DML execution, batch operations, stored procedure calls |

See the **[Action Reference](actions.md)** for the full list of operations, parameters, and sample code for the client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Set up a Db2 database and add the IBM JDBC driver that the connector needs.

* **[Action Reference](actions.md)**: Full reference for the client: configuration, operations, parameters, return types, and sample code.

* **[Example](example.md)**: Build and configure an integration using the IBM Db2 connector, including connection setup and operation configuration.

## How to contribute

As an open source project, Choreo Lab welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [IBM Db2 Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ibm.db2)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
