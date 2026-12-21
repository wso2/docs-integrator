---
connector: true
connector_name: "netsuite.hr"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite HR connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the HR records of Oracle NetSuite: employees, payroll, time tracking, time off and expenses. |

---

## Client

Typed operations for the HR records of Oracle NetSuite: employees, payroll, time tracking, time off and expenses.

### Configuration

The client takes the `netsuite:ConnectionConfig` of the Oracle NetSuite connector. See its [configuration](../netsuite/actions.md#configuration) for all fields.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `accountId` | <code>string</code> | Required | NetSuite account ID, for example `1234567`, or `1234567_SB1` for a sandbox account. |
| `auth` | <code>netsuite:OAuth2ClientCredentialsConfig&#124;netsuite:TokenBasedAuthConfig</code> | Required | Authentication configuration: OAuth 2.0 client credentials (recommended) or token-based authentication. |
| `timeout` | <code>decimal</code> | `60` | The maximum time to wait (in seconds) for a response before closing the connection. |

### Initializing the client

```ballerina
import ballerinax/netsuite;
import ballerinax/netsuite.hr;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

hr:Client hrClient = check new ({
    accountId,
    auth: {
        clientId,
        certificateId,
        privateKey: {path: privateKeyPath}
    }
});
```

### Operations

A record is identified by its internal ID, or by its external ID with the `eid:` prefix, for example `eid:EXT-1001`.

The records are open: a custom field is set and read as a rest field, for example `{"custbody_channel": "web"}`. The `get` operations return a reference as a `RecordRef` and an enumeration value as an `EnumValue`, both with an `id` and a `refName`.

Every operation returns a `netsuite:Error` when it fails. See [error handling](../netsuite/actions.md#error-handling).

The operations take these options as named arguments, for example `'limit = 10` or `expandSubResources = true`:

| Options | Used by | Fields |
|---------|---------|--------|
| <code>GetQueries</code> | `get` | `expandSubResources`: whether to expand all sublists, sublist lines and subrecords. `fields`: names of the fields and sublists to return. |
| <code>netsuite:ListRecordsQueries</code> | `list` | `q`: filter condition, for example `email START_WITH "info"`. `limit`: maximum number of results in a page (1000 at most). `offset`: index of the first result of the page. |
| <code>netsuite:CreateOptions</code> | `create`, `transform` | `replace`: names of the sublists whose lines the request replaces. `propertyNameValidation` and `propertyValueValidation`: how NetSuite treats unknown property names and invalid values (`netsuite:ERROR`, `netsuite:WARNING` or `netsuite:IGNORE`). |
| <code>netsuite:UpdateOptions</code> | `update`, `upsert` | The fields of `netsuite:CreateOptions`, and `replaceSelectedFields`: whether the fields to delete are named in `replace`. |

#### Employee

<details>
<summary>getEmployee</summary>

<div>

Gets an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the employee, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Employee|netsuite:Error`

Sample code:

```ballerina
hr:Employee employee = check hrClient->getEmployee("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listEmployees</summary>

<div>

Lists employees. Each item carries the `id` and `links` of an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listEmployees('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createEmployee</summary>

<div>

Creates an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Employee</code> | Yes | Fields of the employee. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createEmployee({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/employee/647"}
```

</div>

</details>

<details>
<summary>updateEmployee</summary>

<div>

Updates the given fields of an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the employee, or its external ID prefixed with `eid:`. |
| `payload` | <code>Employee</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateEmployee("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertEmployee</summary>

<div>

Creates the employee with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the employee, with or without the `eid:` prefix. |
| `payload` | <code>Employee</code> | Yes | Fields of the employee. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertEmployee("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/employee/647"}
```

</div>

</details>

<details>
<summary>deleteEmployee</summary>

<div>

Deletes an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the employee, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteEmployee("647");
```

</div>

</details>

<details>
<summary>transformEmployeeToExpenseReport</summary>

<div>

Creates an expense report from an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the employee, or its external ID prefixed with `eid:`. |
| `payload` | <code>ExpenseReport</code> | No | Fields to set on the new expense report. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check hrClient->transformEmployeeToExpenseReport("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expenseReport/812"}
```

</div>

</details>

<details>
<summary>transformEmployeeToTimeBill</summary>

<div>

Creates a time entry from an employee.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the employee, or its external ID prefixed with `eid:`. |
| `payload` | <code>TimeBill</code> | No | Fields to set on the new time entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check hrClient->transformEmployeeToTimeBill("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeBill/812"}
```

</div>

</details>

#### Hcm Job

<details>
<summary>getHcmJob</summary>

<div>

Gets an HCM job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the HCM job, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `HcmJob|netsuite:Error`

Sample code:

```ballerina
hr:HcmJob hcmJob = check hrClient->getHcmJob("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listHcmJobs</summary>

<div>

Lists HCM jobs. Each item carries the `id` and `links` of an HCM job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listHcmJobs('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createHcmJob</summary>

<div>

Creates an HCM job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>HcmJob</code> | Yes | Fields of the HCM job. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createHcmJob({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/hcmJob/647"}
```

</div>

</details>

<details>
<summary>updateHcmJob</summary>

<div>

Updates the given fields of an HCM job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the HCM job, or its external ID prefixed with `eid:`. |
| `payload` | <code>HcmJob</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateHcmJob("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertHcmJob</summary>

<div>

Creates the HCM job with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the HCM job, with or without the `eid:` prefix. |
| `payload` | <code>HcmJob</code> | Yes | Fields of the HCM job. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertHcmJob("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/hcmJob/647"}
```

</div>

</details>

<details>
<summary>deleteHcmJob</summary>

<div>

Deletes an HCM job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the HCM job, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteHcmJob("647");
```

</div>

</details>

#### Payroll Item

<details>
<summary>getPayrollItem</summary>

<div>

Gets a payroll item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payroll item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PayrollItem|netsuite:Error`

Sample code:

```ballerina
hr:PayrollItem payrollItem = check hrClient->getPayrollItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPayrollItems</summary>

<div>

Lists payroll items. Each item carries the `id` and `links` of a payroll item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listPayrollItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPayrollItem</summary>

<div>

Creates a payroll item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PayrollItem</code> | Yes | Fields of the payroll item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createPayrollItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/payrollItem/647"}
```

</div>

</details>

<details>
<summary>updatePayrollItem</summary>

<div>

Updates the given fields of a payroll item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payroll item, or its external ID prefixed with `eid:`. |
| `payload` | <code>PayrollItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updatePayrollItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPayrollItem</summary>

<div>

Creates the payroll item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payroll item, with or without the `eid:` prefix. |
| `payload` | <code>PayrollItem</code> | Yes | Fields of the payroll item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertPayrollItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/payrollItem/647"}
```

</div>

</details>

<details>
<summary>deletePayrollItem</summary>

<div>

Deletes a payroll item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payroll item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deletePayrollItem("647");
```

</div>

</details>

#### Paycheck

<details>
<summary>getPaycheck</summary>

<div>

Gets a paycheck.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Paycheck|netsuite:Error`

Sample code:

```ballerina
hr:Paycheck paycheck = check hrClient->getPaycheck("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPaychecks</summary>

<div>

Lists paychecks. Each item carries the `id` and `links` of a paycheck.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listPaychecks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updatePaycheck</summary>

<div>

Updates the given fields of a paycheck.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck, or its external ID prefixed with `eid:`. |
| `payload` | <code>Paycheck</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updatePaycheck("647", {});
```

</div>

</details>

<details>
<summary>upsertPaycheck</summary>

<div>

Creates the paycheck with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the paycheck, with or without the `eid:` prefix. |
| `payload` | <code>Paycheck</code> | Yes | Fields of the paycheck. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertPaycheck("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paycheck/647"}
```

</div>

</details>

<details>
<summary>deletePaycheck</summary>

<div>

Deletes a paycheck.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deletePaycheck("647");
```

</div>

</details>

#### Paycheck Insight Statement

<details>
<summary>getPaycheckInsightStatement</summary>

<div>

Gets a paycheck insight statement.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck insight statement, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaycheckInsightStatement|netsuite:Error`

Sample code:

```ballerina
hr:PaycheckInsightStatement paycheckInsightStatement = check hrClient->getPaycheckInsightStatement("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>createPaycheckInsightStatement</summary>

<div>

Creates a paycheck insight statement.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaycheckInsightStatement</code> | Yes | Fields of the paycheck insight statement. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createPaycheckInsightStatement({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paycheckInsightStatement/647"}
```

</div>

</details>

<details>
<summary>updatePaycheckInsightStatement</summary>

<div>

Updates the given fields of a paycheck insight statement.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck insight statement, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaycheckInsightStatement</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updatePaycheckInsightStatement("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPaycheckInsightStatement</summary>

<div>

Creates the paycheck insight statement with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the paycheck insight statement, with or without the `eid:` prefix. |
| `payload` | <code>PaycheckInsightStatement</code> | Yes | Fields of the paycheck insight statement. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertPaycheckInsightStatement("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paycheckInsightStatement/647"}
```

</div>

</details>

#### Paycheck Journal

<details>
<summary>getPaycheckJournal</summary>

<div>

Gets a paycheck journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck journal, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaycheckJournal|netsuite:Error`

Sample code:

```ballerina
hr:PaycheckJournal paycheckJournal = check hrClient->getPaycheckJournal("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPaycheckJournals</summary>

<div>

Lists paycheck journals. Each item carries the `id` and `links` of a paycheck journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listPaycheckJournals('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPaycheckJournal</summary>

<div>

Creates a paycheck journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaycheckJournal</code> | Yes | Fields of the paycheck journal. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createPaycheckJournal({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paycheckJournal/647"}
```

</div>

</details>

<details>
<summary>updatePaycheckJournal</summary>

<div>

Updates the given fields of a paycheck journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck journal, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaycheckJournal</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updatePaycheckJournal("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPaycheckJournal</summary>

<div>

Creates the paycheck journal with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the paycheck journal, with or without the `eid:` prefix. |
| `payload` | <code>PaycheckJournal</code> | Yes | Fields of the paycheck journal. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertPaycheckJournal("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paycheckJournal/647"}
```

</div>

</details>

<details>
<summary>deletePaycheckJournal</summary>

<div>

Deletes a paycheck journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the paycheck journal, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deletePaycheckJournal("647");
```

</div>

</details>

#### Time Bill

<details>
<summary>getTimeBill</summary>

<div>

Gets a time entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TimeBill|netsuite:Error`

Sample code:

```ballerina
hr:TimeBill timeBill = check hrClient->getTimeBill("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTimeBills</summary>

<div>

Lists time entries. Each item carries the `id` and `links` of a time entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listTimeBills('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTimeBill</summary>

<div>

Creates a time entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TimeBill</code> | Yes | Fields of the time entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createTimeBill({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeBill/647"}
```

</div>

</details>

<details>
<summary>updateTimeBill</summary>

<div>

Updates the given fields of a time entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>TimeBill</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateTimeBill("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTimeBill</summary>

<div>

Creates the time entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the time entry, with or without the `eid:` prefix. |
| `payload` | <code>TimeBill</code> | Yes | Fields of the time entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertTimeBill("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeBill/647"}
```

</div>

</details>

<details>
<summary>deleteTimeBill</summary>

<div>

Deletes a time entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteTimeBill("647");
```

</div>

</details>

#### Time Sheet

<details>
<summary>getTimeSheet</summary>

<div>

Gets a timesheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the timesheet, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TimeSheet|netsuite:Error`

Sample code:

```ballerina
hr:TimeSheet timeSheet = check hrClient->getTimeSheet("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTimeSheets</summary>

<div>

Lists timesheets. Each item carries the `id` and `links` of a timesheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listTimeSheets('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTimeSheet</summary>

<div>

Creates a timesheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TimeSheet</code> | Yes | Fields of the timesheet. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createTimeSheet({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeSheet/647"}
```

</div>

</details>

<details>
<summary>updateTimeSheet</summary>

<div>

Updates the given fields of a timesheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the timesheet, or its external ID prefixed with `eid:`. |
| `payload` | <code>TimeSheet</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateTimeSheet("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTimeSheet</summary>

<div>

Creates the timesheet with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the timesheet, with or without the `eid:` prefix. |
| `payload` | <code>TimeSheet</code> | Yes | Fields of the timesheet. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertTimeSheet("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeSheet/647"}
```

</div>

</details>

<details>
<summary>deleteTimeSheet</summary>

<div>

Deletes a timesheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the timesheet, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteTimeSheet("647");
```

</div>

</details>

#### Time Off Request

<details>
<summary>getTimeOffRequest</summary>

<div>

Gets a time off request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time off request, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TimeOffRequest|netsuite:Error`

Sample code:

```ballerina
hr:TimeOffRequest timeOffRequest = check hrClient->getTimeOffRequest("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTimeOffRequests</summary>

<div>

Lists time off requests. Each item carries the `id` and `links` of a time off request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listTimeOffRequests('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTimeOffRequest</summary>

<div>

Creates a time off request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TimeOffRequest</code> | Yes | Fields of the time off request. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createTimeOffRequest({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeOffRequest/647"}
```

</div>

</details>

<details>
<summary>updateTimeOffRequest</summary>

<div>

Updates the given fields of a time off request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time off request, or its external ID prefixed with `eid:`. |
| `payload` | <code>TimeOffRequest</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateTimeOffRequest("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTimeOffRequest</summary>

<div>

Creates the time off request with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the time off request, with or without the `eid:` prefix. |
| `payload` | <code>TimeOffRequest</code> | Yes | Fields of the time off request. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertTimeOffRequest("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/timeOffRequest/647"}
```

</div>

</details>

<details>
<summary>deleteTimeOffRequest</summary>

<div>

Deletes a time off request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the time off request, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteTimeOffRequest("647");
```

</div>

</details>

#### Expense Report

<details>
<summary>getExpenseReport</summary>

<div>

Gets an expense report.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense report, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ExpenseReport|netsuite:Error`

Sample code:

```ballerina
hr:ExpenseReport expenseReport = check hrClient->getExpenseReport("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listExpenseReports</summary>

<div>

Lists expense reports. Each item carries the `id` and `links` of an expense report.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listExpenseReports('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createExpenseReport</summary>

<div>

Creates an expense report.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExpenseReport</code> | Yes | Fields of the expense report. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createExpenseReport({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expenseReport/647"}
```

</div>

</details>

<details>
<summary>updateExpenseReport</summary>

<div>

Updates the given fields of an expense report.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense report, or its external ID prefixed with `eid:`. |
| `payload` | <code>ExpenseReport</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateExpenseReport("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertExpenseReport</summary>

<div>

Creates the expense report with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the expense report, with or without the `eid:` prefix. |
| `payload` | <code>ExpenseReport</code> | Yes | Fields of the expense report. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertExpenseReport("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expenseReport/647"}
```

</div>

</details>

<details>
<summary>deleteExpenseReport</summary>

<div>

Deletes an expense report.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense report, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteExpenseReport("647");
```

</div>

</details>

#### Expense

<details>
<summary>getExpense</summary>

<div>

Gets an expense.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Expense|netsuite:Error`

Sample code:

```ballerina
hr:Expense expense = check hrClient->getExpense("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listExpenses</summary>

<div>

Lists expenses. Each item carries the `id` and `links` of an expense.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check hrClient->listExpenses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createExpense</summary>

<div>

Creates an expense.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Expense</code> | Yes | Fields of the expense. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check hrClient->createExpense({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expense/647"}
```

</div>

</details>

<details>
<summary>updateExpense</summary>

<div>

Updates the given fields of an expense.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense, or its external ID prefixed with `eid:`. |
| `payload` | <code>Expense</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->updateExpense("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertExpense</summary>

<div>

Creates the expense with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the expense, with or without the `eid:` prefix. |
| `payload` | <code>Expense</code> | Yes | Fields of the expense. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check hrClient->upsertExpense("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expense/647"}
```

</div>

</details>

<details>
<summary>deleteExpense</summary>

<div>

Deletes an expense.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check hrClient->deleteExpense("647");
```

</div>

</details>

