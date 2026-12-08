---
connector: true
connector_name: "commercetools.pricingdiscount"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The commercetools Pricing Discount connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage cart discounts, discount codes, product discounts, and tax categories within a commercetools Project |

---

## Client

The `Client` connects to the commercetools HTTP API to manage cart discounts, discount codes, product discounts, and tax categories within a commercetools Project.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | Optional | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | Optional | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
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
import ballerinax/commercetools.pricingdiscount;

pricingdiscount:ConnectionConfig config = {
    auth: {
        tokenUrl: "https://auth.us-central1.gcp.commercetools.com/oauth/token",
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
pricingdiscount:Client client = check new (config, "https://api.us-central1.gcp.commercetools.com");
```

### Operations

#### Cart Discount Operations

<details>
<summary>listCartDiscounts</summary>

<div>

Returns a paged list of all cart discounts in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `offset` | <code>int</code> | No | Number of results to skip, for paging. Default 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | Whether to calculate and return `total` in the response. Default `true` |
| `limit` | <code>int</code> | No | Maximum number of results to return. Default 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate that filters the results. Can be repeated |
| `sort` | <code>string[]</code> | No | Sort expression, such as `createdAt desc`. Can be repeated |

**Returns:** `CartDiscountPagedQueryResponse|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscountPagedQueryResponse result = check client->listCartDiscounts(projectKey, 'limit = 50, offset = 0);
```

**Sample response:**

```json
{
  "limit": 20,
  "offset": 0,
  "count": 1,
  "total": 1,
  "results": [
    {
      "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
      "version": 2,
      "createdAt": "2024-01-15T10:00:00.000Z",
      "lastModifiedAt": "2024-01-20T12:00:00.000Z",
      "name": { "en": "Summer Sale 10%" },
      "description": { "en": "10% off all summer items" },
      "value": { "type": "relative", "permyriad": 1000 },
      "cartPredicate": "totalPrice > \"50.00 EUR\"",
      "sortOrder": "0.9",
      "isActive": true,
      "requiresDiscountCode": false,
      "stackingMode": "Stacking",
      "stores": [],
      "references": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCartDiscount</summary>

<div>

Creates a new cart discount in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `payload` | <code>CartDiscountDraft</code> | Yes | Cart discount draft to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->createCartDiscount(projectKey, {
    name: {"en": "Summer Sale"},
    value: {"type": "relative", "permyriad": 1000},
    cartPredicate: "1 = 1",
    sortOrder: "0.9",
    requiresDiscountCode: false,
    stackingMode: "Stacking"
});
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 1,
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-15T10:00:00.000Z",
  "name": { "en": "Summer Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": true,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>getCartDiscountByKey</summary>

<div>

Retrieves a single cart discount by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->getCartDiscountByKey(projectKey, "summer-sale");
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 2,
  "key": "summer-sale",
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-20T12:00:00.000Z",
  "name": { "en": "Summer Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": true,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>updateCartDiscountByKey</summary>

<div>

Updates a cart discount identified by its user-defined key using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `payload` | <code>CartDiscountUpdate</code> | Yes | Version and update actions for the cart discount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->updateCartDiscountByKey(projectKey, "summer-sale", {
    version: 2,
    actions: [{"action": "setIsActive", "isActive": false}]
});
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 3,
  "key": "summer-sale",
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-21T09:00:00.000Z",
  "name": { "en": "Summer Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": false,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>deleteCartDiscountByKey</summary>

<div>

Deletes a cart discount identified by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->deleteCartDiscountByKey(projectKey, "summer-sale", version = 3);
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 3,
  "key": "summer-sale",
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-21T09:00:00.000Z",
  "name": { "en": "Summer Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": false,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>getCartDiscountById</summary>

<div>

Retrieves a single cart discount by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->getCartDiscountById(projectKey, "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a");
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 2,
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-20T12:00:00.000Z",
  "name": { "en": "Summer Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": true,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>updateCartDiscountById</summary>

<div>

Updates a cart discount identified by its unique system-assigned ID using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>CartDiscountUpdate</code> | Yes | Version and update actions for the cart discount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->updateCartDiscountById(projectKey, "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a", {
    version: 2,
    actions: [{"action": "changeName", "name": {"en": "End of Season Sale"}}]
});
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 3,
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-21T09:00:00.000Z",
  "name": { "en": "End of Season Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": true,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

<details>
<summary>deleteCartDiscountById</summary>

<div>

Deletes a cart discount identified by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `CartDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:CartDiscount result = check client->deleteCartDiscountById(projectKey, "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a", version = 3);
```

**Sample response:**

```json
{
  "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a",
  "version": 3,
  "createdAt": "2024-01-15T10:00:00.000Z",
  "lastModifiedAt": "2024-01-21T09:00:00.000Z",
  "name": { "en": "End of Season Sale" },
  "value": { "type": "relative", "permyriad": 1000 },
  "cartPredicate": "1 = 1",
  "sortOrder": "0.9",
  "isActive": true,
  "requiresDiscountCode": false,
  "stackingMode": "Stacking",
  "stores": [],
  "references": []
}
```

</div>
</details>

#### Discount Code Operations

<details>
<summary>listDiscountCodes</summary>

<div>

Returns a paged list of all discount codes in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `offset` | <code>int</code> | No | Number of results to skip, for paging. Default 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | Whether to calculate and return `total` in the response. Default `true` |
| `limit` | <code>int</code> | No | Maximum number of results to return. Default 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate that filters the results. Can be repeated |
| `sort` | <code>string[]</code> | No | Sort expression, such as `createdAt desc`. Can be repeated |

**Returns:** `DiscountCodePagedQueryResponse|error`

**Sample code:**

```ballerina
pricingdiscount:DiscountCodePagedQueryResponse result = check client->listDiscountCodes(projectKey, 'limit = 50, offset = 0);
```

**Sample response:**

```json
{
  "limit": 20,
  "offset": 0,
  "count": 1,
  "total": 1,
  "results": [
    {
      "id": "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b",
      "version": 1,
      "createdAt": "2024-02-01T08:00:00.000Z",
      "lastModifiedAt": "2024-02-01T08:00:00.000Z",
      "code": "SUMMER10",
      "isActive": true,
      "cartDiscounts": [
        { "typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a" }
      ],
      "references": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDiscountCode</summary>

<div>

Creates a new discount code that can be applied at checkout to trigger one or more cart discounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `payload` | <code>DiscountCodeDraft</code> | Yes | Discount code draft to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `DiscountCode|error`

**Sample code:**

```ballerina
pricingdiscount:DiscountCode result = check client->createDiscountCode(projectKey, {
    code: "SUMMER10",
    cartDiscounts: [{"typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a"}],
    isActive: true
});
```

**Sample response:**

```json
{
  "id": "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b",
  "version": 1,
  "createdAt": "2024-02-01T08:00:00.000Z",
  "lastModifiedAt": "2024-02-01T08:00:00.000Z",
  "code": "SUMMER10",
  "isActive": true,
  "cartDiscounts": [
    { "typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a" }
  ],
  "references": []
}
```

</div>
</details>

<details>
<summary>getDiscountCodeById</summary>

<div>

Retrieves a single discount code by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `DiscountCode|error`

**Sample code:**

```ballerina
pricingdiscount:DiscountCode result = check client->getDiscountCodeById(projectKey, "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b");
```

**Sample response:**

```json
{
  "id": "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b",
  "version": 1,
  "createdAt": "2024-02-01T08:00:00.000Z",
  "lastModifiedAt": "2024-02-01T08:00:00.000Z",
  "code": "SUMMER10",
  "isActive": true,
  "cartDiscounts": [
    { "typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a" }
  ],
  "references": []
}
```

</div>
</details>

<details>
<summary>updateDiscountCodeById</summary>

<div>

Updates a discount code identified by its unique system-assigned ID using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>DiscountCodeUpdate</code> | Yes | Version and update actions for the discount code |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `DiscountCode|error`

**Sample code:**

```ballerina
pricingdiscount:DiscountCode result = check client->updateDiscountCodeById(projectKey, "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b", {
    version: 1,
    actions: [{"action": "setIsActive", "isActive": false}]
});
```

**Sample response:**

```json
{
  "id": "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b",
  "version": 2,
  "createdAt": "2024-02-01T08:00:00.000Z",
  "lastModifiedAt": "2024-02-10T10:00:00.000Z",
  "code": "SUMMER10",
  "isActive": false,
  "cartDiscounts": [
    { "typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a" }
  ],
  "references": []
}
```

</div>
</details>

<details>
<summary>deleteDiscountCodeById</summary>

<div>

Deletes a discount code identified by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `DiscountCode|error`

**Sample code:**

```ballerina
pricingdiscount:DiscountCode result = check client->deleteDiscountCodeById(projectKey, "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b", version = 2);
```

**Sample response:**

```json
{
  "id": "b6e5f4c3-2c3d-5e6f-9a0b-1c2d3e4f5a6b",
  "version": 2,
  "createdAt": "2024-02-01T08:00:00.000Z",
  "lastModifiedAt": "2024-02-10T10:00:00.000Z",
  "code": "SUMMER10",
  "isActive": false,
  "cartDiscounts": [
    { "typeId": "cart-discount", "id": "a5f4e3d2-1b2c-4d5e-8f9a-0b1c2d3e4f5a" }
  ],
  "references": []
}
```

</div>
</details>

#### Product Discount Operations

<details>
<summary>listProductDiscounts</summary>

<div>

Returns a paged list of all product discounts in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `offset` | <code>int</code> | No | Number of results to skip, for paging. Default 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | Whether to calculate and return `total` in the response. Default `true` |
| `limit` | <code>int</code> | No | Maximum number of results to return. Default 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate that filters the results. Can be repeated |
| `sort` | <code>string[]</code> | No | Sort expression, such as `createdAt desc`. Can be repeated |

**Returns:** `ProductDiscountPagedQueryResponse|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscountPagedQueryResponse result = check client->listProductDiscounts(projectKey, 'limit = 50, offset = 0);
```

**Sample response:**

```json
{
  "limit": 20,
  "offset": 0,
  "count": 1,
  "total": 1,
  "results": [
    {
      "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
      "version": 1,
      "createdAt": "2024-03-01T09:00:00.000Z",
      "lastModifiedAt": "2024-03-01T09:00:00.000Z",
      "name": { "en": "10% off Electronics" },
      "value": { "type": "relative", "permyriad": 1000 },
      "predicate": "categories.id contains any (\"electronics-id\")",
      "sortOrder": "0.8",
      "isActive": true,
      "references": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>createProductDiscount</summary>

<div>

Creates a new product discount in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `payload` | <code>ProductDiscountDraft</code> | Yes | Product discount draft to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->createProductDiscount(projectKey, {
    name: {"en": "10% off Electronics"},
    value: {"type": "relative", "permyriad": 1000},
    predicate: "categories.id contains any (\"electronics-id\")",
    sortOrder: "0.8",
    isActive: true
});
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 1,
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-01T09:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.8",
  "isActive": true,
  "references": []
}
```

</div>
</details>

<details>
<summary>getProductDiscountByKey</summary>

<div>

Retrieves a single product discount by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->getProductDiscountByKey(projectKey, "electronics-10pct");
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 1,
  "key": "electronics-10pct",
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-01T09:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.8",
  "isActive": true,
  "references": []
}
```

</div>
</details>

<details>
<summary>updateProductDiscountByKey</summary>

<div>

Updates a product discount identified by its user-defined key using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `payload` | <code>ProductDiscountUpdate</code> | Yes | Version and update actions for the product discount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->updateProductDiscountByKey(projectKey, "electronics-10pct", {
    version: 1,
    actions: [{"action": "setIsActive", "isActive": false}]
});
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 2,
  "key": "electronics-10pct",
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-15T11:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.8",
  "isActive": false,
  "references": []
}
```

</div>
</details>

<details>
<summary>deleteProductDiscountByKey</summary>

<div>

Deletes a product discount identified by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->deleteProductDiscountByKey(projectKey, "electronics-10pct", version = 2);
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 2,
  "key": "electronics-10pct",
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-15T11:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "isActive": false,
  "references": []
}
```

</div>
</details>

<details>
<summary>getMatchingProductDiscount</summary>

<div>

Returns the product discount that matches a given product price, allowing callers to preview which discount would be applied to a specific price.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `payload` | <code>ProductDiscountMatchQuery</code> | Yes | Product and price to match against product discounts |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->getMatchingProductDiscount(projectKey, {
    productId: "prod-id-123",
    variantId: 1,
    staged: false,
    price: {
        value: {"type": "centPrecision", "currencyCode": "EUR", "centAmount": 5000, "fractionDigits": 2},
        country: "DE"
    }
});
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 1,
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-01T09:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.8",
  "isActive": true,
  "references": []
}
```

</div>
</details>

<details>
<summary>getProductDiscountById</summary>

<div>

Retrieves a single product discount by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->getProductDiscountById(projectKey, "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c");
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 1,
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-01T09:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.8",
  "isActive": true,
  "references": []
}
```

</div>
</details>

<details>
<summary>updateProductDiscountById</summary>

<div>

Updates a product discount identified by its unique system-assigned ID using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>ProductDiscountUpdate</code> | Yes | Version and update actions for the product discount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->updateProductDiscountById(projectKey, "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c", {
    version: 1,
    actions: [{"action": "changeSortOrder", "sortOrder": "0.95"}]
});
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 2,
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-20T14:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "value": { "type": "relative", "permyriad": 1000 },
  "predicate": "categories.id contains any (\"electronics-id\")",
  "sortOrder": "0.95",
  "isActive": true,
  "references": []
}
```

</div>
</details>

<details>
<summary>deleteProductDiscountById</summary>

<div>

Deletes a product discount identified by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `ProductDiscount|error`

**Sample code:**

```ballerina
pricingdiscount:ProductDiscount result = check client->deleteProductDiscountById(projectKey, "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c", version = 2);
```

**Sample response:**

```json
{
  "id": "c7f6e5d4-3d4e-6f7a-0b1c-2d3e4f5a6b7c",
  "version": 2,
  "createdAt": "2024-03-01T09:00:00.000Z",
  "lastModifiedAt": "2024-03-20T14:00:00.000Z",
  "name": { "en": "10% off Electronics" },
  "sortOrder": "0.95",
  "isActive": true,
  "references": []
}
```

</div>
</details>

#### Tax Category Operations

<details>
<summary>listTaxCategories</summary>

<div>

Returns a paged list of all tax categories in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `offset` | <code>int</code> | No | Number of results to skip, for paging. Default 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | Whether to calculate and return `total` in the response. Default `true` |
| `limit` | <code>int</code> | No | Maximum number of results to return. Default 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate that filters the results. Can be repeated |
| `sort` | <code>string[]</code> | No | Sort expression, such as `createdAt desc`. Can be repeated |

**Returns:** `TaxCategoryPagedQueryResponse|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategoryPagedQueryResponse result = check client->listTaxCategories(projectKey, 'limit = 20);
```

**Sample response:**

```json
{
  "limit": 20,
  "offset": 0,
  "count": 1,
  "total": 1,
  "results": [
    {
      "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
      "version": 2,
      "createdAt": "2024-04-01T07:00:00.000Z",
      "lastModifiedAt": "2024-04-05T10:00:00.000Z",
      "name": "Standard EU VAT",
      "rates": [
        { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
        { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTaxCategory</summary>

<div>

Creates a new tax category with optional tax rates in the given commercetools Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `payload` | <code>TaxCategoryDraft</code> | Yes | Tax category draft to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->createTaxCategory(projectKey, {
    name: "Standard EU VAT",
    rates: [{"name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true}]
});
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 1,
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-01T07:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>getTaxCategoryByKey</summary>

<div>

Retrieves a single tax category by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->getTaxCategoryByKey(projectKey, "standard-eu-vat");
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 2,
  "key": "standard-eu-vat",
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-05T10:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>updateTaxCategoryByKey</summary>

<div>

Updates a tax category identified by its user-defined key using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `payload` | <code>TaxCategoryUpdate</code> | Yes | Version and update actions for the tax category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->updateTaxCategoryByKey(projectKey, "standard-eu-vat", {
    version: 2,
    actions: [
        {
            "action": "addTaxRate",
            "taxRate": {"name": "Spanish VAT", "amount": 0.21, "country": "ES", "includedInPrice": true}
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 3,
  "key": "standard-eu-vat",
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-10T12:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] },
    { "id": "rate-es", "name": "Spanish VAT", "amount": 0.21, "country": "ES", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTaxCategoryByKey</summary>

<div>

Deletes a tax category identified by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->deleteTaxCategoryByKey(projectKey, "standard-eu-vat", version = 3);
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 3,
  "key": "standard-eu-vat",
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-10T12:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] },
    { "id": "rate-es", "name": "Spanish VAT", "amount": 0.21, "country": "ES", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>getTaxCategoryById</summary>

<div>

Retrieves a single tax category by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->getTaxCategoryById(projectKey, "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d");
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 2,
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-05T10:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>updateTaxCategoryById</summary>

<div>

Updates a tax category identified by its unique system-assigned ID using versioned update actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>TaxCategoryUpdate</code> | Yes | Version and update actions for the tax category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->updateTaxCategoryById(projectKey, "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d", {
    version: 1,
    actions: [
        {
            "action": "addTaxRate",
            "taxRate": {"name": "French VAT", "amount": 0.2, "country": "FR", "includedInPrice": true}
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 2,
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-05T10:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTaxCategoryById</summary>

<div>

Deletes a tax category identified by its unique system-assigned ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | `key` of the Project |
| `id` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | Reference path to expand in the response. Can be repeated |
| `version` | <code>int</code> | Yes | Expected current version of the resource, for optimistic concurrency control |

**Returns:** `TaxCategory|error`

**Sample code:**

```ballerina
pricingdiscount:TaxCategory result = check client->deleteTaxCategoryById(projectKey, "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d", version = 2);
```

**Sample response:**

```json
{
  "id": "d8a7b6c5-4e5f-7a8b-1c2d-3e4f5a6b7c8d",
  "version": 2,
  "createdAt": "2024-04-01T07:00:00.000Z",
  "lastModifiedAt": "2024-04-05T10:00:00.000Z",
  "name": "Standard EU VAT",
  "rates": [
    { "id": "rate-de", "name": "German VAT", "amount": 0.19, "country": "DE", "includedInPrice": true, "subRates": [] },
    { "id": "rate-fr", "name": "French VAT", "amount": 0.20, "country": "FR", "includedInPrice": true, "subRates": [] }
  ]
}
```

</div>
</details>