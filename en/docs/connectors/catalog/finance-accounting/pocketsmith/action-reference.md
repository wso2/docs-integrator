---
connector: true
connector_name: "pocketsmith"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Pocketsmith connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with PocketSmith API resources including users, accounts, transactions, categories, budgets, attachments, and more. |

---

## Client

The `Client` connects to the PocketSmith API and provides operations to manage users, institutions, accounts, transactions, categories, budgets, events, attachments, labels, saved searches, currencies, and time zones.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Authentication configuration. Use `ApiKeysConfig` with `xDeveloperKey` for a developer key, `OAuth2RefreshTokenGrantConfig` for OAuth 2.0, or `http:BearerTokenConfig` for a bearer token. |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client. |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol. |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol. |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection. |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header. |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection. |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling. |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations. |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header. |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the circuit breaker. |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying. |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies. |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits. |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options. |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options. |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration. |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package. |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types. |

**ApiKeysConfig** (used as `auth` for developer key authentication)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `xDeveloperKey` | <code>string</code> | Required | A PocketSmith developer key. Issue one from your PocketSmith account settings; rotate regularly. |

### Initializing the client

```ballerina
import ballerinax/pocketsmith;

pocketsmith:ConnectionConfig config = {
    auth: {xDeveloperKey: "<DEVELOPER_KEY>"}
};
pocketsmith:Client pocketsmithClient = check new (config);
```

### Operations

#### Users

<details>
<summary>getAuthorisedUser</summary>

<div>

Retrieves the user associated with the current authentication credentials.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `User|error`

**Sample code:**

```ballerina
pocketsmith:User user = check pocketsmithClient->getAuthorisedUser();
```

**Sample response:**

```json
{
  "id": 42,
  "login": "jsmith",
  "email": "jsmith@example.com",
  "name": "John Smith",
  "base_currency_code": "USD",
  "time_zone": "Pacific Time (US & Canada)",
  "week_start_day": 0,
  "beta_user": false,
  "always_show_base_currency": false,
  "using_multiple_currencies": false,
  "available_accounts": 5,
  "available_budgets": 3,
  "is_reviewing_transactions": true,
  "forecast_start_date": "2026-12-01",
  "forecast_end_date": "2027-12-01",
  "forecast_defer_recalculate": false,
  "forecast_needs_recalculate": false,
  "forecast_last_updated_at": "2026-12-09T22:00:00Z",
  "forecast_last_accessed_at": "2026-12-10T08:00:00Z",
  "last_logged_in_at": "2026-12-10T09:00:00Z",
  "last_activity_at": "2026-12-10T09:30:00Z",
  "created_at": "2020-01-15T10:00:00Z",
  "updated_at": "2026-12-01T08:00:00Z"
}
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Retrieves a user by their unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `User|error`

**Sample code:**

```ballerina
pocketsmith:User user = check pocketsmithClient->getUser(42);
```

**Sample response:**

```json
{
  "id": 42,
  "login": "jsmith",
  "email": "jsmith@example.com",
  "name": "John Smith",
  "base_currency_code": "USD",
  "time_zone": "Pacific Time (US & Canada)",
  "week_start_day": 0,
  "available_accounts": 5,
  "available_budgets": 3,
  "created_at": "2020-01-15T10:00:00Z",
  "updated_at": "2026-12-01T08:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateUser</summary>

<div>

Updates settings for a user identified by their unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>UpdateUserRequest</code> | Yes | User settings to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `User|error`

**Sample code:**

```ballerina
pocketsmith:User updated = check pocketsmithClient->updateUser(42, {name: "Jane Smith", timeZone: "Auckland"});
```

**Sample response:**

```json
{
  "id": 42,
  "login": "jsmith",
  "email": "jsmith@example.com",
  "name": "Jane Smith",
  "base_currency_code": "USD",
  "time_zone": "Auckland",
  "week_start_day": 0,
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

#### Institutions

<details>
<summary>listUserInstitutions</summary>

<div>

Lists all institutions belonging to a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Institution[]|error`

**Sample code:**

```ballerina
pocketsmith:Institution[] institutions = check pocketsmithClient->listUserInstitutions(42);
```

**Sample response:**

```json
[
  {
    "id": 101,
    "title": "Big Bank",
    "currency_code": "USD",
    "created_at": "2021-03-01T00:00:00Z",
    "updated_at": "2026-11-15T00:00:00Z"
  },
  {
    "id": 102,
    "title": "Credit Union",
    "currency_code": "USD",
    "created_at": "2022-06-01T00:00:00Z",
    "updated_at": "2026-10-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createUserInstitution</summary>

<div>

Creates a new institution for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>CreateInstitutionRequest</code> | Yes | Details of the institution to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Institution|error`

**Sample code:**

```ballerina
pocketsmith:Institution institution = check pocketsmithClient->createUserInstitution(42, {title: "New Bank", currencyCode: "USD"});
```

**Sample response:**

```json
{
  "id": 103,
  "title": "New Bank",
  "currency_code": "USD",
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getInstitution</summary>

<div>

Retrieves an institution by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the institution. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Institution|error`

**Sample code:**

```ballerina
pocketsmith:Institution institution = check pocketsmithClient->getInstitution(101);
```

**Sample response:**

```json
{
  "id": 101,
  "title": "Big Bank",
  "currency_code": "USD",
  "created_at": "2021-03-01T00:00:00Z",
  "updated_at": "2026-11-15T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateInstitution</summary>

<div>

Updates an institution's details by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the institution. |
| `payload` | <code>UpdateInstitutionRequest</code> | Yes | Institution details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Institution|error`

**Sample code:**

```ballerina
pocketsmith:Institution institution = check pocketsmithClient->updateInstitution(101, {title: "Big Bank Renamed"});
```

**Sample response:**

```json
{
  "id": 101,
  "title": "Big Bank Renamed",
  "currency_code": "USD",
  "created_at": "2021-03-01T00:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteInstitution</summary>

<div>

Deletes an institution. Optionally merges the institution's accounts into another institution before deletion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the institution. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `mergeIntoInstitutionId` | <code>int</code> | No | The unique identifier of the institution to merge into before deleting. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteInstitution(101);
```

</div>
</details>

#### Accounts

<details>
<summary>listUserAccounts</summary>

<div>

Lists all accounts belonging to a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account[]|error`

**Sample code:**

```ballerina
pocketsmith:Account[] accounts = check pocketsmithClient->listUserAccounts(42);
```

**Sample response:**

```json
[
  {
    "id": 201,
    "title": "Checking Account",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 2500.00,
    "current_balance_in_base_currency": 2500.00,
    "current_balance_date": "2026-12-10",
    "is_net_worth": true,
    "created_at": "2021-01-01T00:00:00Z",
    "updated_at": "2026-12-10T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>updateUserAccountsOrder</summary>

<div>

Updates the display order of accounts for a user by supplying the accounts in their new desired order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>UpdateAccountsOrderRequest</code> | Yes | Accounts listed in their new display order. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account[]|error`

**Sample code:**

```ballerina
pocketsmith:Account[] accounts = check pocketsmithClient->updateUserAccountsOrder(42, {accounts: [{id: 202}, {id: 201}]});
```

**Sample response:**

```json
[
  {
    "id": 202,
    "title": "Savings Account",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 10000.00,
    "is_net_worth": true
  },
  {
    "id": 201,
    "title": "Checking Account",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 2500.00,
    "is_net_worth": true
  }
]
```

</div>
</details>

<details>
<summary>createUserAccount</summary>

<div>

Creates a new account for a user within an institution.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>CreateAccountRequest</code> | Yes | Details of the account to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
pocketsmith:Account account = check pocketsmithClient->createUserAccount(42, {title: "Travel Fund", 'type: "bank", currencyCode: "USD", institutionId: 101});
```

**Sample response:**

```json
{
  "id": 203,
  "title": "Travel Fund",
  "type": "bank",
  "currency_code": "USD",
  "current_balance": 0.00,
  "is_net_worth": true,
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getAccount</summary>

<div>

Retrieves an account by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the account. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
pocketsmith:Account account = check pocketsmithClient->getAccount(201);
```

**Sample response:**

```json
{
  "id": 201,
  "title": "Checking Account",
  "type": "bank",
  "currency_code": "USD",
  "current_balance": 2500.00,
  "current_balance_in_base_currency": 2500.00,
  "current_balance_date": "2026-12-10",
  "is_net_worth": true,
  "created_at": "2021-01-01T00:00:00Z",
  "updated_at": "2026-12-10T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateAccount</summary>

<div>

Updates an account's details by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the account. |
| `payload` | <code>UpdateAccountRequest</code> | Yes | Account details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
pocketsmith:Account account = check pocketsmithClient->updateAccount(201, {title: "Main Checking"});
```

**Sample response:**

```json
{
  "id": 201,
  "title": "Main Checking",
  "type": "bank",
  "currency_code": "USD",
  "current_balance": 2500.00,
  "is_net_worth": true,
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteAccount</summary>

<div>

Deletes an account by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the account. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteAccount(201);
```

</div>
</details>

<details>
<summary>listInstitutionAccounts</summary>

<div>

Lists all accounts belonging to an institution.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the institution. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Account[]|error`

**Sample code:**

```ballerina
pocketsmith:Account[] accounts = check pocketsmithClient->listInstitutionAccounts(101);
```

**Sample response:**

```json
[
  {
    "id": 201,
    "title": "Checking Account",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 2500.00,
    "is_net_worth": true
  },
  {
    "id": 202,
    "title": "Savings Account",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 10000.00,
    "is_net_worth": true
  }
]
```

</div>
</details>

#### Transaction Accounts

<details>
<summary>listUserTransactionAccounts</summary>

<div>

Lists all transaction accounts belonging to a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `TransactionAccount[]|error`

**Sample code:**

```ballerina
pocketsmith:TransactionAccount[] txnAccounts = check pocketsmithClient->listUserTransactionAccounts(42);
```

**Sample response:**

```json
[
  {
    "id": 301,
    "name": "Main Checking",
    "type": "bank",
    "currency_code": "USD",
    "current_balance": 2500.00,
    "current_balance_in_base_currency": 2500.00,
    "current_balance_date": "2026-12-10",
    "starting_balance": 0.00,
    "starting_balance_date": "2021-01-01",
    "created_at": "2021-01-01T00:00:00Z",
    "updated_at": "2026-12-10T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>getTransactionAccount</summary>

<div>

Retrieves a transaction account by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction account. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `TransactionAccount|error`

**Sample code:**

```ballerina
pocketsmith:TransactionAccount txnAccount = check pocketsmithClient->getTransactionAccount(301);
```

**Sample response:**

```json
{
  "id": 301,
  "name": "Main Checking",
  "type": "bank",
  "currency_code": "USD",
  "current_balance": 2500.00,
  "current_balance_in_base_currency": 2500.00,
  "current_balance_date": "2026-12-10",
  "starting_balance": 0.00,
  "starting_balance_date": "2021-01-01",
  "created_at": "2021-01-01T00:00:00Z",
  "updated_at": "2026-12-10T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateTransactionAccount</summary>

<div>

Updates a transaction account's starting balance, starting balance date, or institution.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction account. |
| `payload` | <code>UpdateTransactionAccountRequest</code> | Yes | Transaction account details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `TransactionAccount|error`

**Sample code:**

```ballerina
pocketsmith:TransactionAccount txnAccount = check pocketsmithClient->updateTransactionAccount(301, {startingBalance: 100.00, startingBalanceDate: "2021-01-01"});
```

**Sample response:**

```json
{
  "id": 301,
  "name": "Main Checking",
  "type": "bank",
  "currency_code": "USD",
  "current_balance": 2500.00,
  "starting_balance": 100.00,
  "starting_balance_date": "2021-01-01",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

#### Transactions

<details>
<summary>listUserTransactions</summary>

<div>

Lists transactions for a user, with optional filtering by date range, type, review status, keyword, and page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | No | Limit to transactions on or after this date. Required if `endDate` is provided. Defaults to the furthest date allowed by the subscription. |
| `endDate` | <code>string</code> | No | Limit to transactions on or before this date. Required if `startDate` is provided. Defaults to today. |
| `type` | <code>"debit"&#124;"credit"</code> | No | Limit to transactions of this type. |
| `needsReview` | <code>int</code> | No | Limit to transactions that need to be reviewed (pass `1` to filter). |
| `search` | <code>string</code> | No | Limit to transactions matching a keyword. Matched against amount, account name, payee, category, note, labels, and ISO 8601 date. |
| `uncategorised` | <code>int</code> | No | Limit to uncategorised transactions (pass `1` to filter). |
| `updatedSince` | <code>string</code> | No | Limit to transactions updated since an ISO 8601 timestamp. |
| `page` | <code>int</code> | No | Choose a particular page of the results. |

**Returns:** `Transaction[]|error`

**Sample code:**

```ballerina
pocketsmith:Transaction[] transactions = check pocketsmithClient->listUserTransactions(42, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": 5001,
    "date": "2026-12-05",
    "payee": "Coffee Shop",
    "amount": -4.50,
    "type": "debit",
    "status": "posted",
    "needs_review": false,
    "is_transfer": false,
    "closing_balance": 2495.50,
    "amount_in_base_currency": -4.50,
    "created_at": "2026-12-05T08:30:00Z",
    "updated_at": "2026-12-05T08:30:00Z",
    "category": {
      "id": 10,
      "title": "Dining"
    }
  }
]
```

</div>
</details>

<details>
<summary>listAccountTransactions</summary>

<div>

Lists transactions for a specific account, with optional filtering by date range, type, review status, keyword, and page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the account. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | No | Limit to transactions on or after this date. |
| `endDate` | <code>string</code> | No | Limit to transactions on or before this date. |
| `type` | <code>"debit"&#124;"credit"</code> | No | Limit to transactions of this type. |
| `needsReview` | <code>int</code> | No | Limit to transactions that need to be reviewed. |
| `search` | <code>string</code> | No | Limit to transactions matching a keyword. |
| `uncategorised` | <code>int</code> | No | Limit to uncategorised transactions. |
| `updatedSince` | <code>string</code> | No | Limit to transactions updated since an ISO 8601 timestamp. |
| `page` | <code>int</code> | No | Choose a particular page of the results. |

**Returns:** `Transaction[]|error`

**Sample code:**

```ballerina
pocketsmith:Transaction[] transactions = check pocketsmithClient->listAccountTransactions(201, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": 5001,
    "date": "2026-12-05",
    "payee": "Coffee Shop",
    "amount": -4.50,
    "type": "debit",
    "status": "posted",
    "needs_review": false,
    "is_transfer": false,
    "closing_balance": 2495.50
  }
]
```

</div>
</details>

<details>
<summary>listCategoryTransactions</summary>

<div>

Lists transactions belonging to one or more categories identified by a comma-separated list of category IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | A comma-separated list of category IDs. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | No | Limit to transactions on or after this date. |
| `endDate` | <code>string</code> | No | Limit to transactions on or before this date. |
| `type` | <code>"debit"&#124;"credit"</code> | No | Limit to transactions of this type. |
| `needsReview` | <code>int</code> | No | Limit to transactions that need to be reviewed. |
| `search` | <code>string</code> | No | Limit to transactions matching a keyword. |
| `uncategorised` | <code>int</code> | No | Limit to uncategorised transactions. |
| `updatedSince` | <code>string</code> | No | Limit to transactions updated since an ISO 8601 timestamp. |
| `page` | <code>int</code> | No | Choose a particular page of the results. |

**Returns:** `Transaction[]|error`

**Sample code:**

```ballerina
pocketsmith:Transaction[] transactions = check pocketsmithClient->listCategoryTransactions("10,11", startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": 5002,
    "date": "2026-12-07",
    "payee": "Grocery Store",
    "amount": -85.00,
    "type": "debit",
    "status": "posted",
    "needs_review": false,
    "category": {
      "id": 11,
      "title": "Groceries"
    }
  }
]
```

</div>
</details>

<details>
<summary>listTransactionAccountTransactions</summary>

<div>

Lists transactions for a specific transaction account, with optional filtering by date range, type, review status, keyword, and page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction account. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | No | Limit to transactions on or after this date. |
| `endDate` | <code>string</code> | No | Limit to transactions on or before this date. |
| `type` | <code>"debit"&#124;"credit"</code> | No | Limit to transactions of this type. |
| `needsReview` | <code>int</code> | No | Limit to transactions that need to be reviewed. |
| `search` | <code>string</code> | No | Limit to transactions matching a keyword. |
| `uncategorised` | <code>int</code> | No | Limit to uncategorised transactions. |
| `updatedSince` | <code>string</code> | No | Limit to transactions updated since an ISO 8601 timestamp. |
| `page` | <code>int</code> | No | Choose a particular page of the results. |

**Returns:** `Transaction[]|error`

**Sample code:**

```ballerina
pocketsmith:Transaction[] transactions = check pocketsmithClient->listTransactionAccountTransactions(301, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": 5003,
    "date": "2026-12-08",
    "payee": "Gas Station",
    "amount": -55.00,
    "type": "debit",
    "status": "posted",
    "needs_review": false
  }
]
```

</div>
</details>

<details>
<summary>createTransactionAccountTransaction</summary>

<div>

Creates a new transaction within a specific transaction account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction account. |
| `payload` | <code>CreateTransactionRequest</code> | Yes | Details of the transaction to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
pocketsmith:Transaction txn = check pocketsmithClient->createTransactionAccountTransaction(301, {payee: "Coffee Shop", date: "2026-12-10", amount: -4.50d});
```

**Sample response:**

```json
{
  "id": 5010,
  "date": "2026-12-10",
  "payee": "Coffee Shop",
  "amount": -4.50,
  "type": "debit",
  "status": "posted",
  "needs_review": true,
  "is_transfer": false,
  "closing_balance": 2491.00,
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getTransaction</summary>

<div>

Retrieves a transaction by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
pocketsmith:Transaction txn = check pocketsmithClient->getTransaction(5001);
```

**Sample response:**

```json
{
  "id": 5001,
  "date": "2026-12-05",
  "payee": "Coffee Shop",
  "original_payee": "COFFEE SHOP LLC",
  "amount": -4.50,
  "amount_in_base_currency": -4.50,
  "type": "debit",
  "status": "posted",
  "needs_review": false,
  "is_transfer": false,
  "closing_balance": 2495.50,
  "note": null,
  "memo": null,
  "labels": [],
  "created_at": "2026-12-05T08:30:00Z",
  "updated_at": "2026-12-05T08:30:00Z",
  "category": {
    "id": 10,
    "title": "Dining"
  }
}
```

</div>
</details>

<details>
<summary>updateTransaction</summary>

<div>

Updates a transaction's details. When a `splits` array is provided in the payload, the transaction is split into multiple transactions; the response then includes both the updated transaction and the new split transactions. Without splits, the response is a single updated `Transaction`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `payload` | <code>UpdateTransactionRequest</code> | Yes | Transaction details to update, optionally with splits. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `UpdateTransactionResponse|error`

**Sample code:**

```ballerina
pocketsmith:UpdateTransactionResponse result = check pocketsmithClient->updateTransaction(5001, {categoryId: 10, needsReview: false});
```

**Sample response:**

```json
{
  "id": 5001,
  "date": "2026-12-05",
  "payee": "Coffee Shop",
  "amount": -4.50,
  "type": "debit",
  "status": "posted",
  "needs_review": false,
  "category": {
    "id": 10,
    "title": "Dining"
  },
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteTransaction</summary>

<div>

Deletes a transaction by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteTransaction(5001);
```

</div>
</details>

#### Categories

<details>
<summary>listUserCategories</summary>

<div>

Lists all categories for a user, including their child categories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Category[]|error`

**Sample code:**

```ballerina
pocketsmith:Category[] categories = check pocketsmithClient->listUserCategories(42);
```

**Sample response:**

```json
[
  {
    "id": 10,
    "title": "Dining",
    "colour": "#FF5722",
    "is_bill": false,
    "is_transfer": false,
    "roll_up": false,
    "refund_behaviour": null,
    "children": [],
    "created_at": "2021-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:00:00Z"
  },
  {
    "id": 11,
    "title": "Food",
    "colour": "#4CAF50",
    "is_bill": false,
    "is_transfer": false,
    "roll_up": false,
    "children": [
      {
        "id": 12,
        "title": "Groceries",
        "colour": "#8BC34A",
        "parent_id": 11
      }
    ]
  }
]
```

</div>
</details>

<details>
<summary>createUserCategory</summary>

<div>

Creates a new category for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>CreateCategoryRequest</code> | Yes | Details of the category to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Category|error`

**Sample code:**

```ballerina
pocketsmith:Category category = check pocketsmithClient->createUserCategory(42, {title: "Subscriptions", colour: "#9C27B0", isBill: true});
```

**Sample response:**

```json
{
  "id": 15,
  "title": "Subscriptions",
  "colour": "#9C27B0",
  "is_bill": true,
  "is_transfer": false,
  "roll_up": false,
  "refund_behaviour": null,
  "children": [],
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getCategory</summary>

<div>

Retrieves a category by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the category. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Category|error`

**Sample code:**

```ballerina
pocketsmith:Category category = check pocketsmithClient->getCategory(10);
```

**Sample response:**

```json
{
  "id": 10,
  "title": "Dining",
  "colour": "#FF5722",
  "is_bill": false,
  "is_transfer": false,
  "roll_up": false,
  "refund_behaviour": null,
  "children": [],
  "created_at": "2021-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateCategory</summary>

<div>

Updates a category's details by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the category. |
| `payload` | <code>UpdateCategoryRequest</code> | Yes | Category details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Category|error`

**Sample code:**

```ballerina
pocketsmith:Category category = check pocketsmithClient->updateCategory(10, {title: "Eating Out", colour: "#E91E63"});
```

**Sample response:**

```json
{
  "id": 10,
  "title": "Eating Out",
  "colour": "#E91E63",
  "is_bill": false,
  "is_transfer": false,
  "roll_up": false,
  "children": [],
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteCategory</summary>

<div>

Deletes a category by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the category. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteCategory(10);
```

</div>
</details>

#### Category Rules

<details>
<summary>listUserCategoryRules</summary>

<div>

Lists all category rules for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `CategoryRule[]|error`

**Sample code:**

```ballerina
pocketsmith:CategoryRule[] rules = check pocketsmithClient->listUserCategoryRules(42);
```

**Sample response:**

```json
[
  {
    "id": 1,
    "payee_matches": "COFFEE",
    "category": {
      "id": 10,
      "title": "Dining"
    },
    "created_at": "2022-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createCategoryRule</summary>

<div>

Creates a new category rule for automatic transaction categorisation under a specific category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the category. |
| `payload` | <code>CreateCategoryRuleRequest</code> | Yes | Details of the category rule to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `CategoryRule|error`

**Sample code:**

```ballerina
pocketsmith:CategoryRule rule = check pocketsmithClient->createCategoryRule(10, {payeeMatches: "STARBUCKS", applyToAll: true});
```

**Sample response:**

```json
{
  "id": 2,
  "payee_matches": "STARBUCKS",
  "category": {
    "id": 10,
    "title": "Dining"
  },
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

#### Budget Analysis

<details>
<summary>getUserBudget</summary>

<div>

Lists budget analysis packages for a user, comparing forecast against actual spending per category. Optionally rolls child category figures up to their parent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `rollUp` | <code>boolean</code> | No | Whether parent categories should have their children rolled up into them. When used, children still appear in the collection but their figures are rolled up to the root parent. |

**Returns:** `BudgetAnalysisPackage[]|error`

**Sample code:**

```ballerina
pocketsmith:BudgetAnalysisPackage[] budget = check pocketsmithClient->getUserBudget(42, rollUp = true);
```

**Sample response:**

```json
[
  {
    "category": {
      "id": 11,
      "title": "Food"
    },
    "is_transfer": false,
    "income": null,
    "expense": {
      "start_date": "2026-12-01",
      "end_date": "2026-12-31",
      "currency_code": "USD",
      "total_actual_amount": -320.00,
      "total_forecast_amount": -400.00,
      "average_actual_amount": -320.00,
      "average_forecast_amount": -400.00,
      "total_over_by": 0.00,
      "total_under_by": 80.00,
      "periods": [
        {
          "start_date": "2026-12-01",
          "end_date": "2026-12-31",
          "actual_amount": -320.00,
          "forecast_amount": -400.00,
          "currency_code": "USD",
          "over_budget": false,
          "under_budget": true,
          "over_by": 0.00,
          "under_by": 80.00,
          "percentage_used": 80.0,
          "current": true
        }
      ]
    }
  }
]
```

</div>
</details>

<details>
<summary>getUserBudgetSummary</summary>

<div>

Retrieves a budget summary for a user over a specified date range and period, grouping all categories together.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `period` | <code>"weeks"&#124;"months"&#124;"years"&#124;"event"</code> | Yes | The period to analyse in. |
| `interval` | <code>int</code> | Yes | The period interval, e.g. `2` with `weeks` analyses fortnightly. |
| `startDate` | <code>string</code> | Yes | The date to start analysing from. Bumped out to make full periods as necessary. |
| `endDate` | <code>string</code> | Yes | The date to stop analysing at. Bumped out to make full periods as necessary. |

**Returns:** `BudgetAnalysisPackage[]|error`

**Sample code:**

```ballerina
pocketsmith:BudgetAnalysisPackage[] summary = check pocketsmithClient->getUserBudgetSummary(42, period = "months", interval = 1, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "category": {
      "id": 11,
      "title": "Food"
    },
    "is_transfer": false,
    "expense": {
      "start_date": "2026-12-01",
      "end_date": "2026-12-31",
      "currency_code": "USD",
      "total_actual_amount": -320.00,
      "total_forecast_amount": -400.00
    }
  }
]
```

</div>
</details>

<details>
<summary>getUserTrendAnalysis</summary>

<div>

Retrieves a trend analysis for a user, comparing forecast and actual amounts across multiple periods for specific categories and scenarios.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `period` | <code>"weeks"&#124;"months"&#124;"years"&#124;"event"</code> | Yes | The period to analyse in. |
| `interval` | <code>int</code> | Yes | The period interval. |
| `startDate` | <code>string</code> | Yes | The date to start analysing from. |
| `endDate` | <code>string</code> | Yes | The date to stop analysing at. |
| `categories` | <code>string</code> | Yes | A comma-separated list of category IDs to analyse. |
| `scenarios` | <code>string</code> | Yes | A comma-separated list of scenario IDs to analyse. |

**Returns:** `BudgetAnalysisPackage[]|error`

**Sample code:**

```ballerina
pocketsmith:BudgetAnalysisPackage[] trend = check pocketsmithClient->getUserTrendAnalysis(42, period = "months", interval = 1, startDate = "2026-01-01", endDate = "2026-12-31", categories = "10,11", scenarios = "501,502");
```

**Sample response:**

```json
[
  {
    "category": {
      "id": 10,
      "title": "Dining"
    },
    "is_transfer": false,
    "expense": {
      "start_date": "2026-01-01",
      "end_date": "2026-12-31",
      "currency_code": "USD",
      "total_actual_amount": -1200.00,
      "total_forecast_amount": -1440.00,
      "average_actual_amount": -100.00,
      "average_forecast_amount": -120.00,
      "total_over_by": 0.00,
      "total_under_by": 240.00,
      "periods": [
        {
          "start_date": "2026-01-01",
          "end_date": "2026-01-31",
          "actual_amount": -95.00,
          "forecast_amount": -120.00,
          "currency_code": "USD",
          "over_budget": false,
          "under_budget": true,
          "current": false
        }
      ]
    }
  }
]
```

</div>
</details>

<details>
<summary>deleteUserForecastCache</summary>

<div>

Clears the cached forecast for a user, forcing a recalculation on next access.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteUserForecastCache(42);
```

</div>
</details>

#### Events

<details>
<summary>listUserEvents</summary>

<div>

Lists forecast events for a user within a date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | Yes | Return events from and including this date. |
| `endDate` | <code>string</code> | Yes | Return events until and including this date. |

**Returns:** `Event[]|error`

**Sample code:**

```ballerina
pocketsmith:Event[] events = check pocketsmithClient->listUserEvents(42, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": "701-2026-12-01",
    "date": "2026-12-01",
    "amount": -1200.00,
    "amount_in_base_currency": -1200.00,
    "currency_code": "USD",
    "repeat_type": "monthly",
    "repeat_interval": 1,
    "infinite_series": true,
    "series_id": 701,
    "series_start_id": "701-2024-01-01",
    "colour": "#F44336",
    "category": {
      "id": 20,
      "title": "Rent"
    }
  }
]
```

</div>
</details>

<details>
<summary>listScenarioEvents</summary>

<div>

Lists forecast events for a specific scenario within a date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the scenario. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `startDate` | <code>string</code> | Yes | Return events from and including this date. |
| `endDate` | <code>string</code> | Yes | Return events until and including this date. |

**Returns:** `Event[]|error`

**Sample code:**

```ballerina
pocketsmith:Event[] events = check pocketsmithClient->listScenarioEvents(501, startDate = "2026-12-01", endDate = "2026-12-31");
```

**Sample response:**

```json
[
  {
    "id": "702-2026-12-15",
    "date": "2026-12-15",
    "amount": 3000.00,
    "currency_code": "USD",
    "repeat_type": "fortnightly",
    "repeat_interval": 1,
    "series_id": 702,
    "category": {
      "id": 30,
      "title": "Salary"
    }
  }
]
```

</div>
</details>

<details>
<summary>createScenarioEvent</summary>

<div>

Creates a new forecast event within a scenario.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the scenario. |
| `payload` | <code>CreateEventRequest</code> | Yes | Details of the event to create. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Event|error`

**Sample code:**

```ballerina
pocketsmith:Event event = check pocketsmithClient->createScenarioEvent(501, {date: "2026-12-20", amount: -500.00d, categoryId: 25, repeatType: "once", repeatInterval: 1});
```

**Sample response:**

```json
{
  "id": "703-2026-12-20",
  "date": "2026-12-20",
  "amount": -500.00,
  "currency_code": "USD",
  "repeat_type": "once",
  "repeat_interval": 1,
  "infinite_series": false,
  "series_id": 703,
  "category": {
    "id": 25,
    "title": "Home Repair"
  }
}
```

</div>
</details>

<details>
<summary>getEvent</summary>

<div>

Retrieves a forecast event by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier of the event (series ID combined with date). |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Event|error`

**Sample code:**

```ballerina
pocketsmith:Event event = check pocketsmithClient->getEvent("701-2026-12-01");
```

**Sample response:**

```json
{
  "id": "701-2026-12-01",
  "date": "2026-12-01",
  "amount": -1200.00,
  "currency_code": "USD",
  "repeat_type": "monthly",
  "repeat_interval": 1,
  "infinite_series": true,
  "series_id": 701,
  "colour": "#F44336",
  "category": {
    "id": 20,
    "title": "Rent"
  }
}
```

</div>
</details>

<details>
<summary>updateEvent</summary>

<div>

Updates a forecast event. The `behaviour` field controls whether the update applies to this occurrence only, this and all future occurrences, or all occurrences in the series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier of the event. |
| `payload` | <code>UpdateEventRequest</code> | Yes | Event details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Event|error`

**Sample code:**

```ballerina
pocketsmith:Event event = check pocketsmithClient->updateEvent("701-2026-12-01", {amount: -1300.00d, behaviour: "forward"});
```

**Sample response:**

```json
{
  "id": "701-2026-12-01",
  "date": "2026-12-01",
  "amount": -1300.00,
  "currency_code": "USD",
  "repeat_type": "monthly",
  "repeat_interval": 1,
  "series_id": 701
}
```

</div>
</details>

<details>
<summary>deleteEvent</summary>

<div>

Deletes a forecast event. The `behaviour` query parameter controls whether the deletion applies to this occurrence only, this and all future occurrences, or all occurrences in the series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier of the event. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `behaviour` | <code>"one"&#124;"forward"&#124;"all"</code> | Yes | Whether the delete applies only to this event, to all events from this point forward, or to all events in the series. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteEvent("701-2026-12-01", behaviour = "one");
```

</div>
</details>

#### Attachments

<details>
<summary>listUserAttachments</summary>

<div>

Lists attachments for a user. Optionally filter to only unassigned attachments that are available to link to a transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |
| `unassigned` | <code>int</code> | No | If set, returns only unassigned attachments available for assigning to a transaction. |

**Returns:** `Attachment[]|error`

**Sample code:**

```ballerina
pocketsmith:Attachment[] attachments = check pocketsmithClient->listUserAttachments(42, unassigned = 1);
```

**Sample response:**

```json
[
  {
    "id": 801,
    "title": "December Receipt",
    "file_name": "receipt_dec.pdf",
    "content_type": "application/pdf",
    "type": "document",
    "original_url": "https://api.pocketsmith.com/attachments/801/original",
    "created_at": "2026-12-10T09:00:00Z",
    "updated_at": "2026-12-10T09:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createUserAttachment</summary>

<div>

Creates a new attachment for a user by uploading a base64-encoded file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `payload` | <code>CreateAttachmentRequest</code> | Yes | Attachment file and metadata to create. The `fileData` field should contain the base64-encoded file contents. Supported types: png, jpg, pdf, xls, xlsx, doc, docx. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Attachment|error`

**Sample code:**

```ballerina
pocketsmith:Attachment attachment = check pocketsmithClient->createUserAttachment(42, {title: "Fuel Receipt", fileName: "fuel.jpg", fileData: "<base64-encoded-content>"});
```

**Sample response:**

```json
{
  "id": 802,
  "title": "Fuel Receipt",
  "file_name": "fuel.jpg",
  "content_type": "image/jpeg",
  "type": "image",
  "original_url": "https://api.pocketsmith.com/attachments/802/original",
  "variants": {
    "thumb_url": "https://api.pocketsmith.com/attachments/802/thumb",
    "large_url": "https://api.pocketsmith.com/attachments/802/large"
  },
  "created_at": "2026-12-10T10:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>listTransactionAttachments</summary>

<div>

Lists all attachments linked to a specific transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Attachment[]|error`

**Sample code:**

```ballerina
pocketsmith:Attachment[] attachments = check pocketsmithClient->listTransactionAttachments(5001);
```

**Sample response:**

```json
[
  {
    "id": 801,
    "title": "December Receipt",
    "file_name": "receipt_dec.pdf",
    "content_type": "application/pdf",
    "type": "document",
    "original_url": "https://api.pocketsmith.com/attachments/801/original",
    "created_at": "2026-12-10T09:00:00Z",
    "updated_at": "2026-12-10T09:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>assignTransactionAttachment</summary>

<div>

Links an existing attachment to a transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `payload` | <code>AssignAttachmentRequest</code> | Yes | Identifier of the attachment to assign to the transaction. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Attachment|error`

**Sample code:**

```ballerina
pocketsmith:Attachment attachment = check pocketsmithClient->assignTransactionAttachment(5001, {attachmentId: 801});
```

**Sample response:**

```json
{
  "id": 801,
  "title": "December Receipt",
  "file_name": "receipt_dec.pdf",
  "content_type": "application/pdf",
  "type": "document",
  "original_url": "https://api.pocketsmith.com/attachments/801/original",
  "created_at": "2026-12-10T09:00:00Z",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getAttachment</summary>

<div>

Retrieves an attachment by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the attachment. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Attachment|error`

**Sample code:**

```ballerina
pocketsmith:Attachment attachment = check pocketsmithClient->getAttachment(801);
```

**Sample response:**

```json
{
  "id": 801,
  "title": "December Receipt",
  "file_name": "receipt_dec.pdf",
  "content_type": "application/pdf",
  "type": "document",
  "original_url": "https://api.pocketsmith.com/attachments/801/original",
  "content_type_meta": {
    "title": "PDF",
    "description": "Portable Document Format",
    "extension": "pdf"
  },
  "variants": {
    "thumb_url": "https://api.pocketsmith.com/attachments/801/thumb",
    "large_url": "https://api.pocketsmith.com/attachments/801/large"
  },
  "created_at": "2026-12-10T09:00:00Z",
  "updated_at": "2026-12-10T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateAttachment</summary>

<div>

Updates an attachment's title by its unique identifier. If the title is left blank, the server derives it from the file name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the attachment. |
| `payload` | <code>UpdateAttachmentRequest</code> | Yes | Attachment details to update. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Attachment|error`

**Sample code:**

```ballerina
pocketsmith:Attachment attachment = check pocketsmithClient->updateAttachment(801, {title: "Rent Receipt December"});
```

**Sample response:**

```json
{
  "id": 801,
  "title": "Rent Receipt December",
  "file_name": "receipt_dec.pdf",
  "content_type": "application/pdf",
  "type": "document",
  "original_url": "https://api.pocketsmith.com/attachments/801/original",
  "updated_at": "2026-12-10T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteAttachment</summary>

<div>

Deletes an attachment by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the attachment. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->deleteAttachment(801);
```

</div>
</details>

<details>
<summary>unassignTransactionAttachment</summary>

<div>

Removes the link between a specific attachment and a specific transaction without deleting the attachment itself.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transactionId` | <code>int</code> | Yes | The unique identifier of the transaction. |
| `attachmentId` | <code>int</code> | Yes | The unique identifier of the attachment. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pocketsmithClient->unassignTransactionAttachment(5001, 801);
```

</div>
</details>

#### Labels

<details>
<summary>listUserLabels</summary>

<div>

Lists all unique labels used across a user's transactions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `string[]|error`

**Sample code:**

```ballerina
string[] labels = check pocketsmithClient->listUserLabels(42);
```

**Sample response:**

```json
[
  "business",
  "reimbursable",
  "tax-deductible"
]
```

</div>
</details>

#### Saved Searches

<details>
<summary>listUserSavedSearches</summary>

<div>

Lists all saved searches belonging to a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The unique identifier of the user. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `SavedSearch[]|error`

**Sample code:**

```ballerina
pocketsmith:SavedSearch[] searches = check pocketsmithClient->listUserSavedSearches(42);
```

**Sample response:**

```json
[
  {
    "id": 901,
    "title": "Large Expenses",
    "created_at": "2023-05-01T00:00:00Z",
    "updated_at": "2026-01-15T00:00:00Z"
  },
  {
    "id": 902,
    "title": "Tax Deductible",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2026-06-01T00:00:00Z"
  }
]
```

</div>
</details>

#### Currencies

<details>
<summary>listCurrencies</summary>

<div>

Lists all currencies supported by PocketSmith.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Currency[]|error`

**Sample code:**

```ballerina
pocketsmith:Currency[] currencies = check pocketsmithClient->listCurrencies();
```

**Sample response:**

```json
[
  {
    "id": "USD",
    "name": "United States Dollar",
    "symbol": "$",
    "minor_unit": 2,
    "separators": {
      "major": ",",
      "minor": "."
    }
  },
  {
    "id": "EUR",
    "name": "Euro",
    "symbol": "€",
    "minor_unit": 2,
    "separators": {
      "major": ".",
      "minor": ","
    }
  }
]
```

</div>
</details>

<details>
<summary>getCurrency</summary>

<div>

Retrieves a currency by its ISO 4217 code or unofficial currency code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier (currency code) of the currency. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `Currency|error`

**Sample code:**

```ballerina
pocketsmith:Currency currency = check pocketsmithClient->getCurrency("USD");
```

**Sample response:**

```json
{
  "id": "USD",
  "name": "United States Dollar",
  "symbol": "$",
  "minor_unit": 2,
  "separators": {
    "major": ",",
    "minor": "."
  }
}
```

</div>
</details>

#### Time Zones

<details>
<summary>listTimeZones</summary>

<div>

Lists all time zones supported by PocketSmith, including UTC offset, identifier, and formatted name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request. |

**Returns:** `TimeZone[]|error`

**Sample code:**

```ballerina
pocketsmith:TimeZone[] timeZones = check pocketsmithClient->listTimeZones();
```

**Sample response:**

```json
[
  {
    "identifier": "Pacific/Auckland",
    "name": "Auckland",
    "formatted_name": "Auckland (GMT+13:00)",
    "abbreviation": "NZDT",
    "utc_offset": 46800,
    "formatted_offset": "+13:00"
  },
  {
    "identifier": "America/New_York",
    "name": "Eastern Time (US & Canada)",
    "formatted_name": "Eastern Time (US & Canada) (GMT-05:00)",
    "abbreviation": "EST",
    "utc_offset": -18000,
    "formatted_offset": "-05:00"
  }
]
```

</div>
</details>