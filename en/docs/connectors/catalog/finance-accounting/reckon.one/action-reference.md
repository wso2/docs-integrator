---
connector: true
connector_name: "reckon.one"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Reckon One connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage accounting data in Reckon One books, including customers, suppliers, invoices, bills, banking, payroll and superannuation records. |

---

## Client

The `Client` gives access to the Reckon One API v2. Every operation works on a book, identified by its `bookId`, and takes an optional `headers` map.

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
import ballerinax/reckon.one;

configurable string accessToken = ?;
configurable string subscriptionKey = ?;
configurable string bookId = ?;

final one:Client reckon = check new ({auth: {token: accessToken}});

final map<string|string[]> authHeaders = {"Ocp-Apim-Subscription-Key": subscriptionKey};
```

Reckon One API v2 needs the subscription key on every call, so each sample below passes it in `headers`. The samples use the `reckon`, `authHeaders` and `bookId` values declared above.

### Operations

#### Address Types Operations

<details>
<summary>Get a list of address types</summary>

<div>

Gets a list of address types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>AddressTypes&#124;error</code> A list of address types for the specified book

**Sample code:**

```ballerina
one:AddressTypes addressTypes = check reckon->listAddressTypes(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "description": "Description",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contactDefault": true,
      "organisationDefault": true,
      "status": "Inactive"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new address type</summary>

<div>

Creates a new address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>AddressTypeInput</code> | Yes | Details of the new address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the address type that has been created

**Sample code:**

```ballerina
one:AddressTypeInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createAddressType(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an address type</summary>

<div>

Gets an address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `addressTypeId` | <code>string</code> | Yes | The address type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>AddressType&#124;error</code> The requested address type

**Sample code:**

```ballerina
one:AddressType addressType = check reckon->getAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "name": "Sample name",
  "description": "Description",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "contactDefault": true,
  "organisationDefault": true,
  "status": "Inactive"
}
```

</div>

</details>

<details>
<summary>Update an existing address type</summary>

<div>

Updates an existing address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `addressTypeId` | <code>string</code> | Yes | The address type's id |
| `payload` | <code>AddressTypeInput</code> | Yes | Details of the updated address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressTypeInput payload = {
    name: "Sample name"
};
check reckon->updateAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing address type</summary>

<div>

Deletes an existing address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `addressTypeId` | <code>string</code> | Yes | The address type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing address type</summary>

<div>

Updates selected fields of an existing address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `addressTypeId` | <code>string</code> | Yes | The address type's id |
| `payload` | <code>AddressTypePatch</code> | Yes | Details of the updated address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressTypePatch payload = {};
check reckon->modifyAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Financial Institutions Operations

<details>
<summary>Get a list of financial institutions</summary>

<div>

Gets a list of financial institutions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListFinancialInstitutionsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of financial institutions per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>FinancialInstitutions&#124;error</code> A list of financial institutions

**Sample code:**

```ballerina
one:FinancialInstitutions financialInstitutions = check reckon->listFinancialInstitutions(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "code": "Code",
      "sissId": 1,
      "type": "Bank",
      "recommendedOption": 1,
      "directId": 1,
      "bankSupportLink": "Bank support link",
      "isOpenBanking": true,
      "name": "Sample name",
      "isYodlee": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isDirect": true,
      "yodleeId": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a list of bank payments</summary>

<div>

Gets a list of bank payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListBankPaymentsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of bank payments per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>BankPayments&#124;error</code> A list of bank payments

**Sample code:**

```ballerina
one:BankPayments bankPayments = check reckon->listBankPayments(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "reference": "Reference",
      "payerIdentifier": 1,
      "amount": 100.0,
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "includeBalancingTransaction": true,
      "lastGeneratedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "paymentDate": "2026-01-31",
      "status": "Unprocessed"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a bank payment</summary>

<div>

Creates a bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BankPaymentInput</code> | Yes | Details of the new bank payment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the bank payment that has been created

**Sample code:**

```ballerina
one:BankPaymentInput payload = {
    reference: "Reference",
    lineItems: [{}],
    ledgerAccount: "Ledger account",
    paymentDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createBankPayment(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of payments not linked to a bank payment for a specific bank account</summary>

<div>

Gets a list of payments not linked to a bank payment for a specific bank account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `ledgerAccountId` | <code>string</code> | Yes | The bank account's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetBankPaymentsUnprocessedPaymentsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of unprocessed payments per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>BankPaymentUnprocessedPayments&#124;error</code> A list of unprocessed payments

**Sample code:**

```ballerina
one:BankPaymentUnprocessedPayments bankPaymentUnprocessedPayments = check reckon->getBankPaymentsUnprocessedPayments(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "reference": "Reference",
      "amount": 100.0,
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "payableType": "None",
      "incompleteBankAccountDetails": true
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a bank payment</summary>

<div>

Gets a bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BankPayment&#124;error</code> The requested bank payment

**Sample code:**

```ballerina
one:BankPayment bankPayment = check reckon->getBankPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "reference": "Reference",
  "payerIdentifier": 1,
  "lineItems": [
    {
      "lodgementReference": "Lodgement reference",
      "amount": 100.0,
      "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "payableType": "None"
    }
  ],
  "amount": 100.0,
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "includeBalancingTransaction": true,
  "ledgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "lastGeneratedDateTime": "2026-01-31T09:30:00Z",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentDate": "2026-01-31",
  "status": "Unprocessed"
}
```

</div>

</details>

<details>
<summary>Update an existing bank payment</summary>

<div>

Updates an existing bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `payload` | <code>BankPaymentUpdateInput</code> | Yes | Details of the updated bank payment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BankPaymentUpdateInput payload = {
    reference: "Reference",
    lineItems: [{}],
    paymentDate: "2026-01-31"
};
check reckon->updateBankPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete a bank payment</summary>

<div>

Deletes a bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteBankPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing bank payment</summary>

<div>

Updates selected fields of an existing bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `payload` | <code>BankPaymentPatchInput</code> | Yes | Details of the updated bank payment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BankPaymentPatchInput payload = {};
check reckon->modifyBankPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the line item details of a bank payment</summary>

<div>

Gets the line item details of a bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `lineItemId` | <code>string</code> | Yes | The bank payment's line item id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BankPaymentLineItem&#124;error</code> The requested bank payment line item detail

**Sample code:**

```ballerina
one:BankPaymentLineItem bankPaymentLineItem = check reckon->getBankPaymentLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "lodgementReference": "Lodgement reference",
  "entityBankAccountDetails": {
    "bankBranchNumber": "0400000000",
    "bankAccountNumber": "0400000000"
  },
  "amount": 100.0,
  "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payableType": "None",
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "entity": {
    "name": "Sample name",
    "entityTypes": {
      "isCustomer": true,
      "isEmployee": true,
      "isSupplier": true,
      "isSuperfund": true
    },
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Delete a line item of an unprocessed bank payment</summary>

<div>

Deletes a line item of an unprocessed bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `lineItemId` | <code>string</code> | Yes | The lineItem id of the bank payment to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteBankPaymentUnprocessedLine(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a bank payment's ABA file</summary>

<div>

Gets a bank payment's ABA file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the ABA file and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->getBankPaymentAbaFile(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a bank payment from a payrun</summary>

<div>

Creates a bank payment from a payrun.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book id |
| `payrunId` | <code>string</code> | Yes | The payrun id |
| `payload` | <code>BankPaymentPayrunInput</code> | Yes | The bank payment creation input |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the bank payment that has been created

**Sample code:**

```ballerina
one:BankPaymentPayrunInput payload = {};
one:IdResponse idResponse = check reckon->createBankPaymentByPayrun(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Create a line item for an unprocessed payment transaction to a bank payment</summary>

<div>

Creates a line item for an unprocessed payment transaction to a bank payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `bankPaymentId` | <code>string</code> | Yes | The bank payment's id |
| `payload` | <code>BankPaymentLineItemInput</code> | Yes | Details of the bank payment line item to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:BankPaymentLineItemInput payload = {};
one:IdResponse idResponse = check reckon->createBankPaymentUnprocessedLine(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get the list of bank payments</summary>

<div>

Gets the list of bank payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BankPaymentItemIds</code> | Yes | Details of the payments |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The obtained bank payments id

**Sample code:**

```ballerina
one:BankPaymentItemIds payload = {};
one:IdResponse idResponse = check reckon->getBankPaymentsByPayments(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Begin a bank reconciliation for a given bank account</summary>

<div>

Begins a bank reconciliation for a given bank account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BeginBankReconciliationInput</code> | Yes | The input params |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BeginBankReconciliationResponse&#124;error</code> The details of the bank reconciliation that has been started

**Sample code:**

```ballerina
one:BeginBankReconciliationInput payload = {};
one:BeginBankReconciliationResponse beginBankReconciliationResponse = check reckon->beginBankReconciliation(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "success": true,
  "userErrorCode": "User error code",
  "errorCode": 1,
  "fullMessage": "Full message",
  "reconciliationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "message": "Message"
}
```

</div>

</details>

#### Bank Reconciliation Operations

<details>
<summary>Finish a particular reconciliation of a book</summary>

<div>

Finishes a particular reconciliation of a book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `reconciliationId` | <code>string</code> | Yes | The reconciliation id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>FinishBankReconciliationQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `excludeTransactionsAfterStatementClosingDate` | <code>boolean?</code> | Determines whether transactions after statement's closing date are excluded in the reconciliation |

**Returns:** <code>error?</code> The reconciliation has been finished

**Sample code:**

```ballerina
check reckon->finishBankReconciliation(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Bills Operations

<details>
<summary>Get a list of bills</summary>

<div>

Gets a list of bills.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListBillsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of bills per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Bills&#124;error</code> A paged list of bills for the specified book

**Sample code:**

```ballerina
one:Bills bills = check reckon->listBills(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "billDiscountPercent": 100.0,
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "NonTaxed",
      "dueDate": "2026-01-31",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "reference": "Reference",
      "balance": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "billDate": "2026-01-31",
      "totalAmount": 100.0,
      "emailStatus": "Unsent",
      "billDiscountAmount": 100.0,
      "billNumber": "0400000000",
      "totalTaxAmount": 100.0,
      "status": "Unpaid"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new bill</summary>

<div>

Creates a new bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BillInput</code> | Yes | Details of the new bill |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the bill that has been created

**Sample code:**

```ballerina
one:BillInput payload = {
    lineItems: [{
        lineNumber: 1
    }],
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier",
    billDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createBill(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a bill</summary>

<div>

Gets a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetBillQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>Bill&#124;error</code> The requested bill

**Sample code:**

```ballerina
one:Bill bill = check reckon->getBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "billDiscountPercent": 100.0,
  "accountsPayableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "amountTaxStatus": "NonTaxed",
  "dueDate": "2026-01-31",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "reference": "Reference",
  "lineItems": [
    {
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "balance": 100.0,
  "supplier": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "billDate": "2026-01-31",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "billDiscountAmount": 100.0,
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "billNumber": "0400000000",
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Unpaid"
}
```

</div>

</details>

<details>
<summary>Update an existing bill</summary>

<div>

Updates an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `payload` | <code>BillPut</code> | Yes | Details of the updated bill |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BillPut payload = {
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier",
    billDate: "2026-01-31"
};
check reckon->updateBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing bill</summary>

<div>

Deletes an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing bill</summary>

<div>

Updates selected fields of an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `payload` | <code>BillPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BillPatch payload = {};
check reckon->modifyBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Download a document that is attached to a bill</summary>

<div>

Downloads a document that is attached to a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `attachmentId` | <code>string</code> | Yes | The id of the attachment to download |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the document and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->downloadBillAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an attachment of a bill</summary>

<div>

Deletes an attachment of a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteBillAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the summary details of bills</summary>

<div>

Gets the summary details of bills.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetBillsSummaryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `baseDate` | <code>string?</code> | The base date to use when checking for overdue bills |

**Returns:** <code>BillsSummary&#124;error</code> Returns the summary details of bills for the specified book

**Sample code:**

```ballerina
one:BillsSummary billsSummary = check reckon->getBillsSummary(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "totalBillCount": 1,
  "unpaidBillAmount": 100.0,
  "unpaidBillCount": 1,
  "overdueBillCount": 1,
  "overdueBillAmount": 100.0
}
```

</div>

</details>

<details>
<summary>Attach one or more documents to a bill</summary>

<div>

Attaches one or more documents to a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>AddBillAttachmentQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The name of the file when passing a single document in the body of the request |

**Returns:** <code>AddAttachmentResponses&#124;error</code> A list of document attachment responses

**Sample code:**

```ballerina
one:AddAttachmentResponses addAttachmentResponses = check reckon->addBillAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "fileName": "File name",
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": "Error",
      "url": "https://example.com/file.pdf"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an email template populated with details from the specified bill</summary>

<div>

Gets an email template populated with details from the specified bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Email&#124;error</code> The populated email template

**Sample code:**

```ballerina
one:Email email = check reckon->getBillPopulatedEmail(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "subject": "Subject",
  "documentNumber": "0400000000",
  "ccAddresses": [
    "Cc addresses"
  ],
  "bccAddresses": [
    "Bcc addresses"
  ],
  "toAddresses": [
    "To addresses"
  ],
  "body": "Body"
}
```

</div>

</details>

<details>
<summary>Email an existing bill</summary>

<div>

Emails an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `payload` | <code>EmailInput</code> | Yes | Details of the email |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the action

**Sample code:**

```ballerina
one:EmailInput payload = {
    subject: "Subject",
    body: "Body"
};
check reckon->emailBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the line item details of a bill</summary>

<div>

Gets the line item details of a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `lineId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BillLineItem&#124;error</code> A detailed line item of a bill

**Sample code:**

```ballerina
one:BillLineItem billLineItem = check reckon->getBillLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "taxIsModified": true,
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "discountPercent": 100.0,
    "price": 100.0,
    "discountAmount": 100.0
  },
  "description": "Description",
  "lineNumber": 1,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new line item within an existing bill</summary>

<div>

Creates a new line item within an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `payload` | <code>BillLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:BillLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToBill(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing bill</summary>

<div>

Updates an existing line item within an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>BillLineItemPut</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BillLineItemPut payload = {
    lineNumber: 1
};
check reckon->updateBillLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing bill line item</summary>

<div>

Deletes an existing bill line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteBillLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing bill</summary>

<div>

Updates selected fields of an existing line item within an existing bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>BillLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BillLineItemPatch payload = {};
check reckon->modifyBillLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing transaction link</summary>

<div>

Deletes an existing transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `linkId` | <code>string</code> | Yes | The id of the transaction link to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Apply an unallocated credit to a bill</summary>

<div>

Applies an unallocated credit to a bill.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `billId` | <code>string</code> | Yes | The bill's id |
| `payload` | <code>TransactionLinkInput</code> | Yes | Details of the transaction to link to |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StringIdResponse&#124;error</code> The result of the request to link the transaction

**Sample code:**

```ballerina
one:TransactionLinkInput payload = {
    transactionType: "Invoice",
    amount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:StringIdResponse stringIdResponse = check reckon->createBillTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Books Operations

<details>
<summary>Get a list of books that the current user has access to</summary>

<div>

Gets a list of books that the current user has access to.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Books&#124;error</code> A list of books

**Sample code:**

```ballerina
one:Books books = check reckon->listBooks(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "country": "Country",
      "ownership": "Owned",
      "name": "Sample name",
      "bookCreated": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasRoleAssigned": true,
      "isTrial": true,
      "ownedAsPartner": true,
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get details of the specified book</summary>

<div>

Gets details of the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Book&#124;error</code> Details of the book

**Sample code:**

```ballerina
one:Book book = check reckon->getBook(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "country": "Country",
  "ownership": "Owned",
  "name": "Sample name",
  "bookCreated": true,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "hasRoleAssigned": true,
  "isTrial": true,
  "ownedAsPartner": true,
  "status": "Active",
  "products": [
    {
      "name": "Sample name",
      "portalProductId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

#### Classifications Operations

<details>
<summary>Get a list of classifications</summary>

<div>

Gets a list of classifications.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListClassificationsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `perPage` | <code>int:Signed32?</code> | The number of classifications per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>Classifications&#124;error</code> A paged list of classifications for the specified book

**Sample code:**

```ballerina
one:Classifications classifications = check reckon->listClassifications(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "isDefault": true,
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "ancestorNames": [
        "Ancestor names"
      ],
      "name": "Sample name",
      "fullName": "Full name",
      "description": "Description",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Inactive"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new classification</summary>

<div>

Creates a new classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ClassificationInput</code> | Yes | Details of the new classification |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateClassificationQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdResponse&#124;error</code> The id of the classification that has been created

**Sample code:**

```ballerina
one:ClassificationInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createClassification(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a classification</summary>

<div>

Gets a classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `classificationId` | <code>string</code> | Yes | The classification's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Classification&#124;error</code> The requested classification

**Sample code:**

```ballerina
one:Classification classification = check reckon->getClassification(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "parentClassification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isDefault": true,
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "ancestorNames": [
    "Ancestor names"
  ],
  "name": "Sample name",
  "fullName": "Full name",
  "description": "Description",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Inactive"
}
```

</div>

</details>

<details>
<summary>Update an existing classification</summary>

<div>

Updates an existing classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `classificationId` | <code>string</code> | Yes | The classification's id |
| `payload` | <code>ClassificationInput</code> | Yes | Details of the updated classification |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateClassificationQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ClassificationInput payload = {
    name: "Sample name"
};
check reckon->updateClassification(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing classification</summary>

<div>

Deletes an existing classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `classificationId` | <code>string</code> | Yes | The classification's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteClassification(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing classification</summary>

<div>

Updates selected fields of an existing classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `classificationId` | <code>string</code> | Yes | The classification's id |
| `payload` | <code>ClassificationPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyClassificationQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ClassificationPatch payload = {};
check reckon->modifyClassification(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Contacts Operations

<details>
<summary>Get a list of contacts</summary>

<div>

Gets a list of contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListContactsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of contacts per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Contacts&#124;error</code> A paged list of contacts for the specified book

**Sample code:**

```ballerina
one:Contacts contacts = check reckon->listContacts(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "salutation": "Salutation",
      "position": "Position",
      "department": "Department",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new contact</summary>

<div>

Creates a new contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ContactInput</code> | Yes | Details of the new contact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the contact that has been created

**Sample code:**

```ballerina
one:ContactInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createContact(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a contact</summary>

<div>

Gets a contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Contact&#124;error</code> The requested contact

**Sample code:**

```ballerina
one:Contact contact = check reckon->getContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "organisation": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "salutation": "Salutation",
  "position": "Position",
  "department": "Department",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing contact</summary>

<div>

Updates an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `payload` | <code>ContactInput</code> | Yes | Details of the updated contact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ContactInput payload = {
    name: "Sample name"
};
check reckon->updateContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing contact</summary>

<div>

Deletes an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing contact</summary>

<div>

Updates selected fields of an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `payload` | <code>ContactPatch</code> | Yes | Details of the contact to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ContactPatch payload = {};
check reckon->modifyContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a contact's electronic addresses</summary>

<div>

Gets a contact's electronic addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddresses&#124;error</code> A list of contact's electronic addresses for the specified book

**Sample code:**

```ballerina
one:ElectronicAddresses electronicAddresses = check reckon->listContactElectronicAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new electronic address to an existing contact</summary>

<div>

Adds a new electronic address to an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `payload` | <code>ElectronicAddressInput</code> | Yes | Details of the electronic address to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the contact electronic address type that has been created

**Sample code:**

```ballerina
one:ElectronicAddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createContactElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a contact's electronic address</summary>

<div>

Gets a contact's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddress&#124;error</code> A contact's electronic address

**Sample code:**

```ballerina
one:ElectronicAddress electronicAddress = check reckon->getContactElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "address": "Address",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing contact electronic address</summary>

<div>

Updates an existing contact electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>UpdateElectronicAddressInput</code> | Yes | The electronic address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
one:UpdateElectronicAddressInput payload = {};
check reckon->updateContactElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing contact electronic address</summary>

<div>

Deletes an existing contact electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteContactElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing contact electronic address</summary>

<div>

Updates selected fields of an existing contact electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>ElectronicAddressPatch</code> | Yes | Details of the contact electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressPatch payload = {};
check reckon->modifyContactElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a contact's phone numbers</summary>

<div>

Gets a contact's phone numbers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumbers&#124;error</code> A list of contact's phone numbers

**Sample code:**

```ballerina
one:PhoneNumbers phoneNumbers = check reckon->listContactPhoneNumbers(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new phone number to an existing contact</summary>

<div>

Adds a new phone number to an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `payload` | <code>PhoneNumberInput</code> | Yes | Details of the phone number to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the contact phone number type that has been created

**Sample code:**

```ballerina
one:PhoneNumberInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createContactPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a contact's phone number</summary>

<div>

Gets a contact's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumber&#124;error</code> The contact's specific phone number

**Sample code:**

```ballerina
one:PhoneNumber phoneNumber = check reckon->getContactPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "number": "0400000000",
  "areaCode": "Area code",
  "extension": "Extension",
  "countryCode": "Country code",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing contact phone number</summary>

<div>

Updates an existing contact phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `payload` | <code>UpdatePhoneNumberInput</code> | Yes | Details of the phone number to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdatePhoneNumberInput payload = {};
check reckon->updateContactPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing contact phone number</summary>

<div>

Delete an existing contact phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteContactPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing contact phone number</summary>

<div>

Updates selected fields of an existing contact phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `payload` | <code>PhoneNumberPatch</code> | Yes | Details of the contact phone number to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PhoneNumberPatch payload = {};
check reckon->modifyContactPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a contact's addresses</summary>

<div>

Gets a contact's addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Addresses&#124;error</code> A list of contact's addresses for the specified book

**Sample code:**

```ballerina
one:Addresses addresses = check reckon->listContactAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new contact adress</summary>

<div>

Create a new contact adress.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `payload` | <code>AddressInput</code> | Yes | Details of the new address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id of the address that has been created

**Sample code:**

```ballerina
one:AddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createContactAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a contact's address</summary>

<div>

Get a contact's address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Address&#124;error</code> A contact's address

**Sample code:**

```ballerina
one:Address address = check reckon->getContactAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": "Country",
  "town": "Town",
  "postcode": "Postcode",
  "suburb": "Suburb",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "State",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "line3": "Line 3",
  "line2": "Line 2",
  "line1": "Line 1"
}
```

</div>

</details>

<details>
<summary>Update an existing contact address</summary>

<div>

Updates an existing contact address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>UpdateAddressInput</code> | Yes | The address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
one:UpdateAddressInput payload = {};
check reckon->updateContactAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing contact address</summary>

<div>

Deletes an existing contact address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteContactAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing contact address</summary>

<div>

Updates selected fields of an existing contact address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>AddressPatch</code> | Yes | Details of the contact address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressPatch payload = {};
check reckon->modifyContactAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

#### Countries Operations

<details>
<summary>Get a list of countries</summary>

<div>

Get a list of countries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListCountriesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of countries per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Countries&#124;error</code> A paged list of countries

**Sample code:**

```ballerina
one:Countries countries = check reckon->listCountries(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "countryCode": "Country code",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "currencyCode": "Currency code"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a country</summary>

<div>

Gets a country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `countryId` | <code>string</code> | Yes | The country's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Country&#124;error</code> The requested country

**Sample code:**

```ballerina
one:Country country = check reckon->getCountry("3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "countryCode": "Country code",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "currencyCode": "Currency code",
  "states": [
    {
      "code": "Code",
      "name": "Sample name"
    }
  ]
}
```

</div>

</details>

#### Credit Notes Operations

<details>
<summary>Get a list of credit notes</summary>

<div>

Gets a list of credit notes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListCreditNotesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of credit notes per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>CreditNotes&#124;error</code> A paged list of credit notes for the specified book

**Sample code:**

```ballerina
one:CreditNotes creditNotes = check reckon->listCreditNotes(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "creditNoteDate": "2026-01-31",
      "amountTaxStatus": "NonTaxed",
      "creditNoteNumber": "0400000000",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "reference": "Reference",
      "totalAmount": 100.0,
      "emailStatus": "Unsent",
      "balance": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalTaxAmount": 100.0,
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a credit note</summary>

<div>

Gets a credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetCreditNoteQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>CreditNote&#124;error</code> The requested credit note

**Sample code:**

```ballerina
one:CreditNote creditNote = check reckon->getCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsReceivableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "creditNoteDate": "2026-01-31",
  "amountTaxStatus": "NonTaxed",
  "creditNoteNumber": "0400000000",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "reference": "Reference",
  "lineItems": [
    {
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "balance": 100.0,
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing credit note</summary>

<div>

Updates an existing credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `payload` | <code>CreditNotePut</code> | Yes | Details of the updated credit note |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNotePut payload = {
    template: "Template",
    creditNoteDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    customer: "Customer"
};
check reckon->updateCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing credit note</summary>

<div>

Deletes an existing credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing credit note</summary>

<div>

Updates selected fields of an existing credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `payload` | <code>CreditNotePatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNotePatch payload = {};
check reckon->modifyCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new credit note</summary>

<div>

Creates a new credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>CreditNoteInput</code> | Yes | Details of the new credit note |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the credit note that has been created

**Sample code:**

```ballerina
one:CreditNoteInput payload = {
    lineItems: [{
        lineNumber: 1
    }],
    creditNoteDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    customer: "Customer"
};
one:IdResponse idResponse = check reckon->createCreditNote(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a line item from a credit note</summary>

<div>

Gets a line item from a credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CreditNoteLineItem&#124;error</code> The requested credit note line item

**Sample code:**

```ballerina
one:CreditNoteLineItem creditNoteLineItem = check reckon->getCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "taxIsModified": true,
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "price": 100.0
  },
  "description": "Description",
  "lineNumber": 1,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing credit note's line item</summary>

<div>

Updates an existing credit note's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `lineItemId` | <code>string</code> | Yes | The credit note line item's id |
| `payload` | <code>CreditNoteLineItemPut</code> | Yes | Details of the updated credit note's line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNoteLineItemPut payload = {
    lineNumber: 1
};
check reckon->updateCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing credit note line item</summary>

<div>

Deletes an existing credit note line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing credit note's line item</summary>

<div>

Updates selected fields of an existing credit note's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `lineItemId` | <code>string</code> | Yes | The credit note line item's id |
| `payload` | <code>CreditNoteLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNoteLineItemPatch payload = {};
check reckon->modifyCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new line item within an existing credit note</summary>

<div>

Creates a new line item within an existing credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `payload` | <code>CreditNoteLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:CreditNoteLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Create a new credit note transaction link</summary>

<div>

Creates a new credit note transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `payload` | <code>CreditNoteTransactionLinkInput</code> | Yes | Details of the transaction to link |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StringIdResponse&#124;error</code> The linked transaction's id

**Sample code:**

```ballerina
one:CreditNoteTransactionLinkInput payload = {
    transactionType: "Estimate",
    transactionAmount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:StringIdResponse stringIdResponse = check reckon->createCreditNoteTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Unlink an existing transaction from a credit note</summary>

<div>

Unlinks an existing transaction from a credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `linkId` | <code>string</code> | Yes | The link's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to unlink the transaction

**Sample code:**

```ballerina
check reckon->unlinkCreditNoteTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing credit note's linked transaction</summary>

<div>

Updates selected fields of an existing credit note's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `creditNoteId` | <code>string</code> | Yes | The credit note's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `payload` | <code>CreditNoteTransactionLinkPatch</code> | Yes | Details of the linked transaction to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNoteTransactionLinkPatch payload = {};
check reckon->modifyCreditNoteTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Customers Operations

<details>
<summary>Get a list of customers</summary>

<div>

Gets a list of customers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListCustomersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `perPage` | <code>int:Signed32?</code> | The number of customers per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>Customers&#124;error</code> A paged list of customers for the specified book

**Sample code:**

```ballerina
one:Customers customers = check reckon->listCustomers(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "branch": "Branch",
      "excludeFromInvoiceReminders": true,
      "balance": 100.0,
      "creditLimit": 100.0,
      "businessNumber2": "0400000000",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "businessNumber1": "0400000000",
      "isTpar": true,
      "invoiceCount": 1,
      "businessNumber": "0400000000",
      "organisationName": "Organisation name",
      "name": "Sample name",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new customer</summary>

<div>

Creates a new customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>CustomerInput</code> | Yes | Details of the new customer |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateCustomerQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdNameResponse&#124;error</code> The id of the customer that has been created

**Sample code:**

```ballerina
one:CustomerInput payload = {
    name: "Sample name"
};
one:IdNameResponse idNameResponse = check reckon->createCustomer(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a customer</summary>

<div>

Gets a customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Customer&#124;error</code> The requested customer

**Sample code:**

```ballerina
one:Customer customer = check reckon->getCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "branch": "Branch",
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "bankDetails": {
    "bankBranchNumber": "0400000000",
    "name": "Sample name",
    "bankAccountNumber": "0400000000"
  },
  "excludeFromInvoiceReminders": true,
  "balance": 100.0,
  "creditLimit": 100.0,
  "businessNumber2": "0400000000",
  "entityTypes": {
    "isCustomer": true,
    "isEmployee": true,
    "isSupplier": true,
    "isSuperfund": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "businessNumber1": "0400000000",
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isTpar": true,
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "invoiceCount": 1,
  "businessNumber": "0400000000",
  "organisationName": "Organisation name",
  "transactionPassword": {
    "password": "Password",
    "applyToStatements": true,
    "applyToInvoices": true
  },
  "name": "Sample name",
  "contacts": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing customer</summary>

<div>

Updates an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>CustomerInput</code> | Yes | Details of the updated customer |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateCustomerQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CustomerInput payload = {
    name: "Sample name"
};
check reckon->updateCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing customer</summary>

<div>

Deletes an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing customer</summary>

<div>

Updates selected fields of an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>CustomerPatch</code> | Yes | Details of the customer to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyCustomerQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CustomerPatch payload = {};
check reckon->modifyCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a customer's available credit total</summary>

<div>

Gets a customer's available credit total.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Customer&#124;error</code> The requested customer available credit

**Sample code:**

```ballerina
one:Customer customer = check reckon->getCustomerAvailableCredit(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "branch": "Branch",
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "bankDetails": {
    "bankBranchNumber": "0400000000",
    "name": "Sample name",
    "bankAccountNumber": "0400000000"
  },
  "excludeFromInvoiceReminders": true,
  "balance": 100.0,
  "creditLimit": 100.0,
  "businessNumber2": "0400000000",
  "entityTypes": {
    "isCustomer": true,
    "isEmployee": true,
    "isSupplier": true,
    "isSuperfund": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "businessNumber1": "0400000000",
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isTpar": true,
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "invoiceCount": 1,
  "businessNumber": "0400000000",
  "organisationName": "Organisation name",
  "transactionPassword": {
    "password": "Password",
    "applyToStatements": true,
    "applyToInvoices": true
  },
  "name": "Sample name",
  "contacts": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Link an existing contact to a customer</summary>

<div>

Links an existing contact to a customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `contactId` | <code>string</code> | Yes | The contact's id to be linked to the customer |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking an existing contact to a customer

**Sample code:**

```ballerina
check reckon->linkExistingContactToCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink a customer's linked contact</summary>

<div>

Unlinks a customer's linked contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `contactId` | <code>string</code> | Yes | The customer's linked contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkCustomerLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new contact and links it to the customer</summary>

<div>

Creates a new contact and links it to the customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>LinkedContactInput</code> | Yes | Details of the new contact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the contact that has been created

**Sample code:**

```ballerina
one:LinkedContactInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->addNewContactToCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a customer's linked Contact details</summary>

<div>

Gets a customer's linked Contact details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `contactId` | <code>string</code> | Yes | The contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Contact&#124;error</code> The requested customer's linked contact

**Sample code:**

```ballerina
one:Contact contact = check reckon->getCustomerLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "organisation": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "salutation": "Salutation",
  "position": "Position",
  "department": "Department",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Delete a contact from a customer</summary>

<div>

Deletes a contact from a customer

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `contactId` | <code>string</code> | Yes | The contact's id being deleted |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the delete procedure

**Sample code:**

```ballerina
check reckon->deleteContactFromCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a customer's phone numbers</summary>

<div>

Gets a customer's phone numbers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumbers&#124;error</code> The requested customer's phone numbers

**Sample code:**

```ballerina
one:PhoneNumbers phoneNumbers = check reckon->listCustomerPhoneNumbers(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new phone number to an existing customer</summary>

<div>

Adds a new phone number to an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>PhoneNumberInput</code> | Yes | The details of the phone number to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the phone number type that has been created

**Sample code:**

```ballerina
one:PhoneNumberInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createCustomerPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a customer's phone number</summary>

<div>

Get a customer's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumber&#124;error</code> The customer's specific phone number

**Sample code:**

```ballerina
one:PhoneNumber phoneNumber = check reckon->getCustomerPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "number": "0400000000",
  "areaCode": "Area code",
  "extension": "Extension",
  "countryCode": "Country code",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update a customer's phone number</summary>

<div>

Updates a customer's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The phone number type by name or id |
| `payload` | <code>UpdatePhoneNumberInput</code> | Yes | The phone number |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdatePhoneNumberInput payload = {};
check reckon->updateCustomerPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing customer phone number</summary>

<div>

Deletes an existing customer phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCustomerPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing customer phone number</summary>

<div>

Updates selected fields of an existing customer phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `payload` | <code>PhoneNumberPatch</code> | Yes | Details of the phone number to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PhoneNumberPatch payload = {};
check reckon->modifyCustomerPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a customer's addresses</summary>

<div>

Gets a customer's addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Addresses&#124;error</code> The requested customer's addresses

**Sample code:**

```ballerina
one:Addresses addresses = check reckon->listCustomerAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new address to an existing customer</summary>

<div>

Adds a new address to an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>AddressInput</code> | Yes | Details of the new address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id of the address that has been created

**Sample code:**

```ballerina
one:AddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createCustomerAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a customer's address</summary>

<div>

Gets a customer's address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Address&#124;error</code> The customer's specific address

**Sample code:**

```ballerina
one:Address address = check reckon->getCustomerAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": "Country",
  "town": "Town",
  "postcode": "Postcode",
  "suburb": "Suburb",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "State",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "line3": "Line 3",
  "line2": "Line 2",
  "line1": "Line 1"
}
```

</div>

</details>

<details>
<summary>Update a customer's address</summary>

<div>

Updates a customer's address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>UpdateAddressInput</code> | Yes | The address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateAddressInput payload = {};
check reckon->updateCustomerAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing customer address</summary>

<div>

Deletes an existing customer address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCustomerAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing customer address</summary>

<div>

Updates selected fields of an existing customer address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>AddressPatch</code> | Yes | Details of the customer's address to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressPatch payload = {};
check reckon->modifyCustomerAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a customer's electronic address</summary>

<div>

Gets a customer's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddress&#124;error</code> The customer's specific electronic address

**Sample code:**

```ballerina
one:ElectronicAddress electronicAddress = check reckon->getCustomerElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "address": "Address",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update a customer's electronic address</summary>

<div>

Updates a customer's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>UpdateElectronicAddressInput</code> | Yes | The electronic address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateElectronicAddressInput payload = {};
check reckon->updateCustomerElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing customer electronic address</summary>

<div>

Deletes an existing customer electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteCustomerElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing customer electronic address</summary>

<div>

Updates selected fields of an existing customer electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The electronic address type by name or id |
| `payload` | <code>ElectronicAddressPatch</code> | Yes | Details of the customer's electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressPatch payload = {};
check reckon->modifyCustomerElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a customer's electronic addresses</summary>

<div>

Gets a customer's electronic addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddresses&#124;error</code> The requested customer's electronic addresses

**Sample code:**

```ballerina
one:ElectronicAddresses electronicAddresses = check reckon->listCustomerElectronicAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new electronic address to an existing customer</summary>

<div>

Adds a new electronic address to an existing customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>ElectronicAddressInput</code> | Yes | The details of the electronic address to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the electronic address type that has been created

**Sample code:**

```ballerina
one:ElectronicAddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createCustomerElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a customer's custom fields</summary>

<div>

Gets a customer's custom fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValue&#124;error</code> The requested customer's custom fields

**Sample code:**

```ballerina
one:CustomFieldValue customFieldValue = check reckon->listCustomerCustomFields(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "field": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "value": "Value"
}
```

</div>

</details>

<details>
<summary>Get a customer's customer field</summary>

<div>

Gets a customer's customer field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The custom field's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValue&#124;error</code> The customer's specific custom field

**Sample code:**

```ballerina
one:CustomFieldValue customFieldValue = check reckon->getCustomerCustomField(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "field": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "value": "Value"
}
```

</div>

</details>

<details>
<summary>Update a customer's custom field</summary>

<div>

Updates a customer's custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `'type` | <code>string</code> | Yes | The custom field name or id |
| `payload` | <code>UpdateCustomFieldValueInput</code> | Yes | The custom field value |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateCustomFieldValueInput payload = {};
check reckon->updateCustomerCustomField(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Validate a customer's ABN</summary>

<div>

Validate a customer's ABN.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `payload` | <code>ValidateAbnInput</code> | Yes | The body of the request containing the ABN to validate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ValidateAbnResult&#124;error</code> Information regarding the customer's ABN and its validity

**Sample code:**

```ballerina
one:ValidateAbnInput payload = {};
one:ValidateAbnResult validateAbnResult = check reckon->validateCustomerAbn(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "effectiveTo": "Effective to",
  "tradingName": "Trading name",
  "lastVerifiedDate": "2026-01-31",
  "organisationName": "Organisation name",
  "countryCode": "Country code",
  "errorMessage": "Error message",
  "isRegisteredForTax": true,
  "effectiveFrom": "Effective from",
  "status": "Status"
}
```

</div>

</details>

#### Settings Operations

<details>
<summary>Get default super fund from the database</summary>

<div>

Get default super fund from the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>DefaultSuperfund&#124;error</code> The default super fund for the book

**Sample code:**

```ballerina
one:DefaultSuperfund defaultSuperfund = check reckon->getDefaultSuperfund(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "fund": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "fundProduct": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "signUp": {
    "submissionSent": "Submission sent",
    "message": "Message",
    "lastChecked": "Last checked",
    "status": "None"
  }
}
```

</div>

</details>

<details>
<summary>Persist the given default super fund into the database</summary>

<div>

Persists the given default super fund into the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>DefaultSuperfundInput</code> | Yes | The default super fund data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The default super fund has been saved

**Sample code:**

```ballerina
one:DefaultSuperfundInput payload = {
    fund: "Fund"
};
check reckon->upsertDefaultSuperfund(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Remove the default super fund for the given book from the database</summary>

<div>

Remove the default super fund for the given book from the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The default super fund has been removed

**Sample code:**

```ballerina
check reckon->removeDefaultSuperfund(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's general settings</summary>

<div>

Get a book's general settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BookSettings&#124;error</code> The general settings for the specified book

**Sample code:**

```ballerina
one:BookSettings bookSettings = check reckon->getSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "financialYearStartDay": 1,
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "financialYearStartMonth": 1,
  "bankDataRetrievalDays": 1,
  "industry": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "generalDetails": {
    "legalName": "Legal name",
    "branchNumber": "0400000000",
    "companyName": "Company name",
    "taxNumber": "0400000000",
    "isRegisteredEmployerOfWHM": true,
    "businessNumber": "0400000000"
  },
  "bookCreatedDateTime": "2026-01-31T09:30:00Z",
  "bookName": "Book name",
  "contactDetails": {
    "contactName": "Contact name"
  },
  "lockOffDate": "2026-01-31",
  "replyToEmailAddress": "jane@example.com",
  "showEmailSentFrom": "jane@example.com",
  "category": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "businessType": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "startDate": "2026-01-31",
  "entity": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "paymentProviders": [
    {
      "name": "Sample name",
      "isActive": true
    }
  ]
}
```

</div>

</details>

<details>
<summary>Update a book's general settings</summary>

<div>

Update a book's general settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BookSettingsInput</code> | Yes | The book's settings |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookSettingsInput payload = {
    addresses: [{}],
    bankDataRetrievalDays: 100,
    contactDetails: {
        electronicAddresses: [{}],
        phoneNumbers: [{
            'type: "Type"
        }]
    },
    startDate: "2026-01-31"
};
check reckon->replaceSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a book's settings</summary>

<div>

Updates selected fields of a book's settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BookSettingsPatch</code> | Yes | The book settings being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookSettingsPatch payload = {};
check reckon->modifySettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an address in a book's settings</summary>

<div>

Updates selected fields of an address in a book's settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `'type` | <code>string</code> | Yes | The type of address. This can either be `legal`, `physical` or the address type id |
| `payload` | <code>BookAddressPatch</code> | Yes | The address being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookAddressPatch payload = {};
check reckon->modifySettingsAddress(bookId, "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a contact phone number in a book's settings</summary>

<div>

Updates selected fields of a contact phone number in a book's settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `'type` | <code>string</code> | Yes | The type of phone number. This can either be `phone`, `mobile`, `fax` or the phone number type id |
| `payload` | <code>BookPhoneNumberPatch</code> | Yes | The phone number being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookPhoneNumberPatch payload = {};
check reckon->modifySettingsContactPhoneNumber(bookId, "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a contact electronic address in a book's settings</summary>

<div>

Updates selected fields of a contact electronic address in a book's settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `'type` | <code>string</code> | Yes | The type of electronic address. This can either be `email` or `web` |
| `payload` | <code>BookElectronicAddressPatch</code> | Yes | The electronic address being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookElectronicAddressPatch payload = {};
check reckon->modifySettingsContactElectronicAddress(bookId, "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's tax settings</summary>

<div>

Get a book's tax settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TaxSettings&#124;error</code> The tax settings for the specified book

**Sample code:**

```ballerina
one:TaxSettings taxSettings = check reckon->getTaxSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "vatSettings": {
    "flatRateScheme": "Enabled",
    "scheme": "Standard",
    "registrationNumber": "0400000000",
    "ecVatEnabled": true,
    "usePostponedVatAccounting": true,
    "registeredSinceDate": "2026-01-31",
    "periodGroup": "MarJunSepDec"
  },
  "taxRegistered": true,
  "defaultSalesTaxLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "amountTaxStatus": "Inclusive",
  "chooseAmountTaxStatus": true,
  "emailSettings": {
    "bas": {
      "emailContent": "jane@example.com",
      "includeBcc": true,
      "bccAddress": "Bcc address",
      "includeBankDetailsOnPayslip": true,
      "emailSubject": "jane@example.com",
      "includeCc": true,
      "ccAddress": "Cc address"
    }
  },
  "reportingBasis": "Accrual",
  "gstSettings": {
    "reportingPeriod": "StartsFromJan",
    "returnBasis": "CalculateGSTFromGross",
    "filingFrequency": "Monthly"
  },
  "taxAmountEditable": true,
  "defaultPurchasesTaxLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "basSettings": {
    "paygw": true,
    "ftc": true,
    "paygiPayQuarterly": true,
    "amountTaxStatus": "Unknown",
    "wet": true,
    "fbt": true,
    "reportingPeriodType": "Monthly",
    "paygiCalculateUsingIncomeTimesRate": true,
    "simplerBAS": true,
    "lct": true
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's tax settings</summary>

<div>

Updates selected fields of a book's tax settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>TaxSettingsPatch</code> | Yes | The book's tax settings being updated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:TaxSettingsPatch payload = {};
check reckon->modifyTaxSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's invoice settings</summary>

<div>

Gets a book's invoice settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InvoiceSettings&#124;error</code> The invoice settings for the specified book

**Sample code:**

```ballerina
one:InvoiceSettings invoiceSettings = check reckon->getInvoiceSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "defaultLineItemAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "nextInvoiceNumber": 1,
  "nextInvoiceNumberFormatted": "0400000000",
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  },
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "serviceDateOnInvoice": true,
  "approvalEnabled": true,
  "defaultPaymentDetails": "Default payment details"
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's invoice settings</summary>

<div>

Updates selected fields of a book's invoice settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InvoiceSettingsPatch</code> | Yes | The book's invoice settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceSettingsPatch payload = {};
check reckon->modifyInvoiceSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's estimate settings</summary>

<div>

Gets a book's estimate settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>EstimateSettings&#124;error</code> The estimate settings for the specified book

**Sample code:**

```ballerina
one:EstimateSettings estimateSettings = check reckon->getEstimateSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "paymentNotes": "Payment notes",
  "prefix": "Prefix",
  "estimateExpiryDays": 1,
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "estimatesEnabled": true,
  "termsAndConditions": "Terms and conditions"
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's estimate settings</summary>

<div>

Updates selected fields of a book's estimate settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>EstimateSettingsPatch</code> | Yes | The book's estimate settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EstimateSettingsPatch payload = {};
check reckon->modifyEstimateSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's sales order settings</summary>

<div>

Gets a book's sales order settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SalesOrderSettings&#124;error</code> The sales order settings for the specified book

**Sample code:**

```ballerina
one:SalesOrderSettings salesOrderSettings = check reckon->getSalesOrderSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "nextSalesOrderNumberFormatted": "0400000000",
  "salesOrdersEnabled": true,
  "prefix": "Prefix",
  "nextSalesOrderNumber": 1,
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's sales order settings</summary>

<div>

Updates selected fields of a book's sales order settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SalesOrderSettingsPatch</code> | Yes | The book's sales order settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SalesOrderSettingsPatch payload = {};
check reckon->modifySalesOrderSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's credit note settings</summary>

<div>

Gets a book's credit note settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CreditNoteSettings&#124;error</code> The credit note settings for the specified book

**Sample code:**

```ballerina
one:CreditNoteSettings creditNoteSettings = check reckon->getCreditNoteSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  },
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's credit note settings</summary>

<div>

Updates selected fields of a book's credit note settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>CreditNoteSettingsPatch</code> | Yes | The book's credit note settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:CreditNoteSettingsPatch payload = {};
check reckon->modifyCreditNoteSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's receipt settings</summary>

<div>

Gets a book's receipt settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ReceiptSettings&#124;error</code> The receipt settings for the specified book

**Sample code:**

```ballerina
one:ReceiptSettings receiptSettings = check reckon->getReceiptSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "defaultBankAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's receipt settings</summary>

<div>

Updates selected fields of a book's receipt settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ReceiptSettingsPatch</code> | Yes | The book's receipt settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptSettingsPatch payload = {};
check reckon->modifyReceiptSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's payroll settings</summary>

<div>

Get a book's payroll settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PayrollSettings&#124;error</code> The payroll settings for the specified book

**Sample code:**

```ballerina
one:PayrollSettings payrollSettings = check reckon->getPayrollSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "defaultAccounts": {
    "liabilityAccountForWithholdingAmounts": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "supplierForWithholdingAmounts": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "expenseAccountForCompanySuperContributions": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "expenseAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "liabilityAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "payWitholdingAmountToSupplier": true
  },
  "legalContact": {
    "firstName": "First name",
    "lastName": "Last name",
    "title": "Title"
  },
  "isAutomaticSuperPayments": true,
  "isReducingOteHoursEnabled": true,
  "isPreparingForStpV2": true,
  "automaticPayrollPayments": true,
  "payrollSetup": {
    "allowPayRatesEditInPayRuns": true,
    "copyPayItemsFromPreviousPay": true,
    "trackProjectCost": true,
    "optionalEmailPasswordProtection": true,
    "displayYTDOnPayrun": true
  },
  "superPaymentSupplier": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "defaultPayments": {
    "roundToNearest": "NoRounding",
    "expenseAccountForRounding": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "isStpV2Enabled": true,
  "defaultBankAccounts": {
    "superPaymentsBankAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "directCreditPaymentsBankAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "cashPaymentsBankAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "superPaymentClearingAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's payroll settings</summary>

<div>

Updates selected fields of a book's payroll settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PayrollSettingsPatch</code> | Yes | The book's payroll settings being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PayrollSettingsPatch payload = {};
check reckon->modifyPayrollSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a legal contact's phone number in a book's payroll settings</summary>

<div>

Updates selected fields of a legal contact's phone number in a book's payroll settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `'type` | <code>string</code> | Yes | The type of phone number. This can either be `phone` or the phone number type id |
| `payload` | <code>BookPhoneNumberPatch</code> | Yes | The phone number being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookPhoneNumberPatch payload = {};
check reckon->modifyPayrollContactPhoneNumber(bookId, "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a legal contact's electronic address in a book's payroll settings</summary>

<div>

Updates selected fields of a legal contact's electronic address in a book's payroll settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `'type` | <code>string</code> | Yes | The type of electronic address. This can either be `email` or the email type id |
| `payload` | <code>BookElectronicAddressPatch</code> | Yes | The electronic address being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BookElectronicAddressPatch payload = {};
check reckon->modifyPayrollElectronicAddress(bookId, "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's time entry settings</summary>

<div>

Get a book's time entry settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TimeEntrySettings&#124;error</code> The time entry settings for the specified book

**Sample code:**

```ballerina
one:TimeEntrySettings timeEntrySettings = check reckon->getTimeEntrySettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "setInvoiceServiceDateToTimeEntryDate": true,
  "firstDayOfWeek": "Monday",
  "transferBillableTimeAs": {
    "combineItemAndRate": true,
    "transferNotes": true,
    "transferDescriptions": true
  },
  "approvalEnabled": true
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's time entry settings</summary>

<div>

Updates selected fields of a book's time entry settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>TimeEntrySettingsPatch</code> | Yes | The book's time entry settings being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:TimeEntrySettingsPatch payload = {};
check reckon->modifyTimeEntrySettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's classification settings</summary>

<div>

Get a book's classification settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ClassificationSettings&#124;error</code> The classification settings for the specified book

**Sample code:**

```ballerina
one:ClassificationSettings classificationSettings = check reckon->getClassificationSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "classificationsEnabled": true
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's classification settings</summary>

<div>

Updates selected fields of a book's classification settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ClassificationSettingsPatch</code> | Yes | The book's classification settings being updated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ClassificationSettingsPatch payload = {};
check reckon->patchclassificationSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's banking settings</summary>

<div>

Gets a book's banking settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BankingSettings&#124;error</code> The banking settings for the specified book

**Sample code:**

```ballerina
one:BankingSettings bankingSettings = check reckon->getBankingSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "bankAccountSortPolicy": "AccountName"
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's banking settings</summary>

<div>

Updates selected fields of a book's banking settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BankingSettingsPatch</code> | Yes | The book's banking settings being updated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BankingSettingsPatch payload = {};
check reckon->modifyBankingSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's bill settings</summary>

<div>

Gets a book's bill settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BillSettings&#124;error</code> The bill settings of the book

**Sample code:**

```ballerina
one:BillSettings billSettings = check reckon->getBillSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  },
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "approvalEnabled": true
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's bill settings</summary>

<div>

Updates selected fields of a book's bill settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>BillSettingsPatch</code> | Yes | The book's bill settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:BillSettingsPatch payload = {};
check reckon->modifyBillSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's payment settings</summary>

<div>

Gets a book's payment settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PaymentSettings&#124;error</code> The payment settings of the book

**Sample code:**

```ballerina
one:PaymentSettings paymentSettings = check reckon->getPaymentSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "defaultBankAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's payment settings</summary>

<div>

Updates selected fields of a book's payment settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PaymentSettingsPatch</code> | Yes | The book's payment settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentSettingsPatch payload = {};
check reckon->modifyPaymentSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's report settings</summary>

<div>

Gets a book's report settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ReportSettings&#124;error</code> The report settings of the book

**Sample code:**

```ballerina
one:ReportSettings reportSettings = check reckon->getReportSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "reportBasis": "Accrual",
  "pdfSetup": {
    "headerText": "Header text",
    "footerText": "Footer text",
    "printDateTimeStamp": true,
    "printPageNumbers": true
  },
  "reportAgeingBasis": "TransactionDate"
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's report settings</summary>

<div>

Updates selected fields of a book's report settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ReportSettingsPatch</code> | Yes | The book's report settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReportSettingsPatch payload = {};
check reckon->modifyReportSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's payslip settings</summary>

<div>

Gets a book's payslip settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PayslipSettings&#124;error</code> The payslip settings of the book

**Sample code:**

```ballerina
one:PayslipSettings payslipSettings = check reckon->getPayslipSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's payslip settings</summary>

<div>

Updates selected fields of a book's payslip settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PayslipSettingsPatch</code> | Yes | The book's payslip settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PayslipSettingsPatch payload = {};
check reckon->modifyPayslipSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's supplier credit note settings</summary>

<div>

Gets a book's supplier credit note settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SupplierCreditNoteSettings&#124;error</code> The supplier credit note settings of the book

**Sample code:**

```ballerina
one:SupplierCreditNoteSettings supplierCreditNoteSettings = check reckon->getSupplierCreditNoteSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "prefix": "Prefix",
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's supplier credit note settings</summary>

<div>

Updates selected fields of a book's supplier credit note settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SupplierCreditNoteSettingsPatch</code> | Yes | The book's supplier credit note settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNoteSettingsPatch payload = {};
check reckon->modifySupplierCreditNoteSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's superstream settings</summary>

<div>

Gets a book's superstream settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperstreamSettings&#124;error</code> The superstream settings of the book

**Sample code:**

```ballerina
one:SuperstreamSettings superstreamSettings = check reckon->getSuperstreamSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "beamStatus": "NotSelected",
  "selectedProvider": "None"
}
```

</div>

</details>

<details>
<summary>Update book's superstream settings</summary>

<div>

Update book's superstream settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperstreamSettingsInput</code> | Yes | The book's superstream settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperstreamSettingsInput payload = {};
check reckon->submitSuperstreamSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's superstream provisining url for Beam</summary>

<div>

Gets a book's superstream provisining url for Beam.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperstreamSettings&#124;error</code> The superstream beam provisioning url setting of the book

**Sample code:**

```ballerina
one:SuperstreamSettings superstreamSettings = check reckon->getSuperstreamBeamUrlSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "beamStatus": "NotSelected",
  "selectedProvider": "None"
}
```

</div>

</details>

<details>
<summary>Process any details the user has changed in the Beam UI, whether when initially enabling Beam or when later updating any details</summary>

<div>

Processes any details the user has changed in the Beam UI, whether when initially enabling Beam or when later updating any details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `participantId` | <code>string</code> | Yes | The participant Id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BeamSyncResponse&#124;error</code> The result of the Beam data-processing

**Sample code:**

```ballerina
one:BeamSyncResponse beamSyncResponse = check reckon->syncBeamDetails(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "termsAndConditionsChanged": true,
  "r1SuperfundUpdateRequired": true,
  "r1BankAccountUpdateRequired": true
}
```

</div>

</details>

<details>
<summary>Get a book's invoice reminder template settings</summary>

<div>

Gets a book's invoice reminder template settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InvoiceReminderTemplateSettings&#124;error</code> The invoice reminder template settings of the book

**Sample code:**

```ballerina
one:InvoiceReminderTemplateSettings invoiceReminderTemplateSettings = check reckon->getInvoiceReminderTemplateSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  },
  "remindersEnabled": true
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's invoice reminder template settings</summary>

<div>

Updates selected fields of a book's invoice reminder template settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InvoiceReminderTemplateSettingsPatch</code> | Yes | The book's invoice reminder template settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceReminderTemplateSettingsPatch payload = {};
check reckon->modifyInvoiceReminderTemplateSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's expense claim settings</summary>

<div>

Gets a book's expense claim settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ExpenseClaimSettings&#124;error</code> The expense claim settings of the book

**Sample code:**

```ballerina
one:ExpenseClaimSettings expenseClaimSettings = check reckon->getExpenseClaimSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "prefix": "Prefix",
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "approvalEnabled": true,
  "transferBillableExpense": {
    "taxRate": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "incomeAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "accountOption": "UseExpenseClaimAccount",
    "markUpAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  }
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's expense claim settings</summary>

<div>

Updates selected fields of a book's expense claim settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ExpenseClaimSettingsPatch</code> | Yes | The book's expense claim settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ExpenseClaimSettingsPatch payload = {};
check reckon->modifyExpenseClaimSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's purchase order settings</summary>

<div>

Gets a book's purchase order settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PurchaseOrderSettings&#124;error</code> The purchase order settings of the book

**Sample code:**

```ballerina
one:PurchaseOrderSettings purchaseOrderSettings = check reckon->getPurchaseOrderSettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "purchaseOrderEnabled": true,
  "prefix": "Prefix",
  "emailSettings": {
    "emailContent": "jane@example.com",
    "includeBcc": true,
    "bccAddress": "Bcc address",
    "includeBankDetailsOnPayslip": true,
    "emailSubject": "jane@example.com",
    "includeCc": true,
    "ccAddress": "Cc address"
  },
  "defaultTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "approvalEnabled": true,
  "nextPurchaseOrderNumber": 1,
  "nextPurchaseOrderNumberFormatted": "0400000000"
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's purchase order settings</summary>

<div>

Updates selected fields of a book's purchase order settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PurchaseOrderSettingsPatch</code> | Yes | The book's purchase order settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderSettingsPatch payload = {};
check reckon->modifyPurchaseOrderSettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a book's inventory settings</summary>

<div>

Gets a book's inventory settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InventorySettings&#124;error</code> The inventory settings of the book

**Sample code:**

```ballerina
one:InventorySettings inventorySettings = check reckon->getInventorySettings(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "locationsAreEnabled": true,
  "allowNegativeQuantities": true,
  "inventoryIsEnabled": true
}
```

</div>

</details>

<details>
<summary>Update selected fields of a book's inventory settings</summary>

<div>

Updates selected fields of a book's inventory settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InventorySettingsPatch</code> | Yes | The book's inventory settings to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InventorySettingsPatch payload = {};
check reckon->modifyInventorySettings(bookId, payload, headers = authHeaders);
```

</div>

</details>

#### Departments Operations

<details>
<summary>Get a list of departments</summary>

<div>

Gets a list of departments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListDepartmentsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of departments per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Departments&#124;error</code> A paged list of departments for the specified book

**Sample code:**

```ballerina
one:Departments departments = check reckon->listDepartments(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "code": "Code",
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new department</summary>

<div>

Creates a new department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>DepartmentInput</code> | Yes | Details of the new department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the department that has been created

**Sample code:**

```ballerina
one:DepartmentInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createDepartment(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a department</summary>

<div>

Gets a department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Department&#124;error</code> The requested department

**Sample code:**

```ballerina
one:Department department = check reckon->getDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "code": "Code",
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "name": "Sample name",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "employees": [
    {
      "incompleteData": true,
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "managers": [
    {
      "incompleteData": true,
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing department</summary>

<div>

Updates an existing department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `payload` | <code>DepartmentInput</code> | Yes | Details of the department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:DepartmentInput payload = {
    name: "Sample name"
};
check reckon->updateDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing department</summary>

<div>

Deletes an existing department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing department</summary>

<div>

Updates selected fields of an existing department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The departments's id |
| `payload` | <code>DepartmentPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:DepartmentPatch payload = {};
check reckon->modifyDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Link a manager to a department</summary>

<div>

Links a manager to a department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `employeeId` | <code>string</code> | Yes | The manager's id to be linked to the department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking a manager to a department

**Sample code:**

```ballerina
check reckon->linkManagerToDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink a manager from a department</summary>

<div>

Unlinks a manager from a department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `employeeId` | <code>string</code> | Yes | The manager's id linked to the department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkDepartmentLinkedManager(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Link an employee to a department</summary>

<div>

Links an employee to a department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `employeeId` | <code>string</code> | Yes | The employees id to be linked to the department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking an employee to a department

**Sample code:**

```ballerina
check reckon->linkEmployeeToDepartment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink an employee from a department</summary>

<div>

Unlinks an employee from a department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `departmentId` | <code>string</code> | Yes | The department's id |
| `employeeId` | <code>string</code> | Yes | The employees id linked to the department |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkDepartmentLinkedEmployee(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Electronic Address Types Operations

<details>
<summary>Get a list of electronic address types</summary>

<div>

Gets a list of electronic address types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddressTypes&#124;error</code> A list of electronic address types for the specified book

**Sample code:**

```ballerina
one:ElectronicAddressTypes electronicAddressTypes = check reckon->listElectronicAddressTypes(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "description": "Description",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contactDefault": true,
      "organisationDefault": true,
      "status": "Inactive"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new electronic address type</summary>

<div>

Creates a new electronic address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ElectronicAddressTypeInput</code> | Yes | Details of the new electronic address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the electronic address type that has been created

**Sample code:**

```ballerina
one:ElectronicAddressTypeInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createElectronicAddressType(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an electronic address type</summary>

<div>

Gets an electronic address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `electronicAddressTypeId` | <code>string</code> | Yes | The electronic address type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddressType&#124;error</code> The requested electronic address type

**Sample code:**

```ballerina
one:ElectronicAddressType electronicAddressType = check reckon->getElectronicAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "name": "Sample name",
  "description": "Description",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "contactDefault": true,
  "organisationDefault": true,
  "status": "Inactive"
}
```

</div>

</details>

<details>
<summary>Update an existing electronic address type</summary>

<div>

Updates an existing electronic address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `electronicAddressTypeId` | <code>string</code> | Yes | The electronic address type's id |
| `payload` | <code>ElectronicAddressTypeInput</code> | Yes | Details of the updated electronic address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressTypeInput payload = {
    name: "Sample name"
};
check reckon->updateElectronicAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing electronic address type</summary>

<div>

Deletes an existing electronic address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `electronicAddressTypeId` | <code>string</code> | Yes | The electronic address type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteElectronicAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing electronic address type</summary>

<div>

Updates selected fields of an existing electronic address type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `electronicAddressTypeId` | <code>string</code> | Yes | The electronic address type's id |
| `payload` | <code>ElectronicAddressTypePatch</code> | Yes | Details of the updated electronic address type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressTypePatch payload = {};
check reckon->modifyElectronicAddressType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Employees Operations

<details>
<summary>Get a list of employees</summary>

<div>

Gets a list of employees.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListEmployeesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of employees per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Employees&#124;error</code> A paged list of employees for the specified book

**Sample code:**

```ballerina
one:Employees employees = check reckon->listEmployees(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "firstName": "First name",
      "surname": "Surname",
      "name": "Sample name",
      "businessNumber2": "0400000000",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "businessNumber1": "0400000000",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new employee</summary>

<div>

Creates a new employee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>EmployeeInput</code> | Yes | Details of the new employee |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the employee that has been created

**Sample code:**

```ballerina
one:EmployeeInput payload = {
    firstName: "First name",
    surname: "Surname",
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createEmployee(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an employee</summary>

<div>

Gets an employee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `employeeId` | <code>string</code> | Yes | The employee's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Employee&#124;error</code> The requested contact

**Sample code:**

```ballerina
one:Employee employee = check reckon->getEmployee(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "otherEntityTypes": [
    {
      "isCustomer": true,
      "isEmployee": true,
      "isSupplier": true,
      "isSuperfund": true
    }
  ],
  "firstName": "First name",
  "surname": "Surname",
  "name": "Sample name",
  "businessNumber2": "0400000000",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "businessNumber1": "0400000000",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing employee</summary>

<div>

Updates an existing employee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `employeeId` | <code>string</code> | Yes | The employee's id |
| `payload` | <code>EmployeeInput</code> | Yes | Details of the updated employee |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EmployeeInput payload = {
    firstName: "First name",
    surname: "Surname",
    name: "Sample name"
};
check reckon->updateEmployee(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing employee</summary>

<div>

Deletes an existing employee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `employeeId` | <code>string</code> | Yes | The employee's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteEmployee(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing employee</summary>

<div>

Updates selected fields of an existing employee.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `employeeId` | <code>string</code> | Yes | The employee's id |
| `payload` | <code>EmployeePatch</code> | Yes | Details of the employee to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EmployeePatch payload = {};
check reckon->modifyEmployee(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Enterprise Agreements Operations

<details>
<summary>Get a list of enterprise agreements for the specified book</summary>

<div>

Gets a list of enterprise agreements for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListEnterpriseAgreementsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of enterprise agreements per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>EnterpriseAgreements&#124;error</code> A list of enterprise agreements for the specified book

**Sample code:**

```ballerina
one:EnterpriseAgreements enterpriseAgreements = check reckon->listEnterpriseAgreements(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Persist the given enterprise agreement into the database</summary>

<div>

Persists the given enterprise agreement into the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>EnterpriseAgreementInput</code> | Yes | The enterprise agreement data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the enterprise agreement that was persisted into the database

**Sample code:**

```ballerina
one:EnterpriseAgreementInput payload = {};
one:IdResponse idResponse = check reckon->createEnterpriseAgreement(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an enterprise agreement</summary>

<div>

Gets an enterprise agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `enterpriseAgreementId` | <code>string</code> | Yes | The enterprise agreement's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>EnterpriseAgreement&#124;error</code> The requested enterprise agreement

**Sample code:**

```ballerina
one:EnterpriseAgreement enterpriseAgreement = check reckon->getEnterpriseAgreement(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "classifications": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update the given enterprise agreement into the database</summary>

<div>

Update the given enterprise agreement into the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book id |
| `enterpriseAgreementId` | <code>string</code> | Yes | The enterprise agreement id |
| `payload` | <code>EnterpriseAgreementPut</code> | Yes | The enterprise agreement updated input |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EnterpriseAgreementPut payload = {};
check reckon->updateEnterpriseAgreement(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete the given enterprise agreement out of the database</summary>

<div>

Deletes the given enterprise agreement out of the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `enterpriseAgreementId` | <code>string</code> | Yes | The enterprise agreement's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteEnterpriseAgreement(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Entities Operations

<details>
<summary>Get a list of entities</summary>

<div>

Get a list of entities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListEntitiesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of entities per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Entities&#124;error</code> A paged list of entities

**Sample code:**

```ballerina
one:Entities entities = check reckon->listEntities(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "defaultStartMonth": 1,
      "description": "Description",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasIndustryType": true,
      "entityNameLabel": "Entity name label",
      "defaultStartDay": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an entity</summary>

<div>

Gets an entity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityId` | <code>string</code> | Yes | The entity's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Entity&#124;error</code> The requested entity

**Sample code:**

```ballerina
one:Entity entity = check reckon->getEntity("3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "defaultStartMonth": 1,
  "country": {
    "code": "Code",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "description": "Description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "hasIndustryType": true,
  "entityNameLabel": "Entity name label",
  "defaultStartDay": 1
}
```

</div>

</details>

#### Estimates Operations

<details>
<summary>Get a list of estimates</summary>

<div>

Gets a list of estimates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListEstimatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of estimates per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Estimates&#124;error</code> A paged list of estimates for the specified book

**Sample code:**

```ballerina
one:Estimates estimates = check reckon->listEstimates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "estimateNumber": "0400000000",
      "amountTaxStatus": "NonTaxed",
      "estimateExpiryDate": "2026-01-31",
      "termsAndConditions": "Terms and conditions",
      "reference": "Reference",
      "totalAmount": 100.0,
      "paymentNotes": "Payment notes",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalTaxAmount": 100.0,
      "estimateDate": "2026-01-31",
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new estimate</summary>

<div>

Creates a new estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>EstimateInput</code> | Yes | Details of the new estimate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the estimate that has been created

**Sample code:**

```ballerina
one:EstimateInput payload = {
    template: "Template",
    lineItems: [{
        itemDetails: {},
        lineNumber: 1
    }],
    amountTaxStatus: "NonTaxed",
    customer: "Customer",
    estimateDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createEstimate(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an estimate</summary>

<div>

Gets an estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetEstimateQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>Estimate&#124;error</code> The requested estimate

**Sample code:**

```ballerina
one:Estimate estimate = check reckon->getEstimate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "estimateNumber": "0400000000",
  "amountTaxStatus": "NonTaxed",
  "estimateExpiryDate": "2026-01-31",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "termsAndConditions": "Terms and conditions",
  "reference": "Reference",
  "lineItems": [
    {
      "amount": 100.0,
      "markupPercent": 100.0,
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lineNumber": 1,
      "markupAmount": 100.0,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "paymentNotes": "Payment notes",
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "estimateDate": "2026-01-31",
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing estimate</summary>

<div>

Updates an existing estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `payload` | <code>EstimatePut</code> | Yes | Details of the updated estimate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EstimatePut payload = {
    template: "Template",
    lineItems: [{
        itemDetails: {},
        lineNumber: 1
    }],
    amountTaxStatus: "NonTaxed",
    customer: "Customer",
    estimateDate: "2026-01-31"
};
check reckon->updateEstimate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing estimate</summary>

<div>

Deletes an existing estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteEstimate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing estimate</summary>

<div>

Updates selected fields of an existing estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `payload` | <code>EstimatePatch</code> | Yes | Details of the updated estimate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:EstimatePatch payload = {};
check reckon->modifyEstimate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get an estimate after converting it to an invoice</summary>

<div>

Gets an estimate after converting it to an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Invoice&#124;error</code> The requested estimate

**Sample code:**

```ballerina
one:Invoice invoice = check reckon->getEstimateAsInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsReceivableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "amountTaxStatus": "NonTaxed",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "dueDate": "2026-01-31",
  "includeInInvoiceReminders": true,
  "createdDateTime": "2026-01-31T09:30:00Z",
  "invoiceDiscountPercent": 100.0,
  "reference": "Reference",
  "lineItems": [
    {
      "serviceDate": "2026-01-31",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "parentLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isFullWidthDescription": true,
      "rowType": "Data",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "balance": 100.0,
  "lastReminderSentDate": "2026-01-31",
  "invoiceNumber": "0400000000",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentDetails": "Payment details",
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "recurringTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "invoiceDiscountAmount": 100.0,
  "invoiceDate": "2026-01-31",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "purchaseOrderNumber": "0400000000",
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "reminderStatus": "Reminder status",
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Get an email template populated with details from the specified estimate</summary>

<div>

Gets an email template populated with details from the specified estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Email&#124;error</code> The populated email template

**Sample code:**

```ballerina
one:Email email = check reckon->getEstimatePopulatedEmail(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "subject": "Subject",
  "documentNumber": "0400000000",
  "ccAddresses": [
    "Cc addresses"
  ],
  "bccAddresses": [
    "Bcc addresses"
  ],
  "toAddresses": [
    "To addresses"
  ],
  "body": "Body"
}
```

</div>

</details>

<details>
<summary>Email an existing estimate</summary>

<div>

Emails an existing estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `payload` | <code>EmailInput</code> | Yes | Details of the email |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the action

**Sample code:**

```ballerina
one:EmailInput payload = {
    subject: "Subject",
    body: "Body"
};
check reckon->emailEstimate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get an existing estimate's linked transaction</summary>

<div>

Gets an existing estimate's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TransactionLink&#124;error</code> The linked transaction

**Sample code:**

```ballerina
one:TransactionLink transactionLink = check reckon->getEstimateTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "transactionType": "Estimate",
  "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionReference": "Transaction reference",
  "transactionNumber": "0400000000",
  "transactionAmount": 100.0,
  "href": "Href",
  "transactionDate": "2026-01-31",
  "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a line item from an estimate</summary>

<div>

Gets a line item from an estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `estimateId` | <code>string</code> | Yes | The estimate's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>EstimateLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:EstimateLineItem estimateLineItem = check reckon->getEstimateLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "amount": 100.0,
  "markupPercent": 100.0,
  "taxIsModified": true,
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "itemAmount": 100.0,
    "price": 100.0,
    "description": "Description"
  },
  "lineNumber": 1,
  "markupAmount": 100.0,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

#### Expense Claims Operations

<details>
<summary>Get a list of expense claims</summary>

<div>

Gets a list of expense claims.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListExpenseClaimsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of expense claims per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>ExpenseClaims&#124;error</code> A paged list of expense claims for the specified book

**Sample code:**

```ballerina
one:ExpenseClaims expenseClaims = check reckon->listExpenseClaims(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "amountTaxStatus": "NonTaxed",
      "reference": "Reference",
      "totalAmount": 100.0,
      "balance": 100.0,
      "claimDate": "2026-01-31",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalTaxAmount": 100.0,
      "claimNumber": "0400000000",
      "declineReason": "Decline reason",
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new expense claim</summary>

<div>

Creates a new expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ExpenseClaimInput</code> | Yes | Details of the new expense claim |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the expense claim that has been created

**Sample code:**

```ballerina
one:ExpenseClaimInput payload = {
    claimDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    employee: "Employee"
};
one:IdResponse idResponse = check reckon->createExpenseClaim(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an expense claim</summary>

<div>

Gets an expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetExpenseClaimQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>ExpenseClaim&#124;error</code> The requested expense claim

**Sample code:**

```ballerina
one:ExpenseClaim expenseClaim = check reckon->getExpenseClaim(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "notes": "Notes",
  "amountTaxStatus": "NonTaxed",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "employee": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "reference": "Reference",
  "lineItems": [
    {
      "date": "2026-01-31",
      "notes": "Notes",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "billableStatus": "Unbillable",
      "isBillable": true,
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "balance": 100.0,
  "claimDate": "2026-01-31",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "claimNumber": "0400000000",
  "declineReason": "Decline reason",
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing expense claim</summary>

<div>

Updates an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `payload` | <code>ExpenseClaimPut</code> | Yes | Details of the updated expense claim |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ExpenseClaimPut payload = {
    claimDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    employee: "Employee"
};
check reckon->updateExpensClaim(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing expense claim</summary>

<div>

Deletes an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteExpenseClaim(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing expense claim</summary>

<div>

Updates selected fields of an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `payload` | <code>ExpenseClaimPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ExpenseClaimPatch payload = {};
check reckon->modifyExpenseClaim(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new line item within an existing expense claim</summary>

<div>

Creates a new line item within an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `payload` | <code>ExpenseClaimLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:ExpenseClaimLineItemInput payload = {
    date: "2026-01-31",
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToExpenseClaim(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing expense claim</summary>

<div>

Updates an existing line item within an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>ExpenseClaimLineItemPut</code> | Yes | Details of the updated line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ExpenseClaimLineItemPut payload = {
    date: "2026-01-31",
    lineNumber: 1
};
check reckon->updateExpenseClaimLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing expense claim line item</summary>

<div>

Deletes an existing expense claim line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteExpenseClaimLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing expense claim</summary>

<div>

Updates selected fields of an existing line item within an existing expense claim.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>ExpenseClaimLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ExpenseClaimLineItemPatch payload = {};
check reckon->modifyExpenseClaimLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Download a document that is attached to an expense claim line item</summary>

<div>

Downloads a document that is attached to an expense claim line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `attachmentId` | <code>string</code> | Yes | The id of the attachment to download |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the document and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->downloadExpenseClaimAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an attachment</summary>

<div>

Deletes an attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to delete the document from |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Attach one or more documents to an expense claim line item</summary>

<div>

Attaches one or more documents to an expense claim line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `expenseClaimId` | <code>string</code> | Yes | The expense claim's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to attach the document(s) to |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>AddExpenseClaimAttachmentQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The name of the file when passing a single document in the body of the request |

**Returns:** <code>AddAttachmentResponses&#124;error</code> A list of document attachment responses

**Sample code:**

```ballerina
one:AddAttachmentResponses addAttachmentResponses = check reckon->addExpenseClaimAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "fileName": "File name",
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": "Error",
      "url": "https://example.com/file.pdf"
    }
  ]
}
```

</div>

</details>

#### Heartbeat Operations

<details>
<summary>Reckon One API heartbeat</summary>

<div>

Reckon One API heartbeat.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>HeartbeatStatus&#124;error</code> The status of the API

**Sample code:**

```ballerina
one:HeartbeatStatus heartbeatStatus = check reckon->getHeartbeat(headers = authHeaders);
```

**Sample response:**

```json
{
  "environment": "Environment",
  "gitVersion": {
    "authorDate": "2026-01-31",
    "committerDate": "2026-01-31",
    "branch": "Branch",
    "commitHash": "Commit hash"
  },
  "description": "Description",
  "version": "Version",
  "status": "Status"
}
```

</div>

</details>

<details>
<summary>Trigger a test error to verify error handling</summary>

<div>

Triggers a test error to verify error handling.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>byte[]&#124;error</code> Confirmation that the test error request was processed

**Sample code:**

```ballerina
byte[] content = check reckon->throwError(headers = authHeaders);
```

</div>

</details>

<details>
<summary>Write a test log entry to verify logging</summary>

<div>

Writes a test log entry to verify logging.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>byte[]&#124;error</code> Confirmation that the test log entry was written

**Sample code:**

```ballerina
byte[] content = check reckon->logTest(headers = authHeaders);
```

</div>

</details>

#### Industries Operations

<details>
<summary>Get a list of industries</summary>

<div>

Get a list of industries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListIndustriesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of industries per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Industries&#124;error</code> A paged list of industries

**Sample code:**

```ballerina
one:Industries industries = check reckon->listIndustries(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an industry</summary>

<div>

Gets an industry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `industryId` | <code>string</code> | Yes | The industry's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Industry&#124;error</code> The requested industry

**Sample code:**

```ballerina
one:Industry industry = check reckon->getIndustry("3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": {
    "code": "Code",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of an industry's categories</summary>

<div>

Gets a list of an industry's categories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `industryId` | <code>string</code> | Yes | The industry's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListIndustryCategoriesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of industry categories per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Categories&#124;error</code> A paged list of an industry's categories

**Sample code:**

```ballerina
one:Categories categories = check reckon->listIndustryCategories("3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an industry's category</summary>

<div>

Gets an industry's category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `industryId` | <code>string</code> | Yes | The industry's id |
| `categoryId` | <code>string</code> | Yes | The industry category's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Category&#124;error</code> The requested industry category

**Sample code:**

```ballerina
one:Category category = check reckon->getIndustryCategory("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of an industry category's business types</summary>

<div>

Gets a list of an industry category's business types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `industryId` | <code>string</code> | Yes | The industry's id |
| `categoryId` | <code>string</code> | Yes | The industry category's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListIndustryCategoryBusinessTypesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of industry category's business types per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>BusinessTypes&#124;error</code> A paged list of an industry category's business types

**Sample code:**

```ballerina
one:BusinessTypes businessTypes = check reckon->listIndustryCategoryBusinessTypes("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "anzsicCode": "Anzsic code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an industry category's business type</summary>

<div>

Gets an industry category's business type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `industryId` | <code>string</code> | Yes | The industry's id |
| `categoryId` | <code>string</code> | Yes | The industry category's id |
| `businessTypeId` | <code>string</code> | Yes | The business type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BusinessType&#124;error</code> The requested industry category's business type

**Sample code:**

```ballerina
one:BusinessType businessType = check reckon->getIndustryCategoryBusinessType("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": {
    "code": "Code",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "name": "Sample name",
  "anzsicCode": "Anzsic code",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Business Types Operations

<details>
<summary>Get a list of business types</summary>

<div>

Gets a list of business types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListBusinessTypesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of business types per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>BusinessTypes&#124;error</code> A list of business types

**Sample code:**

```ballerina
one:BusinessTypes businessTypes = check reckon->listBusinessTypes(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "anzsicCode": "Anzsic code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

#### Invoice Reminder Templates Operations

<details>
<summary>Get a list of invoice reminder templates</summary>

<div>

Gets a list of invoice reminder templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The unique identifier of the book |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListInvoiceReminderTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of items per page. Defaults to 0, which uses the default page size |
| `page` | <code>int:Signed32</code> | The page number to retrieve. Defaults to 1 |

**Returns:** <code>InvoiceReminderTemplates&#124;error</code> A paged list of invoice reminder templates for the specified book

**Sample code:**

```ballerina
one:InvoiceReminderTemplates invoiceReminderTemplates = check reckon->listInvoiceReminderTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "subject": "Subject",
      "includeBcc": true,
      "bccAddress": "Bcc address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "body": "Body",
      "daysToRemindAfter": 1,
      "includeCc": true,
      "ccAddress": "Cc address"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new invoice reminder template</summary>

<div>

Creates a new invoice reminder template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InvoiceReminderTemplateInput</code> | Yes | Details with which the invoice reminder template is to be updated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The id of the invoice reminder template that has been created

**Sample code:**

```ballerina
one:InvoiceReminderTemplateInput payload = {};
check reckon->createInvoicesReminderTemplate(bookId, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a particular invoice reminder template</summary>

<div>

Gets a particular invoice reminder template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The unique identifier of the book |
| `templateId` | <code>string</code> | Yes | The unique identifier of the invoice reminder template |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InvoiceReminderTemplate&#124;error</code> The requested invoice reminder template

**Sample code:**

```ballerina
one:InvoiceReminderTemplate invoiceReminderTemplate = check reckon->getInvoiceReminderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "subject": "Subject",
  "includeBcc": true,
  "bccAddress": "Bcc address",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "body": "Body",
  "daysToRemindAfter": 1,
  "includeCc": true,
  "ccAddress": "Cc address"
}
```

</div>

</details>

<details>
<summary>Update an invoice reminder template</summary>

<div>

Updates an invoice reminder template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The id for the reminder template |
| `payload` | <code>InvoiceReminderTemplateInput</code> | Yes | Details to update the invoice reminder template with |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceReminderTemplateInput payload = {};
check reckon->updateInvoicesReminderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete the given invoice reminder template out of the database</summary>

<div>

Deletes the given invoice reminder template out of the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The invoice reminder template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteInvoiceReminderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update parts of an invoice reminder template</summary>

<div>

Updates parts of an invoice reminder template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The invoice reminder template id |
| `payload` | <code>InvoiceReminderTemplatePatch</code> | Yes | Details with which the invoice reminder template is to be updated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> No contents

**Sample code:**

```ballerina
one:InvoiceReminderTemplatePatch payload = {};
check reckon->modifyInvoicesReminderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Invoices Operations

<details>
<summary>Get a list of invoices</summary>

<div>

Gets a list of invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListInvoicesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of invoices per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Invoices&#124;error</code> A paged list of invoices for the specified book

**Sample code:**

```ballerina
one:Invoices invoices = check reckon->listInvoices(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "NonTaxed",
      "dueDate": "2026-01-31",
      "includeInInvoiceReminders": true,
      "createdDateTime": "2026-01-31T09:30:00Z",
      "invoiceDiscountPercent": 100.0,
      "reference": "Reference",
      "balance": 100.0,
      "lastReminderSentDate": "2026-01-31",
      "invoiceNumber": "0400000000",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "paymentDetails": "Payment details",
      "invoiceDiscountAmount": 100.0,
      "invoiceDate": "2026-01-31",
      "totalAmount": 100.0,
      "emailStatus": "Unsent",
      "purchaseOrderNumber": "0400000000",
      "reminderStatus": "Reminder status",
      "totalTaxAmount": 100.0,
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new invoice</summary>

<div>

Creates a new invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InvoiceInput</code> | Yes | Details of the new invoice |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateInvoiceQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>IdResponse&#124;error</code> The id of the invoice that has been created

**Sample code:**

```ballerina
one:InvoiceInput payload = {
    amountTaxStatus: "NonTaxed",
    invoiceDate: "2026-01-31",
    lineItems: [{
        lineNumber: 1
    }],
    customer: "Customer"
};
one:IdResponse idResponse = check reckon->createInvoice(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an invoice</summary>

<div>

Gets an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetInvoiceQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>Invoice&#124;error</code> The requested invoice

**Sample code:**

```ballerina
one:Invoice invoice = check reckon->getInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsReceivableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "amountTaxStatus": "NonTaxed",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "dueDate": "2026-01-31",
  "includeInInvoiceReminders": true,
  "createdDateTime": "2026-01-31T09:30:00Z",
  "invoiceDiscountPercent": 100.0,
  "reference": "Reference",
  "lineItems": [
    {
      "serviceDate": "2026-01-31",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "parentLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isFullWidthDescription": true,
      "rowType": "Data",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "balance": 100.0,
  "lastReminderSentDate": "2026-01-31",
  "invoiceNumber": "0400000000",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentDetails": "Payment details",
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "recurringTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "invoiceDiscountAmount": 100.0,
  "invoiceDate": "2026-01-31",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "purchaseOrderNumber": "0400000000",
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "reminderStatus": "Reminder status",
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing invoice</summary>

<div>

Updates an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `payload` | <code>InvoicePut</code> | Yes | Details of the updated invoice |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateInvoiceQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoicePut payload = {
    template: "Template",
    amountTaxStatus: "NonTaxed",
    invoiceDate: "2026-01-31",
    lineItems: [{
        lineNumber: 1
    }],
    customer: "Customer"
};
check reckon->updateInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing invoice</summary>

<div>

Deletes an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing invoice</summary>

<div>

Updates selected fields of an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `payload` | <code>InvoicePatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyInvoiceQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoicePatch payload = {};
check reckon->modifyInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a summary of a book's invoices</summary>

<div>

Gets a summary of a book's invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetInvoiceSummaryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `baseDate` | <code>string?</code> | The base date to use when checking for overdue invoices |

**Returns:** <code>InvoicesSummary&#124;error</code> A summary of a book's invoices

**Sample code:**

```ballerina
one:InvoicesSummary invoicesSummary = check reckon->getInvoiceSummary(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "overdueInvoiceCount": 1,
  "unpaidInvoiceAmount": 100.0,
  "totalInvoiceAmount": 100.0,
  "overdueInvoiceAmount": 100.0,
  "unpaidInvoiceCount": 1,
  "totalInvoiceCount": 1
}
```

</div>

</details>

<details>
<summary>Get a summary of a book's invoices for a given customer</summary>

<div>

Gets a summary of a book's invoices for a given customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer id to filter on |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetCustomerInvoiceSummaryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `baseDate` | <code>string?</code> | The base date to use when checking for overdue invoices |

**Returns:** <code>InvoicesSummary&#124;error</code> A summary of a book's invoices for a given customer

**Sample code:**

```ballerina
one:InvoicesSummary invoicesSummary = check reckon->getCustomerInvoiceSummary(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "overdueInvoiceCount": 1,
  "unpaidInvoiceAmount": 100.0,
  "totalInvoiceAmount": 100.0,
  "overdueInvoiceAmount": 100.0,
  "unpaidInvoiceCount": 1,
  "totalInvoiceCount": 1
}
```

</div>

</details>

<details>
<summary>Create a new invoice from an estimate</summary>

<div>

Creates a new invoice from an estimate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>InvoiceConvertFromInput</code> | Yes | Details to convert into an invoice |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ConvertInvoiceFromQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>IdResponse&#124;error</code> The id of the invoice that has been created

**Sample code:**

```ballerina
one:InvoiceConvertFromInput payload = {
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'type: "Estimate"
};
one:IdResponse idResponse = check reckon->convertInvoiceFrom(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Unlink an existing transaction from an invoice</summary>

<div>

Unlinks an existing transaction from an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `linkId` | <code>string</code> | Yes | The link's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to unlink the transaction

**Sample code:**

```ballerina
check reckon->unlinkInvoiceTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Apply an unallocated credit to an invoice</summary>

<div>

Applies an unallocated credit to an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `payload` | <code>TransactionLinkInput</code> | Yes | Details of the transaction to link to |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The result of the request to link the transaction

**Sample code:**

```ballerina
one:TransactionLinkInput payload = {
    transactionType: "Invoice",
    amount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:IdResponse idResponse = check reckon->createInvoiceTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an email template populated with details from the specified invoice</summary>

<div>

Gets an email template populated with details from the specified invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Email&#124;error</code> The populated email template

**Sample code:**

```ballerina
one:Email email = check reckon->getInvoicePopulatedEmail(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "subject": "Subject",
  "documentNumber": "0400000000",
  "ccAddresses": [
    "Cc addresses"
  ],
  "bccAddresses": [
    "Bcc addresses"
  ],
  "toAddresses": [
    "To addresses"
  ],
  "body": "Body"
}
```

</div>

</details>

<details>
<summary>Email an existing invoice</summary>

<div>

Emails an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `payload` | <code>EmailInput</code> | Yes | Details of the email |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The invoice email has been sent

**Sample code:**

```ballerina
one:EmailInput payload = {
    subject: "Subject",
    body: "Body"
};
check reckon->emailInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Mark an existing invoice as sent</summary>

<div>

Marks an existing invoice as sent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to mark the invoice as sent

**Sample code:**

```ballerina
check reckon->markInvoiceEmailAsSent(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Mark an existing invoice as unsent</summary>

<div>

Marks an existing invoice as unsent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to mark the invoice as unsent

**Sample code:**

```ballerina
check reckon->markInvoiceEmailAsUnsent(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the last invoice created for a customer</summary>

<div>

Gets the last invoice created for a customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `customerId` | <code>string</code> | Yes | The customer's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Invoice&#124;error</code> The last invoice created for the customer

**Sample code:**

```ballerina
one:Invoice invoice = check reckon->getLastInvoiceForCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsReceivableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "amountTaxStatus": "NonTaxed",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "dueDate": "2026-01-31",
  "includeInInvoiceReminders": true,
  "createdDateTime": "2026-01-31T09:30:00Z",
  "invoiceDiscountPercent": 100.0,
  "reference": "Reference",
  "lineItems": [
    {
      "serviceDate": "2026-01-31",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "parentLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isFullWidthDescription": true,
      "rowType": "Data",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "balance": 100.0,
  "lastReminderSentDate": "2026-01-31",
  "invoiceNumber": "0400000000",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentDetails": "Payment details",
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "recurringTemplate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "invoiceDiscountAmount": 100.0,
  "invoiceDate": "2026-01-31",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "purchaseOrderNumber": "0400000000",
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "reminderStatus": "Reminder status",
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Download a document that is attached to a invoice</summary>

<div>

Downloads a document that is attached to a invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `attachmentId` | <code>string</code> | Yes | The id of the attachment to download |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the document and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->downloadInvoiceAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an attachment for an existing invoice</summary>

<div>

Deletes an attachment for an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteInvoiceAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update shareable state of an attachment for an existing invoice</summary>

<div>

Updates shareable state of an attachment for an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `payload` | <code>InvoiceAttachmentPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceAttachmentPatch payload = {};
check reckon->modifyInvoiceAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a line item from an invoice</summary>

<div>

Gets a line item from an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InvoiceLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:InvoiceLineItem invoiceLineItem = check reckon->getInvoiceLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "serviceDate": "2026-01-31",
  "taxIsModified": true,
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "discountPercent": 100.0,
    "price": 100.0,
    "discountAmount": 100.0
  },
  "description": "Description",
  "parentLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isFullWidthDescription": true,
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "rowType": "Data",
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineNumber": 1,
  "taxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "group": {
    "printAsSingleLine": true
  }
}
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing invoice</summary>

<div>

Updates an existing line item within an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>InvoiceLineItemInput</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateInvoiceLineItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceLineItemInput payload = {
    lineNumber: 1
};
check reckon->updateInvoiceLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new line item within an existing invoice</summary>

<div>

Creates a new line item within an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `payload` | <code>InvoiceLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>AddLineItemToInvoiceQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:InvoiceLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToInvoice(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Delete an existing invoice line item</summary>

<div>

Deletes an existing invoice line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>DeleteInvoiceLineItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteInvoiceLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing invoice</summary>

<div>

Updates selected fields of an existing line item within an existing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>InvoiceLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyInvoiceLineItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `ignoreWarnings` | <code>boolean</code> | Ignore warnings |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceLineItemPatch payload = {};
check reckon->modifyInvoiceLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get an invoice history</summary>

<div>

Gets an invoice history.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetInvoiceHistoryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of entries per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>AuditHistoryList&#124;error</code> The requested invoice history

**Sample code:**

```ballerina
one:AuditHistoryList auditHistoryList = check reckon->getInvoiceHistory(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "entityType": "NotSet",
      "action": "NotSet",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "entityId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "details": "Details",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "fullDetails": "Full details"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a note in invoice history</summary>

<div>

Add a note in invoice history

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice id |
| `payload` | <code>InvoiceHistoryNoteInput</code> | Yes | The request body |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the invoice history entry with note that has been created

**Sample code:**

```ballerina
one:InvoiceHistoryNoteInput payload = {};
one:IdResponse idResponse = check reckon->addInvoiceHistoryNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of allocable transactions for a specific invoice</summary>

<div>

Gets a list of allocable transactions for a specific invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice to get allocable transactions for |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListAllocableTransactionsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of allocable transactions per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>AllocableTransactions&#124;error</code> A paged list of allocable transactions for the specified invoice

**Sample code:**

```ballerina
one:AllocableTransactions allocableTransactions = check reckon->listAllocableTransactions(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "transactionType": "Invoice",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "balanceOwing": 100.0,
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Attach one or more documents to an invoice</summary>

<div>

Attaches one or more documents to an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>AddInvoiceAttachmentQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The name of the file when passing a single document in the body of the request |

**Returns:** <code>AddAttachmentResponses&#124;error</code> A list of document attachment responses

**Sample code:**

```ballerina
one:AddAttachmentResponses addAttachmentResponses = check reckon->addInvoiceAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "fileName": "File name",
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": "Error",
      "url": "https://example.com/file.pdf"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a list of custom fields for a specific invoice</summary>

<div>

Gets a list of custom fields for a specific invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice to get custom fields for |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValues&#124;error</code> A paged list of custom fields for the specified invoice

**Sample code:**

```ballerina
one:CustomFieldValues customFieldValues = check reckon->listInvoiceCustomFields(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a custom field for an invoice</summary>

<div>

Gets a custom field for an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `fieldType` | <code>string</code> | Yes | The custom field id or name |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValue&#124;error</code> The requested custom field for an invoice

**Sample code:**

```ballerina
one:CustomFieldValue customFieldValue = check reckon->getInvoiceCustomFieldByType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Field type", headers = authHeaders);
```

**Sample response:**

```json
{
  "field": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "value": "Value"
}
```

</div>

</details>

<details>
<summary>Update an existing invoice custom field</summary>

<div>

Updates an existing invoice custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `invoiceId` | <code>string</code> | Yes | The invoice's id |
| `'type` | <code>string</code> | Yes | The custom field id or name |
| `payload` | <code>InvoiceCustomFieldInput</code> | Yes | Details of the updated invoice custom field |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceCustomFieldInput payload = {};
check reckon->updateInvoiceCustomField(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

#### Items Operations

<details>
<summary>Get a list of items</summary>

<div>

Gets a list of items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListItemsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `baseDate` | <code>string?</code> | The date to use when calculating the net or gross price |
| `perPage` | <code>int:Signed32?</code> | The number of items per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>Items&#124;error</code> A paged list of items for the specified book

**Sample code:**

```ballerina
one:Items items = check reckon->listItems(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "itemType": "Product",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "Inclusive",
      "itemCode": "Item code",
      "fullName": "Full name",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new item</summary>

<div>

Creates a new item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ItemInput</code> | Yes | The item to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdResponse&#124;error</code> The id of the item that has been created

**Sample code:**

```ballerina
one:ItemInput payload = {
    amountTaxStatus: "Inclusive",
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createItem(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an item</summary>

<div>

Gets an item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `baseDate` | <code>string?</code> | The date to use when calculating the net or gross price |

**Returns:** <code>Item&#124;error</code> The requested item

**Sample code:**

```ballerina
one:Item item = check reckon->getItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "image": {
    "name": "Sample name",
    "url": "https://example.com/file.pdf"
  },
  "itemType": "Product",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "amountTaxStatus": "Inclusive",
  "customFields": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ],
  "itemCode": "Item code",
  "purchase": {
    "taxRate": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "percent": 100.0
    },
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "price": 100.0,
    "description": "Description",
    "priceNet": 100.0,
    "priceGross": 100.0,
    "priceAccuracy": 1
  },
  "fullName": "Full name",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "inventory": {
    "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "canShowQuantityOnPurchaseOrder": true,
    "totalQuantityOnHand": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "lowStockWarningLimit": 100.0,
    "averageCost": 100.0,
    "hasLowStock": true
  },
  "sale": {
    "taxRate": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "percent": 100.0
    },
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "price": 100.0,
    "description": "Description",
    "priceNet": 100.0,
    "priceGross": 100.0,
    "priceAccuracy": 1
  },
  "name": "Sample name",
  "parentItem": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing item</summary>

<div>

Updates an existing item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `payload` | <code>ItemPut</code> | Yes | Details of the updated item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ItemPut payload = {
    amountTaxStatus: "Inclusive",
    name: "Sample name"
};
check reckon->updateItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing item</summary>

<div>

Deletes an existing item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing item</summary>

<div>

Updates selected fields of an existing item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `payload` | <code>ItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyItemQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ItemPatch payload = {};
check reckon->modifyItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Download the image that is attached to a chargeable item</summary>

<div>

Downloads the image that is attached to a chargeable item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the document and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->downloadImage(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Set the image of a chargeable item</summary>

<div>

Sets the image of a chargeable item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>SetImageQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The name of the file when passing a single document in the body of the request |

**Returns:** <code>AddAttachmentResponse&#124;error</code> A list of document attachment responses

**Sample code:**

```ballerina
one:AddAttachmentResponse addAttachmentResponse = check reckon->setImage(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "fileName": "File name",
  "code": 1,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "error": "Error",
  "url": "https://example.com/file.pdf"
}
```

</div>

</details>

<details>
<summary>Delete the image for an existing item</summary>

<div>

Deletes the image for an existing item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteItemImage(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a list of custom fields for a specific item</summary>

<div>

Gets a list of custom fields for a specific item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item to get custom fields for |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValues&#124;error</code> A list of custom fields for the specified item

**Sample code:**

```ballerina
one:CustomFieldValues customFieldValues = check reckon->listItemCustomFields(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "value": "Value"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a custom field for an item</summary>

<div>

Gets a custom field for an item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `fieldType` | <code>string</code> | Yes | The custom field id or name |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomFieldValue&#124;error</code> The requested custom field for an item

**Sample code:**

```ballerina
one:CustomFieldValue customFieldValue = check reckon->getItemCustomFieldByType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Field type", headers = authHeaders);
```

**Sample response:**

```json
{
  "field": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "value": "Value"
}
```

</div>

</details>

<details>
<summary>Update an existing item custom field</summary>

<div>

Updates an existing item custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `itemId` | <code>string</code> | Yes | The item's id |
| `'type` | <code>string</code> | Yes | The custom field id or name |
| `payload` | <code>UpsertItemCustomFieldValueInput</code> | Yes | Details of the updated item custom field |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpsertItemCustomFieldValueInput payload = {};
check reckon->updateItemCustomField(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

#### Journals Operations

<details>
<summary>Get a list of journals</summary>

<div>

Gets a list of journals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListJournalsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of journals per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Journals&#124;error</code> A paged list of journals for the specified book

**Sample code:**

```ballerina
one:Journals journals = check reckon->listJournals(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "summary": "Summary",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "NonTaxed",
      "description": "Description",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "journalType": "General",
      "journalNumber": "0400000000",
      "journalDate": "2026-01-31",
      "adjustingJournal": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new journal</summary>

<div>

Creates a new journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>JournalInput</code> | Yes | Details of the new journal |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the journal that has been created

**Sample code:**

```ballerina
one:JournalInput payload = {
    summary: "Summary",
    lineItems: [{
        ledgerAccount: "Ledger account"
    }],
    amountTaxStatus: "NonTaxed",
    journalDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createJournal(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a journal</summary>

<div>

Gets a journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Journal&#124;error</code> The requested journal

**Sample code:**

```ballerina
one:Journal journal = check reckon->getJournal(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "summary": "Summary",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "amountTaxStatus": "NonTaxed",
  "description": "Description",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "lineItems": [
    {
      "notes": "Notes",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionType": "Sale",
      "reconciliationStatus": "Uncleared",
      "debit": 100.0,
      "credit": 100.0,
      "taxAmount": 100.0
    }
  ],
  "journalType": "General",
  "journalNumber": "0400000000",
  "journalDate": "2026-01-31",
  "adjustingJournal": true,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing journal</summary>

<div>

Updates an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `payload` | <code>JournalInput</code> | Yes | Details of the updated journal |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:JournalInput payload = {
    summary: "Summary",
    lineItems: [{
        ledgerAccount: "Ledger account"
    }],
    amountTaxStatus: "NonTaxed",
    journalDate: "2026-01-31"
};
check reckon->updateJournal(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing journal</summary>

<div>

Deletes an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteJournal(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing journal</summary>

<div>

Updates selected fields of an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `payload` | <code>JournalPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:JournalPatch payload = {};
check reckon->modifyJournal(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a line item from an journal</summary>

<div>

Gets a line item from an journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journals's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>JournalLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:JournalLineItem journalLineItem = check reckon->getJournalLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "notes": "Notes",
  "taxIsModified": true,
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "transactionType": "Sale",
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "reconciliationStatus": "Uncleared",
  "ledgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "debit": 100.0,
  "credit": 100.0,
  "taxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "entity": {
    "name": "Sample name",
    "entityTypes": {
      "isCustomer": true,
      "isEmployee": true,
      "isSupplier": true,
      "isSuperfund": true
    },
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Create a reversing journal of an existing journal</summary>

<div>

Creates a reversing journal of an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `payload` | <code>JournalReverseInput</code> | Yes | Details of the reversing journal |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the reversing journal that has been created

**Sample code:**

```ballerina
one:JournalReverseInput payload = {
    journalDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->reverseJournal(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing journal</summary>

<div>

Updates an existing line item within an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>JournalLineItemInput</code> | Yes | Details of the updated line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:JournalLineItemInput payload = {
    ledgerAccount: "Ledger account"
};
check reckon->updateJournalLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing journal</summary>

<div>

Updates selected fields of an existing line item within an existing journal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>JournalLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:JournalLineItemPatch payload = {};
check reckon->modifyJournalLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Apply an unallocated transaction to a journal entry</summary>

<div>

Applies an unallocated transaction to a journal entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>TransactionLinkInput</code> | Yes | Details of the transaction to link to |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The result of the request to link the transaction

**Sample code:**

```ballerina
one:TransactionLinkInput payload = {
    transactionType: "Invoice",
    amount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:IdResponse idResponse = check reckon->createJournalTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Unlink an existing transaction from a journal entry</summary>

<div>

Unlinks an existing transaction from a journal entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `journalId` | <code>string</code> | Yes | The journal's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `linkId` | <code>string</code> | Yes | The link's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to unlink the transaction

**Sample code:**

```ballerina
check reckon->unlinkJournalTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Ledger Accounts Operations

<details>
<summary>Get a list of ledger accounts</summary>

<div>

Gets a list of ledger accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListLedgerAccountsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `perPage` | <code>int:Signed32?</code> | The number of accounts per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>LedgerAccounts&#124;error</code> A paged list of ledger accounts for the specified book

**Sample code:**

```ballerina
one:LedgerAccounts ledgerAccounts = check reckon->listLedgerAccounts(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "accountCode": "Account code",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "accountType": "Income",
      "cashflowClassification": "None",
      "description": "Description",
      "fullName": "Full name",
      "exportCode": "Export code",
      "balance": 100.0,
      "sortOrder": 1,
      "name": "Sample name",
      "systemCategory": "None",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isDebit": true,
      "systemAccount": true,
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new ledger account</summary>

<div>

Creates a new ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>LedgerAccountInput</code> | Yes | The account to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateLedgerAccountQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdResponse&#124;error</code> The id of the account that has been created

**Sample code:**

```ballerina
one:LedgerAccountInput payload = {
    accountType: "Income",
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createLedgerAccount(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a ledger account</summary>

<div>

Gets a ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `accountId` | <code>string</code> | Yes | The ledger account's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>LedgerAccount&#124;error</code> The requested ledger account

**Sample code:**

```ballerina
one:LedgerAccount ledgerAccount = check reckon->getLedgerAccount(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "parentLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "bankAccount": {
    "bankAccountName": "Bank account name",
    "payerIdentifier": "Payer identifier",
    "bankBranchNumber": "0400000000",
    "bankAccountCustomSortOrder": 1,
    "closedAsOfDate": "2026-01-31",
    "bankBranchCode01": "Bank branch code 01",
    "bankBranchCode02": "Bank branch code 02",
    "dateOpened": "2026-01-31",
    "includeBalancingTransaction": true,
    "lockoffDate": "2026-01-31",
    "bankAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "bankAccountNumber": "0400000000",
    "isCash": true,
    "financialInstitution": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "openingBalance": 100.0,
    "bankAccountSortOrder": 1
  },
  "accountCode": "Account code",
  "creditAccount": {
    "dateOpened": "2026-01-31",
    "lockoffDate": "2026-01-31",
    "bankAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "bankAccountCustomSortOrder": 1,
    "closedAsOfDate": "2026-01-31",
    "openingBalance": 100.0,
    "bankAccountSortOrder": 1
  },
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "defaultTaxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "accountType": "Income",
  "cashflowClassification": "None",
  "description": "Description",
  "fullName": "Full name",
  "exportCode": "Export code",
  "balance": 100.0,
  "sortOrder": 1,
  "name": "Sample name",
  "systemCategory": "None",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "isDebit": true,
  "systemAccount": true,
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing ledger account</summary>

<div>

Updates an existing ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `ledgerAccountId` | <code>string</code> | Yes | The ledger account's id |
| `payload` | <code>LedgerAccountUpdate</code> | Yes | Details of the updated ledger account |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateLedgerAccountQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:LedgerAccountUpdate payload = {
    accountType: "Income",
    name: "Sample name"
};
check reckon->updateLedgerAccount(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing ledger account</summary>

<div>

Deletes an existing ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `ledgerAccountId` | <code>string</code> | Yes | The ledger account's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteLedgerAccount(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing ledger account</summary>

<div>

Updates selected fields of an existing ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `ledgerAccountId` | <code>string</code> | Yes | The ledger account's id |
| `payload` | <code>LedgerAccountPatch</code> | Yes | Details of the updated ledger account |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifyLedgerAccountQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:LedgerAccountPatch payload = {};
check reckon->modifyLedgerAccount(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Organisation Operations

<details>
<summary>Retrieve the details for a specified organisation within a given book</summary>

<div>

Retrieves the details for a specified organisation within a given book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The unique identifier of the book |
| `organisationId` | <code>string</code> | Yes | The unique identifier of the organisation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>byte[]&#124;error</code> The information associated with the specified organisation

**Sample code:**

```ballerina
byte[] content = check reckon->getOrganisation(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Payment Methods Operations

<details>
<summary>Get a list of payment methods</summary>

<div>

Gets a list of payment methods.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PaymentMethods&#124;error</code> A list of payment methods for the specified book

**Sample code:**

```ballerina
one:PaymentMethods paymentMethods = check reckon->listPaymentMethods(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

#### Payments Operations

<details>
<summary>Get a list of payments</summary>

<div>

Get a list of payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPaymentsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of payments per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Payments&#124;error</code> A paged list of payments for the specified book

**Sample code:**

```ballerina
one:Payments payments = check reckon->listPayments(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "internalNotes": "Internal notes",
      "reference": "Reference",
      "totalAmount": 100.0,
      "reconciliationStatus": "Uncleared",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "paymentDate": "2026-01-31",
      "paymentNumber": "0400000000",
      "allocateFullAmount": true
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new payment</summary>

<div>

Creates a new payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PaymentInput</code> | Yes | Details of the new payment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the payment that has been created

**Sample code:**

```ballerina
one:PaymentInput payload = {
    totalAmount: 10.0,
    supplier: "Supplier",
    paymentDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createPayment(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a payment</summary>

<div>

Get a payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payments id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPaymentQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>Payment&#124;error</code> A single payment

**Sample code:**

```ballerina
one:Payment payment = check reckon->getPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsPayableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "recurring": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "internalNotes": "Internal notes",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "reference": "Reference",
  "lineItems": [
    {
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "reconciliationStatus": "Uncleared",
  "ledgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "supplier": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "paymentMethod": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentDate": "2026-01-31",
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "paymentNumber": "0400000000",
  "allocateFullAmount": true
}
```

</div>

</details>

<details>
<summary>Update an existing payment</summary>

<div>

Updates an existing payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `payload` | <code>PaymentPut</code> | Yes | Details of the updated payment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentPut payload = {
    totalAmount: 10.0,
    supplier: "Supplier",
    paymentDate: "2026-01-31"
};
check reckon->updatePayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing payment</summary>

<div>

Deletes an existing payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing payment</summary>

<div>

Updates selected fields of an existing payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payments's id |
| `payload` | <code>PaymentPatch</code> | Yes | Details of the payment to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentPatch payload = {};
check reckon->modifyPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the allocated and allocable transactions for a payment</summary>

<div>

Gets the allocated and allocable transactions for a payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `entityId` | <code>string</code> | Yes | The entity's id |
| `payableType` | <code>string</code> | Yes | The payable type |
| `paymentId` | <code>string?</code> | Yes | The id of the payment whose allocations are included, if any |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>AllocationTransactions&#124;error</code> A list of transactions

**Sample code:**

```ballerina
one:AllocationTransactions allocationTransactions = check reckon->getPaymentAllocableTransactions(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Payable type", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "transactionType": "Transaction type",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "balanceOwing": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "amountToAllocate": 100.0,
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Update a line item of an existing payment</summary>

<div>

Updates a line item of an existing payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `lineId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>PaymentLineItemInput</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentLineItemInput payload = {
    lineNumber: 1
};
check reckon->updatePaymentLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing payment's line item</summary>

<div>

Deletes an existing payment's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `lineId` | <code>string</code> | Yes | The payment's line item id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePaymentLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing payment</summary>

<div>

Updates selected fields of an existing line item within an existing payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `lineId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>PaymentLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentLineItemPatch payload = {};
check reckon->modifyPaymentLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get an existing payment's line item</summary>

<div>

Gets an existing payment's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `lineItemId` | <code>string</code> | Yes | The payment's line item id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PaymentLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:PaymentLineItem paymentLineItem = check reckon->getPaymentLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "discountPercent": 100.0,
    "price": 100.0,
    "discountAmount": 100.0
  },
  "description": "Description",
  "lineNumber": 1,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Create a new line item for a payment</summary>

<div>

Creates a new line item for a payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `payload` | <code>PaymentLineItemInput</code> | Yes | Details of the line item to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created for the payment

**Sample code:**

```ballerina
one:PaymentLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToPayment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Create a new payment transaction link</summary>

<div>

Creates a new payment transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `payload` | <code>PaymentTransactionLinkInput</code> | Yes | Details of the transaction to link |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StringIdResponse&#124;error</code> The linked transaction's id

**Sample code:**

```ballerina
one:PaymentTransactionLinkInput payload = {
    transactionType: "Estimate",
    transactionAmount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:StringIdResponse stringIdResponse = check reckon->createPaymentTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update selected fields of an existing payment's linked transaction</summary>

<div>

Updates selected fields of an existing payment's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `payload` | <code>PaymentTransactionLinkPatch</code> | Yes | Details of the linked transaction to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentTransactionLinkPatch payload = {};
check reckon->modifyPaymentReceiptTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get an existing payment's linked transaction</summary>

<div>

Gets an existing payment's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TransactionLink&#124;error</code> The linked transaction

**Sample code:**

```ballerina
one:TransactionLink transactionLink = check reckon->getPaymentTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "transactionType": "Estimate",
  "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionReference": "Transaction reference",
  "transactionNumber": "0400000000",
  "transactionAmount": 100.0,
  "href": "Href",
  "transactionDate": "2026-01-31",
  "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Delete a payment's transaction link</summary>

<div>

Deletes a payment's transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `paymentId` | <code>string</code> | Yes | The payment's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TransactionLink&#124;error</code> The result of the deletion

**Sample code:**

```ballerina
one:TransactionLink transactionLink = check reckon->deletePyamentTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "transactionType": "Estimate",
  "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionReference": "Transaction reference",
  "transactionNumber": "0400000000",
  "transactionAmount": 100.0,
  "href": "Href",
  "transactionDate": "2026-01-31",
  "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Payment Terms Operations

<details>
<summary>Get a list of payment terms</summary>

<div>

Gets a list of payment terms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPaymentTermsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of payment term per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PaymentTerms&#124;error</code> A paged list of payment terms for the specified book

**Sample code:**

```ballerina
one:PaymentTerms paymentTerms = check reckon->listPaymentTerms(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "isDefault": true,
      "useForInvoice": true,
      "isDueDateWeekend": true,
      "name": "Sample name",
      "isIssuedWithinDays": true,
      "description": "Description",
      "issuedWithinDays": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "netDueDaySelection": "DaysAfterIssue",
      "status": "Inactive",
      "netDueDay": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new payment term</summary>

<div>

Creates a new payment term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PaymentTermInput</code> | Yes | Details of the new payment term |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the payment term that has been created

**Sample code:**

```ballerina
one:PaymentTermInput payload = {
    name: "Sample name",
    netDueDaySelection: "DaysAfterIssue",
    netDueDay: 1
};
one:IdResponse idResponse = check reckon->createPaymentTerm(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a payment term</summary>

<div>

Gets a payment term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `termId` | <code>string</code> | Yes | The term's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PaymentTerm&#124;error</code> The requested payment term

**Sample code:**

```ballerina
one:PaymentTerm paymentTerm = check reckon->getPaymentTerm(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "isDefault": true,
  "useForInvoice": true,
  "isDueDateWeekend": true,
  "name": "Sample name",
  "isIssuedWithinDays": true,
  "description": "Description",
  "issuedWithinDays": 1,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "netDueDaySelection": "DaysAfterIssue",
  "status": "Inactive",
  "netDueDay": 1
}
```

</div>

</details>

<details>
<summary>Update an existing payment term</summary>

<div>

Updates an existing payment term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `termId` | <code>string</code> | Yes | The term's id |
| `payload` | <code>PaymentTermInput</code> | Yes | Details of the updated payment term |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentTermInput payload = {
    name: "Sample name",
    netDueDaySelection: "DaysAfterIssue",
    netDueDay: 1
};
check reckon->updatePaymentTerm(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing payment term</summary>

<div>

Deletes an existing payment term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `termId` | <code>string</code> | Yes | The term's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePaymentTerm(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update parts of an existing payment term</summary>

<div>

Updates parts of an existing payment term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `termId` | <code>string</code> | Yes | The term's id |
| `payload` | <code>PaymentTermPatch</code> | Yes | Details of the updated payment term |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PaymentTermPatch payload = {};
check reckon->modifyPaymentTerm(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a calculated due date from a specified base date</summary>

<div>

Gets a calculated due date from a specified base date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `termId` | <code>string</code> | Yes | The term's id |
| `baseDate` | <code>string</code> | Yes | A base date |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PaymentTermDueDate&#124;error</code> A calculated due date

**Sample code:**

```ballerina
one:PaymentTermDueDate paymentTermDueDate = check reckon->getPaymentTermDueDate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "2026-01-31", headers = authHeaders);
```

**Sample response:**

```json
{
  "dueDate": "2026-01-31"
}
```

</div>

</details>

#### Pay Templates Operations

<details>
<summary>Get a list of pay templates for the specified book</summary>

<div>

Gets a list of pay templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPayTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of pay templates per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PayTemplates&#124;error</code> A list of pay templates for the specified book

**Sample code:**

```ballerina
one:PayTemplates payTemplates = check reckon->listPayTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "version": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a pay template</summary>

<div>

Creates a pay template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PayTemplateInput</code> | Yes | Details of the new pay template |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the pay template that has been created

**Sample code:**

```ballerina
one:PayTemplateInput payload = {};
one:IdResponse idResponse = check reckon->createPayTemplate(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a pay template</summary>

<div>

Get a pay template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PayTemplate&#124;error</code> The requested pay template

**Sample code:**

```ballerina
one:PayTemplate payTemplate = check reckon->getPayTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "classifications": [
    {
      "rateType": "Salary",
      "casualAmount": 100.0,
      "fullTimeAmount": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "casualPercentage": 100.0
    }
  ],
  "award": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "earningsItems": [
    {
      "rateFullTime": 100.0,
      "rateCasual": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "allowanceItems": [
    {
      "isRateOverridden": true,
      "rate": 100.0,
      "payItemRate": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasPayItemRateChanged": true
    }
  ],
  "name": "Sample name",
  "enterpriseAgreement": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "employees": [
    {
      "firstName": "First name",
      "lastName": "Last name",
      "employeePayTemplateVersion": 1,
      "employeeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "classification": "Classification",
      "payTemplateVersion": 1
    }
  ],
  "version": 1
}
```

</div>

</details>

<details>
<summary>Update the pay template into the database</summary>

<div>

Updates the pay template into the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book id |
| `paytemplateId` | <code>string</code> | Yes | The paytemplate id to be updated |
| `payload` | <code>PayTemplatePut</code> | Yes | The payload for the update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PayTemplatePut payload = {};
check reckon->updatePayTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete the pay template into the database</summary>

<div>

Deletes the pay template into the database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book id |
| `paytemplateId` | <code>string</code> | Yes | The paytemplate id to be deleted |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the delete

**Sample code:**

```ballerina
check reckon->deletePayTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a pay template classification</summary>

<div>

Get a pay template classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `classificationId` | <code>string</code> | Yes | The pay template classification's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PayTemplateClassification&#124;error</code> The requested pay template classification

**Sample code:**

```ballerina
one:PayTemplateClassification payTemplateClassification = check reckon->getPayTemplateClassification(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "rateType": "Salary",
  "casualAmount": 100.0,
  "agreementClassification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "awardClassification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "fullTimeAmount": 100.0,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "casualPercentage": 100.0
}
```

</div>

</details>

<details>
<summary>Get a list of pay template earnings for the specified book</summary>

<div>

Gets a list of pay template earnings for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPayTemplateEarningsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of pay template earnings per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PayTemplateEarnings&#124;error</code> A list of pay template earnings for the specified book

**Sample code:**

```ballerina
one:PayTemplateEarnings payTemplateEarnings = check reckon->listPayTemplateEarnings(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "rateFullTime": 100.0,
      "rateCasual": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a list of pay template allowances for the specified book</summary>

<div>

Gets a list of pay template allowances for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPayTemplateAllowancesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of pay template allowances per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PayTemplateAllowances&#124;error</code> A list of pay template allowances for the specified book

**Sample code:**

```ballerina
one:PayTemplateAllowances payTemplateAllowances = check reckon->listPayTemplateAllowances(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "isRateOverridden": true,
      "rate": 100.0,
      "payItemRate": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasPayItemRateChanged": true
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create, update, or delete the earnings and allowance items of a pay template in a batch process</summary>

<div>

Creates, updates, or deletes the earnings and allowance items of a pay template in a batch process.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `payload` | <code>PayTemplateEarningsAllowancesBatchInput</code> | Yes | The pay template's earnings and allowance items, including their classifications |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>BatchUpdateOkCreatedResponse&#124;error</code> Completed

**Sample code:**

```ballerina
one:PayTemplateEarningsAllowancesBatchInput payload = {};
one:BatchUpdateOkCreatedResponse batchUpdateOkCreatedResponse = check reckon->submitBatchPayTemplateEarnings(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "earningsItems": [
    {
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "Key",
      "url": "https://example.com/file.pdf"
    }
  ],
  "allowanceItems": [
    {
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "Key",
      "url": "https://example.com/file.pdf"
    }
  ],
  "status": "Invalid"
}
```

</div>

</details>

<details>
<summary>Duplicate pay template</summary>

<div>

Duplicate pay template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payTemplateId` | <code>string</code> | Yes | The pay template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The results of the duplicate pay template

**Sample code:**

```ballerina
one:IdResponse idResponse = check reckon->duplicatePayTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### User Permissions Operations

<details>
<summary>Get the current user's permissions</summary>

<div>

Gets the current user's permissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Permissions&#124;error</code> An array of the current user's permissions

**Sample code:**

```ballerina
one:Permissions permissions = check reckon->listUserPermissions(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    "List"
  ]
}
```

</div>

</details>

#### Phone Types Operations

<details>
<summary>Get a list of phone types</summary>

<div>

Gets a list of phone types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneTypes&#124;error</code> A list of phone types for the specified book

**Sample code:**

```ballerina
one:PhoneTypes phoneTypes = check reckon->listPhoneTypes(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "description": "Description",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contactDefault": true,
      "organisationDefault": true,
      "status": "Inactive"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new phone type</summary>

<div>

Creates a new phone type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PhoneTypeInput</code> | Yes | Details of the new phone type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the phone type that has been created

**Sample code:**

```ballerina
one:PhoneTypeInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createPhoneType(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a phone type</summary>

<div>

Gets a phone type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `phoneTypeId` | <code>string</code> | Yes | The phone type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneType&#124;error</code> The requested phone type

**Sample code:**

```ballerina
one:PhoneType phoneType = check reckon->getPhoneType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "name": "Sample name",
  "description": "Description",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "contactDefault": true,
  "organisationDefault": true,
  "status": "Inactive"
}
```

</div>

</details>

<details>
<summary>Update an existing phone type</summary>

<div>

Updates an existing phone type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `phoneTypeId` | <code>string</code> | Yes | The phone type's id |
| `payload` | <code>PhoneTypeInput</code> | Yes | Details of the updated phone type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The result of the update

**Sample code:**

```ballerina
one:PhoneTypeInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->updatePhoneType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Delete an existing phone type</summary>

<div>

Deletes an existing phone type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `phoneTypeId` | <code>string</code> | Yes | The phone type's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePhoneType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing phone type</summary>

<div>

Updates selected fields of an existing phone type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `phoneTypeId` | <code>string</code> | Yes | The phone type's id |
| `payload` | <code>PhoneTypePatch</code> | Yes | Details of the updated phone type |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PhoneTypePatch payload = {};
check reckon->modifyPhoneType(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Projects Operations

<details>
<summary>Get a list of projects</summary>

<div>

Gets a list of projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListProjectsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of projects per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Projects&#124;error</code> A paged list of projects for the specified book

**Sample code:**

```ballerina
one:Projects projects = check reckon->listProjects(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "endDate": "2026-01-31",
      "amountTaxStatus": "NonTaxed",
      "billingMethod": "ProjectItemRate",
      "fullName": "Full name",
      "description": "Description",
      "ancestorNames": [
        "Ancestor names"
      ],
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "startDate": "2026-01-31",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new project</summary>

<div>

Creates a new project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ProjectInput</code> | Yes | Details of the new project |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the project that has been created

**Sample code:**

```ballerina
one:ProjectInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createProject(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a project</summary>

<div>

Gets a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Project&#124;error</code> The requested project

**Sample code:**

```ballerina
one:Project project = check reckon->getProject(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "parentProject": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "suppliers": [
    {
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "weighting": 100.0
    }
  ],
  "endDate": "2026-01-31",
  "amountTaxStatus": "NonTaxed",
  "billingMethod": "ProjectItemRate",
  "fullName": "Full name",
  "description": "Description",
  "ancestorNames": [
    "Ancestor names"
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "customers": [
    {
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "weighting": 100.0
    }
  ],
  "items": [
    {
      "projectRate": 100.0,
      "regularGrossRate": 100.0,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "regularRate": 100.0,
      "regularNetRate": 100.0
    }
  ],
  "startDate": "2026-01-31",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing project</summary>

<div>

Updates an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `payload` | <code>ProjectInput</code> | Yes | Details of the updated project |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ProjectInput payload = {
    name: "Sample name"
};
check reckon->updateProject(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing project</summary>

<div>

Deletes an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteProject(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing project</summary>

<div>

Updates selected fields of an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `payload` | <code>ProjectPatch</code> | Yes | The project's details being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ProjectPatch payload = {};
check reckon->modifyProject(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing project item</summary>

<div>

Deletes an existing project item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The id of the project item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteProjectItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing project item within an existing project</summary>

<div>

Updates selected fields of an existing project item within an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The project item's id |
| `payload` | <code>ProjectItemPatch</code> | Yes | The project item's details being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ProjectItemPatch payload = {};
check reckon->modifyProjectItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing project customer</summary>

<div>

Deletes an existing project customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The id of the project customer to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteProjectCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing project customer within an existing project</summary>

<div>

Updates selected fields of an existing project customer within an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The project customer's id |
| `payload` | <code>ProjectCustomerPatch</code> | Yes | The project customer's details being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ProjectCustomerPatch payload = {};
check reckon->modifyProjectCustomer(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing project supplier</summary>

<div>

Deletes an existing project supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The id of the project supplier to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteProjectSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing project supplier within an existing project</summary>

<div>

Updates selected fields of an existing project supplier within an existing project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `projectId` | <code>string</code> | Yes | The project's id |
| `lineId` | <code>string</code> | Yes | The project suppliers's id |
| `payload` | <code>ProjectSupplierPatch</code> | Yes | The project suppliers's details being altered |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ProjectSupplierPatch payload = {};
check reckon->modifyProjectSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Purchase Orders Operations

<details>
<summary>Get a list of purchase orders</summary>

<div>

Gets a list of purchase orders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPurchaseOrdersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of purchase orders per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PurchaseOrders&#124;error</code> A paged list of purchase orders for the specified book

**Sample code:**

```ballerina
one:PurchaseOrders purchaseOrders = check reckon->listPurchaseOrders(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "totalBilled": 100.0,
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "NonTaxed",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "reference": "Reference",
      "purchaseOrderDate": "2026-01-31",
      "deliveryAddress": "Delivery address",
      "hasLinkedBills": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "deliveryDate": "2026-01-31",
      "totalBalance": 100.0,
      "lastEmailStoreId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalAmount": 100.0,
      "emailStatus": "Unsent",
      "purchaseOrderNumber": "0400000000",
      "sendDateTimeUTC": "2026-01-31T09:30:00Z",
      "totalTaxAmount": 100.0,
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new purchase order</summary>

<div>

Creates a new purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>PurchaseOrderInput</code> | Yes | Details of the new purchase order |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the purchase order that has been created

**Sample code:**

```ballerina
one:PurchaseOrderInput payload = {
    lineItems: [{
        lineNumber: 1
    }],
    purchaseOrderDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier"
};
one:IdResponse idResponse = check reckon->createPurchaseOrder(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a purchase orer</summary>

<div>

Gets a purchase orer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PurchaseOrder&#124;error</code> The requested purchase order

**Sample code:**

```ballerina
one:PurchaseOrder purchaseOrder = check reckon->getPurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalBilled": 100.0,
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "amountTaxStatus": "NonTaxed",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "reference": "Reference",
  "lineItems": [
    {
      "closeStatus": "Open",
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "received": 100.0,
      "isFullWidthDescription": true,
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "purchaseOrderDate": "2026-01-31",
  "deliveryAddress": "Delivery address",
  "supplier": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "hasLinkedBills": true,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "deliveryDate": "2026-01-31",
  "totalBalance": 100.0,
  "lastEmailStoreId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "purchaseOrderNumber": "0400000000",
  "sendDateTimeUTC": "2026-01-31T09:30:00Z",
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "totalTaxAmount": 100.0,
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing purchase order</summary>

<div>

Updates an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `payload` | <code>PurchaseOrderPut</code> | Yes | Details of the updated purchase order |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderPut payload = {
    lineItems: [{
        lineNumber: 1
    }],
    purchaseOrderDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier"
};
check reckon->updatePurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing purchase order</summary>

<div>

Deletes an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing purchase order</summary>

<div>

Updates selected fields of an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `payload` | <code>PurchaseOrderPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderPatch payload = {};
check reckon->modifyPurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a line item from a purchase order</summary>

<div>

Gets a line item from a purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PurchaseOrderLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:PurchaseOrderLineItem purchaseOrderLineItem = check reckon->getPurchaseOrderLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "closeStatus": "Open",
  "taxIsModified": true,
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "amount": 100.0,
    "quantity": 100.0,
    "price": 100.0
  },
  "description": "Description",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "received": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isFullWidthDescription": true,
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "lineNumber": 1,
  "taxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Update an existing line item on a purchase order</summary>

<div>

Updates an existing line item on a purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>PurchaseOrderLineItemInput</code> | Yes | The new details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderLineItemInput payload = {
    lineNumber: 1
};
check reckon->updatePurchaseOrderLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Remove a line item from an existing purchase order</summary>

<div>

Removes a line item from an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to remove |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePurchaseOrderLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item on a purchase order</summary>

<div>

Updates selected fields of an existing line item on a purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>PurchaseOrderLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderLineItemPatch payload = {};
check reckon->modifyPurchaseOrderLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Add a line item to an existing purchase order</summary>

<div>

Adds a line item to an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `payload` | <code>PurchaseOrderLineItemInput</code> | Yes | Details of the line item to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been added

**Sample code:**

```ballerina
one:PurchaseOrderLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToPurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get an email template populated with details from the specified purchase order</summary>

<div>

Gets an email template populated with details from the specified purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Email&#124;error</code> The populated email template

**Sample code:**

```ballerina
one:Email email = check reckon->getPurchaseOrderPopulatedEmail(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "subject": "Subject",
  "documentNumber": "0400000000",
  "ccAddresses": [
    "Cc addresses"
  ],
  "bccAddresses": [
    "Bcc addresses"
  ],
  "toAddresses": [
    "To addresses"
  ],
  "body": "Body"
}
```

</div>

</details>

<details>
<summary>Email an existing purchase order</summary>

<div>

Emails an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `payload` | <code>EmailInput</code> | Yes | Details of the email |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The purchase order email has been sent

**Sample code:**

```ballerina
one:EmailInput payload = {
    subject: "Subject",
    body: "Body"
};
check reckon->emailPurchaseOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Mark an existing purchase order as sent</summary>

<div>

Marks an existing purchase order as sent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to mark the purchase order as sent

**Sample code:**

```ballerina
check reckon->markPurchaseOrderEmailAsSent(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Mark an existing purchase order as unsent</summary>

<div>

Marks an existing purchase order as unsent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to mark the purchase order as unsent

**Sample code:**

```ballerina
check reckon->markPurchaseOrderEmailAsUnsent(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Attach one or more documents to an purchase order</summary>

<div>

Attaches one or more documents to an purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>AddPurchaseOrderAttachmentQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The name of the file when passing a single document in the body of the request |

**Returns:** <code>AddAttachmentResponses&#124;error</code> A list of document attachment responses

**Sample code:**

```ballerina
one:AddAttachmentResponses addAttachmentResponses = check reckon->addPurchaseOrderAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "fileName": "File name",
      "code": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": "Error",
      "url": "https://example.com/file.pdf"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Download a document that is attached to a purchase order</summary>

<div>

Downloads a document that is attached to a purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `attachmentId` | <code>string</code> | Yes | The id of the attachment to download |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The contents of the document and its file name in the X-File-Name header

**Sample code:**

```ballerina
check reckon->downloadPurchaseOrderAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an attachment for an existing purchase order</summary>

<div>

Deletes an attachment for an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePurchaseOrderAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update shareable state of an attachment for an existing purchase order</summary>

<div>

Updates shareable state of an attachment for an existing purchase order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order's id |
| `attachmentId` | <code>string</code> | Yes | The attachment's id |
| `payload` | <code>PurchaseOrderAttachmentPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderAttachmentPatch payload = {};
check reckon->modifyPurchaseOrderAttachment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a purchase order history</summary>

<div>

Gets a purchase order history.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPurchaseOrderHistoryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of entries per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>AuditHistoryList&#124;error</code> The requested purchase order history

**Sample code:**

```ballerina
one:AuditHistoryList auditHistoryList = check reckon->getPurchaseOrderHistory(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "entityType": "NotSet",
      "action": "NotSet",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "entityId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "details": "Details",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "fullDetails": "Full details"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a note in purchase order history</summary>

<div>

Add a note in purchase order history

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `purchaseOrderId` | <code>string</code> | Yes | The purchase order id |
| `payload` | <code>PurchaseOrderHistoryNoteInput</code> | Yes | The request body |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the purchase order history entry with note that has been created

**Sample code:**

```ballerina
one:PurchaseOrderHistoryNoteInput payload = {};
one:IdResponse idResponse = check reckon->addPurchaseOrderHistoryNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Receipts Operations

<details>
<summary>Get a list of receipts</summary>

<div>

Gets a list of receipts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListReceiptsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of receipts per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Receipts&#124;error</code> A paged list of receipts for the specified book

**Sample code:**

```ballerina
one:Receipts receipts = check reckon->listReceipts(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "receiptDate": "2026-01-31",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "internalNotes": "Internal notes",
      "reference": "Reference",
      "totalAmount": 100.0,
      "reconciliationStatus": "Uncleared",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "receiptNumber": "0400000000",
      "allocateFullAmount": true
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new receipt</summary>

<div>

Creates a new receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>ReceiptInput</code> | Yes | Details of the new receipt |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the receipt that has been created

**Sample code:**

```ballerina
one:ReceiptInput payload = {
    receiptDate: "2026-01-31",
    totalAmount: 10.0,
    customer: "Customer"
};
one:IdResponse idResponse = check reckon->createReceipt(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a receipt</summary>

<div>

Gets a receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetReceiptQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `format` | <code>string?</code> | The format to use, e.g. pdf |

**Returns:** <code>Receipt&#124;error</code> The requested receipt

**Sample code:**

```ballerina
one:Receipt receipt = check reckon->getReceipt(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "accountsReceivableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "recurring": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "receiptDate": "2026-01-31",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "internalNotes": "Internal notes",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "reference": "Reference",
  "lineItems": [
    {
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "reconciliationStatus": "Uncleared",
  "ledgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "paymentMethod": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "receiptNumber": "0400000000",
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "allocateFullAmount": true
}
```

</div>

</details>

<details>
<summary>Update an existing receipt</summary>

<div>

Updates an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `payload` | <code>ReceiptPut</code> | Yes | Details of the updated receipt |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptPut payload = {
    receiptDate: "2026-01-31",
    totalAmount: 10.0,
    customer: "Customer"
};
check reckon->updateReceipt(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing receipt</summary>

<div>

Deletes an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteReceipt(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing receipt</summary>

<div>

Updates selected fields of an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `payload` | <code>ReceiptPatch</code> | Yes | Details of the receipt to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptPatch payload = {};
check reckon->modifyReceipt(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the allocated and allocable transactions for a receipt</summary>

<div>

Gets the allocated and allocable transactions for a receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `entityId` | <code>string</code> | Yes | The entity's id |
| `receiptId` | <code>string?</code> | Yes | The optional receipt id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>AllocationTransactions&#124;error</code> A list of transactions

**Sample code:**

```ballerina
one:AllocationTransactions allocationTransactions = check reckon->getReceiptAllocableTransactions(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "transactionType": "Transaction type",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "balanceOwing": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "amountToAllocate": 100.0,
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a line item from a receipt</summary>

<div>

Gets a line item from a receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ReceiptLineItem&#124;error</code> The line item

**Sample code:**

```ballerina
one:ReceiptLineItem receiptLineItem = check reckon->getReceiptLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "discountPercent": 100.0,
    "price": 100.0,
    "discountAmount": 100.0
  },
  "description": "Description",
  "lineNumber": 1,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing receipt</summary>

<div>

Updates an existing line item within an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>ReceiptLineItemInput</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptLineItemInput payload = {
    lineNumber: 1
};
check reckon->updateReceiptLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new line item within an existing receipt</summary>

<div>

Creates a new line item within an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `payload` | <code>ReceiptLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:ReceiptLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItemToReceipt(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing receipt</summary>

<div>

Updates selected fields of an existing line item within an existing receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `lineItemId` | <code>string</code> | Yes | The id of the line item to update |
| `payload` | <code>ReceiptLineItemPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptLineItemPatch payload = {};
check reckon->modifyReceiptLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing receipt's line item</summary>

<div>

Deletes an existing receipt's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `lineId` | <code>string</code> | Yes | The receipt's line item id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteReceiptLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Create a new receipt transaction link</summary>

<div>

Creates a new receipt transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `payload` | <code>ReceiptTransactionLinkInput</code> | Yes | Details of the transaction to link |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StringIdResponse&#124;error</code> The linked transaction's id

**Sample code:**

```ballerina
one:ReceiptTransactionLinkInput payload = {
    transactionType: "Estimate",
    transactionAmount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:StringIdResponse stringIdResponse = check reckon->createReceiptTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Delete an existing receipt's linked transaction</summary>

<div>

Deletes an existing receipt's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `linkId` | <code>string</code> | Yes | The receipt's allocation link id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteReceiptTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing receipt's linked transaction</summary>

<div>

Updates selected fields of an existing receipt's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `receiptId` | <code>string</code> | Yes | The receipt's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `payload` | <code>ReceiptTransactionLinkPatch</code> | Yes | Details of the linked transaction to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ReceiptTransactionLinkPatch payload = {};
check reckon->modifyReceiptTransactionLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Recurring Transaction Groups Operations

<details>
<summary>Get a list of recurring transaction groups</summary>

<div>

Gets a list of recurring transaction groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListRecurringTransactionGroupsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of groups per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>RecurringTransactionGroups&#124;error</code> A paged list of recurring transaction groups for the specified book

**Sample code:**

```ballerina
one:RecurringTransactionGroups recurringTransactionGroups = check reckon->listRecurringTransactionGroups(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "usageCount": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new recurring transaction group</summary>

<div>

Creates a new recurring transaction group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>RecurringTransactionGroupInput</code> | Yes | Details of the new group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the group that has been created

**Sample code:**

```ballerina
one:RecurringTransactionGroupInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->createRecurringTransactionGroup(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a recurring transaction group</summary>

<div>

Gets a recurring transaction group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `groupId` | <code>string</code> | Yes | The group's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>RecurringTransactionGroup&#124;error</code> The requested recurring transaction group

**Sample code:**

```ballerina
one:RecurringTransactionGroup recurringTransactionGroup = check reckon->getRecurringTransactionGroup(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usageCount": 1
}
```

</div>

</details>

<details>
<summary>Update an existing recurring transaction group</summary>

<div>

Updates an existing recurring transaction group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `groupId` | <code>string</code> | Yes | The group's id |
| `payload` | <code>RecurringTransactionGroupPut</code> | Yes | Details of the updated group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:RecurringTransactionGroupPut payload = {
    name: "Sample name"
};
check reckon->updateRecurringTransactionGroup(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing recurring transaction group</summary>

<div>

Deletes an existing recurring transaction group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `groupId` | <code>string</code> | Yes | The group's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteRecurringTransactionGroup(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Recurring Transactions Operations

<details>
<summary>Get a list of recurring transaction templates</summary>

<div>

Gets a list of recurring transaction templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListRecurringTransactionsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of recurring transactions per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>RecurringTransactionListItem[]&#124;error</code> A paged list of recurring transaction templates for the specified book

**Sample code:**

```ballerina
one:RecurringTransactionListItem[] recurringTransactionListItemList = check reckon->listRecurringTransactions(bookId, headers = authHeaders);
```

**Sample response:**

```json
[
  {
    "amount": 100.0,
    "contactId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "endDate": "2026-01-31",
    "contactName": "Contact name",
    "groupId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "nextTransactionDate": "2026-01-31",
    "frequency": "Frequency",
    "transactionType": "Invoice",
    "reference": "Reference",
    "recurringType": "Scheduled",
    "groupName": "Group name",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "startDate": "2026-01-31",
    "status": "Status"
  }
]
```

</div>

</details>

<details>
<summary>Create a new recurring transaction template</summary>

<div>

Creates a new recurring transaction template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>CreateRecurringTransactionRequest</code> | Yes | Details of the recurring transaction to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the recurring transaction template that has been created

**Sample code:**

```ballerina
one:CreateRecurringTransactionRequest payload = {};
one:IdResponse idResponse = check reckon->createRecurringTransaction(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a recurring transaction template</summary>

<div>

Gets a recurring transaction template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `id` | <code>string</code> | Yes | The recurring transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetRecurringTransactionQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `transactionType` | <code>RecurringTransactionType</code> | The type of the recurring transaction |

**Returns:** <code>RecurringTransactionDetail&#124;error</code> The recurring transaction template

**Sample code:**

```ballerina
one:RecurringTransactionDetail recurringTransactionDetail = check reckon->getRecurringTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "recurringType": "Scheduled",
  "transactionType": "Invoice",
  "template": {},
  "schedule": {
    "endCondition": {
      "type": "Unknown",
      "value": "Value"
    },
    "startDate": "2026-01-31",
    "frequency": {
      "type": "Unknown",
      "value": 1,
      "lastDayOfEachMonth": true
    }
  },
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "Active",
  "group": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing recurring transaction template</summary>

<div>

Updates an existing recurring transaction template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `id` | <code>string</code> | Yes | The recurring transaction's id |
| `payload` | <code>UpdateRecurringTransactionRequest</code> | Yes | Details of the recurring transaction to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateRecurringTransactionRequest payload = {};
check reckon->updateRecurringTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete a recurring transaction template</summary>

<div>

Deletes a recurring transaction template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `id` | <code>string</code> | Yes | The recurring transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the delete

**Sample code:**

```ballerina
check reckon->deleteRecurringTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Reports Operations

<details>
<summary>Get a list of reports</summary>

<div>

Gets a list of reports.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Reports&#124;error</code> A list of reports for the specified book

**Sample code:**

```ballerina
one:Reports reports = check reckon->listReports(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "description": "Description",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "favourite": true,
      "category": "Banking"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Resolve a report drilldown route</summary>

<div>

Resolves a report drilldown route.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `routeId` | <code>string</code> | Yes | The drilldown route token |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>DrilldownRouteResponse&#124;error</code> The resolved drilldown route

**Sample code:**

```ballerina
one:DrilldownRouteResponse drilldownRouteResponse = check reckon->resolveDrilldownRoute(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "url": "https://example.com/file.pdf",
  "status": "Allowed"
}
```

</div>

</details>

<details>
<summary>Get the payroll leave balances and accrual value report using a request body</summary>

<div>

Gets the payroll leave balances and accrual value report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetLeaveBalancesAccrualReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollLeaveBalancesAndAccrualValueReportParameters</code> | The report parameters |

**Returns:** <code>PayrollLeaveBalancesAndAccrualValueReportGroupedByPayItem&#124;error</code> The report

**Sample code:**

```ballerina
one:PayrollLeaveBalancesAndAccrualValueReportGroupedByPayItem payrollLeaveBalancesAndAccrualValueReportGroupedByPayItem = check reckon->getLeaveBalancesAccrualReport(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "metaData": {
    "period": "AsAtDate",
    "reportName": "Report name",
    "columns": [
      "OteValue"
    ],
    "companyName": "Company name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "groupBy": "PayItem",
    "bookName": "Book name",
    "asAtDate": "2026-01-31"
  },
  "data": {
    "reportTotals": {
      "totalValue": 100.0,
      "leaveBalance": 100.0,
      "oteValue": 100.0,
      "leaveLoadingValue": 100.0
    }
  },
  "message": "Message"
}
```

</div>

</details>

<details>
<summary>Get the payroll leave balances and accrual value report</summary>

<div>

Gets the payroll leave balances and accrual value report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetLeaveBalancesAccrualReportWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollLeaveBalancesAndAccrualValueReportParameters</code> | The report parameters |

**Returns:** <code>PayrollLeaveBalancesAndAccrualValueReportGroupedByPayItem&#124;error</code> The report

**Sample code:**

```ballerina
one:PayrollLeaveBalancesAndAccrualValueReportGroupedByPayItem payrollLeaveBalancesAndAccrualValueReportGroupedByPayItem = check reckon->getLeaveBalancesAccrualReportWithBody(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "metaData": {
    "period": "AsAtDate",
    "reportName": "Report name",
    "columns": [
      "OteValue"
    ],
    "companyName": "Company name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "groupBy": "PayItem",
    "bookName": "Book name",
    "asAtDate": "2026-01-31"
  },
  "data": {
    "reportTotals": {
      "totalValue": 100.0,
      "leaveBalance": 100.0,
      "oteValue": 100.0,
      "leaveLoadingValue": 100.0
    }
  },
  "message": "Message"
}
```

</div>

</details>

<details>
<summary>Get the payroll detail report using a request body</summary>

<div>

Gets the payroll detail report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPayrollDetailReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollDetailReportParameters</code> | The report parameters |

**Returns:** <code>PayrollDetailReport&#124;error</code> The report

**Sample code:**

```ballerina
one:PayrollDetailReport payrollDetailReport = check reckon->getPayrollDetailReport(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "metaData": {
    "fromDate": "2026-01-31",
    "period": "AllDates",
    "reportName": "Report name",
    "columns": [
      "Dates"
    ],
    "companyName": "Company name",
    "toDate": "2026-01-31",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "bookName": "Book name"
  },
  "message": "Message"
}
```

</div>

</details>

<details>
<summary>Get the payroll detail report</summary>

<div>

Gets the payroll detail report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPayrollDetailReportWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollDetailReportParameters</code> | The report parameters |

**Returns:** <code>PayrollDetailReport&#124;error</code> The report

**Sample code:**

```ballerina
one:PayrollDetailReport payrollDetailReport = check reckon->getPayrollDetailReportWithBody(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "metaData": {
    "fromDate": "2026-01-31",
    "period": "AllDates",
    "reportName": "Report name",
    "columns": [
      "Dates"
    ],
    "companyName": "Company name",
    "toDate": "2026-01-31",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "bookName": "Book name"
  },
  "message": "Message"
}
```

</div>

</details>

<details>
<summary>Get the payroll transactions summary report using a request body</summary>

<div>

Gets the payroll transactions summary report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPayrollTransactionsSummaryReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollTransactionsSummaryReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getPayrollTransactionsSummaryReport(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the payroll transactions summary report</summary>

<div>

Gets the payroll transactions summary report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetPayrollTxnSummaryReportWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>PayrollTransactionsSummaryReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getPayrollTxnSummaryReportWithBody(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the super transactions report using a request body</summary>

<div>

Gets the super transactions report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperTransactionsReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>SuperTransactionsReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getSuperTransactionsReport(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the super transactions report</summary>

<div>

Gets the super transactions report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperTransactionsReportWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>SuperTransactionsReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getSuperTransactionsReportWithBody(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the timesheet report using a request body</summary>

<div>

Gets the timesheet report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetTimesheetReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>TimesheetReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getTimesheetReport(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the timesheet report</summary>

<div>

Gets the timesheet report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetTimesheetReportWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>TimesheetReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getTimesheetReportWithBody(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the super contributions by employee report using a request body</summary>

<div>

Gets the super contributions by employee report using a request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperContributionsByEmployeeReportQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>SuperContributionsByEmployeeReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getSuperContributionsByEmployeeReport(bookId, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the super contributions by employee report</summary>

<div>

Gets the super contributions by employee report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperContribByEmployeeWithBodyQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `download` | <code>boolean</code> | Whether the result is for download. If true, a ContentDisposition header will be added |
| `format` | <code>string?</code> | The format to use, e.g. pdf |
| `parameters` | <code>SuperContributionsByEmployeeReportParameters</code> | The report parameters |

**Returns:** <code>error?</code> The report

**Sample code:**

```ballerina
check reckon->getSuperContribByEmployeeWithBody(bookId, headers = authHeaders);
```

</div>

</details>

#### Roles Operations

<details>
<summary>Get a list of roles</summary>

<div>

Gets a list of roles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListRolesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of roles per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Roles&#124;error</code> A paged list of roles for the specified book

**Sample code:**

```ballerina
one:Roles roles = check reckon->listRoles(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "systemRole": true,
      "name": "Sample name",
      "description": "Description",
      "id": 1
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new custom role</summary>

<div>

Create a new custom role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>RoleInput</code> | Yes | Details of the role to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdIntResponse&#124;error</code> The id of the role that has been created

**Sample code:**

```ballerina
one:RoleInput payload = {};
one:IdIntResponse idIntResponse = check reckon->createRole(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": 1
}
```

</div>

</details>

<details>
<summary>Get a role</summary>

<div>

Gets a role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `roleId` | <code>int:Signed32</code> | Yes | The role's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Role&#124;error</code> The requested role

**Sample code:**

```ballerina
one:Role role = check reckon->getRole(bookId, 1, headers = authHeaders);
```

**Sample response:**

```json
{
  "systemRole": true,
  "permissions": {
    "projects": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "moneyOutSettings": {
      "view": true,
      "edit": true
    },
    "uninvoicedAmountsByCustomerReport": {
      "view": true,
      "export": true
    },
    "agedDebtorsTransactionsReport": {
      "view": true,
      "export": true
    },
    "bankAccounts": {
      "reconcile": true,
      "view": true,
      "import": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "taxSettings": {
      "canDeleteCodeGroup": true,
      "view": true,
      "edit": true
    },
    "trialBalanceReport": {
      "view": true,
      "export": true
    },
    "payrollSummaryReport": {
      "view": true,
      "export": true
    },
    "superStream": {
      "view": true,
      "edit": true,
      "canLodge": true,
      "create": true,
      "delete": true
    },
    "customerTransactionsReport": {
      "view": true,
      "export": true
    },
    "invoices": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "terms": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "timeEntries": {
      "assignPayItem": true,
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "manage": true
    },
    "accountEnquiryReport": {
      "view": true,
      "export": true
    },
    "payrollSettings": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "transactionLineItemsReport": {
      "view": true,
      "export": true
    },
    "customerListReport": {
      "view": true,
      "export": true
    },
    "reportSettings": {
      "view": true,
      "edit": true
    },
    "supplierListReport": {
      "view": true,
      "export": true
    },
    "invoiceListReport": {
      "view": true,
      "export": true
    },
    "projectListReport": {
      "view": true,
      "export": true
    },
    "bankStatementReport": {
      "view": true,
      "export": true
    },
    "payrollPayments": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "vat": {
      "print": true,
      "view": true,
      "authorise": true,
      "submit": true
    },
    "journals": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true
    },
    "topExpenseAccountsReport": {
      "view": true,
      "export": true
    },
    "balanceSheetReport": {
      "view": true,
      "export": true
    },
    "uninvoicedTransactionsByProjectReport": {
      "view": true,
      "export": true
    },
    "classifications": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "itemListReport": {
      "view": true,
      "export": true
    },
    "statementSettings": {
      "view": true,
      "edit": true
    },
    "topSuppliersReport": {
      "view": true,
      "export": true
    },
    "items": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "ledgerTransactionsReport": {
      "view": true,
      "export": true
    },
    "payrollItems": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "payments": {
      "print": true,
      "view": true,
      "edit": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "agedDebtorsSummaryReport": {
      "view": true,
      "export": true
    },
    "taxCodeListReport": {
      "view": true,
      "export": true
    },
    "customers": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "departments": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "topCustomersReport": {
      "view": true,
      "export": true
    },
    "receiptListReport": {
      "view": true,
      "export": true
    },
    "payrollEmployeeListReport": {
      "view": true,
      "export": true
    },
    "uninvoicedTransactionsByCustomerReport": {
      "view": true,
      "export": true
    },
    "payrollDetailReport": {
      "view": true,
      "export": true
    },
    "paymentListReport": {
      "view": true,
      "export": true
    },
    "estimateListReport": {
      "view": true,
      "export": true
    },
    "employeeListReport": {
      "view": true,
      "export": true
    },
    "uninvoicedAmountsByProjectReport": {
      "view": true,
      "export": true
    },
    "accounts": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "contacts": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "moneyInSettings": {
      "view": true,
      "edit": true
    },
    "superContributionsByEmployeeReport": {
      "view": true,
      "export": true
    },
    "customerStatements": {
      "create": true
    },
    "suppliers": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "emailSettings": {
      "view": true,
      "edit": true
    },
    "payrollAdjustments": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "documentStorage": {
      "download": true,
      "upload": true,
      "delete": true
    },
    "taxCodeTransactionsReport": {
      "view": true,
      "export": true
    },
    "bankTransfers": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "paySlips": {
      "view": true,
      "print": true,
      "email": true,
      "manage": true
    },
    "contactDetailTypes": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "gstSummaryReport": {
      "view": true,
      "export": true
    },
    "tpar": {
      "print": true,
      "view": true,
      "edit": true,
      "create": true,
      "lodge": true,
      "delete": true,
      "email": true
    },
    "expenseClaimTransactionsReport": {
      "view": true,
      "export": true
    },
    "bankReconciliationReport": {
      "view": true,
      "export": true
    },
    "supplierTransactionsReport": {
      "view": true,
      "export": true
    },
    "bankPayments": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "estimates": {
      "print": true,
      "view": true,
      "edit": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "superFunds": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "superTransactionsReport": {
      "view": true,
      "export": true
    },
    "taxCodeExceptionReport": {
      "view": true,
      "export": true
    },
    "expenseClaimListReport": {
      "view": true,
      "export": true
    },
    "timeEntriesReport": {
      "view": true,
      "export": true
    },
    "agedCreditorsTransactionsReport": {
      "view": true,
      "export": true
    },
    "users": {
      "editOtherUser": true,
      "view": true,
      "edit": true,
      "create": true,
      "invite": true,
      "delete": true
    },
    "creditNotes": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "budgets": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "recurringTransactions": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "employees": {
      "view": true,
      "edit": true,
      "create": true,
      "viewOwnDetails": true,
      "managePayrollEmployeeDetails": true,
      "delete": true,
      "editOwnDetails": true
    },
    "agedCreditorsSummaryReport": {
      "view": true,
      "export": true
    },
    "budgetsReport": {
      "view": true,
      "export": true
    },
    "payrollTransactionSummaryReport": {
      "view": true,
      "export": true
    },
    "billListReport": {
      "view": true,
      "export": true
    },
    "roles": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "payrollEmployeeLeaveTakenReport": {
      "view": true,
      "export": true
    },
    "topIncomeAccountsReport": {
      "view": true,
      "export": true
    },
    "journalListReport": {
      "view": true,
      "export": true
    },
    "activityStatements": {
      "print": true,
      "view": true,
      "edit": true,
      "create": true,
      "lodge": true,
      "delete": true,
      "email": true
    },
    "supplierCreditNotes": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true
    },
    "emails": {
      "viewHistory": true,
      "resend": true
    },
    "accountListReport": {
      "view": true,
      "export": true
    },
    "leaveRequests": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "payrollPaymentSummaries": {
      "view": true,
      "edit": true,
      "create": true,
      "delete": true
    },
    "bookSettings": {
      "view": true,
      "edit": true
    },
    "expenseClaimSettings": {
      "view": true,
      "edit": true
    },
    "bills": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "salesByItemReport": {
      "view": true,
      "export": true
    },
    "restHooks": {
      "modify": true
    },
    "payrollPaymentScheduleReport": {
      "view": true,
      "export": true
    },
    "payruns": {
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "manage": true
    },
    "payrollLeaveBalancesReport": {
      "view": true,
      "export": true
    },
    "payrollEmployeeEarningsSummaryReport": {
      "view": true,
      "export": true
    },
    "receipts": {
      "print": true,
      "view": true,
      "edit": true,
      "create": true,
      "delete": true,
      "email": true
    },
    "singleTouchPayroll": {
      "view": true,
      "edit": true,
      "create": true,
      "send": true
    },
    "expenseClaims": {
      "print": true,
      "view": true,
      "edit": true,
      "approve": true,
      "create": true,
      "delete": true,
      "email": true,
      "manage": true
    },
    "profitAndLossReport": {
      "view": true,
      "export": true
    },
    "timeSettings": {
      "view": true,
      "edit": true
    }
  },
  "name": "Sample name",
  "description": "Description",
  "id": 1,
  "users": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Delete an existing role</summary>

<div>

Deletes an existing role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `roleId` | <code>int:Signed32</code> | Yes | The role's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteRole(bookId, 1, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing custom role</summary>

<div>

Updates selected fields of an existing custom role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `roleId` | <code>int:Signed32</code> | Yes | The role's id |
| `payload` | <code>RolePatch</code> | Yes | Details of the role to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:RolePatch payload = {};
check reckon->modifyRole(bookId, 1, payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Link a user to a role</summary>

<div>

Links a user to a role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `roleId` | <code>int:Signed32</code> | Yes | The role's id |
| `userId` | <code>string</code> | Yes | The user's id to be linked to the role |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking an user to a role

**Sample code:**

```ballerina
check reckon->linkUserToRole(bookId, 1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink a user from a role</summary>

<div>

Unlinks a user from a role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `roleId` | <code>int:Signed32</code> | Yes | The role's id |
| `userId` | <code>string</code> | Yes | The user's id linked to the role |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkRoleDepartmentLinkedEmployee(bookId, 1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Sales Orders Operations

<details>
<summary>Get a list of sales orders</summary>

<div>

Gets a list of sales orders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSalesOrdersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of sales orders per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SalesOrders&#124;error</code> A paged list of sales orders for the specified book

**Sample code:**

```ballerina
one:SalesOrders salesOrders = check reckon->listSalesOrders(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "hasLinkedInvoices": true,
      "amountTaxStatus": "NonTaxed",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "reference": "Reference",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "salesOrderNumber": "0400000000",
      "paymentDetails": "Payment details",
      "customerPurchaseOrderNumber": "0400000000",
      "totalBalance": 100.0,
      "lastEmailStoreId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalAmount": 100.0,
      "emailStatus": "Unsent",
      "salesOrderDate": "2026-01-31",
      "sendDateTimeUTC": "2026-01-31T09:30:00Z",
      "totalTaxAmount": 100.0,
      "totalInvoiced": 100.0,
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new sales order</summary>

<div>

Creates a new sales order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SalesOrderInput</code> | Yes | Details of the new sales order |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the sales order that has been created

**Sample code:**

```ballerina
one:SalesOrderInput payload = {
    lineItems: [{
        lineNumber: 1
    }],
    salesOrderDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    customer: "Customer"
};
one:IdResponse idResponse = check reckon->createSalesOrder(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a sales order</summary>

<div>

Gets a sales order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `salesOrderId` | <code>string</code> | Yes | The sales order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SalesOrder&#124;error</code> The requested sales order

**Sample code:**

```ballerina
one:SalesOrder salesOrder = check reckon->getSalesOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "hasLinkedInvoices": true,
  "attachments": [
    {
      "fileSize": 1,
      "name": "Sample name",
      "isShareable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/file.pdf"
    }
  ],
  "amountTaxStatus": "NonTaxed",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "reference": "Reference",
  "lineItems": [
    {
      "closeStatus": "Open",
      "taxIsModified": true,
      "invoiced": 100.0,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "isFullWidthDescription": true,
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "salesOrderNumber": "0400000000",
  "paymentDetails": "Payment details",
  "customerPurchaseOrderNumber": "0400000000",
  "totalBalance": 100.0,
  "lastEmailStoreId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "totalAmount": 100.0,
  "emailStatus": "Unsent",
  "salesOrderDate": "2026-01-31",
  "sendDateTimeUTC": "2026-01-31T09:30:00Z",
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "totalTaxAmount": 100.0,
  "totalInvoiced": 100.0,
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing sales order</summary>

<div>

Updates an existing sales order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `salesOrderId` | <code>string</code> | Yes | The sales order's id |
| `payload` | <code>SalesOrderPut</code> | Yes | The sales order details |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SalesOrderPut payload = {
    lineItems: [{
        lineNumber: 1
    }],
    salesOrderDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    customer: "Customer"
};
check reckon->updateSalesOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing sales order</summary>

<div>

Deletes an existing sales order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `salesOrderId` | <code>string</code> | Yes | The sales order's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSalesOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing sales order</summary>

<div>

Updates selected fields of an existing sales order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `salesOrderId` | <code>string</code> | Yes | The sales order's id |
| `payload` | <code>SalesOrderPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SalesOrderPatch payload = {};
check reckon->modifySalesOrder(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Super Statutory Rates Operations

<details>
<summary>Get a list of super statutory rates</summary>

<div>

Gets a list of super statutory rates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperStatutoryRatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super statutory rates per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SuperStatutoryRates&#124;error</code> A paged list of super statutory rates for the specified book

**Sample code:**

```ballerina
one:SuperStatutoryRates superStatutoryRates = check reckon->listSuperStatutoryRates(headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "statutoryRate": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "validFrom": "Valid from",
      "validTo": "Valid to"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a super statutory rate</summary>

<div>

Gets a super statutory rate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperStatutoryRateQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `basedate` | <code>string?</code> | A base date |

**Returns:** <code>SuperStatutoryRate&#124;error</code> A super statutory rate

**Sample code:**

```ballerina
one:SuperStatutoryRate superStatutoryRate = check reckon->getSuperStatutoryRate(headers = authHeaders);
```

**Sample response:**

```json
{
  "statutoryRate": 100.0,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "validFrom": "Valid from",
  "validTo": "Valid to"
}
```

</div>

</details>

#### Stock Adjustments Operations

<details>
<summary>Get a list of stock adjustments</summary>

<div>

Gets a list of stock adjustments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListStockAdjustmentsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of stock adjustments per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>StockAdjustments&#124;error</code> A paged list of stock adjustments for the specified book

**Sample code:**

```ballerina
one:StockAdjustments stockAdjustments = check reckon->listStockAdjustments(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "date": "2026-01-31",
      "adjustmentNumber": "0400000000",
      "adjustmentType": "OpeningBalance",
      "description": "Description",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new stock adjustment</summary>

<div>

Creates a new stock adjustment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>StockAdjustmentInput</code> | Yes | Details of the new stock adjustment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the stock adjustment that has been created

**Sample code:**

```ballerina
one:StockAdjustmentInput payload = {};
one:IdResponse idResponse = check reckon->createStockAdjustment(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a stock adjustment</summary>

<div>

Gets a stock adjustment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `adjustmentId` | <code>string</code> | Yes | The stock adjustment's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StockAdjustment&#124;error</code> The requested stockadjustments

**Sample code:**

```ballerina
one:StockAdjustment stockAdjustment = check reckon->getStockAdjustment(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "date": "2026-01-31",
  "lineItems": [
    {
      "quantityIncrease": 100.0,
      "valueIncrease": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "adjustmentNumber": "0400000000",
  "adjustmentType": "OpeningBalance",
  "description": "Description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "account": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

#### Superfund Providers Operations

<details>
<summary>Get a list of super fund providers</summary>

<div>

Gets a list of super fund providers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperfundProvidersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super fund providers per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SuperfundProviders&#124;error</code> A paged list of super fund providers for the specified book

**Sample code:**

```ballerina
one:SuperfundProviders superfundProviders = check reckon->listSuperfundProviders(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "abn": "Abn",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Search for a list of super fund providers that contain the specified search text</summary>

<div>

Searches for a list of super fund providers that contain the specified search text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperfundProviderSearch</code> | Yes | The search criteria, including the text to search for and the maximum number of providers to return |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperfundProviders&#124;error</code> A paged list of super fund providers for the specified book

**Sample code:**

```ballerina
one:SuperfundProviderSearch payload = {};
one:SuperfundProviders superfundProviders = check reckon->searchSuperfundProvidersWithBody(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "abn": "Abn",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a list of super fund providers having a product with the provided USI</summary>

<div>

Gets a list of super fund providers having a product with the provided USI.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book Id |
| `usi` | <code>string</code> | Yes | The USI of a fund product |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetSuperfundProvidersHavingUsiQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super fund providers having a product with the provided USI per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SuperfundProviders&#124;error</code> A paged list of super fund providers having a product with the provided USI for the specified book

**Sample code:**

```ballerina
one:SuperfundProviders superfundProviders = check reckon->getSuperfundProvidersHavingUsi(bookId, "Usi", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "abn": "Abn",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a super fund provider</summary>

<div>

Gets a super fund provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundProviderId` | <code>string</code> | Yes | The super fund provider's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperfundProvider&#124;error</code> The requested super fund provider

**Sample code:**

```ballerina
one:SuperfundProvider superfundProvider = check reckon->getSuperfundProvider(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "abn": "Abn",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Get a list of a super fund provider's products</summary>

<div>

Gets a list of a super fund provider's products.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundProviderId` | <code>string</code> | Yes | The super fund provider's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperfundProviderProductsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super fund provider products per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SuperfundProviderProducts&#124;error</code> A paged list of a super fund provider's products for the specified book

**Sample code:**

```ballerina
one:SuperfundProviderProducts superfundProviderProducts = check reckon->listSuperfundProviderProducts(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "spin": "Spin",
      "name": "Sample name",
      "usi": "Usi",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a super fund provider's product</summary>

<div>

Gets a super fund provider's product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundProviderId` | <code>string</code> | Yes | The super fund provider's id |
| `productId` | <code>string</code> | Yes | The super fund product's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperfundProviderProduct&#124;error</code> The requested super fund product

**Sample code:**

```ballerina
one:SuperfundProviderProduct superfundProviderProduct = check reckon->getSuperfundProviderProduct(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "spin": "Spin",
  "name": "Sample name",
  "usi": "Usi",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a super fund product</summary>

<div>

Gets a super fund product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `productId` | <code>string</code> | Yes | The super fund product's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperfundProviderProduct&#124;error</code> The requested super fund product

**Sample code:**

```ballerina
one:SuperfundProviderProduct superfundProviderProduct = check reckon->getSuperfundProduct(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "spin": "Spin",
  "name": "Sample name",
  "usi": "Usi",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Search for a list of super fund products that contain the specified search text</summary>

<div>

Searches for a list of super fund products that contain the specified search text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperfundSearch</code> | Yes | The search criteria, including the text to search for and the maximum number of products to return |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperfundProviderProducts&#124;error</code> A paged list of super fund products for the specified book

**Sample code:**

```ballerina
one:SuperfundSearch payload = {};
one:SuperfundProviderProducts superfundProviderProducts = check reckon->searchSuperfundProductsWithBody(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "spin": "Spin",
      "name": "Sample name",
      "usi": "Usi",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Request the addition of a super fund provider</summary>

<div>

Requests the addition of a super fund provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperfundProviderAddRequestInput</code> | Yes | The details of the superfund provider to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperfundProviderAddRequestInput payload = {
    name: "Sample name",
    abn: "Abn"
};
check reckon->requestNewSuperfundProvider(bookId, payload, headers = authHeaders);
```

</div>

</details>

#### Superfunds Operations

<details>
<summary>Get a list of super funds</summary>

<div>

Gets a list of super funds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperfundsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>Superfunds&#124;error</code> A paged list of super funds for the specified book

**Sample code:**

```ballerina
one:Superfunds superfunds = check reckon->listSuperfunds(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "businessNumber": "0400000000",
      "branch": "Branch",
      "organisationName": "Organisation name",
      "balance": 100.0,
      "name": "Sample name",
      "businessNumber2": "0400000000",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "businessNumber1": "0400000000",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new super fund</summary>

<div>

Creates a new super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperfundInput</code> | Yes | Details of the new super fund |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateSuperfundQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdNameResponse&#124;error</code> The id of the super fund that has been created

**Sample code:**

```ballerina
one:SuperfundInput payload = {
    name: "Sample name"
};
one:IdNameResponse idNameResponse = check reckon->createSuperfund(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a super fund</summary>

<div>

Gets a super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Superfund&#124;error</code> The requested super fund

**Sample code:**

```ballerina
one:Superfund superfund = check reckon->getSuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "superfundDetails": {
    "isDefaultFundEntity": true,
    "superfundProvider": {
      "employerNumber": "0400000000"
    },
    "smsf": {
      "electronicServiceAddress": "Electronic service address",
      "fundName": "Fund name"
    }
  },
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "businessNumber": "0400000000",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "branch": "Branch",
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "bankDetails": {
    "bankBranchNumber": "0400000000",
    "name": "Sample name",
    "bankAccountNumber": "0400000000"
  },
  "organisationName": "Organisation name",
  "balance": 100.0,
  "name": "Sample name",
  "businessNumber2": "0400000000",
  "entityTypes": {
    "isCustomer": true,
    "isEmployee": true,
    "isSupplier": true,
    "isSuperfund": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "businessNumber1": "0400000000",
  "employees": [
    {
      "firstName": "First name",
      "lastName": "Last name",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "contacts": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing super fund</summary>

<div>

Updates an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>SuperfundInput</code> | Yes | Details of the updated super fund |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateSuperfundQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperfundInput payload = {
    name: "Sample name"
};
check reckon->updateSuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing super fund</summary>

<div>

Deletes an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing super fund</summary>

<div>

Updates selected fields of an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>SuperfundPatch</code> | Yes | Details of the updated super fund to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifySuperfundQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperfundPatch payload = {};
check reckon->modifySuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a super fund's linked contacts</summary>

<div>

Gets a super fund's linked contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperfundsLinkedContactsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super fund's contact per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Contacts&#124;error</code> A paged list of super fund's linked contacts for the specified book

**Sample code:**

```ballerina
one:Contacts contacts = check reckon->listSuperfundsLinkedContacts(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "salutation": "Salutation",
      "position": "Position",
      "department": "Department",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new contact and links it to the super fund</summary>

<div>

Creates a new contact and links it to the super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>LinkedContactInput</code> | Yes | Details of the new contact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the contact that has been created

**Sample code:**

```ballerina
one:LinkedContactInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->addNewContactToSuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a super fund's linked contact</summary>

<div>

Gets a super fund's linked contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `contactId` | <code>string</code> | Yes | The super fund's linked contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Contact&#124;error</code> A super fund's linked contact for the specified book

**Sample code:**

```ballerina
one:Contact contact = check reckon->getSuperfundsLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "organisation": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "salutation": "Salutation",
  "position": "Position",
  "department": "Department",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Link an existing contact to a specified super fund</summary>

<div>

Links an existing contact to a specified super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `contactId` | <code>string</code> | Yes | The contact's id to be linked to the super fund |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking an existing contact to a super fund

**Sample code:**

```ballerina
check reckon->linkExistingContactToSuperfund(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink a specified super fund's linked contact from that super fund</summary>

<div>

Unlinks a specified super fund's linked contact from that super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `contactId` | <code>string</code> | Yes | The super fund's linked contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkSuperfundsLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a super fund's phone numbers</summary>

<div>

Gets a super fund's phone numbers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumbers&#124;error</code> The requested super fund's phone numbers

**Sample code:**

```ballerina
one:PhoneNumbers phoneNumbers = check reckon->listSuperfundPhoneNumbers(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new phone number to an existing super fund</summary>

<div>

Adds a new phone number to an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>PhoneNumberInput</code> | Yes | Details of the phone number to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the phone number type that has been created

**Sample code:**

```ballerina
one:PhoneNumberInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createSuperfundPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a super fund's phone number</summary>

<div>

Get a super fund's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumber&#124;error</code> The super fund's specific phone number

**Sample code:**

```ballerina
one:PhoneNumber phoneNumber = check reckon->getSuperfundPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "number": "0400000000",
  "areaCode": "Area code",
  "extension": "Extension",
  "countryCode": "Country code",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing super fund phone number</summary>

<div>

Updates an existing super fund phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `payload` | <code>UpdatePhoneNumberInput</code> | Yes | Details of the phone number to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdatePhoneNumberInput payload = {};
check reckon->updateSuperfundPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing super fund phone number</summary>

<div>

Deletes an existing super fund phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The phone number type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperfundPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing super fund phone number</summary>

<div>

Updates selected fields of an existing super fund phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `payload` | <code>PhoneNumberPatch</code> | Yes | Details of the phone number to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PhoneNumberPatch payload = {};
check reckon->modifySuperfundPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a super fund's addresses</summary>

<div>

Gets a super fund's addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Addresses&#124;error</code> The requested super fund's addresses

**Sample code:**

```ballerina
one:Addresses addresses = check reckon->listSuperfundAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new address to an existing super fund</summary>

<div>

Adds a new address to an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>AddressInput</code> | Yes | The details of the address to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the address type that has been created

**Sample code:**

```ballerina
one:AddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createSuperfundAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a super fund's address</summary>

<div>

Gets a super fund's address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The type of address by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Address&#124;error</code> The super fund's requested address

**Sample code:**

```ballerina
one:Address address = check reckon->getSuperfundAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": "Country",
  "town": "Town",
  "postcode": "Postcode",
  "suburb": "Suburb",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "State",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "line3": "Line 3",
  "line2": "Line 2",
  "line1": "Line 1"
}
```

</div>

</details>

<details>
<summary>Update an existing super fund address</summary>

<div>

Updates an existing super fund address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>UpdateAddressInput</code> | Yes | The address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateAddressInput payload = {};
check reckon->updateSuperfundAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing super fund address</summary>

<div>

Deletes an existing super fund address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperfundAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing super fund address</summary>

<div>

Updates selected fields of an existing super fund address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `payload` | <code>AddressPatch</code> | Yes | Details of the super fund's address to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressPatch payload = {};
check reckon->modifySuperfundAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a super fund's electronic addresses</summary>

<div>

Gets a super fund's electronic addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddresses&#124;error</code> The requested super fund's electronic addresses

**Sample code:**

```ballerina
one:ElectronicAddresses electronicAddresses = check reckon->listSuperfundElectronicAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new electronic address to an existing super fund</summary>

<div>

Adds a new electronic address to an existing super fund.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `payload` | <code>ElectronicAddressInput</code> | Yes | The details of the electronic address to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the electronic address type that has been created

**Sample code:**

```ballerina
one:ElectronicAddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createSuperfundElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a super fund's electronic address</summary>

<div>

Gets a super fund's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddress&#124;error</code> The super fund's requested electronic address

**Sample code:**

```ballerina
one:ElectronicAddress electronicAddress = check reckon->getSuperfundElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "address": "Address",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing super fund electronic address</summary>

<div>

Updates an existing super fund electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>UpdateElectronicAddressInput</code> | Yes | Details of the super fund's electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateElectronicAddressInput payload = {};
check reckon->updateSuperfundElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing super fund electronic address</summary>

<div>

Deletes an existing super fund electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperfundElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing super fund electronic address</summary>

<div>

Updates selected fields of an existing super fund electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superfundId` | <code>string</code> | Yes | The super fund's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>ElectronicAddressPatch</code> | Yes | Details of the super fund's electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressPatch payload = {};
check reckon->modifySuperfundElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

#### Super Streams Operations

<details>
<summary>Get a list of superstream batches</summary>

<div>

Gets a list of superstream batches.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuperStreamsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of superstream batches per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Superstreams&#124;error</code> A paged list of superstreams

**Sample code:**

```ballerina
one:Superstreams superstreams = check reckon->listSuperStreams(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "fromDate": "2026-01-31",
      "totalAmount": 100.0,
      "totalContributions": 100.0,
      "employeesCount": 1,
      "toDate": "2026-01-31",
      "description": "Description",
      "lodgedDate": "2026-01-31",
      "payrunId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subStatus": "Sub status",
      "status": "Draft"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new superstream</summary>

<div>

Creates a new superstream.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SuperstreamInput</code> | Yes | Details of the new superstream |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the superstream that has been created

**Sample code:**

```ballerina
one:SuperstreamInput payload = {
    fromDate: "2026-01-31",
    toDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createSuperstream(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a superstream batch</summary>

<div>

Gets a superstream batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Superstream&#124;error</code> A list of superstreams

**Sample code:**

```ballerina
one:Superstream superstream = check reckon->getSuperStream(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "fromDate": "2026-01-31",
  "lineItems": [
    {
      "ratePercent": 100.0,
      "amount": 100.0,
      "incompleteData": true,
      "rateAmount": 100.0,
      "payrunSuperLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "memberNumber": "0400000000",
      "paymentDate": "2026-01-31",
      "superType": "SuperGuarantee"
    }
  ],
  "totalAmount": 100.0,
  "totalContributions": 100.0,
  "employeesCount": 1,
  "toDate": "2026-01-31",
  "description": "Description",
  "lodgedDate": "2026-01-31",
  "payrunId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subStatus": "Sub status",
  "status": "Draft"
}
```

</div>

</details>

<details>
<summary>Update an existing superstream</summary>

<div>

Updates an existing superstream.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `payload` | <code>SuperstreamInput</code> | Yes | Details of the updated superstream |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperstreamInput payload = {
    fromDate: "2026-01-31",
    toDate: "2026-01-31"
};
check reckon->updateSuperStream(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing superstream</summary>

<div>

Deletes an existing superstream.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperstream(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a superstream</summary>

<div>

Updates selected fields of a superstream.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `payload` | <code>SuperstreamPatch</code> | Yes | Details of the updated superstream |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SuperstreamPatch payload = {};
check reckon->modifySuperstream(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a list of unlinked super transactions for a super stream batch</summary>

<div>

Gets a list of unlinked super transactions for a super stream batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListUnlinkedPayrunTransactionsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fromDate` | <code>string</code> | The date range start |
| `perPage` | <code>int:Signed32?</code> | The number of unlinked super transactions per page |
| `toDate` | <code>string</code> | The date range end |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SuperstreamUnlinkedPayruns&#124;error</code> A list of superstreams

**Sample code:**

```ballerina
one:SuperstreamUnlinkedPayruns superstreamUnlinkedPayruns = check reckon->listUnlinkedPayrunTransactions(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "payrunSuperLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "superType": "SuperGuarantee"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Generate a SAFF report</summary>

<div>

Generates a SAFF report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The saff generated for superstream

**Sample code:**

```ballerina
check reckon->generateSAFF(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing superstream line item</summary>

<div>

Deletes an existing superstream line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstream's id |
| `payrunSuperLineId` | <code>string</code> | Yes | The id of the payrun superstream line item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuperstreamLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the details of a superstream line item</summary>

<div>

Gets the details of a superstream line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superStreamId` | <code>string</code> | Yes | The superstream's id |
| `payrunSuperLineId` | <code>string</code> | Yes | The superstream's line item id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SuperstreamLineItem&#124;error</code> The superstream line item

**Sample code:**

```ballerina
one:SuperstreamLineItem superstreamLineItem = check reckon->getSuperstreamLineItemDetail(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "ratePercent": 100.0,
  "amount": 100.0,
  "superFundProvider": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "incompleteData": true,
  "rateAmount": 100.0,
  "superFundProviderProduct": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "employee": {
    "firstName": "First name",
    "lastName": "Last name",
    "incompleteData": true,
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "payrun": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "payrunSuperLineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "superfund": {
    "incompleteData": true,
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "businessNumber1": "0400000000"
  },
  "memberNumber": "0400000000",
  "paymentDate": "2026-01-31",
  "superType": "SuperGuarantee"
}
```

</div>

</details>

<details>
<summary>Create a new superstream line item</summary>

<div>

Creates a new superstream line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `superstreamId` | <code>string</code> | Yes | The superstreams's id |
| `payload` | <code>SuperstreamLineItemInput</code> | Yes | Details of the new superstream line item to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the creation

**Sample code:**

```ballerina
one:SuperstreamLineItemInput payload = {};
check reckon->linkSuperstreamLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Supplier Credit Notes Operations

<details>
<summary>Get a list of supplier credit notes</summary>

<div>

Gets a list of supplier credit notes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSupplierCreditNotesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of supplier credit notes per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>SupplierCreditNotes&#124;error</code> A paged list of supplier credit notes for the specified book

**Sample code:**

```ballerina
one:SupplierCreditNotes supplierCreditNotes = check reckon->listSupplierCreditNotes(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "amountTaxStatus": "NonTaxed",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "reference": "Reference",
      "totalAmount": 100.0,
      "balance": 100.0,
      "supplierCreditNoteDate": "2026-01-31",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "totalTaxAmount": 100.0,
      "supplierCreditNoteNumber": "0400000000",
      "status": "Unused"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new supplier credit note</summary>

<div>

Creates a new supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SupplierCreditNoteInput</code> | Yes | Details of the new supplier credit note |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the supplier credit note that has been created

**Sample code:**

```ballerina
one:SupplierCreditNoteInput payload = {
    lineItems: [{
        lineNumber: 1
    }],
    supplierCreditNoteDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier"
};
one:IdResponse idResponse = check reckon->createSupplierCreditNote(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a supplier credit note</summary>

<div>

Gets a supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SupplierCreditNote&#124;error</code> The requested supplier credit note

**Sample code:**

```ballerina
one:SupplierCreditNote supplierCreditNote = check reckon->getSupplierCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "accountsPayableLedgerAccount": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "amountTaxStatus": "NonTaxed",
  "createdDateTime": "2026-01-31T09:30:00Z",
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "reference": "Reference",
  "lineItems": [
    {
      "taxIsModified": true,
      "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Description",
      "lineNumber": 1,
      "taxAmount": 100.0
    }
  ],
  "totalAmount": 100.0,
  "balance": 100.0,
  "supplierCreditNoteDate": "2026-01-31",
  "supplier": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "shippingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "billingAddress": {
    "country": "Country",
    "town": "Town",
    "postcode": "Postcode",
    "suburb": "Suburb",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "State",
    "type": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "line3": "Line 3",
    "line2": "Line 2",
    "line1": "Line 1"
  },
  "totalTaxAmount": 100.0,
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "supplierCreditNoteNumber": "0400000000",
  "status": "Unused"
}
```

</div>

</details>

<details>
<summary>Update an existing supplier credit note</summary>

<div>

Updates an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `payload` | <code>SupplierCreditNotePut</code> | Yes | Details of the updated supplier credit note |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNotePut payload = {
    lineItems: [{
        lineNumber: 1
    }],
    supplierCreditNoteDate: "2026-01-31",
    amountTaxStatus: "NonTaxed",
    supplier: "Supplier"
};
check reckon->updateSupplierCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier credit note</summary>

<div>

Deletes an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSuppliersCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a supplier credit note</summary>

<div>

Updates selected fields of a supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `payload` | <code>SupplierCreditNotePatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNotePatch payload = {};
check reckon->modifySupplierCreditNote(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update an existing line item within an existing supplier credit note</summary>

<div>

Updates an existing line item within an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>SupplierCreditNoteLineItemInput</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNoteLineItemInput payload = {
    lineNumber: 1
};
check reckon->updateSupplierCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier credit note's line item</summary>

<div>

Deletes an existing supplier credit note's line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `lineItemId` | <code>string</code> | Yes | The supplier credit note line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSupplierCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the line item details of a supplier credit note</summary>

<div>

Gets the line item details of a supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `lineId` | <code>string</code> | Yes | The line item's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>SupplierCreditNoteLineItem&#124;error</code> A line item of a supplier credit note

**Sample code:**

```ballerina
one:SupplierCreditNoteLineItem supplierCreditNoteLineItem = check reckon->getSupplierCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "taxRate": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "percent": 100.0
  },
  "taxIsModified": true,
  "accountDetails": {
    "amount": 100.0,
    "quantity": 100.0,
    "ledgerAccount": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  },
  "lineId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "itemDetails": {
    "item": {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    "quantity": 100.0,
    "price": 100.0
  },
  "description": "Description",
  "lineNumber": 1,
  "taxAmount": 100.0,
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Create a new line item within an existing supplier credit note</summary>

<div>

Creates a new line item within an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `payload` | <code>SupplierCreditNoteLineItemInput</code> | Yes | Details of the new line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the line item that has been created

**Sample code:**

```ballerina
one:SupplierCreditNoteLineItemInput payload = {
    lineNumber: 1
};
one:IdResponse idResponse = check reckon->addLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Update selected fields of an existing line item within an existing supplier credit note</summary>

<div>

Updates selected fields of an existing line item within an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `lineItemId` | <code>string</code> | Yes | The line item's id |
| `payload` | <code>SupplierCreditNoteLineItemPatch</code> | Yes | Details of the line item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNoteLineItemPatch payload = {};
check reckon->modifySupplierCreditNoteLineItem(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update the amount of an existing transaction allocation linked to an existing supplier credit note</summary>

<div>

Updates the amount of an existing transaction allocation linked to an existing supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `linkId` | <code>string</code> | Yes | The linked transaction id |
| `payload` | <code>SupplierCreditNoteTransactionLinkPatch</code> | Yes | Details of transaction value |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierCreditNoteTransactionLinkPatch payload = {
    transactionAmount: 10.0
};
check reckon->modifySupplierCreditNoteTxnLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink an existing transaction from a supplier credit note</summary>

<div>

Unlinks an existing transaction from a supplier credit note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `suppliercreditnoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `linkId` | <code>string</code> | Yes | The link's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the request to unlink the transaction

**Sample code:**

```ballerina
check reckon->unlinkSupplierCreditNoteTransaction(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

#### Supplier Credit Note Payment Link Operations

<details>
<summary>Get an existing Supplier Credit Note's linked transaction</summary>

<div>

Gets an existing Supplier Credit Note's linked transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `linkId` | <code>string</code> | Yes | The linked transaction's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TransactionLink&#124;error</code> The linked transaction

**Sample code:**

```ballerina
one:TransactionLink transactionLink = check reckon->getSupplierCreditNotePaymentLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "transactionType": "Estimate",
  "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "transactionReference": "Transaction reference",
  "transactionNumber": "0400000000",
  "transactionAmount": 100.0,
  "href": "Href",
  "transactionDate": "2026-01-31",
  "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Supplier Credit Note Link Operations

<details>
<summary>Create a new supplier credit note transaction link</summary>

<div>

Creates a new supplier credit note transaction link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierCreditNoteId` | <code>string</code> | Yes | The supplier credit note's id |
| `payload` | <code>SupplierCreditNoteTransactionLinkInput</code> | Yes | Details of the transaction to link |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>StringIdResponse&#124;error</code> The linked transaction's id

**Sample code:**

```ballerina
one:SupplierCreditNoteTransactionLinkInput payload = {
    transactionType: "Estimate",
    transactionAmount: 10.0,
    transactionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
};
one:StringIdResponse stringIdResponse = check reckon->createSupplierCreditNoteLink(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Suppliers Operations

<details>
<summary>Get a list of suppliers</summary>

<div>

Gets a list of suppliers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuppliersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `perPage` | <code>int:Signed32?</code> | The number of suppliers per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>Suppliers&#124;error</code> A paged list of suppliers for the specified book

**Sample code:**

```ballerina
one:Suppliers suppliers = check reckon->listSuppliers(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "businessNumber": "0400000000",
      "branch": "Branch",
      "isCustomer": true,
      "organisationName": "Organisation name",
      "balance": 100.0,
      "name": "Sample name",
      "overdueBillCount": 1,
      "creditLimit": 100.0,
      "businessNumber2": "0400000000",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "businessNumber1": "0400000000",
      "isTpar": true,
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new supplier</summary>

<div>

Creates a new supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>SupplierInput</code> | Yes | Details of the new supplier |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>CreateSupplierQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>IdNameResponse&#124;error</code> The id of the supplier that has been created

**Sample code:**

```ballerina
one:SupplierInput payload = {
    name: "Sample name"
};
one:IdNameResponse idNameResponse = check reckon->createSupplier(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a supplier</summary>

<div>

Gets a supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Supplier&#124;error</code> The requested supplier

**Sample code:**

```ballerina
one:Supplier supplier = check reckon->getSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "businessNumber": "0400000000",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "branch": "Branch",
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "isCustomer": true,
  "bankDetails": {
    "bankBranchNumber": "0400000000",
    "name": "Sample name",
    "bankAccountNumber": "0400000000"
  },
  "organisationName": "Organisation name",
  "balance": 100.0,
  "name": "Sample name",
  "overdueBillCount": 1,
  "creditLimit": 100.0,
  "businessNumber2": "0400000000",
  "entityTypes": {
    "isCustomer": true,
    "isEmployee": true,
    "isSupplier": true,
    "isSuperfund": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "businessNumber1": "0400000000",
  "externalClient": {
    "tenancyId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "contacts": [
    {
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "isTpar": true,
  "paymentTerms": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Update an existing supplier</summary>

<div>

Updates an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The suppliers's id |
| `payload` | <code>SupplierInput</code> | Yes | Details of the updated supplier |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateSupplierQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierInput payload = {
    name: "Sample name"
};
check reckon->updateSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier</summary>

<div>

Deletes an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing supplier</summary>

<div>

Updates selected fields of an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>SupplierPatch</code> | Yes | Details of the supplier to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ModifySupplierQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `externalTenancyId` | <code>string?</code> | The external book/file/tenancy/etc's id |
| `externalResourceId` | <code>string?</code> | The external resource's id |
| `externalClientId` | <code>string</code> | The external client application's id |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:SupplierPatch payload = {};
check reckon->modifySupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a supplier's addresses</summary>

<div>

Gets a supplier's addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Addresses&#124;error</code> The requested supplier's addresses

**Sample code:**

```ballerina
one:Addresses addresses = check reckon->listSupplierAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new address to an existing supplier</summary>

<div>

Adds a new address to an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>AddressInput</code> | Yes | The address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressInput payload = {
    'type: "Type"
};
check reckon->createSupplierAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a supplier's address</summary>

<div>

Gets a supplier's address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The type of address by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Address&#124;error</code> The supplier's requested address

**Sample code:**

```ballerina
one:Address address = check reckon->getSupplierAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "country": "Country",
  "town": "Town",
  "postcode": "Postcode",
  "suburb": "Suburb",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "State",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "line3": "Line 3",
  "line2": "Line 2",
  "line1": "Line 1"
}
```

</div>

</details>

<details>
<summary>Update an existing supplier address</summary>

<div>

Updates an existing supplier address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The address type by name or id |
| `payload` | <code>UpdateAddressInput</code> | Yes | The address |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateAddressInput payload = {};
check reckon->updateSupplierAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier address</summary>

<div>

Deletes an existing supplier address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The address's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSupplierAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing supplier address</summary>

<div>

Updates selected fields of an existing supplier address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The address type by name or id |
| `payload` | <code>AddressPatch</code> | Yes | Details of the supplier's address to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:AddressPatch payload = {};
check reckon->modifySupplierAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get the supplier's linked contacts</summary>

<div>

Gets the supplier's linked contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSuppliersLinkedContactsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of supplier's contact per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Contacts&#124;error</code> The requested supplier's linked contacts

**Sample code:**

```ballerina
one:Contacts contacts = check reckon->listSuppliersLinkedContacts(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "notes": "Notes",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "createdDateTime": "2026-01-31T09:30:00Z",
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "salutation": "Salutation",
      "position": "Position",
      "department": "Department",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new contact and links it to the supplier</summary>

<div>

Creates a new contact and links it to the supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>LinkedContactInput</code> | Yes | Details of the new contact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the contact that has been created

**Sample code:**

```ballerina
one:LinkedContactInput payload = {
    name: "Sample name"
};
one:IdResponse idResponse = check reckon->addNewContactToSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a supplier's linked contact details</summary>

<div>

Gets a supplier's linked contact details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `contactId` | <code>string</code> | Yes | The supplier's linked contact id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Contact&#124;error</code> The requested supplier's linked contact

**Sample code:**

```ballerina
one:Contact contact = check reckon->getSuppliersLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "addresses": [
    {
      "country": "Country",
      "town": "Town",
      "postcode": "Postcode",
      "suburb": "Suburb",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": "State",
      "line3": "Line 3",
      "line2": "Line 2",
      "line1": "Line 1"
    }
  ],
  "notes": "Notes",
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "organisation": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "createdDateTime": "2026-01-31T09:30:00Z",
  "electronicAddresses": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "phoneNumbers": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "salutation": "Salutation",
  "position": "Position",
  "department": "Department",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Link an existing contact to a supplier</summary>

<div>

Links an existing contact to a supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `contactId` | <code>string</code> | Yes | The contact's id to be linked to the supplier |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of linking an existing contact to a supplier

**Sample code:**

```ballerina
check reckon->linkExistingContactToSupplier(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Unlink a supplier's linked contact</summary>

<div>

Unlinks a supplier's linked contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `contactId` | <code>string</code> | Yes | The supplier's linked contact's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the unlink procedure

**Sample code:**

```ballerina
check reckon->unlinkSupplierLinkedContact(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a supplier's electronic addresses</summary>

<div>

Gets a supplier's electronic addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddresses&#124;error</code> The requested supplier's electronic addresses

**Sample code:**

```ballerina
one:ElectronicAddresses electronicAddresses = check reckon->listSupplierElectronicAddresses(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "address": "Address",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new electronic address to an existing supplier</summary>

<div>

Adds a new electronic address to an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>ElectronicAddressInput</code> | Yes | The details of the electronic address to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the electronic address type that has been created

**Sample code:**

```ballerina
one:ElectronicAddressInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createSupplierElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a supplier's electronic address</summary>

<div>

Gets a supplier's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The electronic address type as either name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ElectronicAddress&#124;error</code> The supplier's requested electronic address

**Sample code:**

```ballerina
one:ElectronicAddress electronicAddress = check reckon->getSupplierElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "address": "Address",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing supplier electronic address</summary>

<div>

Updates an existing supplier electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>UpdateElectronicAddressInput</code> | Yes | Details of the supplier's electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdateElectronicAddressInput payload = {};
check reckon->updateSupplierElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier's electronic address</summary>

<div>

Deletes an existing supplier's electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The electronic address type's id or name |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing supplier electronic address</summary>

<div>

Updates selected fields of an existing supplier electronic address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The electronic address's type by name or id |
| `payload` | <code>ElectronicAddressPatch</code> | Yes | Details of the supplier's electronic address to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:ElectronicAddressPatch payload = {};
check reckon->modifySupplierElectronicAddress(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a supplier's phone numbers</summary>

<div>

Gets a supplier's phone numbers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumbers&#124;error</code> The requested supplier's phone numbers

**Sample code:**

```ballerina
one:PhoneNumbers phoneNumbers = check reckon->listSupplierPhoneNumbers(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "number": "0400000000",
      "areaCode": "Area code",
      "extension": "Extension",
      "countryCode": "Country code",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Add a new phone number to an existing supplier</summary>

<div>

Adds a new phone number to an existing supplier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>PhoneNumberInput</code> | Yes | Details of the phone number to add |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TypeResponse&#124;error</code> The id and name of the phone number type that has been created

**Sample code:**

```ballerina
one:PhoneNumberInput payload = {
    'type: "Type"
};
one:TypeResponse typeResponse = check reckon->createSupplierPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Get a supplier's phone number</summary>

<div>

Get a supplier's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The phone number's type by name or id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PhoneNumber&#124;error</code> The supplier's specific phone number

**Sample code:**

```ballerina
one:PhoneNumber phoneNumber = check reckon->getSupplierPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

**Sample response:**

```json
{
  "number": "0400000000",
  "areaCode": "Area code",
  "extension": "Extension",
  "countryCode": "Country code",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing supplier phone number</summary>

<div>

Updates an existing supplier phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The phone number type by name or id |
| `payload` | <code>UpdatePhoneNumberInput</code> | Yes | Details of the phone number to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UpdatePhoneNumberInput payload = {};
check reckon->updateSupplierPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing supplier's phone number</summary>

<div>

Deletes an existing supplier's phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The phone number type's id or name |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteSupplierPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing supplier phone number</summary>

<div>

Updates selected fields of an existing supplier phone number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `'type` | <code>string</code> | Yes | The phone number type by name or id |
| `payload` | <code>PhoneNumberPatch</code> | Yes | Details of the phone number to change |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PhoneNumberPatch payload = {};
check reckon->modifySupplierPhoneNumber(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "Type", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Validate a supplier's ABN</summary>

<div>

Validate a supplier's ABN.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `supplierId` | <code>string</code> | Yes | The supplier's id |
| `payload` | <code>ValidateAbnInput</code> | Yes | The body of the request containing the ABN to validate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>ValidateAbnResult&#124;error</code> Information regarding the supplier's ABN and its validity

**Sample code:**

```ballerina
one:ValidateAbnInput payload = {};
one:ValidateAbnResult validateAbnResult = check reckon->validateSupplierAbn(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "effectiveTo": "Effective to",
  "tradingName": "Trading name",
  "lastVerifiedDate": "2026-01-31",
  "organisationName": "Organisation name",
  "countryCode": "Country code",
  "errorMessage": "Error message",
  "isRegisteredForTax": true,
  "effectiveFrom": "Effective from",
  "status": "Status"
}
```

</div>

</details>

#### Tax Groups On Date Operations

<details>
<summary>Get a paged list of tax groups for the specified book</summary>

<div>

Gets a paged list of tax groups for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `effectiveDate` | <code>string</code> | Yes | The effective date for the tax rates |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListTaxGroupsOnDateQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of groups per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>TaxGroups&#124;error</code> A paged list of tax groups for the specified book

**Sample code:**

```ballerina
one:TaxGroups taxGroups = check reckon->listTaxGroupsOnDate(bookId, "2026-01-31", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "useOnSales": true,
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "description": "Description",
      "exportCode": "Export code",
      "rate": 100.0,
      "useOnPurchases": true,
      "name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a tax group with tax rates as at the supplied effective date</summary>

<div>

Gets a tax group with tax rates as at the supplied effective date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `taxGroupId` | <code>string</code> | Yes | The tax group's id |
| `effectiveDate` | <code>string</code> | Yes | The effective date for the tax rates |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TaxGroup&#124;error</code> The requested tax group

**Sample code:**

```ballerina
one:TaxGroup taxGroup = check reckon->getTaxGroup(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "2026-01-31", headers = authHeaders);
```

**Sample response:**

```json
{
  "useOnSales": true,
  "saleTaxLedgerAccounts": [
    {
      "accountCode": "Account code",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "accountType": "Income",
      "cashflowClassification": "None",
      "description": "Description",
      "fullName": "Full name",
      "exportCode": "Export code",
      "balance": 100.0,
      "sortOrder": 1,
      "name": "Sample name",
      "systemCategory": "None",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isDebit": true,
      "systemAccount": true,
      "status": "Active"
    }
  ],
  "lastModifiedDateTime": "2026-01-31T09:30:00Z",
  "reportingLocations": [
    {
      "taxGroupId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "appliesToPurchases": true,
      "reportLocationType": "TaxSummary",
      "reportAmountType": "InclusiveAmount",
      "location": "Location",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "taxCodeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "appliesToSales": true
    }
  ],
  "description": "Description",
  "exportCode": "Export code",
  "rate": 100.0,
  "taxCodes": [
    {
      "useCodeOnPurchases": true,
      "isCodeForEuropeanCommunityGoods": true,
      "rate": 100.0,
      "name": "Sample name",
      "description": "Description",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "useCodeOnSales": true,
      "isWholeAmountTax": true
    }
  ],
  "purchaseTaxLedgerAccounts": [
    {
      "accountCode": "Account code",
      "lastModifiedDateTime": "2026-01-31T09:30:00Z",
      "accountType": "Income",
      "cashflowClassification": "None",
      "description": "Description",
      "fullName": "Full name",
      "exportCode": "Export code",
      "balance": 100.0,
      "sortOrder": 1,
      "name": "Sample name",
      "systemCategory": "None",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isDebit": true,
      "systemAccount": true,
      "status": "Active"
    }
  ],
  "useOnPurchases": true,
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "Active"
}
```

</div>

</details>

<details>
<summary>Create a new tax group</summary>

<div>

Creates a new tax group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>TaxGroupInput</code> | Yes | Details of the new tax group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the tax group that has been created

**Sample code:**

```ballerina
one:TaxGroupInput payload = {};
one:IdResponse idResponse = check reckon->createTaxGroup(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Tax Rates On Date Operations

<details>
<summary>Get tax rates as at the supplied effective date</summary>

<div>

Gets tax rates as at the supplied effective date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `effectiveDate` | <code>string</code> | Yes | The effective date for the tax rates |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListTaxRatesOnDateQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of rates per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>TaxRates&#124;error</code> A paged list of tax rates for the specified book

**Sample code:**

```ballerina
one:TaxRates taxRates = check reckon->listTaxRatesOnDate(bookId, "2026-01-31", headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "useOnSales": true,
      "rate": 100.0,
      "useOnPurchases": true,
      "name": "Sample name",
      "description": "Description",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Active"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a tax rate as at the supplied effective date</summary>

<div>

Gets a tax rate as at the supplied effective date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `taxRateId` | <code>string</code> | Yes | The tax rate's id |
| `effectiveDate` | <code>string</code> | Yes | The effective date for the tax rate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TaxRate&#124;error</code> The requested tax rate

**Sample code:**

```ballerina
one:TaxRate taxRate = check reckon->getTaxRate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "2026-01-31", headers = authHeaders);
```

**Sample response:**

```json
{
  "useOnSales": true,
  "rate": 100.0,
  "useOnPurchases": true,
  "name": "Sample name",
  "description": "Description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "Active"
}
```

</div>

</details>

#### Tax Code Operations

<details>
<summary>Create a new tax code</summary>

<div>

Creates a new tax code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>TaxCodeInput</code> | Yes | Details of the new tax code |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the tax code that has been created

**Sample code:**

```ballerina
one:TaxCodeInput payload = {};
one:IdResponse idResponse = check reckon->createTaxCode(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Templates Operations

<details>
<summary>Get a list of templates for the specified book</summary>

<div>

Gets a list of templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>TemplateTypeRef&#124;error</code> A list of templates for the specified book

**Sample code:**

```ballerina
one:TemplateTypeRef templateTypeRef = check reckon->listTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": "Type"
}
```

</div>

</details>

<details>
<summary>Get a template's logo for the specified book</summary>

<div>

Gets a template's logo for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>FileContentResult&#124;error</code> The template logo

**Sample code:**

```ballerina
one:FileContentResult fileContentResult = check reckon->getTemplateLogo(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{}
```

</div>

</details>

<details>
<summary>Update a template's logo for the specified book</summary>

<div>

Updates a template's logo for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>UpdateTemplateLogoQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `fileName` | <code>string?</code> | The logo's file name |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
check reckon->updateTemplateLogo(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Get a template's header image for the specified book</summary>

<div>

Gets a template's header image for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>FileContentResult&#124;error</code> The template header image

**Sample code:**

```ballerina
one:FileContentResult fileContentResult = check reckon->getTemplateHeaderImage(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{}
```

</div>

</details>

<details>
<summary>Get a list of invoice templates for the specified book</summary>

<div>

Gets a list of invoice templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListInvoiceTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>InvoiceTemplates&#124;error</code> A list of invoices templates for the specified book

**Sample code:**

```ballerina
one:InvoiceTemplates invoiceTemplates = check reckon->listInvoiceTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "fontSize": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "font": "Font"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an invoice template for the specified book</summary>

<div>

Gets an invoice template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>InvoiceTemplate&#124;error</code> The template

**Sample code:**

```ballerina
one:InvoiceTemplate invoiceTemplate = check reckon->getInvoiceTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "footer": {
    "note": true,
    "noteDefaultValue": "Note default value",
    "invoiceDiscount": true,
    "balanceDue": true,
    "subtotal": true,
    "totalExcludingTax": true,
    "termsAndConditionsValue": "Terms and conditions value",
    "howToPayDefaultValue": "How to pay default value",
    "taxAmount": true,
    "howToPay": true,
    "termsAndConditions": true
  },
  "name": "Sample name",
  "options": 1,
  "header": {
    "customTextValue": "Custom text value",
    "customerBusinessNumber": true,
    "website": true,
    "invoiceDiscount": true,
    "companyName": true,
    "dueDate": true,
    "customText": true,
    "taxNumber": true,
    "customLogo": true,
    "invoiceDate": true,
    "phoneNumber": true,
    "headerImage": {
      "name": "Sample name",
      "isFirstPageOnly": true,
      "url": "https://example.com/file.pdf",
      "height": 1
    },
    "companyAddress": true,
    "purchaseOrderNumber": true,
    "invoiceNumber": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "invoiceTo": true,
    "referenceCode": true,
    "email": true,
    "paymentTerms": true,
    "shipTo": true
  },
  "fontSize": 100.0,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "featureColour": {
    "colour": "Colour",
    "name": "Sample name",
    "id": 1
  },
  "content": {
    "item": true,
    "amount": true,
    "quantity": true,
    "serviceDate": true,
    "project": true,
    "description": true,
    "discount": true,
    "itemPrice": true,
    "tax": true,
    "columnWidths": {
      "item": 1,
      "description": 1,
      "project": 1,
      "account": 1
    },
    "taxCode": true,
    "account": true
  },
  "font": "Font"
}
```

</div>

</details>

<details>
<summary>Delete an existing custom invoice template</summary>

<div>

Deletes an existing custom invoice template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The id of the template to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deleteInvoiceTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing custom invoice template</summary>

<div>

Updates selected fields of an existing custom invoice template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The custom invoice template's id |
| `payload` | <code>InvoiceTemplatePatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:InvoiceTemplatePatch payload = {};
check reckon->updateInvoiceTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Duplicate an existing invoice template</summary>

<div>

Duplicates an existing invoice template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The id of the invoice template to duplicate |
| `payload` | <code>InvoiceTemplateDuplicateInput</code> | Yes | Additional details for the template that will be created |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The result of the duplication.

**Sample code:**

```ballerina
one:InvoiceTemplateDuplicateInput payload = {};
one:IdResponse idResponse = check reckon->duplicateInvoiceTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of estimate templates for the specified book</summary>

<div>

Gets a list of estimate templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListEstimateTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>EstimateTemplates&#124;error</code> A list of estimates templates for the specified book

**Sample code:**

```ballerina
one:EstimateTemplates estimateTemplates = check reckon->listEstimateTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "fontSize": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "font": "Font"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an estimate template for the specified book</summary>

<div>

Gets an estimate template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>EstimateTemplate&#124;error</code> The template

**Sample code:**

```ballerina
one:EstimateTemplate estimateTemplate = check reckon->getEstimateTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "footer": {
    "note": true,
    "total": true,
    "paymentNotes": true,
    "signature": true,
    "subtotal": true,
    "totalExcludingTax": true,
    "taxAmount": true,
    "termsAndConditions": true
  },
  "name": "Sample name",
  "options": 1,
  "header": {
    "customTextValue": "Custom text value",
    "website": true,
    "estimateNumber": true,
    "companyName": true,
    "customText": true,
    "taxNumber": true,
    "customLogo": true,
    "expiryDate": true,
    "phoneNumber": true,
    "companyAddress": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "shippingAddress": true,
    "billingAddress": true,
    "referenceCode": true,
    "email": true,
    "estimateDate": true
  },
  "fontSize": 100.0,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "content": {
    "item": true,
    "amount": true,
    "quantity": true,
    "project": true,
    "description": true,
    "itemPrice": true,
    "tax": true,
    "taxCode": true
  },
  "font": "Font"
}
```

</div>

</details>

<details>
<summary>Get a list of customer adjustment note templates for the specified book</summary>

<div>

Gets a list of customer adjustment note templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListCustomerAdjustmentNotesTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Templates&#124;error</code> A list of customer adjustment notes templates for the specified book

**Sample code:**

```ballerina
one:Templates templates = check reckon->listCustomerAdjustmentNotesTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a customer adjustment note template for the specified book</summary>

<div>

Gets a customer adjustment note template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Template&#124;error</code> The template

**Sample code:**

```ballerina
one:Template template = check reckon->getCustomerAdjustmentNotesTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "options": 1,
  "header": {
    "website": true,
    "phoneNumber": true,
    "companyName": true,
    "companyAddress": true,
    "customLogo": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "taxNumber": true,
    "email": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of bill templates for the specified book</summary>

<div>

Gets a list of bill templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListBillTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Templates&#124;error</code> A list of bills templates for the specified book

**Sample code:**

```ballerina
one:Templates templates = check reckon->listBillTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a bill template for the specified book</summary>

<div>

Gets a bill template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Template&#124;error</code> The template

**Sample code:**

```ballerina
one:Template template = check reckon->getBillTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "options": 1,
  "header": {
    "website": true,
    "phoneNumber": true,
    "companyName": true,
    "companyAddress": true,
    "customLogo": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "taxNumber": true,
    "email": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of supplier adjustment note templates for the specified book</summary>

<div>

Gets a list of supplier adjustment note templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListSupplierAdjustmentNotesTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Templates&#124;error</code> A list of supplier adjustment notes templates for the specified book

**Sample code:**

```ballerina
one:Templates templates = check reckon->listSupplierAdjustmentNotesTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a supplier adjustment note template for the specified book</summary>

<div>

Gets a supplier adjustment note template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Template&#124;error</code> The template

**Sample code:**

```ballerina
one:Template template = check reckon->getSupplierAdjustmentNotesTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "options": 1,
  "header": {
    "website": true,
    "phoneNumber": true,
    "companyName": true,
    "companyAddress": true,
    "customLogo": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "taxNumber": true,
    "email": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of expense claim templates for the specified book</summary>

<div>

Gets a list of expense claim templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListExpenseclaimsTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Templates&#124;error</code> A list of expense claims templates for the specified book

**Sample code:**

```ballerina
one:Templates templates = check reckon->listExpenseclaimsTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get an expense claim template for the specified book</summary>

<div>

Gets an expense claim template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>Template&#124;error</code> The template

**Sample code:**

```ballerina
one:Template template = check reckon->getExpenseclaimssTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "options": 1,
  "header": {
    "website": true,
    "phoneNumber": true,
    "companyName": true,
    "companyAddress": true,
    "customLogo": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "taxNumber": true,
    "email": true
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a list of customer statement templates for the specified book</summary>

<div>

Gets a list of customer statement templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListCustomerStatementsTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of super funds per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>CustomerStatementsTemplates&#124;error</code> A list of customer statements templates for the specified book

**Sample code:**

```ballerina
one:CustomerStatementsTemplates customerStatementsTemplates = check reckon->listCustomerStatementsTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a customer statement template for the specified book</summary>

<div>

Gets a customer statement template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>CustomerStatementsTemplate&#124;error</code> The template

**Sample code:**

```ballerina
one:CustomerStatementsTemplate customerStatementsTemplate = check reckon->getCustomerStatementsTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "name": "Sample name",
  "options": 1,
  "header": {
    "customLogo": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    }
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "content": {
    "purchaseOrderNumber": true
  }
}
```

</div>

</details>

<details>
<summary>Get a list of purchase order templates for the specified book</summary>

<div>

Gets a list of purchase order templates for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListPurchaseOrderTemplatesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of purchase order templates per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>PurchaseOrderTemplates&#124;error</code> A list of purchase orders templates for the specified book

**Sample code:**

```ballerina
one:PurchaseOrderTemplates purchaseOrderTemplates = check reckon->listPurchaseOrderTemplates(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "name": "Sample name",
      "options": 1,
      "fontSize": 100.0,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "font": "Font"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get a purchase order template for the specified book</summary>

<div>

Gets a purchase order template for the specified book.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The template's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>PurchaseOrderTemplate&#124;error</code> The template

**Sample code:**

```ballerina
one:PurchaseOrderTemplate purchaseOrderTemplate = check reckon->getPurchaseOrderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "footer": {
    "note": true,
    "noteDefaultValue": "Note default value",
    "balance": true,
    "subtotal": true,
    "totalExcludingTax": true,
    "termsAndConditionsValue": "Terms and conditions value",
    "taxAmount": true,
    "termsAndConditions": true
  },
  "name": "Sample name",
  "options": 1,
  "header": {
    "customTextValue": "Custom text value",
    "supplierAddress": true,
    "website": true,
    "supplierBusinessNumber": true,
    "companyName": true,
    "customText": true,
    "taxNumber": true,
    "customLogo": true,
    "purchaseOrderDate": true,
    "phoneNumber": true,
    "headerImage": {
      "name": "Sample name",
      "isFirstPageOnly": true,
      "url": "https://example.com/file.pdf",
      "height": 1
    },
    "companyAddress": true,
    "purchaseOrderNumber": true,
    "logo": {
      "logoPosition": "Left",
      "name": "Sample name",
      "url": "https://example.com/file.pdf"
    },
    "deliveryDate": true,
    "referenceCode": true,
    "email": true
  },
  "fontSize": 100.0,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "featureColour": {
    "colour": "Colour",
    "name": "Sample name",
    "id": 1
  },
  "content": {
    "item": true,
    "amount": true,
    "quantity": true,
    "project": true,
    "description": true,
    "itemPrice": true,
    "tax": true,
    "columnWidths": {
      "item": 1,
      "description": 1,
      "project": 1
    },
    "taxCode": true
  },
  "font": "Font"
}
```

</div>

</details>

<details>
<summary>Delete an existing custom purchase order template</summary>

<div>

Deletes an existing custom purchase order template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The id of the template to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the deletion

**Sample code:**

```ballerina
check reckon->deletePurchaseOrderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of an existing custom purchase order template</summary>

<div>

Updates selected fields of an existing custom purchase order template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The custom purchase order template's id |
| `payload` | <code>PurchaseOrderTemplatePatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:PurchaseOrderTemplatePatch payload = {};
check reckon->updatePurchaseOrderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Duplicate an existing purchase order template</summary>

<div>

Duplicates an existing purchase order template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `templateId` | <code>string</code> | Yes | The id of the purchase order template to duplicate |
| `payload` | <code>PurchaseOrderTemplateDuplicateInput</code> | Yes | Additional details for the template that will be created |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The result of the duplication

**Sample code:**

```ballerina
one:PurchaseOrderTemplateDuplicateInput payload = {};
one:IdResponse idResponse = check reckon->duplicatePurchaseOrderTemplate(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

#### Time Entries Operations

<details>
<summary>Get a list of time entries</summary>

<div>

Gets a list of time entries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListTimeEntriesQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of time entries per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>TimeEntries&#124;error</code> A paged list of time entries for the specified book

**Sample code:**

```ballerina
one:TimeEntries timeEntries = check reckon->listTimeEntries(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "approvalStatus": "Draft",
      "notes": "Notes",
      "billableStatus": "NonBillable",
      "billable": true,
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "timeEntryDate": "2026-01-31",
      "declineReason": "Decline reason"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Create a new time entry</summary>

<div>

Creates a new time entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `payload` | <code>TimeEntryInput</code> | Yes | Details of the new time entry |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>IdResponse&#124;error</code> The id of the time entry that has been created

**Sample code:**

```ballerina
one:TimeEntryInput payload = {
    time: {},
    employee: "Employee",
    timeEntryDate: "2026-01-31"
};
one:IdResponse idResponse = check reckon->createTimeEntry(bookId, payload, headers = authHeaders);
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>

</details>

<details>
<summary>Get a time entry</summary>

<div>

Gets a time entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `timeEntryId` | <code>string</code> | Yes | The time entry's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>TimeEntry&#124;error</code> The requested time entry

**Sample code:**

```ballerina
one:TimeEntry timeEntry = check reckon->getTimeEntry(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

**Sample response:**

```json
{
  "approvalStatus": "Draft",
  "item": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "notes": "Notes",
  "project": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "employee": {
    "incompleteData": true,
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "classification": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "billableStatus": "NonBillable",
  "payrollItem": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "billable": true,
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "time": {
    "duration": 1,
    "startTime": "Start time",
    "endTime": "End time"
  },
  "transactionLinks": [
    {
      "transactionType": "Estimate",
      "linkId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionReference": "Transaction reference",
      "transactionNumber": "0400000000",
      "transactionAmount": 100.0,
      "href": "Href",
      "transactionDate": "2026-01-31",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "parentTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "timeEntryDate": "2026-01-31",
  "declineReason": "Decline reason",
  "customer": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>

</details>

<details>
<summary>Update an existing time entry</summary>

<div>

Updates an existing time entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `timeEntryId` | <code>string</code> | Yes | The time entry's id |
| `payload` | <code>TimeEntryInput</code> | Yes | Details of the updated time entry |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:TimeEntryInput payload = {
    time: {},
    employee: "Employee",
    timeEntryDate: "2026-01-31"
};
check reckon->updateTimeEntry(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

<details>
<summary>Delete an existing time entry</summary>

<div>

Deletes an existing time entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `timeEntryId` | <code>string</code> | Yes | The time entry's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the delete

**Sample code:**

```ballerina
check reckon->deleteTimeEntry(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", headers = authHeaders);
```

</div>

</details>

<details>
<summary>Update selected fields of a time entry</summary>

<div>

Updates selected fields of a time entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `timeEntryId` | <code>string</code> | Yes | The time entry's id |
| `payload` | <code>TimeEntryPatch</code> | Yes | Details to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:TimeEntryPatch payload = {};
check reckon->modifyTimeEntry(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>

#### Transaction Actions Summary Operations

<details>
<summary>Get what every transaction action has to offer for a contact</summary>

<div>

Gets what every transaction action has to offer for a contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>GetTransactionActionsSummaryQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `transactionType` | <code>TransactionType2</code> | The kind of transaction the actions are being resolved for |
| `contactId` | <code>string</code> | The contact's id |

**Returns:** <code>TransactionActionsSummary&#124;error</code> A transaction actions summary

**Sample code:**

```ballerina
one:TransactionActionsSummary transactionActionsSummary = check reckon->getTransactionActionsSummary(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "actionCount": 1,
  "actions": [
    {
      "available": true,
      "count": 1,
      "type": "Unknown"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Get what one transaction action has to offer for a contact</summary>

<div>

Gets what one transaction action has to offer for a contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `actionType` | <code>TransactionActionType</code> | Yes | The action to read |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListTransactionActionDetailsQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `rowType` | <code>RowType</code> | The row type to keep, or omitted for all of them |
| `itemTypes` | <code>ItemType[]?</code> | The item types to keep, or omitted for all of them |
| `search` | <code>string?</code> | Text to match rows against, or omitted to match everything |
| `perPage` | <code>int:Signed32?</code> | How many rows the page holds, or omitted for the action's own default |
| `contactId` | <code>string</code> | The contact's id |
| `orderby` | <code>string?</code> | How to order the rows, as comma separated `field direction` clauses, or omitted for the action's own ranking |
| `page` | <code>int:Signed32</code> | The page to return, counting from one |

**Returns:** <code>json&#124;error</code> The details of the `InvoiceFrequentlyUsed` action. or The details of the `InvoiceRecentTransactions` action

**Sample code:**

```ballerina
json result = check reckon->listTransactionActionDetails(bookId, "Unknown", headers = authHeaders);
```

</div>

</details>

#### Users Operations

<details>
<summary>Get a list of users</summary>

<div>

Gets a list of users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |
| `queries` | <code>ListUsersQueries</code> | Optional | Queries to be sent with the request |

**Query parameters** (pass as named arguments):

| Name | Type | Description |
|------|------|-------------|
| `perPage` | <code>int:Signed32?</code> | The number of users per page |
| `page` | <code>int:Signed32</code> | The page to retrieve |

**Returns:** <code>Users&#124;error</code> A paged list of users for the specified book

**Sample code:**

```ballerina
one:Users users = check reckon->listUsers(bookId, headers = authHeaders);
```

**Sample response:**

```json
{
  "list": [
    {
      "currentUser": true,
      "name": "Sample name",
      "portalUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastLoggedInDateTime": "2026-01-31T09:30:00Z",
      "invitationStatus": "Invited",
      "email": "jane@example.com"
    }
  ]
}
```

</div>

</details>

<details>
<summary>Update a user's roles</summary>

<div>

Updates a user's roles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bookId` | <code>string</code> | Yes | The book's id |
| `userId` | <code>string</code> | Yes | The user's id or portal id |
| `payload` | <code>UserRoles</code> | Yes | List of user's roles |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | Optional | Headers to be sent with the request |

**Returns:** <code>error?</code> The result of the update

**Sample code:**

```ballerina
one:UserRoles payload = {};
check reckon->updateUserRoles(bookId, "3fa85f64-5717-4562-b3fc-2c963f66afa6", payload, headers = authHeaders);
```

</div>

</details>
