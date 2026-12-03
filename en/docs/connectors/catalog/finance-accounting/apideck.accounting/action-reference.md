---
connector: true
connector_name: "apideck.accounting"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Apideck Accounting connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Unified client for reading and writing accounting data: invoices, bills, payments, customers, suppliers, journal entries, tax rates, and financial reports: across platforms like QuickBooks, Xero, NetSuite, and Sage. |

---

## Client

A unified client for reading and writing accounting data: invoices, bills, payments, customers, suppliers, journal entries, tax rates, financial reports, and more: across accounting platforms like QuickBooks, Xero, NetSuite, and Sage through Apideck's unified API.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token authentication (API key) |
| `httpVersion` | <code>http:HttpVersion</code> | <code>HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the circuit breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional |

### Initializing the client

```ballerina
import ballerinax/apideck.accounting;

configurable string apiKey = ?;

accounting:Client apideck = check new ({auth: {token: apiKey}});
```

### Operations

#### Invoices

<details>
<summary>listInvoices</summary>

<div>

Retrieves a paginated list of invoices across connected accounting platforms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListInvoicesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>InvoicesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>InvoicesSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetInvoicesResponse|error`

**Sample code:**

```ballerina
GetInvoicesResponse result = check apideck->listInvoices(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "type": "accounts_receivable",
      "number": "INV-1001",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "invoice_date": "2024-01-15",
      "due_date": "2024-02-15",
      "status": "submitted",
      "currency": "USD",
      "total": 1500.00,
      "balance": 1500.00
    }
  ],
  "meta": {
    "items_on_page": 1,
    "cursors": {"previous": null, "current": "em9oby1jcm0K", "next": null}
  }
}
```

</div>
</details>

<details>
<summary>createInvoice</summary>

<div>

Creates a new invoice in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateInvoiceHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Invoice</code> | Yes | Details of the invoice to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateInvoiceResponse|error`

**Sample code:**

```ballerina
CreateInvoiceResponse result = check apideck->createInvoice(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        customer: {id: "cust-123"},
        invoiceDate: "2024-01-15",
        dueDate: "2024-02-15",
        lineItems: [{description: "Consulting services", quantity: 1, unitPrice: 1500.00}]
    }
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "add",
  "data": {"id": "12345"}
}
```

</div>
</details>

<details>
<summary>getInvoice</summary>

<div>

Retrieves a single invoice by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetInvoiceHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetInvoiceResponse|error`

**Sample code:**

```ballerina
GetInvoiceResponse result = check apideck->getInvoice("12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "one",
  "data": {
    "id": "12345",
    "number": "INV-1001",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "invoice_date": "2024-01-15",
    "due_date": "2024-02-15",
    "status": "submitted",
    "currency": "USD",
    "sub_total": 1500.00,
    "total_tax": 0.00,
    "total": 1500.00,
    "balance": 1500.00,
    "line_items": [
      {"description": "Consulting services", "quantity": 1, "unit_price": 1500.00, "total_amount": 1500.00}
    ]
  }
}
```

</div>
</details>

<details>
<summary>deleteInvoice</summary>

<div>

Deletes an invoice by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteInvoiceHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteInvoiceResponse|error`

**Sample code:**

```ballerina
DeleteInvoiceResponse result = check apideck->deleteInvoice("12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "delete",
  "data": {"id": "12345"}
}
```

</div>
</details>

<details>
<summary>updateInvoice</summary>

<div>

Updates an existing invoice by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateInvoiceHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Invoice</code> | Yes | Fields of the invoice to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateInvoiceResponse|error`

**Sample code:**

```ballerina
UpdateInvoiceResponse result = check apideck->updateInvoice("12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "authorised"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "update",
  "data": {"id": "12345"}
}
```

</div>
</details>

<details>
<summary>createInvoicesBatch</summary>

<div>

Creates multiple invoices in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateInvoicesBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchInvoicesRequest</code> | Yes | Collection of Invoices to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchInvoicesResponse|error`

**Sample code:**

```ballerina
BatchInvoicesResponse result = check apideck->createInvoicesBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {invoices: [{customer: {id: "cust-1"}, lineItems: [{description: "Service", unitPrice: 100d}]}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoices",
  "operation": "batchAdd",
  "data": [{"id": "inv-001"}, {"id": "inv-002"}]
}
```

</div>
</details>

#### Invoice Items

<details>
<summary>listInvoiceItems</summary>

<div>

Retrieves a paginated list of invoice items (products and services used on invoices).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListInvoiceItemsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>InvoiceItemsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>InvoiceItemsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetInvoiceItemsResponse|error`

**Sample code:**

```ballerina
GetInvoiceItemsResponse result = check apideck->listInvoiceItems(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoice-items",
  "operation": "list",
  "data": [
    {
      "id": "item-1",
      "name": "Consulting Hour",
      "type": "service",
      "description": "Per-hour consulting fee",
      "unit_price": 150.00,
      "tax_rate": {"id": "tax-1", "code": "TAX20", "rate": 20}
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "aXRlbXM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createInvoiceItem</summary>

<div>

Creates a new invoice item (product or service) in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateInvoiceItemHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>InvoiceItem</code> | Yes | Details of the invoice item to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateInvoiceItemResponse|error`

**Sample code:**

```ballerina
CreateInvoiceItemResponse result = check apideck->createInvoiceItem(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Consulting Hour", 'type: "service", unitPrice: 150.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoice-items",
  "operation": "add",
  "data": {"id": "item-1"}
}
```

</div>
</details>

<details>
<summary>getInvoiceItem</summary>

<div>

Retrieves a single invoice item by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetInvoiceItemHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `filter` | <code>InvoiceItemFilter</code> | No | Apply filters |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetInvoiceItemResponse|error`

**Sample code:**

```ballerina
GetInvoiceItemResponse result = check apideck->getInvoiceItem("item-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoice-items",
  "operation": "one",
  "data": {
    "id": "item-1",
    "name": "Consulting Hour",
    "type": "service",
    "description": "Per-hour consulting fee",
    "unit_price": 150.00,
    "active": true
  }
}
```

</div>
</details>

<details>
<summary>deleteInvoiceItem</summary>

<div>

Deletes an invoice item by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteInvoiceItemHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteTaxRateResponse|error`

**Sample code:**

```ballerina
DeleteTaxRateResponse result = check apideck->deleteInvoiceItem("item-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoice-items",
  "operation": "delete",
  "data": {"id": "item-1"}
}
```

</div>
</details>

<details>
<summary>updateInvoiceItem</summary>

<div>

Updates an existing invoice item by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateInvoiceItemHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>InvoiceItem</code> | Yes | Fields of the invoice item to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateInvoiceItemsResponse|error`

**Sample code:**

```ballerina
UpdateInvoiceItemsResponse result = check apideck->updateInvoiceItem("item-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {unitPrice: 175.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "invoice-items",
  "operation": "update",
  "data": {"id": "item-1"}
}
```

</div>
</details>

#### Bills

<details>
<summary>listBills</summary>

<div>

Retrieves a paginated list of bills (vendor invoices / accounts payable) from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBillsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>BillsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>BillsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillsResponse|error`

**Sample code:**

```ballerina
GetBillsResponse result = check apideck->listBills(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 100
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "list",
  "data": [
    {
      "id": "bill-1",
      "bill_number": "BILL-100",
      "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
      "bill_date": "2024-01-10",
      "due_date": "2024-02-10",
      "status": "submitted",
      "currency": "USD",
      "total": 850.00,
      "balance": 850.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmlsbHM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBill</summary>

<div>

Creates a new bill (vendor invoice) in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Bill</code> | Yes | Details of the bill to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBillResponse|error`

**Sample code:**

```ballerina
CreateBillResponse result = check apideck->createBill(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        supplier: {id: "sup-1"},
        billDate: "2024-01-10",
        dueDate: "2024-02-10",
        lineItems: [{description: "Office supplies", totalAmount: 850.00}]
    }
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "add",
  "data": {"id": "bill-1"}
}
```

</div>
</details>

<details>
<summary>getBill</summary>

<div>

Retrieves a single bill by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBillHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillResponse|error`

**Sample code:**

```ballerina
GetBillResponse result = check apideck->getBill("bill-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "one",
  "data": {
    "id": "bill-1",
    "bill_number": "BILL-100",
    "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
    "bill_date": "2024-01-10",
    "due_date": "2024-02-10",
    "status": "submitted",
    "currency": "USD",
    "total": 850.00,
    "balance": 850.00,
    "line_items": [{"description": "Office supplies", "total_amount": 850.00}]
  }
}
```

</div>
</details>

<details>
<summary>deleteBill</summary>

<div>

Deletes a bill by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBillHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBillResponse|error`

**Sample code:**

```ballerina
DeleteBillResponse result = check apideck->deleteBill("bill-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "delete",
  "data": {"id": "bill-1"}
}
```

</div>
</details>

<details>
<summary>updateBill</summary>

<div>

Updates an existing bill by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBillHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Bill</code> | Yes | Fields of the bill to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBillResponse|error`

**Sample code:**

```ballerina
UpdateBillResponse result = check apideck->updateBill("bill-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "authorised"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "update",
  "data": {"id": "bill-1"}
}
```

</div>
</details>

<details>
<summary>createBillsBatch</summary>

<div>

Creates multiple bills in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillsBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchBillsRequest</code> | Yes | Collection of Bills to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchBillsResponse|error`

**Sample code:**

```ballerina
BatchBillsResponse result = check apideck->createBillsBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {bills: [{supplier: {id: "sup-1"}, lineItems: [{description: "Supplies", totalAmount: 200d}]}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bills",
  "operation": "batchAdd",
  "data": [{"id": "bill-001"}, {"id": "bill-002"}]
}
```

</div>
</details>

#### Payments

<details>
<summary>listPayments</summary>

<div>

Retrieves a paginated list of payments from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListPaymentsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>PaymentsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>PaymentsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetPaymentsResponse|error`

**Sample code:**

```ballerina
GetPaymentsResponse result = check apideck->listPayments(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "list",
  "data": [
    {
      "id": "pmt-1",
      "transaction_date": "2024-01-20",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "total_amount": 1500.00,
      "currency": "USD",
      "status": "authorised",
      "type": "accounts_receivable"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "cGF5bWVudHM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createPayment</summary>

<div>

Creates a new payment record in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreatePaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>PaymentCreateInput</code> | Yes | Details of the payment to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreatePaymentResponse|error`

**Sample code:**

```ballerina
CreatePaymentResponse result = check apideck->createPayment(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        transactionDate: "2024-01-20",
        totalAmount: 1500.00,
        customer: {id: "cust-1"},
        allocations: [{id: "inv-123", 'type: "invoice", amount: 1500.00}]
    }
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "add",
  "data": {"id": "pmt-1"}
}
```

</div>
</details>

<details>
<summary>getPayment</summary>

<div>

Retrieves a single payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetPaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetPaymentResponse|error`

**Sample code:**

```ballerina
GetPaymentResponse result = check apideck->getPayment("pmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "one",
  "data": {
    "id": "pmt-1",
    "transaction_date": "2024-01-20",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "total_amount": 1500.00,
    "currency": "USD",
    "status": "authorised",
    "allocations": [{"id": "inv-123", "type": "invoice", "amount": 1500.00}]
  }
}
```

</div>
</details>

<details>
<summary>deletePayment</summary>

<div>

Deletes a payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeletePaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeletePaymentResponse|error`

**Sample code:**

```ballerina
DeletePaymentResponse result = check apideck->deletePayment("pmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "delete",
  "data": {"id": "pmt-1"}
}
```

</div>
</details>

<details>
<summary>updatePayment</summary>

<div>

Updates an existing payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdatePaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>PaymentCreateInput</code> | Yes | Fields of the payment to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdatePaymentResponse|error`

**Sample code:**

```ballerina
UpdatePaymentResponse result = check apideck->updatePayment("pmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {totalAmount: 1600.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "update",
  "data": {"id": "pmt-1"}
}
```

</div>
</details>

<details>
<summary>createPaymentsBatch</summary>

<div>

Creates multiple payments in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreatePaymentsBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchPaymentsRequest</code> | Yes | Collection of Payments to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchPaymentsResponse|error`

**Sample code:**

```ballerina
BatchPaymentsResponse result = check apideck->createPaymentsBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {payments: [{transactionDate: "2024-01-20", totalAmount: 500d, customer: {id: "cust-1"}}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payments",
  "operation": "batchAdd",
  "data": [{"id": "pmt-001"}, {"id": "pmt-002"}]
}
```

</div>
</details>

#### Refunds

<details>
<summary>listRefunds</summary>

<div>

Retrieves a paginated list of refunds from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListRefundsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>RefundsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>RefundsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetRefundsResponse|error`

**Sample code:**

```ballerina
GetRefundsResponse result = check apideck->listRefunds(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "refunds",
  "operation": "list",
  "data": [
    {
      "id": "ref-1",
      "transaction_date": "2024-01-25",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "amount": 200.00,
      "currency": "USD",
      "status": "authorised"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "cmVmdW5kcw", "next": null}}
}
```

</div>
</details>

<details>
<summary>createRefund</summary>

<div>

Creates a new refund in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateRefundHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Refund</code> | Yes | Details of the refund to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateRefundResponse|error`

**Sample code:**

```ballerina
CreateRefundResponse result = check apideck->createRefund(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {transactionDate: "2024-01-25", amount: 200.00, customer: {id: "cust-1"}}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "refunds",
  "operation": "add",
  "data": {"id": "ref-1"}
}
```

</div>
</details>

<details>
<summary>getRefund</summary>

<div>

Retrieves a single refund by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetRefundHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetRefundResponse|error`

**Sample code:**

```ballerina
GetRefundResponse result = check apideck->getRefund("ref-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "refunds",
  "operation": "one",
  "data": {
    "id": "ref-1",
    "transaction_date": "2024-01-25",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "amount": 200.00,
    "currency": "USD",
    "status": "authorised"
  }
}
```

</div>
</details>

<details>
<summary>deleteRefund</summary>

<div>

Deletes a refund by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteRefundHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteRefundResponse|error`

**Sample code:**

```ballerina
DeleteRefundResponse result = check apideck->deleteRefund("ref-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "refunds",
  "operation": "delete",
  "data": {"id": "ref-1"}
}
```

</div>
</details>

<details>
<summary>updateRefund</summary>

<div>

Updates an existing refund by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateRefundHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Refund</code> | Yes | Fields of the refund to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateRefundResponse|error`

**Sample code:**

```ballerina
UpdateRefundResponse result = check apideck->updateRefund("ref-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {amount: 250.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "refunds",
  "operation": "update",
  "data": {"id": "ref-1"}
}
```

</div>
</details>

#### Bill Payments

<details>
<summary>listBillPayments</summary>

<div>

Retrieves a paginated list of bill payments (accounts payable payments) from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBillPaymentsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>PaymentsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>PaymentsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillPaymentsResponse|error`

**Sample code:**

```ballerina
GetBillPaymentsResponse result = check apideck->listBillPayments(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "list",
  "data": [
    {
      "id": "bpmt-1",
      "transaction_date": "2024-01-22",
      "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
      "total_amount": 850.00,
      "currency": "USD",
      "status": "authorised"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmlsbC1wYXltZW50cw", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBillPayment</summary>

<div>

Creates a new bill payment in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillPaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BillPaymentCreateInput</code> | Yes | Details of the bill payment to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBillPaymentResponse|error`

**Sample code:**

```ballerina
CreateBillPaymentResponse result = check apideck->createBillPayment(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        transactionDate: "2024-01-22",
        totalAmount: 850.00,
        supplier: {id: "sup-1"},
        allocations: [{id: "bill-1", 'type: "bill", amount: 850.00}]
    }
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "add",
  "data": {"id": "bpmt-1"}
}
```

</div>
</details>

<details>
<summary>getBillPayment</summary>

<div>

Retrieves a single bill payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBillPaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillPaymentResponse|error`

**Sample code:**

```ballerina
GetBillPaymentResponse result = check apideck->getBillPayment("bpmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "one",
  "data": {
    "id": "bpmt-1",
    "transaction_date": "2024-01-22",
    "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
    "total_amount": 850.00,
    "currency": "USD",
    "allocations": [{"id": "bill-1", "type": "bill", "amount": 850.00}]
  }
}
```

</div>
</details>

<details>
<summary>deleteBillPayment</summary>

<div>

Deletes a bill payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBillPaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBillPaymentResponse|error`

**Sample code:**

```ballerina
DeleteBillPaymentResponse result = check apideck->deleteBillPayment("bpmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "delete",
  "data": {"id": "bpmt-1"}
}
```

</div>
</details>

<details>
<summary>updateBillPayment</summary>

<div>

Updates an existing bill payment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBillPaymentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BillPaymentCreateInput</code> | Yes | Fields of the bill payment to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBillPaymentResponse|error`

**Sample code:**

```ballerina
UpdateBillPaymentResponse result = check apideck->updateBillPayment("bpmt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {totalAmount: 900.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "update",
  "data": {"id": "bpmt-1"}
}
```

</div>
</details>

<details>
<summary>createBillPaymentsBatch</summary>

<div>

Creates multiple bill payments in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillPaymentsBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchBillPaymentsRequest</code> | Yes | Collection of Bill Payments to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchBillPaymentsResponse|error`

**Sample code:**

```ballerina
BatchBillPaymentsResponse result = check apideck->createBillPaymentsBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {billPayments: [{transactionDate: "2024-01-22", totalAmount: 850d, supplier: {id: "sup-1"}}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-payments",
  "operation": "batchAdd",
  "data": [{"id": "bpmt-001"}, {"id": "bpmt-002"}]
}
```

</div>
</details>

#### Credit Notes

<details>
<summary>listCreditNotes</summary>

<div>

Retrieves a paginated list of credit notes from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListCreditNotesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>CreditNotesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>CreditNotesSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCreditNotesResponse|error`

**Sample code:**

```ballerina
GetCreditNotesResponse result = check apideck->listCreditNotes(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "list",
  "data": [
    {
      "id": "cn-1",
      "number": "CN-001",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "credit_note_date": "2024-01-18",
      "status": "authorised",
      "currency": "USD",
      "total_amount": 300.00,
      "remaining_credit": 300.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "Y3JlZGl0LW5vdGVz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createCreditNote</summary>

<div>

Creates a new credit note in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>CreditNoteCreateInput</code> | Yes | Details of the credit note to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateCreditNoteResponse|error`

**Sample code:**

```ballerina
CreateCreditNoteResponse result = check apideck->createCreditNote(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {customer: {id: "cust-1"}, creditNoteDate: "2024-01-18", totalAmount: 300.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "add",
  "data": {"id": "cn-1"}
}
```

</div>
</details>

<details>
<summary>getCreditNote</summary>

<div>

Retrieves a single credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCreditNoteResponse|error`

**Sample code:**

```ballerina
GetCreditNoteResponse result = check apideck->getCreditNote("cn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "one",
  "data": {
    "id": "cn-1",
    "number": "CN-001",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "credit_note_date": "2024-01-18",
    "status": "authorised",
    "currency": "USD",
    "total_amount": 300.00,
    "remaining_credit": 300.00
  }
}
```

</div>
</details>

<details>
<summary>deleteCreditNote</summary>

<div>

Deletes a credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteCreditNoteResponse|error`

**Sample code:**

```ballerina
DeleteCreditNoteResponse result = check apideck->deleteCreditNote("cn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "delete",
  "data": {"id": "cn-1"}
}
```

</div>
</details>

<details>
<summary>updateCreditNote</summary>

<div>

Updates an existing credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>CreditNoteCreateInput</code> | Yes | Fields of the credit note to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateCreditNoteResponse|error`

**Sample code:**

```ballerina
UpdateCreditNoteResponse result = check apideck->updateCreditNote("cn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "voided"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "update",
  "data": {"id": "cn-1"}
}
```

</div>
</details>

<details>
<summary>createCreditNotesBatch</summary>

<div>

Creates multiple credit notes in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateCreditNotesBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchCreditNotesRequest</code> | Yes | Collection of Credit Notes to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchCreditNotesResponse|error`

**Sample code:**

```ballerina
BatchCreditNotesResponse result = check apideck->createCreditNotesBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {creditNotes: [{customer: {id: "cust-1"}, totalAmount: 150d}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "credit-notes",
  "operation": "batchAdd",
  "data": [{"id": "cn-001"}, {"id": "cn-002"}]
}
```

</div>
</details>

#### Bill Credit Notes

<details>
<summary>listBillCreditNotes</summary>

<div>

Retrieves a paginated list of bill credit notes (vendor credit notes) from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBillCreditNotesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>BillCreditNotesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>BillCreditNotesSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillCreditNotesResponse|error`

**Sample code:**

```ballerina
GetBillCreditNotesResponse result = check apideck->listBillCreditNotes(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "list",
  "data": [
    {
      "id": "bcn-1",
      "number": "BCN-001",
      "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
      "credit_note_date": "2024-01-19",
      "status": "authorised",
      "currency": "USD",
      "total_amount": 150.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmlsbC1jcmVkaXQ", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBillCreditNote</summary>

<div>

Creates a new bill credit note in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BillCreditNote</code> | Yes | Details of the bill credit note to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBillCreditNoteResponse|error`

**Sample code:**

```ballerina
CreateBillCreditNoteResponse result = check apideck->createBillCreditNote(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {supplier: {id: "sup-1"}, creditNoteDate: "2024-01-19", totalAmount: 150.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "add",
  "data": {"id": "bcn-1"}
}
```

</div>
</details>

<details>
<summary>getBillCreditNote</summary>

<div>

Retrieves a single bill credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBillCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBillCreditNoteResponse|error`

**Sample code:**

```ballerina
GetBillCreditNoteResponse result = check apideck->getBillCreditNote("bcn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "one",
  "data": {
    "id": "bcn-1",
    "number": "BCN-001",
    "supplier": {"id": "sup-1", "display_name": "Office Supplies Co"},
    "credit_note_date": "2024-01-19",
    "status": "authorised",
    "currency": "USD",
    "total_amount": 150.00,
    "remaining_credit": 150.00
  }
}
```

</div>
</details>

<details>
<summary>deleteBillCreditNote</summary>

<div>

Deletes a bill credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBillCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBillCreditNoteResponse|error`

**Sample code:**

```ballerina
DeleteBillCreditNoteResponse result = check apideck->deleteBillCreditNote("bcn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "delete",
  "data": {"id": "bcn-1"}
}
```

</div>
</details>

<details>
<summary>updateBillCreditNote</summary>

<div>

Updates an existing bill credit note by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBillCreditNoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BillCreditNote</code> | Yes | Fields of the bill credit note to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBillCreditNoteResponse|error`

**Sample code:**

```ballerina
UpdateBillCreditNoteResponse result = check apideck->updateBillCreditNote("bcn-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "voided"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "update",
  "data": {"id": "bcn-1"}
}
```

</div>
</details>

<details>
<summary>createBillCreditNotesBatch</summary>

<div>

Creates multiple bill credit notes in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBillCreditNotesBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchBillCreditNotesRequest</code> | Yes | Collection of Bill Credit Notes to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchBillCreditNotesResponse|error`

**Sample code:**

```ballerina
BatchBillCreditNotesResponse result = check apideck->createBillCreditNotesBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {billCreditNotes: [{supplier: {id: "sup-1"}, totalAmount: 100d}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bill-credit-notes",
  "operation": "batchAdd",
  "data": [{"id": "bcn-001"}, {"id": "bcn-002"}]
}
```

</div>
</details>

#### Sales Receipts

<details>
<summary>listSalesReceipts</summary>

<div>

Retrieves a paginated list of sales receipts from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListSalesReceiptsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>SalesReceiptsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>SalesReceiptsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSalesReceiptsResponse|error`

**Sample code:**

```ballerina
GetSalesReceiptsResponse result = check apideck->listSalesReceipts(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "sales-receipts",
  "operation": "list",
  "data": [
    {
      "id": "sr-1",
      "receipt_number": "SR-001",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "transaction_date": "2024-01-12",
      "status": "authorised",
      "currency": "USD",
      "total": 500.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "c2FsZXMtcmVjZWlwdHM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createSalesReceipt</summary>

<div>

Creates a new sales receipt in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateSalesReceiptHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>SalesReceipt</code> | Yes | Details of the sales receipt to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateSalesReceiptResponse|error`

**Sample code:**

```ballerina
CreateSalesReceiptResponse result = check apideck->createSalesReceipt(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {customer: {id: "cust-1"}, transactionDate: "2024-01-12", lineItems: [{description: "Service", totalAmount: 500.00}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "sales-receipts",
  "operation": "add",
  "data": {"id": "sr-1"}
}
```

</div>
</details>

<details>
<summary>getSalesReceipt</summary>

<div>

Retrieves a single sales receipt by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetSalesReceiptHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSalesReceiptResponse|error`

**Sample code:**

```ballerina
GetSalesReceiptResponse result = check apideck->getSalesReceipt("sr-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "sales-receipts",
  "operation": "one",
  "data": {
    "id": "sr-1",
    "receipt_number": "SR-001",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "transaction_date": "2024-01-12",
    "status": "authorised",
    "currency": "USD",
    "total": 500.00,
    "line_items": [{"description": "Service", "total_amount": 500.00}]
  }
}
```

</div>
</details>

<details>
<summary>deleteSalesReceipt</summary>

<div>

Deletes a sales receipt by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteSalesReceiptHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteSalesReceiptResponse|error`

**Sample code:**

```ballerina
DeleteSalesReceiptResponse result = check apideck->deleteSalesReceipt("sr-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "sales-receipts",
  "operation": "delete",
  "data": {"id": "sr-1"}
}
```

</div>
</details>

<details>
<summary>updateSalesReceipt</summary>

<div>

Updates an existing sales receipt by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateSalesReceiptHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>SalesReceipt</code> | Yes | Fields of the sales receipt to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateSalesReceiptResponse|error`

**Sample code:**

```ballerina
UpdateSalesReceiptResponse result = check apideck->updateSalesReceipt("sr-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {memo: "Updated memo"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "sales-receipts",
  "operation": "update",
  "data": {"id": "sr-1"}
}
```

</div>
</details>

#### Quotes

<details>
<summary>listQuotes</summary>

<div>

Retrieves a paginated list of quotes from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListQuotesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>QuotesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `GetQuotesResponse|error`

**Sample code:**

```ballerina
GetQuotesResponse result = check apideck->listQuotes(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "quotes",
  "operation": "list",
  "data": [
    {
      "id": "quote-1",
      "number": "QT-001",
      "customer": {"id": "cust-1", "display_name": "Acme Corp"},
      "date": "2024-01-10",
      "expiry_date": "2024-02-10",
      "status": "open",
      "currency": "USD",
      "total": 2500.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "cXVvdGVz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createQuote</summary>

<div>

Creates a new quote in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateQuoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Quote</code> | Yes | Details of the quote to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateQuoteResponse|error`

**Sample code:**

```ballerina
CreateQuoteResponse result = check apideck->createQuote(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {customer: {id: "cust-1"}, date: "2024-01-10", expiryDate: "2024-02-10", lineItems: [{description: "Project", totalAmount: 2500.00}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "quotes",
  "operation": "add",
  "data": {"id": "quote-1"}
}
```

</div>
</details>

<details>
<summary>getQuote</summary>

<div>

Retrieves a single quote by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetQuoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `GetQuoteResponse|error`

**Sample code:**

```ballerina
GetQuoteResponse result = check apideck->getQuote("quote-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "quotes",
  "operation": "one",
  "data": {
    "id": "quote-1",
    "number": "QT-001",
    "customer": {"id": "cust-1", "display_name": "Acme Corp"},
    "date": "2024-01-10",
    "expiry_date": "2024-02-10",
    "status": "open",
    "currency": "USD",
    "total": 2500.00
  }
}
```

</div>
</details>

<details>
<summary>deleteQuote</summary>

<div>

Deletes a quote by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteQuoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteQuoteResponse|error`

**Sample code:**

```ballerina
DeleteQuoteResponse result = check apideck->deleteQuote("quote-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "quotes",
  "operation": "delete",
  "data": {"id": "quote-1"}
}
```

</div>
</details>

<details>
<summary>updateQuote</summary>

<div>

Updates an existing quote by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateQuoteHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Quote</code> | Yes | Fields of the quote to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateQuoteResponse|error`

**Sample code:**

```ballerina
UpdateQuoteResponse result = check apideck->updateQuote("quote-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "accepted"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "quotes",
  "operation": "update",
  "data": {"id": "quote-1"}
}
```

</div>
</details>

#### Customers

<details>
<summary>listCustomers</summary>

<div>

Retrieves a paginated list of customers from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListCustomersHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>CustomersFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>CustomersSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCustomersResponse|error`

**Sample code:**

```ballerina
GetCustomersResponse result = check apideck->listCustomers(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "list",
  "data": [
    {
      "id": "cust-1",
      "display_name": "Acme Corp",
      "company_name": "Acme Corporation",
      "email": "billing@acme.com",
      "currency": "USD",
      "status": "active",
      "balance": 1500.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "Y3VzdG9tZXJz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createCustomer</summary>

<div>

Creates a new customer in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateCustomerHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>CustomerCreateInput</code> | Yes | Details of the customer to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateCustomerResponse|error`

**Sample code:**

```ballerina
CreateCustomerResponse result = check apideck->createCustomer(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {displayName: "Acme Corp", companyName: "Acme Corporation", emails: [{email: "billing@acme.com", 'type: "primary"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "add",
  "data": {"id": "cust-1"}
}
```

</div>
</details>

<details>
<summary>getCustomer</summary>

<div>

Retrieves a single customer by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetCustomerHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCustomerResponse|error`

**Sample code:**

```ballerina
GetCustomerResponse result = check apideck->getCustomer("cust-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "one",
  "data": {
    "id": "cust-1",
    "display_name": "Acme Corp",
    "company_name": "Acme Corporation",
    "email": "billing@acme.com",
    "currency": "USD",
    "status": "active",
    "balance": 1500.00,
    "addresses": [{"type": "billing", "city": "San Francisco", "state": "CA", "country": "US"}]
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomer</summary>

<div>

Deletes a customer by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteCustomerHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteCustomerResponse|error`

**Sample code:**

```ballerina
DeleteCustomerResponse result = check apideck->deleteCustomer("cust-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "delete",
  "data": {"id": "cust-1"}
}
```

</div>
</details>

<details>
<summary>updateCustomer</summary>

<div>

Updates an existing customer by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateCustomerHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>CustomerCreateInput</code> | Yes | Fields of the customer to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateCustomerResponse|error`

**Sample code:**

```ballerina
UpdateCustomerResponse result = check apideck->updateCustomer("cust-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "inactive"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "update",
  "data": {"id": "cust-1"}
}
```

</div>
</details>

<details>
<summary>createCustomersBatch</summary>

<div>

Creates multiple customers in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateCustomersBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchCustomersRequest</code> | Yes | Collection of Customers to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchCustomersResponse|error`

**Sample code:**

```ballerina
BatchCustomersResponse result = check apideck->createCustomersBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {customers: [{displayName: "Acme Corp"}, {displayName: "Beta Inc"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "customers",
  "operation": "batchAdd",
  "data": [{"id": "cust-001"}, {"id": "cust-002"}]
}
```

</div>
</details>

#### Suppliers

<details>
<summary>listSuppliers</summary>

<div>

Retrieves a paginated list of suppliers from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListSuppliersHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>SuppliersFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>SuppliersSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSuppliersResponse|error`

**Sample code:**

```ballerina
GetSuppliersResponse result = check apideck->listSuppliers(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "list",
  "data": [
    {
      "id": "sup-1",
      "display_name": "Office Supplies Co",
      "company_name": "Office Supplies Company Ltd",
      "email": "accounts@officesupplies.com",
      "currency": "USD",
      "status": "active",
      "balance": 850.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "c3VwcGxpZXJz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createSupplier</summary>

<div>

Creates a new supplier in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateSupplierHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>SupplierCreateInput</code> | Yes | Details of the supplier to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateSupplierResponse|error`

**Sample code:**

```ballerina
CreateSupplierResponse result = check apideck->createSupplier(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {displayName: "Office Supplies Co", companyName: "Office Supplies Company Ltd"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "add",
  "data": {"id": "sup-1"}
}
```

</div>
</details>

<details>
<summary>getSupplier</summary>

<div>

Retrieves a single supplier by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetSupplierHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSupplierResponse|error`

**Sample code:**

```ballerina
GetSupplierResponse result = check apideck->getSupplier("sup-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "one",
  "data": {
    "id": "sup-1",
    "display_name": "Office Supplies Co",
    "company_name": "Office Supplies Company Ltd",
    "email": "accounts@officesupplies.com",
    "currency": "USD",
    "status": "active",
    "balance": 850.00
  }
}
```

</div>
</details>

<details>
<summary>deleteSupplier</summary>

<div>

Deletes a supplier by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteSupplierHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteSupplierResponse|error`

**Sample code:**

```ballerina
DeleteSupplierResponse result = check apideck->deleteSupplier("sup-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "delete",
  "data": {"id": "sup-1"}
}
```

</div>
</details>

<details>
<summary>updateSupplier</summary>

<div>

Updates an existing supplier by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateSupplierHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>SupplierCreateInput</code> | Yes | Fields of the supplier to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateSupplierResponse|error`

**Sample code:**

```ballerina
UpdateSupplierResponse result = check apideck->updateSupplier("sup-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "inactive"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "update",
  "data": {"id": "sup-1"}
}
```

</div>
</details>

<details>
<summary>createSuppliersBatch</summary>

<div>

Creates multiple suppliers in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateSuppliersBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchSuppliersRequest</code> | Yes | Collection of Suppliers to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchSuppliersResponse|error`

**Sample code:**

```ballerina
BatchSuppliersResponse result = check apideck->createSuppliersBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {suppliers: [{displayName: "Supplier A"}, {displayName: "Supplier B"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "suppliers",
  "operation": "batchAdd",
  "data": [{"id": "sup-001"}, {"id": "sup-002"}]
}
```

</div>
</details>

#### Employees

<details>
<summary>listEmployees</summary>

<div>

Retrieves a paginated list of employees from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListEmployeesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>AccountingEmployeesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingEmployeesResponse|error`

**Sample code:**

```ballerina
GetAccountingEmployeesResponse result = check apideck->listEmployees(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "employees",
  "operation": "list",
  "data": [
    {
      "id": "emp-1",
      "display_name": "Jane Smith",
      "first_name": "Jane",
      "last_name": "Smith",
      "email": "jane.smith@company.com",
      "status": "active"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "ZW1wbG95ZWVz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createEmployee</summary>

<div>

Creates a new employee in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateEmployeeHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingEmployee</code> | Yes | Details of the employee to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateAccountingEmployeeResponse|error`

**Sample code:**

```ballerina
CreateAccountingEmployeeResponse result = check apideck->createEmployee(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {firstName: "Jane", lastName: "Smith", displayName: "Jane Smith"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "employees",
  "operation": "add",
  "data": {"id": "emp-1"}
}
```

</div>
</details>

<details>
<summary>getEmployee</summary>

<div>

Retrieves a single employee by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetEmployeeHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingEmployeeResponse|error`

**Sample code:**

```ballerina
GetAccountingEmployeeResponse result = check apideck->getEmployee("emp-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "employees",
  "operation": "one",
  "data": {
    "id": "emp-1",
    "display_name": "Jane Smith",
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@company.com",
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>deleteEmployee</summary>

<div>

Deletes an employee by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteEmployeeHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteAccountingEmployeeResponse|error`

**Sample code:**

```ballerina
DeleteAccountingEmployeeResponse result = check apideck->deleteEmployee("emp-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "employees",
  "operation": "delete",
  "data": {"id": "emp-1"}
}
```

</div>
</details>

<details>
<summary>updateEmployee</summary>

<div>

Updates an existing employee by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateEmployeeHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingEmployee</code> | Yes | Fields of the employee to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateAccountingEmployeeResponse|error`

**Sample code:**

```ballerina
UpdateAccountingEmployeeResponse result = check apideck->updateEmployee("emp-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "inactive"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "employees",
  "operation": "update",
  "data": {"id": "emp-1"}
}
```

</div>
</details>

#### Ledger Accounts

<details>
<summary>listLedgerAccounts</summary>

<div>

Retrieves a paginated list of ledger accounts (chart of accounts) from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListLedgerAccountsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>LedgerAccountsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>LedgerAccountsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetLedgerAccountsResponse|error`

**Sample code:**

```ballerina
GetLedgerAccountsResponse result = check apideck->listLedgerAccounts(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "list",
  "data": [
    {
      "id": "acct-1",
      "display_id": "1000",
      "nominal_code": "1000",
      "name": "Cash and Cash Equivalents",
      "type": "asset",
      "sub_type": "cash",
      "currency": "USD",
      "current_balance": 50000.00,
      "active": true
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "bGVkZ2Vy", "next": null}}
}
```

</div>
</details>

<details>
<summary>createLedgerAccount</summary>

<div>

Creates a new ledger account in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateLedgerAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>LedgerAccount</code> | Yes | Details of the ledger account to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateLedgerAccountResponse|error`

**Sample code:**

```ballerina
CreateLedgerAccountResponse result = check apideck->createLedgerAccount(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {nominalCode: "5500", name: "Marketing Expenses", 'type: "expense"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "add",
  "data": {"id": "acct-1"}
}
```

</div>
</details>

<details>
<summary>getLedgerAccount</summary>

<div>

Retrieves a single ledger account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetLedgerAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetLedgerAccountResponse|error`

**Sample code:**

```ballerina
GetLedgerAccountResponse result = check apideck->getLedgerAccount("acct-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "one",
  "data": {
    "id": "acct-1",
    "display_id": "1000",
    "nominal_code": "1000",
    "name": "Cash and Cash Equivalents",
    "type": "asset",
    "currency": "USD",
    "current_balance": 50000.00,
    "active": true
  }
}
```

</div>
</details>

<details>
<summary>deleteLedgerAccount</summary>

<div>

Deletes a ledger account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteLedgerAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteLedgerAccountResponse|error`

**Sample code:**

```ballerina
DeleteLedgerAccountResponse result = check apideck->deleteLedgerAccount("acct-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "delete",
  "data": {"id": "acct-1"}
}
```

</div>
</details>

<details>
<summary>updateLedgerAccount</summary>

<div>

Updates an existing ledger account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateLedgerAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>LedgerAccount</code> | Yes | Fields of the ledger account to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateLedgerAccountResponse|error`

**Sample code:**

```ballerina
UpdateLedgerAccountResponse result = check apideck->updateLedgerAccount("acct-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Cash - Main Account"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "update",
  "data": {"id": "acct-1"}
}
```

</div>
</details>

<details>
<summary>createLedgerAccountsBatch</summary>

<div>

Creates multiple ledger accounts in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateLedgerAccountsBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchLedgerAccountsRequest</code> | Yes | Collection of Ledger Accounts to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchLedgerAccountsResponse|error`

**Sample code:**

```ballerina
BatchLedgerAccountsResponse result = check apideck->createLedgerAccountsBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {ledgerAccounts: [{nominalCode: "5500", name: "Marketing", 'type: "expense"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "ledger-accounts",
  "operation": "batchAdd",
  "data": [{"id": "acct-001"}, {"id": "acct-002"}]
}
```

</div>
</details>

#### Journal Entries

<details>
<summary>listJournalEntries</summary>

<div>

Retrieves a paginated list of journal entries from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListJournalEntriesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>JournalEntriesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>JournalEntriesSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetJournalEntriesResponse|error`

**Sample code:**

```ballerina
GetJournalEntriesResponse result = check apideck->listJournalEntries(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "list",
  "data": [
    {
      "id": "je-1",
      "title": "Monthly accruals",
      "currency_rate": 1.0,
      "currency": "USD",
      "memo": "Monthly depreciation entry",
      "posted_at": "2024-01-31T00:00:00Z",
      "journal_symbolic_line_items": [
        {"type": "debit", "ledger_account": {"id": "acct-5000", "name": "Depreciation"}, "debit_amount": 500.00},
        {"type": "credit", "ledger_account": {"id": "acct-1500", "name": "Accumulated Depreciation"}, "credit_amount": 500.00}
      ]
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "am91cm5hbA", "next": null}}
}
```

</div>
</details>

<details>
<summary>createJournalEntry</summary>

<div>

Creates a new journal entry in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateJournalEntryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>JournalEntry</code> | Yes | Details of the journal entry to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateJournalEntryResponse|error`

**Sample code:**

```ballerina
CreateJournalEntryResponse result = check apideck->createJournalEntry(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        memo: "Depreciation entry",
        journalSymbolicLineItems: [
            {'type: "debit", ledgerAccount: {id: "acct-5000"}, debitAmount: 500.00},
            {'type: "credit", ledgerAccount: {id: "acct-1500"}, creditAmount: 500.00}
        ]
    }
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "add",
  "data": {"id": "je-1"}
}
```

</div>
</details>

<details>
<summary>getJournalEntry</summary>

<div>

Retrieves a single journal entry by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetJournalEntryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetJournalEntryResponse|error`

**Sample code:**

```ballerina
GetJournalEntryResponse result = check apideck->getJournalEntry("je-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "one",
  "data": {
    "id": "je-1",
    "title": "Monthly accruals",
    "currency": "USD",
    "memo": "Monthly depreciation entry",
    "posted_at": "2024-01-31T00:00:00Z",
    "journal_symbolic_line_items": [
      {"type": "debit", "ledger_account": {"id": "acct-5000"}, "debit_amount": 500.00},
      {"type": "credit", "ledger_account": {"id": "acct-1500"}, "credit_amount": 500.00}
    ]
  }
}
```

</div>
</details>

<details>
<summary>deleteJournalEntry</summary>

<div>

Deletes a journal entry by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteJournalEntryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteJournalEntryResponse|error`

**Sample code:**

```ballerina
DeleteJournalEntryResponse result = check apideck->deleteJournalEntry("je-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "delete",
  "data": {"id": "je-1"}
}
```

</div>
</details>

<details>
<summary>updateJournalEntry</summary>

<div>

Updates an existing journal entry by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateJournalEntryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>JournalEntry</code> | Yes | Fields of the journal entry to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateJournalEntryResponse|error`

**Sample code:**

```ballerina
UpdateJournalEntryResponse result = check apideck->updateJournalEntry("je-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {memo: "Revised depreciation entry"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "update",
  "data": {"id": "je-1"}
}
```

</div>
</details>

<details>
<summary>createJournalEntriesBatch</summary>

<div>

Creates multiple journal entries in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateJournalEntriesBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchJournalEntriesRequest</code> | Yes | Collection of Journal Entries to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchJournalEntriesResponse|error`

**Sample code:**

```ballerina
BatchJournalEntriesResponse result = check apideck->createJournalEntriesBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {journalEntries: [{memo: "Entry 1"}, {memo: "Entry 2"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journal-entries",
  "operation": "batchAdd",
  "data": [{"id": "je-001"}, {"id": "je-002"}]
}
```

</div>
</details>

#### General Ledger Transactions

<details>
<summary>listGeneralLedgerTransactions</summary>

<div>

Retrieves a paginated list of general ledger transactions from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListGeneralLedgerTransactionsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>GeneralLedgerTransactionsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>GeneralLedgerTransactionsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetGeneralLedgerTransactionsResponse|error`

**Sample code:**

```ballerina
GetGeneralLedgerTransactionsResponse result = check apideck->listGeneralLedgerTransactions(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "general-ledger-transactions",
  "operation": "list",
  "data": [
    {
      "id": "glt-1",
      "transaction_id": "txn-001",
      "transaction_date": "2024-01-31",
      "transaction_type": "journal_entry",
      "ledger_account": {"id": "acct-1", "name": "Cash"},
      "debit_amount": 1000.00,
      "credit_amount": 0.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "Z2x0", "next": null}}
}
```

</div>
</details>

<details>
<summary>getGeneralLedgerTransaction</summary>

<div>

Retrieves a single general ledger transaction by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetGeneralLedgerTransactionHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetGeneralLedgerTransactionResponse|error`

**Sample code:**

```ballerina
GetGeneralLedgerTransactionResponse result = check apideck->getGeneralLedgerTransaction("glt-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "general-ledger-transactions",
  "operation": "one",
  "data": {
    "id": "glt-1",
    "transaction_id": "txn-001",
    "transaction_date": "2024-01-31",
    "transaction_type": "journal_entry",
    "ledger_account": {"id": "acct-1", "name": "Cash"},
    "debit_amount": 1000.00,
    "credit_amount": 0.00
  }
}
```

</div>
</details>

#### Tax Rates

<details>
<summary>listTaxRates</summary>

<div>

Retrieves a paginated list of tax rates from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListTaxRatesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>TaxRatesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetTaxRatesResponse|error`

**Sample code:**

```ballerina
GetTaxRatesResponse result = check apideck->listTaxRates(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tax-rates",
  "operation": "list",
  "data": [
    {
      "id": "tax-1",
      "name": "Standard Rate",
      "code": "TAX20",
      "effective_tax_rate": 20.0,
      "total_tax_rate": 20.0,
      "type": "AVALARA",
      "status": "active"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "dGF4LXJhdGVz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createTaxRate</summary>

<div>

Creates a new tax rate in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateTaxRateHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>TaxRate</code> | Yes | Details of the tax rate to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateTaxRateResponse|error`

**Sample code:**

```ballerina
CreateTaxRateResponse result = check apideck->createTaxRate(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Reduced Rate", code: "TAX5", effectiveTaxRate: 5.0}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tax-rates",
  "operation": "add",
  "data": {"id": "tax-1"}
}
```

</div>
</details>

<details>
<summary>getTaxRate</summary>

<div>

Retrieves a single tax rate by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetTaxRateHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetTaxRateResponse|error`

**Sample code:**

```ballerina
GetTaxRateResponse result = check apideck->getTaxRate("tax-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tax-rates",
  "operation": "one",
  "data": {
    "id": "tax-1",
    "name": "Standard Rate",
    "code": "TAX20",
    "effective_tax_rate": 20.0,
    "total_tax_rate": 20.0,
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>deleteTaxRate</summary>

<div>

Deletes a tax rate by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteTaxRateHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteTaxRateResponse|error`

**Sample code:**

```ballerina
DeleteTaxRateResponse result = check apideck->deleteTaxRate("tax-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tax-rates",
  "operation": "delete",
  "data": {"id": "tax-1"}
}
```

</div>
</details>

<details>
<summary>updateTaxRate</summary>

<div>

Updates an existing tax rate by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateTaxRateHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>TaxRate</code> | Yes | Fields of the tax rate to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateTaxRateResponse|error`

**Sample code:**

```ballerina
UpdateTaxRateResponse result = check apideck->updateTaxRate("tax-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {effectiveTaxRate: 25.0}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tax-rates",
  "operation": "update",
  "data": {"id": "tax-1"}
}
```

</div>
</details>

#### Tracking Categories

<details>
<summary>listTrackingCategories</summary>

<div>

Retrieves a paginated list of tracking categories from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListTrackingCategoriesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetTrackingCategoriesResponse|error`

**Sample code:**

```ballerina
GetTrackingCategoriesResponse result = check apideck->listTrackingCategories(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "list",
  "data": [
    {"id": "tc-1", "name": "Department", "status": "active", "parent_id": null}
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "dHJhY2tpbmc", "next": null}}
}
```

</div>
</details>

<details>
<summary>createTrackingCategory</summary>

<div>

Creates a new tracking category in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateTrackingCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>TrackingCategory</code> | Yes | Details of the tracking category to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateTrackingCategoryResponse|error`

**Sample code:**

```ballerina
CreateTrackingCategoryResponse result = check apideck->createTrackingCategory(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Project Alpha", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "add",
  "data": {"id": "tc-1"}
}
```

</div>
</details>

<details>
<summary>getTrackingCategory</summary>

<div>

Retrieves a single tracking category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetTrackingCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetTrackingCategoryResponse|error`

**Sample code:**

```ballerina
GetTrackingCategoryResponse result = check apideck->getTrackingCategory("tc-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "one",
  "data": {"id": "tc-1", "name": "Project Alpha", "status": "active", "parent_id": null}
}
```

</div>
</details>

<details>
<summary>deleteTrackingCategory</summary>

<div>

Deletes a tracking category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteTrackingCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteTrackingCategoryResponse|error`

**Sample code:**

```ballerina
DeleteTrackingCategoryResponse result = check apideck->deleteTrackingCategory("tc-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "delete",
  "data": {"id": "tc-1"}
}
```

</div>
</details>

<details>
<summary>updateTrackingCategory</summary>

<div>

Updates an existing tracking category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateTrackingCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>TrackingCategory</code> | Yes | Fields of the tracking category to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateTrackingCategoryResponse|error`

**Sample code:**

```ballerina
UpdateTrackingCategoryResponse result = check apideck->updateTrackingCategory("tc-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "inactive"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "update",
  "data": {"id": "tc-1"}
}
```

</div>
</details>

<details>
<summary>createTrackingCategoriesBatch</summary>

<div>

Creates multiple tracking categories in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateTrackingCategoriesBatchHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BatchTrackingCategoriesRequest</code> | Yes | Collection of Tracking Categories to create in a batch |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `BatchTrackingCategoriesResponse|error`

**Sample code:**

```ballerina
BatchTrackingCategoriesResponse result = check apideck->createTrackingCategoriesBatch(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {trackingCategories: [{name: "Project Alpha"}, {name: "Project Beta"}]}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "tracking-categories",
  "operation": "batchAdd",
  "data": [{"id": "tc-001"}, {"id": "tc-002"}]
}
```

</div>
</details>

#### Journals

<details>
<summary>listJournals</summary>

<div>

Retrieves a paginated list of journals from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListJournalsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetJournalsResponse|error`

**Sample code:**

```ballerina
GetJournalsResponse result = check apideck->listJournals(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journals",
  "operation": "list",
  "data": [
    {"id": "jnl-1", "name": "Sales Journal", "status": "active"}
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "am91cm5hbHM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createJournal</summary>

<div>

Creates a new journal in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateJournalHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Journal</code> | Yes | Details of the journal to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateJournalResponse|error`

**Sample code:**

```ballerina
CreateJournalResponse result = check apideck->createJournal(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Purchases Journal", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journals",
  "operation": "add",
  "data": {"id": "jnl-1"}
}
```

</div>
</details>

<details>
<summary>getJournal</summary>

<div>

Retrieves a single journal by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetJournalHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetJournalResponse|error`

**Sample code:**

```ballerina
GetJournalResponse result = check apideck->getJournal("jnl-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journals",
  "operation": "one",
  "data": {"id": "jnl-1", "name": "Sales Journal", "status": "active"}
}
```

</div>
</details>

<details>
<summary>deleteJournal</summary>

<div>

Deletes a journal by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteJournalHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteJournalResponse|error`

**Sample code:**

```ballerina
DeleteJournalResponse result = check apideck->deleteJournal("jnl-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journals",
  "operation": "delete",
  "data": {"id": "jnl-1"}
}
```

</div>
</details>

<details>
<summary>updateJournal</summary>

<div>

Updates an existing journal by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateJournalHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Journal</code> | Yes | Fields of the journal to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateJournalResponse|error`

**Sample code:**

```ballerina
UpdateJournalResponse result = check apideck->updateJournal("jnl-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Sales Journal - Updated"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "journals",
  "operation": "update",
  "data": {"id": "jnl-1"}
}
```

</div>
</details>

#### Bank Accounts

<details>
<summary>listBankAccounts</summary>

<div>

Retrieves a paginated list of bank accounts from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBankAccountsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>BankAccountsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>BankAccountsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankAccountsResponse|error`

**Sample code:**

```ballerina
GetBankAccountsResponse result = check apideck->listBankAccounts(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bank-accounts",
  "operation": "list",
  "data": [
    {
      "id": "ba-1",
      "account_name": "Main Checking",
      "account_number": "****1234",
      "account_type": "bank",
      "currency": "USD",
      "current_balance": 50000.00,
      "status": "active"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmFuay1hY2NvdW50cw", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBankAccount</summary>

<div>

Creates a new bank account in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBankAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingBankAccount</code> | Yes | Details of the bank account to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBankAccountResponse|error`

**Sample code:**

```ballerina
CreateBankAccountResponse result = check apideck->createBankAccount(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {accountName: "Payroll Account", accountType: "bank", currency: "USD"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bank-accounts",
  "operation": "add",
  "data": {"id": "ba-1"}
}
```

</div>
</details>

<details>
<summary>getBankAccount</summary>

<div>

Retrieves a single bank account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBankAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `filter` | <code>BankAccountFilter</code> | No | Apply filters |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankAccountResponse|error`

**Sample code:**

```ballerina
GetBankAccountResponse result = check apideck->getBankAccount("ba-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bank-accounts",
  "operation": "one",
  "data": {
    "id": "ba-1",
    "account_name": "Main Checking",
    "account_number": "****1234",
    "account_type": "bank",
    "currency": "USD",
    "current_balance": 50000.00,
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>deleteBankAccount</summary>

<div>

Deletes a bank account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBankAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBankAccountResponse|error`

**Sample code:**

```ballerina
DeleteBankAccountResponse result = check apideck->deleteBankAccount("ba-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bank-accounts",
  "operation": "delete",
  "data": {"id": "ba-1"}
}
```

</div>
</details>

<details>
<summary>updateBankAccount</summary>

<div>

Updates an existing bank account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBankAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingBankAccount</code> | Yes | Fields of the bank account to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBankAccountResponse|error`

**Sample code:**

```ballerina
UpdateBankAccountResponse result = check apideck->updateBankAccount("ba-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {accountName: "Main Checking - Updated"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "bank-accounts",
  "operation": "update",
  "data": {"id": "ba-1"}
}
```

</div>
</details>

#### Bank Feed Accounts

<details>
<summary>listBankFeedAccounts</summary>

<div>

Retrieves a paginated list of bank feed accounts from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBankFeedAccountsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankFeedAccountsResponse|error`

**Sample code:**

```ballerina
GetBankFeedAccountsResponse result = check apideck->listBankFeedAccounts(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-accounts",
  "operation": "list",
  "data": [
    {
      "id": "bfa-1",
      "source_account_id": "src-acct-001",
      "source_account_number": "****5678",
      "target_account_id": "acct-1",
      "target_account_name": "Main Checking",
      "bank_account_type": "bank",
      "currency": "USD",
      "balance": 25000.00,
      "feed_status": "pending"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmFuay1mZWVk", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBankFeedAccount</summary>

<div>

Creates a new bank feed account in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBankFeedAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BankFeedAccount</code> | Yes | Details of the bank feed account to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBankFeedAccountResponse|error`

**Sample code:**

```ballerina
CreateBankFeedAccountResponse result = check apideck->createBankFeedAccount(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {sourceAccountId: "src-acct-001", targetAccountId: "acct-1", bankAccountType: "bank", currency: "USD"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-accounts",
  "operation": "add",
  "data": {"id": "bfa-1"}
}
```

</div>
</details>

<details>
<summary>getBankFeedAccount</summary>

<div>

Retrieves a single bank feed account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBankFeedAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankFeedAccountResponse|error`

**Sample code:**

```ballerina
GetBankFeedAccountResponse result = check apideck->getBankFeedAccount("bfa-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-accounts",
  "operation": "one",
  "data": {
    "id": "bfa-1",
    "source_account_id": "src-acct-001",
    "target_account_id": "acct-1",
    "target_account_name": "Main Checking",
    "bank_account_type": "bank",
    "currency": "USD",
    "balance": 25000.00
  }
}
```

</div>
</details>

<details>
<summary>deleteBankFeedAccount</summary>

<div>

Deletes a bank feed account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBankFeedAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBankFeedAccountResponse|error`

**Sample code:**

```ballerina
DeleteBankFeedAccountResponse result = check apideck->deleteBankFeedAccount("bfa-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-accounts",
  "operation": "delete",
  "data": {"id": "bfa-1"}
}
```

</div>
</details>

<details>
<summary>updateBankFeedAccount</summary>

<div>

Updates an existing bank feed account by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBankFeedAccountHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BankFeedAccount</code> | Yes | Fields of the bank feed account to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBankFeedAccountResponse|error`

**Sample code:**

```ballerina
UpdateBankFeedAccountResponse result = check apideck->updateBankFeedAccount("bfa-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {targetAccountId: "acct-2"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-accounts",
  "operation": "update",
  "data": {"id": "bfa-1"}
}
```

</div>
</details>

#### Bank Feed Statements

<details>
<summary>listBankFeedStatements</summary>

<div>

Retrieves a paginated list of bank feed statements from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBankFeedStatementsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>BankFeedStatementsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankFeedStatementsResponse|error`

**Sample code:**

```ballerina
GetBankFeedStatementsResponse result = check apideck->listBankFeedStatements(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-statements",
  "operation": "list",
  "data": [
    {
      "id": "bfs-1",
      "bank_feed_account_id": "bfa-1",
      "start_date": "2024-01-01",
      "end_date": "2024-01-31",
      "start_balance": 20000.00,
      "end_balance": 25000.00,
      "transactions": []
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "YmFuay1mZWVkLXN0", "next": null}}
}
```

</div>
</details>

<details>
<summary>createBankFeedStatement</summary>

<div>

Creates a new bank feed statement in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateBankFeedStatementHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BankFeedStatement</code> | Yes | Details of the bank feed statement to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateBankFeedStatementResponse|error`

**Sample code:**

```ballerina
CreateBankFeedStatementResponse result = check apideck->createBankFeedStatement(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {bankFeedAccountId: "bfa-1", startDate: "2024-01-01", endDate: "2024-01-31", startBalance: 20000.00, endBalance: 25000.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-statements",
  "operation": "add",
  "data": {"id": "bfs-1"}
}
```

</div>
</details>

<details>
<summary>getBankFeedStatement</summary>

<div>

Retrieves a single bank feed statement by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetBankFeedStatementHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetBankFeedStatementResponse|error`

**Sample code:**

```ballerina
GetBankFeedStatementResponse result = check apideck->getBankFeedStatement("bfs-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-statements",
  "operation": "one",
  "data": {
    "id": "bfs-1",
    "bank_feed_account_id": "bfa-1",
    "start_date": "2024-01-01",
    "end_date": "2024-01-31",
    "start_balance": 20000.00,
    "end_balance": 25000.00,
    "transactions": [
      {"id": "txn-1", "amount": 5000.00, "date": "2024-01-15", "description": "Payment received", "type": "credit"}
    ]
  }
}
```

</div>
</details>

<details>
<summary>deleteBankFeedStatement</summary>

<div>

Deletes a bank feed statement by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteBankFeedStatementHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteBankFeedStatementResponse|error`

**Sample code:**

```ballerina
DeleteBankFeedStatementResponse result = check apideck->deleteBankFeedStatement("bfs-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-statements",
  "operation": "delete",
  "data": {"id": "bfs-1"}
}
```

</div>
</details>

<details>
<summary>updateBankFeedStatement</summary>

<div>

Updates an existing bank feed statement by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateBankFeedStatementHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>BankFeedStatement</code> | Yes | Fields of the bank feed statement to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateBankFeedStatementResponse|error`

**Sample code:**

```ballerina
UpdateBankFeedStatementResponse result = check apideck->updateBankFeedStatement("bfs-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {endBalance: 26000.00}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "plaid-exchange",
  "resource": "bank-feed-statements",
  "operation": "update",
  "data": {"id": "bfs-1"}
}
```

</div>
</details>

#### Expense Categories

<details>
<summary>listExpenseCategories</summary>

<div>

Retrieves a paginated list of expense categories from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListExpenseCategoriesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>ExpenseCategoriesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetExpenseCategoriesResponse|error`

**Sample code:**

```ballerina
GetExpenseCategoriesResponse result = check apideck->listExpenseCategories(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-categories",
  "operation": "list",
  "data": [
    {"id": "ec-1", "name": "Travel", "code": "TRAVEL", "status": "active"}
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "ZXhwZW5zZS1jYXQ", "next": null}}
}
```

</div>
</details>

<details>
<summary>createExpenseCategory</summary>

<div>

Creates a new expense category in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateExpenseCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>ExpenseCategory</code> | Yes | Details of the expense category to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateExpenseCategoryResponse|error`

**Sample code:**

```ballerina
CreateExpenseCategoryResponse result = check apideck->createExpenseCategory(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Travel", code: "TRAVEL", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-categories",
  "operation": "add",
  "data": {"id": "ec-1"}
}
```

</div>
</details>

<details>
<summary>getExpenseCategory</summary>

<div>

Retrieves a single expense category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetExpenseCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetExpenseCategoryResponse|error`

**Sample code:**

```ballerina
GetExpenseCategoryResponse result = check apideck->getExpenseCategory("ec-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-categories",
  "operation": "one",
  "data": {"id": "ec-1", "name": "Travel", "code": "TRAVEL", "status": "active"}
}
```

</div>
</details>

<details>
<summary>deleteExpenseCategory</summary>

<div>

Deletes an expense category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteExpenseCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteExpenseCategoryResponse|error`

**Sample code:**

```ballerina
DeleteExpenseCategoryResponse result = check apideck->deleteExpenseCategory("ec-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-categories",
  "operation": "delete",
  "data": {"id": "ec-1"}
}
```

</div>
</details>

<details>
<summary>updateExpenseCategory</summary>

<div>

Updates an existing expense category by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateExpenseCategoryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>ExpenseCategory</code> | Yes | Fields of the expense category to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateExpenseCategoryResponse|error`

**Sample code:**

```ballerina
UpdateExpenseCategoryResponse result = check apideck->updateExpenseCategory("ec-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Business Travel"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-categories",
  "operation": "update",
  "data": {"id": "ec-1"}
}
```

</div>
</details>

#### Expense Reports

<details>
<summary>listExpenseReports</summary>

<div>

Retrieves a paginated list of expense reports from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListExpenseReportsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>ExpenseReportsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetExpenseReportsResponse|error`

**Sample code:**

```ballerina
GetExpenseReportsResponse result = check apideck->listExpenseReports(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-reports",
  "operation": "list",
  "data": [
    {
      "id": "er-1",
      "title": "Q1 Travel Expenses",
      "employee": {"id": "emp-1", "display_name": "Jane Smith"},
      "report_date": "2024-03-31",
      "status": "submitted",
      "currency": "USD",
      "total": 1250.00
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "ZXhwZW5zZS1yZXBvcnRz", "next": null}}
}
```

</div>
</details>

<details>
<summary>createExpenseReport</summary>

<div>

Creates a new expense report in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateExpenseReportHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>ExpenseReport</code> | Yes | Details of the expense report to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateExpenseReportResponse|error`

**Sample code:**

```ballerina
CreateExpenseReportResponse result = check apideck->createExpenseReport(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {title: "Q1 Travel Expenses", employee: {id: "emp-1"}, reportDate: "2024-03-31"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-reports",
  "operation": "add",
  "data": {"id": "er-1"}
}
```

</div>
</details>

<details>
<summary>getExpenseReport</summary>

<div>

Retrieves a single expense report by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetExpenseReportHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetExpenseReportResponse|error`

**Sample code:**

```ballerina
GetExpenseReportResponse result = check apideck->getExpenseReport("er-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-reports",
  "operation": "one",
  "data": {
    "id": "er-1",
    "title": "Q1 Travel Expenses",
    "employee": {"id": "emp-1", "display_name": "Jane Smith"},
    "report_date": "2024-03-31",
    "status": "submitted",
    "currency": "USD",
    "total": 1250.00,
    "line_items": [{"description": "Flight NYC-SF", "amount": 850.00}, {"description": "Hotel 2 nights", "amount": 400.00}]
  }
}
```

</div>
</details>

<details>
<summary>deleteExpenseReport</summary>

<div>

Deletes an expense report by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteExpenseReportHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteExpenseReportResponse|error`

**Sample code:**

```ballerina
DeleteExpenseReportResponse result = check apideck->deleteExpenseReport("er-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-reports",
  "operation": "delete",
  "data": {"id": "er-1"}
}
```

</div>
</details>

<details>
<summary>updateExpenseReport</summary>

<div>

Updates an existing expense report by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateExpenseReportHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>ExpenseReport</code> | Yes | Fields of the expense report to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateExpenseReportResponse|error`

**Sample code:**

```ballerina
UpdateExpenseReportResponse result = check apideck->updateExpenseReport("er-1",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {status: "approved"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expense-reports",
  "operation": "update",
  "data": {"id": "er-1"}
}
```

</div>
</details>

#### Expenses

<details>
<summary>listExpenses</summary>

<div>

Retrieves a paginated list of expenses from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListExpensesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>ExpensesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `GetExpensesResponse|error`

**Sample code:**

```ballerina
GetExpensesResponse result = check apideck->listExpenses(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    'limit = 50
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expenses",
  "operation": "list",
  "data": [
    {
      "id": "exp-1",
      "transaction_date": "2024-01-15",
      "account": {"id": "acct-5000", "name": "Travel Expenses"},
      "total_amount": 350.00,
      "currency": "USD",
      "memo": "Client dinner"
    }
  ],
  "meta": {"items_on_page": 1, "cursors": {"previous": null, "current": "ZXhwZW5zZXM", "next": null}}
}
```

</div>
</details>

<details>
<summary>createExpense</summary>

<div>

Creates a new expense in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateExpenseHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Expense</code> | Yes | Details of the expense to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateExpenseResponse|error`

**Sample code:**

```ballerina
CreateExpenseResponse result = check apideck->createExpense(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {
        transactionDate: "2024-01-15",
        memo: "Client dinner",
        lineItems: [{description: "Client dinner", totalAmount: 350.00, accountId: "acct-5000"}]
    }
);
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expenses",
  "operation": "add",
  "data": {
    "id": "exp-88821"
  }
}
```

</div>
</details>

<details>
<summary><code>getExpense</code></summary>

Retrieves a single expense record by its unique identifier from the downstream accounting platform. Returns the full expense including category, account, amount, line items, and any receipts or attachments linked to it.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the expense to retrieve. |
| `headers` | <code>GetExpenseHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>GetExpenseResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetExpenseResponse result = check apideck->getExpense(
        "exp-88821",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expenses",
  "operation": "one",
  "data": {
    "id": "exp-88821",
    "transactionDate": "2024-01-15",
    "totalAmount": 350.00,
    "memo": "Client dinner",
    "account": {
      "id": "acct-5000",
      "name": "Meals & Entertainment"
    },
    "currency": "USD",
    "lineItems": [
      {
        "description": "Client dinner",
        "totalAmount": 350.00,
        "accountId": "acct-5000"
      }
    ],
    "updatedAt": "2024-01-15T18:30:00.000Z",
    "createdAt": "2024-01-15T18:30:00.000Z"
  }
}
```

</details>

<details>
<summary><code>deleteExpense</code></summary>

Permanently removes an expense record from the downstream accounting platform. Use this operation with caution; deleted expenses cannot be recovered and any associated accounting entries will be reversed.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the expense to delete. |
| `headers` | <code>DeleteExpenseHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>DeleteExpenseResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:DeleteExpenseResponse result = check apideck->deleteExpense(
        "exp-88821",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expenses",
  "operation": "delete",
  "data": {
    "id": "exp-88821"
  }
}
```

</details>

<details>
<summary><code>updateExpense</code></summary>

Applies a partial update to an existing expense using PATCH semantics. Only the fields provided in the payload are changed; unspecified fields retain their current values in the downstream system.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the expense to update. |
| `headers` | <code>UpdateExpenseHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `payload` | <code>Expense</code> | Yes | Fields of the expense to update. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>UpdateExpenseResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:UpdateExpenseResponse result = check apideck->updateExpense(
        "exp-88821",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
        {totalAmount: 400.00, memo: "Client dinner updated"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "expenses",
  "operation": "update",
  "data": {
    "id": "exp-88821"
  }
}
```

</details>

### Financial Reports

<details>
<summary><code>getAgedCreditors</code></summary>

Retrieves the aged creditors report from the accounting platform, summarising outstanding amounts owed to suppliers grouped by aging buckets (e.g. 0 to 30 days, 31 to 60 days, 61 to 90 days, 90+ days). This report supports cash-flow planning and payment scheduling.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetAgedCreditorsHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `filter` | <code>AgedReportFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetAgedCreditorsResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetAgedCreditorsResponse result = check apideck->getAgedCreditors(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "aged-creditors",
  "operation": "one",
  "data": {
    "reportName": "Aged Creditors",
    "reportDate": "2024-01-31",
    "currency": "USD",
    "periods": [
      {"title": "Current", "startDate": "2024-01-01", "endDate": "2024-01-31"},
      {"title": "1-30 days", "startDate": "2023-12-02", "endDate": "2024-01-01"},
      {"title": "31-60 days", "startDate": "2023-11-02", "endDate": "2023-12-02"}
    ],
    "creditors": [
      {
        "supplierId": "supp-001",
        "supplierName": "Acme Supplies",
        "totals": [150.00, 300.00, 0.00],
        "total": 450.00
      }
    ]
  }
}
```

</details>

<details>
<summary><code>getAgedDebtors</code></summary>

Retrieves the aged debtors report from the accounting platform, showing outstanding amounts owed by customers broken down into aging buckets. This report is essential for accounts receivable management and identifying overdue invoices.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetAgedDebtorsHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `filter` | <code>AgedReportFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetAgedDebtorsResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetAgedDebtorsResponse result = check apideck->getAgedDebtors(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "aged-debtors",
  "operation": "one",
  "data": {
    "reportName": "Aged Debtors",
    "reportDate": "2024-01-31",
    "currency": "USD",
    "periods": [
      {"title": "Current", "startDate": "2024-01-01", "endDate": "2024-01-31"},
      {"title": "1-30 days", "startDate": "2023-12-02", "endDate": "2024-01-01"}
    ],
    "debtors": [
      {
        "customerId": "cust-001",
        "customerName": "Beta Corp",
        "totals": [2500.00, 1200.00],
        "total": 3700.00
      }
    ]
  }
}
```

</details>

### Payment Methods

<details>
<summary><code>listPaymentMethods</code></summary>

Retrieves a paginated list of payment methods configured in the downstream accounting platform, such as bank transfers, credit cards, and cash. Payment methods are referenced when recording invoices and bills to specify how transactions are settled.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListPaymentMethodsHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetPaymentMethodsResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetPaymentMethodsResponse result = check apideck->listPaymentMethods(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payment-methods",
  "operation": "all",
  "data": [
    {
      "id": "pm-001",
      "name": "Bank Transfer",
      "type": "bank_account",
      "active": true
    },
    {
      "id": "pm-002",
      "name": "Credit Card",
      "type": "credit_card",
      "active": true
    }
  ],
  "meta": {
    "itemsOnPage": 2,
    "cursors": {
      "previous": null,
      "current": "em9oby1jcm0K",
      "next": null
    }
  },
  "links": {
    "previous": null,
    "current": "https://unify.apideck.com/accounting/payment-methods",
    "next": null
  }
}
```

</details>

<details>
<summary><code>createPaymentMethod</code></summary>

Creates a new payment method record in the downstream accounting platform. Payment methods can represent bank accounts, credit cards, cash, or other settlement mechanisms and are used to classify how transactions are paid.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreatePaymentMethodHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `payload` | <code>AccountingPaymentMethod</code> | Yes | Details of the payment method to create, including name and type. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>CreatePaymentMethodResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:CreatePaymentMethodResponse result = check apideck->createPaymentMethod(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
        {name: "Company Visa", 'type: "credit_card", active: true}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payment-methods",
  "operation": "add",
  "data": {
    "id": "pm-003"
  }
}
```

</details>

<details>
<summary><code>getPaymentMethod</code></summary>

Retrieves a single payment method by its unique identifier from the downstream accounting platform, returning its name, type, status, and any platform-specific metadata.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the payment method to retrieve. |
| `headers` | <code>GetPaymentMethodHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetPaymentMethodResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetPaymentMethodResponse result = check apideck->getPaymentMethod(
        "pm-001",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payment-methods",
  "operation": "one",
  "data": {
    "id": "pm-001",
    "name": "Bank Transfer",
    "type": "bank_account",
    "active": true,
    "updatedAt": "2024-01-10T09:00:00.000Z",
    "createdAt": "2023-06-01T12:00:00.000Z"
  }
}
```

</details>

<details>
<summary><code>deletePaymentMethod</code></summary>

Permanently removes a payment method record from the downstream accounting platform. Ensure the payment method is not referenced by any active invoices or bills before deleting it, as doing so may cause referential integrity errors in the platform.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the payment method to delete. |
| `headers` | <code>DeletePaymentMethodHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>DeletePaymentMethodResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:DeletePaymentMethodResponse result = check apideck->deletePaymentMethod(
        "pm-003",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payment-methods",
  "operation": "delete",
  "data": {
    "id": "pm-003"
  }
}
```

</details>

<details>
<summary><code>updatePaymentMethod</code></summary>

Applies a partial update to an existing payment method using PATCH semantics. Only the fields specified in the payload are changed; all other fields retain their current values.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the payment method to update. |
| `headers` | <code>UpdatePaymentMethodHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `payload` | <code>AccountingPaymentMethod</code> | Yes | Fields to update on the payment method. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>UpdatePaymentMethodResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:UpdatePaymentMethodResponse result = check apideck->updatePaymentMethod(
        "pm-002",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
        {name: "Corporate Credit Card", active: true}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "payment-methods",
  "operation": "update",
  "data": {
    "id": "pm-002"
  }
}
```

</details>

### Categories

<details>
<summary><code>listCategories</code></summary>

Retrieves a paginated list of accounting categories from the downstream platform. Categories are used to classify transactions and chart-of-accounts entries, and their availability varies by accounting platform.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListCategoriesHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>CategoriesFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetCategoriesResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetCategoriesResponse result = check apideck->listCategories(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "categories",
  "operation": "all",
  "data": [
    {
      "id": "cat-001",
      "name": "Office Supplies",
      "type": "expense",
      "active": true
    },
    {
      "id": "cat-002",
      "name": "Travel",
      "type": "expense",
      "active": true
    }
  ],
  "meta": {
    "itemsOnPage": 2,
    "cursors": {
      "previous": null,
      "current": "em9oby1jcm0K",
      "next": null
    }
  }
}
```

</details>

<details>
<summary><code>getCategory</code></summary>

Retrieves a single accounting category by its unique identifier. Returns the category name, type (income, expense, asset, liability, equity), and active status from the downstream platform.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the category to retrieve. |
| `headers` | <code>GetCategoryHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `filter` | <code>CategoriesFilter</code> | No | Apply filters |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetCategoryResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetCategoryResponse result = check apideck->getCategory(
        "cat-001",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "categories",
  "operation": "one",
  "data": {
    "id": "cat-001",
    "name": "Office Supplies",
    "type": "expense",
    "active": true,
    "updatedAt": "2024-01-05T08:00:00.000Z",
    "createdAt": "2023-01-01T00:00:00.000Z"
  }
}
```

</details>

### Projects

<details>
<summary><code>listProjects</code></summary>

Retrieves a paginated list of projects from the downstream accounting platform. Projects provide a way to track income and expenses against a specific initiative, client engagement, or cost centre, enabling project-level financial reporting.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListProjectsHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>ProjectsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>ProjectsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Return type:** <code>GetProjectsResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetProjectsResponse result = check apideck->listProjects(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "projects",
  "operation": "all",
  "data": [
    {
      "id": "proj-001",
      "name": "Website Redesign",
      "customerId": "cust-001",
      "status": "active",
      "currency": "USD"
    },
    {
      "id": "proj-002",
      "name": "Mobile App Development",
      "customerId": "cust-002",
      "status": "active",
      "currency": "USD"
    }
  ],
  "meta": {
    "itemsOnPage": 2,
    "cursors": {
      "previous": null,
      "current": "em9oby1jcm0K",
      "next": null
    }
  }
}
```

</details>

<details>
<summary><code>createProject</code></summary>

Creates a new project in the downstream accounting platform. Projects can be linked to customers and are used to group related income and expense transactions for per-project profitability analysis.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateProjectHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `payload` | <code>Project</code> | Yes | Details of the project to create including name, customer, and status. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>CreateProjectResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:CreateProjectResponse result = check apideck->createProject(
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
        {name: "Data Migration 2024", customerId: "cust-003", status: "active", currency: "USD"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "projects",
  "operation": "add",
  "data": {
    "id": "proj-003"
  }
}
```

</details>

<details>
<summary><code>getProject</code></summary>

Retrieves a single project by its unique identifier from the downstream accounting platform, returning its name, associated customer, status, budget details, and accumulated cost figures.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the project to retrieve. |
| `headers` | <code>GetProjectHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>GetProjectResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:GetProjectResponse result = check apideck->getProject(
        "proj-001",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "projects",
  "operation": "one",
  "data": {
    "id": "proj-001",
    "name": "Website Redesign",
    "customerId": "cust-001",
    "status": "active",
    "currency": "USD",
    "billedAmount": 15000.00,
    "billingType": "fixed_price",
    "updatedAt": "2024-01-20T10:00:00.000Z",
    "createdAt": "2023-10-01T00:00:00.000Z"
  }
}
```

</details>

<details>
<summary><code>deleteProject</code></summary>

Permanently removes a project from the downstream accounting platform. Deleting a project may affect the reporting of transactions that were previously associated with it; verify the project has no pending transactions before proceeding.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the project to delete. |
| `headers` | <code>DeleteProjectHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>DeleteProjectResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:DeleteProjectResponse result = check apideck->deleteProject(
        "proj-003",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "projects",
  "operation": "delete",
  "data": {
    "id": "proj-003"
  }
}
```

</details>

<details>
<summary><code>updateProject</code></summary>

Applies a partial update to an existing project using PATCH semantics. Use this to rename a project, update its status (e.g. mark as completed), or modify its customer association without replacing the full record.

**Parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique identifier of the project to update. |
| `headers` | <code>UpdateProjectHeaders</code> | Yes | Request headers including <code>x&#8209;apideck&#8209;consumer&#8209;id</code> and <code>x&#8209;apideck&#8209;app&#8209;id</code>. |
| `payload` | <code>Project</code> | Yes | Fields to update on the project. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Return type:** <code>UpdateProjectResponse</code> or <code>error</code>

**Sample code**

```ballerina
import ballerinax/apideck.accounting;

public function main() returns error? {
    accounting:Client apideck = check new ({auth: {token: "YOUR_BEARER_TOKEN"}});
    accounting:UpdateProjectResponse result = check apideck->updateProject(
        "proj-001",
        {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
        {status: "completed"}
    );
}
```

**Sample response**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "projects",
  "operation": "update",
  "data": {
    "id": "proj-001"
  }
}
```

</details>

### Departments

<details>
<summary>createDepartment</summary>

<div>

Creates a department in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateDepartmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingDepartment</code> | Yes | Details of the department to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateAccountingDepartmentResponse|error`

**Sample code:**

```ballerina
CreateAccountingDepartmentResponse result = check apideck->createDepartment(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {code: "SALES", name: "Sales"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "departments",
  "operation": "create",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>deleteDepartment</summary>

<div>

Deletes a department by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteDepartmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteAccountingDepartmentResponse|error`

**Sample code:**

```ballerina
DeleteAccountingDepartmentResponse result = check apideck->deleteDepartment(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "departments",
  "operation": "delete",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>getDepartment</summary>

<div>

Retrieves a single department by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetDepartmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingDepartmentResponse|error`

**Sample code:**

```ballerina
GetAccountingDepartmentResponse result = check apideck->getDepartment(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "departments",
  "operation": "one",
  "data": {
    "id": "12345",
    "code": "CODE-001",
    "name": "Example name",
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>listDepartments</summary>

<div>

Retrieves a paginated list of departments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListDepartmentsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>AccountingDepartmentsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingDepartmentsResponse|error`

**Sample code:**

```ballerina
GetAccountingDepartmentsResponse result = check apideck->listDepartments(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "departments",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "code": "CODE-001",
      "name": "Example name",
      "status": "active"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateDepartment</summary>

<div>

Updates an existing department by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateDepartmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingDepartment</code> | Yes | Details of the department to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateAccountingDepartmentResponse|error`

**Sample code:**

```ballerina
UpdateAccountingDepartmentResponse result = check apideck->updateDepartment(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {code: "SALES", name: "Sales"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "departments",
  "operation": "update",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

### Locations

<details>
<summary>createLocation</summary>

<div>

Creates a location in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateLocationHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingLocation</code> | Yes | Details of the location to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateAccountingLocationResponse|error`

**Sample code:**

```ballerina
CreateAccountingLocationResponse result = check apideck->createLocation(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {displayName: "Head Office", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "locations",
  "operation": "create",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>deleteLocation</summary>

<div>

Deletes a location by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteLocationHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteAccountingLocationResponse|error`

**Sample code:**

```ballerina
DeleteAccountingLocationResponse result = check apideck->deleteLocation(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "locations",
  "operation": "delete",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>getLocation</summary>

<div>

Retrieves a single location by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetLocationHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingLocationResponse|error`

**Sample code:**

```ballerina
GetAccountingLocationResponse result = check apideck->getLocation(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "locations",
  "operation": "one",
  "data": {
    "id": "12345",
    "display_name": "Example name",
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>listLocations</summary>

<div>

Retrieves a paginated list of locations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListLocationsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>AccountingLocationsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAccountingLocationsResponse|error`

**Sample code:**

```ballerina
GetAccountingLocationsResponse result = check apideck->listLocations(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "locations",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "display_name": "Example name",
      "status": "active"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateLocation</summary>

<div>

Updates an existing location by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateLocationHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>AccountingLocation</code> | Yes | Details of the location to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateAccountingLocationResponse|error`

**Sample code:**

```ballerina
UpdateAccountingLocationResponse result = check apideck->updateLocation(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {displayName: "Head Office", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "locations",
  "operation": "update",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

### Subsidiaries

<details>
<summary>createSubsidiary</summary>

<div>

Creates a subsidiary in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateSubsidiaryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Subsidiary</code> | Yes | Details of the subsidiary to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateSubsidiaryResponse|error`

**Sample code:**

```ballerina
CreateSubsidiaryResponse result = check apideck->createSubsidiary(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Apideck Europe", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "subsidiaries",
  "operation": "create",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>deleteSubsidiary</summary>

<div>

Deletes a subsidiary by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteSubsidiaryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteSubsidiaryResponse|error`

**Sample code:**

```ballerina
DeleteSubsidiaryResponse result = check apideck->deleteSubsidiary(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "subsidiaries",
  "operation": "delete",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>getSubsidiary</summary>

<div>

Retrieves a single subsidiary by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetSubsidiaryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSubsidiaryResponse|error`

**Sample code:**

```ballerina
GetSubsidiaryResponse result = check apideck->getSubsidiary(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "subsidiaries",
  "operation": "one",
  "data": {
    "id": "12345",
    "display_id": "12345",
    "status": "active"
  }
}
```

</div>
</details>

<details>
<summary>listSubsidiaries</summary>

<div>

Retrieves a paginated list of subsidiaries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListSubsidiariesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetSubsidiariesResponse|error`

**Sample code:**

```ballerina
GetSubsidiariesResponse result = check apideck->listSubsidiaries(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "subsidiaries",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "display_id": "12345",
      "status": "active"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateSubsidiary</summary>

<div>

Updates an existing subsidiary by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdateSubsidiaryHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>Subsidiary</code> | Yes | Details of the subsidiary to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdateSubsidiaryResponse|error`

**Sample code:**

```ballerina
UpdateSubsidiaryResponse result = check apideck->updateSubsidiary(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {name: "Apideck Europe", status: "active"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "subsidiaries",
  "operation": "update",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

### Purchase Orders

<details>
<summary>createPurchaseOrder</summary>

<div>

Creates a purchase order in the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreatePurchaseOrderHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>PurchaseOrder</code> | Yes | Details of the purchase order to create |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreatePurchaseOrderResponse|error`

**Sample code:**

```ballerina
CreatePurchaseOrderResponse result = check apideck->createPurchaseOrder(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {reference: "PO-1001", issuedDate: "2024-01-15", terms: "Net 30"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "purchase-orders",
  "operation": "create",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>deletePurchaseOrder</summary>

<div>

Deletes a purchase order by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeletePurchaseOrderHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeletePurchaseOrderResponse|error`

**Sample code:**

```ballerina
DeletePurchaseOrderResponse result = check apideck->deletePurchaseOrder(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "purchase-orders",
  "operation": "delete",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>getPurchaseOrder</summary>

<div>

Retrieves a single purchase order by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetPurchaseOrderHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `GetPurchaseOrderResponse|error`

**Sample code:**

```ballerina
GetPurchaseOrderResponse result = check apideck->getPurchaseOrder(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "purchase-orders",
  "operation": "one",
  "data": {
    "id": "12345",
    "notes": "example",
    "memo": "example",
    "issued_email": "example",
    "tax_method": "example",
    "reference": "example"
  }
}
```

</div>
</details>

<details>
<summary>listPurchaseOrders</summary>

<div>

Retrieves a paginated list of purchase orders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListPurchaseOrdersHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>PurchaseOrdersFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>PurchaseOrdersSort</code> | No | Apply sorting |

**Returns:** `GetPurchaseOrdersResponse|error`

**Sample code:**

```ballerina
GetPurchaseOrdersResponse result = check apideck->listPurchaseOrders(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "purchase-orders",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "notes": "example",
      "memo": "example",
      "issued_email": "example",
      "tax_method": "example",
      "reference": "example"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updatePurchaseOrder</summary>

<div>

Updates an existing purchase order by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>UpdatePurchaseOrderHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `payload` | <code>PurchaseOrder</code> | Yes | Details of the purchase order to update |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `UpdatePurchaseOrderResponse|error`

**Sample code:**

```ballerina
UpdatePurchaseOrderResponse result = check apideck->updatePurchaseOrder(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"},
    {reference: "PO-1001", issuedDate: "2024-01-15", terms: "Net 30"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "purchase-orders",
  "operation": "update",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

### Attachments

<details>
<summary>uploadAttachment</summary>

<div>

Uploads a file as an attachment to the record identified by the reference type and ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `referenceType` | <code>AttachmentReferenceType</code> | Yes | Type of the record the attachment belongs to, such as `invoice` or `bill` |
| `referenceId` | <code>Id</code> | Yes | ID of the record the attachment belongs to |
| `request` | <code>http:Request</code> | Yes | The file to upload, sent as the request body |
| `headers` | <code>UploadAttachmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `CreateAttachmentResponse|error`

**Sample code:**

```ballerina
http:Request uploadRequest = new;
uploadRequest.setTextPayload("Quarterly report");
CreateAttachmentResponse result = check apideck->uploadAttachment(
    "invoice",
    "12345",
    uploadRequest,
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "attachments",
  "operation": "create",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

<details>
<summary>listAttachments</summary>

<div>

Lists the attachments on the record identified by the reference type and ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `referenceType` | <code>AttachmentReferenceType</code> | Yes | Type of the record the attachment belongs to, such as `invoice` or `bill` |
| `referenceId` | <code>Id</code> | Yes | ID of the record the attachment belongs to |
| `headers` | <code>ListAttachmentsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAttachmentsResponse|error`

**Sample code:**

```ballerina
GetAttachmentsResponse result = check apideck->listAttachments(
    "invoice",
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "attachments",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "file_url": "example",
      "display_id": "12345",
      "parent_folder_id": "12345",
      "description": "example",
      "size": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>getAttachment</summary>

<div>

Retrieves the details of an attachment by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `referenceType` | <code>AttachmentReferenceType</code> | Yes | Type of the record the attachment belongs to, such as `invoice` or `bill` |
| `referenceId` | <code>Id</code> | Yes | ID of the record the attachment belongs to |
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetAttachmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetAttachmentResponse|error`

**Sample code:**

```ballerina
GetAttachmentResponse result = check apideck->getAttachment(
    "invoice",
    "12345",
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "attachments",
  "operation": "one",
  "data": {
    "id": "12345",
    "file_url": "example",
    "display_id": "12345",
    "parent_folder_id": "12345",
    "description": "example",
    "size": 1
  }
}
```

</div>
</details>

<details>
<summary>downloadAttachment</summary>

<div>

Downloads the content of an attachment as a binary file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `referenceType` | <code>AttachmentReferenceType</code> | Yes | Type of the record the attachment belongs to, such as `invoice` or `bill` |
| `referenceId` | <code>Id</code> | Yes | ID of the record the attachment belongs to |
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DownloadAttachmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check apideck->downloadAttachment(
    "invoice",
    "12345",
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

The response body is the file content, returned as an `http:Response`.

</div>
</details>

<details>
<summary>deleteAttachment</summary>

<div>

Deletes an attachment from the record identified by the reference type and ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `referenceType` | <code>AttachmentReferenceType</code> | Yes | Type of the record the attachment belongs to, such as `invoice` or `bill` |
| `referenceId` | <code>Id</code> | Yes | ID of the record the attachment belongs to |
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>DeleteAttachmentHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `DeleteAttachmentResponse|error`

**Sample code:**

```ballerina
DeleteAttachmentResponse result = check apideck->deleteAttachment(
    "invoice",
    "12345",
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "attachments",
  "operation": "delete",
  "data": {
    "id": "12345"
  }
}
```

</div>
</details>

### Companies

<details>
<summary>listCompanies</summary>

<div>

Lists the companies available to the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListCompaniesHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCompaniesResponse|error`

**Sample code:**

```ballerina
GetCompaniesResponse result = check apideck->listCompanies(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "companies",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "name": "Example name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCompanyInfo</summary>

<div>

Retrieves the company information for the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetCompanyInfoHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetCompanyInfoResponse|error`

**Sample code:**

```ballerina
GetCompanyInfoResponse result = check apideck->getCompanyInfo(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "company-info",
  "operation": "one",
  "data": {
    "id": "12345",
    "country": "example",
    "tracking_categories_mode": "transaction",
    "legal_name": "example",
    "company_start_date": "2024-01-15",
    "automated_sales_tax": true
  }
}
```

</div>
</details>

### Goods Receipts

<details>
<summary>listGoodsReceipts</summary>

<div>

Retrieves a paginated list of goods receipts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListGoodsReceiptsHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `cursor` | <code>string</code> | No | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response |
| `filter` | <code>GoodsReceiptsFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `limit` | <code>int</code> | No | Number of results to return. Minimum 1, Maximum 200, Default 20 Defaults to `20`. |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `sort` | <code>GoodsReceiptsSort</code> | No | Apply sorting |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetGoodsReceiptsResponse|error`

**Sample code:**

```ballerina
GetGoodsReceiptsResponse result = check apideck->listGoodsReceipts(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "goods-receipts",
  "operation": "list",
  "data": [
    {
      "id": "12345",
      "notes": "example",
      "purchase_order_id": "12345",
      "location_id": "12345",
      "reference": "example",
      "po_number": "example"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getGoodsReceipt</summary>

<div>

Retrieves a single goods receipt by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the record you are acting upon |
| `headers` | <code>GetGoodsReceiptHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetGoodsReceiptResponse|error`

**Sample code:**

```ballerina
GetGoodsReceiptResponse result = check apideck->getGoodsReceipt(
    "12345",
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "goods-receipts",
  "operation": "one",
  "data": {
    "id": "12345",
    "notes": "example",
    "purchase_order_id": "12345",
    "location_id": "12345",
    "reference": "example",
    "po_number": "example"
  }
}
```

</div>
</details>

### Financial Statements

<details>
<summary>getBalanceSheet</summary>

<div>

Retrieves the balance sheet report from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetBalanceSheetHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `filter` | <code>BalanceSheetFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |

**Returns:** `GetBalanceSheetResponse|error`

**Sample code:**

```ballerina
GetBalanceSheetResponse result = check apideck->getBalanceSheet(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "balance-sheet",
  "operation": "one",
  "data": {}
}
```

</div>
</details>

<details>
<summary>getProfitAndLoss</summary>

<div>

Retrieves the profit and loss report from the connected accounting platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetProfitAndLossHeaders</code> | Yes | Request headers including `x-apideck-consumer-id` (required), `x-apideck-app-id` (required), and `x-apideck-service-id` (optional) |
| `filter` | <code>ProfitAndLossFilter</code> | No | Apply filters |
| `pass_through` | <code>PassThroughQuery</code> | No | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads |
| `raw` | <code>boolean</code> | No | Include raw response. Mostly used for debugging purposes. Defaults to `false`. |
| `fields` | <code>string</code> | No | The 'fields' parameter allows API users to specify the fields they want to include in the API response. If this parameter is not present, the API will return all available fields. If this parameter is present, only the fields specified in the comma-separated string will be included in the response. Nested properties can also be requested by using a dot notation. <br /><br />Example: `fields=name,email,addresses.city`<br /><br />In the example above, the response will only include the fields "name", "email" and "addresses.city". If any other fields are available, they will be excluded |

**Returns:** `GetProfitAndLossResponse|error`

**Sample code:**

```ballerina
GetProfitAndLossResponse result = check apideck->getProfitAndLoss(
    {x\-apideck\-consumer\-id: "my-consumer-id", x\-apideck\-app\-id: "my-app-id"}
);
```

**Sample response:**

```json
{
  "status_code": 200,
  "status": "OK",
  "service": "quickbooks",
  "resource": "profit-and-loss",
  "operation": "one",
  "data": {
    "id": "12345",
    "end_date": "2024-01-15",
    "report_name": "example",
    "start_date": "2024-01-15",
    "customer": "example"
  }
}
```

</div>
</details>
