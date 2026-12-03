---
connector: true
connector_name: "xero.assets"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Xero Assets connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with fixed assets, asset types, and organisation-level settings in a Xero organisation |

---

## Client

The `Client` connects to the Xero Assets API to manage fixed assets, asset types, and organisation-level settings for a Xero accounting organisation.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | Optional | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | Optional | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | Optional | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | Optional | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | Optional | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/xero.assets;

configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;

assets:Client xeroAssets = check new ({
    auth: {
        clientId,
        clientSecret,
        refreshToken
    }
});
```

### Operations

#### Fixed Assets

<details>
<summary>listAssets</summary>

<div>

Searches fixed assets in the Xero organisation. Results can be filtered by status, paged, ordered by a nominated field, and narrowed using a text filter applied to asset name, number, description, and type name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |
| `queries.status` | <code>AssetStatusQueryParam</code> | Yes | Asset status to filter by: `"DRAFT"`, `"REGISTERED"`, or `"DISPOSED"` |
| `queries.page` | <code>int</code> | No | Page number to return (default: 1) |
| `queries.pageSize` | <code>int</code> | No | Number of records per page (default: 10) |
| `queries.orderBy` | <code>"AssetType"&#124;"AssetName"&#124;"AssetNumber"&#124;"PurchaseDate"&#124;"PurchasePrice"&#124;"DisposalDate"&#124;"DisposalPrice"</code> | No | Field to order results by |
| `queries.sortDirection` | <code>"asc"&#124;"desc"</code> | No | Sort direction |
| `queries.filterBy` | <code>string</code> | No | Text filter applied to asset name, number, description, and type name |

**Returns:** `Assets|error`

**Sample code:**

```ballerina
assets:Assets result = check xeroAssets->listAssets(
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"},
    status = "REGISTERED",
    page = 1,
    pageSize = 10,
    orderBy = "PurchaseDate",
    sortDirection = "asc"
);
```

**Sample response:**

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 10,
    "pageCount": 3,
    "itemCount": 25
  },
  "items": [
    {
      "assetId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
      "assetName": "Office Laptop",
      "assetNumber": "FA-0001",
      "assetTypeId": "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
      "assetStatus": "Registered",
      "purchaseDate": "2024-03-15",
      "purchasePrice": 1500.00,
      "accountingBookValue": 1200.00,
      "serialNumber": "SN-12345",
      "canRollback": true,
      "isDeleteEnabledForDate": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>createAsset</summary>

<div>

Registers a new fixed asset against the Xero organisation. Supply an idempotency key header to safely retry the request without risk of creating a duplicate asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |
| `headers.idempotencyKey` | <code>string</code> | No | Idempotency key to prevent duplicate processing (128-character max) |
| `payload` | <code>Asset</code> | Yes | Fixed asset to register |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
assets:Asset result = check xeroAssets->createAsset(
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"},
    {
        assetName: "Office Laptop",
        assetTypeId: "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
        purchaseDate: "2024-03-15",
        purchasePrice: 1500.00
    }
);
```

**Sample response:**

```json
{
  "assetId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
  "assetName": "Office Laptop",
  "assetNumber": "FA-0001",
  "assetTypeId": "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
  "assetStatus": "Draft",
  "purchaseDate": "2024-03-15",
  "purchasePrice": 1500.00,
  "accountingBookValue": 1500.00,
  "canRollback": false,
  "isDeleteEnabledForDate": true
}
```

</div>
</details>

<details>
<summary>getAsset</summary>

<div>

Retrieves a single fixed asset by its Xero-generated identifier, including full depreciation setting and detail records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Xero-generated fixed asset ID |
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
assets:Asset result = check xeroAssets->getAsset(
    "68f17094-af97-4f1b-b36b-013b45b6ad3c",
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"}
);
```

**Sample response:**

```json
{
  "assetId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
  "assetName": "Office Laptop",
  "assetNumber": "FA-0001",
  "assetTypeId": "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
  "assetStatus": "Registered",
  "purchaseDate": "2024-03-15",
  "purchasePrice": 1500.00,
  "accountingBookValue": 1200.00,
  "serialNumber": "SN-12345",
  "canRollback": true,
  "isDeleteEnabledForDate": false,
  "bookDepreciationSetting": {
    "depreciationMethod": "StraightLine",
    "averagingMethod": "ActualDays",
    "depreciationCalculationMethod": "Life",
    "effectiveLifeYears": 5,
    "depreciationRate": 0.20
  },
  "bookDepreciationDetail": {
    "depreciationStartDate": "2024-04-01",
    "costLimit": 1500.00,
    "residualValue": 0.00,
    "priorAccumDepreciationAmount": 100.00,
    "currentAccumDepreciationAmount": 200.00
  }
}
```

</div>
</details>

#### Asset Types

<details>
<summary>listAssetTypes</summary>

<div>

Returns all fixed asset types defined for the Xero organisation, including each type's depreciation settings and associated ledger account identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |

**Returns:** `AssetType[]|error`

**Sample code:**

```ballerina
assets:AssetType[] result = check xeroAssets->listAssetTypes(
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"}
);
```

**Sample response:**

```json
[
  {
    "assetTypeId": "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
    "assetTypeName": "Computer Equipment",
    "fixedAssetAccountId": "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b",
    "depreciationExpenseAccountId": "d6e59c0c-7a85-4c8e-b4a7-9f6e7d2b8a4c",
    "accumulatedDepreciationAccountId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "bookDepreciationSetting": {
      "depreciationMethod": "StraightLine",
      "averagingMethod": "ActualDays",
      "depreciationCalculationMethod": "Life",
      "effectiveLifeYears": 5
    },
    "locks": 0
  }
]
```

</div>
</details>

<details>
<summary>createAssetType</summary>

<div>

Creates a new fixed asset type with its depreciation settings. Supply an idempotency key header to safely retry the request without risk of creating a duplicate asset type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |
| `headers.idempotencyKey` | <code>string</code> | No | Idempotency key to prevent duplicate processing (128-character max) |
| `payload` | <code>AssetType</code> | Yes | Asset type to create |

**Returns:** `AssetType|error`

**Sample code:**

```ballerina
assets:AssetType result = check xeroAssets->createAssetType(
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"},
    {
        assetTypeName: "Computer Equipment",
        bookDepreciationSetting: {
            depreciationMethod: "StraightLine",
            averagingMethod: "ActualDays",
            depreciationCalculationMethod: "Life",
            effectiveLifeYears: 5
        }
    }
);
```

**Sample response:**

```json
{
  "assetTypeId": "5da209c5-5e19-4a43-b8c6-b9f4e9b79f5a",
  "assetTypeName": "Computer Equipment",
  "fixedAssetAccountId": "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b",
  "depreciationExpenseAccountId": "d6e59c0c-7a85-4c8e-b4a7-9f6e7d2b8a4c",
  "accumulatedDepreciationAccountId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "bookDepreciationSetting": {
    "depreciationMethod": "StraightLine",
    "averagingMethod": "ActualDays",
    "depreciationCalculationMethod": "Life",
    "effectiveLifeYears": 5
  },
  "locks": 0
}
```

</div>
</details>

#### Settings

<details>
<summary>getSettings</summary>

<div>

Retrieves the organisation-level fixed asset configuration settings, including the asset number prefix, the date depreciation calculations started, and default disposal accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.xeroTenantId` | <code>string</code> | Yes | Xero identifier for the tenant |

**Returns:** `Setting|error`

**Sample code:**

```ballerina
assets:Setting result = check xeroAssets->getSettings(
    {xeroTenantId: "b93b3328-a4a2-45a4-9d2c-6a8c3f1f5e3b"}
);
```

**Sample response:**

```json
{
  "assetNumberPrefix": "FA-",
  "assetStartDate": "2020-01-01",
  "assetNumberSequence": "0042",
  "defaultGainOnDisposalAccountId": "c3e4f5a6-b7c8-9d0e-f1a2-b3c4d5e6f7a8",
  "lastDepreciationDate": "2024-11-30",
  "defaultCapitalGainOnDisposalAccountId": "d4f5a6b7-c8d9-e0f1-a2b3-c4d5e6f7a8b9",
  "defaultLossOnDisposalAccountId": "e5a6b7c8-d9e0-f1a2-b3c4-d5e6f7a8b9c0",
  "optInForTax": false
}
```

</div>
</details>