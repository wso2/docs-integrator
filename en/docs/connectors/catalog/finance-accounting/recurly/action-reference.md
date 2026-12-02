---
connector: true
connector_name: "recurly"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Recurly connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage subscription billing in Recurly: accounts, plans, add-ons, subscriptions, invoices, coupons, gift cards, transactions, usage, entitlements and external billing records through the Recurly V3 REST API. |

---

## Client

The `Client` connects to the Recurly V3 API (`https://v3.recurly.com`, API version `v2021-02-25`). It exposes 197 operations. Authenticate with a private API key as the HTTP basic username and a single space as the password. Sites in the EU region use `https://v3.eu.recurly.com` as the `serviceUrl`.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:CredentialsConfig</code> | Required | Configurations related to client authentication |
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
import ballerinax/recurly;

configurable string apiKey = ?;

final recurly:Client recurlyClient = check new ({
    auth: {
        username: apiKey,
        password: " "
    }
});
```

### Operations

#### Sites

<details>
<summary>listSites</summary>

<div>

List sites.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `SiteList|error`

**Sample code:**

```ballerina
recurly:SiteList result = check recurlyClient->listSites();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "mode": "development",
      "features": [
        "credit_memos"
      ],
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getSite</summary>

<div>

Fetch a site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | Site ID or subdomain. For ID no prefix is used e.g. `e28zov4fw0v2`. For subdomain use prefix `subdomain-`, e.g. `subdomain-recurly`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Site|error`

**Sample code:**

```ballerina
recurly:Site result = check recurlyClient->getSite("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "mode": "development",
  "settings": {
    "default_currency": "string",
    "billing_address_requirement": "full",
    "accepted_currencies": [
      "string"
    ]
  },
  "features": [
    "credit_memos"
  ],
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "updated_at": "2026-01-15T00:00:00",
  "public_api_key": "string"
}
```

</div>
</details>

#### Accounts

<details>
<summary>listAccounts</summary>

<div>

List a site's accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `subscriber` | <code>boolean</code> | No | Filter for accounts with or without a subscription in the `active`, `canceled`, or `future` state. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `pastDue` | <code>TrueEnum</code> | No | Filter for accounts with an invoice in the `past_due` state. |
| `email` | <code>string</code> | No | Filter for accounts with this exact email address. A blank value will return accounts with both `null` and `""` email addresses. Note that multiple accounts can share one email address. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AccountList|error`

**Sample code:**

```ballerina
recurly:AccountList result = check recurlyClient->listAccounts();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "has_future_subscription": false,
      "has_active_subscription": false,
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createAccount</summary>

<div>

Create an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountCreate</code> | Yes | Request payload for: Create an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->createAccount({
    code: "200",
    acquisition: {
        subchannel: "string",
        acquiredAt: "string",
        channel: "advertising"
    },
    shippingAddresses: [{
        country: "string",
        city: "string",
        lastName: "Sample name",
        street1: "string",
        postalCode: "200",
        firstName: "Sample name"
    }],
    externalAccounts: [{
        externalAccountCode: "200",
        externalConnectionType: "string"
    }]
});
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

<details>
<summary>getAccount</summary>

<div>

Fetch an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->getAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

<details>
<summary>updateAccount</summary>

<div>

Update an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>AccountUpdate</code> | Yes | Request payload for: Update an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->updateAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    billTo: "parent",
    preferredLocale: "da-DK",
    address: {
        country: "string",
        phone: "string",
        city: "string"
    },
    taxExempt: false
});
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

<details>
<summary>deactivateAccount</summary>

<div>

Deactivate an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redact` | <code>boolean</code> | No | Permanently removes all personally identifiable information (PII) from this account after it has been deactivated, to fulfill a data subject's right to erasure under GDPR and similar privacy regulations (e.g. CCPA). Cannot be undone. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->deactivateAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

<details>
<summary>listChildAccounts</summary>

<div>

List an account's child accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `subscriber` | <code>boolean</code> | No | Filter for accounts with or without a subscription in the `active`, `canceled`, or `future` state. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `pastDue` | <code>TrueEnum</code> | No | Filter for accounts with an invoice in the `past_due` state. |
| `email` | <code>string</code> | No | Filter for accounts with this exact email address. A blank value will return accounts with both `null` and `""` email addresses. Note that multiple accounts can share one email address. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AccountList|error`

**Sample code:**

```ballerina
recurly:AccountList result = check recurlyClient->listChildAccounts("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "has_future_subscription": false,
      "has_active_subscription": false,
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Account redaction

<details>
<summary>redactAccount</summary>

<div>

Redact an account (GDPR Right to Erasure).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->redactAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

#### Account acquisition

<details>
<summary>getAccountAcquisition</summary>

<div>

Fetch an account's acquisition data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountAcquisition|error`

**Sample code:**

```ballerina
recurly:AccountAcquisition result = check recurlyClient->getAccountAcquisition("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "subchannel": "string",
  "acquired_at": "string",
  "channel": "advertising",
  "campaign": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>updateAccountAcquisition</summary>

<div>

Update an account's acquisition data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>AccountAcquisitionUpdate</code> | Yes | Request payload for: Update an account's acquisition data. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountAcquisition|error`

**Sample code:**

```ballerina
recurly:AccountAcquisition result = check recurlyClient->updateAccountAcquisition("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    subchannel: "string",
    acquiredAt: "string",
    channel: "advertising",
    campaign: "string"
});
```

**Sample response:**

```json
{
  "subchannel": "string",
  "acquired_at": "string",
  "channel": "advertising",
  "campaign": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>removeAccountAcquisition</summary>

<div>

Remove an account's acquisition data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeAccountAcquisition("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Account reactivation

<details>
<summary>reactivateAccount</summary>

<div>

Reactivate an inactive account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
recurly:Account result = check recurlyClient->reactivateAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "has_future_subscription": false,
  "has_active_subscription": false,
  "created_at": "string",
  "shipping_addresses": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "deleted_at": "string",
  "has_canceled_subscription": false
}
```

</div>
</details>

#### Account balance

<details>
<summary>getAccountBalance</summary>

<div>

Fetch an account's balance and past due status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountBalance|error`

**Sample code:**

```ballerina
recurly:AccountBalance result = check recurlyClient->getAccountBalance("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "balances": [
    {
      "amount": 100.00,
      "currency": "string",
      "available_credit_amount": 100.00
    }
  ],
  "past_due": false,
  "account": {
    "bill_to": "string",
    "code": "200",
    "dunning_campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "object": "string"
}
```

</div>
</details>

#### Account billing info

<details>
<summary>getBillingInfo</summary>

<div>

Fetch an account's billing information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInfo|error`

**Sample code:**

```ballerina
recurly:BillingInfo result = check recurlyClient->getBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "primary_payment_method": false,
  "valid": false
}
```

</div>
</details>

<details>
<summary>updateBillingInfo</summary>

<div>

Set an account's billing information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>BillingInfoCreate</code> | Yes | Request payload for: Set an account's billing information. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInfo|error`

**Sample code:**

```ballerina
recurly:BillingInfo result = check recurlyClient->updateBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountNumber: "INV-0001",
    accountType: "checking",
    amazonBillingAgreementId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    year: "string"
});
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "primary_payment_method": false,
  "valid": false
}
```

</div>
</details>

<details>
<summary>removeBillingInfo</summary>

<div>

Remove an account's billing information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>verifyBillingInfo</summary>

<div>

Verify an account's credit card billing information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>BillingInfoVerify</code> | Yes | Request payload for: Verify an account's credit card billing information. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->verifyBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    gatewayCode: "200",
    threeDSecureActionResultTokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

<details>
<summary>verifyBillingInfoCvv</summary>

<div>

Verify an account's credit card billing cvv.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>BillingInfoVerifyCVV</code> | Yes | Request payload for: Verify an account's credit card billing cvv. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->verifyBillingInfoCvv("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    verificationValue: "string",
    tokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    gatewayCode: "200",
    threeDSecureActionResultTokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

#### Billing infos by ID

<details>
<summary>listBillingInfos</summary>

<div>

Get the list of billing information associated with an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `BillingInfoList|error`

**Sample code:**

```ballerina
recurly:BillingInfoList result = check recurlyClient->listBillingInfos("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "last_name": "Sample name",
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createBillingInfo</summary>

<div>

Add new billing information on an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>BillingInfoCreate</code> | Yes | Request payload for: Add new billing information on an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInfo|error`

**Sample code:**

```ballerina
recurly:BillingInfo result = check recurlyClient->createBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountNumber: "INV-0001",
    accountType: "checking",
    amazonBillingAgreementId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    year: "string"
});
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "primary_payment_method": false,
  "valid": false
}
```

</div>
</details>

<details>
<summary>getBillingInfoById</summary>

<div>

Fetch a billing info.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `billingInfoId` | <code>string</code> | Yes | Billing Info ID. Can ONLY be used for sites utilizing the Wallet feature. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInfo|error`

**Sample code:**

```ballerina
recurly:BillingInfo result = check recurlyClient->getBillingInfoById("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "primary_payment_method": false,
  "valid": false
}
```

</div>
</details>

<details>
<summary>updateBillingInfoById</summary>

<div>

Update an account's billing information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `billingInfoId` | <code>string</code> | Yes | Billing Info ID. Can ONLY be used for sites utilizing the Wallet feature. |
| `payload` | <code>BillingInfoCreate</code> | Yes | Request payload for: Update an account's billing information. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInfo|error`

**Sample code:**

```ballerina
recurly:BillingInfo result = check recurlyClient->updateBillingInfoById("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountNumber: "INV-0001",
    accountType: "checking",
    amazonBillingAgreementId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    year: "string"
});
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "phone": "string",
    "city": "string"
  },
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "primary_payment_method": false,
  "valid": false
}
```

</div>
</details>

<details>
<summary>removeBillingInfoById</summary>

<div>

Remove a specific billing information of an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `billingInfoId` | <code>string</code> | Yes | Billing Info ID. Can ONLY be used for sites utilizing the Wallet feature. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeBillingInfoById("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>verifyBillingInfos</summary>

<div>

Verify a billing information's credit card.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `billingInfoId` | <code>string</code> | Yes | Billing Info ID. Can ONLY be used for sites utilizing the Wallet feature. |
| `payload` | <code>BillingInfoVerify</code> | Yes | Request payload for: Verify a billing information's credit card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->verifyBillingInfos("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    gatewayCode: "200",
    threeDSecureActionResultTokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

<details>
<summary>verifyBillingInfosCvv</summary>

<div>

Verify a billing information's credit card cvv.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `billingInfoId` | <code>string</code> | Yes | Billing Info ID. Can ONLY be used for sites utilizing the Wallet feature. |
| `payload` | <code>BillingInfoVerifyCVV</code> | Yes | Request payload for: Verify a billing information's credit card cvv. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->verifyBillingInfosCvv("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    verificationValue: "string",
    tokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    gatewayCode: "200",
    threeDSecureActionResultTokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

#### Coupon redemptions

<details>
<summary>listAccountCouponRedemptions</summary>

<div>

List the coupon redemptions for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |

**Returns:** `CouponRedemptionList|error`

**Sample code:**

```ballerina
recurly:CouponRedemptionList result = check recurlyClient->listAccountCouponRedemptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "discounted": 100.00,
      "created_at": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listActiveCouponRedemptions</summary>

<div>

List the coupon redemptions that are active on an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemptionList|error`

**Sample code:**

```ballerina
recurly:CouponRedemptionList result = check recurlyClient->listActiveCouponRedemptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "discounted": 100.00,
      "created_at": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createCouponRedemption</summary>

<div>

Generate an active coupon redemption on an account or subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>CouponRedemptionCreate</code> | Yes | Request payload for: Generate an active coupon redemption on an account or subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->createCouponRedemption("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    couponId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    subscriptionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    currency: "string"
});
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>removeCouponRedemption</summary>

<div>

Delete the active coupon redemption from an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->removeCouponRedemption("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getCouponRedemption</summary>

<div>

Show the coupon redemption.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `couponRedemptionId` | <code>string</code> | Yes | Coupon Redemption ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->getCouponRedemption("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>removeCouponRedemptionById</summary>

<div>

Delete the coupon redemption.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `couponRedemptionId` | <code>string</code> | Yes | Coupon Redemption ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->removeCouponRedemptionById("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Credit payments

<details>
<summary>listAccountCreditPayments</summary>

<div>

List an account's credit payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `CreditPaymentList|error`

**Sample code:**

```ballerina
recurly:CreditPaymentList result = check recurlyClient->listAccountCreditPayments("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "voided_at": "string",
      "amount": 100.00,
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listCreditPayments</summary>

<div>

List a site's credit payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `CreditPaymentList|error`

**Sample code:**

```ballerina
recurly:CreditPaymentList result = check recurlyClient->listCreditPayments();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "voided_at": "string",
      "amount": 100.00,
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getCreditPayment</summary>

<div>

Fetch a credit payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `creditPaymentId` | <code>string</code> | Yes | Credit Payment ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreditPayment|error`

**Sample code:**

```ballerina
recurly:CreditPayment result = check recurlyClient->getCreditPayment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "original_invoice": {
    "number": "INV-0001",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "open"
  },
  "voided_at": "string",
  "amount": 100.00,
  "created_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "applied_to_invoice": {
    "number": "INV-0001",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "state": "open"
  }
}
```

</div>
</details>

#### External accounts

<details>
<summary>listAccountExternalAccount</summary>

<div>

List external accounts for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalAccountList|error`

**Sample code:**

```ballerina
recurly:ExternalAccountList result = check recurlyClient->listAccountExternalAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "external_account_code": "200",
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createAccountExternalAccount</summary>

<div>

Create an external account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>ExternalAccountCreate</code> | Yes | Request payload for: Create an external account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalAccount|error`

**Sample code:**

```ballerina
recurly:ExternalAccount result = check recurlyClient->createAccountExternalAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    externalAccountCode: "200",
    externalConnectionType: "string"
});
```

**Sample response:**

```json
{
  "external_account_code": "200",
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getAccountExternalAccount</summary>

<div>

Get an external account for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `externalAccountId` | <code>string</code> | Yes | External account ID, e.g. `s28zov4fw0cb`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalAccount|error`

**Sample code:**

```ballerina
recurly:ExternalAccount result = check recurlyClient->getAccountExternalAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_account_code": "200",
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

<details>
<summary>updateAccountExternalAccount</summary>

<div>

Update an external account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `externalAccountId` | <code>string</code> | Yes | External account ID, e.g. `s28zov4fw0cb`. |
| `payload` | <code>ExternalAccountUpdate</code> | Yes | Request payload for: Update an external account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalAccount|error`

**Sample code:**

```ballerina
recurly:ExternalAccount result = check recurlyClient->updateAccountExternalAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    externalAccountCode: "200",
    externalConnectionType: "string"
});
```

**Sample response:**

```json
{
  "external_account_code": "200",
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

<details>
<summary>deleteAccountExternalAccount</summary>

<div>

Delete an external account for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `externalAccountId` | <code>string</code> | Yes | External account ID, e.g. `s28zov4fw0cb`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalAccount|error`

**Sample code:**

```ballerina
recurly:ExternalAccount result = check recurlyClient->deleteAccountExternalAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_account_code": "200",
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

#### External invoices

<details>
<summary>listAccountExternalInvoices</summary>

<div>

List the external invoices on an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ExternalInvoiceList|error`

**Sample code:**

```ballerina
recurly:ExternalInvoiceList result = check recurlyClient->listAccountExternalInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "total": "string",
      "purchased_at": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listExternalInvoices</summary>

<div>

List the external invoices on a site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ExternalInvoiceList|error`

**Sample code:**

```ballerina
recurly:ExternalInvoiceList result = check recurlyClient->listExternalInvoices();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "total": "string",
      "purchased_at": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>showExternalInvoice</summary>

<div>

Fetch an external invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalInvoiceId` | <code>string</code> | Yes | External invoice ID, e.g. `e28zov4fw0v2`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalInvoice|error`

**Sample code:**

```ballerina
recurly:ExternalInvoice result = check recurlyClient->showExternalInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "total": "string",
  "purchased_at": "string",
  "updated_at": "2026-01-15T00:00:00",
  "external_subscription": {
    "quantity": 1,
    "test": false,
    "canceled_at": "string"
  },
  "created_at": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Invoices

<details>
<summary>listAccountInvoices</summary>

<div>

List an account's invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `state` | <code>InvoiceStateQueryParamEnum</code> | No | Invoice state. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterInvoiceTypeEnum</code> | No | Filter by type when: - `type=charge`, only charge invoices will be returned. - `type=credit`, only credit invoices will be returned. - `type=non-legacy`, only charge and credit invoices will be returned. - `type=legacy`, only legacy invoices will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
recurly:InvoiceList result = check recurlyClient->listAccountInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createInvoice</summary>

<div>

Create an invoice for pending line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>InvoiceCreate</code> | Yes | Request payload for: Create an invoice for pending line items. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    currency: "string",
    chargeCustomerNotes: "string",
    businessEntityCode: "200",
    netTermsType: "net"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>previewInvoice</summary>

<div>

Preview new invoice for pending line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>InvoiceCreate</code> | Yes | Request payload for: Preview new invoice for pending line items. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->previewInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    currency: "string",
    chargeCustomerNotes: "string",
    businessEntityCode: "200",
    netTermsType: "net"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listInvoices</summary>

<div>

List a site's invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `state` | <code>InvoiceStateQueryParamEnum</code> | No | Invoice state. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterInvoiceTypeEnum</code> | No | Filter by type when: - `type=charge`, only charge invoices will be returned. - `type=credit`, only credit invoices will be returned. - `type=non-legacy`, only charge and credit invoices will be returned. - `type=legacy`, only legacy invoices will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
recurly:InvoiceList result = check recurlyClient->listInvoices();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getInvoice</summary>

<div>

Fetch an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->getInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>updateInvoice</summary>

<div>

Update an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `payload` | <code>InvoiceUpdate</code> | Yes | Request payload for: Update an invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->updateInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    termsAndConditions: "string",
    poNumber: "INV-0001",
    address: {
        country: "string",
        phone: "string",
        city: "string"
    },
    netTerms: 1
});
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>getInvoicePdf</summary>

<div>

Fetch an invoice as a PDF.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check recurlyClient->getInvoicePdf("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>applyCreditBalance</summary>

<div>

Apply available credit to a pending or past due charge invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->applyCreditBalance("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>collectInvoice</summary>

<div>

Collect a pending or past due, automatic invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `payload` | <code>InvoiceCollect</code> | Yes | Request payload for: Collect a pending or past due, automatic invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->collectInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transactionType: "moto",
    threeDSecureActionResultTokenId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    billingInfoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>markInvoiceFailed</summary>

<div>

Mark an open invoice as failed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->markInvoiceFailed("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>markInvoiceSuccessful</summary>

<div>

Mark an open invoice as successful.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->markInvoiceSuccessful("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>reopenInvoice</summary>

<div>

Reopen a closed, manual invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->reopenInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>voidInvoice</summary>

<div>

Void a credit invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->voidInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>recordExternalTransaction</summary>

<div>

Record an external payment for a manual invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `payload` | <code>ExternalTransaction</code> | Yes | Request payload for: Record an external payment for a manual invoices. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->recordExternalTransaction("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    amount: 100.00,
    description: "Sample description",
    paymentMethod: "bacs",
    collectedAt: "string"
});
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

<details>
<summary>listInvoiceLineItems</summary>

<div>

List an invoice's line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `original` | <code>TrueEnum</code> | No | Filter by original field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>LineItemStateEnum</code> | No | Filter by state field. |
| `'type` | <code>LineItemTypeEnum</code> | No | Filter by type field. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `LineItemList|error`

**Sample code:**

```ballerina
recurly:LineItemList result = check recurlyClient->listInvoiceLineItems("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "plan_code": "200",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listInvoiceCouponRedemptions</summary>

<div>

List the coupon redemptions applied to an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `CouponRedemptionList|error`

**Sample code:**

```ballerina
recurly:CouponRedemptionList result = check recurlyClient->listInvoiceCouponRedemptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "discounted": 100.00,
      "created_at": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listRelatedInvoices</summary>

<div>

List an invoice's related credit or charge invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
recurly:InvoiceList result = check recurlyClient->listRelatedInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>refundInvoice</summary>

<div>

Refund an invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceId` | <code>string</code> | Yes | Invoice ID or number. For ID no prefix is used e.g. `e28zov4fw0v2`. For number use prefix `number-`, e.g. `number-1000`. For number with prefix or country code, use `number-` and `prefix`, e.g. `number-TEST-FR1001`. |
| `payload` | <code>InvoiceRefund</code> | Yes | Request payload for: Refund an invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
recurly:Invoice result = check recurlyClient->refundInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "amount",
    amount: 100.00,
    percentage: 1,
    refundMethod: "all_credit"
});
```

**Sample response:**

```json
{
  "reference_only_currency_conversion": {
    "date": "2026-01-15T00:00:00",
    "tax_in_cents": 100.00,
    "rate": "string"
  },
  "vat_number": "INV-0001",
  "origin": "carryforward_credit",
  "discount": 100.00,
  "created_at": "string",
  "net_terms_type": "net"
}
```

</div>
</details>

<details>
<summary>createInvoiceRetry</summary>

<div>

Create an invoice for revenue recovery.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RecoveryInvoiceCreate</code> | Yes | Request payload for: Create an invoice for revenue recovery. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createInvoiceRetry({
    externalRecoveryEligible: false,
    currency: "string",
    dueAt: "string",
    lineItems: [{
        unitAmount: 100.00,
        quantity: 1,
        customFields: [{
            name: "Sample name",
            value: "string"
        }]
    }],
    account: {
        code: "200",
        billingInfos: [{
            gatewayCode: "200",
            paymentGatewayReferences: [{}]
        }],
        dunningCampaignId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

#### Line items

<details>
<summary>listAccountLineItems</summary>

<div>

List an account's line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `original` | <code>TrueEnum</code> | No | Filter by original field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>LineItemStateEnum</code> | No | Filter by state field. |
| `'type` | <code>LineItemTypeEnum</code> | No | Filter by type field. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `LineItemList|error`

**Sample code:**

```ballerina
recurly:LineItemList result = check recurlyClient->listAccountLineItems("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "plan_code": "200",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createLineItem</summary>

<div>

Create a new line item for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>LineItemCreate</code> | Yes | Request payload for: Create a new line item for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LineItem|error`

**Sample code:**

```ballerina
recurly:LineItem result = check recurlyClient->createLineItem("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "charge",
    currency: "string",
    unitAmount: 100.00,
    endDate: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan_code": "200",
  "discount": 100.00,
  "type": "charge",
  "revenue_gl_account_code": "200",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listLineItems</summary>

<div>

List a site's line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `original` | <code>TrueEnum</code> | No | Filter by original field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>LineItemStateEnum</code> | No | Filter by state field. |
| `'type` | <code>LineItemTypeEnum</code> | No | Filter by type field. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `LineItemList|error`

**Sample code:**

```ballerina
recurly:LineItemList result = check recurlyClient->listLineItems();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "plan_code": "200",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getLineItem</summary>

<div>

Fetch a line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `lineItemId` | <code>string</code> | Yes | Line Item ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LineItem|error`

**Sample code:**

```ballerina
recurly:LineItem result = check recurlyClient->getLineItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan_code": "200",
  "discount": 100.00,
  "type": "charge",
  "revenue_gl_account_code": "200",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>removeLineItem</summary>

<div>

Delete an uninvoiced line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `lineItemId` | <code>string</code> | Yes | Line Item ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeLineItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Notes

<details>
<summary>listAccountNotes</summary>

<div>

List an account's notes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |

**Returns:** `AccountNoteList|error`

**Sample code:**

```ballerina
recurly:AccountNoteList result = check recurlyClient->listAccountNotes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "message": "string",
      "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createAccountNote</summary>

<div>

Create an account note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>AccountNoteCreate</code> | Yes | Request payload for: Create an account note. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountNote|error`

**Sample code:**

```ballerina
recurly:AccountNote result = check recurlyClient->createAccountNote("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    message: "string"
});
```

**Sample response:**

```json
{
  "message": "string",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "user": {
    "last_name": "Sample name",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getAccountNote</summary>

<div>

Fetch an account note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `accountNoteId` | <code>string</code> | Yes | Account Note ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountNote|error`

**Sample code:**

```ballerina
recurly:AccountNote result = check recurlyClient->getAccountNote("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "message": "string",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "user": {
    "last_name": "Sample name",
    "created_at": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>removeAccountNote</summary>

<div>

Delete an account note.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `accountNoteId` | <code>string</code> | Yes | Account Note ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeAccountNote("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Shipping addresses

<details>
<summary>listShippingAddresses</summary>

<div>

Fetch a list of an account's shipping addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ShippingAddressList|error`

**Sample code:**

```ballerina
recurly:ShippingAddressList result = check recurlyClient->listShippingAddresses("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "country": "string",
      "city": "string",
      "vat_number": "INV-0001"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createShippingAddress</summary>

<div>

Create a new shipping address for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `payload` | <code>ShippingAddressCreate</code> | Yes | Request payload for: Create a new shipping address for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingAddress|error`

**Sample code:**

```ballerina
recurly:ShippingAddress result = check recurlyClient->createShippingAddress("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    country: "string",
    city: "string",
    lastName: "Sample name",
    street1: "string",
    postalCode: "200",
    firstName: "Sample name"
});
```

**Sample response:**

```json
{
  "country": "string",
  "city": "string",
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getShippingAddress</summary>

<div>

Fetch an account's shipping address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `shippingAddressId` | <code>string</code> | Yes | Shipping Address ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingAddress|error`

**Sample code:**

```ballerina
recurly:ShippingAddress result = check recurlyClient->getShippingAddress("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "country": "string",
  "city": "string",
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateShippingAddress</summary>

<div>

Update an account's shipping address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `shippingAddressId` | <code>string</code> | Yes | Shipping Address ID. |
| `payload` | <code>ShippingAddressUpdate</code> | Yes | Request payload for: Update an account's shipping address. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingAddress|error`

**Sample code:**

```ballerina
recurly:ShippingAddress result = check recurlyClient->updateShippingAddress("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    country: "string",
    city: "string",
    vatNumber: "INV-0001",
    lastName: "Sample name"
});
```

**Sample response:**

```json
{
  "country": "string",
  "city": "string",
  "vat_number": "INV-0001",
  "last_name": "Sample name",
  "created_at": "string",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>removeShippingAddress</summary>

<div>

Remove an account's shipping address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `shippingAddressId` | <code>string</code> | Yes | Shipping Address ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeShippingAddress("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Subscriptions

<details>
<summary>listAccountSubscriptions</summary>

<div>

List an account's subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>FilterSubscriptionStateEnum</code> | No | Filter by state. - When `state=active`, `state=canceled`, `state=expired`, or `state=future`, subscriptions with states that match the query and only those subscriptions will be returned. - When `state=in_trial`, only subscriptions that have a trial_started_at date earlier than now and a trial_ends_at date later than now will be returned. - When `state=live`, only subscriptions that are in an active, canceled, or future state or are in trial will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `SubscriptionList|error`

**Sample code:**

```ballerina
recurly:SubscriptionList result = check recurlyClient->listAccountSubscriptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "converted_at": "string",
      "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "canceled_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listSubscriptions</summary>

<div>

List a site's subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>FilterSubscriptionStateEnum</code> | No | Filter by state. - When `state=active`, `state=canceled`, `state=expired`, or `state=future`, subscriptions with states that match the query and only those subscriptions will be returned. - When `state=in_trial`, only subscriptions that have a trial_started_at date earlier than now and a trial_ends_at date later than now will be returned. - When `state=live`, only subscriptions that are in an active, canceled, or future state or are in trial will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `SubscriptionList|error`

**Sample code:**

```ballerina
recurly:SubscriptionList result = check recurlyClient->listSubscriptions();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "converted_at": "string",
      "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "canceled_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createSubscription</summary>

<div>

Create a new subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubscriptionCreate</code> | Yes | Request payload for: Create a new subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->createSubscription({
    planCode: "200",
    currency: "string",
    account: {
        code: "200",
        shippingAddresses: [{
            country: "string",
            city: "string",
            lastName: "Sample name",
            street1: "string",
            postalCode: "200",
            firstName: "Sample name"
        }],
        externalAccounts: [{
            externalAccountCode: "200",
            externalConnectionType: "string"
        }]
    },
    startsAt: "string"
});
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>getSubscription</summary>

<div>

Fetch a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->getSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>updateSubscription</summary>

<div>

Update a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `payload` | <code>SubscriptionUpdate</code> | Yes | Request payload for: Update a subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->updateSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    remainingBillingCycles: 1,
    priceSegmentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    customFields: [{
        name: "Sample name",
        value: "string",
        sourceRecordId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }],
    revenueScheduleType: "at_range_end"
});
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>terminateSubscription</summary>

<div>

Terminate a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `charge` | <code>boolean</code> | No | Applicable only if the subscription has usage based add-ons and unbilled usage logged for the current billing cycle. If true, current billing cycle unbilled usage is billed on the final invoice. If false, Recurly will create a negative usage record for current billing cycle usage that will zero out the final invoice line items. Defaults to `true`. |
| `refund` | <code>RefundTypeEnum</code> | No | The type of refund to perform: * `full` - Performs a full refund of the last invoice for the current subscription term. * `partial` - Prorates a refund based on the amount of time remaining in the current bill cycle. * `none` - Terminates the subscription without a refund. In the event that the most recent invoice is a $0 invoice paid entirely by credit, Recurly will apply the credit back to the customer’s account. You may also terminate a subscription with no refund and then manually refund specific invoices. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->terminateSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>cancelSubscription</summary>

<div>

Cancel a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `payload` | <code>SubscriptionCancel</code> | Yes | Request payload for: Cancel a subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->cancelSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    timeframe: "bill_date"
});
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>reactivateSubscription</summary>

<div>

Reactivate a canceled subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->reactivateSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>pauseSubscription</summary>

<div>

Pause subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `payload` | <code>SubscriptionPause</code> | Yes | Request payload for: Pause subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->pauseSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    remainingPauseCycles: 1
});
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>resumeSubscription</summary>

<div>

Resume subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->resumeSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>convertTrial</summary>

<div>

Convert trial subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Subscription|error`

**Sample code:**

```ballerina
recurly:Subscription result = check recurlyClient->convertTrial("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "converted_at": "string",
  "price_segment_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "renewal_billing_cycles": 1,
  "pending_change": {
    "quantity": 1,
    "custom_fields": [
      {
        "name": "Sample name",
        "value": "string"
      }
    ],
    "tax_inclusive": false
  }
}
```

</div>
</details>

<details>
<summary>getPreviewRenewal</summary>

<div>

Fetch a preview of a subscription's renewal invoice(s).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->getPreviewRenewal("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getSubscriptionChange</summary>

<div>

Fetch a subscription's pending change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SubscriptionChange|error`

**Sample code:**

```ballerina
recurly:SubscriptionChange result = check recurlyClient->getSubscriptionChange("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "quantity": 1,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "business_entity": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "tax_inclusive": false,
  "revenue_schedule_type": "at_range_end",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>createSubscriptionChange</summary>

<div>

Create a new subscription change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `payload` | <code>SubscriptionChangeCreate</code> | Yes | Request payload for: Create a new subscription change. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SubscriptionChange|error?`

**Sample code:**

```ballerina
recurly:SubscriptionChange? result = check recurlyClient->createSubscriptionChange("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    quantity: 1,
    prorationSettings: {
        charge: "full_amount",
        credit: "full_amount"
    },
    priceSegmentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "quantity": 1,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "business_entity": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "tax_inclusive": false,
  "revenue_schedule_type": "at_range_end",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>removeSubscriptionChange</summary>

<div>

Delete the pending subscription change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeSubscriptionChange("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>previewSubscriptionChange</summary>

<div>

Preview a new subscription change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `payload` | <code>SubscriptionChangeCreate</code> | Yes | Request payload for: Preview a new subscription change. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SubscriptionChange|error`

**Sample code:**

```ballerina
recurly:SubscriptionChange result = check recurlyClient->previewSubscriptionChange("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    quantity: 1,
    prorationSettings: {
        charge: "full_amount",
        credit: "full_amount"
    },
    priceSegmentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "quantity": 1,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "business_entity": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "tax_inclusive": false,
  "revenue_schedule_type": "at_range_end",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>listSubscriptionInvoices</summary>

<div>

List a subscription's invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `state` | <code>InvoiceStateQueryParamEnum</code> | No | Invoice state. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterInvoiceTypeEnum</code> | No | Filter by type when: - `type=charge`, only charge invoices will be returned. - `type=credit`, only credit invoices will be returned. - `type=non-legacy`, only charge and credit invoices will be returned. - `type=legacy`, only legacy invoices will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
recurly:InvoiceList result = check recurlyClient->listSubscriptionInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listSubscriptionLineItems</summary>

<div>

List a subscription's line items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `original` | <code>TrueEnum</code> | No | Filter by original field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>LineItemStateEnum</code> | No | Filter by state field. |
| `'type` | <code>LineItemTypeEnum</code> | No | Filter by type field. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `LineItemList|error`

**Sample code:**

```ballerina
recurly:LineItemList result = check recurlyClient->listSubscriptionLineItems("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "plan_code": "200",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listSubscriptionCouponRedemptions</summary>

<div>

List the coupon redemptions for a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `CouponRedemptionList|error`

**Sample code:**

```ballerina
recurly:CouponRedemptionList result = check recurlyClient->listSubscriptionCouponRedemptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "discounted": 100.00,
      "created_at": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getSubscriptionCouponRedemption</summary>

<div>

Show the coupon redemption for a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `couponRedemptionId` | <code>string</code> | Yes | Coupon Redemption ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->getSubscriptionCouponRedemption("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>removeSubscriptionCouponRedemption</summary>

<div>

Delete the coupon redemption from a subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `couponRedemptionId` | <code>string</code> | Yes | Coupon Redemption ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CouponRedemption|error`

**Sample code:**

```ballerina
recurly:CouponRedemption result = check recurlyClient->removeSubscriptionCouponRedemption("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "discounted": 100.00,
  "coupon": {
    "redeem_by": "string",
    "code": "200",
    "unique_coupon_codes_count": 1
  },
  "created_at": "string",
  "remaining_duration": {
    "expires_at": "string",
    "redemptions_remaining": 1,
    "type": "forever"
  },
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscription_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUsage</summary>

<div>

List a subscription add-on's usage records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=usage_timestamp` or `sort=recorded_timestamp`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=usage_timestamp` or `sort=recorded_timestamp`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `billingStatus` | <code>BillingStatusEnum</code> | No | Filter by usage record's billing status. |
| `sort` | <code>UsageSortEnum</code> | No | Sort field. You *really* only want to sort by `usage_timestamp` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `UsageList|error`

**Sample code:**

```ballerina
recurly:UsageList result = check recurlyClient->listUsage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "amount": 100.00,
      "usage_percentage": 100.00,
      "merchant_tag": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createUsage</summary>

<div>

Log a usage record on this subscription add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subscriptionId` | <code>string</code> | Yes | Subscription ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `payload` | <code>UsageCreate</code> | Yes | Request payload for: Log a usage record on this subscription add-on. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Usage|error`

**Sample code:**

```ballerina
recurly:Usage result = check recurlyClient->createUsage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    amount: 100.00,
    usageTimestamp: "string",
    merchantTag: "string",
    recordingTimestamp: "string"
});
```

**Sample response:**

```json
{
  "amount": 100.00,
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "unit_amount_decimal": "string"
    }
  ],
  "usage_percentage": 100.00,
  "merchant_tag": "string",
  "unit_amount_decimal": "string",
  "created_at": "string"
}
```

</div>
</details>

#### Transactions

<details>
<summary>listAccountTransactions</summary>

<div>

List an account's transactions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `success` | <code>TrueEnum</code> | No | Filter by success field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterTransactionTypeEnum</code> | No | Filter by type field. The value `payment` will return both `purchase` and `capture` transactions. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `TransactionList|error`

**Sample code:**

```ballerina
recurly:TransactionList result = check recurlyClient->listAccountTransactions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listTransactions</summary>

<div>

List a site's transactions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `success` | <code>TrueEnum</code> | No | Filter by success field. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterTransactionTypeEnum</code> | No | Filter by type field. The value `payment` will return both `purchase` and `capture` transactions. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `TransactionList|error`

**Sample code:**

```ballerina
recurly:TransactionList result = check recurlyClient->listTransactions();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getTransaction</summary>

<div>

Fetch a transaction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transactionId` | <code>string</code> | Yes | Transaction ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Transaction|error`

**Sample code:**

```ballerina
recurly:Transaction result = check recurlyClient->getTransaction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "status_message": "string",
  "voided_at": "string",
  "ip_address_v4": "string",
  "avs_check": "A",
  "original_transaction_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status_code": "200"
}
```

</div>
</details>

#### Account acquisition list

<details>
<summary>listAccountAcquisition</summary>

<div>

List a site's account acquisition data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AccountAcquisitionList|error`

**Sample code:**

```ballerina
recurly:AccountAcquisitionList result = check recurlyClient->listAccountAcquisition();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "subchannel": "string",
      "acquired_at": "string",
      "channel": "advertising"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Coupons

<details>
<summary>listCoupons</summary>

<div>

List a site's coupons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `CouponList|error`

**Sample code:**

```ballerina
recurly:CouponList result = check recurlyClient->listCoupons();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "redeem_by": "string",
      "code": "200",
      "unique_coupon_codes_count": 1
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createCoupon</summary>

<div>

Create a new coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CouponCreate</code> | Yes | Request payload for: Create a new coupon. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Coupon|error`

**Sample code:**

```ballerina
recurly:Coupon result = check recurlyClient->createCoupon({
    code: "200",
    discountType: "fixed",
    name: "Sample name",
    redeemByDate: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "redeem_by": "string",
  "code": "200",
  "unique_coupon_codes_count": 1,
  "discount": {
    "type": "fixed",
    "percent": 1
  },
  "created_at": "string",
  "expired_at": "string"
}
```

</div>
</details>

<details>
<summary>getCoupon</summary>

<div>

Fetch a coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Coupon|error`

**Sample code:**

```ballerina
recurly:Coupon result = check recurlyClient->getCoupon("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeem_by": "string",
  "code": "200",
  "unique_coupon_codes_count": 1,
  "discount": {
    "type": "fixed",
    "percent": 1
  },
  "created_at": "string",
  "expired_at": "string"
}
```

</div>
</details>

<details>
<summary>updateCoupon</summary>

<div>

Update an active coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `payload` | <code>CouponUpdate</code> | Yes | Request payload for: Update an active coupon. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Coupon|error`

**Sample code:**

```ballerina
recurly:Coupon result = check recurlyClient->updateCoupon("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    redeemByDate: "2026-01-15T00:00:00",
    maxRedemptions: 1,
    maxRedemptionsPerAccount: 1,
    redeemByIntervalAmount: 1
});
```

**Sample response:**

```json
{
  "redeem_by": "string",
  "code": "200",
  "unique_coupon_codes_count": 1,
  "discount": {
    "type": "fixed",
    "percent": 1
  },
  "created_at": "string",
  "expired_at": "string"
}
```

</div>
</details>

<details>
<summary>deactivateCoupon</summary>

<div>

Expire a coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Coupon|error`

**Sample code:**

```ballerina
recurly:Coupon result = check recurlyClient->deactivateCoupon("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeem_by": "string",
  "code": "200",
  "unique_coupon_codes_count": 1,
  "discount": {
    "type": "fixed",
    "percent": 1
  },
  "created_at": "string",
  "expired_at": "string"
}
```

</div>
</details>

<details>
<summary>generateUniqueCouponCodes</summary>

<div>

Generate unique coupon codes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `payload` | <code>CouponBulkCreate</code> | Yes | Request payload for: Generate unique coupon codes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UniqueCouponCodeParams|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCodeParams result = check recurlyClient->generateUniqueCouponCodes("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    numberOfUniqueCodes: 1
});
```

**Sample response:**

```json
{
  "limit": 1,
  "begin_time": "string",
  "sort": "string",
  "order": "string"
}
```

</div>
</details>

<details>
<summary>generateUniqueCouponCodesSync</summary>

<div>

Generate unique coupon codes synchronously.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `payload` | <code>CouponBulkCreateSync</code> | Yes | Request payload for: Generate unique coupon codes synchronously. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UniqueCouponCodeGenerationResponse|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCodeGenerationResponse result = check recurlyClient->generateUniqueCouponCodesSync("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    numberOfUniqueCodes: 1
});
```

**Sample response:**

```json
{
  "unique_coupon_codes": [
    {
      "redeemed_at": "string",
      "code": "200",
      "bulk_coupon_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "object": "string"
}
```

</div>
</details>

<details>
<summary>restoreCoupon</summary>

<div>

Restore an inactive coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `payload` | <code>CouponUpdate</code> | Yes | Request payload for: Restore an inactive coupon. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Coupon|error`

**Sample code:**

```ballerina
recurly:Coupon result = check recurlyClient->restoreCoupon("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    redeemByDate: "2026-01-15T00:00:00",
    maxRedemptions: 1,
    maxRedemptionsPerAccount: 1,
    redeemByIntervalAmount: 1
});
```

**Sample response:**

```json
{
  "redeem_by": "string",
  "code": "200",
  "unique_coupon_codes_count": 1,
  "discount": {
    "type": "fixed",
    "percent": 1
  },
  "created_at": "string",
  "expired_at": "string"
}
```

</div>
</details>

<details>
<summary>listUniqueCouponCodes</summary>

<div>

List unique coupon codes associated with a bulk coupon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `couponId` | <code>string</code> | Yes | Coupon ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-10off`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redeemed` | <code>FilterRedeemedEnum</code> | No | Filter unique coupon codes by redemption status. `true` for redeemed, `false` for not redeemed. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `UniqueCouponCodeList|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCodeList result = check recurlyClient->listUniqueCouponCodes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "redeemed_at": "string",
      "code": "200",
      "bulk_coupon_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Custom field definitions

<details>
<summary>listCustomFieldDefinitions</summary>

<div>

List a site's custom field definitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `relatedType` | <code>RelatedTypeEnum</code> | No | Filter by related type. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `CustomFieldDefinitionList|error`

**Sample code:**

```ballerina
recurly:CustomFieldDefinitionList result = check recurlyClient->listCustomFieldDefinitions();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "user_access": "api_only"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getCustomFieldDefinition</summary>

<div>

Fetch an custom field definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldDefinitionId` | <code>string</code> | Yes | Custom Field Definition ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFieldDefinition|error`

**Sample code:**

```ballerina
recurly:CustomFieldDefinition result = check recurlyClient->getCustomFieldDefinition("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "user_access": "api_only",
  "tooltip": "string",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### General ledger accounts

<details>
<summary>listGeneralLedgerAccounts</summary>

<div>

List a site's general ledger accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `accountType` | <code>GeneralLedgerAccountTypeEnum</code> | No | General Ledger Account type by which to filter the response. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `GeneralLedgerAccountList|error`

**Sample code:**

```ballerina
recurly:GeneralLedgerAccountList result = check recurlyClient->listGeneralLedgerAccounts();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "account_type": "liability",
      "code": "200",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createGeneralLedgerAccount</summary>

<div>

Create a new general ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GeneralLedgerAccountCreate</code> | Yes | Request payload for: Create a new general ledger account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GeneralLedgerAccount|error`

**Sample code:**

```ballerina
recurly:GeneralLedgerAccount result = check recurlyClient->createGeneralLedgerAccount({
    accountType: "liability",
    code: "200",
    description: "Sample description"
});
```

**Sample response:**

```json
{
  "account_type": "liability",
  "code": "200",
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getGeneralLedgerAccount</summary>

<div>

Fetch a general ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `generalLedgerAccountId` | <code>string</code> | Yes | General Ledger Account ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GeneralLedgerAccount|error`

**Sample code:**

```ballerina
recurly:GeneralLedgerAccount result = check recurlyClient->getGeneralLedgerAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "account_type": "liability",
  "code": "200",
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateGeneralLedgerAccount</summary>

<div>

Update a general ledger account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `generalLedgerAccountId` | <code>string</code> | Yes | General Ledger Account ID. |
| `payload` | <code>GeneralLedgerAccountUpdate</code> | Yes | Request payload for: Update a general ledger account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GeneralLedgerAccount|error`

**Sample code:**

```ballerina
recurly:GeneralLedgerAccount result = check recurlyClient->updateGeneralLedgerAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    code: "200",
    description: "Sample description"
});
```

**Sample response:**

```json
{
  "account_type": "liability",
  "code": "200",
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Performance obligations

<details>
<summary>getPerformanceObligation</summary>

<div>

Get a single Performance Obligation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `performanceObligationId` | <code>string</code> | Yes | Performance Obligation id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PerformanceObligation|error`

**Sample code:**

```ballerina
recurly:PerformanceObligation result = check recurlyClient->getPerformanceObligation("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getPerformanceObligations</summary>

<div>

Get a site's Performance Obligations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PerformanceObligationList|error`

**Sample code:**

```ballerina
recurly:PerformanceObligationList result = check recurlyClient->getPerformanceObligations();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Invoice templates

<details>
<summary>listInvoiceTemplateAccounts</summary>

<div>

List an invoice template's associated accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceTemplateId` | <code>string</code> | Yes | Invoice template ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `subscriber` | <code>boolean</code> | No | Filter for accounts with or without a subscription in the `active`, `canceled`, or `future` state. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `pastDue` | <code>TrueEnum</code> | No | Filter for accounts with an invoice in the `past_due` state. |
| `email` | <code>string</code> | No | Filter for accounts with this exact email address. A blank value will return accounts with both `null` and `""` email addresses. Note that multiple accounts can share one email address. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AccountList|error`

**Sample code:**

```ballerina
recurly:AccountList result = check recurlyClient->listInvoiceTemplateAccounts("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "has_future_subscription": false,
      "has_active_subscription": false,
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listInvoiceTemplates</summary>

<div>

Show the invoice templates for a site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `InvoiceTemplateList|error`

**Sample code:**

```ballerina
recurly:InvoiceTemplateList result = check recurlyClient->listInvoiceTemplates();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "code": "200",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getInvoiceTemplate</summary>

<div>

Fetch an invoice template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceTemplateId` | <code>string</code> | Yes | Invoice template ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceTemplate|error`

**Sample code:**

```ballerina
recurly:InvoiceTemplate result = check recurlyClient->getInvoiceTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Items

<details>
<summary>listItems</summary>

<div>

List a site's items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ItemList|error`

**Sample code:**

```ballerina
recurly:ItemList result = check recurlyClient->listItems();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "external_sku": "string",
      "code": "200",
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createItem</summary>

<div>

Create a new item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemCreate</code> | Yes | Request payload for: Create a new item. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
recurly:Item result = check recurlyClient->createItem({
    code: "200",
    name: "Sample name",
    externalSku: "string",
    performanceObligationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "external_sku": "string",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tax_exempt": false,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "description": "Sample description"
}
```

</div>
</details>

<details>
<summary>getItem</summary>

<div>

Fetch an item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | Item ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-red`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
recurly:Item result = check recurlyClient->getItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_sku": "string",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tax_exempt": false,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "description": "Sample description"
}
```

</div>
</details>

<details>
<summary>updateItem</summary>

<div>

Update an active item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | Item ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-red`. |
| `payload` | <code>ItemUpdate</code> | Yes | Request payload for: Update an active item. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
recurly:Item result = check recurlyClient->updateItem("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    externalSku: "string",
    code: "200",
    performanceObligationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    taxExempt: false
});
```

**Sample response:**

```json
{
  "external_sku": "string",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tax_exempt": false,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "description": "Sample description"
}
```

</div>
</details>

<details>
<summary>deactivateItem</summary>

<div>

Deactivate an item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | Item ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-red`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
recurly:Item result = check recurlyClient->deactivateItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_sku": "string",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tax_exempt": false,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "description": "Sample description"
}
```

</div>
</details>

<details>
<summary>reactivateItem</summary>

<div>

Reactivate an inactive item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | Item ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-red`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
recurly:Item result = check recurlyClient->reactivateItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_sku": "string",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "tax_exempt": false,
  "custom_fields": [
    {
      "name": "Sample name",
      "value": "string",
      "source_record_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "description": "Sample description"
}
```

</div>
</details>

#### Measured units

<details>
<summary>listMeasuredUnit</summary>

<div>

List a site's measured units.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `MeasuredUnitList|error`

**Sample code:**

```ballerina
recurly:MeasuredUnitList result = check recurlyClient->listMeasuredUnit();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "description": "Sample description"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createMeasuredUnit</summary>

<div>

Create a new measured unit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MeasuredUnitCreate</code> | Yes | Request payload for: Create a new measured unit. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MeasuredUnit|error`

**Sample code:**

```ballerina
recurly:MeasuredUnit result = check recurlyClient->createMeasuredUnit({
    name: "Sample name",
    displayName: "Sample name",
    description: "Sample description"
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "active"
}
```

</div>
</details>

<details>
<summary>getMeasuredUnit</summary>

<div>

Fetch a measured unit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `measuredUnitId` | <code>string</code> | Yes | Measured unit ID or name. For ID no prefix is used e.g. `e28zov4fw0v2`. For name use prefix `name-`, e.g. `name-Storage`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MeasuredUnit|error`

**Sample code:**

```ballerina
recurly:MeasuredUnit result = check recurlyClient->getMeasuredUnit("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "active"
}
```

</div>
</details>

<details>
<summary>updateMeasuredUnit</summary>

<div>

Update a measured unit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `measuredUnitId` | <code>string</code> | Yes | Measured unit ID or name. For ID no prefix is used e.g. `e28zov4fw0v2`. For name use prefix `name-`, e.g. `name-Storage`. |
| `payload` | <code>MeasuredUnitUpdate</code> | Yes | Request payload for: Update a measured unit. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MeasuredUnit|error`

**Sample code:**

```ballerina
recurly:MeasuredUnit result = check recurlyClient->updateMeasuredUnit("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name",
    description: "Sample description",
    displayName: "Sample name"
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "active"
}
```

</div>
</details>

<details>
<summary>removeMeasuredUnit</summary>

<div>

Remove a measured unit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `measuredUnitId` | <code>string</code> | Yes | Measured unit ID or name. For ID no prefix is used e.g. `e28zov4fw0v2`. For name use prefix `name-`, e.g. `name-Storage`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MeasuredUnit|error`

**Sample code:**

```ballerina
recurly:MeasuredUnit result = check recurlyClient->removeMeasuredUnit("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "active"
}
```

</div>
</details>

#### External products

<details>
<summary>listExternalProducts</summary>

<div>

List a site's external products.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `ExternalProductList|error`

**Sample code:**

```ballerina
recurly:ExternalProductList result = check recurlyClient->listExternalProducts();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "created_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createExternalProduct</summary>

<div>

Create an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExternalProductCreate</code> | Yes | Request payload for: Create an external product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProduct|error`

**Sample code:**

```ballerina
recurly:ExternalProduct result = check recurlyClient->createExternalProduct({
    name: "Sample name",
    externalProductReferences: [{
        externalConnectionType: "string",
        referenceCode: "200"
    }],
    planId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "external_product_references": [
    {
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00",
      "reference_code": "200"
    }
  ],
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>getExternalProduct</summary>

<div>

Fetch an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProduct|error`

**Sample code:**

```ballerina
recurly:ExternalProduct result = check recurlyClient->getExternalProduct("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_product_references": [
    {
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00",
      "reference_code": "200"
    }
  ],
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>updateExternalProduct</summary>

<div>

Update an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `payload` | <code>ExternalProductUpdate</code> | Yes | Request payload for: Update an external product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProduct|error`

**Sample code:**

```ballerina
recurly:ExternalProduct result = check recurlyClient->updateExternalProduct("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    planId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "external_product_references": [
    {
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00",
      "reference_code": "200"
    }
  ],
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>deactivateExternalProducts</summary>

<div>

Deactivate an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProduct|error`

**Sample code:**

```ballerina
recurly:ExternalProduct result = check recurlyClient->deactivateExternalProducts("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_product_references": [
    {
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00",
      "reference_code": "200"
    }
  ],
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "plan": {
    "code": "200",
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>listExternalProductReferences</summary>

<div>

List the external product references for an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `ExternalProductReferenceCollection|error`

**Sample code:**

```ballerina
recurly:ExternalProductReferenceCollection result = check recurlyClient->listExternalProductReferences("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "external_connection_type": "string",
      "updated_at": "2026-01-15T00:00:00",
      "reference_code": "200"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createExternalProductReference</summary>

<div>

Create an external product reference on an external product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `payload` | <code>ExternalProductReferenceCreate</code> | Yes | Request payload for: Create an external product reference on an external product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProductReferenceMini|error`

**Sample code:**

```ballerina
recurly:ExternalProductReferenceMini result = check recurlyClient->createExternalProductReference("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    externalConnectionType: "string",
    referenceCode: "200"
});
```

**Sample response:**

```json
{
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "reference_code": "200",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getExternalProductReference</summary>

<div>

Fetch an external product reference.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `externalProductReferenceId` | <code>string</code> | Yes | External product reference ID, e.g. `d39iun2fw1v4`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProductReferenceMini|error`

**Sample code:**

```ballerina
recurly:ExternalProductReferenceMini result = check recurlyClient->getExternalProductReference("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "reference_code": "200",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

<details>
<summary>deactivateExternalProductReference</summary>

<div>

Deactivate an external product reference.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalProductId` | <code>string</code> | Yes | External product id. |
| `externalProductReferenceId` | <code>string</code> | Yes | External product reference ID, e.g. `d39iun2fw1v4`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalProductReferenceMini|error`

**Sample code:**

```ballerina
recurly:ExternalProductReferenceMini result = check recurlyClient->deactivateExternalProductReference("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "external_connection_type": "string",
  "updated_at": "2026-01-15T00:00:00",
  "reference_code": "200",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

#### External subscriptions

<details>
<summary>listExternalSubscriptions</summary>

<div>

List the external subscriptions on a site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `ExternalSubscriptionList|error`

**Sample code:**

```ballerina
recurly:ExternalSubscriptionList result = check recurlyClient->listExternalSubscriptions();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "quantity": 1,
      "test": false,
      "canceled_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createExternalSubscription</summary>

<div>

Create an external subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExternalSubscriptionCreate</code> | Yes | Request payload for: Create an external subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalSubscription|error`

**Sample code:**

```ballerina
recurly:ExternalSubscription result = check recurlyClient->createExternalSubscription({
    externalId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    activatedAt: "string",
    expiresAt: "string",
    externalProductReference: {
        externalConnectionType: "string",
        referenceCode: "200"
    }
});
```

**Sample response:**

```json
{
  "quantity": 1,
  "test": false,
  "external_product_reference": {
    "external_connection_type": "string",
    "updated_at": "2026-01-15T00:00:00",
    "reference_code": "200"
  },
  "canceled_at": "string",
  "last_purchased": "string",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>getExternalSubscription</summary>

<div>

Fetch an external subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription ID, external_id or uuid. For ID no prefix is used e.g. `e28zov4fw0v2`. For external_id use prefix `external-id-`, e.g. `external-id-123456` and for uuid use prefix `uuid-` e.g. `uuid-7293239bae62777d8c1ae044a9843633`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalSubscription|error`

**Sample code:**

```ballerina
recurly:ExternalSubscription result = check recurlyClient->getExternalSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "quantity": 1,
  "test": false,
  "external_product_reference": {
    "external_connection_type": "string",
    "updated_at": "2026-01-15T00:00:00",
    "reference_code": "200"
  },
  "canceled_at": "string",
  "last_purchased": "string",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>upsertExternalSubscription</summary>

<div>

Update an external subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription id. |
| `payload` | <code>ExternalSubscriptionUpdate</code> | Yes | Request payload for: Update an external subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalSubscription|error`

**Sample code:**

```ballerina
recurly:ExternalSubscription result = check recurlyClient->upsertExternalSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    externalProductReference: {
        externalConnectionType: "string",
        referenceCode: "200"
    },
    activatedAt: "string",
    quantity: 1,
    expiresAt: "string"
});
```

**Sample response:**

```json
{
  "quantity": 1,
  "test": false,
  "external_product_reference": {
    "external_connection_type": "string",
    "updated_at": "2026-01-15T00:00:00",
    "reference_code": "200"
  },
  "canceled_at": "string",
  "last_purchased": "string",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>listExternalSubscriptionInvoices</summary>

<div>

List the external invoices on an external subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ExternalInvoiceList|error`

**Sample code:**

```ballerina
recurly:ExternalInvoiceList result = check recurlyClient->listExternalSubscriptionInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "total": "string",
      "purchased_at": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createExternalInvoice</summary>

<div>

Create an external invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription id. |
| `payload` | <code>ExternalInvoiceCreate</code> | Yes | Request payload for: Create an external invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalInvoice|error`

**Sample code:**

```ballerina
recurly:ExternalInvoice result = check recurlyClient->createExternalInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    total: "string",
    purchasedAt: "string",
    externalId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    currency: "string",
    state: "paid"
});
```

**Sample response:**

```json
{
  "total": "string",
  "purchased_at": "string",
  "updated_at": "2026-01-15T00:00:00",
  "external_subscription": {
    "quantity": 1,
    "test": false,
    "canceled_at": "string"
  },
  "created_at": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listExternalSubscriptionPhases</summary>

<div>

List the external payment phases on an external subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ExternalPaymentPhaseList|error`

**Sample code:**

```ballerina
recurly:ExternalPaymentPhaseList result = check recurlyClient->listExternalSubscriptionPhases("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "amount": "string",
      "created_at": "string",
      "offer_name": "Sample name"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getExternalSubscriptionPhase</summary>

<div>

Fetch an external payment phase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalSubscriptionId` | <code>string</code> | Yes | External subscription id. |
| `externalPaymentPhaseId` | <code>string</code> | Yes | External payment phase ID, e.g. `a34ypb2ef9w1`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExternalPaymentPhase|error`

**Sample code:**

```ballerina
recurly:ExternalPaymentPhase result = check recurlyClient->getExternalSubscriptionPhase("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "amount": "string",
  "created_at": "string",
  "offer_name": "Sample name",
  "starting_billing_period_index": 1,
  "ending_billing_period_index": 1,
  "updated_at": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>listAccountExternalSubscriptions</summary>

<div>

List an account's external subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `ExternalSubscriptionList|error`

**Sample code:**

```ballerina
recurly:ExternalSubscriptionList result = check recurlyClient->listAccountExternalSubscriptions("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "quantity": 1,
      "test": false,
      "canceled_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Plans

<details>
<summary>listPlans</summary>

<div>

List a site's plans.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `PlanList|error`

**Sample code:**

```ballerina
recurly:PlanList result = check recurlyClient->listPlans();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "name": "Sample name",
      "code": "200",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createPlan</summary>

<div>

Create a plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PlanCreate</code> | Yes | Request payload for: Create a plan. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Plan|error`

**Sample code:**

```ballerina
recurly:Plan result = check recurlyClient->createPlan({
    code: "200",
    name: "Sample name",
    currencies: [{
        setupFee: 100.00,
        priceSegmentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        taxInclusive: false
    }],
    intervalUnit: "days"
});
```

**Sample response:**

```json
{
  "name": "Sample name",
  "code": "200",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string",
  "interval_unit": "days",
  "pricing_model": "fixed"
}
```

</div>
</details>

<details>
<summary>getPlan</summary>

<div>

Fetch a plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Plan|error`

**Sample code:**

```ballerina
recurly:Plan result = check recurlyClient->getPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "name": "Sample name",
  "code": "200",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string",
  "interval_unit": "days",
  "pricing_model": "fixed"
}
```

</div>
</details>

<details>
<summary>updatePlan</summary>

<div>

Update a plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `payload` | <code>PlanUpdate</code> | Yes | Request payload for: Update a plan. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Plan|error`

**Sample code:**

```ballerina
recurly:Plan result = check recurlyClient->updatePlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    code: "200",
    setupFees: [{
        currency: "string",
        unitAmount: 100.00
    }],
    name: "Sample name",
    rampIntervals: [{
        startingBillingCycle: 1,
        currencies: [{
            currency: "string",
            unitAmount: 100.00
        }]
    }]
});
```

**Sample response:**

```json
{
  "name": "Sample name",
  "code": "200",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string",
  "interval_unit": "days",
  "pricing_model": "fixed"
}
```

</div>
</details>

<details>
<summary>removePlan</summary>

<div>

Remove a plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Plan|error`

**Sample code:**

```ballerina
recurly:Plan result = check recurlyClient->removePlan("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "name": "Sample name",
  "code": "200",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string",
  "interval_unit": "days",
  "pricing_model": "fixed"
}
```

</div>
</details>

<details>
<summary>listPlanAddOns</summary>

<div>

List a plan's add-ons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AddOnList|error`

**Sample code:**

```ballerina
recurly:AddOnList result = check recurlyClient->listPlanAddOns("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "code": "200",
      "name": "Sample name",
      "external_sku": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createPlanAddOn</summary>

<div>

Create an add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `payload` | <code>AddOnCreate</code> | Yes | Request payload for: Create an add-on. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddOn|error`

**Sample code:**

```ballerina
recurly:AddOn result = check recurlyClient->createPlanAddOn("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    code: "200",
    name: "Sample name",
    itemCode: "200",
    tiers: [{
        endingQuantity: 1,
        usagePercentage: "string",
        currencies: [{
            currency: "string"
        }]
    }]
});
```

**Sample response:**

```json
{
  "code": "200",
  "name": "Sample name",
  "external_sku": "string",
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "currencies": [
        {
          "currency": "string"
        }
      ]
    }
  ],
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usage_percentage": 100.00
}
```

</div>
</details>

<details>
<summary>getPlanAddOn</summary>

<div>

Fetch a plan's add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddOn|error`

**Sample code:**

```ballerina
recurly:AddOn result = check recurlyClient->getPlanAddOn("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "name": "Sample name",
  "external_sku": "string",
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "currencies": [
        {
          "currency": "string"
        }
      ]
    }
  ],
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usage_percentage": 100.00
}
```

</div>
</details>

<details>
<summary>updatePlanAddOn</summary>

<div>

Update an add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `payload` | <code>AddOnUpdate</code> | Yes | Request payload for: Update an add-on. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddOn|error`

**Sample code:**

```ballerina
recurly:AddOn result = check recurlyClient->updatePlanAddOn("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    tiers: [{
        endingQuantity: 1,
        usagePercentage: "string",
        currencies: [{
            currency: "string"
        }]
    }],
    code: "200",
    performanceObligationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    displayQuantity: false
});
```

**Sample response:**

```json
{
  "code": "200",
  "name": "Sample name",
  "external_sku": "string",
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "currencies": [
        {
          "currency": "string"
        }
      ]
    }
  ],
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usage_percentage": 100.00
}
```

</div>
</details>

<details>
<summary>removePlanAddOn</summary>

<div>

Remove an add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `planId` | <code>string</code> | Yes | Plan ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddOn|error`

**Sample code:**

```ballerina
recurly:AddOn result = check recurlyClient->removePlanAddOn("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "name": "Sample name",
  "external_sku": "string",
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "currencies": [
        {
          "currency": "string"
        }
      ]
    }
  ],
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usage_percentage": 100.00
}
```

</div>
</details>

#### Price segments

<details>
<summary>listPriceSegments</summary>

<div>

List a site's price segments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `PriceSegmentList|error`

**Sample code:**

```ballerina
recurly:PriceSegmentList result = check recurlyClient->listPriceSegments();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "code": "200",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "object": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getPriceSegment</summary>

<div>

Fetch a price segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `priceSegmentId` | <code>PriceSegmentIdOrCode</code> | Yes | The price segment ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PriceSegment|error`

**Sample code:**

```ballerina
recurly:PriceSegment result = check recurlyClient->getPriceSegment("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "object": "string"
}
```

</div>
</details>

#### Add-ons

<details>
<summary>listAddOns</summary>

<div>

List a site's add-ons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `state` | <code>ActiveStateEnum</code> | No | Filter by state. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `AddOnList|error`

**Sample code:**

```ballerina
recurly:AddOnList result = check recurlyClient->listAddOns();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "code": "200",
      "name": "Sample name",
      "external_sku": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getAddOn</summary>

<div>

Fetch an add-on.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `addOnId` | <code>string</code> | Yes | Add-on ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-gold`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddOn|error`

**Sample code:**

```ballerina
recurly:AddOn result = check recurlyClient->getAddOn("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "name": "Sample name",
  "external_sku": "string",
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "currencies": [
        {
          "currency": "string"
        }
      ]
    }
  ],
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "usage_percentage": 100.00
}
```

</div>
</details>

#### Shipping methods

<details>
<summary>listShippingMethods</summary>

<div>

List a site's shipping methods.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `ShippingMethodList|error`

**Sample code:**

```ballerina
recurly:ShippingMethodList result = check recurlyClient->listShippingMethods();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "accounting_code": "200",
      "tax_code": "200",
      "code": "200"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createShippingMethod</summary>

<div>

Create a new shipping method.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ShippingMethodCreate</code> | Yes | Request payload for: Create a new shipping method. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingMethod|error`

**Sample code:**

```ballerina
recurly:ShippingMethod result = check recurlyClient->createShippingMethod({
    code: "200",
    name: "Sample name",
    accountingCode: "200",
    taxCode: "200"
});
```

**Sample response:**

```json
{
  "accounting_code": "200",
  "tax_code": "200",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getShippingMethod</summary>

<div>

Fetch a shipping method.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shippingMethodId` | <code>string</code> | Yes | Shipping Method ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-usps_2-day`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingMethod|error`

**Sample code:**

```ballerina
recurly:ShippingMethod result = check recurlyClient->getShippingMethod("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "accounting_code": "200",
  "tax_code": "200",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>updateShippingMethod</summary>

<div>

Update an active Shipping Method.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shippingMethodId` | <code>string</code> | Yes | Shipping Method ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-usps_2-day`. |
| `payload` | <code>ShippingMethodUpdate</code> | Yes | Request payload for: Update an active Shipping Method. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingMethod|error`

**Sample code:**

```ballerina
recurly:ShippingMethod result = check recurlyClient->updateShippingMethod("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountingCode: "200",
    taxCode: "200",
    code: "200",
    performanceObligationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "accounting_code": "200",
  "tax_code": "200",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>deactivateShippingMethod</summary>

<div>

Deactivate a shipping method.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shippingMethodId` | <code>string</code> | Yes | Shipping Method ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-usps_2-day`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ShippingMethod|error`

**Sample code:**

```ballerina
recurly:ShippingMethod result = check recurlyClient->deactivateShippingMethod("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "accounting_code": "200",
  "tax_code": "200",
  "code": "200",
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name"
}
```

</div>
</details>

#### Usage

<details>
<summary>getUsage</summary>

<div>

Get a usage record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `usageId` | <code>string</code> | Yes | Usage Record ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Usage|error`

**Sample code:**

```ballerina
recurly:Usage result = check recurlyClient->getUsage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "amount": 100.00,
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "unit_amount_decimal": "string"
    }
  ],
  "usage_percentage": 100.00,
  "merchant_tag": "string",
  "unit_amount_decimal": "string",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>updateUsage</summary>

<div>

Update a usage record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `usageId` | <code>string</code> | Yes | Usage Record ID. |
| `payload` | <code>UsageCreate</code> | Yes | Request payload for: Update a usage record. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Usage|error`

**Sample code:**

```ballerina
recurly:Usage result = check recurlyClient->updateUsage("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    amount: 100.00,
    usageTimestamp: "string",
    merchantTag: "string",
    recordingTimestamp: "string"
});
```

**Sample response:**

```json
{
  "amount": 100.00,
  "tiers": [
    {
      "ending_quantity": 1,
      "usage_percentage": "string",
      "unit_amount_decimal": "string"
    }
  ],
  "usage_percentage": 100.00,
  "merchant_tag": "string",
  "unit_amount_decimal": "string",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>removeUsage</summary>

<div>

Delete a usage record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `usageId` | <code>string</code> | Yes | Usage Record ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check recurlyClient->removeUsage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Unique coupon codes

<details>
<summary>getUniqueCouponCode</summary>

<div>

Fetch a unique coupon code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uniqueCouponCodeId` | <code>string</code> | Yes | Unique Coupon Code ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-abc-8dh2-def`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UniqueCouponCode|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCode result = check recurlyClient->getUniqueCouponCode("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "code": "200",
  "bulk_coupon_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "redeem_by_date": "2026-01-15T00:00:00",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>deactivateUniqueCouponCode</summary>

<div>

Deactivate a unique coupon code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uniqueCouponCodeId` | <code>string</code> | Yes | Unique Coupon Code ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-abc-8dh2-def`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UniqueCouponCode|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCode result = check recurlyClient->deactivateUniqueCouponCode("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "code": "200",
  "bulk_coupon_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "redeem_by_date": "2026-01-15T00:00:00",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>reactivateUniqueCouponCode</summary>

<div>

Restore a unique coupon code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uniqueCouponCodeId` | <code>string</code> | Yes | Unique Coupon Code ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-abc-8dh2-def`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UniqueCouponCode|error`

**Sample code:**

```ballerina
recurly:UniqueCouponCode result = check recurlyClient->reactivateUniqueCouponCode("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "code": "200",
  "bulk_coupon_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "updated_at": "2026-01-15T00:00:00",
  "redeem_by_date": "2026-01-15T00:00:00",
  "created_at": "string"
}
```

</div>
</details>

#### Purchases

<details>
<summary>createPurchase</summary>

<div>

Create a new purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseCreate</code> | Yes | Request payload for: Create a new purchase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createPurchase({
    currency: "string",
    account: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    subscriptions: [{
        planCode: "200",
        totalBillingCycles: 1,
        startsAt: "string"
    }],
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>previewPurchase</summary>

<div>

Preview a new purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseCreate</code> | Yes | Request payload for: Preview a new purchase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->previewPurchase({
    currency: "string",
    account: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    subscriptions: [{
        planCode: "200",
        totalBillingCycles: 1,
        startsAt: "string"
    }],
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createPendingPurchase</summary>

<div>

Create a pending purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseCreate</code> | Yes | Request payload for: Create a pending purchase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createPendingPurchase({
    currency: "string",
    account: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    subscriptions: [{
        planCode: "200",
        totalBillingCycles: 1,
        startsAt: "string"
    }],
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createAuthorizePurchase</summary>

<div>

Authorize a purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseCreate</code> | Yes | Request payload for: Authorize a purchase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createAuthorizePurchase({
    currency: "string",
    account: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    subscriptions: [{
        planCode: "200",
        totalBillingCycles: 1,
        startsAt: "string"
    }],
    businessEntityCode: "200"
});
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createCapturePurchase</summary>

<div>

Capture a purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transactionId` | <code>string</code> | Yes | Transaction ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->createCapturePurchase("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

<details>
<summary>cancelPurchase</summary>

<div>

Cancel Purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transactionId` | <code>string</code> | Yes | Transaction ID or UUID. For ID no prefix is used e.g. `e28zov4fw0v2`. For UUID use prefix `uuid-`, e.g. `uuid-123457890`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `InvoiceCollection|error`

**Sample code:**

```ballerina
recurly:InvoiceCollection result = check recurlyClient->cancelPurchase("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "credit_invoices": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "verification_transactions": [
    {
      "status_message": "string",
      "voided_at": "string",
      "ip_address_v4": "string"
    }
  ],
  "charge_invoice": {
    "vat_number": "INV-0001",
    "origin": "carryforward_credit",
    "discount": 100.00
  },
  "object": "string"
}
```

</div>
</details>

#### Export dates

<details>
<summary>getExportDates</summary>

<div>

List the dates that have an available export to download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExportDates|error`

**Sample code:**

```ballerina
recurly:ExportDates result = check recurlyClient->getExportDates();
```

**Sample response:**

```json
{
  "dates": [
    "2026-01-15T00:00:00"
  ],
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getExportFiles</summary>

<div>

List of the export files that are available to download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `exportDate` | <code>string</code> | Yes | Date for which to get a list of available automated export files. Date must be in YYYY-MM-DD format. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ExportFiles|error`

**Sample code:**

```ballerina
recurly:ExportFiles result = check recurlyClient->getExportFiles("2026-01-15T00:00:00");
```

**Sample response:**

```json
{
  "files": [
    {
      "md5sum": "string",
      "name": "Sample name",
      "href": "string"
    }
  ],
  "object": "string"
}
```

</div>
</details>

#### Dunning campaigns

<details>
<summary>listDunningCampaigns</summary>

<div>

List the dunning campaigns for a site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |

**Returns:** `DunningCampaignList|error`

**Sample code:**

```ballerina
recurly:DunningCampaignList result = check recurlyClient->listDunningCampaigns();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "code": "200",
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>getDunningCampaign</summary>

<div>

Fetch a dunning campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `dunningCampaignId` | <code>string</code> | Yes | Dunning Campaign ID, e.g. `e28zov4fw0v2`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DunningCampaign|error`

**Sample code:**

```ballerina
recurly:DunningCampaign result = check recurlyClient->getDunningCampaign("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "code": "200",
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "description": "Sample description",
  "created_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>bulkUpdateDunningCampaign</summary>

<div>

Assign a dunning campaign to multiple plans.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `dunningCampaignId` | <code>string</code> | Yes | Dunning Campaign ID, e.g. `e28zov4fw0v2`. |
| `payload` | <code>DunningCampaignsBulkUpdate</code> | Yes | Request payload for: Assign a dunning campaign to multiple plans. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DunningCampaignsBulkUpdateResponse|error`

**Sample code:**

```ballerina
recurly:DunningCampaignsBulkUpdateResponse result = check recurlyClient->bulkUpdateDunningCampaign("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    plan_codes: ["200"],
    plan_ids: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "plans": [
    {
      "name": "Sample name",
      "code": "200",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "object": "string"
}
```

</div>
</details>

#### Entitlements

<details>
<summary>listEntitlements</summary>

<div>

List entitlements granted to an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account ID or code. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-bob`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `state` | <code>FilterLimitedSubscriptionStateEnum</code> | No | Filter the entitlements based on the state of the applicable subscription. - When `state=active`, `state=canceled`, `state=expired`, or `state=future`, subscriptions with states that match the query and only those subscriptions will be returned. - When no state is provided, subscriptions with active or canceled states will be returned. |

**Returns:** `EntitlementList|error`

**Sample code:**

```ballerina
recurly:EntitlementList result = check recurlyClient->listEntitlements("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "created_at": "string",
      "object": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Business entities

<details>
<summary>getBusinessEntity</summary>

<div>

Fetch a business entity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `businessEntityId` | <code>string</code> | Yes | Business Entity ID. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-entity1`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BusinessEntity|error`

**Sample code:**

```ballerina
recurly:BusinessEntity result = check recurlyClient->getBusinessEntity("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "default_vat_number": "INV-0001",
  "code": "200",
  "default_liability_gl_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "default_revenue_gl_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subscriber_location_countries": [
    "string"
  ],
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>listBusinessEntities</summary>

<div>

List business entities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BusinessEntityList|error`

**Sample code:**

```ballerina
recurly:BusinessEntityList result = check recurlyClient->listBusinessEntities();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "default_vat_number": "INV-0001",
      "code": "200",
      "default_liability_gl_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>listBusinessEntityInvoices</summary>

<div>

List a business entity's invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `businessEntityId` | <code>string</code> | Yes | Business Entity ID. For ID no prefix is used e.g. `e28zov4fw0v2`. For code use prefix `code-`, e.g. `code-entity1`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Limit number of records 1-200. Defaults to `20`. |
| `endTime` | <code>string</code> | No | Inclusively filter by end_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `ids` | <code>string[]</code> | No | Filter results by their IDs. Up to 200 IDs can be passed at once using commas as separators, e.g. `ids=h1at4d57xlmy,gyqgg0d3v9n1,jrsm5b4yefg6`. **Important notes:** * The `ids` parameter cannot be used with any other ordering or filtering parameters (`limit`, `order`, `sort`, `begin_time`, `end_time`, etc) * Invalid or unknown IDs will be ignored, so you should check that the results correspond to your request. * Records are returned in an arbitrary order. Since results are all returned at once you can sort the records yourself. |
| `beginTime` | <code>string</code> | No | Inclusively filter by begin_time when `sort=created_at` or `sort=updated_at`. **Note:** this value is an ISO8601 timestamp. A partial timestamp that does not include a time zone will default to UTC. |
| `state` | <code>InvoiceStateQueryParamEnum</code> | No | Invoice state. |
| `sort` | <code>TimestampSortEnum</code> | No | Sort field. You *really* only want to sort by `updated_at` in ascending order. In descending order updated records will move behind the cursor and could prevent some records from being returned. |
| `'type` | <code>FilterInvoiceTypeEnum</code> | No | Filter by type when: - `type=charge`, only charge invoices will be returned. - `type=credit`, only credit invoices will be returned. - `type=non-legacy`, only charge and credit invoices will be returned. - `type=legacy`, only legacy invoices will be returned. |
| `'order` | <code>AlphanumericSortEnum</code> | No | Sort order. |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
recurly:InvoiceList result = check recurlyClient->listBusinessEntityInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "vat_number": "INV-0001",
      "origin": "carryforward_credit",
      "discount": 100.00
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

#### Gift cards

<details>
<summary>listGiftCards</summary>

<div>

List gift cards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GiftCardList|error`

**Sample code:**

```ballerina
recurly:GiftCardList result = check recurlyClient->listGiftCards();
```

**Sample response:**

```json
{
  "next": "string",
  "data": [
    {
      "redeemed_at": "string",
      "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "canceled_at": "string"
    }
  ],
  "has_more": false,
  "object": "string"
}
```

</div>
</details>

<details>
<summary>createGiftCard</summary>

<div>

Create gift card.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GiftCardCreate</code> | Yes | Request payload for: Create gift card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GiftCard|error`

**Sample code:**

```ballerina
recurly:GiftCard result = check recurlyClient->createGiftCard({
    delivery: {
        method: "email",
        deliverAt: "string",
        personalMessage: "string"
    },
    gifterAccount: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    currency: "string",
    unitAmount: 100.00,
    productCode: "200"
});
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "delivery": {
    "deliver_at": "string",
    "personal_message": "string",
    "email_address": "user@example.com"
  },
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "created_at": "string",
  "recipient_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getGiftCard</summary>

<div>

Fetch a gift card.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `giftCardId` | <code>string</code> | Yes | Gift Card ID, e.g. `e28zov4fw0v2`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GiftCard|error`

**Sample code:**

```ballerina
recurly:GiftCard result = check recurlyClient->getGiftCard("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "delivery": {
    "deliver_at": "string",
    "personal_message": "string",
    "email_address": "user@example.com"
  },
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "created_at": "string",
  "recipient_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>previewGiftCard</summary>

<div>

Preview gift card.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GiftCardCreate</code> | Yes | Request payload for: Preview gift card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GiftCard|error`

**Sample code:**

```ballerina
recurly:GiftCard result = check recurlyClient->previewGiftCard({
    delivery: {
        method: "email",
        deliverAt: "string",
        personalMessage: "string"
    },
    gifterAccount: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        billTo: "parent"
    },
    currency: "string",
    unitAmount: 100.00,
    productCode: "200"
});
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "delivery": {
    "deliver_at": "string",
    "personal_message": "string",
    "email_address": "user@example.com"
  },
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "created_at": "string",
  "recipient_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>redeemGiftCard</summary>

<div>

Redeem gift card.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `redemptionCode` | <code>string</code> | Yes | Gift Card redemption code, e.g., `N1A2T8IRXSCMO40V`. |
| `payload` | <code>GiftCardRedeem</code> | Yes | Request payload for: Redeem gift card. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GiftCard|error`

**Sample code:**

```ballerina
recurly:GiftCard result = check recurlyClient->redeemGiftCard("200", {
    recipientAccount: {
        code: "200",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "redeemed_at": "string",
  "delivery": {
    "deliver_at": "string",
    "personal_message": "string",
    "email_address": "user@example.com"
  },
  "performance_obligation_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "canceled_at": "string",
  "created_at": "string",
  "recipient_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>
