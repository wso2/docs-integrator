---
connector: true
connector_name: "ibm.db2"
title: "Example"
description: "Build an automation that inserts a record into an IBM Db2 database using the ballerinax/ibm.db2 connector."
keywords: ["ibm.db2", "db2", "ibm", "database", "sql", "example"]
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Example

## What you'll build

Build an IBM Db2 integration using the IBM Db2 connector in Choreo Integrator's low-code canvas. The integration establishes a Db2 connection with configurable variables and executes a SQL INSERT statement to add a record to a database table.

**Operations used:**
- **Execute**: Runs a SQL INSERT statement against the Db2 database and returns an execution result.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Execute Operation]
    B --> C[IBM Db2 Connector]
    C --> D[(IBM Db2 Database)]
```

## Prerequisites

- An IBM Db2 database accessible from the integration runtime. See the [Setup Guide](setup-guide.md).
- A table to insert into. This example uses an `EMPLOYEES` table:

    ```sql
    CREATE TABLE EMPLOYEES (
        ID INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
        FIRST_NAME VARCHAR(50),
        LAST_NAME VARCHAR(50),
        SALARY DECIMAL(10,2)
    );
    ```

## Setting up the IBM Db2 integration

> **New to Choreo Integrator?** Follow the [Create a New Integration](product://integrator/develop-and-test/create-workspace) guide to set up your integration first, then return here to add the connector.

### Add the IBM JDBC driver

The connector does not ship the IBM JDBC driver, so add it to the integration before you add the connection. Open the `Ballerina.toml` file of the integration and add:

```toml
[[platform.java21.dependency]]
groupId = "com.ibm.db2"
artifactId = "jcc"
version = "12.1.5.0"
```

See [Add the IBM JDBC driver](setup-guide.md#add-the-ibm-jdbc-driver) in the Setup Guide for details.

## Adding the IBM Db2 connector

### Step 1: Open the add connection palette

On the integration's **Overview** page, select **+ Add Artifact** (on a new, empty integration, select **Add Artifact manually**), then select **Connection** under **Other Artifacts**. The **Add Connection** palette opens and shows the available connectors.

<ThemedImage
    alt="Add Connection palette open with the search field before any selection"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_01_palette.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_01_palette.png'),
    }}
/>

### Step 2: Search for and select the IBM Db2 connector

1. In the search box, type `ibm.db2` and press **Enter**.
2. Select the **Db2** card (`ballerinax / ibm.db2`) from the results.

## Configuring the IBM Db2 connection

### Step 3: Bind connection parameters to configurable variables

In the **Configure Db2** dialog, switch each of the following fields to **Expression** and bind it to a configurable variable so values can be supplied at runtime:

- **Host** : The Db2 server hostname, bound to a string configurable
- **User** : The database username, bound to a string configurable
- **Password** : The database password, bound to a string configurable
- **Database** : The name of the database to connect to, bound to a string configurable
- **Port** : The Db2 server port, bound to an int configurable

Leave **Options** and **Connection Pool** empty to use the defaults.

:::note
The dialog says the connection has no required parameters, but **Database** must be set. A Db2 connection is always to a named database.
:::

<ThemedImage
    alt="Configure Db2 form with Host, User, and Password bound to configurable variables"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_02_connection_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_02_connection_form.png'),
    }}
/>

### Step 4: Save the connection

1. Scroll to the bottom of the dialog and verify the **Connection Name** is set to `db2Client`.
2. Click **Save Connection**: the dialog closes and the `db2Client` connection node appears on the canvas and under **Connections** in the project tree.

<ThemedImage
    alt="Integration design view showing the db2Client connection after saving"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_03_connections_list.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_03_connections_list.png'),
    }}
/>

### Step 5: Set actual values for your configurables

1. In the left panel, click **Configurations** (at the bottom of the project tree).
2. Set a value for each configurable listed below:

- **db2Host** : string : hostname or IP address of your Db2 server
- **db2Port** : int : port on which Db2 listens (commonly 50000)
- **db2Database** : string : name of the Db2 database (for example, `MYDB`)
- **db2User** : string : database username
- **db2Password** : string : database password

## Configuring the IBM Db2 Execute operation

### Step 6: Add an automation entry point and expand the connection node

1. On the **Overview** page, select **+ Add Artifact**, then select **Automation** and click **Create**: an Automation flow is added with **Start** and **Error Handler** nodes.
2. Click the **+** button below **Start** to open the node panel.
3. Expand **db2Client** in the **Connections** list to see all available operations.

<ThemedImage
    alt="db2Client connection expanded in the node panel showing Query, Query Row, Execute, Batch Execute, Call, and Close"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_04_operations_panel.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_04_operations_panel.png'),
    }}
/>

### Step 7: Select and configure the Execute operation

Under **db2Client**, click **Execute** to open the operation form, then fill in the fields:

- **SQL Query** : The SQL statement to run against the database. This example inserts a row into the `EMPLOYEES` table:

    ```sql
    INSERT INTO EMPLOYEES (FIRST_NAME, LAST_NAME, SALARY) VALUES ('Peter', 'Parker', 65000)
    ```

- **Result** : The variable that stores the execution result (for example, `sqlExecutionresult`)
- **Result Type** : The type of the result variable, `sql:ExecutionResult`

Click **Save**.

<ThemedImage
    alt="Execute operation form filled with the SQL INSERT statement and the result variable"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_05_operation_form.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_05_operation_form.png'),
    }}
/>

### Step 8: Log the result

1. Click the **+** button below the **db2 : execute** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `sqlExecutionresult.toString()`, and click **Save**.

<ThemedImage
    alt="Completed Automation flow: Start, db2 execute, log printInfo, Error Handler"
    sources={{
        light: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_06_completed_flow.png'),
        dark: useBaseUrl('/img/connectors/catalog/database/ibm.db2/ibm_db2_screenshot_06_completed_flow.png'),
    }}
/>

When the integration runs, it inserts the row and logs the execution result:

```
message="{\"affectedRowCount\":1,\"lastInsertId\":1}"
```

## Try it yourself

Try this sample in Choreo Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/ibm.db2_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/ibm.db2_connector_sample)
