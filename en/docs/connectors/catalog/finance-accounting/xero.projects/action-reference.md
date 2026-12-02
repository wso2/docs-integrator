---
connector: true
connector_name: "xero.projects"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Xero Projects connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Track time and costs against client work in a Xero organisation: create and update projects, manage tasks and their charge rates, log and edit time entries, and list the users available for project work. |

---

## Client

The `Client` connects to the Xero Projects API (`https://api.xero.com/projects.xro/2.0`). It exposes 16 operations. Every operation takes the Xero tenant ID of the organisation in its `headers` record.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package. Enabled by default |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. Enabled by default. |

### Initializing the client

```ballerina
import ballerinax/xero.projects;

configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;
configurable string tenantId = ?;

final projects:Client projectsClient = check new ({
    auth: {
        clientId,
        clientSecret,
        refreshToken
    }
});
```

### Operations

#### Projects

<details>
<summary>listProjects</summary>

<div>

Retrieves all projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListProjectsHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |
| `contactID` | <code>string</code> | No | Filter for projects for a specific contact. |
| `pageSize` | <code>int</code> | No | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. Defaults to `50`. |
| `projectIds` | <code>string[]</code> | No | Search for all projects that match a comma separated list of projectIds. |
| `page` | <code>int</code> | No | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. Defaults to `1`. |
| `states` | <code>string</code> | No | Filter for projects in a particular state (INPROGRESS or CLOSED). |

**Returns:** `ProjectList|error`

**Sample code:**

```ballerina
projects:ProjectList result = check projectsClient->listProjects({xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 1,
    "pageCount": 1
  },
  "items": [
    {
      "name": "Sample name",
      "contactId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "deadlineUtc": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createProject</summary>

<div>

Create one or more new projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateProjectHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>ProjectCreateOrUpdate</code> | Yes | Create a new project with ProjectCreateOrUpdate object. |

**Returns:** `Project|error`

**Sample code:**

```ballerina
projects:Project result = check projectsClient->createProject({xeroTenantId: tenantId}, {
    name: "Sample name",
    deadlineUtc: "2026-01-15T00:00:00",
    contactId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    estimateAmount: 100.00
});
```

**Sample response:**

```json
{
  "name": "Sample name",
  "expenseAmountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "depositApplied": {
    "currency": "AED",
    "value": 100.00
  },
  "taskAmountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "contactId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "taskAmountToBeInvoiced": {
    "currency": "AED",
    "value": 100.00
  }
}
```

</div>
</details>

<details>
<summary>getProject</summary>

<div>

Retrieves a single project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `headers` | <code>GetProjectHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |

**Returns:** `Project|error`

**Sample code:**

```ballerina
projects:Project result = check projectsClient->getProject("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "name": "Sample name",
  "expenseAmountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "depositApplied": {
    "currency": "AED",
    "value": 100.00
  },
  "taskAmountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "contactId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "taskAmountToBeInvoiced": {
    "currency": "AED",
    "value": 100.00
  }
}
```

</div>
</details>

<details>
<summary>updateProject</summary>

<div>

Updates a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `headers` | <code>UpdateProjectHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>ProjectCreateOrUpdate</code> | Yes | Request of type ProjectCreateOrUpdate. |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->updateProject("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    name: "Sample name",
    deadlineUtc: "2026-01-15T00:00:00",
    contactId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    estimateAmount: 100.00
});
```

</div>
</details>

<details>
<summary>updateProjectStatus</summary>

<div>

Updates the status of a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `headers` | <code>UpdateProjectStatusHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>ProjectPatch</code> | Yes | Update the status of an existing Project. |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->updateProjectStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    status: "INPROGRESS"
});
```

</div>
</details>

#### Project users

<details>
<summary>listProjectUsers</summary>

<div>

Retrieves a list of all project users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListProjectUsersHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |
| `pageSize` | <code>int</code> | No | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. Defaults to `50`. |
| `page` | <code>int</code> | No | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. Defaults to `1`. |

**Returns:** `ProjectUserList|error`

**Sample code:**

```ballerina
projects:ProjectUserList result = check projectsClient->listProjectUsers({xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 1,
    "pageCount": 1
  },
  "items": [
    {
      "name": "Sample name",
      "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

#### Project tasks

<details>
<summary>listTasks</summary>

<div>

Retrieves all project tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `headers` | <code>ListTasksHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |
| `chargeType` | <code>ChargeType</code> | No | Can be `TIME`, `FIXED` or `NON_CHARGEABLE`, defines how the task will be charged. Use `TIME` when you want to charge per hour and `FIXED` to charge as a fixed amount. If the task will not be charged use `NON_CHARGEABLE`. |
| `pageSize` | <code>int</code> | No | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. |
| `page` | <code>int</code> | No | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. |
| `taskIds` | <code>string</code> | No | Search for all tasks that match a comma separated list of taskIds, i.e. GET https://.../tasks?taskIds=&#123;taskID&#125;,&#123;taskID&#125;. |

**Returns:** `TaskList|error`

**Sample code:**

```ballerina
projects:TaskList result = check projectsClient->listTasks("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 1,
    "pageCount": 1
  },
  "items": [
    {
      "fixedMinutes": 1,
      "chargeType": "TIME",
      "minutesInvoiced": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTask</summary>

<div>

Allows you to create a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can create a task on a specified projectId. |
| `headers` | <code>CreateTaskHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>TaskCreateOrUpdate</code> | Yes | The task object you are creating. |

**Returns:** `Task|error`

**Sample code:**

```ballerina
projects:Task result = check projectsClient->createTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    rate: {
        currency: "AED",
        value: 100.00
    },
    name: "Sample name",
    chargeType: "TIME",
    estimateMinutes: 1
});
```

**Sample response:**

```json
{
  "fixedMinutes": 1,
  "chargeType": "TIME",
  "minutesInvoiced": 1,
  "totalAmount": {
    "currency": "AED",
    "value": 100.00
  },
  "amountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "rate": {
    "currency": "AED",
    "value": 100.00
  }
}
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Retrieves a single project task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `taskId` | <code>string</code> | Yes | You can specify an individual task by appending the taskId to the endpoint, i.e. GET https://.../tasks/&#123;taskID&#125;. |
| `headers` | <code>GetTaskHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |

**Returns:** `Task|error`

**Sample code:**

```ballerina
projects:Task result = check projectsClient->getTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "fixedMinutes": 1,
  "chargeType": "TIME",
  "minutesInvoiced": 1,
  "totalAmount": {
    "currency": "AED",
    "value": 100.00
  },
  "amountInvoiced": {
    "currency": "AED",
    "value": 100.00
  },
  "rate": {
    "currency": "AED",
    "value": 100.00
  }
}
```

</div>
</details>

<details>
<summary>updateTask</summary>

<div>

Allows you to update a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `taskId` | <code>string</code> | Yes | You can specify an individual task by appending the id to the endpoint. |
| `headers` | <code>UpdateTaskHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>TaskCreateOrUpdate</code> | Yes | The task object you are updating. |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->updateTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    rate: {
        currency: "AED",
        value: 100.00
    },
    name: "Sample name",
    chargeType: "TIME",
    estimateMinutes: 1
});
```

</div>
</details>

<details>
<summary>deleteTask</summary>

<div>

Allows you to delete a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `taskId` | <code>string</code> | Yes | You can specify an individual task by appending the id to the endpoint. |
| `headers` | <code>DeleteTaskHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->deleteTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

</div>
</details>

#### Time entries

<details>
<summary>listTimeEntries</summary>

<div>

Retrieves all time entries associated with a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | Identifier of the project, that the task (which the time entry is logged against) belongs to. |
| `headers` | <code>ListTimeEntriesHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |
| `contactId` | <code>string</code> | No | Finds all time entries for this contact identifier. |
| `dateAfterUtc` | <code>string</code> | No | ISO 8601 UTC date. Finds all time entries on or after this date filtered on the `dateUtc` field. |
| `dateBeforeUtc` | <code>string</code> | No | ISO 8601 UTC date. Finds all time entries on or before this date filtered on the `dateUtc` field. |
| `pageSize` | <code>int</code> | No | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. |
| `invoiceId` | <code>string</code> | No | Finds all time entries for this invoice. |
| `page` | <code>int</code> | No | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. |
| `userId` | <code>string</code> | No | The xero user identifier of the person who logged time. |
| `taskId` | <code>string</code> | No | Identifier of the task that time entry is logged against. |
| `states` | <code>string[]</code> | No | Comma-separated list of states to find. Will find all time entries that are in the status of whatever is specified. |
| `isChargeable` | <code>boolean</code> | No | Finds all time entries which relate to tasks with the charge type `TIME` or `FIXED`. |

**Returns:** `TimeEntryList|error`

**Sample code:**

```ballerina
projects:TimeEntryList result = check projectsClient->listTimeEntries("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 1,
    "pageCount": 1
  },
  "items": [
    {
      "duration": 1,
      "dateUtc": "2026-01-15T00:00:00",
      "dateEnteredUtc": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTimeEntry</summary>

<div>

Creates a time entry for a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `headers` | <code>CreateTimeEntryHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>TimeEntryCreateOrUpdate</code> | Yes | The time entry object you are creating. |

**Returns:** `TimeEntry|error`

**Sample code:**

```ballerina
projects:TimeEntry result = check projectsClient->createTimeEntry("3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    duration: 1,
    dateUtc: "2026-01-15T00:00:00",
    userId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    taskId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "duration": 1,
  "dateUtc": "2026-01-15T00:00:00",
  "dateEnteredUtc": "2026-01-15T00:00:00",
  "timeEntryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "description": "Sample description",
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getTimeEntry</summary>

<div>

Retrieves a single time entry for a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `timeEntryId` | <code>string</code> | Yes | You can specify an individual time entry by appending the id to the endpoint. |
| `headers` | <code>GetTimeEntryHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |

**Returns:** `TimeEntry|error`

**Sample code:**

```ballerina
projects:TimeEntry result = check projectsClient->getTimeEntry("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

**Sample response:**

```json
{
  "duration": 1,
  "dateUtc": "2026-01-15T00:00:00",
  "dateEnteredUtc": "2026-01-15T00:00:00",
  "timeEntryId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "description": "Sample description",
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateTimeEntry</summary>

<div>

Updates a time entry for a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `timeEntryId` | <code>string</code> | Yes | You can specify an individual time entry by appending the id to the endpoint. |
| `headers` | <code>UpdateTimeEntryHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). Optional: `idempotencyKey`. |
| `payload` | <code>TimeEntryCreateOrUpdate</code> | Yes | The time entry object you are updating. |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->updateTimeEntry("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId}, {
    duration: 1,
    dateUtc: "2026-01-15T00:00:00",
    userId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    taskId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

</div>
</details>

<details>
<summary>deleteTimeEntry</summary>

<div>

Deletes a time entry for a specific project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectId` | <code>string</code> | Yes | You can specify an individual project by appending the projectId to the endpoint. |
| `timeEntryId` | <code>string</code> | Yes | You can specify an individual task by appending the id to the endpoint. |
| `headers` | <code>DeleteTimeEntryHeaders</code> | Yes | Request headers, including the required `xeroTenantId` (the Xero tenant ID of the organisation). |

**Returns:** `error?`

**Sample code:**

```ballerina
check projectsClient->deleteTimeEntry("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {xeroTenantId: tenantId});
```

</div>
</details>
