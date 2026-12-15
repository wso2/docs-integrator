---
connector: true
connector_name: "ynab"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Ynab connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with YNAB budgets, accounts, categories, payees, transactions, and scheduled transactions |

---

## Client

The `Client` connects to the YNAB REST API, providing access to budgets, accounts, categories, payees, transactions, and scheduled transactions.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token configuration for authenticating with the YNAB API |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time (in seconds) to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ynab;

ynab:ConnectionConfig config = {
    auth: {token: "<YNAB_PERSONAL_ACCESS_TOKEN>"}
};
ynab:Client ynabClient = check new (config);
```

### Operations

#### User

<details>
<summary>Get user</summary>

<div>

Returns the authenticated user's YNAB account ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserResponse|error`

**Sample code:**

```ballerina
ynab:UserResponse result = check ynabClient->getUser();
```

**Sample response:**

```json
{
  "data": {
    "user": {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    }
  }
}
```

</div>
</details>

#### Plans

<details>
<summary>Get all plans</summary>

<div>

Returns all budget plans accessible to the authenticated user, optionally including account lists for each plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `includeAccounts` | <code>boolean</code> | No | Whether to include the list of plan accounts |

**Returns:** `PlanSummaryResponse|error`

**Sample code:**

```ballerina
ynab:PlanSummaryResponse result = check ynabClient->getPlans();
```

**Sample response:**

```json
{
  "data": {
    "plans": [
      {
        "id": "b1c2d3e4-f5a6-7890-bcde-fa1234567890",
        "name": "My Budget",
        "last_modified_on": "2024-11-01T12:00:00Z",
        "first_month": "2023-01-01",
        "last_month": "2024-11-01",
        "date_format": {"format": "MM/DD/YYYY"},
        "currency_format": {
          "iso_code": "USD",
          "example_format": "123,456.78",
          "decimal_digits": 2,
          "decimal_separator": ".",
          "symbol_first": true,
          "group_separator": ",",
          "currency_symbol": "$",
          "display_symbol": true
        }
      }
    ],
    "default_plan": null
  }
}
```

</div>
</details>

<details>
<summary>Get a plan</summary>

<div>

Returns full details for a single plan, including accounts, categories, payees, and transactions. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `PlanDetailResponse|error`

**Sample code:**

```ballerina
ynab:PlanDetailResponse result = check ynabClient->getPlanById("last-used");
```

**Sample response:**

```json
{
  "data": {
    "plan": {
      "id": "b1c2d3e4-f5a6-7890-bcde-fa1234567890",
      "name": "My Budget",
      "last_modified_on": "2024-11-01T12:00:00Z",
      "first_month": "2023-01-01",
      "last_month": "2024-11-01",
      "accounts": [],
      "payees": [],
      "categories": [],
      "category_groups": [],
      "months": [],
      "transactions": [],
      "subtransactions": [],
      "scheduled_transactions": [],
      "scheduled_subtransactions": [],
      "payee_locations": []
    },
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get plan settings</summary>

<div>

Returns the date format and currency format settings for the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PlanSettingsResponse|error`

**Sample code:**

```ballerina
ynab:PlanSettingsResponse result = check ynabClient->getPlanSettingsById("last-used");
```

**Sample response:**

```json
{
  "data": {
    "settings": {
      "date_format": {"format": "MM/DD/YYYY"},
      "currency_format": {
        "iso_code": "USD",
        "example_format": "123,456.78",
        "decimal_digits": 2,
        "decimal_separator": ".",
        "symbol_first": true,
        "group_separator": ",",
        "currency_symbol": "$",
        "display_symbol": true
      }
    }
  }
}
```

</div>
</details>

#### Accounts

<details>
<summary>Get all accounts</summary>

<div>

Returns all accounts in the specified plan. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `AccountsResponse|error`

**Sample code:**

```ballerina
ynab:AccountsResponse result = check ynabClient->getAccounts("last-used");
```

**Sample response:**

```json
{
  "data": {
    "accounts": [
      {
        "id": "a1b2c3d4-0001-0000-0000-000000000001",
        "name": "Checking",
        "type": "checking",
        "on_budget": true,
        "closed": false,
        "balance": 150000,
        "cleared_balance": 150000,
        "uncleared_balance": 0,
        "deleted": false,
        "transfer_payee_id": "p1234567-0000-0000-0000-000000000001"
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Create an account</summary>

<div>

Creates a new account in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostAccountWrapper</code> | Yes | The account to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AccountResponse|error`

**Sample code:**

```ballerina
ynab:PostAccountWrapper payload = {
    account: {
        name: "New Savings",
        'type: "savings",
        balance: 0
    }
};
ynab:AccountResponse result = check ynabClient->createAccount("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "account": {
      "id": "a1b2c3d4-0001-0000-0000-000000000002",
      "name": "New Savings",
      "type": "savings",
      "on_budget": true,
      "closed": false,
      "balance": 0,
      "cleared_balance": 0,
      "uncleared_balance": 0,
      "deleted": false,
      "transfer_payee_id": "p1234567-0000-0000-0000-000000000002"
    }
  }
}
```

</div>
</details>

<details>
<summary>Get an account</summary>

<div>

Returns a single account by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `accountId` | <code>string</code> | Yes | The id of the account |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AccountResponse|error`

**Sample code:**

```ballerina
ynab:AccountResponse result = check ynabClient->getAccountById("last-used", "a1b2c3d4-0001-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "account": {
      "id": "a1b2c3d4-0001-0000-0000-000000000001",
      "name": "Checking",
      "type": "checking",
      "on_budget": true,
      "closed": false,
      "balance": 150000,
      "cleared_balance": 150000,
      "uncleared_balance": 0,
      "deleted": false,
      "transfer_payee_id": "p1234567-0000-0000-0000-000000000001"
    }
  }
}
```

</div>
</details>

#### Categories

<details>
<summary>Get all categories</summary>

<div>

Returns all categories grouped by category group for the specified plan. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `CategoriesResponse|error`

**Sample code:**

```ballerina
ynab:CategoriesResponse result = check ynabClient->getCategories("last-used");
```

**Sample response:**

```json
{
  "data": {
    "category_groups": [
      {
        "id": "cg01-0000-0000-0000-000000000001",
        "name": "Monthly Bills",
        "hidden": false,
        "deleted": false,
        "internal": false,
        "categories": [
          {
            "id": "ca01-0000-0000-0000-000000000001",
            "category_group_id": "cg01-0000-0000-0000-000000000001",
            "name": "Rent/Mortgage",
            "hidden": false,
            "budgeted": 1500000,
            "activity": -1500000,
            "balance": 0,
            "deleted": false,
            "internal": false
          }
        ]
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Create a category</summary>

<div>

Creates a new category within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostCategoryWrapper</code> | Yes | The category to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveCategoryResponse|error`

**Sample code:**

```ballerina
ynab:PostCategoryWrapper payload = {
    category: {
        name: "Groceries",
        categoryGroupId: "cg01-0000-0000-0000-000000000001"
    }
};
ynab:SaveCategoryResponse result = check ynabClient->createCategory("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "category": {
      "id": "ca01-0000-0000-0000-000000000002",
      "category_group_id": "cg01-0000-0000-0000-000000000001",
      "name": "Groceries",
      "hidden": false,
      "budgeted": 0,
      "activity": 0,
      "balance": 0,
      "deleted": false,
      "internal": false
    },
    "server_knowledge": 573
  }
}
```

</div>
</details>

<details>
<summary>Get a category</summary>

<div>

Returns a single category by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `categoryId` | <code>string</code> | Yes | The id of the category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CategoryResponse|error`

**Sample code:**

```ballerina
ynab:CategoryResponse result = check ynabClient->getCategoryById("last-used", "ca01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "category": {
      "id": "ca01-0000-0000-0000-000000000001",
      "category_group_id": "cg01-0000-0000-0000-000000000001",
      "name": "Rent/Mortgage",
      "hidden": false,
      "budgeted": 1500000,
      "activity": -1500000,
      "balance": 0,
      "deleted": false,
      "internal": false
    }
  }
}
```

</div>
</details>

<details>
<summary>Update a category</summary>

<div>

Updates an existing category by its ID in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `categoryId` | <code>string</code> | Yes | The id of the category |
| `payload` | <code>PatchCategoryWrapper</code> | Yes | The category to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveCategoryResponse|error`

**Sample code:**

```ballerina
ynab:PatchCategoryWrapper payload = {
    category: {
        name: "Housing",
        goalTarget: 2000000
    }
};
ynab:SaveCategoryResponse result = check ynabClient->updateCategory("last-used", "ca01-0000-0000-0000-000000000001", payload);
```

**Sample response:**

```json
{
  "data": {
    "category": {
      "id": "ca01-0000-0000-0000-000000000001",
      "category_group_id": "cg01-0000-0000-0000-000000000001",
      "name": "Housing",
      "hidden": false,
      "budgeted": 1500000,
      "activity": -1500000,
      "balance": 0,
      "deleted": false,
      "internal": false,
      "goal_type": "MF",
      "goal_target": 2000000
    },
    "server_knowledge": 574
  }
}
```

</div>
</details>

<details>
<summary>Get a category for a specific plan month</summary>

<div>

Returns the budgeting details for a category in a specific plan month, including that month's budgeted, activity, and balance amounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `categoryId` | <code>string</code> | Yes | The id of the category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CategoryResponse|error`

**Sample code:**

```ballerina
ynab:CategoryResponse result = check ynabClient->getMonthCategoryById("last-used", "2024-11-01", "ca01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "category": {
      "id": "ca01-0000-0000-0000-000000000001",
      "category_group_id": "cg01-0000-0000-0000-000000000001",
      "name": "Rent/Mortgage",
      "hidden": false,
      "budgeted": 1500000,
      "activity": -1500000,
      "balance": 0,
      "deleted": false,
      "internal": false
    }
  }
}
```

</div>
</details>

<details>
<summary>Update a category for a specific month</summary>

<div>

Updates the `budgeted` (assigned) amount for a category in a specific plan month. Only the `budgeted` field is accepted; all other supplied fields are ignored.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `categoryId` | <code>string</code> | Yes | The id of the category |
| `payload` | <code>PatchMonthCategoryWrapper</code> | Yes | The category to update (only `budgeted` amount can be changed) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveCategoryResponse|error`

**Sample code:**

```ballerina
ynab:PatchMonthCategoryWrapper payload = {
    category: {budgeted: 1800000}
};
ynab:SaveCategoryResponse result = check ynabClient->updateMonthCategory("last-used", "2024-11-01", "ca01-0000-0000-0000-000000000001", payload);
```

**Sample response:**

```json
{
  "data": {
    "category": {
      "id": "ca01-0000-0000-0000-000000000001",
      "category_group_id": "cg01-0000-0000-0000-000000000001",
      "name": "Rent/Mortgage",
      "hidden": false,
      "budgeted": 1800000,
      "activity": -1500000,
      "balance": 300000,
      "deleted": false,
      "internal": false
    },
    "server_knowledge": 575
  }
}
```

</div>
</details>

#### Category Groups

<details>
<summary>Create a category group</summary>

<div>

Creates a new category group in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostCategoryGroupWrapper</code> | Yes | The category group to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveCategoryGroupResponse|error`

**Sample code:**

```ballerina
ynab:PostCategoryGroupWrapper payload = {
    categoryGroup: {name: "Entertainment"}
};
ynab:SaveCategoryGroupResponse result = check ynabClient->createCategoryGroup("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "category_group": {
      "id": "cg01-0000-0000-0000-000000000002",
      "name": "Entertainment",
      "hidden": false,
      "deleted": false,
      "internal": false
    },
    "server_knowledge": 576
  }
}
```

</div>
</details>

<details>
<summary>Update a category group</summary>

<div>

Updates the name of an existing category group in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `categoryGroupId` | <code>string</code> | Yes | The id of the category group |
| `payload` | <code>PatchCategoryGroupWrapper</code> | Yes | The category group to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveCategoryGroupResponse|error`

**Sample code:**

```ballerina
ynab:PatchCategoryGroupWrapper payload = {
    categoryGroup: {name: "Fun Money"}
};
ynab:SaveCategoryGroupResponse result = check ynabClient->updateCategoryGroup("last-used", "cg01-0000-0000-0000-000000000002", payload);
```

**Sample response:**

```json
{
  "data": {
    "category_group": {
      "id": "cg01-0000-0000-0000-000000000002",
      "name": "Fun Money",
      "hidden": false,
      "deleted": false,
      "internal": false
    },
    "server_knowledge": 577
  }
}
```

</div>
</details>

#### Payees

<details>
<summary>Get all payees</summary>

<div>

Returns all payees in the specified plan. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `PayeesResponse|error`

**Sample code:**

```ballerina
ynab:PayeesResponse result = check ynabClient->getPayees("last-used");
```

**Sample response:**

```json
{
  "data": {
    "payees": [
      {
        "id": "p1234567-0001-0000-0000-000000000001",
        "name": "Whole Foods",
        "deleted": false,
        "transfer_account_id": null
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Create a payee</summary>

<div>

Creates a new payee in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostPayeeWrapper</code> | Yes | The payee to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SavePayeeResponse|error`

**Sample code:**

```ballerina
ynab:PostPayeeWrapper payload = {
    payee: {name: "Amazon"}
};
ynab:SavePayeeResponse result = check ynabClient->createPayee("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "payee": {
      "id": "p1234567-0001-0000-0000-000000000002",
      "name": "Amazon",
      "deleted": false,
      "transfer_account_id": null
    },
    "server_knowledge": 578
  }
}
```

</div>
</details>

<details>
<summary>Get a payee</summary>

<div>

Returns a single payee by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payeeId` | <code>string</code> | Yes | The id of the payee |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PayeeResponse|error`

**Sample code:**

```ballerina
ynab:PayeeResponse result = check ynabClient->getPayeeById("last-used", "p1234567-0001-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "payee": {
      "id": "p1234567-0001-0000-0000-000000000001",
      "name": "Whole Foods",
      "deleted": false,
      "transfer_account_id": null
    }
  }
}
```

</div>
</details>

<details>
<summary>Update a payee</summary>

<div>

Updates an existing payee by its ID in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payeeId` | <code>string</code> | Yes | The id of the payee |
| `payload` | <code>PatchPayeeWrapper</code> | Yes | The payee to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SavePayeeResponse|error`

**Sample code:**

```ballerina
ynab:PatchPayeeWrapper payload = {
    payee: {name: "Whole Foods Market"}
};
ynab:SavePayeeResponse result = check ynabClient->updatePayee("last-used", "p1234567-0001-0000-0000-000000000001", payload);
```

**Sample response:**

```json
{
  "data": {
    "payee": {
      "id": "p1234567-0001-0000-0000-000000000001",
      "name": "Whole Foods Market",
      "deleted": false,
      "transfer_account_id": null
    },
    "server_knowledge": 579
  }
}
```

</div>
</details>

#### Payee Locations

<details>
<summary>Get all payee locations</summary>

<div>

Returns all payee locations for the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PayeeLocationsResponse|error`

**Sample code:**

```ballerina
ynab:PayeeLocationsResponse result = check ynabClient->getPayeeLocations("last-used");
```

**Sample response:**

```json
{
  "data": {
    "payee_locations": [
      {
        "id": "pl01-0000-0000-0000-000000000001",
        "payee_id": "p1234567-0001-0000-0000-000000000001",
        "latitude": "37.7749",
        "longitude": "-122.4194",
        "deleted": false
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>Get a payee location</summary>

<div>

Returns a single payee location by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payeeLocationId` | <code>string</code> | Yes | The id of the payee location |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PayeeLocationResponse|error`

**Sample code:**

```ballerina
ynab:PayeeLocationResponse result = check ynabClient->getPayeeLocationById("last-used", "pl01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "payee_location": {
      "id": "pl01-0000-0000-0000-000000000001",
      "payee_id": "p1234567-0001-0000-0000-000000000001",
      "latitude": "37.7749",
      "longitude": "-122.4194",
      "deleted": false
    }
  }
}
```

</div>
</details>

<details>
<summary>Get all locations for a payee</summary>

<div>

Returns all payee locations associated with a specific payee in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payeeId` | <code>string</code> | Yes | The id of the payee |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PayeeLocationsResponse|error`

**Sample code:**

```ballerina
ynab:PayeeLocationsResponse result = check ynabClient->getPayeeLocationsByPayee("last-used", "p1234567-0001-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "payee_locations": [
      {
        "id": "pl01-0000-0000-0000-000000000001",
        "payee_id": "p1234567-0001-0000-0000-000000000001",
        "latitude": "37.7749",
        "longitude": "-122.4194",
        "deleted": false
      }
    ]
  }
}
```

</div>
</details>

#### Plan Months

<details>
<summary>Get all plan months</summary>

<div>

Returns summary information for all months in the specified plan. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `MonthSummariesResponse|error`

**Sample code:**

```ballerina
ynab:MonthSummariesResponse result = check ynabClient->getPlanMonths("last-used");
```

**Sample response:**

```json
{
  "data": {
    "months": [
      {
        "month": "2024-11-01",
        "income": 5000000,
        "budgeted": 4800000,
        "activity": -3200000,
        "to_be_budgeted": 200000,
        "age_of_money": 32,
        "deleted": false
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get a plan month</summary>

<div>

Returns full detail for a single plan month, including all categories with their monthly budgeted, activity, and balance amounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MonthDetailResponse|error`

**Sample code:**

```ballerina
ynab:MonthDetailResponse result = check ynabClient->getPlanMonth("last-used", "current");
```

**Sample response:**

```json
{
  "data": {
    "month": {
      "month": "2024-11-01",
      "income": 5000000,
      "budgeted": 4800000,
      "activity": -3200000,
      "to_be_budgeted": 200000,
      "age_of_money": 32,
      "deleted": false,
      "categories": [
        {
          "id": "ca01-0000-0000-0000-000000000001",
          "category_group_id": "cg01-0000-0000-0000-000000000001",
          "name": "Rent/Mortgage",
          "hidden": false,
          "budgeted": 1500000,
          "activity": -1500000,
          "balance": 0,
          "deleted": false,
          "internal": false
        }
      ]
    }
  }
}
```

</div>
</details>

#### Money Movements

<details>
<summary>Get all money movements</summary>

<div>

Returns all money movements (inflow and outflow records) for the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MoneyMovementsResponse|error`

**Sample code:**

```ballerina
ynab:MoneyMovementsResponse result = check ynabClient->getMoneyMovements("last-used");
```

**Sample response:**

```json
{
  "data": {
    "money_movements": [
      {
        "id": "mm01-0000-0000-0000-000000000001",
        "amount": 5000000,
        "amount_currency": 5000.00,
        "amount_formatted": "$5,000.00"
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get money movements for a plan month</summary>

<div>

Returns all money movements for a specific plan month.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MoneyMovementsResponse|error`

**Sample code:**

```ballerina
ynab:MoneyMovementsResponse result = check ynabClient->getMoneyMovementsByMonth("last-used", "2024-11-01");
```

**Sample response:**

```json
{
  "data": {
    "money_movements": [
      {
        "id": "mm01-0000-0000-0000-000000000001",
        "amount": 5000000,
        "amount_currency": 5000.00,
        "amount_formatted": "$5,000.00"
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get all money movement groups</summary>

<div>

Returns all money movement groups for the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MoneyMovementGroupsResponse|error`

**Sample code:**

```ballerina
ynab:MoneyMovementGroupsResponse result = check ynabClient->getMoneyMovementGroups("last-used");
```

**Sample response:**

```json
{
  "data": {
    "money_movement_groups": [
      {
        "id": "mmg1-0000-0000-0000-000000000001",
        "month": "2024-11-01",
        "group_created_at": "2024-11-01T08:00:00Z",
        "performed_by_user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get money movement groups for a plan month</summary>

<div>

Returns all money movement groups for a specific plan month.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MoneyMovementGroupsResponse|error`

**Sample code:**

```ballerina
ynab:MoneyMovementGroupsResponse result = check ynabClient->getMoneyMovementGroupsByMonth("last-used", "2024-11-01");
```

**Sample response:**

```json
{
  "data": {
    "money_movement_groups": [
      {
        "id": "mmg1-0000-0000-0000-000000000001",
        "month": "2024-11-01",
        "group_created_at": "2024-11-01T08:00:00Z",
        "performed_by_user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

#### Transactions

<details>
<summary>Get transactions</summary>

<div>

Returns transactions for the specified plan. Supports filtering by date range, type, and delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sinceDate` | <code>string</code> | No | Only transactions on or after this ISO-formatted date (e.g. `2016-12-30`). Defaults to one year ago |
| `untilDate` | <code>string</code> | No | Only transactions on or before this ISO-formatted date (e.g. `2016-12-30`) |
| `type` | <code>"uncategorized"&#124;"unapproved"</code> | No | If specified, only transactions of this type will be included |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `TransactionsResponse|error`

**Sample code:**

```ballerina
ynab:TransactionsResponse result = check ynabClient->getTransactions("last-used", sinceDate = "2024-11-01");
```

**Sample response:**

```json
{
  "data": {
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000001",
        "date": "2024-11-05",
        "amount": -45230,
        "memo": null,
        "cleared": "cleared",
        "approved": true,
        "flag_color": null,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_id": "p1234567-0001-0000-0000-000000000001",
        "payee_name": "Whole Foods",
        "category_id": "ca01-0000-0000-0000-000000000001",
        "category_name": "Groceries",
        "deleted": false,
        "subtransactions": []
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Create a single transaction or multiple transactions</summary>

<div>

Creates one or more transactions in the specified plan. Supply a `transaction` object for a single transaction or a `transactions` array for multiple; only one should be provided.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostTransactionsWrapper</code> | Yes | The transaction or transactions to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveTransactionsResponse|error`

**Sample code:**

```ballerina
ynab:PostTransactionsWrapper payload = {
    'transaction: {
        accountId: "a1b2c3d4-0001-0000-0000-000000000001",
        date: "2024-11-10",
        amount: -32500,
        payeeName: "Coffee Shop",
        categoryId: "ca01-0000-0000-0000-000000000002",
        cleared: "uncleared"
    }
};
ynab:SaveTransactionsResponse result = check ynabClient->createTransaction("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "transaction_ids": ["tx01-0000-0000-0000-000000000002"],
    "transaction": {
      "id": "tx01-0000-0000-0000-000000000002",
      "date": "2024-11-10",
      "amount": -32500,
      "cleared": "uncleared",
      "approved": false,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_name": "Coffee Shop",
      "category_id": "ca01-0000-0000-0000-000000000002",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 580
  }
}
```

</div>
</details>

<details>
<summary>Update multiple transactions</summary>

<div>

Updates multiple existing transactions in the specified plan. Each transaction must have either an `id` or `import_id` to identify it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PatchTransactionsWrapper</code> | Yes | The transactions to update; each must have an `id` or `import_id` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SaveTransactionsResponse|error`

**Sample code:**

```ballerina
ynab:PatchTransactionsWrapper payload = {
    transactions: [
        {id: "tx01-0000-0000-0000-000000000002", cleared: "cleared"}
    ]
};
ynab:SaveTransactionsResponse result = check ynabClient->updateTransactions("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "transaction_ids": ["tx01-0000-0000-0000-000000000002"],
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000002",
        "date": "2024-11-10",
        "amount": -32500,
        "cleared": "cleared",
        "approved": false,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_name": "Coffee Shop",
        "deleted": false,
        "subtransactions": []
      }
    ],
    "server_knowledge": 581
  }
}
```

</div>
</details>

<details>
<summary>Import transactions</summary>

<div>

Triggers an import of transactions for all linked accounts in the specified plan. Returns the IDs of any newly imported transactions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TransactionsImportResponse|error`

**Sample code:**

```ballerina
ynab:TransactionsImportResponse result = check ynabClient->importTransactions("last-used");
```

**Sample response:**

```json
{
  "data": {
    "transaction_ids": []
  }
}
```

</div>
</details>

<details>
<summary>Get a transaction</summary>

<div>

Returns a single transaction by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `transactionId` | <code>string</code> | Yes | The id of the transaction |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TransactionResponse|error`

**Sample code:**

```ballerina
ynab:TransactionResponse result = check ynabClient->getTransactionById("last-used", "tx01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "transaction": {
      "id": "tx01-0000-0000-0000-000000000001",
      "date": "2024-11-05",
      "amount": -45230,
      "cleared": "cleared",
      "approved": true,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_id": "p1234567-0001-0000-0000-000000000001",
      "payee_name": "Whole Foods",
      "category_id": "ca01-0000-0000-0000-000000000001",
      "category_name": "Groceries",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Update a transaction</summary>

<div>

Replaces the contents of an existing transaction by its ID in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `transactionId` | <code>string</code> | Yes | The id of the transaction |
| `payload` | <code>PutTransactionWrapper</code> | Yes | The transaction to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TransactionResponse|error`

**Sample code:**

```ballerina
ynab:PutTransactionWrapper payload = {
    'transaction: {
        accountId: "a1b2c3d4-0001-0000-0000-000000000001",
        date: "2024-11-05",
        amount: -45230,
        cleared: "cleared",
        approved: true,
        memo: "Weekly groceries"
    }
};
ynab:TransactionResponse result = check ynabClient->updateTransaction("last-used", "tx01-0000-0000-0000-000000000001", payload);
```

**Sample response:**

```json
{
  "data": {
    "transaction": {
      "id": "tx01-0000-0000-0000-000000000001",
      "date": "2024-11-05",
      "amount": -45230,
      "memo": "Weekly groceries",
      "cleared": "cleared",
      "approved": true,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_id": "p1234567-0001-0000-0000-000000000001",
      "payee_name": "Whole Foods",
      "category_id": "ca01-0000-0000-0000-000000000001",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 582
  }
}
```

</div>
</details>

<details>
<summary>Delete a transaction</summary>

<div>

Deletes a transaction by its ID in the specified plan. Returns the deleted transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `transactionId` | <code>string</code> | Yes | The id of the transaction |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TransactionResponse|error`

**Sample code:**

```ballerina
ynab:TransactionResponse result = check ynabClient->deleteTransaction("last-used", "tx01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "transaction": {
      "id": "tx01-0000-0000-0000-000000000001",
      "date": "2024-11-05",
      "amount": -45230,
      "cleared": "cleared",
      "approved": true,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "deleted": true,
      "subtransactions": []
    },
    "server_knowledge": 583
  }
}
```

</div>
</details>

<details>
<summary>Get account transactions</summary>

<div>

Returns transactions filtered to a specific account. Supports filtering by date range, type, and delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `accountId` | <code>string</code> | Yes | The id of the account |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sinceDate` | <code>string</code> | No | Only transactions on or after this ISO-formatted date. Defaults to one year ago |
| `untilDate` | <code>string</code> | No | Only transactions on or before this ISO-formatted date |
| `type` | <code>"uncategorized"&#124;"unapproved"</code> | No | If specified, only transactions of this type will be included |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `TransactionsResponse|error`

**Sample code:**

```ballerina
ynab:TransactionsResponse result = check ynabClient->getTransactionsByAccount("last-used", "a1b2c3d4-0001-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000001",
        "date": "2024-11-05",
        "amount": -45230,
        "cleared": "cleared",
        "approved": true,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_name": "Whole Foods",
        "deleted": false,
        "subtransactions": []
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get category transactions</summary>

<div>

Returns transactions filtered to a specific category, returned as hybrid transactions. Supports filtering by date range, type, and delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `categoryId` | <code>string</code> | Yes | The id of the category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sinceDate` | <code>string</code> | No | Only transactions on or after this ISO-formatted date. Defaults to one year ago |
| `untilDate` | <code>string</code> | No | Only transactions on or before this ISO-formatted date |
| `type` | <code>"uncategorized"&#124;"unapproved"</code> | No | If specified, only transactions of this type will be included |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `HybridTransactionsResponse|error`

**Sample code:**

```ballerina
ynab:HybridTransactionsResponse result = check ynabClient->getTransactionsByCategory("last-used", "ca01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000001",
        "date": "2024-11-05",
        "amount": -45230,
        "cleared": "cleared",
        "approved": true,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_name": "Whole Foods",
        "category_id": "ca01-0000-0000-0000-000000000001",
        "type": "transaction",
        "deleted": false
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get payee transactions</summary>

<div>

Returns transactions filtered to a specific payee, returned as hybrid transactions. Supports filtering by date range, type, and delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payeeId` | <code>string</code> | Yes | The id of the payee |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sinceDate` | <code>string</code> | No | Only transactions on or after this ISO-formatted date. Defaults to one year ago |
| `untilDate` | <code>string</code> | No | Only transactions on or before this ISO-formatted date |
| `type` | <code>"uncategorized"&#124;"unapproved"</code> | No | If specified, only transactions of this type will be included |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `HybridTransactionsResponse|error`

**Sample code:**

```ballerina
ynab:HybridTransactionsResponse result = check ynabClient->getTransactionsByPayee("last-used", "p1234567-0001-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000001",
        "date": "2024-11-05",
        "amount": -45230,
        "cleared": "cleared",
        "approved": true,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_id": "p1234567-0001-0000-0000-000000000001",
        "payee_name": "Whole Foods",
        "type": "transaction",
        "deleted": false
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Get plan month transactions</summary>

<div>

Returns transactions for a specific plan month. Supports filtering by date range, type, and delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `month` | <code>string</code> | Yes | The plan month in ISO format (e.g. `2016-12-01`); `"current"` specifies the current calendar month (UTC) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sinceDate` | <code>string</code> | No | Only transactions on or after this ISO-formatted date |
| `untilDate` | <code>string</code> | No | Only transactions on or before this ISO-formatted date |
| `type` | <code>"uncategorized"&#124;"unapproved"</code> | No | If specified, only transactions of this type will be included |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `TransactionsResponse|error`

**Sample code:**

```ballerina
ynab:TransactionsResponse result = check ynabClient->getTransactionsByMonth("last-used", "2024-11-01");
```

**Sample response:**

```json
{
  "data": {
    "transactions": [
      {
        "id": "tx01-0000-0000-0000-000000000001",
        "date": "2024-11-05",
        "amount": -45230,
        "cleared": "cleared",
        "approved": true,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_name": "Whole Foods",
        "deleted": false,
        "subtransactions": []
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

#### Scheduled Transactions

<details>
<summary>Get all scheduled transactions</summary>

<div>

Returns all scheduled transactions for the specified plan. Supports delta requests via `lastKnowledgeOfServer`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `lastKnowledgeOfServer` | <code>int</code> | No | If provided, only entities changed since this server knowledge value will be included |

**Returns:** `ScheduledTransactionsResponse|error`

**Sample code:**

```ballerina
ynab:ScheduledTransactionsResponse result = check ynabClient->getScheduledTransactions("last-used");
```

**Sample response:**

```json
{
  "data": {
    "scheduled_transactions": [
      {
        "id": "st01-0000-0000-0000-000000000001",
        "date_first": "2024-01-01",
        "date_next": "2024-12-01",
        "frequency": "monthly",
        "amount": -1500000,
        "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
        "account_name": "Checking",
        "payee_id": "p1234567-0001-0000-0000-000000000003",
        "payee_name": "Landlord",
        "category_id": "ca01-0000-0000-0000-000000000001",
        "category_name": "Rent/Mortgage",
        "deleted": false,
        "subtransactions": []
      }
    ],
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Create a scheduled transaction</summary>

<div>

Creates a new scheduled (recurring) transaction in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `payload` | <code>PostScheduledTransactionWrapper</code> | Yes | The scheduled transaction to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduledTransactionResponse|error`

**Sample code:**

```ballerina
ynab:PostScheduledTransactionWrapper payload = {
    scheduledTransaction: {
        accountId: "a1b2c3d4-0001-0000-0000-000000000001",
        date: "2024-12-01",
        amount: -1500000,
        payeeName: "Landlord",
        categoryId: "ca01-0000-0000-0000-000000000001",
        frequency: "monthly"
    }
};
ynab:ScheduledTransactionResponse result = check ynabClient->createScheduledTransaction("last-used", payload);
```

**Sample response:**

```json
{
  "data": {
    "scheduled_transaction": {
      "id": "st01-0000-0000-0000-000000000002",
      "date_first": "2024-12-01",
      "date_next": "2024-12-01",
      "frequency": "monthly",
      "amount": -1500000,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_name": "Landlord",
      "category_id": "ca01-0000-0000-0000-000000000001",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 584
  }
}
```

</div>
</details>

<details>
<summary>Get a scheduled transaction</summary>

<div>

Returns a single scheduled transaction by its ID within the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `scheduledTransactionId` | <code>string</code> | Yes | The id of the scheduled transaction |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduledTransactionResponse|error`

**Sample code:**

```ballerina
ynab:ScheduledTransactionResponse result = check ynabClient->getScheduledTransactionById("last-used", "st01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "scheduled_transaction": {
      "id": "st01-0000-0000-0000-000000000001",
      "date_first": "2024-01-01",
      "date_next": "2024-12-01",
      "frequency": "monthly",
      "amount": -1500000,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_name": "Landlord",
      "category_id": "ca01-0000-0000-0000-000000000001",
      "category_name": "Rent/Mortgage",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 572
  }
}
```

</div>
</details>

<details>
<summary>Update a scheduled transaction</summary>

<div>

Replaces the contents of an existing scheduled transaction by its ID in the specified plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `scheduledTransactionId` | <code>string</code> | Yes | The id of the scheduled transaction |
| `payload` | <code>PutScheduledTransactionWrapper</code> | Yes | The scheduled transaction to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduledTransactionResponse|error`

**Sample code:**

```ballerina
ynab:PutScheduledTransactionWrapper payload = {
    scheduledTransaction: {
        accountId: "a1b2c3d4-0001-0000-0000-000000000001",
        date: "2024-12-01",
        amount: -1600000,
        payeeName: "Landlord",
        frequency: "monthly"
    }
};
ynab:ScheduledTransactionResponse result = check ynabClient->updateScheduledTransaction("last-used", "st01-0000-0000-0000-000000000001", payload);
```

**Sample response:**

```json
{
  "data": {
    "scheduled_transaction": {
      "id": "st01-0000-0000-0000-000000000001",
      "date_first": "2024-01-01",
      "date_next": "2024-12-01",
      "frequency": "monthly",
      "amount": -1600000,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "payee_name": "Landlord",
      "deleted": false,
      "subtransactions": []
    },
    "server_knowledge": 585
  }
}
```

</div>
</details>

<details>
<summary>Delete a scheduled transaction</summary>

<div>

Deletes a scheduled transaction by its ID in the specified plan. Returns the deleted scheduled transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | The id of the plan. `"last-used"` selects the last used plan; `"default"` uses the default plan if enabled |
| `scheduledTransactionId` | <code>string</code> | Yes | The id of the scheduled transaction |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduledTransactionResponse|error`

**Sample code:**

```ballerina
ynab:ScheduledTransactionResponse result = check ynabClient->deleteScheduledTransaction("last-used", "st01-0000-0000-0000-000000000001");
```

**Sample response:**

```json
{
  "data": {
    "scheduled_transaction": {
      "id": "st01-0000-0000-0000-000000000001",
      "date_first": "2024-01-01",
      "date_next": "2024-12-01",
      "frequency": "monthly",
      "amount": -1500000,
      "account_id": "a1b2c3d4-0001-0000-0000-000000000001",
      "account_name": "Checking",
      "deleted": true,
      "subtransactions": []
    },
    "server_knowledge": 586
  }
}
```

</div>
</details>