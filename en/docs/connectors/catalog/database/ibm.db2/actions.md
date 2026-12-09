---
connector: true
connector_name: "ibm.db2"
toc_max_heading_level: 4
---

# Actions

The `ballerinax/ibm.db2` package provides the client. It needs the IBM JDBC driver, which you add to your integration as described in the [Setup Guide](setup-guide.md#add-the-ibm-jdbc-driver).

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Connects to an IBM Db2 database and executes SQL queries, DML statements, batch operations, and stored procedures. |

---

## Client

Connects to an IBM Db2 database and executes SQL queries, DML statements, batch operations, and stored procedures.

### Configuration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | <code>string</code> | `"localhost"` | Hostname of the Db2 server. |
| `user` | <code>string?</code> | `()` | Database username. There is no default, because Db2 has no user that exists on every platform. |
| `password` | <code>string?</code> | `()` | Database password. |
| `database` | <code>string?</code> | `()` | Name of the database to connect to (the location name for Db2 for z/OS). Required: the client is not created when it is missing or blank. |
| `port` | <code>int</code> | `50000` | Port number of the Db2 server. |
| `options` | <code>Options?</code> | `()` | Db2-specific connection options (SSL, schema, timeouts, XA). |
| `connectionPool` | <code>sql:ConnectionPool?</code> | `()` | Connection pool configuration. If not provided, the global shared pool is used. |

#### Options

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `secureSocket` | <code>SecureSocket</code> | Not set | SSL/TLS configuration. When it is given, the connection uses TLS. |
| `currentSchema` | <code>string</code> | Not set | Default schema used to resolve unqualified table and procedure names. |
| `securityMechanism` | <code>SecurityMechanism</code> | Not set | DRDA security mechanism used to authenticate the user: `CLEAR_TEXT_PASSWORD`, `ENCRYPTED_PASSWORD`, `ENCRYPTED_USER_AND_PASSWORD`, `ENCRYPTED_USER_PASSWORD_AND_DATA`, `KERBEROS`, or `TLS_CLIENT_CERTIFICATE`. |
| `loginTimeout` | <code>decimal</code> | Not set | Maximum time in seconds to establish and authenticate a connection. |
| `socketTimeout` | <code>decimal</code> | Not set | Maximum time in seconds to wait for a reply from the server on an established connection. |
| `queryTimeout` | <code>decimal</code> | Not set | Maximum time in seconds a statement may run before it is cancelled. |
| `clientProgramName` | <code>string</code> | Not set | Application name reported to the server, shown in Db2 monitoring. |
| `useXADatasource` | <code>boolean</code> | `false` | Use an XA data source, for distributed transactions. |
| `properties` | <code>map&lt;string&#124;int&#124;boolean&gt;</code> | Not set | Additional IBM JDBC driver properties, passed to the driver as they are. |

The driver takes timeouts in whole seconds, so a fraction is rounded up: `0.2` becomes `1`.

#### SecureSocket

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `cert` | <code>crypto:TrustStore</code> | Not set | Trust store holding the certificate of the certificate authority that signed the server certificate. |
| `certFile` | <code>string</code> | Not set | Path to a PEM or ARM file with the server or CA certificate. Use it instead of `cert`. |
| `key` | <code>crypto:KeyStore</code> | Not set | Key store holding the client certificate and private key, for TLS client certificate authentication. |
| `tlsVersion` | <code>string</code> | Not set | TLS protocol version (for example, `"TLSv1.3"`). |
| `verifyHostName` | <code>boolean</code> | `true` | Verify that the host name matches a name in the server certificate. |

The type of a trust store or key store (PKCS12, JKS, or JCEKS) is detected from the file content.

### Initializing the client

```ballerina
import ballerinax/ibm.db2;

configurable string host = ?;
configurable string user = ?;
configurable string password = ?;
configurable string database = ?;
configurable int port = 50000;

db2:Client dbClient = check new (
    host = host,
    user = user,
    password = password,
    database = database,
    port = port
);
```

To connect over TLS, give the `secureSocket` option and the TLS port of the server:

```ballerina
db2:Client dbClient = check new (
    host = host,
    user = user,
    password = password,
    database = database,
    port = 50001,
    options = {
        secureSocket: {
            cert: {path: "truststore.p12", password: trustStorePassword}
        }
    }
);
```

### Operations

#### Query operations

<details>
<summary>query</summary>

<div>

Executes a parameterized SQL query and returns a stream of results.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sqlQuery` | <code>sql:ParameterizedQuery</code> | Yes | The SQL query to execute, using Ballerina's parameterized query syntax. |
| `rowType` | <code>typedesc&lt;record &#123;&#125;&gt;</code> | No | The expected record type for each row in the result set. |

Returns: `stream<rowType, sql:Error?>`

Sample code:

```ballerina
type Employee record {|
    int id;
    string first_name;
    string last_name;
    decimal salary;
|};

stream<Employee, sql:Error?> employees = dbClient->query(
    `SELECT id, first_name, last_name, salary FROM Employees WHERE salary > ${50000}`
);
check from Employee emp in employees
    do {
        // process each employee record
    };
```

Sample response:

```ballerina
{"id": 1, "first_name": "John", "last_name": "Doe", "salary": 75000.00}
{"id": 2, "first_name": "Jane", "last_name": "Smith", "salary": 82000.00}
```

Column names are matched to record fields without regard to letter case, so the Db2 column `FIRST_NAME` maps to the field `first_name`.

</div>

</details>

<details>
<summary>queryRow</summary>

<div>

Executes a parameterized SQL query that returns at most one row.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sqlQuery` | <code>sql:ParameterizedQuery</code> | Yes | The SQL query to execute. |
| `returnType` | <code>typedesc&lt;anydata&gt;</code> | No | The expected return type for the single result row. |

Returns: `returnType|sql:Error`

Sample code:

```ballerina
type Employee record {|
    int id;
    string first_name;
    string last_name;
    decimal salary;
|};

Employee employee = check dbClient->queryRow(
    `SELECT id, first_name, last_name, salary FROM Employees WHERE id = ${1}`
);
```

Sample response:

```ballerina
{"id": 1, "first_name": "John", "last_name": "Doe", "salary": 75000.00}
```

</div>

</details>

#### DML execution

<details>
<summary>execute</summary>

<div>

Executes a parameterized SQL statement (INSERT, UPDATE, DELETE, or DDL).

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sqlQuery` | <code>sql:ParameterizedQuery</code> | Yes | The SQL statement to execute. |

Returns: `sql:ExecutionResult|sql:Error`

Sample code:

```ballerina
sql:ExecutionResult result = check dbClient->execute(
    `INSERT INTO Employees (first_name, last_name, salary)
     VALUES (${"Peter"}, ${"Parker"}, ${65000.00})`
);
```

Sample response:

```ballerina
{"affectedRowCount": 1, "lastInsertId": 3}
```

`lastInsertId` holds the generated value when the table has an identity column, and is `()` otherwise.

</div>

</details>

<details>
<summary>batchExecute</summary>

<div>

Executes a batch of parameterized SQL statements for high-throughput operations.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sqlQueries` | <code>sql:ParameterizedQuery[]</code> | Yes | An array of parameterized SQL statements to execute as a batch. |

Returns: `sql:ExecutionResult[]|sql:Error`

Sample code:

```ballerina
sql:ParameterizedQuery[] insertQueries = [
    `INSERT INTO Employees (first_name, last_name, salary)
     VALUES (${"Alice"}, ${"Johnson"}, ${70000.00})`,
    `INSERT INTO Employees (first_name, last_name, salary)
     VALUES (${"Bob"}, ${"Williams"}, ${68000.00})`
];

sql:ExecutionResult[] results = check dbClient->batchExecute(insertQueries);
```

Sample response:

```ballerina
[{"affectedRowCount": 1, "lastInsertId": null}, {"affectedRowCount": 1, "lastInsertId": null}]
```

Db2 does not return generated keys for batched statements, so `lastInsertId` is always `()` in a batch result.

</div>

</details>

#### Stored procedures

<details>
<summary>call</summary>

<div>

Calls a stored procedure with IN, OUT, and INOUT parameters using the Db2 `CALL` syntax.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sqlQuery` | <code>sql:ParameterizedCallQuery</code> | Yes | The stored procedure call query using `CALL ProcName(...)` syntax. |
| `rowTypes` | <code>typedesc&lt;record &#123;&#125;&gt;[]</code> | No | Expected record types for result sets returned by the procedure. |

Returns: `sql:ProcedureCallResult|sql:Error`

Sample code:

```ballerina
sql:IntegerOutParameter totalCount = new;

sql:ProcedureCallResult result = check dbClient->call(
    `CALL GetEmployeeCount(${totalCount})`
);
int count = check totalCount.get(int);
check result.close();
```

Sample response:

```ballerina
{"executionResult": {"affectedRowCount": -1, "lastInsertId": null}, "queryResult": null}
```

Read OUT parameters before you close the `sql:ProcedureCallResult`. For binary and XML OUT parameters, use the classes of this connector instead of the `sql` ones: `db2:BinaryOutParameter`, `db2:VarBinaryOutParameter`, `db2:BlobOutParameter`, and `db2:XmlOutParameter`.

</div>

</details>

#### Connection management

<details>
<summary>close</summary>

<div>

Closes the client and releases all associated database resources.

Returns: `sql:Error?`

Sample code:

```ballerina
check dbClient.close();
```

</div>

</details>
