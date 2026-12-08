---
connector: true
connector_name: "apideck.lead"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Apideck Lead connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with lead records across connected CRM systems through the Apideck Unify API |

---

## Client

The `Client` connects to the Apideck Unify platform to create, read, update, delete, and list sales leads across any CRM integration your consumers have activated.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/apideck.lead;

final lead:Client leadClient = check new ();
```

### Operations

#### Lead Management

<details>
<summary>List leads</summary>

<div>

Retrieves a paginated list of leads from the connected CRM. Supports filtering by name, email, and phone number, sorting by common fields, and cursor-based pagination for iterating through large result sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.authorization` | <code>string</code> | Yes | Secret API key sent as a bearer token, e.g. `Bearer YOUR_API_KEY` |
| `headers.xApideckConsumerId` | <code>string</code> | Yes | ID of the consumer which you want to get or push data from |
| `headers.xApideckAppId` | <code>string</code> | Yes | The ID of your Unify application |
| `headers.xApideckServiceId` | <code>string</code> | No | Provide the service id you want to call (e.g., pipedrive). Only needed when a consumer has activated multiple integrations for a Unified API |
| `cursor` | <code>string?</code> | No | Cursor to start from. You can find cursors for next/previous pages in the `meta.cursors` property of the response |
| `filter` | <code>LeadsFilter</code> | No | Apply filters (name, firstName, lastName, email, phoneNumber) |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 |
| `sort` | <code>LeadsSort</code> | No | Apply sorting by field (created_at, updated_at, name, first_name, last_name, email) and direction (asc&#124;desc) |
| `fields` | <code>string?</code> | No | Comma-separated list of fields to include in the API response. Supports dot notation for nested properties |
| `raw` | <code>boolean</code> | No | Include raw response from the integration. Default `false` |

**Returns:** `GetLeadsResponse|error`

**Sample code:**

```ballerina
lead:ListLeadsHeaders headers = {
    authorization: "Bearer YOUR_API_KEY",
    xApideckAppId: "your-app-id",
    xApideckConsumerId: "your-consumer-id"
};
lead:GetLeadsResponse result = check leadClient->listLeads(headers);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "pipedrive",
  "resource": "leads",
  "operation": "all",
  "data": [
    {
      "id": "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456",
      "name": "Elon Musk",
      "first_name": "Elon",
      "last_name": "Musk",
      "company_name": "SpaceX",
      "status": "New",
      "emails": [
        {
          "id": "123",
          "email": "elon@spacex.com",
          "type": "work"
        }
      ]
    }
  ],
  "meta": {
    "items_on_page": 1,
    "total_count": 10,
    "cursors": {
      "current": "em9oby1jcm0K",
      "next": "em9oby1jcm0x"
    }
  },
  "links": {
    "current": "https://unify.apideck.com/lead/leads?cursor=em9oby1jcm0K",
    "next": "https://unify.apideck.com/lead/leads?cursor=em9oby1jcm0x"
  }
}
```

</div>
</details>

<details>
<summary>Create lead</summary>

<div>

Creates a new lead in the connected CRM with full contact and company details. Returns the unique ID of the newly created lead record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers.authorization` | <code>string</code> | Yes | Secret API key sent as a bearer token, e.g. `Bearer YOUR_API_KEY` |
| `headers.xApideckConsumerId` | <code>string</code> | Yes | ID of the consumer which you want to get or push data from |
| `headers.xApideckAppId` | <code>string</code> | Yes | The ID of your Unify application |
| `headers.xApideckServiceId` | <code>string</code> | No | Provide the service id you want to call (e.g., pipedrive). Only needed when a consumer has activated multiple integrations for a Unified API |
| `payload` | <code>Lead</code> | Yes | Details of the lead to create, including name, company, email addresses, phone numbers, and status |
| `raw` | <code>boolean</code> | No | Include raw response from the integration. Default `false` |

**Returns:** `CreateLeadResponse|error`

**Sample code:**

```ballerina
lead:CreateLeadHeaders headers = {
    authorization: "Bearer YOUR_API_KEY",
    xApideckAppId: "your-app-id",
    xApideckConsumerId: "your-consumer-id"
};
lead:CreateLeadResponse result = check leadClient->createLead(
    headers,
    {name: "Elon Musk", companyName: "SpaceX", status: "New", emails: [{email: "elon@spacex.com", 'type: "work"}]}
);
```

**Sample response:**

```json
{
  "status_code": 201,
  "status": "Created",
  "service": "pipedrive",
  "resource": "leads",
  "operation": "add",
  "data": {
    "id": "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456"
  }
}
```

</div>
</details>

<details>
<summary>Get lead</summary>

<div>

Retrieves a single lead by its unique ID, returning the full lead record including contact details, addresses, and custom fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers.authorization` | <code>string</code> | Yes | Secret API key sent as a bearer token, e.g. `Bearer YOUR_API_KEY` |
| `headers.xApideckConsumerId` | <code>string</code> | Yes | ID of the consumer which you want to get or push data from |
| `headers.xApideckAppId` | <code>string</code> | Yes | The ID of your Unify application |
| `headers.xApideckServiceId` | <code>string</code> | No | Provide the service id you want to call (e.g., pipedrive). Only needed when a consumer has activated multiple integrations for a Unified API |
| `fields` | <code>string?</code> | No | Comma-separated list of fields to include in the API response. Supports dot notation for nested properties |
| `raw` | <code>boolean</code> | No | Include raw response from the integration. Default `false` |

**Returns:** `GetLeadResponse|error`

**Sample code:**

```ballerina
lead:GetLeadHeaders headers = {
    authorization: "Bearer YOUR_API_KEY",
    xApideckAppId: "your-app-id",
    xApideckConsumerId: "your-consumer-id"
};
lead:GetLeadResponse result = check leadClient->getLead("00e49e30-9b7f-4a89-b35e-c5e1c5ab5456", headers);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "pipedrive",
  "resource": "leads",
  "operation": "one",
  "data": {
    "id": "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456",
    "name": "Elon Musk",
    "first_name": "Elon",
    "last_name": "Musk",
    "company_name": "SpaceX",
    "status": "New",
    "lead_source": "Website",
    "monetary_amount": 15000.00,
    "currency": "USD",
    "emails": [
      {
        "id": "123",
        "email": "elon@spacex.com",
        "type": "work"
      }
    ],
    "phone_numbers": [
      {
        "number": "+14155552671",
        "type": "primary"
      }
    ],
    "created_at": "2026-01-01T12:00:00.000Z",
    "updated_at": "2026-06-01T09:30:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>Update lead</summary>

<div>

Updates fields on an existing lead record identified by its ID. Only the fields supplied in the payload are modified; unspecified fields retain their current values. Returns the ID of the updated lead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers.authorization` | <code>string</code> | Yes | Secret API key sent as a bearer token, e.g. `Bearer YOUR_API_KEY` |
| `headers.xApideckConsumerId` | <code>string</code> | Yes | ID of the consumer which you want to get or push data from |
| `headers.xApideckAppId` | <code>string</code> | Yes | The ID of your Unify application |
| `headers.xApideckServiceId` | <code>string</code> | No | Provide the service id you want to call (e.g., pipedrive). Only needed when a consumer has activated multiple integrations for a Unified API |
| `payload` | <code>Lead</code> | Yes | Lead fields to update |
| `raw` | <code>boolean</code> | No | Include raw response from the integration. Default `false` |

**Returns:** `UpdateLeadResponse|error`

**Sample code:**

```ballerina
lead:UpdateLeadHeaders headers = {
    authorization: "Bearer YOUR_API_KEY",
    xApideckAppId: "your-app-id",
    xApideckConsumerId: "your-consumer-id"
};
lead:UpdateLeadResponse result = check leadClient->updateLead(
    "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456",
    headers,
    {name: "Elon Musk", status: "Contacted"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "pipedrive",
  "resource": "leads",
  "operation": "update",
  "data": {
    "id": "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456"
  }
}
```

</div>
</details>

<details>
<summary>Delete lead</summary>

<div>

Permanently deletes a lead record by its ID from the connected CRM. Returns the ID of the deleted lead to confirm the operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers.authorization` | <code>string</code> | Yes | Secret API key sent as a bearer token, e.g. `Bearer YOUR_API_KEY` |
| `headers.xApideckConsumerId` | <code>string</code> | Yes | ID of the consumer which you want to get or push data from |
| `headers.xApideckAppId` | <code>string</code> | Yes | The ID of your Unify application |
| `headers.xApideckServiceId` | <code>string</code> | No | Provide the service id you want to call (e.g., pipedrive). Only needed when a consumer has activated multiple integrations for a Unified API |
| `raw` | <code>boolean</code> | No | Include raw response from the integration. Default `false` |

**Returns:** `DeleteLeadResponse|error`

**Sample code:**

```ballerina
lead:DeleteLeadHeaders headers = {
    authorization: "Bearer YOUR_API_KEY",
    xApideckAppId: "your-app-id",
    xApideckConsumerId: "your-consumer-id"
};
lead:DeleteLeadResponse result = check leadClient->deleteLead("00e49e30-9b7f-4a89-b35e-c5e1c5ab5456", headers);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "pipedrive",
  "resource": "leads",
  "operation": "delete",
  "data": {
    "id": "00e49e30-9b7f-4a89-b35e-c5e1c5ab5456"
  }
}
```

</div>
</details>