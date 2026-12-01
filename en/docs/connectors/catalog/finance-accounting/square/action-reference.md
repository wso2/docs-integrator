---
connector: true
connector_name: "square"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Square connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Take payments, manage customers, orders, catalogs, invoices, locations, bookings, loyalty programs, subscriptions, team members and inventory through the Square Connect API. |

---

## Client

The `Client` connects to the Square Connect API (`https://connect.squareup.com`, or `https://connect.squareupsandbox.com` for the sandbox). It exposes 332 operations.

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
import ballerinax/square;

configurable string accessToken = ?;

final square:Client squareClient = check new ({
    auth: {
        token: accessToken
    }
});
```

### Operations

#### OAuth

<details>
<summary>revokeToken</summary>

<div>

RevokeToken.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RevokeTokenRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RevokeTokenResponse|error`

**Sample code:**

```ballerina
square:RevokeTokenResponse result = check squareClient->revokeToken({
    accessToken: "string",
    revokeOnlyAccessToken: false,
    merchantId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    clientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "success": false,
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>obtainToken</summary>

<div>

ObtainToken.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ObtainTokenRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ObtainTokenResponse|error`

**Sample code:**

```ballerina
square:ObtainTokenResponse result = check squareClient->obtainToken({
    grantType: "string",
    clientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    refreshToken: "string",
    migrationToken: "string"
});
```

**Sample response:**

```json
{
  "access_token": "string",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "refresh_token": "string",
  "short_lived": false,
  "refresh_token_expires_at": "string",
  "expires_at": "string"
}
```

</div>
</details>

<details>
<summary>retrieveTokenStatus</summary>

<div>

RetrieveTokenStatus.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTokenStatusResponse|error`

**Sample code:**

```ballerina
square:RetrieveTokenStatusResponse result = check squareClient->retrieveTokenStatus();
```

**Sample response:**

```json
{
  "expires_at": "string",
  "scopes": [
    "string"
  ],
  "merchant_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "client_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Orders

<details>
<summary>v1ListOrders</summary>

<div>

**Deprecated.** V1ListOrders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location to list online store orders for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `batchToken` | <code>string</code> | No | A pagination cursor to retrieve the next set of results for your original query to the endpoint. |
| `'limit` | <code>int</code> | No | The maximum number of payments to return in a single response. This value cannot exceed 200. |
| `'order` | <code>SortOrder</code> | No | The order in which payments are listed in the response. |

**Returns:** `V1Order[]|error`

**Sample code:**

```ballerina
square:V1Order[] result = check squareClient->v1ListOrders("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `V1Order[]`.

</div>
</details>

<details>
<summary>v1RetrieveOrder</summary>

<div>

**Deprecated.** V1RetrieveOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the order's associated location. |
| `orderId` | <code>string</code> | Yes | The order's Square-issued ID. You obtain this value from Order objects returned by the List Orders endpoint. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `V1Order|error`

**Sample code:**

```ballerina
square:V1Order result = check squareClient->v1RetrieveOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subtotal_money": {
    "amount": 1,
    "currency_code": "UNKNOWN_CURRENCY"
  },
  "btc_receive_address": "string",
  "created_at": "string",
  "promo_code": "200",
  "expires_at": "string",
  "updated_at": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>v1UpdateOrder</summary>

<div>

**Deprecated.** V1UpdateOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the order's associated location. |
| `orderId` | <code>string</code> | Yes | The order's Square-issued ID. You obtain this value from Order objects returned by the List Orders endpoint. |
| `payload` | <code>V1UpdateOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `V1Order|error`

**Sample code:**

```ballerina
square:V1Order result = check squareClient->v1UpdateOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    action: "COMPLETE",
    completedNote: "string",
    canceledNote: "string",
    shippedTrackingNumber: "INV-0001"
});
```

**Sample response:**

```json
{
  "subtotal_money": {
    "amount": 1,
    "currency_code": "UNKNOWN_CURRENCY"
  },
  "btc_receive_address": "string",
  "created_at": "string",
  "promo_code": "200",
  "expires_at": "string",
  "updated_at": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>createOrder</summary>

<div>

CreateOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateOrderResponse|error`

**Sample code:**

```ballerina
square:CreateOrderResponse result = check squareClient->createOrder({
    idempotencyKey: "string",
    'order: {
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>batchRetrieveOrders</summary>

<div>

BatchRetrieveOrders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveOrdersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveOrdersResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveOrdersResponse result = check squareClient->batchRetrieveOrders({
    orderIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "orders": [
    {
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>calculateOrder</summary>

<div>

CalculateOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CalculateOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CalculateOrderResponse|error`

**Sample code:**

```ballerina
square:CalculateOrderResponse result = check squareClient->calculateOrder({
    'order: {
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string"
    },
    proposedRewards: [{
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        rewardTierId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>cloneOrder</summary>

<div>

CloneOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CloneOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CloneOrderResponse|error`

**Sample code:**

```ballerina
square:CloneOrderResponse result = check squareClient->cloneOrder({
    orderId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    idempotencyKey: "string",
    version: 1
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>listOrderAttributeDefinitions</summary>

<div>

ListOrderCustomAttributeDefinitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Requests that all of the custom attributes be returned, or only those that are read-only or read-write. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |

**Returns:** `ListOrderCustomAttributeDefinitionsResponse|error`

**Sample code:**

```ballerina
square:ListOrderCustomAttributeDefinitionsResponse result = check squareClient->listOrderAttributeDefinitions();
```

**Sample response:**

```json
{
  "custom_attribute_definitions": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createOrderAttributeDefinition</summary>

<div>

CreateOrderCustomAttributeDefinition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateOrderCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateOrderCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:CreateOrderCustomAttributeDefinitionResponse result = check squareClient->createOrderAttributeDefinition({
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>retrieveOrderAttributeDefinition</summary>

<div>

RetrieveOrderCustomAttributeDefinition + 'key - The key of the custom attribute definition to retrieve.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | To enable [optimistic concurrency](https://developer.squareup.com/docs/build-basics/common-api-patterns/optimistic-concurrency) control, include this optional field and specify the current version of the custom attribute. |

**Returns:** `RetrieveOrderCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:RetrieveOrderCustomAttributeDefinitionResponse result = check squareClient->retrieveOrderAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>updateOrderAttributeDefinition</summary>

<div>

UpdateOrderCustomAttributeDefinition + 'key - The key of the custom attribute definition to update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpdateOrderCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateOrderCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:UpdateOrderCustomAttributeDefinitionResponse result = check squareClient->updateOrderAttributeDefinition("string", {
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>deleteOrderAttributeDefinition</summary>

<div>

DeleteOrderCustomAttributeDefinition + 'key - The key of the custom attribute definition to delete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteOrderCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:DeleteOrderCustomAttributeDefinitionResponse result = check squareClient->deleteOrderAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkDeleteOrderCustomAttributes</summary>

<div>

BulkDeleteOrderCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteOrderCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteOrderCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkDeleteOrderCustomAttributesResponse result = check squareClient->bulkDeleteOrderCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "values": {},
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpsertOrderCustomAttributes</summary>

<div>

BulkUpsertOrderCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpsertOrderCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpsertOrderCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkUpsertOrderCustomAttributesResponse result = check squareClient->bulkUpsertOrderCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "values": {},
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchOrders</summary>

<div>

SearchOrders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchOrdersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchOrdersResponse|error`

**Sample code:**

```ballerina
square:SearchOrdersResponse result = check squareClient->searchOrders({
    cursor: "string",
    locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    query: {
        sort: {
            sortField: "CREATED_AT"
        }
    },
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "order_entries": [
    {
      "order_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "version": 1,
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "orders": [
    {
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveOrder</summary>

<div>

RetrieveOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the order to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveOrderResponse|error`

**Sample code:**

```ballerina
square:RetrieveOrderResponse result = check squareClient->retrieveOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateOrder</summary>

<div>

UpdateOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the order to update. |
| `payload` | <code>UpdateOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateOrderResponse|error`

**Sample code:**

```ballerina
square:UpdateOrderResponse result = check squareClient->updateOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    fieldsToClear: ["string"],
    idempotencyKey: "string",
    'order: {
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>listOrderCustomAttributes</summary>

<div>

ListOrderCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the target [order](entity:Order). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Requests that all of the custom attributes be returned, or only those that are read-only or read-write. |
| `withDefinitions` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |

**Returns:** `ListOrderCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:ListOrderCustomAttributesResponse result = check squareClient->listOrderCustomAttributes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attributes": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveOrderCustomAttribute</summary>

<div>

RetrieveOrderCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the target [order](entity:Order). |
| `customAttributeKey` | <code>string</code> | Yes | The key of the custom attribute to retrieve. This key must match the key of an. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `withDefinition` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `version` | <code>int</code> | No | To enable [optimistic concurrency](https://developer.squareup.com/docs/build-basics/common-api-patterns/optimistic-concurrency) control, include this optional field and specify the current version of the custom attribute. |

**Returns:** `RetrieveOrderCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:RetrieveOrderCustomAttributeResponse result = check squareClient->retrieveOrderCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertOrderCustomAttribute</summary>

<div>

UpsertOrderCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the target [order](entity:Order). |
| `customAttributeKey` | <code>string</code> | Yes | The key of the custom attribute to create or update. This key must match the key. |
| `payload` | <code>UpsertOrderCustomAttributeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertOrderCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:UpsertOrderCustomAttributeResponse result = check squareClient->upsertOrderCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    customAttribute: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteOrderCustomAttribute</summary>

<div>

DeleteOrderCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the target [order](entity:Order). |
| `customAttributeKey` | <code>string</code> | Yes | The key of the custom attribute to delete. This key must match the key of an. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteOrderCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:DeleteOrderCustomAttributeResponse result = check squareClient->deleteOrderCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>payOrder</summary>

<div>

PayOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The ID of the order being paid. |
| `payload` | <code>PayOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PayOrderResponse|error`

**Sample code:**

```ballerina
square:PayOrderResponse result = check squareClient->payOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    paymentIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    orderVersion: 1
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "order": {
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  }
}
```

</div>
</details>

#### Apple Pay

<details>
<summary>registerDomain</summary>

<div>

RegisterDomain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RegisterDomainRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RegisterDomainResponse|error`

**Sample code:**

```ballerina
square:RegisterDomainResponse result = check squareClient->registerDomain({
    domainName: "Sample name"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "status": "PENDING"
}
```

</div>
</details>

#### Bank accounts

<details>
<summary>listBankAccounts</summary>

<div>

ListBankAccounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor returned by a previous call to this endpoint. Use it in the next `ListBankAccounts` request to retrieve the next set of results. See the [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination) guide for more information. |
| `'limit` | <code>int</code> | No | Upper limit on the number of bank accounts to return in the response. Currently, 1000 is the largest supported limit. You can specify a limit of up to 1000 bank accounts. This is also the default limit. |
| `customerId` | <code>string</code> | No | Customer ID. You can specify this optional filter to retrieve only the linked bank accounts belonging to a specific customer. |
| `locationId` | <code>string</code> | No | Location ID. You can specify this optional filter to retrieve only the linked bank accounts belonging to a specific location. |

**Returns:** `ListBankAccountsResponse|error`

**Sample code:**

```ballerina
square:ListBankAccountsResponse result = check squareClient->listBankAccounts();
```

**Sample response:**

```json
{
  "cursor": "string",
  "bank_accounts": [
    {
      "country": "ZZ",
      "account_type": "CHECKING",
      "creditable": false,
      "primary_bank_identification_number": "INV-0001",
      "debitable": false,
      "currency": "UNKNOWN_CURRENCY",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "account_number_suffix": "INV-0001",
      "holder_name": "Sample name",
      "status": "VERIFICATION_IN_PROGRESS"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBankAccount</summary>

<div>

CreateBankAccount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateBankAccountRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateBankAccountResponse|error`

**Sample code:**

```ballerina
square:CreateBankAccountResponse result = check squareClient->createBankAccount({
    idempotencyKey: "string",
    sourceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    customerId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "bank_account": {
    "country": "ZZ",
    "account_type": "CHECKING",
    "creditable": false,
    "primary_bank_identification_number": "INV-0001",
    "debitable": false,
    "currency": "UNKNOWN_CURRENCY",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "account_number_suffix": "INV-0001",
    "holder_name": "Sample name",
    "status": "VERIFICATION_IN_PROGRESS"
  }
}
```

</div>
</details>

<details>
<summary>getBankAccountByV1Id</summary>

<div>

GetBankAccountByV1Id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `v1BankAccountId` | <code>string</code> | Yes | Connect V1 ID of the desired `BankAccount`. For more information, see. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetBankAccountByV1IdResponse|error`

**Sample code:**

```ballerina
square:GetBankAccountByV1IdResponse result = check squareClient->getBankAccountByV1Id("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "bank_account": {
    "country": "ZZ",
    "account_type": "CHECKING",
    "creditable": false,
    "primary_bank_identification_number": "INV-0001",
    "debitable": false,
    "currency": "UNKNOWN_CURRENCY",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "account_number_suffix": "INV-0001",
    "holder_name": "Sample name",
    "status": "VERIFICATION_IN_PROGRESS"
  }
}
```

</div>
</details>

<details>
<summary>getBankAccount</summary>

<div>

GetBankAccount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bankAccountId` | <code>string</code> | Yes | Square-issued ID of the desired `BankAccount`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetBankAccountResponse|error`

**Sample code:**

```ballerina
square:GetBankAccountResponse result = check squareClient->getBankAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "bank_account": {
    "country": "ZZ",
    "account_type": "CHECKING",
    "creditable": false,
    "primary_bank_identification_number": "INV-0001",
    "debitable": false,
    "currency": "UNKNOWN_CURRENCY",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "account_number_suffix": "INV-0001",
    "holder_name": "Sample name",
    "status": "VERIFICATION_IN_PROGRESS"
  }
}
```

</div>
</details>

<details>
<summary>disableBankAccount</summary>

<div>

DisableBankAccount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bankAccountId` | <code>string</code> | Yes | The ID of the bank account to disable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DisableBankAccountResponse|error`

**Sample code:**

```ballerina
square:DisableBankAccountResponse result = check squareClient->disableBankAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "bank_account": {
    "country": "ZZ",
    "account_type": "CHECKING",
    "creditable": false,
    "primary_bank_identification_number": "INV-0001",
    "debitable": false,
    "currency": "UNKNOWN_CURRENCY",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "account_number_suffix": "INV-0001",
    "holder_name": "Sample name",
    "status": "VERIFICATION_IN_PROGRESS"
  }
}
```

</div>
</details>

#### Bookings

<details>
<summary>listBookings</summary>

<div>

ListBookings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor from the preceding response to return the next page of the results. Do not set this when retrieving the first page of the results. |
| `'limit` | <code>int</code> | No | The maximum number of results per page to return in a paged response. |
| `startAtMin` | <code>string</code> | No | The RFC 3339 timestamp specifying the earliest of the start time. If this is not set, the current time is used. |
| `customerId` | <code>string</code> | No | The [customer](entity:Customer) for whom to retrieve bookings. If this is not set, bookings for all customers are retrieved. |
| `teamMemberId` | <code>string</code> | No | The team member for whom to retrieve bookings. If this is not set, bookings of all members are retrieved. |
| `startAtMax` | <code>string</code> | No | The RFC 3339 timestamp specifying the latest of the start time. If this is not set, the time of 31 days after `start_at_min` is used. |
| `locationId` | <code>string</code> | No | The location for which to retrieve bookings. If this is not set, all locations' bookings are retrieved. |

**Returns:** `ListBookingsResponse|error`

**Sample code:**

```ballerina
square:ListBookingsResponse result = check squareClient->listBookings();
```

**Sample response:**

```json
{
  "cursor": "string",
  "bookings": [
    {
      "created_at": "string",
      "customer_note": "string",
      "source": "FIRST_PARTY_MERCHANT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBooking</summary>

<div>

CreateBooking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateBookingRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateBookingResponse|error`

**Sample code:**

```ballerina
square:CreateBookingResponse result = check squareClient->createBooking({
    booking: {
        createdAt: "string",
        customerNote: "string",
        'source: "FIRST_PARTY_MERCHANT"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "booking": {
    "created_at": "string",
    "customer_note": "string",
    "source": "FIRST_PARTY_MERCHANT"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchAvailability</summary>

<div>

SearchAvailability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchAvailabilityRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchAvailabilityResponse|error`

**Sample code:**

```ballerina
square:SearchAvailabilityResponse result = check squareClient->searchAvailability({
    query: {
        filter: {
            startAtRange: {}
        }
    }
});
```

**Sample response:**

```json
{
  "availabilities": [
    {
      "appointment_segments": [
        {
          "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }
      ],
      "start_at": "string",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkRetrieveBookings</summary>

<div>

BulkRetrieveBookings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkRetrieveBookingsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkRetrieveBookingsResponse|error`

**Sample code:**

```ballerina
square:BulkRetrieveBookingsResponse result = check squareClient->bulkRetrieveBookings({
    bookingIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveBusinessBookingProfile</summary>

<div>

RetrieveBusinessBookingProfile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveBusinessBookingProfileResponse|error`

**Sample code:**

```ballerina
square:RetrieveBusinessBookingProfileResponse result = check squareClient->retrieveBusinessBookingProfile();
```

**Sample response:**

```json
{
  "business_booking_profile": {
    "allow_user_cancel": false,
    "booking_enabled": false,
    "support_seller_level_writes": false
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listBookingAttributeDefinitions</summary>

<div>

ListBookingCustomAttributeDefinitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListBookingCustomAttributeDefinitionsResponse|error`

**Sample code:**

```ballerina
square:ListBookingCustomAttributeDefinitionsResponse result = check squareClient->listBookingAttributeDefinitions();
```

**Sample response:**

```json
{
  "cursor": "string",
  "custom_attribute_definitions": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBookingAttributeDefinition</summary>

<div>

CreateBookingCustomAttributeDefinition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateBookingCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateBookingCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:CreateBookingCustomAttributeDefinitionResponse result = check squareClient->createBookingAttributeDefinition({
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>retrieveBookingAttributeDefinition</summary>

<div>

RetrieveBookingCustomAttributeDefinition + 'key - The key of the custom attribute definition to retrieve. If the requesting application is not the definition owner, you must use the qualified key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The current version of the custom attribute definition, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveBookingCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:RetrieveBookingCustomAttributeDefinitionResponse result = check squareClient->retrieveBookingAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>updateBookingAttributeDefinition</summary>

<div>

UpdateBookingCustomAttributeDefinition + 'key - The key of the custom attribute definition to update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpdateBookingCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateBookingCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:UpdateBookingCustomAttributeDefinitionResponse result = check squareClient->updateBookingAttributeDefinition("string", {
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>deleteBookingAttributeDefinition</summary>

<div>

DeleteBookingCustomAttributeDefinition + 'key - The key of the custom attribute definition to delete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteBookingCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:DeleteBookingCustomAttributeDefinitionResponse result = check squareClient->deleteBookingAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkDeleteBookingCustomAttributes</summary>

<div>

BulkDeleteBookingCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteBookingCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteBookingCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkDeleteBookingCustomAttributesResponse result = check squareClient->bulkDeleteBookingCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpsertBookingCustomAttributes</summary>

<div>

BulkUpsertBookingCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpsertBookingCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpsertBookingCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkUpsertBookingCustomAttributesResponse result = check squareClient->bulkUpsertBookingCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listLocationBookingProfiles</summary>

<div>

ListLocationBookingProfiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor from the preceding response to return the next page of the results. Do not set this when retrieving the first page of the results. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a paged response. |

**Returns:** `ListLocationBookingProfilesResponse|error`

**Sample code:**

```ballerina
square:ListLocationBookingProfilesResponse result = check squareClient->listLocationBookingProfiles();
```

**Sample response:**

```json
{
  "cursor": "string",
  "location_booking_profiles": [
    {
      "online_booking_enabled": false,
      "booking_site_url": "https://example.com/resource",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLocationBookingProfile</summary>

<div>

RetrieveLocationBookingProfile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location to retrieve the booking profile. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLocationBookingProfileResponse|error`

**Sample code:**

```ballerina
square:RetrieveLocationBookingProfileResponse result = check squareClient->retrieveLocationBookingProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "location_booking_profile": {
    "online_booking_enabled": false,
    "booking_site_url": "https://example.com/resource",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTeamMemberBookingProfiles</summary>

<div>

ListTeamMemberBookingProfiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor from the preceding response to return the next page of the results. Do not set this when retrieving the first page of the results. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a paged response. |
| `bookableOnly` | <code>boolean</code> | No | Indicates whether to include only bookable team members in the returned result (`true`) or not (`false`). Defaults to `false`. |
| `locationId` | <code>string</code> | No | Indicates whether to include only team members enabled at the given location in the returned result. |

**Returns:** `ListTeamMemberBookingProfilesResponse|error`

**Sample code:**

```ballerina
square:ListTeamMemberBookingProfilesResponse result = check squareClient->listTeamMemberBookingProfiles();
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "team_member_booking_profiles": [
    {
      "description": "Sample description",
      "is_bookable": false,
      "profile_image_url": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkRetrieveTeamMemberBookingProfiles</summary>

<div>

BulkRetrieveTeamMemberBookingProfiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkRetrieveTeamMemberBookingProfilesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkRetrieveTeamMemberBookingProfilesResponse|error`

**Sample code:**

```ballerina
square:BulkRetrieveTeamMemberBookingProfilesResponse result = check squareClient->bulkRetrieveTeamMemberBookingProfiles({
    teamMemberIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveTeamMemberBookingProfile</summary>

<div>

RetrieveTeamMemberBookingProfile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamMemberId` | <code>string</code> | Yes | The ID of the team member to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTeamMemberBookingProfileResponse|error`

**Sample code:**

```ballerina
square:RetrieveTeamMemberBookingProfileResponse result = check squareClient->retrieveTeamMemberBookingProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "team_member_booking_profile": {
    "description": "Sample description",
    "is_bookable": false,
    "profile_image_url": "https://example.com/resource"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveBooking</summary>

<div>

RetrieveBooking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the [Booking](entity:Booking) object representing the to-be-retrieved booking. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveBookingResponse|error`

**Sample code:**

```ballerina
square:RetrieveBookingResponse result = check squareClient->retrieveBooking("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "booking": {
    "created_at": "string",
    "customer_note": "string",
    "source": "FIRST_PARTY_MERCHANT"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateBooking</summary>

<div>

UpdateBooking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the [Booking](entity:Booking) object representing the to-be-updated booking. |
| `payload` | <code>UpdateBookingRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateBookingResponse|error`

**Sample code:**

```ballerina
square:UpdateBookingResponse result = check squareClient->updateBooking("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    booking: {
        createdAt: "string",
        customerNote: "string",
        'source: "FIRST_PARTY_MERCHANT"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "booking": {
    "created_at": "string",
    "customer_note": "string",
    "source": "FIRST_PARTY_MERCHANT"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelBooking</summary>

<div>

CancelBooking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the [Booking](entity:Booking) object representing the to-be-cancelled booking. |
| `payload` | <code>CancelBookingRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelBookingResponse|error`

**Sample code:**

```ballerina
square:CancelBookingResponse result = check squareClient->cancelBooking("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    bookingVersion: 1,
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "booking": {
    "created_at": "string",
    "customer_note": "string",
    "source": "FIRST_PARTY_MERCHANT"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listBookingCustomAttributes</summary>

<div>

ListBookingCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the target [booking](entity:Booking). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `withDefinitions` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListBookingCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:ListBookingCustomAttributesResponse result = check squareClient->listBookingCustomAttributes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attributes": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveBookingCustomAttribute</summary>

<div>

RetrieveBookingCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the target [booking](entity:Booking). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `withDefinition` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of the custom attribute. Set this parameter to `true` to get the name and description of the custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `version` | <code>int</code> | No | The current version of the custom attribute, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveBookingCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:RetrieveBookingCustomAttributeResponse result = check squareClient->retrieveBookingCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertBookingCustomAttribute</summary>

<div>

UpsertBookingCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the target [booking](entity:Booking). |
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpsertBookingCustomAttributeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertBookingCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:UpsertBookingCustomAttributeResponse result = check squareClient->upsertBookingCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    customAttribute: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteBookingCustomAttribute</summary>

<div>

DeleteBookingCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookingId` | <code>string</code> | Yes | The ID of the target [booking](entity:Booking). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteBookingCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:DeleteBookingCustomAttributeResponse result = check squareClient->deleteBookingCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Cards

<details>
<summary>listCards</summary>

<div>

ListCards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for your original query. See [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination) for more information. |
| `includeDisabled` | <code>boolean</code> | No | Includes disabled cards. By default, all enabled cards owned by the merchant are returned. Defaults to `false`. |
| `referenceId` | <code>string</code> | No | Limit results to cards associated with the reference_id supplied. |
| `customerId` | <code>string</code> | No | Limit results to cards associated with the customer supplied. By default, all cards owned by the merchant are returned. |
| `sortOrder` | <code>SortOrder</code> | No | Sorts the returned list by when the card was created with the specified order. This field defaults to ASC. |

**Returns:** `ListCardsResponse|error`

**Sample code:**

```ballerina
square:ListCardsResponse result = check squareClient->listCards();
```

**Sample response:**

```json
{
  "cursor": "string",
  "cards": [
    {
      "hsa_fsa": false,
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "card_co_brand": "UNKNOWN"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCard</summary>

<div>

CreateCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateCardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCardResponse|error`

**Sample code:**

```ballerina
square:CreateCardResponse result = check squareClient->createCard({
    idempotencyKey: "string",
    sourceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    card: {
        hsaFsa: false,
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        cardCoBrand: "UNKNOWN"
    },
    verificationToken: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "card": {
    "hsa_fsa": false,
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "card_co_brand": "UNKNOWN"
  }
}
```

</div>
</details>

<details>
<summary>retrieveCard</summary>

<div>

RetrieveCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `cardId` | <code>string</code> | Yes | Unique ID for the desired Card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveCardResponse|error`

**Sample code:**

```ballerina
square:RetrieveCardResponse result = check squareClient->retrieveCard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "card": {
    "hsa_fsa": false,
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "card_co_brand": "UNKNOWN"
  }
}
```

</div>
</details>

<details>
<summary>disableCard</summary>

<div>

DisableCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `cardId` | <code>string</code> | Yes | Unique ID for the desired Card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DisableCardResponse|error`

**Sample code:**

```ballerina
square:DisableCardResponse result = check squareClient->disableCard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "card": {
    "hsa_fsa": false,
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "card_co_brand": "UNKNOWN"
  }
}
```

</div>
</details>

#### Cash drawers

<details>
<summary>listCashDrawerShifts</summary>

<div>

ListCashDrawerShifts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | Opaque cursor for fetching the next page of results. |
| `endTime` | <code>string</code> | No | The exclusive end date of the query on opened_at, in ISO 8601 format. |
| `'limit` | <code>int</code> | No | Number of cash drawer shift events in a page of results (200 by default, 1000 max). |
| `beginTime` | <code>string</code> | No | The inclusive start time of the query on opened_at, in ISO 8601 format. |
| `sortOrder` | <code>SortOrder</code> | No | The order in which cash drawer shifts are listed in the response, based on their opened_at field. Default value: ASC. |
| `locationId` | <code>string</code> | Yes | The ID of the location to query for a list of cash drawer shifts. |

**Returns:** `ListCashDrawerShiftsResponse|error`

**Sample code:**

```ballerina
square:ListCashDrawerShiftsResponse result = check squareClient->listCashDrawerShifts(locationId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "cash_drawer_shifts": [
    {
      "opened_at": "string",
      "closed_at": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveCashDrawerShift</summary>

<div>

RetrieveCashDrawerShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shiftId` | <code>string</code> | Yes | The shift ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `locationId` | <code>string</code> | Yes | The ID of the location to retrieve cash drawer shifts from. |

**Returns:** `RetrieveCashDrawerShiftResponse|error`

**Sample code:**

```ballerina
square:RetrieveCashDrawerShiftResponse result = check squareClient->retrieveCashDrawerShift("3fa85f64-5717-4562-b3fc-2c963f66afa6", locationId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cash_drawer_shift": {
    "closed_at": "string",
    "description": "Sample description",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCashDrawerShiftEvents</summary>

<div>

ListCashDrawerShiftEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shiftId` | <code>string</code> | Yes | The shift ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | Opaque cursor for fetching the next page of results. |
| `'limit` | <code>int</code> | No | Number of resources to be returned in a page of results (200 by default, 1000 max). |
| `locationId` | <code>string</code> | Yes | The ID of the location to list cash drawer shifts for. |

**Returns:** `ListCashDrawerShiftEventsResponse|error`

**Sample code:**

```ballerina
square:ListCashDrawerShiftEventsResponse result = check squareClient->listCashDrawerShiftEvents("3fa85f64-5717-4562-b3fc-2c963f66afa6", locationId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "cash_drawer_shift_events": [
    {
      "event_type": "NO_SALE",
      "created_at": "string",
      "description": "Sample description"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Catalog

<details>
<summary>batchDeleteCatalogObjects</summary>

<div>

BatchDeleteCatalogObjects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchDeleteCatalogObjectsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchDeleteCatalogObjectsResponse|error`

**Sample code:**

```ballerina
square:BatchDeleteCatalogObjectsResponse result = check squareClient->batchDeleteCatalogObjects({
    objectIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "deleted_object_ids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "deleted_at": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>batchRetrieveCatalogObjects</summary>

<div>

BatchRetrieveCatalogObjects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveCatalogObjectsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveCatalogObjectsResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveCatalogObjectsResponse result = check squareClient->batchRetrieveCatalogObjects({
    objectIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    catalogVersion: 1,
    includeOptions: {
        include: ["INCLUDE_NESTED_MODIFIERS"]
    },
    includeCategoryPathToRoot: false
});
```

**Sample response:**

```json
{
  "included_resources": {
    "nested_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ],
    "ancestor_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "related_objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>batchUpsertCatalogObjects</summary>

<div>

BatchUpsertCatalogObjects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchUpsertCatalogObjectsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchUpsertCatalogObjectsResponse|error`

**Sample code:**

```ballerina
square:BatchUpsertCatalogObjectsResponse result = check squareClient->batchUpsertCatalogObjects({
    batches: [{
        objects: [{
            'type: "ITEM",
            id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }]
    }],
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "id_mappings": [
    {
      "client_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "updated_at": "2026-01-15T00:00:00",
  "objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCatalogImage</summary>

<div>

CreateCatalogImage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CatalogImagesBody</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCatalogImageResponse|error`

**Sample code:**

```ballerina
square:CreateCatalogImageResponse result = check squareClient->createCatalogImage({
    request: {
        image: {
            'type: "ITEM",
            id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        },
        idempotencyKey: "string",
        isPrimary: false
    },
    imageFile: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "image": {
    "type": "ITEM",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "subscription_plan_variation_data": {
      "name": "Sample name",
      "phases": [
        {
          "cadence": "DAILY"
        }
      ]
    }
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateCatalogImage</summary>

<div>

UpdateCatalogImage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `imageId` | <code>string</code> | Yes | The ID of the `CatalogImage` object to update the encapsulated image file. |
| `payload` | <code>ImagesimageIdBody</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateCatalogImageResponse|error`

**Sample code:**

```ballerina
square:UpdateCatalogImageResponse result = check squareClient->updateCatalogImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    request: {
        idempotencyKey: "string"
    },
    imageFile: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "image": {
    "type": "ITEM",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "subscription_plan_variation_data": {
      "name": "Sample name",
      "phases": [
        {
          "cadence": "DAILY"
        }
      ]
    }
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>catalogInfo</summary>

<div>

CatalogInfo.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CatalogInfoResponse|error`

**Sample code:**

```ballerina
square:CatalogInfoResponse result = check squareClient->catalogInfo();
```

**Sample response:**

```json
{
  "standard_unit_description_group": {
    "language_code": "200"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "limits": {
    "batch_delete_max_object_ids": 1,
    "batch_upsert_max_total_objects": 1,
    "update_item_taxes_max_taxes_to_enable": 1
  }
}
```

</div>
</details>

<details>
<summary>listCatalog</summary>

<div>

ListCatalog.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor returned in the previous response. Leave unset for an initial request. The page size is currently set to be 100. See [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination) for more information. |
| `catalogVersion` | <code>int</code> | No | The specific version of the catalog objects to be included in the response. This allows you to retrieve historical versions of objects. The specified version value is matched against the [CatalogObject](entity:CatalogObject)s' `version` attribute. If not included, results will be from the current version of the catalog. |
| `types` | <code>string</code> | No | An optional case-insensitive, comma-separated list of object types to retrieve. The valid values are defined in the [CatalogObjectType](entity:CatalogObjectType) enum, for example, `ITEM`, `ITEM_VARIATION`, `CATEGORY`, `DISCOUNT`, `TAX`, `MODIFIER`, `MODIFIER_LIST`, `IMAGE`, etc. If this is unspecified, the operation returns objects of all the top level types at the version of the Square API used to make the request. Object types that are nested onto other object types are not included in the defaults. At the current API version the default object types are: ITEM, CATEGORY, TAX, DISCOUNT, MODIFIER_LIST, PRICING_RULE, PRODUCT_SET, TIME_PERIOD, MEASUREMENT_UNIT, SUBSCRIPTION_PLAN, ITEM_OPTION, CUSTOM_ATTRIBUTE_DEFINITION, QUICK_AMOUNT_SETTINGS. |

**Returns:** `ListCatalogResponse|error`

**Sample code:**

```ballerina
square:ListCatalogResponse result = check squareClient->listCatalog();
```

**Sample response:**

```json
{
  "cursor": "string",
  "objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertCatalogObject</summary>

<div>

UpsertCatalogObject.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpsertCatalogObjectRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertCatalogObjectResponse|error`

**Sample code:**

```ballerina
square:UpsertCatalogObjectResponse result = check squareClient->upsertCatalogObject({
    idempotencyKey: "string",
    'object: {
        'type: "ITEM",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        subscriptionPlanVariationData: {
            name: "Sample name",
            phases: [{
                cadence: "DAILY"
            }]
        }
    }
});
```

**Sample response:**

```json
{
  "id_mappings": [
    {
      "client_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "catalog_object": {
    "type": "ITEM",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "subscription_plan_variation_data": {
      "name": "Sample name",
      "phases": [
        {
          "cadence": "DAILY"
        }
      ]
    }
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveCatalogObject</summary>

<div>

RetrieveCatalogObject.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectId` | <code>string</code> | Yes | The object ID of any type of catalog objects to be retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `catalogVersion` | <code>int</code> | No | Requests objects as of a specific version of the catalog. This allows you to retrieve historical versions of objects. The value to retrieve a specific version of an object can be found in the version field of [CatalogObject](entity:CatalogObject)s. If not included, results will be from the current version of the catalog. |
| `includeCategoryPathToRoot` | <code>boolean</code> | No | Specifies whether or not to include the `path_to_root` list for each returned category instance. The `path_to_root` list consists of `CategoryPathToRootNode` objects and specifies the path that starts with the immediate parent category of the returned category and ends with its root category. If the returned category is a top-level category, the `path_to_root` list is empty and is not returned in the response payload. Defaults to `false`. |
| `includeRelatedObjects` | <code>boolean</code> | No | If `true`, the response will include additional objects that are related to the requested objects. Related objects are defined as any objects referenced by ID by the results in the `objects` field of the response. These objects are put in the `related_objects` field. Setting this to `true` is helpful when the objects are needed for immediate display to a user. This process only goes one level deep. Objects referenced by the related objects will not be included. For example, if the `objects` field of the response contains a CatalogItem, its associated CatalogCategory objects, CatalogTax objects, CatalogImage objects and CatalogModifierLists will be returned in the `related_objects` field of the response. If the `objects` field of the response contains a CatalogItemVariation, its parent CatalogItem will be returned in the `related_objects` field of the response. Default value: `false`. Defaults to `false`. |

**Returns:** `RetrieveCatalogObjectResponse|error`

**Sample code:**

```ballerina
square:RetrieveCatalogObjectResponse result = check squareClient->retrieveCatalogObject("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "related_objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "object": {
    "type": "ITEM",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "subscription_plan_variation_data": {
      "name": "Sample name",
      "phases": [
        {
          "cadence": "DAILY"
        }
      ]
    }
  }
}
```

</div>
</details>

<details>
<summary>deleteCatalogObject</summary>

<div>

DeleteCatalogObject.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectId` | <code>string</code> | Yes | The ID of the catalog object to be deleted. When an object is deleted, other. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteCatalogObjectResponse|error`

**Sample code:**

```ballerina
square:DeleteCatalogObjectResponse result = check squareClient->deleteCatalogObject("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "deleted_object_ids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "deleted_at": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchCatalogObjects</summary>

<div>

SearchCatalogObjects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchCatalogObjectsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchCatalogObjectsResponse|error`

**Sample code:**

```ballerina
square:SearchCatalogObjectsResponse result = check squareClient->searchCatalogObjects({
    cursor: "string",
    objectTypes: ["ITEM"],
    includeOptions: {
        include: ["INCLUDE_NESTED_MODIFIERS"]
    },
    query: {
        exactQuery: {
            attributeName: "Sample name",
            attributeValue: "string"
        },
        textQuery: {
            keywords: ["string"]
        },
        itemsForTaxQuery: {
            taxIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
        }
    }
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "included_resources": {
    "nested_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ],
    "ancestor_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "related_objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "objects": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "latest_time": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchCatalogItems</summary>

<div>

SearchCatalogItems.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchCatalogItemsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchCatalogItemsResponse|error`

**Sample code:**

```ballerina
square:SearchCatalogItemsResponse result = check squareClient->searchCatalogItems({
    cursor: "string",
    archivedState: "ARCHIVED_STATE_NOT_ARCHIVED",
    includeOptions: {
        include: ["INCLUDE_NESTED_MODIFIERS"]
    },
    stockLevels: ["OUT"]
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "included_resources": {
    "nested_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ],
    "ancestor_modifiers": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "matched_variation_ids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "items": [
    {
      "type": "ITEM",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscription_plan_variation_data": {
        "name": "Sample name",
        "phases": [
          {
            "cadence": "DAILY"
          }
        ]
      }
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateItemModifierLists</summary>

<div>

UpdateItemModifierLists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateItemModifierListsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateItemModifierListsResponse|error`

**Sample code:**

```ballerina
square:UpdateItemModifierListsResponse result = check squareClient->updateItemModifierLists({
    itemIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    modifierListsToEnable: ["string"],
    modifierListsToDisable: ["string"]
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateItemTaxes</summary>

<div>

UpdateItemTaxes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateItemTaxesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateItemTaxesResponse|error`

**Sample code:**

```ballerina
square:UpdateItemTaxesResponse result = check squareClient->updateItemTaxes({
    itemIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    taxesToDisable: ["string"],
    taxesToEnable: ["string"]
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Channels

<details>
<summary>listChannels</summary>

<div>

ListChannels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | Cursor to fetch the next result. |
| `referenceId` | <code>string</code> | No | Id of reference associated to channel. |
| `'limit` | <code>int</code> | No | Maximum number of results to return. When not provided the returned results will be cap at 100 channels. |
| `referenceType` | <code>ReferenceType</code> | No | Type of reference associated to channel. |
| `status` | <code>ChannelStatus</code> | No | Status of channel. |

**Returns:** `ListChannelsResponse|error`

**Sample code:**

```ballerina
square:ListChannelsResponse result = check squareClient->listChannels();
```

**Sample response:**

```json
{
  "cursor": "string",
  "channels": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkRetrieveChannels</summary>

<div>

BulkRetrieveChannels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkRetrieveChannelsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkRetrieveChannelsResponse|error`

**Sample code:**

```ballerina
square:BulkRetrieveChannelsResponse result = check squareClient->bulkRetrieveChannels({
    channelIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveChannel</summary>

<div>

RetrieveChannel.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `channelId` | <code>string</code> | Yes | A channel id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveChannelResponse|error`

**Sample code:**

```ballerina
square:RetrieveChannelResponse result = check squareClient->retrieveChannel("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "channel": {
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Customers

<details>
<summary>listCustomers</summary>

<div>

ListCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `sortField` | <code>CustomerSortField</code> | No | Indicates how customers should be sorted. The default value is `DEFAULT`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single page. This limit is advisory. The response might contain more or fewer results. If the specified limit is less than 1 or greater than 100, Square returns a `400 VALUE_TOO_LOW` or `400 VALUE_TOO_HIGH` error. The default value is 100. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `count` | <code>boolean</code> | No | Indicates whether to return the total count of customers in the `count` field of the response. The default value is `false`. Defaults to `false`. |
| `sortOrder` | <code>SortOrder</code> | No | Indicates whether customers should be sorted in ascending (`ASC`) or descending (`DESC`) order. The default value is `ASC`. |

**Returns:** `ListCustomersResponse|error`

**Sample code:**

```ballerina
square:ListCustomersResponse result = check squareClient->listCustomers();
```

**Sample response:**

```json
{
  "cursor": "string",
  "count": 1,
  "customers": [
    {
      "birthday": "string",
      "note": "string",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomer</summary>

<div>

CreateCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateCustomerRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCustomerResponse|error`

**Sample code:**

```ballerina
square:CreateCustomerResponse result = check squareClient->createCustomer({
    birthday: "string",
    note: "string",
    emailAddress: "user@example.com",
    address: {
        country: "ZZ",
        administrativeDistrictLevel3: "string",
        locality: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "customer": {
    "birthday": "string",
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>bulkCreateCustomers</summary>

<div>

BulkCreateCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkCreateCustomersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkCreateCustomersResponse|error`

**Sample code:**

```ballerina
square:BulkCreateCustomersResponse result = check squareClient->bulkCreateCustomers({
    customers: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkDeleteCustomers</summary>

<div>

BulkDeleteCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteCustomersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteCustomersResponse|error`

**Sample code:**

```ballerina
square:BulkDeleteCustomersResponse result = check squareClient->bulkDeleteCustomers({
    customerIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkRetrieveCustomers</summary>

<div>

BulkRetrieveCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkRetrieveCustomersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkRetrieveCustomersResponse|error`

**Sample code:**

```ballerina
square:BulkRetrieveCustomersResponse result = check squareClient->bulkRetrieveCustomers({
    customerIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpdateCustomers</summary>

<div>

BulkUpdateCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpdateCustomersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpdateCustomersResponse|error`

**Sample code:**

```ballerina
square:BulkUpdateCustomersResponse result = check squareClient->bulkUpdateCustomers({
    customers: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCustomerAttributeDefinitions</summary>

<div>

ListCustomerCustomAttributeDefinitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListCustomerCustomAttributeDefinitionsResponse|error`

**Sample code:**

```ballerina
square:ListCustomerCustomAttributeDefinitionsResponse result = check squareClient->listCustomerAttributeDefinitions();
```

**Sample response:**

```json
{
  "cursor": "string",
  "custom_attribute_definitions": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomerAttributeDefinition</summary>

<div>

CreateCustomerCustomAttributeDefinition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateCustomerCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCustomerCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:CreateCustomerCustomAttributeDefinitionResponse result = check squareClient->createCustomerAttributeDefinition({
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>retrieveCustomerAttributeDefinition</summary>

<div>

RetrieveCustomerCustomAttributeDefinition + 'key - The key of the custom attribute definition to retrieve. If the requesting application is not the definition owner, you must use the qualified key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The current version of the custom attribute definition, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveCustomerCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:RetrieveCustomerCustomAttributeDefinitionResponse result = check squareClient->retrieveCustomerAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>updateCustomerAttributeDefinition</summary>

<div>

UpdateCustomerCustomAttributeDefinition + 'key - The key of the custom attribute definition to update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpdateCustomerCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateCustomerCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:UpdateCustomerCustomAttributeDefinitionResponse result = check squareClient->updateCustomerAttributeDefinition("string", {
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomerAttributeDefinition</summary>

<div>

DeleteCustomerCustomAttributeDefinition + 'key - The key of the custom attribute definition to delete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteCustomerCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:DeleteCustomerCustomAttributeDefinitionResponse result = check squareClient->deleteCustomerAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpsertCustomerCustomAttributes</summary>

<div>

BulkUpsertCustomerCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpsertCustomerCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpsertCustomerCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkUpsertCustomerCustomAttributesResponse result = check squareClient->bulkUpsertCustomerCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCustomerGroups</summary>

<div>

ListCustomerGroups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single page. This limit is advisory. The response might contain more or fewer results. If the limit is less than 1 or greater than 50, Square returns a `400 VALUE_TOO_LOW` or `400 VALUE_TOO_HIGH` error. The default value is 50. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListCustomerGroupsResponse|error`

**Sample code:**

```ballerina
square:ListCustomerGroupsResponse result = check squareClient->listCustomerGroups();
```

**Sample response:**

```json
{
  "cursor": "string",
  "groups": [
    {
      "name": "Sample name",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomerGroup</summary>

<div>

CreateCustomerGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateCustomerGroupRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCustomerGroupResponse|error`

**Sample code:**

```ballerina
square:CreateCustomerGroupResponse result = check squareClient->createCustomerGroup({
    group: {
        name: "Sample name",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "group": {
    "name": "Sample name",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>retrieveCustomerGroup</summary>

<div>

RetrieveCustomerGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupId` | <code>string</code> | Yes | The ID of the customer group to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveCustomerGroupResponse|error`

**Sample code:**

```ballerina
square:RetrieveCustomerGroupResponse result = check squareClient->retrieveCustomerGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "group": {
    "name": "Sample name",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateCustomerGroup</summary>

<div>

UpdateCustomerGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupId` | <code>string</code> | Yes | The ID of the customer group to update. |
| `payload` | <code>UpdateCustomerGroupRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateCustomerGroupResponse|error`

**Sample code:**

```ballerina
square:UpdateCustomerGroupResponse result = check squareClient->updateCustomerGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    group: {
        name: "Sample name",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "group": {
    "name": "Sample name",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomerGroup</summary>

<div>

DeleteCustomerGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupId` | <code>string</code> | Yes | The ID of the customer group to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteCustomerGroupResponse|error`

**Sample code:**

```ballerina
square:DeleteCustomerGroupResponse result = check squareClient->deleteCustomerGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchCustomers</summary>

<div>

SearchCustomers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchCustomersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchCustomersResponse|error`

**Sample code:**

```ballerina
square:SearchCustomersResponse result = check squareClient->searchCustomers({
    cursor: "string",
    'limit: 1,
    count: false
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "count": 1,
  "customers": [
    {
      "birthday": "string",
      "note": "string",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCustomerSegments</summary>

<div>

ListCustomerSegments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by previous calls to `ListCustomerSegments`. This cursor is used to retrieve the next set of query results. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single page. This limit is advisory. The response might contain more or fewer results. If the specified limit is less than 1 or greater than 50, Square returns a `400 VALUE_TOO_LOW` or `400 VALUE_TOO_HIGH` error. The default value is 50. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListCustomerSegmentsResponse|error`

**Sample code:**

```ballerina
square:ListCustomerSegmentsResponse result = check squareClient->listCustomerSegments();
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "segments": [
    {
      "name": "Sample name",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveCustomerSegment</summary>

<div>

RetrieveCustomerSegment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `segmentId` | <code>string</code> | Yes | The Square-issued ID of the customer segment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveCustomerSegmentResponse|error`

**Sample code:**

```ballerina
square:RetrieveCustomerSegmentResponse result = check squareClient->retrieveCustomerSegment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "segment": {
    "name": "Sample name",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveCustomer</summary>

<div>

RetrieveCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveCustomerResponse|error`

**Sample code:**

```ballerina
square:RetrieveCustomerResponse result = check squareClient->retrieveCustomer("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "customer": {
    "birthday": "string",
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>updateCustomer</summary>

<div>

UpdateCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer to update. |
| `payload` | <code>UpdateCustomerRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateCustomerResponse|error`

**Sample code:**

```ballerina
square:UpdateCustomerResponse result = check squareClient->updateCustomer("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    birthday: "string",
    note: "string",
    emailAddress: "user@example.com",
    address: {
        country: "ZZ",
        administrativeDistrictLevel3: "string",
        locality: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "customer": {
    "birthday": "string",
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomer</summary>

<div>

DeleteCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The current version of the customer profile. As a best practice, you should include this parameter to enable [optimistic concurrency](https://developer.squareup.com/docs/build-basics/common-api-patterns/optimistic-concurrency) control. For more information, see [Delete a customer profile](https://developer.squareup.com/docs/customers-api/use-the-api/keep-records#delete-customer-profile). |

**Returns:** `DeleteCustomerResponse|error`

**Sample code:**

```ballerina
square:DeleteCustomerResponse result = check squareClient->deleteCustomer("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomerCard</summary>

<div>

**Deprecated.** CreateCustomerCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The Square ID of the customer profile the card is linked to. |
| `payload` | <code>CreateCustomerCardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCustomerCardResponse|error`

**Sample code:**

```ballerina
square:CreateCustomerCardResponse result = check squareClient->createCustomerCard("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    cardNonce: "string",
    billingAddress: {
        country: "ZZ",
        administrativeDistrictLevel3: "string",
        locality: "string"
    },
    cardholderName: "Sample name",
    verificationToken: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "card": {
    "hsa_fsa": false,
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "card_co_brand": "UNKNOWN"
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomerCard</summary>

<div>

**Deprecated.** DeleteCustomerCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer that the card on file belongs to. |
| `cardId` | <code>string</code> | Yes | The ID of the card on file to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteCustomerCardResponse|error`

**Sample code:**

```ballerina
square:DeleteCustomerCardResponse result = check squareClient->deleteCustomerCard("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCustomerCustomAttributes</summary>

<div>

ListCustomerCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the target [customer profile](entity:Customer). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `withDefinitions` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListCustomerCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:ListCustomerCustomAttributesResponse result = check squareClient->listCustomerCustomAttributes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attributes": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveCustomerCustomAttribute</summary>

<div>

RetrieveCustomerCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the target [customer profile](entity:Customer). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `withDefinition` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of the custom attribute. Set this parameter to `true` to get the name and description of the custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `version` | <code>int</code> | No | The current version of the custom attribute, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveCustomerCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:RetrieveCustomerCustomAttributeResponse result = check squareClient->retrieveCustomerCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertCustomerCustomAttribute</summary>

<div>

UpsertCustomerCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the target [customer profile](entity:Customer). |
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpsertCustomerCustomAttributeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertCustomerCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:UpsertCustomerCustomAttributeResponse result = check squareClient->upsertCustomerCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    customAttribute: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteCustomerCustomAttribute</summary>

<div>

DeleteCustomerCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the target [customer profile](entity:Customer). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteCustomerCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:DeleteCustomerCustomAttributeResponse result = check squareClient->deleteCustomerCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addGroupToCustomer</summary>

<div>

AddGroupToCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer to add to a group. |
| `groupId` | <code>string</code> | Yes | The ID of the customer group to add the customer to. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddGroupToCustomerResponse|error`

**Sample code:**

```ballerina
square:AddGroupToCustomerResponse result = check squareClient->addGroupToCustomer("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>removeGroupFromCustomer</summary>

<div>

RemoveGroupFromCustomer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerId` | <code>string</code> | Yes | The ID of the customer to remove from the group. |
| `groupId` | <code>string</code> | Yes | The ID of the customer group to remove the customer from. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RemoveGroupFromCustomerResponse|error`

**Sample code:**

```ballerina
square:RemoveGroupFromCustomerResponse result = check squareClient->removeGroupFromCustomer("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Devices

<details>
<summary>listDevices</summary>

<div>

ListDevices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. See [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination) for more information. |
| `'limit` | <code>int</code> | No | The number of results to return in a single page. |
| `sortOrder` | <code>SortOrder</code> | No | The order in which results are listed. - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `locationId` | <code>string</code> | No | If present, only returns devices at the target location. |

**Returns:** `ListDevicesResponse|error`

**Sample code:**

```ballerina
square:ListDevicesResponse result = check squareClient->listDevices();
```

**Sample response:**

```json
{
  "cursor": "string",
  "devices": [
    {
      "attributes": {
        "type": "TERMINAL",
        "manufacturer": "string"
      },
      "components": [
        {
          "type": "APPLICATION"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listDeviceCodes</summary>

<div>

ListDeviceCodes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for your original query. See [Paginating results](https://developer.squareup.com/docs/working-with-apis/pagination) for more information. |
| `productType` | <code>ProductType</code> | No | If specified, only returns DeviceCodes targeting the specified product type. Returns DeviceCodes of all product types if empty. |
| `locationId` | <code>string</code> | No | If specified, only returns DeviceCodes of the specified location. Returns DeviceCodes of all locations if empty. |
| `status` | <code>DeviceCodeStatus</code> | No | If specified, returns DeviceCodes with the specified statuses. Returns DeviceCodes of status `PAIRED` and `UNPAIRED` if empty. |

**Returns:** `ListDeviceCodesResponse|error`

**Sample code:**

```ballerina
square:ListDeviceCodesResponse result = check squareClient->listDeviceCodes();
```

**Sample response:**

```json
{
  "cursor": "string",
  "device_codes": [
    {
      "product_type": "TERMINAL_API",
      "pair_by": "string",
      "code": "200"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDeviceCode</summary>

<div>

CreateDeviceCode.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateDeviceCodeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateDeviceCodeResponse|error`

**Sample code:**

```ballerina
square:CreateDeviceCodeResponse result = check squareClient->createDeviceCode({
    deviceCode: {
        productType: "TERMINAL_API",
        pairBy: "string",
        code: "200"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "device_code": {
    "product_type": "TERMINAL_API",
    "pair_by": "string",
    "code": "200"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDeviceCode</summary>

<div>

GetDeviceCode.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier for the device code. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetDeviceCodeResponse|error`

**Sample code:**

```ballerina
square:GetDeviceCodeResponse result = check squareClient->getDeviceCode("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "device_code": {
    "product_type": "TERMINAL_API",
    "pair_by": "string",
    "code": "200"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDevice</summary>

<div>

GetDevice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `deviceId` | <code>string</code> | Yes | The unique ID for the desired `Device`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetDeviceResponse|error`

**Sample code:**

```ballerina
square:GetDeviceResponse result = check squareClient->getDevice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "device": {
    "attributes": {
      "type": "TERMINAL",
      "manufacturer": "string"
    },
    "components": [
      {
        "type": "APPLICATION"
      }
    ],
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Disputes

<details>
<summary>listDisputes</summary>

<div>

ListDisputes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `locationId` | <code>string</code> | No | The ID of the location for which to return a list of disputes. If not specified, the endpoint returns disputes associated with all locations. |
| `states` | <code>DisputeState</code> | No | The dispute states used to filter the result. If not specified, the endpoint returns all disputes. |

**Returns:** `ListDisputesResponse|error`

**Sample code:**

```ballerina
square:ListDisputesResponse result = check squareClient->listDisputes();
```

**Sample response:**

```json
{
  "cursor": "string",
  "disputes": [
    {
      "reported_date": "2026-01-15T00:00:00",
      "reason": "AMOUNT_DIFFERS",
      "reported_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveDispute</summary>

<div>

RetrieveDispute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute you want more details about. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveDisputeResponse|error`

**Sample code:**

```ballerina
square:RetrieveDisputeResponse result = check squareClient->retrieveDispute("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "dispute": {
    "reported_date": "2026-01-15T00:00:00",
    "reason": "AMOUNT_DIFFERS",
    "reported_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>acceptDispute</summary>

<div>

AcceptDispute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute you want to accept. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AcceptDisputeResponse|error`

**Sample code:**

```ballerina
square:AcceptDisputeResponse result = check squareClient->acceptDispute("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "dispute": {
    "reported_date": "2026-01-15T00:00:00",
    "reason": "AMOUNT_DIFFERS",
    "reported_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listDisputeEvidence</summary>

<div>

ListDisputeEvidence.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListDisputeEvidenceResponse|error`

**Sample code:**

```ballerina
square:ListDisputeEvidenceResponse result = check squareClient->listDisputeEvidence("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "evidence": [
    {
      "evidence_text": "string",
      "evidence_type": "GENERIC_EVIDENCE",
      "uploaded_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDisputeEvidenceFile</summary>

<div>

CreateDisputeEvidenceFile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute for which you want to upload evidence. |
| `payload` | <code>DisputeIdEvidenceFilesBody</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateDisputeEvidenceFileResponse|error`

**Sample code:**

```ballerina
square:CreateDisputeEvidenceFileResponse result = check squareClient->createDisputeEvidenceFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    request: {
        idempotencyKey: "string",
        evidenceType: "GENERIC_EVIDENCE",
        contentType: "string"
    },
    imageFile: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "evidence": {
    "evidence_text": "string",
    "evidence_type": "GENERIC_EVIDENCE",
    "uploaded_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDisputeEvidenceText</summary>

<div>

CreateDisputeEvidenceText.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute for which you want to upload evidence. |
| `payload` | <code>CreateDisputeEvidenceTextRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateDisputeEvidenceTextResponse|error`

**Sample code:**

```ballerina
square:CreateDisputeEvidenceTextResponse result = check squareClient->createDisputeEvidenceText("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    evidenceText: "string",
    idempotencyKey: "string",
    evidenceType: "GENERIC_EVIDENCE"
});
```

**Sample response:**

```json
{
  "evidence": {
    "evidence_text": "string",
    "evidence_type": "GENERIC_EVIDENCE",
    "uploaded_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveDisputeEvidence</summary>

<div>

RetrieveDisputeEvidence.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute from which you want to retrieve evidence metadata. |
| `evidenceId` | <code>string</code> | Yes | The ID of the evidence to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveDisputeEvidenceResponse|error`

**Sample code:**

```ballerina
square:RetrieveDisputeEvidenceResponse result = check squareClient->retrieveDisputeEvidence("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "evidence": {
    "evidence_text": "string",
    "evidence_type": "GENERIC_EVIDENCE",
    "uploaded_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteDisputeEvidence</summary>

<div>

DeleteDisputeEvidence.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute from which you want to remove evidence. |
| `evidenceId` | <code>string</code> | Yes | The ID of the evidence you want to remove. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteDisputeEvidenceResponse|error`

**Sample code:**

```ballerina
square:DeleteDisputeEvidenceResponse result = check squareClient->deleteDisputeEvidence("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>submitEvidence</summary>

<div>

SubmitEvidence.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `disputeId` | <code>string</code> | Yes | The ID of the dispute for which you want to submit evidence. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SubmitEvidenceResponse|error`

**Sample code:**

```ballerina
square:SubmitEvidenceResponse result = check squareClient->submitEvidence("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "dispute": {
    "reported_date": "2026-01-15T00:00:00",
    "reason": "AMOUNT_DIFFERS",
    "reported_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Employees

<details>
<summary>listEmployees</summary>

<div>

**Deprecated.** ListEmployees.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The token required to retrieve the specified page of results. |
| `'limit` | <code>int</code> | No | The number of employees to be returned on each page. |
| `locationId` | <code>string</code> | No | Query parameter. |
| `status` | <code>EmployeeStatus</code> | No | Specifies the EmployeeStatus to filter the employee by. |

**Returns:** `ListEmployeesResponse|error`

**Sample code:**

```ballerina
square:ListEmployeesResponse result = check squareClient->listEmployees();
```

**Sample response:**

```json
{
  "cursor": "string",
  "employees": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "location_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "is_owner": false
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveEmployee</summary>

<div>

**Deprecated.** RetrieveEmployee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | UUID for the employee that was requested. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveEmployeeResponse|error`

**Sample code:**

```ballerina
square:RetrieveEmployeeResponse result = check squareClient->retrieveEmployee("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "employee": {
    "updated_at": "2026-01-15T00:00:00",
    "location_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "is_owner": false
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Events

<details>
<summary>searchEvents</summary>

<div>

SearchEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchEventsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchEventsResponse|error`

**Sample code:**

```ballerina
square:SearchEventsResponse result = check squareClient->searchEvents({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "metadata": [
    {
      "event_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "api_version": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "events": [
    {
      "event_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string",
      "merchant_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>disableEvents</summary>

<div>

DisableEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DisableEventsResponse|error`

**Sample code:**

```ballerina
square:DisableEventsResponse result = check squareClient->disableEvents();
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>enableEvents</summary>

<div>

EnableEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnableEventsResponse|error`

**Sample code:**

```ballerina
square:EnableEventsResponse result = check squareClient->enableEvents();
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEventTypes</summary>

<div>

ListEventTypes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `apiVersion` | <code>string</code> | No | The API version for which to list event types. Setting this field overrides the default version used by the application. |

**Returns:** `ListEventTypesResponse|error`

**Sample code:**

```ballerina
square:ListEventTypesResponse result = check squareClient->listEventTypes();
```

**Sample response:**

```json
{
  "metadata": [
    {
      "event_type": "string",
      "api_version_introduced": "string",
      "release_status": "string"
    }
  ],
  "event_types": [
    "string"
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Gift cards

<details>
<summary>listGiftCards</summary>

<div>

ListGiftCards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. If a cursor is not provided, the endpoint returns the first page of the results. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `'limit` | <code>int</code> | No | If a limit is provided, the endpoint returns only the specified number of results per page. The maximum value is 200. The default value is 30. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `state` | <code>string</code> | No | If a [state](entity:GiftCardStatus) is provided, the endpoint returns the gift cards in the specified state. Otherwise, the endpoint returns the gift cards of all states. |
| `'type` | <code>string</code> | No | If a [type](entity:GiftCardType) is provided, the endpoint returns gift cards of the specified type. Otherwise, the endpoint returns gift cards of all types. |
| `customerId` | <code>string</code> | No | If a customer ID is provided, the endpoint returns only the gift cards linked to the specified customer. |

**Returns:** `ListGiftCardsResponse|error`

**Sample code:**

```ballerina
square:ListGiftCardsResponse result = check squareClient->listGiftCards();
```

**Sample response:**

```json
{
  "cursor": "string",
  "gift_cards": [
    {
      "type": "PHYSICAL",
      "gan": "string",
      "customer_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createGiftCard</summary>

<div>

CreateGiftCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateGiftCardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateGiftCardResponse|error`

**Sample code:**

```ballerina
square:CreateGiftCardResponse result = check squareClient->createGiftCard({
    giftCard: {
        'type: "PHYSICAL",
        gan: "string",
        customerIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    idempotencyKey: "string",
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listGiftCardActivities</summary>

<div>

ListGiftCardActivities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. If a cursor is not provided, the endpoint returns the first page of the results. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `endTime` | <code>string</code> | No | The timestamp for the end of the reporting period, in RFC 3339 format. This end time is inclusive. The default value is the current time. |
| `'limit` | <code>int</code> | No | If a limit is provided, the endpoint returns the specified number of results (or fewer) per page. The maximum value is 100. The default value is 50. For more information, see [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination). |
| `beginTime` | <code>string</code> | No | The timestamp for the beginning of the reporting period, in RFC 3339 format. This start time is inclusive. The default value is the current time minus one year. |
| `giftCardId` | <code>string</code> | No | If a gift card ID is provided, the endpoint returns activities related to the specified gift card. Otherwise, the endpoint returns all gift card activities for the seller. |
| `'type` | <code>string</code> | No | If a [type](entity:GiftCardActivityType) is provided, the endpoint returns gift card activities of the specified type. Otherwise, the endpoint returns all types of gift card activities. |
| `sortOrder` | <code>string</code> | No | The order in which the endpoint returns the activities, based on `created_at`. - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `locationId` | <code>string</code> | No | If a location ID is provided, the endpoint returns gift card activities for the specified location. Otherwise, the endpoint returns gift card activities for all locations. |

**Returns:** `ListGiftCardActivitiesResponse|error`

**Sample code:**

```ballerina
square:ListGiftCardActivitiesResponse result = check squareClient->listGiftCardActivities();
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "gift_card_activities": [
    {
      "type": "ACTIVATE",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "adjust_increment_activity_details": {
        "reason": "COMPLIMENTARY",
        "amount_money": {}
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>createGiftCardActivity</summary>

<div>

CreateGiftCardActivity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateGiftCardActivityRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateGiftCardActivityResponse|error`

**Sample code:**

```ballerina
square:CreateGiftCardActivityResponse result = check squareClient->createGiftCardActivity({
    giftCardActivity: {
        'type: "ACTIVATE",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        adjustIncrementActivityDetails: {
            reason: "COMPLIMENTARY",
            amountMoney: {}
        }
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "gift_card_activity": {
    "type": "ACTIVATE",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "adjust_increment_activity_details": {
      "reason": "COMPLIMENTARY",
      "amount_money": {}
    }
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveGiftCardFromGAN</summary>

<div>

RetrieveGiftCardFromGAN.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RetrieveGiftCardFromGANRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveGiftCardFromGANResponse|error`

**Sample code:**

```ballerina
square:RetrieveGiftCardFromGANResponse result = check squareClient->retrieveGiftCardFromGAN({
    gan: "string"
});
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveGiftCardFromNonce</summary>

<div>

RetrieveGiftCardFromNonce.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RetrieveGiftCardFromNonceRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveGiftCardFromNonceResponse|error`

**Sample code:**

```ballerina
square:RetrieveGiftCardFromNonceResponse result = check squareClient->retrieveGiftCardFromNonce({
    nonce: "string"
});
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>linkCustomerToGiftCard</summary>

<div>

LinkCustomerToGiftCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `giftCardId` | <code>string</code> | Yes | The ID of the gift card to be linked. |
| `payload` | <code>LinkCustomerToGiftCardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LinkCustomerToGiftCardResponse|error`

**Sample code:**

```ballerina
square:LinkCustomerToGiftCardResponse result = check squareClient->linkCustomerToGiftCard("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    customerId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>unlinkCustomerFromGiftCard</summary>

<div>

UnlinkCustomerFromGiftCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `giftCardId` | <code>string</code> | Yes | The ID of the gift card to be unlinked. |
| `payload` | <code>UnlinkCustomerFromGiftCardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UnlinkCustomerFromGiftCardResponse|error`

**Sample code:**

```ballerina
square:UnlinkCustomerFromGiftCardResponse result = check squareClient->unlinkCustomerFromGiftCard("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    customerId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveGiftCard</summary>

<div>

RetrieveGiftCard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the gift card to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveGiftCardResponse|error`

**Sample code:**

```ballerina
square:RetrieveGiftCardResponse result = check squareClient->retrieveGiftCard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "gift_card": {
    "type": "PHYSICAL",
    "gan": "string",
    "customer_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Inventory

<details>
<summary>listInventoryAdjustmentReasons</summary>

<div>

ListInventoryAdjustmentReasons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeDeleted` | <code>boolean</code> | No | Indicates whether the response should include deleted custom inventory adjustment reasons. The default value is `false`. Defaults to `false`. |
| `includeSystemCodes` | <code>boolean</code> | No | Indicates whether the response should include Square-generated system inventory adjustment reason codes that cannot be used to write adjustments from the Connect API, such as `SALE`, `RECOUNT`, `TRANSFER`, `IN_TRANSIT`, and `CANCELED_SALE`. The default value is `false`. Defaults to `false`. |

**Returns:** `ListInventoryAdjustmentReasonsResponse|error`

**Sample code:**

```ballerina
square:ListInventoryAdjustmentReasonsResponse result = check squareClient->listInventoryAdjustmentReasons();
```

**Sample response:**

```json
{
  "adjustment_reasons": [
    {
      "id": {
        "type": "RECEIVED"
      },
      "is_deleted": false,
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createInventoryAdjustmentReason</summary>

<div>

CreateInventoryAdjustmentReason.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateInventoryAdjustmentReasonRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateInventoryAdjustmentReasonResponse|error`

**Sample code:**

```ballerina
square:CreateInventoryAdjustmentReasonResponse result = check squareClient->createInventoryAdjustmentReason({
    idempotencyKey: "string",
    adjustmentReason: {
        id: {
            'type: "RECEIVED"
        },
        isDeleted: false,
        updatedAt: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "adjustment_reason": {
    "id": {
      "type": "RECEIVED"
    },
    "is_deleted": false,
    "updated_at": "2026-01-15T00:00:00"
  }
}
```

</div>
</details>

<details>
<summary>deleteInventoryAdjustmentReason</summary>

<div>

DeleteInventoryAdjustmentReason.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DeleteInventoryAdjustmentReasonRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteInventoryAdjustmentReasonResponse|error`

**Sample code:**

```ballerina
square:DeleteInventoryAdjustmentReasonResponse result = check squareClient->deleteInventoryAdjustmentReason({
    reasonId: {
        'type: "RECEIVED",
        customReasonId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "adjustment_reason": {
    "id": {
      "type": "RECEIVED"
    },
    "is_deleted": false,
    "updated_at": "2026-01-15T00:00:00"
  }
}
```

</div>
</details>

<details>
<summary>restoreInventoryAdjustmentReason</summary>

<div>

RestoreInventoryAdjustmentReason.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RestoreInventoryAdjustmentReasonRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RestoreInventoryAdjustmentReasonResponse|error`

**Sample code:**

```ballerina
square:RestoreInventoryAdjustmentReasonResponse result = check squareClient->restoreInventoryAdjustmentReason({
    reasonId: {
        'type: "RECEIVED",
        customReasonId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "adjustment_reason": {
    "id": {
      "type": "RECEIVED"
    },
    "is_deleted": false,
    "updated_at": "2026-01-15T00:00:00"
  }
}
```

</div>
</details>

<details>
<summary>retrieveInventoryAdjustmentReason</summary>

<div>

RetrieveInventoryAdjustmentReason.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RetrieveInventoryAdjustmentReasonRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveInventoryAdjustmentReasonResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryAdjustmentReasonResponse result = check squareClient->retrieveInventoryAdjustmentReason({
    reasonId: {
        'type: "RECEIVED",
        customReasonId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "adjustment_reason": {
    "id": {
      "type": "RECEIVED"
    },
    "is_deleted": false,
    "updated_at": "2026-01-15T00:00:00"
  }
}
```

</div>
</details>

<details>
<summary>updateInventoryAdjustmentReason</summary>

<div>

UpdateInventoryAdjustmentReason.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateInventoryAdjustmentReasonRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateInventoryAdjustmentReasonResponse|error`

**Sample code:**

```ballerina
square:UpdateInventoryAdjustmentReasonResponse result = check squareClient->updateInventoryAdjustmentReason({
    reasonId: {
        'type: "RECEIVED",
        customReasonId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    adjustmentReason: {
        id: {
            'type: "RECEIVED"
        },
        isDeleted: false,
        updatedAt: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "adjustment_reason": {
    "id": {
      "type": "RECEIVED"
    },
    "is_deleted": false,
    "updated_at": "2026-01-15T00:00:00"
  }
}
```

</div>
</details>

<details>
<summary>deprecatedRetrieveInventoryAdjustment</summary>

<div>

**Deprecated.** DeprecatedRetrieveInventoryAdjustment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `adjustmentId` | <code>string</code> | Yes | ID of the [InventoryAdjustment](entity:InventoryAdjustment) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveInventoryAdjustmentResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryAdjustmentResponse result = check squareClient->deprecatedRetrieveInventoryAdjustment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "adjustment": {
    "transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "quantity": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateInventoryAdjustment</summary>

<div>

UpdateInventoryAdjustment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateInventoryAdjustmentRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateInventoryAdjustmentResponse|error`

**Sample code:**

```ballerina
square:UpdateInventoryAdjustmentResponse result = check squareClient->updateInventoryAdjustment({
    idempotencyKey: "string",
    adjustment: {
        transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        catalogObjectId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        quantity: "string"
    }
});
```

**Sample response:**

```json
{
  "adjustment": {
    "transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "quantity": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveInventoryAdjustment</summary>

<div>

RetrieveInventoryAdjustment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `adjustmentId` | <code>string</code> | Yes | ID of the [InventoryAdjustment](entity:InventoryAdjustment) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveInventoryAdjustmentResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryAdjustmentResponse result = check squareClient->retrieveInventoryAdjustment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "adjustment": {
    "transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "quantity": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deprecatedBatchChangeInventory</summary>

<div>

**Deprecated.** DeprecatedBatchChangeInventory.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchChangeInventoryRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchChangeInventoryResponse|error`

**Sample code:**

```ballerina
square:BatchChangeInventoryResponse result = check squareClient->deprecatedBatchChangeInventory({
    idempotencyKey: "string",
    changes: [{
        measurementUnitId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        'type: "PHYSICAL_COUNT"
    }],
    ignoreUnchangedCounts: false
});
```

**Sample response:**

```json
{
  "counts": [
    {
      "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "catalog_object_type": "string",
      "quantity": "string"
    }
  ],
  "changes": [
    {
      "measurement_unit_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "PHYSICAL_COUNT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deprecatedBatchInventoryChanges</summary>

<div>

**Deprecated.** DeprecatedBatchRetrieveInventoryChanges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveInventoryChangesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveInventoryChangesResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveInventoryChangesResponse result = check squareClient->deprecatedBatchInventoryChanges({
    updatedBefore: "2026-01-15T00:00:00",
    cursor: "string",
    types: ["PHYSICAL_COUNT"],
    locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "changes": [
    {
      "measurement_unit_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "PHYSICAL_COUNT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deprecatedBatchInventoryCounts</summary>

<div>

**Deprecated.** DeprecatedBatchRetrieveInventoryCounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveInventoryCountsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveInventoryCountsResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveInventoryCountsResponse result = check squareClient->deprecatedBatchInventoryCounts({
    cursor: "string",
    locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    updatedAfter: "2026-01-15T00:00:00",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "counts": [
    {
      "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "catalog_object_type": "string",
      "quantity": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>batchChangeInventory</summary>

<div>

BatchChangeInventory.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchChangeInventoryRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchChangeInventoryResponse|error`

**Sample code:**

```ballerina
square:BatchChangeInventoryResponse result = check squareClient->batchChangeInventory({
    idempotencyKey: "string",
    changes: [{
        measurementUnitId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        'type: "PHYSICAL_COUNT"
    }],
    ignoreUnchangedCounts: false
});
```

**Sample response:**

```json
{
  "counts": [
    {
      "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "catalog_object_type": "string",
      "quantity": "string"
    }
  ],
  "changes": [
    {
      "measurement_unit_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "PHYSICAL_COUNT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>batchRetrieveInventoryChanges</summary>

<div>

BatchRetrieveInventoryChanges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveInventoryChangesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveInventoryChangesResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveInventoryChangesResponse result = check squareClient->batchRetrieveInventoryChanges({
    updatedBefore: "2026-01-15T00:00:00",
    cursor: "string",
    types: ["PHYSICAL_COUNT"],
    locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "changes": [
    {
      "measurement_unit_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "PHYSICAL_COUNT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>batchRetrieveInventoryCounts</summary>

<div>

BatchRetrieveInventoryCounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchRetrieveInventoryCountsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BatchRetrieveInventoryCountsResponse|error`

**Sample code:**

```ballerina
square:BatchRetrieveInventoryCountsResponse result = check squareClient->batchRetrieveInventoryCounts({
    cursor: "string",
    locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    updatedAfter: "2026-01-15T00:00:00",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "counts": [
    {
      "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "catalog_object_type": "string",
      "quantity": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deprecatedRetrievePhysicalCount</summary>

<div>

**Deprecated.** DeprecatedRetrieveInventoryPhysicalCount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `physicalCountId` | <code>string</code> | Yes | ID of the. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveInventoryPhysicalCountResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryPhysicalCountResponse result = check squareClient->deprecatedRetrievePhysicalCount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "count": {
    "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "quantity": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveInventoryPhysicalCount</summary>

<div>

RetrieveInventoryPhysicalCount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `physicalCountId` | <code>string</code> | Yes | ID of the. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveInventoryPhysicalCountResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryPhysicalCountResponse result = check squareClient->retrieveInventoryPhysicalCount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "count": {
    "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "quantity": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveInventoryCount</summary>

<div>

RetrieveInventoryCount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `catalogObjectId` | <code>string</code> | Yes | ID of the [CatalogObject](entity:CatalogObject) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for the original query. See the [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination) guide for more information. |
| `locationIds` | <code>string</code> | No | The [Location](entity:Location) IDs to look up as a comma-separated list. An empty list queries all locations. |

**Returns:** `RetrieveInventoryCountResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryCountResponse result = check squareClient->retrieveInventoryCount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "counts": [
    {
      "catalog_object_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "catalog_object_type": "string",
      "quantity": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveInventoryChanges</summary>

<div>

**Deprecated.** RetrieveInventoryChanges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `catalogObjectId` | <code>string</code> | Yes | ID of the [CatalogObject](entity:CatalogObject) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for the original query. See the [Pagination](https://developer.squareup.com/docs/working-with-apis/pagination) guide for more information. |
| `locationIds` | <code>string</code> | No | The [Location](entity:Location) IDs to look up as a comma-separated list. An empty list queries all locations. |

**Returns:** `RetrieveInventoryChangesResponse|error`

**Sample code:**

```ballerina
square:RetrieveInventoryChangesResponse result = check squareClient->retrieveInventoryChanges("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "changes": [
    {
      "measurement_unit_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "PHYSICAL_COUNT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Invoices

<details>
<summary>listInvoices</summary>

<div>

ListInvoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of invoices to return (200 is the maximum `limit`). If not provided, the server uses a default limit of 100 invoices. |
| `locationId` | <code>string</code> | Yes | The ID of the location for which to list invoices. |

**Returns:** `ListInvoicesResponse|error`

**Sample code:**

```ballerina
square:ListInvoicesResponse result = check squareClient->listInvoices(locationId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "invoices": [
    {
      "timezone": "string",
      "description": "Sample description",
      "scheduled_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createInvoice</summary>

<div>

CreateInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateInvoiceRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateInvoiceResponse|error`

**Sample code:**

```ballerina
square:CreateInvoiceResponse result = check squareClient->createInvoice({
    invoice: {
        timezone: "string",
        description: "Sample description",
        scheduledAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "invoice": {
    "timezone": "string",
    "description": "Sample description",
    "scheduled_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchInvoices</summary>

<div>

SearchInvoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchInvoicesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchInvoicesResponse|error`

**Sample code:**

```ballerina
square:SearchInvoicesResponse result = check squareClient->searchInvoices({
    query: {
        filter: {
            locationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
        },
        sort: {
            'field: "INVOICE_SORT_DATE"
        }
    },
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "invoices": [
    {
      "timezone": "string",
      "description": "Sample description",
      "scheduled_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getInvoice</summary>

<div>

GetInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the invoice to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetInvoiceResponse|error`

**Sample code:**

```ballerina
square:GetInvoiceResponse result = check squareClient->getInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "invoice": {
    "timezone": "string",
    "description": "Sample description",
    "scheduled_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateInvoice</summary>

<div>

UpdateInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the invoice to update. |
| `payload` | <code>UpdateInvoiceRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateInvoiceResponse|error`

**Sample code:**

```ballerina
square:UpdateInvoiceResponse result = check squareClient->updateInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    invoice: {
        timezone: "string",
        description: "Sample description",
        scheduledAt: "string"
    },
    fieldsToClear: ["string"],
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "invoice": {
    "timezone": "string",
    "description": "Sample description",
    "scheduled_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteInvoice</summary>

<div>

DeleteInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the invoice to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The version of the [invoice](entity:Invoice) to delete. If you do not know the version, you can call [GetInvoice](api-endpoint:Invoices-GetInvoice) or [ListInvoices](api-endpoint:Invoices-ListInvoices). |

**Returns:** `DeleteInvoiceResponse|error`

**Sample code:**

```ballerina
square:DeleteInvoiceResponse result = check squareClient->deleteInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createInvoiceAttachment</summary>

<div>

CreateInvoiceAttachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the [invoice](entity:Invoice) to attach the file to. |
| `payload` | <code>InvoiceIdAttachmentsBody</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateInvoiceAttachmentResponse|error`

**Sample code:**

```ballerina
square:CreateInvoiceAttachmentResponse result = check squareClient->createInvoiceAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    request: {
        idempotencyKey: "string",
        description: "Sample description"
    },
    imageFile: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "attachment": {
    "filename": "import.csv",
    "mime_type": "string",
    "uploaded_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteInvoiceAttachment</summary>

<div>

DeleteInvoiceAttachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the [invoice](entity:Invoice) to delete the attachment from. |
| `attachmentId` | <code>string</code> | Yes | The ID of the [attachment](entity:InvoiceAttachment) to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteInvoiceAttachmentResponse|error`

**Sample code:**

```ballerina
square:DeleteInvoiceAttachmentResponse result = check squareClient->deleteInvoiceAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelInvoice</summary>

<div>

CancelInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the [invoice](entity:Invoice) to cancel. |
| `payload` | <code>CancelInvoiceRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelInvoiceResponse|error`

**Sample code:**

```ballerina
square:CancelInvoiceResponse result = check squareClient->cancelInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    version: 1
});
```

**Sample response:**

```json
{
  "invoice": {
    "timezone": "string",
    "description": "Sample description",
    "scheduled_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>publishInvoice</summary>

<div>

PublishInvoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | The ID of the invoice to publish. |
| `payload` | <code>PublishInvoiceRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PublishInvoiceResponse|error`

**Sample code:**

```ballerina
square:PublishInvoiceResponse result = check squareClient->publishInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    version: 1,
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "invoice": {
    "timezone": "string",
    "description": "Sample description",
    "scheduled_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Labor

<details>
<summary>listBreakTypes</summary>

<div>

ListBreakTypes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pointer to the next page of `BreakType` results to fetch. |
| `'limit` | <code>int</code> | No | The maximum number of `BreakType` results to return per page. The number can range between 1 and 200. The default is 200. |
| `locationId` | <code>string</code> | No | Filter the returned `BreakType` results to only those that are associated with the specified location. |

**Returns:** `ListBreakTypesResponse|error`

**Sample code:**

```ballerina
square:ListBreakTypesResponse result = check squareClient->listBreakTypes();
```

**Sample response:**

```json
{
  "cursor": "string",
  "break_types": [
    {
      "break_name": "Sample name",
      "expected_duration": "string",
      "is_paid": false,
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBreakType</summary>

<div>

CreateBreakType.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateBreakTypeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateBreakTypeResponse|error`

**Sample code:**

```ballerina
square:CreateBreakTypeResponse result = check squareClient->createBreakType({
    breakType: {
        breakName: "Sample name",
        expectedDuration: "string",
        isPaid: false,
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "break_type": {
    "break_name": "Sample name",
    "expected_duration": "string",
    "is_paid": false,
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getBreakType</summary>

<div>

GetBreakType.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `BreakType` being retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetBreakTypeResponse|error`

**Sample code:**

```ballerina
square:GetBreakTypeResponse result = check squareClient->getBreakType("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "break_type": {
    "break_name": "Sample name",
    "expected_duration": "string",
    "is_paid": false,
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateBreakType</summary>

<div>

UpdateBreakType.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `BreakType` being updated. |
| `payload` | <code>UpdateBreakTypeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateBreakTypeResponse|error`

**Sample code:**

```ballerina
square:UpdateBreakTypeResponse result = check squareClient->updateBreakType("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    breakType: {
        breakName: "Sample name",
        expectedDuration: "string",
        isPaid: false,
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "break_type": {
    "break_name": "Sample name",
    "expected_duration": "string",
    "is_paid": false,
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteBreakType</summary>

<div>

DeleteBreakType.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `BreakType` being deleted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteBreakTypeResponse|error`

**Sample code:**

```ballerina
square:DeleteBreakTypeResponse result = check squareClient->deleteBreakType("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEmployeeWages</summary>

<div>

**Deprecated.** ListEmployeeWages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pointer to the next page of `EmployeeWage` results to fetch. |
| `employeeId` | <code>string</code> | No | Filter the returned wages to only those that are associated with the specified employee. |
| `'limit` | <code>int</code> | No | The maximum number of `EmployeeWage` results to return per page. The number can range between 1 and 200. The default is 200. |

**Returns:** `ListEmployeeWagesResponse|error`

**Sample code:**

```ballerina
square:ListEmployeeWagesResponse result = check squareClient->listEmployeeWages();
```

**Sample response:**

```json
{
  "cursor": "string",
  "employee_wages": [
    {
      "employee_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "title": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmployeeWage</summary>

<div>

**Deprecated.** GetEmployeeWage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `EmployeeWage` being retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetEmployeeWageResponse|error`

**Sample code:**

```ballerina
square:GetEmployeeWageResponse result = check squareClient->getEmployeeWage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "employee_wage": {
    "employee_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "title": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createScheduledShift</summary>

<div>

CreateScheduledShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateScheduledShiftRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateScheduledShiftResponse|error`

**Sample code:**

```ballerina
square:CreateScheduledShiftResponse result = check squareClient->createScheduledShift({
    scheduledShift: {
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "scheduled_shift": {
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkPublishScheduledShifts</summary>

<div>

BulkPublishScheduledShifts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkPublishScheduledShiftsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkPublishScheduledShiftsResponse|error`

**Sample code:**

```ballerina
square:BulkPublishScheduledShiftsResponse result = check squareClient->bulkPublishScheduledShifts({
    scheduledShifts: {},
    scheduledShiftNotificationAudience: "ALL"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchScheduledShifts</summary>

<div>

SearchScheduledShifts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchScheduledShiftsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchScheduledShiftsResponse|error`

**Sample code:**

```ballerina
square:SearchScheduledShiftsResponse result = check squareClient->searchScheduledShifts({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "scheduled_shifts": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveScheduledShift</summary>

<div>

RetrieveScheduledShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the scheduled shift to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveScheduledShiftResponse|error`

**Sample code:**

```ballerina
square:RetrieveScheduledShiftResponse result = check squareClient->retrieveScheduledShift("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "scheduled_shift": {
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateScheduledShift</summary>

<div>

UpdateScheduledShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the scheduled shift to update. |
| `payload` | <code>UpdateScheduledShiftRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateScheduledShiftResponse|error`

**Sample code:**

```ballerina
square:UpdateScheduledShiftResponse result = check squareClient->updateScheduledShift("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    scheduledShift: {
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "scheduled_shift": {
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>publishScheduledShift</summary>

<div>

PublishScheduledShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the scheduled shift to publish. |
| `payload` | <code>PublishScheduledShiftRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PublishScheduledShiftResponse|error`

**Sample code:**

```ballerina
square:PublishScheduledShiftResponse result = check squareClient->publishScheduledShift("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    scheduledShiftNotificationAudience: "ALL",
    version: 1
});
```

**Sample response:**

```json
{
  "scheduled_shift": {
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createShift</summary>

<div>

**Deprecated.** CreateShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateShiftRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateShiftResponse|error`

**Sample code:**

```ballerina
square:CreateShiftResponse result = check squareClient->createShift({
    shift: {
        startAt: "string",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        endAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "shift": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "end_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchShifts</summary>

<div>

**Deprecated.** SearchShifts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchShiftsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchShiftsResponse|error`

**Sample code:**

```ballerina
square:SearchShiftsResponse result = check squareClient->searchShifts({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "shifts": [
    {
      "start_at": "string",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "end_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getShift</summary>

<div>

**Deprecated.** GetShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `Shift` being retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetShiftResponse|error`

**Sample code:**

```ballerina
square:GetShiftResponse result = check squareClient->getShift("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "shift": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "end_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateShift</summary>

<div>

**Deprecated.** UpdateShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the object being updated. |
| `payload` | <code>UpdateShiftRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateShiftResponse|error`

**Sample code:**

```ballerina
square:UpdateShiftResponse result = check squareClient->updateShift("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    shift: {
        startAt: "string",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        endAt: "string"
    }
});
```

**Sample response:**

```json
{
  "shift": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "end_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteShift</summary>

<div>

**Deprecated.** DeleteShift.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `Shift` being deleted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteShiftResponse|error`

**Sample code:**

```ballerina
square:DeleteShiftResponse result = check squareClient->deleteShift("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTeamMemberWages</summary>

<div>

ListTeamMemberWages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pointer to the next page of `EmployeeWage` results to fetch. |
| `'limit` | <code>int</code> | No | The maximum number of `TeamMemberWage` results to return per page. The number can range between 1 and 200. The default is 200. |
| `teamMemberId` | <code>string</code> | No | Filter the returned wages to only those that are associated with the specified team member. |

**Returns:** `ListTeamMemberWagesResponse|error`

**Sample code:**

```ballerina
square:ListTeamMemberWagesResponse result = check squareClient->listTeamMemberWages();
```

**Sample response:**

```json
{
  "cursor": "string",
  "team_member_wages": [
    {
      "job_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTeamMemberWage</summary>

<div>

GetTeamMemberWage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `TeamMemberWage` being retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetTeamMemberWageResponse|error`

**Sample code:**

```ballerina
square:GetTeamMemberWageResponse result = check squareClient->getTeamMemberWage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "team_member_wage": {
    "job_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTimecard</summary>

<div>

CreateTimecard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTimecardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTimecardResponse|error`

**Sample code:**

```ballerina
square:CreateTimecardResponse result = check squareClient->createTimecard({
    timecard: {
        startAt: "string",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        teamMemberId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "timecard": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchTimecards</summary>

<div>

SearchTimecards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTimecardsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTimecardsResponse|error`

**Sample code:**

```ballerina
square:SearchTimecardsResponse result = check squareClient->searchTimecards({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "timecards": [
    {
      "start_at": "string",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveTimecard</summary>

<div>

RetrieveTimecard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `Timecard` being retrieved. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTimecardResponse|error`

**Sample code:**

```ballerina
square:RetrieveTimecardResponse result = check squareClient->retrieveTimecard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "timecard": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTimecard</summary>

<div>

UpdateTimecard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the object being updated. |
| `payload` | <code>UpdateTimecardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateTimecardResponse|error`

**Sample code:**

```ballerina
square:UpdateTimecardResponse result = check squareClient->updateTimecard("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    timecard: {
        startAt: "string",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        teamMemberId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "timecard": {
    "start_at": "string",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "team_member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTimecard</summary>

<div>

DeleteTimecard.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `Timecard` being deleted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteTimecardResponse|error`

**Sample code:**

```ballerina
square:DeleteTimecardResponse result = check squareClient->deleteTimecard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listWorkweekConfigs</summary>

<div>

ListWorkweekConfigs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pointer to the next page of `WorkweekConfig` results to fetch. |
| `'limit` | <code>int</code> | No | The maximum number of `WorkweekConfigs` results to return per page. |

**Returns:** `ListWorkweekConfigsResponse|error`

**Sample code:**

```ballerina
square:ListWorkweekConfigsResponse result = check squareClient->listWorkweekConfigs();
```

**Sample response:**

```json
{
  "cursor": "string",
  "workweek_configs": [
    {
      "start_of_week": "MON",
      "start_of_day_local_time": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateWorkweekConfig</summary>

<div>

UpdateWorkweekConfig.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID for the `WorkweekConfig` object being updated. |
| `payload` | <code>UpdateWorkweekConfigRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateWorkweekConfigResponse|error`

**Sample code:**

```ballerina
square:UpdateWorkweekConfigResponse result = check squareClient->updateWorkweekConfig("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    workweekConfig: {
        startOfWeek: "MON",
        startOfDayLocalTime: "string",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "workweek_config": {
    "start_of_week": "MON",
    "start_of_day_local_time": "string",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Locations

<details>
<summary>listLocations</summary>

<div>

ListLocations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ListLocationsResponse|error`

**Sample code:**

```ballerina
square:ListLocationsResponse result = check squareClient->listLocations();
```

**Sample response:**

```json
{
  "locations": [
    {
      "country": "ZZ",
      "logo_url": "https://example.com/resource",
      "full_format_logo_url": "https://example.com/resource"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLocation</summary>

<div>

CreateLocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLocationRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateLocationResponse|error`

**Sample code:**

```ballerina
square:CreateLocationResponse result = check squareClient->createLocation({
    location: {
        country: "ZZ",
        logoUrl: "https://example.com/resource",
        fullFormatLogoUrl: "https://example.com/resource"
    }
});
```

**Sample response:**

```json
{
  "location": {
    "country": "ZZ",
    "logo_url": "https://example.com/resource",
    "full_format_logo_url": "https://example.com/resource"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listLocationAttributeDefinitions</summary>

<div>

ListLocationCustomAttributeDefinitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Filters the `CustomAttributeDefinition` results by their `visibility` values. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListLocationCustomAttributeDefinitionsResponse|error`

**Sample code:**

```ballerina
square:ListLocationCustomAttributeDefinitionsResponse result = check squareClient->listLocationAttributeDefinitions();
```

**Sample response:**

```json
{
  "cursor": "string",
  "custom_attribute_definitions": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLocationAttributeDefinition</summary>

<div>

CreateLocationCustomAttributeDefinition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLocationCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateLocationCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:CreateLocationCustomAttributeDefinitionResponse result = check squareClient->createLocationAttributeDefinition({
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>retrieveLocationAttributeDefinition</summary>

<div>

RetrieveLocationCustomAttributeDefinition + 'key - The key of the custom attribute definition to retrieve. If the requesting application is not the definition owner, you must use the qualified key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The current version of the custom attribute definition, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveLocationCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:RetrieveLocationCustomAttributeDefinitionResponse result = check squareClient->retrieveLocationAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>updateLocationAttributeDefinition</summary>

<div>

UpdateLocationCustomAttributeDefinition + 'key - The key of the custom attribute definition to update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpdateLocationCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateLocationCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:UpdateLocationCustomAttributeDefinitionResponse result = check squareClient->updateLocationAttributeDefinition("string", {
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>deleteLocationAttributeDefinition</summary>

<div>

DeleteLocationCustomAttributeDefinition + 'key - The key of the custom attribute definition to delete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteLocationCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:DeleteLocationCustomAttributeDefinitionResponse result = check squareClient->deleteLocationAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkDeleteLocationCustomAttributes</summary>

<div>

BulkDeleteLocationCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteLocationCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteLocationCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkDeleteLocationCustomAttributesResponse result = check squareClient->bulkDeleteLocationCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "values": {},
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpsertLocationCustomAttributes</summary>

<div>

BulkUpsertLocationCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpsertLocationCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpsertLocationCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkUpsertLocationCustomAttributesResponse result = check squareClient->bulkUpsertLocationCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLocation</summary>

<div>

RetrieveLocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location to retrieve. Specify the string. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLocationResponse|error`

**Sample code:**

```ballerina
square:RetrieveLocationResponse result = check squareClient->retrieveLocation("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "location": {
    "country": "ZZ",
    "logo_url": "https://example.com/resource",
    "full_format_logo_url": "https://example.com/resource"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateLocation</summary>

<div>

UpdateLocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location to update. |
| `payload` | <code>UpdateLocationRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateLocationResponse|error`

**Sample code:**

```ballerina
square:UpdateLocationResponse result = check squareClient->updateLocation("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    location: {
        country: "ZZ",
        logoUrl: "https://example.com/resource",
        fullFormatLogoUrl: "https://example.com/resource"
    }
});
```

**Sample response:**

```json
{
  "location": {
    "country": "ZZ",
    "logo_url": "https://example.com/resource",
    "full_format_logo_url": "https://example.com/resource"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCheckout</summary>

<div>

**Deprecated.** CreateCheckout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the business location to associate the checkout with. |
| `payload` | <code>CreateCheckoutRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateCheckoutResponse|error`

**Sample code:**

```ballerina
square:CreateCheckoutResponse result = check squareClient->createCheckout("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    'order: {
        idempotencyKey: "string",
        'order: {
            locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }
    },
    note: "string",
    merchantSupportEmail: "user@example.com"
});
```

**Sample response:**

```json
{
  "checkout": {
    "merchant_support_email": "user@example.com",
    "ask_for_shipping_address": false,
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listLocationCustomAttributes</summary>

<div>

ListLocationCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the target [location](entity:Location). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Filters the `CustomAttributeDefinition` results by their `visibility` values. |
| `withDefinitions` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListLocationCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:ListLocationCustomAttributesResponse result = check squareClient->listLocationCustomAttributes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attributes": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLocationCustomAttribute</summary>

<div>

RetrieveLocationCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the target [location](entity:Location). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `withDefinition` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of the custom attribute. Set this parameter to `true` to get the name and description of the custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `version` | <code>int</code> | No | The current version of the custom attribute, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveLocationCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:RetrieveLocationCustomAttributeResponse result = check squareClient->retrieveLocationCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertLocationCustomAttribute</summary>

<div>

UpsertLocationCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the target [location](entity:Location). |
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpsertLocationCustomAttributeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertLocationCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:UpsertLocationCustomAttributeResponse result = check squareClient->upsertLocationCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    customAttribute: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteLocationCustomAttribute</summary>

<div>

DeleteLocationCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the target [location](entity:Location). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteLocationCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:DeleteLocationCustomAttributeResponse result = check squareClient->deleteLocationCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTransactions</summary>

<div>

**Deprecated.** ListTransactions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location to list transactions for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for your original query. See [Paginating results](https://developer.squareup.com/docs/working-with-apis/pagination) for more information. |
| `endTime` | <code>string</code> | No | The end of the requested reporting period, in RFC 3339 format. See [Date ranges](https://developer.squareup.com/docs/build-basics/working-with-dates) for details on date inclusivity/exclusivity. Default value: The current time. |
| `beginTime` | <code>string</code> | No | The beginning of the requested reporting period, in RFC 3339 format. See [Date ranges](https://developer.squareup.com/docs/build-basics/working-with-dates) for details on date inclusivity/exclusivity. Default value: The current time minus one year. |
| `sortOrder` | <code>SortOrder</code> | No | The order in which results are listed in the response (`ASC` for oldest first, `DESC` for newest first). Default value: `DESC`. |

**Returns:** `ListTransactionsResponse|error`

**Sample code:**

```ballerina
square:ListTransactionsResponse result = check squareClient->listTransactions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "transactions": [
    {
      "product": "REGISTER",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "tenders": [
        {
          "type": "CARD"
        }
      ]
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveTransaction</summary>

<div>

**Deprecated.** RetrieveTransaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the transaction's associated location. |
| `transactionId` | <code>string</code> | Yes | The ID of the transaction to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTransactionResponse|error`

**Sample code:**

```ballerina
square:RetrieveTransactionResponse result = check squareClient->retrieveTransaction("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "transaction": {
    "product": "REGISTER",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "tenders": [
      {
        "type": "CARD"
      }
    ]
  }
}
```

</div>
</details>

#### Loyalty

<details>
<summary>createLoyaltyAccount</summary>

<div>

CreateLoyaltyAccount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLoyaltyAccountRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateLoyaltyAccountResponse|error`

**Sample code:**

```ballerina
square:CreateLoyaltyAccountResponse result = check squareClient->createLoyaltyAccount({
    loyaltyAccount: {
        programId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        enrolledAt: "string",
        expiringPointDeadlines: [{
            expiresAt: "string",
            points: 1
        }]
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "loyalty_account": {
    "program_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "enrolled_at": "string",
    "expiring_point_deadlines": [
      {
        "expires_at": "string",
        "points": 1
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchLoyaltyAccounts</summary>

<div>

SearchLoyaltyAccounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchLoyaltyAccountsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchLoyaltyAccountsResponse|error`

**Sample code:**

```ballerina
square:SearchLoyaltyAccountsResponse result = check squareClient->searchLoyaltyAccounts({
    cursor: "string",
    query: {
        customerIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "loyalty_accounts": [
    {
      "program_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "enrolled_at": "string",
      "expiring_point_deadlines": [
        {
          "expires_at": "string",
          "points": 1
        }
      ]
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLoyaltyAccount</summary>

<div>

RetrieveLoyaltyAccount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The ID of the [loyalty account](entity:LoyaltyAccount) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLoyaltyAccountResponse|error`

**Sample code:**

```ballerina
square:RetrieveLoyaltyAccountResponse result = check squareClient->retrieveLoyaltyAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "loyalty_account": {
    "program_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "enrolled_at": "string",
    "expiring_point_deadlines": [
      {
        "expires_at": "string",
        "points": 1
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>accumulateLoyaltyPoints</summary>

<div>

AccumulateLoyaltyPoints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The ID of the target [loyalty account](entity:LoyaltyAccount). |
| `payload` | <code>AccumulateLoyaltyPointsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccumulateLoyaltyPointsResponse|error`

**Sample code:**

```ballerina
square:AccumulateLoyaltyPointsResponse result = check squareClient->accumulateLoyaltyPoints("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    accumulatePoints: {
        loyaltyProgramId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        orderId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        points: 1
    },
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "event": {
    "created_at": "string",
    "source": "SQUARE",
    "type": "ACCUMULATE_POINTS",
    "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "events": [
    {
      "created_at": "string",
      "source": "SQUARE",
      "type": "ACCUMULATE_POINTS",
      "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>adjustLoyaltyPoints</summary>

<div>

AdjustLoyaltyPoints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The ID of the target [loyalty account](entity:LoyaltyAccount). |
| `payload` | <code>AdjustLoyaltyPointsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AdjustLoyaltyPointsResponse|error`

**Sample code:**

```ballerina
square:AdjustLoyaltyPointsResponse result = check squareClient->adjustLoyaltyPoints("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    adjustPoints: {
        points: 1,
        loyaltyProgramId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        reason: "string"
    },
    allowNegativeBalance: false
});
```

**Sample response:**

```json
{
  "event": {
    "created_at": "string",
    "source": "SQUARE",
    "type": "ACCUMULATE_POINTS",
    "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchLoyaltyEvents</summary>

<div>

SearchLoyaltyEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchLoyaltyEventsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchLoyaltyEventsResponse|error`

**Sample code:**

```ballerina
square:SearchLoyaltyEventsResponse result = check squareClient->searchLoyaltyEvents({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "events": [
    {
      "created_at": "string",
      "source": "SQUARE",
      "type": "ACCUMULATE_POINTS",
      "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listLoyaltyPrograms</summary>

<div>

**Deprecated.** ListLoyaltyPrograms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ListLoyaltyProgramsResponse|error`

**Sample code:**

```ballerina
square:ListLoyaltyProgramsResponse result = check squareClient->listLoyaltyPrograms();
```

**Sample response:**

```json
{
  "programs": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "terminology": {
        "other": "string",
        "one": "string"
      },
      "location_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLoyaltyProgram</summary>

<div>

RetrieveLoyaltyProgram.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `programId` | <code>string</code> | Yes | The ID of the loyalty program or the keyword `main`. Either value can be used to retrieve the single loyalty program that belongs to the seller. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLoyaltyProgramResponse|error`

**Sample code:**

```ballerina
square:RetrieveLoyaltyProgramResponse result = check squareClient->retrieveLoyaltyProgram("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "program": {
    "updated_at": "2026-01-15T00:00:00",
    "terminology": {
      "other": "string",
      "one": "string"
    },
    "location_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>calculateLoyaltyPoints</summary>

<div>

CalculateLoyaltyPoints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `programId` | <code>string</code> | Yes | The ID of the [loyalty program](entity:LoyaltyProgram), which defines the rules for accruing points. |
| `payload` | <code>CalculateLoyaltyPointsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CalculateLoyaltyPointsResponse|error`

**Sample code:**

```ballerina
square:CalculateLoyaltyPointsResponse result = check squareClient->calculateLoyaltyPoints("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transactionAmountMoney: {
        amount: 1,
        currency: "UNKNOWN_CURRENCY"
    },
    orderId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    loyaltyAccountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "promotion_points": 1,
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "points": 1
}
```

</div>
</details>

<details>
<summary>listLoyaltyPromotions</summary>

<div>

ListLoyaltyPromotions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `programId` | <code>string</code> | Yes | The ID of the base [loyalty program](entity:LoyaltyProgram). To get the program ID,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. The minimum value is 1 and the maximum value is 30. The default value is 30. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `status` | <code>LoyaltyPromotionStatus</code> | No | The status to filter the results by. If a status is provided, only loyalty promotions with the specified status are returned. Otherwise, all loyalty promotions associated with the loyalty program are returned. |

**Returns:** `ListLoyaltyPromotionsResponse|error`

**Sample code:**

```ballerina
square:ListLoyaltyPromotionsResponse result = check squareClient->listLoyaltyPromotions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "loyalty_promotions": [
    {
      "available_time": {
        "time_periods": [
          "string"
        ]
      },
      "incentive": {
        "type": "POINTS_MULTIPLIER"
      },
      "name": "Sample name"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLoyaltyPromotion</summary>

<div>

CreateLoyaltyPromotion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `programId` | <code>string</code> | Yes | The ID of the [loyalty program](entity:LoyaltyProgram) to associate with the promotion. |
| `payload` | <code>CreateLoyaltyPromotionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateLoyaltyPromotionResponse|error`

**Sample code:**

```ballerina
square:CreateLoyaltyPromotionResponse result = check squareClient->createLoyaltyPromotion("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    loyaltyPromotion: {
        availableTime: {
            timePeriods: ["string"]
        },
        incentive: {
            'type: "POINTS_MULTIPLIER"
        },
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "loyalty_promotion": {
    "available_time": {
      "time_periods": [
        "string"
      ]
    },
    "incentive": {
      "type": "POINTS_MULTIPLIER"
    },
    "name": "Sample name"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLoyaltyPromotion</summary>

<div>

RetrieveLoyaltyPromotion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `promotionId` | <code>string</code> | Yes | The ID of the [loyalty promotion](entity:LoyaltyPromotion) to retrieve. |
| `programId` | <code>string</code> | Yes | The ID of the base [loyalty program](entity:LoyaltyProgram). To get the program ID,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLoyaltyPromotionResponse|error`

**Sample code:**

```ballerina
square:RetrieveLoyaltyPromotionResponse result = check squareClient->retrieveLoyaltyPromotion("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "loyalty_promotion": {
    "available_time": {
      "time_periods": [
        "string"
      ]
    },
    "incentive": {
      "type": "POINTS_MULTIPLIER"
    },
    "name": "Sample name"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelLoyaltyPromotion</summary>

<div>

CancelLoyaltyPromotion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `promotionId` | <code>string</code> | Yes | The ID of the [loyalty promotion](entity:LoyaltyPromotion) to cancel. You can cancel a. |
| `programId` | <code>string</code> | Yes | The ID of the base [loyalty program](entity:LoyaltyProgram). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelLoyaltyPromotionResponse|error`

**Sample code:**

```ballerina
square:CancelLoyaltyPromotionResponse result = check squareClient->cancelLoyaltyPromotion("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "loyalty_promotion": {
    "available_time": {
      "time_periods": [
        "string"
      ]
    },
    "incentive": {
      "type": "POINTS_MULTIPLIER"
    },
    "name": "Sample name"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLoyaltyReward</summary>

<div>

CreateLoyaltyReward.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLoyaltyRewardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateLoyaltyRewardResponse|error`

**Sample code:**

```ballerina
square:CreateLoyaltyRewardResponse result = check squareClient->createLoyaltyReward({
    reward: {
        rewardTierId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        loyaltyAccountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        redeemedAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "reward": {
    "reward_tier_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "redeemed_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchLoyaltyRewards</summary>

<div>

SearchLoyaltyRewards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchLoyaltyRewardsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchLoyaltyRewardsResponse|error`

**Sample code:**

```ballerina
square:SearchLoyaltyRewardsResponse result = check squareClient->searchLoyaltyRewards({
    cursor: "string",
    query: {
        loyaltyAccountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        status: "ISSUED"
    },
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "rewards": [
    {
      "reward_tier_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "redeemed_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveLoyaltyReward</summary>

<div>

RetrieveLoyaltyReward.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `rewardId` | <code>string</code> | Yes | The ID of the [loyalty reward](entity:LoyaltyReward) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLoyaltyRewardResponse|error`

**Sample code:**

```ballerina
square:RetrieveLoyaltyRewardResponse result = check squareClient->retrieveLoyaltyReward("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reward": {
    "reward_tier_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "redeemed_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteLoyaltyReward</summary>

<div>

DeleteLoyaltyReward.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `rewardId` | <code>string</code> | Yes | The ID of the [loyalty reward](entity:LoyaltyReward) to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteLoyaltyRewardResponse|error`

**Sample code:**

```ballerina
square:DeleteLoyaltyRewardResponse result = check squareClient->deleteLoyaltyReward("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>redeemLoyaltyReward</summary>

<div>

RedeemLoyaltyReward.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `rewardId` | <code>string</code> | Yes | The ID of the [loyalty reward](entity:LoyaltyReward) to redeem. |
| `payload` | <code>RedeemLoyaltyRewardRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RedeemLoyaltyRewardResponse|error`

**Sample code:**

```ballerina
square:RedeemLoyaltyRewardResponse result = check squareClient->redeemLoyaltyReward("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "event": {
    "created_at": "string",
    "source": "SQUARE",
    "type": "ACCUMULATE_POINTS",
    "loyalty_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Merchants

<details>
<summary>listMerchants</summary>

<div>

ListMerchants.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>int</code> | No | The cursor generated by the previous response. |

**Returns:** `ListMerchantsResponse|error`

**Sample code:**

```ballerina
square:ListMerchantsResponse result = check squareClient->listMerchants();
```

**Sample response:**

```json
{
  "cursor": 1,
  "merchant": [
    {
      "country": "ZZ",
      "business_name": "Sample name",
      "language_code": "200"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listMerchantAttributeDefinitions</summary>

<div>

ListMerchantCustomAttributeDefinitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Filters the `CustomAttributeDefinition` results by their `visibility` values. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListMerchantCustomAttributeDefinitionsResponse|error`

**Sample code:**

```ballerina
square:ListMerchantCustomAttributeDefinitionsResponse result = check squareClient->listMerchantAttributeDefinitions();
```

**Sample response:**

```json
{
  "cursor": "string",
  "custom_attribute_definitions": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createMerchantAttributeDefinition</summary>

<div>

CreateMerchantCustomAttributeDefinition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateMerchantCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateMerchantCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:CreateMerchantCustomAttributeDefinitionResponse result = check squareClient->createMerchantAttributeDefinition({
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>retrieveMerchantAttributeDefinition</summary>

<div>

RetrieveMerchantCustomAttributeDefinition + 'key - The key of the custom attribute definition to retrieve. If the requesting application is not the definition owner, you must use the qualified key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | The current version of the custom attribute definition, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveMerchantCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:RetrieveMerchantCustomAttributeDefinitionResponse result = check squareClient->retrieveMerchantAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>updateMerchantAttributeDefinition</summary>

<div>

UpdateMerchantCustomAttributeDefinition + 'key - The key of the custom attribute definition to update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpdateMerchantCustomAttributeDefinitionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateMerchantCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:UpdateMerchantCustomAttributeDefinitionResponse result = check squareClient->updateMerchantAttributeDefinition("string", {
    customAttributeDefinition: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        name: "Sample name"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attribute_definition": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>deleteMerchantAttributeDefinition</summary>

<div>

DeleteMerchantCustomAttributeDefinition + 'key - The key of the custom attribute definition to delete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteMerchantCustomAttributeDefinitionResponse|error`

**Sample code:**

```ballerina
square:DeleteMerchantCustomAttributeDefinitionResponse result = check squareClient->deleteMerchantAttributeDefinition("string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkDeleteMerchantCustomAttributes</summary>

<div>

BulkDeleteMerchantCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteMerchantCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteMerchantCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkDeleteMerchantCustomAttributesResponse result = check squareClient->bulkDeleteMerchantCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "values": {},
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpsertMerchantCustomAttributes</summary>

<div>

BulkUpsertMerchantCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpsertMerchantCustomAttributesRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpsertMerchantCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:BulkUpsertMerchantCustomAttributesResponse result = check squareClient->bulkUpsertMerchantCustomAttributes({
    values: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveMerchant</summary>

<div>

RetrieveMerchant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantId` | <code>string</code> | Yes | The ID of the merchant to retrieve. If the string "me" is supplied as the ID,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveMerchantResponse|error`

**Sample code:**

```ballerina
square:RetrieveMerchantResponse result = check squareClient->retrieveMerchant("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "merchant": {
    "country": "ZZ",
    "business_name": "Sample name",
    "language_code": "200"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listMerchantCustomAttributes</summary>

<div>

ListMerchantCustomAttributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantId` | <code>string</code> | Yes | The ID of the target [merchant](entity:Merchant). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The cursor returned in the paged response from the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `visibilityFilter` | <code>VisibilityFilter</code> | No | Filters the `CustomAttributeDefinition` results by their `visibility` values. |
| `withDefinitions` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of each custom attribute. Set this parameter to `true` to get the name and description of each custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to return in a single paged response. This limit is advisory. The response might contain more or fewer results. The minimum value is 1 and the maximum value is 100. The default value is 20. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListMerchantCustomAttributesResponse|error`

**Sample code:**

```ballerina
square:ListMerchantCustomAttributesResponse result = check squareClient->listMerchantCustomAttributes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "custom_attributes": [
    {
      "visibility": "VISIBILITY_HIDDEN",
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveMerchantCustomAttribute</summary>

<div>

RetrieveMerchantCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantId` | <code>string</code> | Yes | The ID of the target [merchant](entity:Merchant). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `withDefinition` | <code>boolean</code> | No | Indicates whether to return the [custom attribute definition](entity:CustomAttributeDefinition) in the `definition` field of the custom attribute. Set this parameter to `true` to get the name and description of the custom attribute, information about the data type, or other definition details. The default value is `false`. Defaults to `false`. |
| `version` | <code>int</code> | No | The current version of the custom attribute, which is used for strongly consistent reads to guarantee that you receive the most up-to-date data. When included in the request, Square returns the specified version or a higher version if one exists. If the specified version is higher than the current version, Square returns a `BAD_REQUEST` error. |

**Returns:** `RetrieveMerchantCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:RetrieveMerchantCustomAttributeResponse result = check squareClient->retrieveMerchantCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertMerchantCustomAttribute</summary>

<div>

UpsertMerchantCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantId` | <code>string</code> | Yes | The ID of the target [merchant](entity:Merchant). |
| `'key` | <code>string</code> | Yes |  |
| `payload` | <code>UpsertMerchantCustomAttributeRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertMerchantCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:UpsertMerchantCustomAttributeResponse result = check squareClient->upsertMerchantCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    customAttribute: {
        visibility: "VISIBILITY_HIDDEN",
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "custom_attribute": {
    "visibility": "VISIBILITY_HIDDEN",
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteMerchantCustomAttribute</summary>

<div>

DeleteMerchantCustomAttribute.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantId` | <code>string</code> | Yes | The ID of the target [merchant](entity:Merchant). |
| `'key` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteMerchantCustomAttributeResponse|error`

**Sample code:**

```ballerina
square:DeleteMerchantCustomAttributeResponse result = check squareClient->deleteMerchantCustomAttribute("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Online checkout

<details>
<summary>retrieveLocationSettings</summary>

<div>

RetrieveLocationSettings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location for which to retrieve settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveLocationSettingsResponse|error`

**Sample code:**

```ballerina
square:RetrieveLocationSettingsResponse result = check squareClient->retrieveLocationSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "location_settings": {
    "customer_notes_enabled": false,
    "updated_at": "2026-01-15T00:00:00",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateLocationSettings</summary>

<div>

UpdateLocationSettings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `locationId` | <code>string</code> | Yes | The ID of the location for which to retrieve settings. |
| `payload` | <code>UpdateLocationSettingsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateLocationSettingsResponse|error`

**Sample code:**

```ballerina
square:UpdateLocationSettingsResponse result = check squareClient->updateLocationSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    locationSettings: {
        customerNotesEnabled: false,
        updatedAt: "2026-01-15T00:00:00",
        locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "location_settings": {
    "customer_notes_enabled": false,
    "updated_at": "2026-01-15T00:00:00",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveMerchantSettings</summary>

<div>

RetrieveMerchantSettings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveMerchantSettingsResponse|error`

**Sample code:**

```ballerina
square:RetrieveMerchantSettingsResponse result = check squareClient->retrieveMerchantSettings();
```

**Sample response:**

```json
{
  "merchant_settings": {
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateMerchantSettings</summary>

<div>

UpdateMerchantSettings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateMerchantSettingsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateMerchantSettingsResponse|error`

**Sample code:**

```ballerina
square:UpdateMerchantSettingsResponse result = check squareClient->updateMerchantSettings({
    merchantSettings: {
        updatedAt: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "merchant_settings": {
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listPaymentLinks</summary>

<div>

ListPaymentLinks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. If a cursor is not provided, the endpoint returns the first page of the results. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | A limit on the number of results to return per page. The limit is advisory and the implementation might return more or less results. If the supplied limit is negative, zero, or greater than the maximum limit of 1000, it is ignored. Default value: `100`. |

**Returns:** `ListPaymentLinksResponse|error`

**Sample code:**

```ballerina
square:ListPaymentLinksResponse result = check squareClient->listPaymentLinks();
```

**Sample response:**

```json
{
  "cursor": "string",
  "payment_links": [
    {
      "version": 1,
      "updated_at": "2026-01-15T00:00:00",
      "payment_note": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPaymentLink</summary>

<div>

CreatePaymentLink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreatePaymentLinkRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreatePaymentLinkResponse|error`

**Sample code:**

```ballerina
square:CreatePaymentLinkResponse result = check squareClient->createPaymentLink({
    paymentNote: "string",
    prePopulatedData: {
        buyerEmail: "user@example.com",
        buyerPhoneNumber: "INV-0001"
    },
    idempotencyKey: "string",
    description: "Sample description"
});
```

**Sample response:**

```json
{
  "related_resources": {
    "subscription_plans": [
      {
        "type": "ITEM",
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ],
    "orders": [
      {
        "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "payment_link": {
    "version": 1,
    "updated_at": "2026-01-15T00:00:00",
    "payment_note": "string"
  }
}
```

</div>
</details>

<details>
<summary>retrievePaymentLink</summary>

<div>

RetrievePaymentLink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of link to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrievePaymentLinkResponse|error`

**Sample code:**

```ballerina
square:RetrievePaymentLinkResponse result = check squareClient->retrievePaymentLink("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "payment_link": {
    "version": 1,
    "updated_at": "2026-01-15T00:00:00",
    "payment_note": "string"
  }
}
```

</div>
</details>

<details>
<summary>updatePaymentLink</summary>

<div>

UpdatePaymentLink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the payment link to update. |
| `payload` | <code>UpdatePaymentLinkRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdatePaymentLinkResponse|error`

**Sample code:**

```ballerina
square:UpdatePaymentLinkResponse result = check squareClient->updatePaymentLink("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    paymentLink: {
        version: 1,
        updatedAt: "2026-01-15T00:00:00",
        paymentNote: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "payment_link": {
    "version": 1,
    "updated_at": "2026-01-15T00:00:00",
    "payment_note": "string"
  }
}
```

</div>
</details>

<details>
<summary>deletePaymentLink</summary>

<div>

DeletePaymentLink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the payment link to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeletePaymentLinkResponse|error`

**Sample code:**

```ballerina
square:DeletePaymentLinkResponse result = check squareClient->deletePaymentLink("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cancelled_order_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Payments

<details>
<summary>listPayments</summary>

<div>

ListPayments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `isOfflinePayment` | <code>boolean</code> | No | Whether the payment was taken offline or not. Defaults to `false`. |
| `offlineEndTime` | <code>string</code> | No | Indicates the end of the time range for which to retrieve offline payments, in RFC 3339 format for timestamps. The range is determined using the `offline_payment_details.client_created_at` field for each Payment. If set, payments without a value set in `offline_payment_details.client_created_at` will not be returned. Default: The current time. |
| `endTime` | <code>string</code> | No | Indicates the end of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `created_at` field for each Payment. Default: The current time. |
| `beginTime` | <code>string</code> | No | Indicates the start of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `created_at` field for each Payment. Inclusive. Default: The current time minus one year. |
| `updatedAtBeginTime` | <code>string</code> | No | Indicates the start of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `updated_at` field for each Payment. |
| `locationId` | <code>string</code> | No | Limit results to the location supplied. By default, results are returned for the default (main) location associated with the seller. |
| `total` | <code>int</code> | No | The exact amount in the `total_money` for a payment. |
| `last4` | <code>string</code> | No | The last four digits of a payment card. |
| `sortField` | <code>ListPaymentsRequestSortField</code> | No | The field used to sort results by. The default is `CREATED_AT`. |
| `cardBrand` | <code>string</code> | No | The brand of the payment card (for example, VISA). |
| `'limit` | <code>int</code> | No | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. Default: `100`. |
| `sortOrder` | <code>string</code> | No | The order in which results are listed by `ListPaymentsRequest.sort_field`: - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `offlineBeginTime` | <code>string</code> | No | Indicates the start of the time range for which to retrieve offline payments, in RFC 3339 format for timestamps. The range is determined using the `offline_payment_details.client_created_at` field for each Payment. If set, payments without a value set in `offline_payment_details.client_created_at` will not be returned. Default: The current time. |
| `updatedAtEndTime` | <code>string</code> | No | Indicates the end of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `updated_at` field for each Payment. |

**Returns:** `ListPaymentsResponse|error`

**Sample code:**

```ballerina
square:ListPaymentsResponse result = check squareClient->listPayments();
```

**Sample response:**

```json
{
  "cursor": "string",
  "payments": [
    {
      "note": "string",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPayment</summary>

<div>

CreatePayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreatePaymentRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreatePaymentResponse|error`

**Sample code:**

```ballerina
square:CreatePaymentResponse result = check squareClient->createPayment({
    idempotencyKey: "string",
    sourceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    note: "string",
    appFeeMoney: {
        amount: 1,
        currency: "UNKNOWN_CURRENCY"
    }
});
```

**Sample response:**

```json
{
  "payment": {
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelPaymentByIdempotencyKey</summary>

<div>

CancelPaymentByIdempotencyKey.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CancelPaymentByIdempotencyKeyRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelPaymentByIdempotencyKeyResponse|error`

**Sample code:**

```ballerina
square:CancelPaymentByIdempotencyKeyResponse result = check squareClient->cancelPaymentByIdempotencyKey({
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getPayment</summary>

<div>

GetPayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentId` | <code>string</code> | Yes | A unique ID for the desired payment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetPaymentResponse|error`

**Sample code:**

```ballerina
square:GetPaymentResponse result = check squareClient->getPayment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "payment": {
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updatePayment</summary>

<div>

UpdatePayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentId` | <code>string</code> | Yes | The ID of the payment to update. |
| `payload` | <code>UpdatePaymentRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdatePaymentResponse|error`

**Sample code:**

```ballerina
square:UpdatePaymentResponse result = check squareClient->updatePayment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    payment: {
        note: "string",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "payment": {
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelPayment</summary>

<div>

CancelPayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentId` | <code>string</code> | Yes | The ID of the payment to cancel. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelPaymentResponse|error`

**Sample code:**

```ballerina
square:CancelPaymentResponse result = check squareClient->cancelPayment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "payment": {
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>completePayment</summary>

<div>

CompletePayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentId` | <code>string</code> | Yes | The unique ID identifying the payment to be completed. |
| `payload` | <code>CompletePaymentRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CompletePaymentResponse|error`

**Sample code:**

```ballerina
square:CompletePaymentResponse result = check squareClient->completePayment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    versionToken: "string"
});
```

**Sample response:**

```json
{
  "payment": {
    "note": "string",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Payouts

<details>
<summary>listPayouts</summary>

<div>

ListPayouts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). If request parameters change between requests, subsequent results may contain duplicates or missing records. |
| `endTime` | <code>string</code> | No | The timestamp for the end of the payout creation time, in RFC 3339 format. Default: The current time. |
| `'limit` | <code>int</code> | No | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. Default: `100`. |
| `beginTime` | <code>string</code> | No | The timestamp for the beginning of the payout creation time, in RFC 3339 format. Inclusive. Default: The current time minus one year. |
| `sortOrder` | <code>SortOrder</code> | No | The order in which payouts are listed. |
| `locationId` | <code>string</code> | No | The ID of the location for which to list the payouts. By default, payouts are returned for the default (main) location associated with the seller. |
| `status` | <code>PayoutStatus</code> | No | If provided, only payouts with the given status are returned. |

**Returns:** `ListPayoutsResponse|error`

**Sample code:**

```ballerina
square:ListPayoutsResponse result = check squareClient->listPayouts();
```

**Sample response:**

```json
{
  "payouts": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getPayout</summary>

<div>

GetPayout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payoutId` | <code>string</code> | Yes | The ID of the payout to retrieve the information for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetPayoutResponse|error`

**Sample code:**

```ballerina
square:GetPayoutResponse result = check squareClient->getPayout("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "payout": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "location_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listPayoutEntries</summary>

<div>

ListPayoutEntries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payoutId` | <code>string</code> | Yes | The ID of the payout to retrieve the information for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). If request parameters change between requests, subsequent results may contain duplicates or missing records. |
| `'limit` | <code>int</code> | No | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. Default: `100`. |
| `sortOrder` | <code>SortOrder</code> | No | The order in which payout entries are listed. |

**Returns:** `ListPayoutEntriesResponse|error`

**Sample code:**

```ballerina
square:ListPayoutEntriesResponse result = check squareClient->listPayoutEntries("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "payout_entries": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "payout_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "type": "ADJUSTMENT"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Refunds

<details>
<summary>listPaymentRefunds</summary>

<div>

ListPaymentRefunds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `sortField` | <code>ListPaymentRefundsRequestSortField</code> | No | The field used to sort results by. The default is `CREATED_AT`. |
| `endTime` | <code>string</code> | No | Indicates the end of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `created_at` field for each `PaymentRefund`. Default: The current time. |
| `'limit` | <code>int</code> | No | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. If the supplied value is greater than 100, no more than 100 results are returned. Default: 100. |
| `beginTime` | <code>string</code> | No | Indicates the start of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `created_at` field for each `PaymentRefund`. Default: The current time minus one year. |
| `sourceType` | <code>string</code> | No | If provided, only returns refunds whose payments have the indicated source type. Current values include `CARD`, `BANK_ACCOUNT`, `WALLET`, `CASH`, and `EXTERNAL`. For information about these payment source types, see [Take Payments](https://developer.squareup.com/docs/payments-api/take-payments). Default: If omitted, refunds are returned regardless of the source type. |
| `updatedAtBeginTime` | <code>string</code> | No | Indicates the start of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `updated_at` field for each `PaymentRefund`. Default: If omitted, the time range starts at `begin_time`. |
| `sortOrder` | <code>string</code> | No | The order in which results are listed by `PaymentRefund.created_at`: - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `locationId` | <code>string</code> | No | Limit results to the location supplied. By default, results are returned for all locations associated with the seller. |
| `updatedAtEndTime` | <code>string</code> | No | Indicates the end of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `updated_at` field for each `PaymentRefund`. Default: The current time. |
| `status` | <code>string</code> | No | If provided, only refunds with the given status are returned. For a list of refund status values, see [PaymentRefund](entity:PaymentRefund). Default: If omitted, refunds are returned regardless of their status. |

**Returns:** `ListPaymentRefundsResponse|error`

**Sample code:**

```ballerina
square:ListPaymentRefundsResponse result = check squareClient->listPaymentRefunds();
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refunds": [
    {
      "amount_money": {},
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reason": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>refundPayment</summary>

<div>

RefundPayment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RefundPaymentRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RefundPaymentResponse|error`

**Sample code:**

```ballerina
square:RefundPaymentResponse result = check squareClient->refundPayment({
    amountMoney: {
        amount: 1,
        currency: "UNKNOWN_CURRENCY"
    },
    idempotencyKey: "string",
    reason: "string",
    appFeeMoney: {
        amount: 1,
        currency: "UNKNOWN_CURRENCY"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "amount_money": {},
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reason": "string"
  }
}
```

</div>
</details>

<details>
<summary>getPaymentRefund</summary>

<div>

GetPaymentRefund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `refundId` | <code>string</code> | Yes | The unique ID for the desired `PaymentRefund`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetPaymentRefundResponse|error`

**Sample code:**

```ballerina
square:GetPaymentRefundResponse result = check squareClient->getPaymentRefund("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "amount_money": {},
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reason": "string"
  }
}
```

</div>
</details>

#### Sites

<details>
<summary>listSites</summary>

<div>

ListSites.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ListSitesResponse|error`

**Sample code:**

```ballerina
square:ListSitesResponse result = check squareClient->listSites();
```

**Sample response:**

```json
{
  "sites": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "is_published": false,
      "domain": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveSnippet</summary>

<div>

RetrieveSnippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | The ID of the site that contains the snippet. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveSnippetResponse|error`

**Sample code:**

```ballerina
square:RetrieveSnippetResponse result = check squareClient->retrieveSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "snippet": {
    "content": "string",
    "updated_at": "2026-01-15T00:00:00",
    "site_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>upsertSnippet</summary>

<div>

UpsertSnippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | The ID of the site where you want to add or update the snippet. |
| `payload` | <code>UpsertSnippetRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertSnippetResponse|error`

**Sample code:**

```ballerina
square:UpsertSnippetResponse result = check squareClient->upsertSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    snippet: {
        content: "string",
        updatedAt: "2026-01-15T00:00:00",
        siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "snippet": {
    "content": "string",
    "updated_at": "2026-01-15T00:00:00",
    "site_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteSnippet</summary>

<div>

DeleteSnippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | The ID of the site that contains the snippet. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteSnippetResponse|error`

**Sample code:**

```ballerina
square:DeleteSnippetResponse result = check squareClient->deleteSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Subscriptions

<details>
<summary>createSubscription</summary>

<div>

CreateSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateSubscriptionResponse|error`

**Sample code:**

```ballerina
square:CreateSubscriptionResponse result = check squareClient->createSubscription({
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    customerId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    planVariationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    timezone: "string"
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkSwapPlan</summary>

<div>

BulkSwapPlan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkSwapPlanRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSwapPlanResponse|error`

**Sample code:**

```ballerina
square:BulkSwapPlanResponse result = check squareClient->bulkSwapPlan({
    oldPlanVariationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    newPlanVariationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    locationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "affected_subscriptions": 1,
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchSubscriptions</summary>

<div>

SearchSubscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchSubscriptionsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchSubscriptionsResponse|error`

**Sample code:**

```ballerina
square:SearchSubscriptionsResponse result = check squareClient->searchSubscriptions({
    cursor: "string",
    include: ["string"],
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "subscriptions": [
    {
      "invoice_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "charged_through_date": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveSubscription</summary>

<div>

RetrieveSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A query parameter to specify related information to be included in the response. The supported query parameter values are: - `actions`: to include scheduled actions on the targeted subscription. |

**Returns:** `RetrieveSubscriptionResponse|error`

**Sample code:**

```ballerina
square:RetrieveSubscriptionResponse result = check squareClient->retrieveSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateSubscription</summary>

<div>

UpdateSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to update. |
| `payload` | <code>UpdateSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateSubscriptionResponse|error`

**Sample code:**

```ballerina
square:UpdateSubscriptionResponse result = check squareClient->updateSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    subscription: {
        invoiceIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        planVariationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        chargedThroughDate: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteSubscriptionAction</summary>

<div>

DeleteSubscriptionAction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription the targeted action is to act upon. |
| `actionId` | <code>string</code> | Yes | The ID of the targeted action to be deleted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteSubscriptionActionResponse|error`

**Sample code:**

```ballerina
square:DeleteSubscriptionActionResponse result = check squareClient->deleteSubscriptionAction("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>changeBillingAnchorDate</summary>

<div>

ChangeBillingAnchorDate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to update the billing anchor date. |
| `payload` | <code>ChangeBillingAnchorDateRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ChangeBillingAnchorDateResponse|error`

**Sample code:**

```ballerina
square:ChangeBillingAnchorDateResponse result = check squareClient->changeBillingAnchorDate("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    effectiveDate: "2026-01-15T00:00:00",
    monthlyBillingAnchorDate: 1
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "actions": [
    {
      "effective_date": "2026-01-15T00:00:00",
      "new_plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelSubscription</summary>

<div>

CancelSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to cancel. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelSubscriptionResponse|error`

**Sample code:**

```ballerina
square:CancelSubscriptionResponse result = check squareClient->cancelSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "actions": [
    {
      "effective_date": "2026-01-15T00:00:00",
      "new_plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listSubscriptionEvents</summary>

<div>

ListSubscriptionEvents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to retrieve the events for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | When the total number of resulting subscription events exceeds the limit of a paged response, specify the cursor returned from a preceding response here to fetch the next set of results. If the cursor is unset, the response contains the last page of the results. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `'limit` | <code>int</code> | No | The upper limit on the number of subscription events to return in a paged response. |

**Returns:** `ListSubscriptionEventsResponse|error`

**Sample code:**

```ballerina
square:ListSubscriptionEventsResponse result = check squareClient->listSubscriptionEvents("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "cursor": "string",
  "subscription_events": [
    {
      "subscription_event_type": "START_SUBSCRIPTION",
      "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "effective_date": "2026-01-15T00:00:00",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>pauseSubscription</summary>

<div>

PauseSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to pause. |
| `payload` | <code>PauseSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PauseSubscriptionResponse|error`

**Sample code:**

```ballerina
square:PauseSubscriptionResponse result = check squareClient->pauseSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    pauseEffectiveDate: "2026-01-15T00:00:00",
    resumeEffectiveDate: "2026-01-15T00:00:00",
    pauseCycleDuration: 1,
    pauseReason: "string"
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "actions": [
    {
      "effective_date": "2026-01-15T00:00:00",
      "new_plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>resumeSubscription</summary>

<div>

ResumeSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to resume. |
| `payload` | <code>ResumeSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ResumeSubscriptionResponse|error`

**Sample code:**

```ballerina
square:ResumeSubscriptionResponse result = check squareClient->resumeSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    resumeEffectiveDate: "2026-01-15T00:00:00",
    resumeChangeTiming: "IMMEDIATE"
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "actions": [
    {
      "effective_date": "2026-01-15T00:00:00",
      "new_plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>swapPlan</summary>

<div>

SwapPlan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | The ID of the subscription to swap the subscription plan for. |
| `payload` | <code>SwapPlanRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SwapPlanResponse|error`

**Sample code:**

```ballerina
square:SwapPlanResponse result = check squareClient->swapPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    newPlanVariationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    phases: [{
        ordinal: 1,
        orderTemplateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "subscription": {
    "invoice_ids": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    ],
    "plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "charged_through_date": "2026-01-15T00:00:00"
  },
  "actions": [
    {
      "effective_date": "2026-01-15T00:00:00",
      "new_plan_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Team members

<details>
<summary>createTeamMember</summary>

<div>

CreateTeamMember.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTeamMemberRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTeamMemberResponse|error`

**Sample code:**

```ballerina
square:CreateTeamMemberResponse result = check squareClient->createTeamMember({
    teamMember: {
        emailAddress: "user@example.com",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        updatedAt: "2026-01-15T00:00:00"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "team_member": {
    "email_address": "user@example.com",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkCreateTeamMembers</summary>

<div>

BulkCreateTeamMembers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkCreateTeamMembersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkCreateTeamMembersResponse|error`

**Sample code:**

```ballerina
square:BulkCreateTeamMembersResponse result = check squareClient->bulkCreateTeamMembers({
    teamMembers: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpdateTeamMembers</summary>

<div>

BulkUpdateTeamMembers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpdateTeamMembersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpdateTeamMembersResponse|error`

**Sample code:**

```ballerina
square:BulkUpdateTeamMembersResponse result = check squareClient->bulkUpdateTeamMembers({
    teamMembers: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listJobs</summary>

<div>

ListJobs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | The pagination cursor returned by the previous call to this endpoint. Provide this cursor to retrieve the next page of results for your original request. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

**Returns:** `ListJobsResponse|error`

**Sample code:**

```ballerina
square:ListJobsResponse result = check squareClient->listJobs();
```

**Sample response:**

```json
{
  "cursor": "string",
  "jobs": [
    {
      "is_tip_eligible": false,
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createJob</summary>

<div>

CreateJob.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateJobRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateJobResponse|error`

**Sample code:**

```ballerina
square:CreateJobResponse result = check squareClient->createJob({
    idempotencyKey: "string",
    job: {
        isTipEligible: false,
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "job": {
    "is_tip_eligible": false,
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveJob</summary>

<div>

RetrieveJob.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The ID of the job to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveJobResponse|error`

**Sample code:**

```ballerina
square:RetrieveJobResponse result = check squareClient->retrieveJob("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "job": {
    "is_tip_eligible": false,
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateJob</summary>

<div>

UpdateJob.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The ID of the job to update. |
| `payload` | <code>UpdateJobRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateJobResponse|error`

**Sample code:**

```ballerina
square:UpdateJobResponse result = check squareClient->updateJob("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    job: {
        isTipEligible: false,
        updatedAt: "2026-01-15T00:00:00",
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "job": {
    "is_tip_eligible": false,
    "updated_at": "2026-01-15T00:00:00",
    "created_at": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchTeamMembers</summary>

<div>

SearchTeamMembers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTeamMembersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTeamMembersResponse|error`

**Sample code:**

```ballerina
square:SearchTeamMembersResponse result = check squareClient->searchTeamMembers({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "team_members": [
    {
      "email_address": "user@example.com",
      "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveTeamMember</summary>

<div>

RetrieveTeamMember.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamMemberId` | <code>string</code> | Yes | The ID of the team member to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTeamMemberResponse|error`

**Sample code:**

```ballerina
square:RetrieveTeamMemberResponse result = check squareClient->retrieveTeamMember("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "team_member": {
    "email_address": "user@example.com",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTeamMember</summary>

<div>

UpdateTeamMember.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamMemberId` | <code>string</code> | Yes | The ID of the team member to update. |
| `payload` | <code>UpdateTeamMemberRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateTeamMemberResponse|error`

**Sample code:**

```ballerina
square:UpdateTeamMemberResponse result = check squareClient->updateTeamMember("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    teamMember: {
        emailAddress: "user@example.com",
        referenceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        updatedAt: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "team_member": {
    "email_address": "user@example.com",
    "reference_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveWageSetting</summary>

<div>

RetrieveWageSetting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamMemberId` | <code>string</code> | Yes | The ID of the team member for which to retrieve the wage setting. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveWageSettingResponse|error`

**Sample code:**

```ballerina
square:RetrieveWageSettingResponse result = check squareClient->retrieveWageSetting("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "wage_setting": {
    "updated_at": "2026-01-15T00:00:00",
    "is_overtime_exempt": false,
    "created_at": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateWageSetting</summary>

<div>

UpdateWageSetting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamMemberId` | <code>string</code> | Yes | The ID of the team member for which to update the `WageSetting` object. |
| `payload` | <code>UpdateWageSettingRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateWageSettingResponse|error`

**Sample code:**

```ballerina
square:UpdateWageSettingResponse result = check squareClient->updateWageSetting("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    wageSetting: {
        updatedAt: "2026-01-15T00:00:00",
        isOvertimeExempt: false,
        createdAt: "string"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "wage_setting": {
    "updated_at": "2026-01-15T00:00:00",
    "is_overtime_exempt": false,
    "created_at": "string"
  }
}
```

</div>
</details>

#### Terminals

<details>
<summary>createTerminalAction</summary>

<div>

CreateTerminalAction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTerminalActionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTerminalActionResponse|error`

**Sample code:**

```ballerina
square:CreateTerminalActionResponse result = check squareClient->createTerminalAction({
    idempotencyKey: "string",
    action: {
        awaitNextActionDuration: "string",
        deadlineDuration: "string",
        deviceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "action": {
    "await_next_action_duration": "string",
    "deadline_duration": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchTerminalActions</summary>

<div>

SearchTerminalActions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTerminalActionsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTerminalActionsResponse|error`

**Sample code:**

```ballerina
square:SearchTerminalActionsResponse result = check squareClient->searchTerminalActions({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "action": [
    {
      "await_next_action_duration": "string",
      "deadline_duration": "string",
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTerminalAction</summary>

<div>

GetTerminalAction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `actionId` | <code>string</code> | Yes | Unique ID for the desired `TerminalAction`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetTerminalActionResponse|error`

**Sample code:**

```ballerina
square:GetTerminalActionResponse result = check squareClient->getTerminalAction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "action": {
    "await_next_action_duration": "string",
    "deadline_duration": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelTerminalAction</summary>

<div>

CancelTerminalAction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `actionId` | <code>string</code> | Yes | Unique ID for the desired `TerminalAction`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelTerminalActionResponse|error`

**Sample code:**

```ballerina
square:CancelTerminalActionResponse result = check squareClient->cancelTerminalAction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "action": {
    "await_next_action_duration": "string",
    "deadline_duration": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>dismissTerminalAction</summary>

<div>

DismissTerminalAction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `actionId` | <code>string</code> | Yes | Unique ID for the `TerminalAction` associated with the action to be dismissed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DismissTerminalActionResponse|error`

**Sample code:**

```ballerina
square:DismissTerminalActionResponse result = check squareClient->dismissTerminalAction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "action": {
    "await_next_action_duration": "string",
    "deadline_duration": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTerminalCheckout</summary>

<div>

CreateTerminalCheckout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTerminalCheckoutRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTerminalCheckoutResponse|error`

**Sample code:**

```ballerina
square:CreateTerminalCheckoutResponse result = check squareClient->createTerminalCheckout({
    idempotencyKey: "string",
    checkout: {
        amountMoney: {},
        deviceOptions: {
            deviceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        },
        note: "string"
    }
});
```

**Sample response:**

```json
{
  "checkout": {
    "amount_money": {},
    "device_options": {
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "note": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchTerminalCheckouts</summary>

<div>

SearchTerminalCheckouts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTerminalCheckoutsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTerminalCheckoutsResponse|error`

**Sample code:**

```ballerina
square:SearchTerminalCheckoutsResponse result = check squareClient->searchTerminalCheckouts({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "checkouts": [
    {
      "amount_money": {},
      "device_options": {
        "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      },
      "note": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTerminalCheckout</summary>

<div>

GetTerminalCheckout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `checkoutId` | <code>string</code> | Yes | The unique ID for the desired `TerminalCheckout`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetTerminalCheckoutResponse|error`

**Sample code:**

```ballerina
square:GetTerminalCheckoutResponse result = check squareClient->getTerminalCheckout("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "checkout": {
    "amount_money": {},
    "device_options": {
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "note": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelTerminalCheckout</summary>

<div>

CancelTerminalCheckout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `checkoutId` | <code>string</code> | Yes | The unique ID for the desired `TerminalCheckout`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelTerminalCheckoutResponse|error`

**Sample code:**

```ballerina
square:CancelTerminalCheckoutResponse result = check squareClient->cancelTerminalCheckout("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "checkout": {
    "amount_money": {},
    "device_options": {
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "note": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>dismissTerminalCheckout</summary>

<div>

DismissTerminalCheckout.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `checkoutId` | <code>string</code> | Yes | Unique ID for the `TerminalCheckout` associated with the checkout to be dismissed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DismissTerminalCheckoutResponse|error`

**Sample code:**

```ballerina
square:DismissTerminalCheckoutResponse result = check squareClient->dismissTerminalCheckout("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "checkout": {
    "amount_money": {},
    "device_options": {
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "note": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTerminalRefund</summary>

<div>

CreateTerminalRefund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTerminalRefundRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTerminalRefundResponse|error`

**Sample code:**

```ballerina
square:CreateTerminalRefundResponse result = check squareClient->createTerminalRefund({
    idempotencyKey: "string",
    refund: {
        reason: "string",
        deviceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        amountMoney: {},
        paymentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "reason": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "amount_money": {},
    "payment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>searchTerminalRefunds</summary>

<div>

SearchTerminalRefunds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTerminalRefundsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTerminalRefundsResponse|error`

**Sample code:**

```ballerina
square:SearchTerminalRefundsResponse result = check squareClient->searchTerminalRefunds({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refunds": [
    {
      "reason": "string",
      "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "amount_money": {},
      "payment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTerminalRefund</summary>

<div>

GetTerminalRefund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `terminalRefundId` | <code>string</code> | Yes | The unique ID for the desired `TerminalRefund`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetTerminalRefundResponse|error`

**Sample code:**

```ballerina
square:GetTerminalRefundResponse result = check squareClient->getTerminalRefund("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "reason": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "amount_money": {},
    "payment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>cancelTerminalRefund</summary>

<div>

CancelTerminalRefund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `terminalRefundId` | <code>string</code> | Yes | The unique ID for the desired `TerminalRefund`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelTerminalRefundResponse|error`

**Sample code:**

```ballerina
square:CancelTerminalRefundResponse result = check squareClient->cancelTerminalRefund("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "reason": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "amount_money": {},
    "payment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>dismissTerminalRefund</summary>

<div>

DismissTerminalRefund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `terminalRefundId` | <code>string</code> | Yes | Unique ID for the `TerminalRefund` associated with the refund to be dismissed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DismissTerminalRefundResponse|error`

**Sample code:**

```ballerina
square:DismissTerminalRefundResponse result = check squareClient->dismissTerminalRefund("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ],
  "refund": {
    "reason": "string",
    "device_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "amount_money": {},
    "payment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

#### Transfer orders

<details>
<summary>createTransferOrder</summary>

<div>

CreateTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTransferOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateTransferOrderResponse|error`

**Sample code:**

```ballerina
square:CreateTransferOrderResponse result = check squareClient->createTransferOrder({
    transferOrder: {
        destinationLocationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        sourceLocationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdByTeamMemberId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchTransferOrders</summary>

<div>

SearchTransferOrders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchTransferOrdersRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchTransferOrdersResponse|error`

**Sample code:**

```ballerina
square:SearchTransferOrdersResponse result = check squareClient->searchTransferOrders({
    cursor: "string",
    'limit: 1
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "transfer_orders": [
    {
      "notes": "string",
      "created_at": "string",
      "line_items": [
        {
          "quantity_ordered": "string",
          "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }
      ]
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveTransferOrder</summary>

<div>

RetrieveTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveTransferOrderResponse|error`

**Sample code:**

```ballerina
square:RetrieveTransferOrderResponse result = check squareClient->retrieveTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTransferOrder</summary>

<div>

UpdateTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to update. |
| `payload` | <code>UpdateTransferOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateTransferOrderResponse|error`

**Sample code:**

```ballerina
square:UpdateTransferOrderResponse result = check squareClient->updateTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transferOrder: {
        expectedAt: "string",
        notes: "string",
        destinationLocationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    idempotencyKey: "string",
    version: 1
});
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTransferOrder</summary>

<div>

DeleteTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `version` | <code>int</code> | No | Version for optimistic concurrency. |

**Returns:** `DeleteTransferOrderResponse|error`

**Sample code:**

```ballerina
square:DeleteTransferOrderResponse result = check squareClient->deleteTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>cancelTransferOrder</summary>

<div>

CancelTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to cancel. Must be in STARTED or PARTIALLY_RECEIVED status. |
| `payload` | <code>CancelTransferOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CancelTransferOrderResponse|error`

**Sample code:**

```ballerina
square:CancelTransferOrderResponse result = check squareClient->cancelTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    version: 1
});
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>receiveTransferOrder</summary>

<div>

ReceiveTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to receive items for. |
| `payload` | <code>ReceiveTransferOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ReceiveTransferOrderResponse|error`

**Sample code:**

```ballerina
square:ReceiveTransferOrderResponse result = check squareClient->receiveTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    receipt: {
        lineItems: [{
            transferOrderLineUid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }]
    },
    version: 1
});
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>startTransferOrder</summary>

<div>

StartTransferOrder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferOrderId` | <code>string</code> | Yes | The ID of the transfer order to start. Must be in DRAFT status. |
| `payload` | <code>StartTransferOrderRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `StartTransferOrderResponse|error`

**Sample code:**

```ballerina
square:StartTransferOrderResponse result = check squareClient->startTransferOrder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string",
    version: 1
});
```

**Sample response:**

```json
{
  "transfer_order": {
    "notes": "string",
    "created_at": "string",
    "line_items": [
      {
        "quantity_ordered": "string",
        "item_variation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      }
    ]
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Vendors

<details>
<summary>bulkCreateVendors</summary>

<div>

BulkCreateVendors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkCreateVendorsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkCreateVendorsResponse|error`

**Sample code:**

```ballerina
square:BulkCreateVendorsResponse result = check squareClient->bulkCreateVendors({
    vendors: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkRetrieveVendors</summary>

<div>

BulkRetrieveVendors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkRetrieveVendorsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkRetrieveVendorsResponse|error`

**Sample code:**

```ballerina
square:BulkRetrieveVendorsResponse result = check squareClient->bulkRetrieveVendors({
    vendorIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>bulkUpdateVendors</summary>

<div>

BulkUpdateVendors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkUpdateVendorsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkUpdateVendorsResponse|error`

**Sample code:**

```ballerina
square:BulkUpdateVendorsResponse result = check squareClient->bulkUpdateVendors({
    vendors: {}
});
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createVendor</summary>

<div>

CreateVendor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateVendorRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateVendorResponse|error`

**Sample code:**

```ballerina
square:CreateVendorResponse result = check squareClient->createVendor({
    idempotencyKey: "string",
    vendor: {
        accountNumber: "INV-0001",
        note: "string",
        updatedAt: "2026-01-15T00:00:00"
    }
});
```

**Sample response:**

```json
{
  "vendor": {
    "account_number": "INV-0001",
    "note": "string",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchVendors</summary>

<div>

SearchVendors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchVendorsRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SearchVendorsResponse|error`

**Sample code:**

```ballerina
square:SearchVendorsResponse result = check squareClient->searchVendors({
    filter: {
        name: ["Sample name"],
        status: ["ACTIVE"]
    },
    cursor: "string",
    sort: {
        'field: "NAME",
        'order: "DESC"
    }
});
```

**Sample response:**

```json
{
  "cursor": "string",
  "vendors": [
    {
      "account_number": "INV-0001",
      "note": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveVendor</summary>

<div>

RetrieveVendor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vendorId` | <code>string</code> | Yes | ID of the [Vendor](entity:Vendor) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveVendorResponse|error`

**Sample code:**

```ballerina
square:RetrieveVendorResponse result = check squareClient->retrieveVendor("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "vendor": {
    "account_number": "INV-0001",
    "note": "string",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateVendor</summary>

<div>

UpdateVendor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vendorId` | <code>string</code> | Yes | ID of the [Vendor](entity:Vendor) to update. |
| `payload` | <code>UpdateVendorRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateVendorResponse|error`

**Sample code:**

```ballerina
square:UpdateVendorResponse result = check squareClient->updateVendor("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    vendor: {
        accountNumber: "INV-0001",
        note: "string",
        updatedAt: "2026-01-15T00:00:00"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "vendor": {
    "account_number": "INV-0001",
    "note": "string",
    "updated_at": "2026-01-15T00:00:00"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

#### Webhooks

<details>
<summary>listWebhookEventTypes</summary>

<div>

ListWebhookEventTypes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `apiVersion` | <code>string</code> | No | The API version for which to list event types. Setting this field overrides the default version used by the application. |

**Returns:** `ListWebhookEventTypesResponse|error`

**Sample code:**

```ballerina
square:ListWebhookEventTypesResponse result = check squareClient->listWebhookEventTypes();
```

**Sample response:**

```json
{
  "metadata": [
    {
      "event_type": "string",
      "api_version_introduced": "string",
      "release_status": "string"
    }
  ],
  "event_types": [
    "string"
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listWebhookSubscriptions</summary>

<div>

ListWebhookSubscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | A pagination cursor returned by a previous call to this endpoint. Provide this to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |
| `includeDisabled` | <code>boolean</code> | No | Includes disabled [Subscription](entity:WebhookSubscription)s. By default, all enabled [Subscription](entity:WebhookSubscription)s are returned. Defaults to `false`. |
| `'limit` | <code>int</code> | No | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. Default: 100. |
| `sortOrder` | <code>SortOrder</code> | No | Sorts the returned list by when the [Subscription](entity:WebhookSubscription) was created with the specified order. This field defaults to ASC. |

**Returns:** `ListWebhookSubscriptionsResponse|error`

**Sample code:**

```ballerina
square:ListWebhookSubscriptionsResponse result = check squareClient->listWebhookSubscriptions();
```

**Sample response:**

```json
{
  "cursor": "string",
  "subscriptions": [
    {
      "event_types": [
        "string"
      ],
      "updated_at": "2026-01-15T00:00:00",
      "signature_key": "string"
    }
  ],
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWebhookSubscription</summary>

<div>

CreateWebhookSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateWebhookSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateWebhookSubscriptionResponse|error`

**Sample code:**

```ballerina
square:CreateWebhookSubscriptionResponse result = check squareClient->createWebhookSubscription({
    subscription: {
        eventTypes: ["string"],
        updatedAt: "2026-01-15T00:00:00",
        signatureKey: "string"
    },
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "subscription": {
    "event_types": [
      "string"
    ],
    "updated_at": "2026-01-15T00:00:00",
    "signature_key": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>retrieveWebhookSubscription</summary>

<div>

RetrieveWebhookSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | [REQUIRED] The ID of the [Subscription](entity:WebhookSubscription) to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RetrieveWebhookSubscriptionResponse|error`

**Sample code:**

```ballerina
square:RetrieveWebhookSubscriptionResponse result = check squareClient->retrieveWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subscription": {
    "event_types": [
      "string"
    ],
    "updated_at": "2026-01-15T00:00:00",
    "signature_key": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateWebhookSubscription</summary>

<div>

UpdateWebhookSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | [REQUIRED] The ID of the [Subscription](entity:WebhookSubscription) to update. |
| `payload` | <code>UpdateWebhookSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateWebhookSubscriptionResponse|error`

**Sample code:**

```ballerina
square:UpdateWebhookSubscriptionResponse result = check squareClient->updateWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    subscription: {
        eventTypes: ["string"],
        updatedAt: "2026-01-15T00:00:00",
        signatureKey: "string"
    }
});
```

**Sample response:**

```json
{
  "subscription": {
    "event_types": [
      "string"
    ],
    "updated_at": "2026-01-15T00:00:00",
    "signature_key": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteWebhookSubscription</summary>

<div>

DeleteWebhookSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | [REQUIRED] The ID of the [Subscription](entity:WebhookSubscription) to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteWebhookSubscriptionResponse|error`

**Sample code:**

```ballerina
square:DeleteWebhookSubscriptionResponse result = check squareClient->deleteWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateWebhookSubscriptionSignatureKey</summary>

<div>

UpdateWebhookSubscriptionSignatureKey.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | [REQUIRED] The ID of the [Subscription](entity:WebhookSubscription) to update. |
| `payload` | <code>UpdateWebhookSubscriptionSignatureKeyRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateWebhookSubscriptionSignatureKeyResponse|error`

**Sample code:**

```ballerina
square:UpdateWebhookSubscriptionSignatureKeyResponse result = check squareClient->updateWebhookSubscriptionSignatureKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    idempotencyKey: "string"
});
```

**Sample response:**

```json
{
  "signature_key": "string",
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>testWebhookSubscription</summary>

<div>

TestWebhookSubscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | [REQUIRED] The ID of the [Subscription](entity:WebhookSubscription) to test. |
| `payload` | <code>TestWebhookSubscriptionRequest</code> | Yes | An object containing the fields to POST for the request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TestWebhookSubscriptionResponse|error`

**Sample code:**

```ballerina
square:TestWebhookSubscriptionResponse result = check squareClient->testWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    eventType: "string"
});
```

**Sample response:**

```json
{
  "subscription_test_result": {
    "status_code": 1,
    "updated_at": "2026-01-15T00:00:00",
    "payload": "string"
  },
  "errors": [
    {
      "code": "INTERNAL_SERVER_ERROR",
      "category": "API_ERROR",
      "field": "string"
    }
  ]
}
```

</div>
</details>
