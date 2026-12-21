---
connector: true
connector_name: "netsuite.manufacturing"
title: "Setup Guide"
description: "How to set up and configure the Oracle NetSuite Manufacturing connector."
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Setup Guide

This guide walks you through enabling SuiteTalk REST web services in Oracle NetSuite and getting the credentials that the Oracle NetSuite Manufacturing connector needs.

## Prerequisites

- An Oracle NetSuite account. A sandbox account is recommended for development.
- A user with the **Administrator** role, or a role that can enable features and create roles and integration records.

The connector authenticates with OAuth 2.0 client credentials (recommended) or with token-based authentication (TBA). The steps below set up OAuth 2.0 client credentials. You need a NetSuite account and the Administrator role, or a role that can manage integrations, roles and users.

## Step 1: Enable the features

1. In NetSuite, go to **Setup** > **Company** > **Enable Features**.
2. On the **SuiteCloud** tab, under **SuiteTalk (Web Services)**, select **REST Web Services**. Under **Manage Authentication**, select **OAuth 2.0**.
3. Select **Save**.

    <ThemedImage
        alt="REST Web Services and OAuth 2.0 selected on the SuiteCloud tab of the Enable Features page"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/enable-features.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/enable-features.png'),
        }}
    />

## Step 2: Create a role for the integration

The role decides what the connector can read and change. Give it only the permissions that your integration needs.

1. Go to **Setup** > **Users/Roles** > **Manage Roles** > **New**, and enter a name.
2. On the **Permissions** tab, on the **Setup** subtab, add **REST Web Services** and **Log in using OAuth 2.0 Access Tokens**.

    <ThemedImage
        alt="Setup permissions of the role"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/role-permissions-setup.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/role-permissions-setup.png'),
        }}
    />

3. On the **Lists** and **Transactions** subtabs, add a permission for each record type that the integration works with, at the level it needs. Use the **View** level for an integration that only reads. Add **Perform Search** to list or filter records.

    <ThemedImage
        alt="Lists permissions of a role that only reads customers and employees"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/role-permissions-lists.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/role-permissions-lists.png'),
        }}
    />

4. To run SuiteQL queries, add **SuiteAnalytics Workbook** on the **Reports** subtab.
5. Select **Save**.
6. Assign the role to the user that the integration runs as: go to **Lists** > **Employees** > **Employees**, edit the user, add the role on the **Access** tab, and select **Save**. The certificate mapping in step 4 offers only the roles that are assigned to the user.

## Step 3: Create an integration record

1. Go to **Setup** > **Integration** > **Manage Integrations** > **New**.
2. Enter a name.
3. Under **OAuth 2.0**, clear **Authorization Code Grant**, select **Client Credentials (Machine to Machine) Grant**, and select the **REST Web Services** scope. Select the **RESTlets** scope as well if you call RESTlets.

    <ThemedImage
        alt="Integration record with the client credentials grant and the REST Web Services scope"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/integration-record.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/integration-record.png'),
        }}
    />

4. Select **Save**, and copy the **Client ID**. NetSuite shows it only once.

## Step 4: Create a certificate and map it to the integration

1. Create an RSA key pair and a certificate. For example:

    ```bash
    openssl req -x509 -newkey rsa:4096 -sha256 -nodes -days 365 -keyout private.pem -out public.pem
    ```

    See [OAuth 2.0 client credentials setup](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_162686838198.html) for the key sizes and validity periods NetSuite accepts.

2. Go to **Setup** > **Integration** > **Manage Authentication** > **OAuth 2.0 Client Credentials (M2M) Setup**, and select **Create New**.
3. Select the entity (user), the role from step 2 and the integration from step 3, and choose `public.pem` as the certificate.

    <ThemedImage
        alt="Create a New Client Credentials Mapping dialog"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/certificate-mapping-dialog.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/certificate-mapping-dialog.png'),
        }}
    />

4. Select **Save**, and copy the **Certificate ID** from the list.

    <ThemedImage
        alt="Certificate ID in the list of client credentials mappings"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/certificate-mapping-list.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/certificate-mapping-list.png'),
        }}
    />

Keep `private.pem` secret. The connector signs token requests with it.

## Alternative: token-based authentication (TBA)

Use TBA only for an integration that already depends on it. NetSuite does not accept new TBA integrations from the 2027.1 release, and ends TBA support for REST web services with the 2028.2 release. Follow steps 1 and 2 with these differences, and then create an access token in place of steps 3 and 4.

1. In step 1, select **Token-Based Authentication** under **Manage Authentication**.
2. In step 2, add **Log in using Access Tokens** on the **Setup** subtab of the role.

    <ThemedImage
        alt="Setup permissions of a role that logs in with TBA and with OAuth 2.0"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-role-permissions.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-role-permissions.png'),
        }}
    />

3. Go to **Setup** > **Integration** > **Manage Integrations** > **New**. Enter a name, select **Token-Based Authentication**, and clear **TBA: Authorization Flow** and **Authorization Code Grant**.

    <ThemedImage
        alt="Integration record with token-based authentication selected"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-integration-record.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-integration-record.png'),
        }}
    />

4. Select **Save**, and copy the **Consumer Key** and the **Consumer Secret**. NetSuite shows them only once.
5. Go to **Setup** > **Users/Roles** > **Access Tokens** > **New**. Select the integration as the application, the user, and the role, and enter a token name.

    <ThemedImage
        alt="New access token with the application, the role and the token name"
        sources={{
            light: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-access-token.png'),
            dark: useBaseUrl('/img/connectors/catalog/erp-business/netsuite.manufacturing/setup/tba-access-token.png'),
        }}
    />

6. Select **Save**, and copy the **Token ID** and the **Token Secret**. NetSuite shows them only once.

Configure the connector with these four values:

```ballerina
configurable string accountId = ?;
configurable string consumerKey = ?;
configurable string consumerSecret = ?;
configurable string tokenId = ?;
configurable string tokenSecret = ?;

manufacturing:Client manufacturingClient = check new ({
    accountId,
    auth: {
        consumerKey,
        consumerSecret,
        tokenId,
        tokenSecret
    }
});
```

## Enable the features of the records

NetSuite offers a record type only when its feature is enabled in the account. Go to **Setup** > **Company** > **Enable Features** and enable the features of the records that your integration uses, for example **Project Management** for projects, **Marketing Automation** for campaigns and **Bin Management** for bins.

NetSuite answers a request for a record type whose feature is off with an error.

## Find your account ID

Go to **Setup** > **Company** > **Company Information**. The account ID is a value such as `1234567`, or `1234567_SB1` for a sandbox.
