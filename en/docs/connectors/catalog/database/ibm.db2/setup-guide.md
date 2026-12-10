---
connector: true
connector_name: "ibm.db2"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ibm.db2 connector."
---

# Setup Guide

This guide walks you through setting up an IBM Db2 database and adding the IBM JDBC driver to your integration so that the IBM Db2 connector can connect.

## Prerequisites

- A running IBM Db2 server. If you do not have one, you can run [Db2 Community Edition](https://www.ibm.com/products/db2) for free with Docker, or use a managed service such as [IBM Db2 on Cloud](https://www.ibm.com/products/db2-database/on-cloud).

To start Db2 Community Edition with Docker on a Linux x86-64 host:

```bash
docker run -d --name db2 --privileged -p 50000:50000 \
    -e LICENSE=accept \
    -e DB2INST1_PASSWORD=MyStrongPassword123 \
    -e DBNAME=MYDB \
    icr.io/db2_community/db2
```

The first start creates the instance and the database, which takes a few minutes. The server is ready when `docker logs db2` shows `Setup has completed`.

:::note
The Db2 Community Edition image is published for Linux on x86-64 only. It does not run on ARM hosts such as Apple silicon Macs.
:::

## Create a database and user

Skip this section if you started Db2 with the Docker command above. It already created the `MYDB` database and the `db2inst1` user.

1. Log in to the Db2 server as the instance owner (for example, `db2inst1`) and create a database:

    ```bash
    db2 create database MYDB
    ```

2. Db2 authenticates operating system users. Create an operating system user for your integration on the Db2 server (for example, `myuser`), then grant it access to the database:

    ```sql
    CONNECT TO MYDB;
    GRANT CONNECT ON DATABASE TO USER myuser;
    GRANT CREATETAB ON DATABASE TO USER myuser;
    ```

:::tip
For production environments, grant only the privileges the integration needs, such as `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on specific tables.
:::

## Note your connection details

Record the following information. You will need it to configure the IBM Db2 client:

- **Hostname**: The address of your Db2 server (for example, `localhost` or a cloud endpoint).
- **Port**: The Db2 port (default `50000`; Db2 on Cloud uses a TLS port shown on its service credentials page).
- **Username**: The database user (for example, `db2inst1`).
- **Password**: The database user's password.
- **Database name**: The target database (for example, `MYDB`). For Db2 for z/OS, use the location name.

:::note
The database name is required. Unlike some other SQL connectors, a Db2 connection is always to a named database.
:::

## Add the IBM JDBC driver

The connector uses the IBM Data Server Driver for JDBC and SQLJ. The IBM license does not allow the driver to be shipped inside the connector, so you add it to your integration yourself.

1. Open the `Ballerina.toml` file in the root of your integration project.
2. Add the driver as a platform dependency:

    ```toml
    [[platform.java21.dependency]]
    groupId = "com.ibm.db2"
    artifactId = "jcc"
    version = "12.1.5.0"
    ```

The driver is downloaded from Maven Central the next time the integration is built. Version `12.1.5.0` is the version the connector is tested with.

:::warning
Without this dependency, the integration builds but fails when it starts, because the driver class cannot be found.
:::

:::note
When the integration is built, a warning that `jcc` conflicts with `lz4-java` can appear if the integration also uses HTTP. The driver bundles its own copy of the LZ4 library. The warning does not affect the integration.
:::

## Configure SSL/TLS (optional)

To encrypt connections between your Choreo Integrator runtime and Db2:

1. Enable TLS on the Db2 server and note the TLS port. See the TLS configuration topics in the [IBM Db2 documentation](https://www.ibm.com/docs/en/db2/12.1.x).
2. Export the certificate of the certificate authority that signed the server certificate, and import it into a trust store:

    ```bash
    keytool -importcert -alias db2-ca -file db2-ca.crt \
        -keystore truststore.p12 -storetype PKCS12 -storepass changeit
    ```

3. Set the trust store in the connector's `secureSocket` option and use the TLS port. See [SecureSocket](actions.md#securesocket) in the Action Reference.

Db2 on Cloud uses certificates signed by a public certificate authority, so an empty `secureSocket` record is enough to turn TLS on.

:::tip
The driver verifies that the host name matches the server certificate. For a test server whose certificate does not name the host, set `verifyHostName: false` in the `secureSocket` option. Do not use this in production.
:::

## Next steps

- [Action Reference](actions.md): operations, parameters, return types, and sample code.
- [Example](example.md): build an integration that uses the connector.
