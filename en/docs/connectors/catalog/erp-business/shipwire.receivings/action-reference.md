---
connector: true
connector_name: "shipwire.receivings"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Shipwire Receivings connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage receiving orders (advance ship notices) in Shipwire, covering the full lifecycle from creation through completion, cancellation, and inspection of associated items, holds, shipments, trackings, labels, and instruction recipients |

---

## Client

The `Client` enables Ballerina applications to manage the full lifecycle of Shipwire receiving orders (advance ship notices), including creating, updating, cancelling, and completing receivings, as well as inspecting their items, holds, shipments, trackings, labels, extended attributes, and instruction recipients.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:CredentialsConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional, and absent fields are handled as nilable types |

### Initializing the client

```ballerina
import ballerinax/shipwire.receivings;

receivings:ConnectionConfig config = {
    auth: {
        username: "<username>",
        password: "<password>"
    }
};
receivings:Client client = check new (config);
```

### Operations

#### Receiving Lifecycle

<details>
<summary>listReceivings</summary>

<div>

Retrieves a paginated list of advance ship notices, with optional filters by status, warehouse, order number, external ID, and other attributes. Expanded sub-resources such as items, holds, and shipments can be inlined in the response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>("holds"&#124;"instructionsRecipients"&#124;"items"&#124;"shipments"&#124;"labels"&#124;"trackings"&#124;"all")[]</code> | No | Comma-separated list of sub-resources to expand inline in the response |
| `updatedAfter` | <code>string</code> | No | Only show resources updated after this date (ISO 8601 format, e.g. `"2024-05-30T13:08:29-07:00"`) |
| `commerceName` | <code>string</code> | No | Filter by commerceName (comma-separated list) |
| `orderNo` | <code>string</code> | No | Filter by orderNo (comma-separated list) |
| `orderId` | <code>string</code> | No | Filter by orderId (comma-separated list) |
| `warehouseId` | <code>string</code> | No | Filter by warehouseId (comma-separated list) |
| `vendorExternalId` | <code>string</code> | No | Filter by vendorExternalId |
| `externalId` | <code>string</code> | No | Filter by externalId (comma-separated list) |
| `vendorId` | <code>string</code> | No | Filter by vendorId |
| `warehouseExternalId` | <code>string</code> | No | Filter by warehouseExternalId (comma-separated list) |
| `transactionId` | <code>string</code> | No | Filter by transactionId (comma-separated list) |
| `status` | <code>"processed"&#124;"canceled"&#124;"completed"&#124;"delivered"&#124;"returned"&#124;"submitted"&#124;"held"&#124;"tracked"</code> | No | Filter by status (comma-separated list) |

**Returns:** `ListReceivingsResponse|error`

**Sample code:**

```ballerina
receivings:ListReceivingsResponse result = check client->listReceivings(status = "submitted", expand = ["items"]);
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings"
}
```

</div>
</details>

<details>
<summary>createReceiving</summary>

<div>

Creates a new advance ship notice in Shipwire. The request body specifies the arrangement type, ship-from address, warehouse routing options, expected shipment details, and line items. Optional fields include trackings, extended attributes, labels, and instruction recipients.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateReceivingRequest</code> | Yes | Receiving order details to create, including items, shipping, and routing |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>("holds"&#124;"instructionsRecipients"&#124;"items"&#124;"shipments"&#124;"labels"&#124;"trackings"&#124;"all")[]</code> | No | Sub-resources to expand inline in the response |

**Returns:** `CreateReceivingResponse|error`

**Sample code:**

```ballerina
receivings:CreateReceivingRequest payload = {
    arrangement: {'type: "none"},
    shipFrom: {
        name: "Acme Corp",
        address1: "123 Warehouse Ln",
        city: "Los Angeles",
        state: "CA",
        postalCode: "90001",
        country: "US"
    },
    options: {warehouseId: 1001},
    shipments: {shipmentId: 55, 'type: "box", length: 24.0, width: 18.0, height: 12.0, weight: 15.5},
    items: [{sku: "WIDGET-001", quantity: 50}]
};
receivings:CreateReceivingResponse result = check client->createReceiving(payload);
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789"
}
```

</div>
</details>

<details>
<summary>getReceiving</summary>

<div>

Retrieves a single advance ship notice by its Shipwire ID. Sub-resources such as holds, items, shipments, labels, trackings, and instruction recipients can be expanded inline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>("holds"&#124;"instructionsRecipients"&#124;"items"&#124;"shipments"&#124;"labels"&#124;"trackings"&#124;"all")[]</code> | No | Sub-resources to expand inline in the response |

**Returns:** `ReceivingResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingResponse result = check client->getReceiving("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789",
  "resource": {}
}
```

</div>
</details>

<details>
<summary>updateReceiving</summary>

<div>

Updates an existing advance ship notice identified by its Shipwire ID. Accepts the same request body structure as `createReceiving` and replaces the specified fields on the receiving order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `payload` | <code>CreateReceivingRequest</code> | Yes | Receiving order fields to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>("holds"&#124;"instructionsRecipients"&#124;"items"&#124;"shipments"&#124;"labels"&#124;"trackings"&#124;"all")[]</code> | No | Sub-resources to expand inline in the response |

**Returns:** `ReceivingResponse|error`

**Sample code:**

```ballerina
receivings:CreateReceivingRequest payload = {
    arrangement: {'type: "none"},
    shipFrom: {name: "Acme Corp", address1: "123 Warehouse Ln", city: "Los Angeles", state: "CA", postalCode: "90001", country: "US"},
    options: {warehouseId: 1001},
    shipments: {'type: "box", weight: 20.0},
    items: [{sku: "WIDGET-001", quantity: 60}]
};
receivings:ReceivingResponse result = check client->updateReceiving("789", payload);
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789",
  "resource": {}
}
```

</div>
</details>

<details>
<summary>cancelReceiving</summary>

<div>

Cancels a receiving order identified by its Shipwire ID. Once cancelled, the advance ship notice will no longer be processed at the warehouse.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CancelReceivingResponse|error`

**Sample code:**

```ballerina
receivings:CancelReceivingResponse result = check client->cancelReceiving("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Order cancelled successfully",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/cancel"
}
```

</div>
</details>

<details>
<summary>markReceivingComplete</summary>

<div>

Marks a receiving order as complete, signalling to Shipwire that all inventory for the advance ship notice has been received and processed at the warehouse.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MarkReceivingCompleteResponse|error`

**Sample code:**

```ballerina
receivings:MarkReceivingCompleteResponse result = check client->markReceivingComplete("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Receiving marked complete",
  "resourceLocation": "https://api.shipwire.com/api/v3.1/receivings/789/markComplete"
}
```

</div>
</details>

#### Receiving Details

<details>
<summary>listReceivingItems</summary>

<div>

Retrieves the line items associated with a receiving order, including SKU, product ID, quantities expected, received, in review, good, and damaged.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingItemsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingItemsResponse result = check client->listReceivingItems("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/items",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "id": 1,
          "sku": "WIDGET-001",
          "productId": 42,
          "quantity": 50,
          "expected": 50,
          "good": 48,
          "damaged": 2,
          "pending": 0,
          "inReview": 0
        },
        "resourceLocation": "https://api.shipwire.com/api/v3/items/1"
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>listReceivingHolds</summary>

<div>

Retrieves holds placed on a receiving order, including hold type, description, applied date, and cleared date. Optionally includes previously cleared holds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `includeCleared` | <code>0&#124;1</code> | No | When set to `1`, response includes holds that have been cleared |

**Returns:** `ReceivingHoldsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingHoldsResponse result = check client->listReceivingHolds("789", includeCleared = 1);
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/holds",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "id": 101,
          "orderId": 789,
          "type": "customer",
          "description": "Missing documentation",
          "appliedDate": "2024-01-15T10:00:00Z",
          "clearedDate": null,
          "externalOrderId": "EXT-2024-001"
        },
        "resourceLocation": "https://api.shipwire.com/api/v3/holds/101"
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>listReceivingShipments</summary>

<div>

Retrieves shipment (container) details associated with a receiving order, including container type, dimensions, and weight.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingShipmentsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingShipmentsResponse result = check client->listReceivingShipments("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/shipments",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "shipmentId": 55,
          "type": "box",
          "length": 24.0,
          "width": 18.0,
          "height": 12.0,
          "weight": 15.5
        },
        "resourceLocation": "https://api.shipwire.com/api/v3/shipments/55"
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>listReceivingTrackings</summary>

<div>

Retrieves tracking records associated with a receiving order, including carrier, tracking number, summary, and key scan dates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingTrackingsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingTrackingsResponse result = check client->listReceivingTrackings("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/trackings",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "id": 10,
          "orderId": 789,
          "tracking": "1Z999AA10123456784",
          "carrier": "UPS",
          "summary": "In transit",
          "url": "https://www.ups.com/track?tracknum=1Z999AA10123456784",
          "firstScanDate": "2024-01-10T08:00:00Z"
        },
        "resourceLocation": "https://api.shipwire.com/api/v3/trackings/10"
      }
    ]
  }
}
```

</div>
</details>

#### Labels

<details>
<summary>listReceivingLabels</summary>

<div>

Retrieves shipping label records associated with a receiving order, including label ID, order ID, and external order ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingLabelsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingLabelsResponse result = check client->listReceivingLabels("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/labels",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "labelId": 20,
          "orderId": 789,
          "orderExternalId": "EXT-2024-001"
        },
        "resourceLocation": "https://api.shipwire.com/api/v3/labels/20"
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>cancelReceivingLabels</summary>

<div>

Cancels the shipping labels associated with a receiving order. This does not cancel the receiving order itself.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CancelReceivingLabelsResponse|error`

**Sample code:**

```ballerina
receivings:CancelReceivingLabelsResponse result = check client->cancelReceivingLabels("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Labels cancelled successfully",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/labels/cancel"
}
```

</div>
</details>

#### Extended Information

<details>
<summary>listReceivingExtendedAttributes</summary>

<div>

Retrieves the extended attributes attached to a receiving order. Extended attributes are arbitrary name/value pairs used to store additional information requested by the customer (e.g. return instructions).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The receiving's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingExtendedAttributesResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingExtendedAttributesResponse result = check client->listReceivingExtendedAttributes("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/extendedAttributes",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "name": "returnInstructions",
          "type": "string",
          "value": "mail in"
        },
        "resourceLocation": null
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>listReceivingInstructionsRecipients</summary>

<div>

Retrieves the instruction recipients associated with a receiving order, including the recipient's name, email, and any handling notes provided for the warehouse.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The advance ship notice's ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReceivingInstructionsRecipientsResponse|error`

**Sample code:**

```ballerina
receivings:ReceivingInstructionsRecipientsResponse result = check client->listReceivingInstructionsRecipients("789");
```

**Sample response:**

```json
{
  "status": 200,
  "message": "Success",
  "resourceLocation": "https://api.shipwire.com/api/v3/receivings/789/instructionsRecipients",
  "resource": {
    "total": 1,
    "offset": 0,
    "items": [
      {
        "resource": {
          "name": "John Doe",
          "email": "john.doe@example.com",
          "note": "Handle with care"
        },
        "resourceLocation": null
      }
    ]
  }
}
```

</div>
</details>
