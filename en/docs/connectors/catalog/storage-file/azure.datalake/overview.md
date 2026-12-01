---
connector: true
connector_name: "azure.datalake"
title: "Azure Datalake"
description: "Overview of the ballerinax/azure.datalake connector for WSO2 Integrator."
---

# Azure Datalake

The Azure Datalake connector integrates with [Azure Data Lake Storage Gen2](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction), Microsoft's scalable storage solution for big data analytics that adds a hierarchical namespace to Azure Blob Storage. It lets applications manage filesystems, files, and directories through the Data Lake Storage REST API (version 2019-10-31), supporting Hadoop, Spark, and other analytics workloads. Authentication is handled via Microsoft Entra ID with OAuth 2.0 refresh tokens.

## Key Features

- Create, list, configure, and delete filesystems within a storage account
- Create, rename, list, and delete files and directories in a hierarchical namespace
- Upload large files in chunks using append and flush operations
- Read whole files or specific byte ranges for efficient data retrieval
- Read and update path properties, POSIX permissions, and access control lists
- Acquire, renew, change, break, and release leases for exclusive write access to files
- Support for hierarchical namespace enabling POSIX-style directory structures
- Integration with Microsoft Entra ID for secure OAuth 2.0 delegated access

## Actions

The connector provides a single client for all Data Lake Storage operations, covering filesystem management and path-level operations.

| Client | Actions |
|--------|---------|
| `Client` | Filesystem management, path and file operations, properties and ACL management, file leasing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an Azure storage account with hierarchical namespace, grant data-plane access, register a Microsoft Entra ID application, and obtain OAuth 2.0 credentials.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Step-by-step guide to listing the filesystems in a storage account with the connector.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Azure Datalake Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-azure.datalake)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
