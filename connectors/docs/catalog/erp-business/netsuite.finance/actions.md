---
title: Actions
---

# Actions

The Oracle NetSuite Finance connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Finance records of Oracle NetSuite: accounts, journals, banking, budgets, currencies, taxes, payment instruments and revenue recognition. |

---

## Client

Typed operations for the Finance records of Oracle NetSuite: accounts, journals, banking, budgets, currencies, taxes, payment instruments and revenue recognition.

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
import ballerinax/netsuite.finance;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

finance:Client financeClient = check new ({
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

#### Account

<details>
<summary>getAccount</summary>

Gets an account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the account, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Account|netsuite:Error`

Sample code:

```ballerina
finance:Account account = check financeClient->getAccount("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAccounts</summary>

Lists accounts. Each item carries the `id` and `links` of an account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAccounts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAccount</summary>

Creates an account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Account</code> | Yes | Fields of the account. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAccount({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/account/647"}
```

</details>

<details>
<summary>updateAccount</summary>

Updates the given fields of an account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the account, or its external ID prefixed with `eid:`. |
| `payload` | <code>Account</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAccount("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAccount</summary>

Creates the account with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the account, with or without the `eid:` prefix. |
| `payload` | <code>Account</code> | Yes | Fields of the account. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAccount("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/account/647"}
```

</details>

<details>
<summary>deleteAccount</summary>

Deletes an account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the account, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAccount("647");
```

</details>

#### Accounting Book

<details>
<summary>getAccountingBook</summary>

Gets an accounting book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting book, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AccountingBook|netsuite:Error`

Sample code:

```ballerina
finance:AccountingBook accountingBook = check financeClient->getAccountingBook("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAccountingBooks</summary>

Lists accounting books. Each item carries the `id` and `links` of an accounting book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAccountingBooks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAccountingBook</summary>

Creates an accounting book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountingBook</code> | Yes | Fields of the accounting book. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAccountingBook({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/accountingBook/647"}
```

</details>

<details>
<summary>updateAccountingBook</summary>

Updates the given fields of an accounting book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting book, or its external ID prefixed with `eid:`. |
| `payload` | <code>AccountingBook</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAccountingBook("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAccountingBook</summary>

Creates the accounting book with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the accounting book, with or without the `eid:` prefix. |
| `payload` | <code>AccountingBook</code> | Yes | Fields of the accounting book. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAccountingBook("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/accountingBook/647"}
```

</details>

<details>
<summary>deleteAccountingBook</summary>

Deletes an accounting book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting book, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAccountingBook("647");
```

</details>

#### Accounting Period

<details>
<summary>getAccountingPeriod</summary>

Gets an accounting period.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting period, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AccountingPeriod|netsuite:Error`

Sample code:

```ballerina
finance:AccountingPeriod accountingPeriod = check financeClient->getAccountingPeriod("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAccountingPeriods</summary>

Lists accounting periods. Each item carries the `id` and `links` of an accounting period.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAccountingPeriods('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAccountingPeriod</summary>

Creates an accounting period.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountingPeriod</code> | Yes | Fields of the accounting period. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAccountingPeriod({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/accountingPeriod/647"}
```

</details>

<details>
<summary>updateAccountingPeriod</summary>

Updates the given fields of an accounting period.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting period, or its external ID prefixed with `eid:`. |
| `payload` | <code>AccountingPeriod</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAccountingPeriod("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAccountingPeriod</summary>

Creates the accounting period with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the accounting period, with or without the `eid:` prefix. |
| `payload` | <code>AccountingPeriod</code> | Yes | Fields of the accounting period. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAccountingPeriod("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/accountingPeriod/647"}
```

</details>

<details>
<summary>deleteAccountingPeriod</summary>

Deletes an accounting period.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the accounting period, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAccountingPeriod("647");
```

</details>

#### Journal Entry

<details>
<summary>getJournalEntry</summary>

Gets a journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the journal entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `JournalEntry|netsuite:Error`

Sample code:

```ballerina
finance:JournalEntry journalEntry = check financeClient->getJournalEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listJournalEntries</summary>

Lists journal entries. Each item carries the `id` and `links` of a journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listJournalEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createJournalEntry</summary>

Creates a journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>JournalEntry</code> | Yes | Fields of the journal entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createJournalEntry({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/journalEntry/647"}
```

</details>

<details>
<summary>updateJournalEntry</summary>

Updates the given fields of a journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the journal entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>JournalEntry</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateJournalEntry("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertJournalEntry</summary>

Creates the journal entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the journal entry, with or without the `eid:` prefix. |
| `payload` | <code>JournalEntry</code> | Yes | Fields of the journal entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertJournalEntry("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/journalEntry/647"}
```

</details>

<details>
<summary>deleteJournalEntry</summary>

Deletes a journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the journal entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteJournalEntry("647");
```

</details>

#### Adv Intercompany Journal Entry

<details>
<summary>getAdvIntercompanyJournalEntry</summary>

Gets an advanced intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the advanced intercompany journal entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AdvIntercompanyJournalEntry|netsuite:Error`

Sample code:

```ballerina
finance:AdvIntercompanyJournalEntry advIntercompanyJournalEntry = check financeClient->getAdvIntercompanyJournalEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAdvIntercompanyJournalEntries</summary>

Lists advanced intercompany journal entries. Each item carries the `id` and `links` of an advanced intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAdvIntercompanyJournalEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAdvIntercompanyJournalEntry</summary>

Creates an advanced intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AdvIntercompanyJournalEntry</code> | Yes | Fields of the advanced intercompany journal entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAdvIntercompanyJournalEntry({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/advIntercompanyJournalEntry/647"}
```

</details>

<details>
<summary>updateAdvIntercompanyJournalEntry</summary>

Updates the given fields of an advanced intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the advanced intercompany journal entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>AdvIntercompanyJournalEntry</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAdvIntercompanyJournalEntry("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAdvIntercompanyJournalEntry</summary>

Creates the advanced intercompany journal entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the advanced intercompany journal entry, with or without the `eid:` prefix. |
| `payload` | <code>AdvIntercompanyJournalEntry</code> | Yes | Fields of the advanced intercompany journal entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAdvIntercompanyJournalEntry("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/advIntercompanyJournalEntry/647"}
```

</details>

<details>
<summary>deleteAdvIntercompanyJournalEntry</summary>

Deletes an advanced intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the advanced intercompany journal entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAdvIntercompanyJournalEntry("647");
```

</details>

#### Intercompany Journal Entry

<details>
<summary>getIntercompanyJournalEntry</summary>

Gets an intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany journal entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `IntercompanyJournalEntry|netsuite:Error`

Sample code:

```ballerina
finance:IntercompanyJournalEntry intercompanyJournalEntry = check financeClient->getIntercompanyJournalEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listIntercompanyJournalEntries</summary>

Lists intercompany journal entries. Each item carries the `id` and `links` of an intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listIntercompanyJournalEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createIntercompanyJournalEntry</summary>

Creates an intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>IntercompanyJournalEntry</code> | Yes | Fields of the intercompany journal entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createIntercompanyJournalEntry({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/intercompanyJournalEntry/647"}
```

</details>

<details>
<summary>updateIntercompanyJournalEntry</summary>

Updates the given fields of an intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany journal entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>IntercompanyJournalEntry</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateIntercompanyJournalEntry("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertIntercompanyJournalEntry</summary>

Creates the intercompany journal entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the intercompany journal entry, with or without the `eid:` prefix. |
| `payload` | <code>IntercompanyJournalEntry</code> | Yes | Fields of the intercompany journal entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertIntercompanyJournalEntry("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/intercompanyJournalEntry/647"}
```

</details>

<details>
<summary>deleteIntercompanyJournalEntry</summary>

Deletes an intercompany journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany journal entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteIntercompanyJournalEntry("647");
```

</details>

#### Statistical Journal Entry

<details>
<summary>getStatisticalJournalEntry</summary>

Gets a statistical journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the statistical journal entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `StatisticalJournalEntry|netsuite:Error`

Sample code:

```ballerina
finance:StatisticalJournalEntry statisticalJournalEntry = check financeClient->getStatisticalJournalEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listStatisticalJournalEntries</summary>

Lists statistical journal entries. Each item carries the `id` and `links` of a statistical journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listStatisticalJournalEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createStatisticalJournalEntry</summary>

Creates a statistical journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>StatisticalJournalEntry</code> | Yes | Fields of the statistical journal entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createStatisticalJournalEntry({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/statisticalJournalEntry/647"}
```

</details>

<details>
<summary>updateStatisticalJournalEntry</summary>

Updates the given fields of a statistical journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the statistical journal entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>StatisticalJournalEntry</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateStatisticalJournalEntry("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertStatisticalJournalEntry</summary>

Creates the statistical journal entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the statistical journal entry, with or without the `eid:` prefix. |
| `payload` | <code>StatisticalJournalEntry</code> | Yes | Fields of the statistical journal entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertStatisticalJournalEntry("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/statisticalJournalEntry/647"}
```

</details>

<details>
<summary>deleteStatisticalJournalEntry</summary>

Deletes a statistical journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the statistical journal entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteStatisticalJournalEntry("647");
```

</details>

#### Period End Journal

<details>
<summary>getPeriodEndJournal</summary>

Gets a period end journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the period end journal, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PeriodEndJournal|netsuite:Error`

Sample code:

```ballerina
finance:PeriodEndJournal periodEndJournal = check financeClient->getPeriodEndJournal("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPeriodEndJournals</summary>

Lists period end journals. Each item carries the `id` and `links` of a period end journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPeriodEndJournals('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>updatePeriodEndJournal</summary>

Updates the given fields of a period end journal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the period end journal, or its external ID prefixed with `eid:`. |
| `payload` | <code>PeriodEndJournal</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePeriodEndJournal("647", {});
```

</details>

<details>
<summary>upsertPeriodEndJournal</summary>

Creates the period end journal with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the period end journal, with or without the `eid:` prefix. |
| `payload` | <code>PeriodEndJournal</code> | Yes | Fields of the period end journal. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPeriodEndJournal("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/periodEndJournal/647"}
```

</details>

#### Tax Adjustment Journal Entry

<details>
<summary>getTaxAdjustmentJournalEntry</summary>

Gets a tax adjustment journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax adjustment journal entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxAdjustmentJournalEntry|netsuite:Error`

Sample code:

```ballerina
finance:TaxAdjustmentJournalEntry taxAdjustmentJournalEntry = check financeClient->getTaxAdjustmentJournalEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxAdjustmentJournalEntries</summary>

Lists tax adjustment journal entries. Each item carries the `id` and `links` of a tax adjustment journal entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxAdjustmentJournalEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

#### Analytical Impact

<details>
<summary>getAnalyticalImpact</summary>

Gets an analytical impact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the analytical impact, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AnalyticalImpact|netsuite:Error`

Sample code:

```ballerina
finance:AnalyticalImpact analyticalImpact = check financeClient->getAnalyticalImpact("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAnalyticalImpacts</summary>

Lists analytical impacts. Each item carries the `id` and `links` of an analytical impact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAnalyticalImpacts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAnalyticalImpact</summary>

Creates an analytical impact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AnalyticalImpact</code> | Yes | Fields of the analytical impact. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAnalyticalImpact({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/analyticalImpact/647"}
```

</details>

<details>
<summary>updateAnalyticalImpact</summary>

Updates the given fields of an analytical impact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the analytical impact, or its external ID prefixed with `eid:`. |
| `payload` | <code>AnalyticalImpact</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAnalyticalImpact("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAnalyticalImpact</summary>

Creates the analytical impact with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the analytical impact, with or without the `eid:` prefix. |
| `payload` | <code>AnalyticalImpact</code> | Yes | Fields of the analytical impact. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAnalyticalImpact("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/analyticalImpact/647"}
```

</details>

<details>
<summary>deleteAnalyticalImpact</summary>

Deletes an analytical impact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the analytical impact, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAnalyticalImpact("647");
```

</details>

#### Impact Subcategory

<details>
<summary>getImpactSubcategory</summary>

Gets an impact subcategory.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the impact subcategory, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ImpactSubcategory|netsuite:Error`

Sample code:

```ballerina
finance:ImpactSubcategory impactSubcategory = check financeClient->getImpactSubcategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listImpactSubcategories</summary>

Lists impact subcategories. Each item carries the `id` and `links` of an impact subcategory.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listImpactSubcategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createImpactSubcategory</summary>

Creates an impact subcategory.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ImpactSubcategory</code> | Yes | Fields of the impact subcategory. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createImpactSubcategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/impactSubcategory/647"}
```

</details>

<details>
<summary>updateImpactSubcategory</summary>

Updates the given fields of an impact subcategory.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the impact subcategory, or its external ID prefixed with `eid:`. |
| `payload` | <code>ImpactSubcategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateImpactSubcategory("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertImpactSubcategory</summary>

Creates the impact subcategory with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the impact subcategory, with or without the `eid:` prefix. |
| `payload` | <code>ImpactSubcategory</code> | Yes | Fields of the impact subcategory. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertImpactSubcategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/impactSubcategory/647"}
```

</details>

<details>
<summary>deleteImpactSubcategory</summary>

Deletes an impact subcategory.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the impact subcategory, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteImpactSubcategory("647");
```

</details>

#### Banking Statement

<details>
<summary>getBankingStatement</summary>

Gets a banking statement.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the banking statement, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BankingStatement|netsuite:Error`

Sample code:

```ballerina
finance:BankingStatement bankingStatement = check financeClient->getBankingStatement("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBankingStatements</summary>

Lists banking statements. Each item carries the `id` and `links` of a banking statement.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBankingStatements('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

#### Banking Transaction

<details>
<summary>getBankingTransaction</summary>

Gets a banking transaction.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the banking transaction, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BankingTransaction|netsuite:Error`

Sample code:

```ballerina
finance:BankingTransaction bankingTransaction = check financeClient->getBankingTransaction("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBankingTransactions</summary>

Lists banking transactions. Each item carries the `id` and `links` of a banking transaction.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBankingTransactions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

#### Bank Rec Suggestion

<details>
<summary>getBankRecSuggestion</summary>

Gets a bank reconciliation suggestion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bank reconciliation suggestion, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BankRecSuggestion|netsuite:Error`

Sample code:

```ballerina
finance:BankRecSuggestion bankRecSuggestion = check financeClient->getBankRecSuggestion("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBankRecSuggestions</summary>

Lists bank reconciliation suggestions. Each item carries the `id` and `links` of a bank reconciliation suggestion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBankRecSuggestions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

#### Transaction Match

<details>
<summary>getTransactionMatch</summary>

Gets a transaction match.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transaction match, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TransactionMatch|netsuite:Error`

Sample code:

```ballerina
finance:TransactionMatch transactionMatch = check financeClient->getTransactionMatch("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTransactionMatches</summary>

Lists transaction matches. Each item carries the `id` and `links` of a transaction match.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTransactionMatches('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTransactionMatch</summary>

Creates a transaction match.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TransactionMatch</code> | Yes | Fields of the transaction match. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTransactionMatch({});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transactionMatch/647"}
```

</details>

<details>
<summary>upsertTransactionMatch</summary>

Creates the transaction match with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the transaction match, with or without the `eid:` prefix. |
| `payload` | <code>TransactionMatch</code> | Yes | Fields of the transaction match. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTransactionMatch("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transactionMatch/647"}
```

</details>

#### Budget Category

<details>
<summary>getBudgetCategory</summary>

Gets a budget category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BudgetCategory|netsuite:Error`

Sample code:

```ballerina
finance:BudgetCategory budgetCategory = check financeClient->getBudgetCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBudgetCategories</summary>

Lists budget categories. Each item carries the `id` and `links` of a budget category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBudgetCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBudgetCategory</summary>

Creates a budget category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BudgetCategory</code> | Yes | Fields of the budget category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createBudgetCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/budgetCategory/647"}
```

</details>

<details>
<summary>updateBudgetCategory</summary>

Updates the given fields of a budget category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget category, or its external ID prefixed with `eid:`. |
| `payload` | <code>BudgetCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateBudgetCategory("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBudgetCategory</summary>

Creates the budget category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the budget category, with or without the `eid:` prefix. |
| `payload` | <code>BudgetCategory</code> | Yes | Fields of the budget category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertBudgetCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/budgetCategory/647"}
```

</details>

<details>
<summary>deleteBudgetCategory</summary>

Deletes a budget category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteBudgetCategory("647");
```

</details>

#### Budget Exchange Rate

<details>
<summary>getBudgetExchangeRate</summary>

Gets a budget exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget exchange rate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BudgetExchangeRate|netsuite:Error`

Sample code:

```ballerina
finance:BudgetExchangeRate budgetExchangeRate = check financeClient->getBudgetExchangeRate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBudgetExchangeRates</summary>

Lists budget exchange rates. Each item carries the `id` and `links` of a budget exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBudgetExchangeRates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>updateBudgetExchangeRate</summary>

Updates the given fields of a budget exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget exchange rate, or its external ID prefixed with `eid:`. |
| `payload` | <code>BudgetExchangeRate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateBudgetExchangeRate("647", {});
```

</details>

<details>
<summary>upsertBudgetExchangeRate</summary>

Creates the budget exchange rate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the budget exchange rate, with or without the `eid:` prefix. |
| `payload` | <code>BudgetExchangeRate</code> | Yes | Fields of the budget exchange rate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertBudgetExchangeRate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/budgetExchangeRate/647"}
```

</details>

#### Budgetimport

<details>
<summary>getBudgetimport</summary>

Gets a budget import.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget import, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Budgetimport|netsuite:Error`

Sample code:

```ballerina
finance:Budgetimport budgetimport = check financeClient->getBudgetimport("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBudgetimports</summary>

Lists budget imports. Each item carries the `id` and `links` of a budget import.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listBudgetimports('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBudgetimport</summary>

Creates a budget import.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Budgetimport</code> | Yes | Fields of the budget import. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createBudgetimport({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/budgetimport/647"}
```

</details>

<details>
<summary>updateBudgetimport</summary>

Updates the given fields of a budget import.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget import, or its external ID prefixed with `eid:`. |
| `payload` | <code>Budgetimport</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateBudgetimport("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBudgetimport</summary>

Creates the budget import with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the budget import, with or without the `eid:` prefix. |
| `payload` | <code>Budgetimport</code> | Yes | Fields of the budget import. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertBudgetimport("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/budgetimport/647"}
```

</details>

<details>
<summary>deleteBudgetimport</summary>

Deletes a budget import.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the budget import, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteBudgetimport("647");
```

</details>

#### Consolidated Exchange Rate

<details>
<summary>getConsolidatedExchangeRate</summary>

Gets a consolidated exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the consolidated exchange rate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ConsolidatedExchangeRate|netsuite:Error`

Sample code:

```ballerina
finance:ConsolidatedExchangeRate consolidatedExchangeRate = check financeClient->getConsolidatedExchangeRate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listConsolidatedExchangeRates</summary>

Lists consolidated exchange rates. Each item carries the `id` and `links` of a consolidated exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listConsolidatedExchangeRates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>updateConsolidatedExchangeRate</summary>

Updates the given fields of a consolidated exchange rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the consolidated exchange rate, or its external ID prefixed with `eid:`. |
| `payload` | <code>ConsolidatedExchangeRate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateConsolidatedExchangeRate("647", {});
```

</details>

<details>
<summary>upsertConsolidatedExchangeRate</summary>

Creates the consolidated exchange rate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the consolidated exchange rate, with or without the `eid:` prefix. |
| `payload` | <code>ConsolidatedExchangeRate</code> | Yes | Fields of the consolidated exchange rate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertConsolidatedExchangeRate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/consolidatedExchangeRate/647"}
```

</details>

#### Currency

<details>
<summary>getCurrency</summary>

Gets a currency.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the currency, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Currency|netsuite:Error`

Sample code:

```ballerina
finance:Currency currency = check financeClient->getCurrency("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listCurrencies</summary>

Lists currencies. Each item carries the `id` and `links` of a currency.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listCurrencies('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCurrency</summary>

Creates a currency.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Currency</code> | Yes | Fields of the currency. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createCurrency({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/currency/647"}
```

</details>

<details>
<summary>updateCurrency</summary>

Updates the given fields of a currency.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the currency, or its external ID prefixed with `eid:`. |
| `payload` | <code>Currency</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateCurrency("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertCurrency</summary>

Creates the currency with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the currency, with or without the `eid:` prefix. |
| `payload` | <code>Currency</code> | Yes | Fields of the currency. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertCurrency("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/currency/647"}
```

</details>

<details>
<summary>deleteCurrency</summary>

Deletes a currency.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the currency, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteCurrency("647");
```

</details>

#### Currency Rate

<details>
<summary>getCurrencyRate</summary>

Gets a currency rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the currency rate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CurrencyRate|netsuite:Error`

Sample code:

```ballerina
finance:CurrencyRate currencyRate = check financeClient->getCurrencyRate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listCurrencyRates</summary>

Lists currency rates. Each item carries the `id` and `links` of a currency rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listCurrencyRates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCurrencyRate</summary>

Creates a currency rate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CurrencyRate</code> | Yes | Fields of the currency rate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createCurrencyRate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/currencyRate/647"}
```

</details>

<details>
<summary>upsertCurrencyRate</summary>

Creates the currency rate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the currency rate, with or without the `eid:` prefix. |
| `payload` | <code>CurrencyRate</code> | Yes | Fields of the currency rate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertCurrencyRate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/currencyRate/647"}
```

</details>

#### Check

<details>
<summary>getCheck</summary>

Gets a check.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the check, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Check|netsuite:Error`

Sample code:

```ballerina
finance:Check checkRecord = check financeClient->getCheck("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listChecks</summary>

Lists checks. Each item carries the `id` and `links` of a check.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listChecks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCheck</summary>

Creates a check.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Check</code> | Yes | Fields of the check. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createCheck({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/check/647"}
```

</details>

<details>
<summary>updateCheck</summary>

Updates the given fields of a check.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the check, or its external ID prefixed with `eid:`. |
| `payload` | <code>Check</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateCheck("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertCheck</summary>

Creates the check with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the check, with or without the `eid:` prefix. |
| `payload` | <code>Check</code> | Yes | Fields of the check. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertCheck("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/check/647"}
```

</details>

<details>
<summary>deleteCheck</summary>

Deletes a check.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the check, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteCheck("647");
```

</details>

#### Credit Card Charge

<details>
<summary>getCreditCardCharge</summary>

Gets a credit card charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card charge, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CreditCardCharge|netsuite:Error`

Sample code:

```ballerina
finance:CreditCardCharge creditCardCharge = check financeClient->getCreditCardCharge("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listCreditCardCharges</summary>

Lists credit card charges. Each item carries the `id` and `links` of a credit card charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listCreditCardCharges('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCreditCardCharge</summary>

Creates a credit card charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreditCardCharge</code> | Yes | Fields of the credit card charge. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createCreditCardCharge({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditCardCharge/647"}
```

</details>

<details>
<summary>updateCreditCardCharge</summary>

Updates the given fields of a credit card charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card charge, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditCardCharge</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateCreditCardCharge("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertCreditCardCharge</summary>

Creates the credit card charge with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the credit card charge, with or without the `eid:` prefix. |
| `payload` | <code>CreditCardCharge</code> | Yes | Fields of the credit card charge. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertCreditCardCharge("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditCardCharge/647"}
```

</details>

<details>
<summary>deleteCreditCardCharge</summary>

Deletes a credit card charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card charge, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteCreditCardCharge("647");
```

</details>

#### Credit Card Refund

<details>
<summary>getCreditCardRefund</summary>

Gets a credit card refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card refund, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CreditCardRefund|netsuite:Error`

Sample code:

```ballerina
finance:CreditCardRefund creditCardRefund = check financeClient->getCreditCardRefund("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listCreditCardRefunds</summary>

Lists credit card refunds. Each item carries the `id` and `links` of a credit card refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listCreditCardRefunds('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCreditCardRefund</summary>

Creates a credit card refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreditCardRefund</code> | Yes | Fields of the credit card refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createCreditCardRefund({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditCardRefund/647"}
```

</details>

<details>
<summary>updateCreditCardRefund</summary>

Updates the given fields of a credit card refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card refund, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditCardRefund</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateCreditCardRefund("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertCreditCardRefund</summary>

Creates the credit card refund with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the credit card refund, with or without the `eid:` prefix. |
| `payload` | <code>CreditCardRefund</code> | Yes | Fields of the credit card refund. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertCreditCardRefund("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditCardRefund/647"}
```

</details>

<details>
<summary>deleteCreditCardRefund</summary>

Deletes a credit card refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit card refund, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteCreditCardRefund("647");
```

</details>

#### Deposit

<details>
<summary>getDeposit</summary>

Gets a deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Deposit|netsuite:Error`

Sample code:

```ballerina
finance:Deposit deposit = check financeClient->getDeposit("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listDeposits</summary>

Lists deposits. Each item carries the `id` and `links` of a deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listDeposits('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createDeposit</summary>

Creates a deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Deposit</code> | Yes | Fields of the deposit. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createDeposit({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/deposit/647"}
```

</details>

<details>
<summary>updateDeposit</summary>

Updates the given fields of a deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit, or its external ID prefixed with `eid:`. |
| `payload` | <code>Deposit</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateDeposit("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertDeposit</summary>

Creates the deposit with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the deposit, with or without the `eid:` prefix. |
| `payload` | <code>Deposit</code> | Yes | Fields of the deposit. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertDeposit("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/deposit/647"}
```

</details>

<details>
<summary>deleteDeposit</summary>

Deletes a deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteDeposit("647");
```

</details>

#### Expense Category

<details>
<summary>getExpenseCategory</summary>

Gets an expense category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ExpenseCategory|netsuite:Error`

Sample code:

```ballerina
finance:ExpenseCategory expenseCategory = check financeClient->getExpenseCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listExpenseCategories</summary>

Lists expense categories. Each item carries the `id` and `links` of an expense category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listExpenseCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createExpenseCategory</summary>

Creates an expense category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExpenseCategory</code> | Yes | Fields of the expense category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createExpenseCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expenseCategory/647"}
```

</details>

<details>
<summary>updateExpenseCategory</summary>

Updates the given fields of an expense category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense category, or its external ID prefixed with `eid:`. |
| `payload` | <code>ExpenseCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateExpenseCategory("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertExpenseCategory</summary>

Creates the expense category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the expense category, with or without the `eid:` prefix. |
| `payload` | <code>ExpenseCategory</code> | Yes | Fields of the expense category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertExpenseCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/expenseCategory/647"}
```

</details>

<details>
<summary>deleteExpenseCategory</summary>

Deletes an expense category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the expense category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteExpenseCategory("647");
```

</details>

#### Fair Value Formula

<details>
<summary>getFairValueFormula</summary>

Gets a fair value formula.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value formula, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `FairValueFormula|netsuite:Error`

Sample code:

```ballerina
finance:FairValueFormula fairValueFormula = check financeClient->getFairValueFormula("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listFairValueFormulas</summary>

Lists fair value formulas. Each item carries the `id` and `links` of a fair value formula.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listFairValueFormulas('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createFairValueFormula</summary>

Creates a fair value formula.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FairValueFormula</code> | Yes | Fields of the fair value formula. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createFairValueFormula({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fairValueFormula/647"}
```

</details>

<details>
<summary>updateFairValueFormula</summary>

Updates the given fields of a fair value formula.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value formula, or its external ID prefixed with `eid:`. |
| `payload` | <code>FairValueFormula</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateFairValueFormula("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertFairValueFormula</summary>

Creates the fair value formula with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the fair value formula, with or without the `eid:` prefix. |
| `payload` | <code>FairValueFormula</code> | Yes | Fields of the fair value formula. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertFairValueFormula("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fairValueFormula/647"}
```

</details>

<details>
<summary>deleteFairValueFormula</summary>

Deletes a fair value formula.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value formula, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteFairValueFormula("647");
```

</details>

#### Fair Value Price

<details>
<summary>getFairValuePrice</summary>

Gets a fair value price.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value price, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `FairValuePrice|netsuite:Error`

Sample code:

```ballerina
finance:FairValuePrice fairValuePrice = check financeClient->getFairValuePrice("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listFairValuePrices</summary>

Lists fair value prices. Each item carries the `id` and `links` of a fair value price.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listFairValuePrices('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createFairValuePrice</summary>

Creates a fair value price.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FairValuePrice</code> | Yes | Fields of the fair value price. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createFairValuePrice({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fairValuePrice/647"}
```

</details>

<details>
<summary>updateFairValuePrice</summary>

Updates the given fields of a fair value price.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value price, or its external ID prefixed with `eid:`. |
| `payload` | <code>FairValuePrice</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateFairValuePrice("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertFairValuePrice</summary>

Creates the fair value price with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the fair value price, with or without the `eid:` prefix. |
| `payload` | <code>FairValuePrice</code> | Yes | Fields of the fair value price. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertFairValuePrice("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fairValuePrice/647"}
```

</details>

<details>
<summary>deleteFairValuePrice</summary>

Deletes a fair value price.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fair value price, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteFairValuePrice("647");
```

</details>

#### GLNumbering Sequence

<details>
<summary>getGLNumberingSequence</summary>

Gets a GL numbering sequence.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the GL numbering sequence, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `GLNumberingSequence|netsuite:Error`

Sample code:

```ballerina
finance:GLNumberingSequence gLNumberingSequence = check financeClient->getGLNumberingSequence("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listGLNumberingSequences</summary>

Lists GL numbering sequences. Each item carries the `id` and `links` of a GL numbering sequence.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listGLNumberingSequences('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createGLNumberingSequence</summary>

Creates a GL numbering sequence.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GLNumberingSequence</code> | Yes | Fields of the GL numbering sequence. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createGLNumberingSequence({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/gLNumberingSequence/647"}
```

</details>

<details>
<summary>updateGLNumberingSequence</summary>

Updates the given fields of a GL numbering sequence.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the GL numbering sequence, or its external ID prefixed with `eid:`. |
| `payload` | <code>GLNumberingSequence</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateGLNumberingSequence("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertGLNumberingSequence</summary>

Creates the GL numbering sequence with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the GL numbering sequence, with or without the `eid:` prefix. |
| `payload` | <code>GLNumberingSequence</code> | Yes | Fields of the GL numbering sequence. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertGLNumberingSequence("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/gLNumberingSequence/647"}
```

</details>

#### Global Account Mapping

<details>
<summary>getGlobalAccountMapping</summary>

Gets a global account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the global account mapping, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `GlobalAccountMapping|netsuite:Error`

Sample code:

```ballerina
finance:GlobalAccountMapping globalAccountMapping = check financeClient->getGlobalAccountMapping("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listGlobalAccountMappings</summary>

Lists global account mappings. Each item carries the `id` and `links` of a global account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listGlobalAccountMappings('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createGlobalAccountMapping</summary>

Creates a global account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GlobalAccountMapping</code> | Yes | Fields of the global account mapping. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createGlobalAccountMapping({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/globalAccountMapping/647"}
```

</details>

<details>
<summary>updateGlobalAccountMapping</summary>

Updates the given fields of a global account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the global account mapping, or its external ID prefixed with `eid:`. |
| `payload` | <code>GlobalAccountMapping</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateGlobalAccountMapping("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertGlobalAccountMapping</summary>

Creates the global account mapping with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the global account mapping, with or without the `eid:` prefix. |
| `payload` | <code>GlobalAccountMapping</code> | Yes | Fields of the global account mapping. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertGlobalAccountMapping("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/globalAccountMapping/647"}
```

</details>

<details>
<summary>deleteGlobalAccountMapping</summary>

Deletes a global account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the global account mapping, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteGlobalAccountMapping("647");
```

</details>

#### Item Account Mapping

<details>
<summary>getItemAccountMapping</summary>

Gets an item account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item account mapping, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemAccountMapping|netsuite:Error`

Sample code:

```ballerina
finance:ItemAccountMapping itemAccountMapping = check financeClient->getItemAccountMapping("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listItemAccountMappings</summary>

Lists item account mappings. Each item carries the `id` and `links` of an item account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listItemAccountMappings('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createItemAccountMapping</summary>

Creates an item account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemAccountMapping</code> | Yes | Fields of the item account mapping. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createItemAccountMapping({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemAccountMapping/647"}
```

</details>

<details>
<summary>updateItemAccountMapping</summary>

Updates the given fields of an item account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item account mapping, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemAccountMapping</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateItemAccountMapping("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertItemAccountMapping</summary>

Creates the item account mapping with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item account mapping, with or without the `eid:` prefix. |
| `payload` | <code>ItemAccountMapping</code> | Yes | Fields of the item account mapping. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertItemAccountMapping("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemAccountMapping/647"}
```

</details>

<details>
<summary>deleteItemAccountMapping</summary>

Deletes an item account mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item account mapping, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteItemAccountMapping("647");
```

</details>

#### Nexus

<details>
<summary>getNexus</summary>

Gets a nexus.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the nexus, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Nexus|netsuite:Error`

Sample code:

```ballerina
finance:Nexus nexus = check financeClient->getNexus("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listNexuses</summary>

Lists nexuses. Each item carries the `id` and `links` of a nexus.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listNexuses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createNexus</summary>

Creates a nexus.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Nexus</code> | Yes | Fields of the nexus. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createNexus({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nexus/647"}
```

</details>

<details>
<summary>updateNexus</summary>

Updates the given fields of a nexus.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the nexus, or its external ID prefixed with `eid:`. |
| `payload` | <code>Nexus</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateNexus("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertNexus</summary>

Creates the nexus with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the nexus, with or without the `eid:` prefix. |
| `payload` | <code>Nexus</code> | Yes | Fields of the nexus. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertNexus("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nexus/647"}
```

</details>

<details>
<summary>deleteNexus</summary>

Deletes a nexus.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the nexus, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteNexus("647");
```

</details>

#### Sales Tax Item

<details>
<summary>getSalesTaxItem</summary>

Gets a sales tax item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales tax item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesTaxItem|netsuite:Error`

Sample code:

```ballerina
finance:SalesTaxItem salesTaxItem = check financeClient->getSalesTaxItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSalesTaxItems</summary>

Lists sales tax items. Each item carries the `id` and `links` of a sales tax item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listSalesTaxItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSalesTaxItem</summary>

Creates a sales tax item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesTaxItem</code> | Yes | Fields of the sales tax item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createSalesTaxItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesTaxItem/647"}
```

</details>

<details>
<summary>updateSalesTaxItem</summary>

Updates the given fields of a sales tax item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales tax item, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesTaxItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateSalesTaxItem("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSalesTaxItem</summary>

Creates the sales tax item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales tax item, with or without the `eid:` prefix. |
| `payload` | <code>SalesTaxItem</code> | Yes | Fields of the sales tax item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertSalesTaxItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesTaxItem/647"}
```

</details>

<details>
<summary>deleteSalesTaxItem</summary>

Deletes a sales tax item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales tax item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteSalesTaxItem("647");
```

</details>

#### Tax Acct

<details>
<summary>getTaxAcct</summary>

Gets a tax account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax account, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxAcct|netsuite:Error`

Sample code:

```ballerina
finance:TaxAcct taxAcct = check financeClient->getTaxAcct("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxAccts</summary>

Lists tax accounts. Each item carries the `id` and `links` of a tax account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxAccts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTaxAcct</summary>

Creates a tax account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TaxAcct</code> | Yes | Fields of the tax account. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTaxAcct({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxAcct/647"}
```

</details>

<details>
<summary>updateTaxAcct</summary>

Updates the given fields of a tax account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax account, or its external ID prefixed with `eid:`. |
| `payload` | <code>TaxAcct</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTaxAcct("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTaxAcct</summary>

Creates the tax account with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the tax account, with or without the `eid:` prefix. |
| `payload` | <code>TaxAcct</code> | Yes | Fields of the tax account. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTaxAcct("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxAcct/647"}
```

</details>

<details>
<summary>deleteTaxAcct</summary>

Deletes a tax account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax account, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTaxAcct("647");
```

</details>

#### Tax Group

<details>
<summary>getTaxGroup</summary>

Gets a tax group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax group, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxGroup|netsuite:Error`

Sample code:

```ballerina
finance:TaxGroup taxGroup = check financeClient->getTaxGroup("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxGroups</summary>

Lists tax groups. Each item carries the `id` and `links` of a tax group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxGroups('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTaxGroup</summary>

Creates a tax group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TaxGroup</code> | Yes | Fields of the tax group. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTaxGroup({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxGroup/647"}
```

</details>

<details>
<summary>updateTaxGroup</summary>

Updates the given fields of a tax group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax group, or its external ID prefixed with `eid:`. |
| `payload` | <code>TaxGroup</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTaxGroup("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTaxGroup</summary>

Creates the tax group with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the tax group, with or without the `eid:` prefix. |
| `payload` | <code>TaxGroup</code> | Yes | Fields of the tax group. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTaxGroup("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxGroup/647"}
```

</details>

<details>
<summary>deleteTaxGroup</summary>

Deletes a tax group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax group, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTaxGroup("647");
```

</details>

#### Tax Liability Payment

<details>
<summary>getTaxLiabilityPayment</summary>

Gets a tax liability payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax liability payment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxLiabilityPayment|netsuite:Error`

Sample code:

```ballerina
finance:TaxLiabilityPayment taxLiabilityPayment = check financeClient->getTaxLiabilityPayment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxLiabilityPayments</summary>

Lists tax liability payments. Each item carries the `id` and `links` of a tax liability payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxLiabilityPayments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTaxLiabilityPayment</summary>

Creates a tax liability payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TaxLiabilityPayment</code> | Yes | Fields of the tax liability payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTaxLiabilityPayment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxLiabilityPayment/647"}
```

</details>

<details>
<summary>updateTaxLiabilityPayment</summary>

Updates the given fields of a tax liability payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax liability payment, or its external ID prefixed with `eid:`. |
| `payload` | <code>TaxLiabilityPayment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTaxLiabilityPayment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTaxLiabilityPayment</summary>

Creates the tax liability payment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the tax liability payment, with or without the `eid:` prefix. |
| `payload` | <code>TaxLiabilityPayment</code> | Yes | Fields of the tax liability payment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTaxLiabilityPayment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxLiabilityPayment/647"}
```

</details>

<details>
<summary>deleteTaxLiabilityPayment</summary>

Deletes a tax liability payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax liability payment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTaxLiabilityPayment("647");
```

</details>

#### Tax Schedule

<details>
<summary>getTaxSchedule</summary>

Gets a tax schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax schedule, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxSchedule|netsuite:Error`

Sample code:

```ballerina
finance:TaxSchedule taxSchedule = check financeClient->getTaxSchedule("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxSchedules</summary>

Lists tax schedules. Each item carries the `id` and `links` of a tax schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxSchedules('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTaxSchedule</summary>

Creates a tax schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TaxSchedule</code> | Yes | Fields of the tax schedule. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTaxSchedule({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxSchedule/647"}
```

</details>

<details>
<summary>updateTaxSchedule</summary>

Updates the given fields of a tax schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax schedule, or its external ID prefixed with `eid:`. |
| `payload` | <code>TaxSchedule</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTaxSchedule("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTaxSchedule</summary>

Creates the tax schedule with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the tax schedule, with or without the `eid:` prefix. |
| `payload` | <code>TaxSchedule</code> | Yes | Fields of the tax schedule. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTaxSchedule("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxSchedule/647"}
```

</details>

<details>
<summary>deleteTaxSchedule</summary>

Deletes a tax schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax schedule, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTaxSchedule("647");
```

</details>

#### Tax Type

<details>
<summary>getTaxType</summary>

Gets a tax type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TaxType|netsuite:Error`

Sample code:

```ballerina
finance:TaxType taxType = check financeClient->getTaxType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTaxTypes</summary>

Lists tax types. Each item carries the `id` and `links` of a tax type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTaxTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTaxType</summary>

Creates a tax type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TaxType</code> | Yes | Fields of the tax type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTaxType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxType/647"}
```

</details>

<details>
<summary>updateTaxType</summary>

Updates the given fields of a tax type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax type, or its external ID prefixed with `eid:`. |
| `payload` | <code>TaxType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTaxType("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTaxType</summary>

Creates the tax type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the tax type, with or without the `eid:` prefix. |
| `payload` | <code>TaxType</code> | Yes | Fields of the tax type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTaxType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/taxType/647"}
```

</details>

<details>
<summary>deleteTaxType</summary>

Deletes a tax type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the tax type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTaxType("647");
```

</details>

#### Term

<details>
<summary>getTerm</summary>

Gets a payment term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment term, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Term|netsuite:Error`

Sample code:

```ballerina
finance:Term term = check financeClient->getTerm("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listTerms</summary>

Lists payment terms. Each item carries the `id` and `links` of a payment term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listTerms('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createTerm</summary>

Creates a payment term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Term</code> | Yes | Fields of the payment term. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createTerm({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/term/647"}
```

</details>

<details>
<summary>updateTerm</summary>

Updates the given fields of a payment term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment term, or its external ID prefixed with `eid:`. |
| `payload` | <code>Term</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateTerm("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertTerm</summary>

Creates the payment term with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment term, with or without the `eid:` prefix. |
| `payload` | <code>Term</code> | Yes | Fields of the payment term. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertTerm("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/term/647"}
```

</details>

<details>
<summary>deleteTerm</summary>

Deletes a payment term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment term, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteTerm("647");
```

</details>

#### Payment Method

<details>
<summary>getPaymentMethod</summary>

Gets a payment method.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment method, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentMethod|netsuite:Error`

Sample code:

```ballerina
finance:PaymentMethod paymentMethod = check financeClient->getPaymentMethod("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentMethods</summary>

Lists payment methods. Each item carries the `id` and `links` of a payment method.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPaymentMethods('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentMethod</summary>

Creates a payment method.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentMethod</code> | Yes | Fields of the payment method. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createPaymentMethod({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentMethod/647"}
```

</details>

<details>
<summary>updatePaymentMethod</summary>

Updates the given fields of a payment method.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment method, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentMethod</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePaymentMethod("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentMethod</summary>

Creates the payment method with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment method, with or without the `eid:` prefix. |
| `payload` | <code>PaymentMethod</code> | Yes | Fields of the payment method. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPaymentMethod("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentMethod/647"}
```

</details>

<details>
<summary>deletePaymentMethod</summary>

Deletes a payment method.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment method, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deletePaymentMethod("647");
```

</details>

#### Payment Adjustment

<details>
<summary>getPaymentAdjustment</summary>

Gets a payment adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment adjustment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentAdjustment|netsuite:Error`

Sample code:

```ballerina
finance:PaymentAdjustment paymentAdjustment = check financeClient->getPaymentAdjustment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentAdjustments</summary>

Lists payment adjustments. Each item carries the `id` and `links` of a payment adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPaymentAdjustments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentAdjustment</summary>

Creates a payment adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentAdjustment</code> | Yes | Fields of the payment adjustment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createPaymentAdjustment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentAdjustment/647"}
```

</details>

<details>
<summary>updatePaymentAdjustment</summary>

Updates the given fields of a payment adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment adjustment, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentAdjustment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePaymentAdjustment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentAdjustment</summary>

Creates the payment adjustment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment adjustment, with or without the `eid:` prefix. |
| `payload` | <code>PaymentAdjustment</code> | Yes | Fields of the payment adjustment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPaymentAdjustment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentAdjustment/647"}
```

</details>

<details>
<summary>deletePaymentAdjustment</summary>

Deletes a payment adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment adjustment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deletePaymentAdjustment("647");
```

</details>

#### Payment Card

<details>
<summary>getPaymentCard</summary>

Gets a payment card.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentCard|netsuite:Error`

Sample code:

```ballerina
finance:PaymentCard paymentCard = check financeClient->getPaymentCard("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentCards</summary>

Lists payment cards. Each item carries the `id` and `links` of a payment card.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPaymentCards('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentCard</summary>

Creates a payment card.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentCard</code> | Yes | Fields of the payment card. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createPaymentCard({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentCard/647"}
```

</details>

<details>
<summary>updatePaymentCard</summary>

Updates the given fields of a payment card.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentCard</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePaymentCard("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentCard</summary>

Creates the payment card with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment card, with or without the `eid:` prefix. |
| `payload` | <code>PaymentCard</code> | Yes | Fields of the payment card. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPaymentCard("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentCard/647"}
```

</details>

<details>
<summary>deletePaymentCard</summary>

Deletes a payment card.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deletePaymentCard("647");
```

</details>

#### Payment Card Token

<details>
<summary>getPaymentCardToken</summary>

Gets a payment card token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card token, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentCardToken|netsuite:Error`

Sample code:

```ballerina
finance:PaymentCardToken paymentCardToken = check financeClient->getPaymentCardToken("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentCardTokens</summary>

Lists payment card tokens. Each item carries the `id` and `links` of a payment card token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPaymentCardTokens('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentCardToken</summary>

Creates a payment card token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentCardToken</code> | Yes | Fields of the payment card token. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createPaymentCardToken({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentCardToken/647"}
```

</details>

<details>
<summary>updatePaymentCardToken</summary>

Updates the given fields of a payment card token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card token, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentCardToken</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePaymentCardToken("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentCardToken</summary>

Creates the payment card token with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment card token, with or without the `eid:` prefix. |
| `payload` | <code>PaymentCardToken</code> | Yes | Fields of the payment card token. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPaymentCardToken("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentCardToken/647"}
```

</details>

<details>
<summary>deletePaymentCardToken</summary>

Deletes a payment card token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment card token, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deletePaymentCardToken("647");
```

</details>

#### Payment Token Type

<details>
<summary>getPaymentTokenType</summary>

Gets a payment token type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment token type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentTokenType|netsuite:Error`

Sample code:

```ballerina
finance:PaymentTokenType paymentTokenType = check financeClient->getPaymentTokenType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentTokenTypes</summary>

Lists payment token types. Each item carries the `id` and `links` of a payment token type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listPaymentTokenTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentTokenType</summary>

Creates a payment token type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentTokenType</code> | Yes | Fields of the payment token type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createPaymentTokenType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentTokenType/647"}
```

</details>

<details>
<summary>updatePaymentTokenType</summary>

Updates the given fields of a payment token type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment token type, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentTokenType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updatePaymentTokenType("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentTokenType</summary>

Creates the payment token type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment token type, with or without the `eid:` prefix. |
| `payload` | <code>PaymentTokenType</code> | Yes | Fields of the payment token type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertPaymentTokenType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentTokenType/647"}
```

</details>

<details>
<summary>deletePaymentTokenType</summary>

Deletes a payment token type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment token type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deletePaymentTokenType("647");
```

</details>

#### General Token

<details>
<summary>getGeneralToken</summary>

Gets a general token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the general token, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `GeneralToken|netsuite:Error`

Sample code:

```ballerina
finance:GeneralToken generalToken = check financeClient->getGeneralToken("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listGeneralTokens</summary>

Lists general tokens. Each item carries the `id` and `links` of a general token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listGeneralTokens('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createGeneralToken</summary>

Creates a general token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GeneralToken</code> | Yes | Fields of the general token. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createGeneralToken({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/generalToken/647"}
```

</details>

<details>
<summary>updateGeneralToken</summary>

Updates the given fields of a general token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the general token, or its external ID prefixed with `eid:`. |
| `payload` | <code>GeneralToken</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateGeneralToken("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertGeneralToken</summary>

Creates the general token with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the general token, with or without the `eid:` prefix. |
| `payload` | <code>GeneralToken</code> | Yes | Fields of the general token. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertGeneralToken("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/generalToken/647"}
```

</details>

<details>
<summary>deleteGeneralToken</summary>

Deletes a general token.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the general token, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteGeneralToken("647");
```

</details>

#### Automated Clearing House

<details>
<summary>getAutomatedClearingHouse</summary>

Gets an automated clearing house (ACH) record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the automated clearing house (ACH) record, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AutomatedClearingHouse|netsuite:Error`

Sample code:

```ballerina
finance:AutomatedClearingHouse automatedClearingHouse = check financeClient->getAutomatedClearingHouse("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listAutomatedClearingHouses</summary>

Lists automated clearing house (ACH) records. Each item carries the `id` and `links` of an automated clearing house (ACH) record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listAutomatedClearingHouses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createAutomatedClearingHouse</summary>

Creates an automated clearing house (ACH) record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AutomatedClearingHouse</code> | Yes | Fields of the automated clearing house (ACH) record. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createAutomatedClearingHouse({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/automatedClearingHouse/647"}
```

</details>

<details>
<summary>updateAutomatedClearingHouse</summary>

Updates the given fields of an automated clearing house (ACH) record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the automated clearing house (ACH) record, or its external ID prefixed with `eid:`. |
| `payload` | <code>AutomatedClearingHouse</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateAutomatedClearingHouse("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertAutomatedClearingHouse</summary>

Creates the automated clearing house (ACH) record with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the automated clearing house (ACH) record, with or without the `eid:` prefix. |
| `payload` | <code>AutomatedClearingHouse</code> | Yes | Fields of the automated clearing house (ACH) record. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertAutomatedClearingHouse("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/automatedClearingHouse/647"}
```

</details>

<details>
<summary>deleteAutomatedClearingHouse</summary>

Deletes an automated clearing house (ACH) record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the automated clearing house (ACH) record, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteAutomatedClearingHouse("647");
```

</details>

#### Digital Wallet Configuration

<details>
<summary>getDigitalWalletConfiguration</summary>

Gets a digital wallet configuration.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the digital wallet configuration, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `DigitalWalletConfiguration|netsuite:Error`

Sample code:

```ballerina
finance:DigitalWalletConfiguration digitalWalletConfiguration = check financeClient->getDigitalWalletConfiguration("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listDigitalWalletConfigurations</summary>

Lists digital wallet configurations. Each item carries the `id` and `links` of a digital wallet configuration.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listDigitalWalletConfigurations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createDigitalWalletConfiguration</summary>

Creates a digital wallet configuration.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DigitalWalletConfiguration</code> | Yes | Fields of the digital wallet configuration. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createDigitalWalletConfiguration({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/digitalWalletConfiguration/647"}
```

</details>

<details>
<summary>updateDigitalWalletConfiguration</summary>

Updates the given fields of a digital wallet configuration.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the digital wallet configuration, or its external ID prefixed with `eid:`. |
| `payload` | <code>DigitalWalletConfiguration</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateDigitalWalletConfiguration("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertDigitalWalletConfiguration</summary>

Creates the digital wallet configuration with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the digital wallet configuration, with or without the `eid:` prefix. |
| `payload` | <code>DigitalWalletConfiguration</code> | Yes | Fields of the digital wallet configuration. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertDigitalWalletConfiguration("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/digitalWalletConfiguration/647"}
```

</details>

<details>
<summary>deleteDigitalWalletConfiguration</summary>

Deletes a digital wallet configuration.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the digital wallet configuration, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteDigitalWalletConfiguration("647");
```

</details>

#### Rev Rec Field Mapping

<details>
<summary>getRevRecFieldMapping</summary>

Gets a revenue recognition field mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition field mapping, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `RevRecFieldMapping|netsuite:Error`

Sample code:

```ballerina
finance:RevRecFieldMapping revRecFieldMapping = check financeClient->getRevRecFieldMapping("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listRevRecFieldMappings</summary>

Lists revenue recognition field mappings. Each item carries the `id` and `links` of a revenue recognition field mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listRevRecFieldMappings('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createRevRecFieldMapping</summary>

Creates a revenue recognition field mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RevRecFieldMapping</code> | Yes | Fields of the revenue recognition field mapping. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createRevRecFieldMapping({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecFieldMapping/647"}
```

</details>

<details>
<summary>updateRevRecFieldMapping</summary>

Updates the given fields of a revenue recognition field mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition field mapping, or its external ID prefixed with `eid:`. |
| `payload` | <code>RevRecFieldMapping</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateRevRecFieldMapping("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertRevRecFieldMapping</summary>

Creates the revenue recognition field mapping with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the revenue recognition field mapping, with or without the `eid:` prefix. |
| `payload` | <code>RevRecFieldMapping</code> | Yes | Fields of the revenue recognition field mapping. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertRevRecFieldMapping("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecFieldMapping/647"}
```

</details>

<details>
<summary>deleteRevRecFieldMapping</summary>

Deletes a revenue recognition field mapping.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition field mapping, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteRevRecFieldMapping("647");
```

</details>

#### Rev Rec Schedule

<details>
<summary>getRevRecSchedule</summary>

Gets a revenue recognition schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition schedule, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `RevRecSchedule|netsuite:Error`

Sample code:

```ballerina
finance:RevRecSchedule revRecSchedule = check financeClient->getRevRecSchedule("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listRevRecSchedules</summary>

Lists revenue recognition schedules. Each item carries the `id` and `links` of a revenue recognition schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listRevRecSchedules('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createRevRecSchedule</summary>

Creates a revenue recognition schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RevRecSchedule</code> | Yes | Fields of the revenue recognition schedule. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createRevRecSchedule({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecSchedule/647"}
```

</details>

<details>
<summary>updateRevRecSchedule</summary>

Updates the given fields of a revenue recognition schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition schedule, or its external ID prefixed with `eid:`. |
| `payload` | <code>RevRecSchedule</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateRevRecSchedule("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertRevRecSchedule</summary>

Creates the revenue recognition schedule with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the revenue recognition schedule, with or without the `eid:` prefix. |
| `payload` | <code>RevRecSchedule</code> | Yes | Fields of the revenue recognition schedule. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertRevRecSchedule("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecSchedule/647"}
```

</details>

#### Rev Rec Template

<details>
<summary>getRevRecTemplate</summary>

Gets a revenue recognition template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition template, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `RevRecTemplate|netsuite:Error`

Sample code:

```ballerina
finance:RevRecTemplate revRecTemplate = check financeClient->getRevRecTemplate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listRevRecTemplates</summary>

Lists revenue recognition templates. Each item carries the `id` and `links` of a revenue recognition template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listRevRecTemplates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createRevRecTemplate</summary>

Creates a revenue recognition template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RevRecTemplate</code> | Yes | Fields of the revenue recognition template. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createRevRecTemplate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecTemplate/647"}
```

</details>

<details>
<summary>updateRevRecTemplate</summary>

Updates the given fields of a revenue recognition template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition template, or its external ID prefixed with `eid:`. |
| `payload` | <code>RevRecTemplate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateRevRecTemplate("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertRevRecTemplate</summary>

Creates the revenue recognition template with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the revenue recognition template, with or without the `eid:` prefix. |
| `payload` | <code>RevRecTemplate</code> | Yes | Fields of the revenue recognition template. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertRevRecTemplate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/revRecTemplate/647"}
```

</details>

<details>
<summary>deleteRevRecTemplate</summary>

Deletes a revenue recognition template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the revenue recognition template, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteRevRecTemplate("647");
```

</details>

#### Other Name

<details>
<summary>getOtherName</summary>

Gets an other name record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name record, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `OtherName|netsuite:Error`

Sample code:

```ballerina
finance:OtherName otherName = check financeClient->getOtherName("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listOtherNames</summary>

Lists other name records. Each item carries the `id` and `links` of an other name record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listOtherNames('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createOtherName</summary>

Creates an other name record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OtherName</code> | Yes | Fields of the other name record. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createOtherName({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherName/647"}
```

</details>

<details>
<summary>updateOtherName</summary>

Updates the given fields of an other name record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name record, or its external ID prefixed with `eid:`. |
| `payload` | <code>OtherName</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateOtherName("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertOtherName</summary>

Creates the other name record with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the other name record, with or without the `eid:` prefix. |
| `payload` | <code>OtherName</code> | Yes | Fields of the other name record. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertOtherName("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherName/647"}
```

</details>

<details>
<summary>deleteOtherName</summary>

Deletes an other name record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name record, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteOtherName("647");
```

</details>

#### Other Name Category

<details>
<summary>getOtherNameCategory</summary>

Gets an other name category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `OtherNameCategory|netsuite:Error`

Sample code:

```ballerina
finance:OtherNameCategory otherNameCategory = check financeClient->getOtherNameCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listOtherNameCategories</summary>

Lists other name categories. Each item carries the `id` and `links` of an other name category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check financeClient->listOtherNameCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createOtherNameCategory</summary>

Creates an other name category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OtherNameCategory</code> | Yes | Fields of the other name category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check financeClient->createOtherNameCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherNameCategory/647"}
```

</details>

<details>
<summary>updateOtherNameCategory</summary>

Updates the given fields of an other name category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name category, or its external ID prefixed with `eid:`. |
| `payload` | <code>OtherNameCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->updateOtherNameCategory("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertOtherNameCategory</summary>

Creates the other name category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the other name category, with or without the `eid:` prefix. |
| `payload` | <code>OtherNameCategory</code> | Yes | Fields of the other name category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check financeClient->upsertOtherNameCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherNameCategory/647"}
```

</details>

<details>
<summary>deleteOtherNameCategory</summary>

Deletes an other name category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other name category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check financeClient->deleteOtherNameCategory("647");
```

</details>
