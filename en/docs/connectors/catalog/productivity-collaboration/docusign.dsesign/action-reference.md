---
connector: true
connector_name: "docusign.dsesign"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Docusign eSignature connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Send documents for signature, manage templates, recipients and envelopes, and administer accounts, users, groups and branding through the DocuSign eSignature REST API. |

---

## Client

The `Client` connects to the DocuSign eSignature REST API v2.1 (`https://www.docusign.net/restapi`). It exposes 415 operations as remote functions, grouped by area.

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
import ballerinax/docusign.dsesign;

configurable string dsesignClientId = ?;
configurable string dsesignClientSecret = ?;
configurable string dsesignRefreshToken = ?;
configurable string dsesignRefreshUrl = ?;
configurable string dsesignServiceUrl = ?;

final dsesign:Client dsesignClient = check new ({
    auth: {
        clientId: dsesignClientId,
        clientSecret: dsesignClientSecret,
        refreshToken: dsesignRefreshToken,
        refreshUrl: dsesignRefreshUrl
    }
}, dsesignServiceUrl);
```

### Operations

#### Service information

<details>
<summary>getServiceInformation</summary>

<div>

Retrieves the available REST API versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ServiceInformation|error`

**Sample code:**

```ballerina
dsesign:ServiceInformation result = check dsesignClient->getServiceInformation();
```

**Sample response:**

```json
{
  "buildBranch": "string",
  "buildVersion": "string",
  "buildBranchDeployedDateTime": "2026-01-15T00:00:00",
  "buildSHA": "string",
  "serviceVersions": [
    {
      "version": "string",
      "versionUrl": "https://example.com/resource"
    }
  ],
  "linkedSites": [
    "string"
  ]
}
```

</div>
</details>

#### Resource information

<details>
<summary>getResourceInformation</summary>

<div>

Lists resources for REST version specified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ResourceInformation|error`

**Sample code:**

```ballerina
dsesign:ResourceInformation result = check dsesignClient->getResourceInformation();
```

**Sample response:**

```json
{
  "resources": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

#### Accounts

<details>
<summary>createAccount</summary>

<div>

Creates new accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewAccountDefinition</code> | Yes | New account definition used to create new accounts. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NewAccountSummary|error`

**Sample code:**

```ballerina
dsesign:NewAccountSummary result = check dsesignClient->createAccount({
    socialAccountInformation: {
        provider: "string",
        socialId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        userName: "Sample name"
    },
    enablePreAuth: "string",
    addressInformation: {
        country: "string",
        firstName: "Sample name",
        lastName: "Sample name"
    },
    accountName: "Sample name"
});
```

**Sample response:**

```json
{
  "accountIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "baseUrl": "https://example.com/resource",
  "accountName": "Sample name",
  "billingPlanPreview": {
    "totalAmount": "string",
    "taxAmount": "string",
    "currencyCode": "200"
  },
  "apiPassword": "string"
}
```

</div>
</details>

<details>
<summary>getAccount</summary>

<div>

Retrieves the account information for the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeTrialEligibility` | <code>string</code> | No | When **true**, includes whether the account is eligible for a trial in the response. |
| `includeAccountSettings` | <code>string</code> | No | When **true,** includes account settings in the response. The default value is **false.**. |

**Returns:** `AccountInformation|error`

**Sample code:**

```ballerina
dsesign:AccountInformation result = check dsesignClient->getAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "displayApplianceUrl": "https://example.com/resource",
  "suspensionStatus": "string",
  "freeEnvelopeSendsRemainingForAdvancedDocGen": 1,
  "accountName": "Sample name",
  "billingPeriodEndDate": "2026-01-15T00:00:00",
  "suspensionDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteAccount</summary>

<div>

Deletes the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redactUserData` | <code>string</code> | No | When **true**, redacts the personal data of the account's users when the account is closed. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteAccount("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Billing charges

<details>
<summary>listBillingCharges</summary>

<div>

Gets list of recurring and usage charges for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeCharges` | <code>string</code> | No | Specifies which billing charges to return. Valid values are: * envelopes * seats. |

**Returns:** `BillingChargeResponse|error`

**Sample code:**

```ballerina
dsesign:BillingChargeResponse result = check dsesignClient->listBillingCharges("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "billingChargeItems": [
    {
      "unitPrice": "string",
      "includedQuantity": "string",
      "chargeUnitOfMeasure": "string"
    }
  ]
}
```

</div>
</details>

#### Billing invoices

<details>
<summary>listBillingInvoices</summary>

<div>

Get a List of Billing Invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromDate` | <code>string</code> | No | Specifies the date/time of the earliest invoice in the account to retrieve. |
| `toDate` | <code>string</code> | No | Specifies the date/time of the latest invoice in the account to retrieve. |

**Returns:** `BillingInvoicesResponse|error`

**Sample code:**

```ballerina
dsesign:BillingInvoicesResponse result = check dsesignClient->listBillingInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "billingInvoices": [
    {
      "taxableAmount": "string",
      "amount": "string",
      "pdfAvailable": "string"
    }
  ],
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>getBillingInvoice</summary>

<div>

Retrieves a billing invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `invoiceId` | <code>string</code> | Yes | The ID of the invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInvoice|error`

**Sample code:**

```ballerina
dsesign:BillingInvoice result = check dsesignClient->getBillingInvoice("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "taxableAmount": "string",
  "amount": "string",
  "invoiceItems": [
    {
      "unitPrice": "string",
      "quantity": "string",
      "chargeAmount": "string"
    }
  ],
  "pdfAvailable": "string",
  "balance": "string",
  "dueDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

#### Billing invoices past due

<details>
<summary>listPastDueInvoices</summary>

<div>

Get a list of past due invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingInvoicesSummary|error`

**Sample code:**

```ballerina
dsesign:BillingInvoicesSummary result = check dsesignClient->listPastDueInvoices("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "pastDueBalance": "string",
  "paymentAllowed": "string",
  "accountBalance": "string",
  "currencyCode": "200",
  "billingInvoices": [
    {
      "taxableAmount": "string",
      "amount": "string",
      "pdfAvailable": "string"
    }
  ]
}
```

</div>
</details>

#### Billing payments

<details>
<summary>listPayments</summary>

<div>

Gets payment information for one or more payments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromDate` | <code>string</code> | No | Specifies the date/time of the earliest payment in the account to retrieve. |
| `toDate` | <code>string</code> | No | Specifies the date/time of the latest payment in the account to retrieve. |

**Returns:** `BillingPaymentsResponse|error`

**Sample code:**

```ballerina
dsesign:BillingPaymentsResponse result = check dsesignClient->listPayments("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nextUri": "string",
  "previousUri": "string",
  "billingPayments": [
    {
      "amount": "string",
      "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "description": "Sample description"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPayment</summary>

<div>

Posts a payment to a past due invoice.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>BillingPaymentRequest</code> | Yes | Billing payment request used to post a payment to a past due invoice. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingPaymentResponse|error`

**Sample code:**

```ballerina
dsesign:BillingPaymentResponse result = check dsesignClient->createPayment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    paymentAmount: "string"
});
```

**Sample response:**

```json
{
  "billingPayments": [
    {
      "amount": "string",
      "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "invoiceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getPayment</summary>

<div>

Gets billing payment information for a specific payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `paymentId` | <code>string</code> | Yes | The ID of the payment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingPaymentItem|error`

**Sample code:**

```ballerina
dsesign:BillingPaymentItem result = check dsesignClient->getPayment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "amount": "string",
  "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "description": "Sample description",
  "paymentDate": "2026-01-15T00:00:00",
  "paymentNumber": "INV-0001"
}
```

</div>
</details>

#### Billing plan

<details>
<summary>getAccountBillingPlan</summary>

<div>

Get Account Billing Plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeTaxExemptId` | <code>string</code> | No | When **true**, includes the account's tax-exempt ID in the response. |
| `includeSuccessorPlans` | <code>string</code> | No | When **true,** excludes successor information from the response. |
| `includeCreditCardInformation` | <code>string</code> | No | When **true,** payment information including credit card information will show in the return. |
| `includeMetadata` | <code>string</code> | No | When **true,** the `canUpgrade` and `renewalStatus` properties are included the response and an array of `supportedCountries` is added to the `billingAddress` information. |
| `includeDowngradeInformation` | <code>string</code> | No | When **true**, includes information about any pending plan downgrade in the response. |

**Returns:** `AccountBillingPlanResponse|error`

**Sample code:**

```ballerina
dsesign:AccountBillingPlanResponse result = check dsesignClient->getAccountBillingPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "downgradeRequestInformation": {
    "downgradeRequestProductId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "downgradeRequestCreation": "string",
    "downgradeRequestStatus": "string"
  },
  "entityInformation": {
    "externalEntityId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "entityName": "Sample name",
    "isExternallyBilled": "string"
  },
  "creditCardInformation": {
    "expirationYear": "string",
    "tokenizedCard": "string",
    "nameOnCard": "string"
  },
  "downgradePlanInformation": {
    "downgradePlanName": "Sample name",
    "downgradePaymentCycle": "string",
    "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "paymentProcessorInformation": {
    "billingAgreementId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "user@example.com"
  },
  "referralInformation": {
    "enableSupport": "string",
    "referrerName": "Sample name",
    "idType": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateAccountBillingPlan</summary>

<div>

Updates an account billing plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>BillingPlanInformation</code> | Yes | Billing plan information used to update an account billing plan. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `previewBillingPlan` | <code>string</code> | No | When **true,** updates the account using a preview billing plan. |

**Returns:** `BillingPlanUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:BillingPlanUpdateResponse result = check dsesignClient->updateAccountBillingPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    enableSupport: "string",
    downgradeReason: "string",
    enablePreAuth: "string",
    appStoreReceipt: {
        productId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isDowngradeCancellation: "string",
        downgradeProductId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "includedSeats": "string",
  "billingPlanPreview": {
    "totalAmount": "string",
    "taxAmount": "string",
    "currencyCode": "200"
  },
  "paymentCycle": "string",
  "paymentMethod": "string",
  "planName": "Sample name",
  "planId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getCreditCardInfo</summary>

<div>

Get credit card information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreditCardInformation|error`

**Sample code:**

```ballerina
dsesign:CreditCardInformation result = check dsesignClient->getCreditCardInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "expirationYear": "string",
  "tokenizedCard": "string",
  "address": {
    "country": "string",
    "stateOrProvince": "string",
    "address2": "string"
  },
  "nameOnCard": "string",
  "cardType": "string",
  "expirationMonth": "string"
}
```

</div>
</details>

<details>
<summary>getDowngradeRequestBillingInfo</summary>

<div>

Returns downgrade plan information for the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DowngradeRequestBillingInfoResponse|error`

**Sample code:**

```ballerina
dsesign:DowngradeRequestBillingInfoResponse result = check dsesignClient->getDowngradeRequestBillingInfo("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "downgradePlanInformation": {
    "downgradePlanName": "Sample name",
    "downgradePaymentCycle": "string",
    "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "paymentMethod": "string"
}
```

</div>
</details>

<details>
<summary>downgradeBillingPlan</summary>

<div>

Queues downgrade billing plan request for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>DowngradeBillingPlanInformation</code> | Yes | Downgrade billing plan information used to queue downgrade billing plan request for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DowngradePlanUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:DowngradePlanUpdateResponse result = check dsesignClient->downgradeBillingPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    downgradeEventType: "string",
    planInformation: {
        freeTrialDaysOverride: "string",
        planId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        currencyCode: "200"
    },
    saleDiscountPeriods: "string",
    promoCode: "200"
});
```

**Sample response:**

```json
{
  "downgradePlanName": "Sample name",
  "downgradePaymentCycle": "string",
  "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "downgradePlanId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "saleDiscountPeriods": "string",
  "discountApplied": "string"
}
```

</div>
</details>

<details>
<summary>purchaseEnvelopes</summary>

<div>

Reserved: Purchase additional envelopes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>PurchasedEnvelopesInformation</code> | Yes | Purchased envelopes information used to purchase additional envelopes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->purchaseEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    amount: "string",
    quantity: "string",
    productId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    appName: "Sample name"
});
```

</div>
</details>

#### Brands

<details>
<summary>listBrands</summary>

<div>

Gets a list of brands.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLogos` | <code>string</code> | No | When **true,** returns the logos associated with the brand. |
| `excludeDistributorBrand` | <code>string</code> | No | When **true,** excludes distributor brand information from the response set. |

**Returns:** `AccountBrands|error`

**Sample code:**

```ballerina
dsesign:AccountBrands result = check dsesignClient->listBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "brands": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ],
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string"
}
```

</div>
</details>

<details>
<summary>createBrands</summary>

<div>

Creates one or more brand profiles for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>Brand</code> | Yes | Brand used to create one or more brand profiles for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountBrands|error`

**Sample code:**

```ballerina
dsesign:AccountBrands result = check dsesignClient->createBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    brandLanguages: ["string"],
    brandName: "Sample name",
    logoIds: {
        secondaryLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        emailLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        primaryLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    isSendingDefault: false
});
```

**Sample response:**

```json
{
  "brands": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ],
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string"
}
```

</div>
</details>

<details>
<summary>deleteBrands</summary>

<div>

Deletes one or more brand profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>BrandsRequest</code> | Yes | Brands request used to delete one or more brand profiles. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountBrands|error`

**Sample code:**

```ballerina
dsesign:AccountBrands result = check dsesignClient->deleteBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    brands: [{
        brandId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "brands": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ],
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string"
}
```

</div>
</details>

<details>
<summary>getBrand</summary>

<div>

Gets information about a brand.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLogos` | <code>string</code> | No | When **true,** the URIs for the logos associated with the brand are included in the response. |
| `includeExternalReferences` | <code>string</code> | No | When **true,** the landing pages and links associated with the brand are included in the response. |

**Returns:** `Brand|error`

**Sample code:**

```ballerina
dsesign:Brand result = check dsesignClient->getBrand("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "brandLanguages": [
    "string"
  ],
  "brandName": "Sample name",
  "logoIds": {
    "secondaryLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "emailLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "primaryLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isSendingDefault": false,
  "organizationBrandLogo": "string",
  "landingPages": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateBrand</summary>

<div>

Updates an existing brand.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `payload` | <code>Brand</code> | Yes | Brand used to update an existing brand. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `replaceBrand` | <code>string</code> | No | When **true,** replaces the brand instead of updating it. The only unchanged value is the brand ID. The request body must be XML. The default value is **false.**. |

**Returns:** `Brand|error`

**Sample code:**

```ballerina
dsesign:Brand result = check dsesignClient->updateBrand("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    brandLanguages: ["string"],
    brandName: "Sample name",
    logoIds: {
        secondaryLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        emailLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        primaryLogoId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    },
    isSendingDefault: false
});
```

**Sample response:**

```json
{
  "brandLanguages": [
    "string"
  ],
  "brandName": "Sample name",
  "logoIds": {
    "secondaryLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "emailLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "primaryLogoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "isSendingDefault": false,
  "organizationBrandLogo": "string",
  "landingPages": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteBrand</summary>

<div>

Deletes a brand.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteBrand("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>exportBrand</summary>

<div>

Exports a brand.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->exportBrand("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getBrandLogo</summary>

<div>

Gets a brand logo.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `logoType` | <code>string</code> | Yes | The type of logo. Valid values are:. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check dsesignClient->getBrandLogo("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateBrandLogo</summary>

<div>

Updates a brand logo.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `logoType` | <code>string</code> | Yes | The type of logo. Valid values are:. |
| `payload` | <code>record &#123;byte[] fileContent; string fileName;&#125;</code> | Yes | Brand logo binary Stream. Supported formats: JPG, GIF, PNG. Maximum file size: 300 KB. Recommended dimensions: 296 x 76 pixels (larger images will be resized). Changes may take up to one hour to display in all places. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateBrandLogo("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {fileContent: [], fileName: "logo.png"});
```

</div>
</details>

<details>
<summary>deleteBrandLogo</summary>

<div>

Deletes a brand logo.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `logoType` | <code>string</code> | Yes | The type of logo. Valid values are:. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteBrandLogo("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</div>
</details>

<details>
<summary>listBrandResources</summary>

<div>

Returns metadata about the branding resources for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BrandResourcesList|error`

**Sample code:**

```ballerina
dsesign:BrandResourcesList result = check dsesignClient->listBrandResources("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "resourcesContentTypes": [
    {
      "dataNotSavedNotInMaster": [
        "string"
      ],
      "createdDate": "2026-01-15T00:00:00",
      "resourcesContentUri": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getBrandResource</summary>

<div>

Returns a branding resource file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `resourceContentType` | <code>string</code> | Yes | The type of brand resource file to return. Valid values are:. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `langcode` | <code>string</code> | No | The ISO 3166-1 alpha-2 codes for the languages that the brand supports. |
| `returnMaster` | <code>string</code> | No | Specifies which resource file data to return. When **true,** only the master resource file is returned. When **false,** only the elements that you modified are returned. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->getBrandResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</div>
</details>

<details>
<summary>updateBrandResource</summary>

<div>

Updates a branding resource file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `brandId` | <code>string</code> | Yes | The ID of the brand. |
| `resourceContentType` | <code>string</code> | Yes | The type of brand resource file that you are updating. Valid values are:. |
| `payload` | <code>UpdateBrandResourceRequest</code> | Yes | Resourcesresource content type body used to update a branding resource file. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BrandResources|error`

**Sample code:**

```ballerina
dsesign:BrandResources result = check dsesignClient->updateBrandResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    fileXml: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "dataNotSavedNotInMaster": [
    "string"
  ],
  "createdDate": "2026-01-15T00:00:00",
  "resourcesContentUri": "string",
  "modifiedDate": "2026-01-15T00:00:00",
  "modifiedByUserInfo": {
    "userStatus": "string",
    "accountName": "Sample name",
    "ipAddress": "string"
  },
  "resourcesContentType": "string"
}
```

</div>
</details>

#### Bulk send batch

<details>
<summary>listBulkSendBatches</summary>

<div>

Returns a list of bulk send batch summaries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `fromDate` | <code>string</code> | No | The start date for a date range in UTC DateTime format. |
| `toDate` | <code>string</code> | No | The end of a search date range in UTC DateTime format. When you use this parameter, only templates created up to this date and time are returned. **Note:** If this property is null, the value defaults to the current date. |
| `userId` | <code>string</code> | No | The ID of the user whose bulk send batches are returned. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100`&#60;br&#62; Default: `100`. |
| `batchIds` | <code>string</code> | No | A comma-separated list of batch IDs to query. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |
| `status` | <code>string</code> | No | The kind of results to collect. Must be one of: - all - failed - sent - queued. |

**Returns:** `BulkSendBatchSummaries|error`

**Sample code:**

```ballerina
dsesign:BulkSendBatchSummaries result = check dsesignClient->listBulkSendBatches("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "batchSizeLimit": "string",
  "totalQueued": "string",
  "queueLimit": "string",
  "endPosition": "string",
  "totalSetSize": "string",
  "bulkBatchSummaries": [
    {
      "batchName": "Sample name",
      "actionStatus": "string",
      "batchUri": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getBulkSendBatchStatus</summary>

<div>

Gets the status of a specific bulk send batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendBatchId` | <code>string</code> | Yes | The batch ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendBatchStatus|error`

**Sample code:**

```ballerina
dsesign:BulkSendBatchStatus result = check dsesignClient->getBulkSendBatchStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "batchName": "Sample name",
  "mailingListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "envelopesUri": "string",
  "mailingListName": "Sample name",
  "bulkErrors": [
    {
      "created": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "errorMessage": "string"
    }
  ],
  "senderUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateBulkSendBatch</summary>

<div>

Updates the name of a bulk send batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendBatchId` | <code>string</code> | Yes | The batch ID. |
| `payload` | <code>BulkSendBatchRequest</code> | Yes | Bulk send batch request used to update the name of a bulk send batch. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendBatchStatus|error`

**Sample code:**

```ballerina
dsesign:BulkSendBatchStatus result = check dsesignClient->updateBulkSendBatch("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    batchName: "Sample name"
});
```

**Sample response:**

```json
{
  "batchName": "Sample name",
  "mailingListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "envelopesUri": "string",
  "mailingListName": "Sample name",
  "bulkErrors": [
    {
      "created": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "errorMessage": "string"
    }
  ],
  "senderUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>applyBulkSendBatchAction</summary>

<div>

Applies a bulk action to all envelopes from a specified bulk send.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkAction` | <code>string</code> | Yes | The action to apply. Valid values:. |
| `bulkSendBatchId` | <code>string</code> | Yes | The batch ID. |
| `payload` | <code>BulkSendBatchActionRequest</code> | Yes | Bulk send batch action request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendBatchStatus|error`

**Sample code:**

```ballerina
dsesign:BulkSendBatchStatus result = check dsesignClient->applyBulkSendBatchAction("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notification: {
        useAccountDefaults: "string"
    },
    voidReason: "string",
    action: "string"
});
```

**Sample response:**

```json
{
  "batchName": "Sample name",
  "mailingListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "envelopesUri": "string",
  "mailingListName": "Sample name",
  "bulkErrors": [
    {
      "created": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "errorMessage": "string"
    }
  ],
  "senderUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listBulkSendBatchEnvelopes</summary>

<div>

Gets envelopes from a specific bulk send batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendBatchId` | <code>string</code> | Yes | The batch ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `include` | <code>string</code> | No | When `recipients`, only envelopes with recipient nodes will be included in the response. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `1000`. |
| `orderBy` | <code>string</code> | No | The envelope attribute used to sort the results. Valid values are: - `created` (default) - `completed` - `last_modified` - `sent` - `status` - `subject` - `status_changed`. |
| `'order` | <code>string</code> | No | The order in which to sort the results. Valid values are: - Descending order: `desc` (default) - Ascending order: `asc`. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |
| `status` | <code>string</code> | No | Comma-separated list of envelope statuses. Note that `any` should not be included with other statuses. In other words, `any` is a valid parameter value, but `any,sent` is not. Use the value `deliveryfailure` to get all envelopes with `AuthFailed` and `AutoResponded` status. This value is specific to bulk sending. |

**Returns:** `EnvelopesInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopesInformation result = check dsesignClient->listBulkSendBatchEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lastQueriedDateTime": "2026-01-15T00:00:00",
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "envelopeTransactionStatuses": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "string"
    }
  ],
  "endPosition": "string",
  "envelopeSearchSource": "string",
  "totalSetSize": "string"
}
```

</div>
</details>

#### Bulk send lists

<details>
<summary>listBulkSendLists</summary>

<div>

Gets bulk send lists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendingListSummaries|error`

**Sample code:**

```ballerina
dsesign:BulkSendingListSummaries result = check dsesignClient->listBulkSendLists("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "bulkListSummaries": [
    {
      "createdDate": "2026-01-15T00:00:00",
      "createdByUser": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBulkSendList</summary>

<div>

Creates a bulk send list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The ID of the account. |
| `payload` | <code>BulkSendingList</code> | Yes | Bulk sending list used to create a bulk send list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendingList|error`

**Sample code:**

```ballerina
dsesign:BulkSendingList result = check dsesignClient->createBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    listId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    bulkCopies: [{
        emailBlurb: "user@example.com",
        emailSubject: "user@example.com"
    }],
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "listId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bulkCopies": [
    {
      "emailBlurb": "user@example.com",
      "emailSubject": "user@example.com"
    }
  ],
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getBulkSendList</summary>

<div>

Gets a specific bulk send list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendListId` | <code>string</code> | Yes | The GUID of the bulk send list. This property is created after you post a new bulk send list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendingList|error`

**Sample code:**

```ballerina
dsesign:BulkSendingList result = check dsesignClient->getBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "listId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bulkCopies": [
    {
      "emailBlurb": "user@example.com",
      "emailSubject": "user@example.com"
    }
  ],
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>updateBulkSendList</summary>

<div>

Updates a bulk send list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendListId` | <code>string</code> | Yes | The GUID of the bulk send list. This property is created after you post a new bulk send list. |
| `payload` | <code>BulkSendingList</code> | Yes | Bulk sending list used to update a bulk send list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendingList|error`

**Sample code:**

```ballerina
dsesign:BulkSendingList result = check dsesignClient->updateBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    listId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    bulkCopies: [{
        emailBlurb: "user@example.com",
        emailSubject: "user@example.com"
    }],
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "listId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bulkCopies": [
    {
      "emailBlurb": "user@example.com",
      "emailSubject": "user@example.com"
    }
  ],
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>deleteBulkSendList</summary>

<div>

Deletes a bulk send list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendListId` | <code>string</code> | Yes | The GUID of the bulk send list. This property is created after you post a new bulk send list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendingListSummaries|error`

**Sample code:**

```ballerina
dsesign:BulkSendingListSummaries result = check dsesignClient->deleteBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "bulkListSummaries": [
    {
      "createdDate": "2026-01-15T00:00:00",
      "createdByUser": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>sendBulkSendList</summary>

<div>

Creates a bulk send request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendListId` | <code>string</code> | Yes | The GUID of the bulk send list. This property is created after you post a new bulk send list. |
| `payload` | <code>BulkSendRequest</code> | Yes | Bulk send request used to create a bulk send request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendResponse|error`

**Sample code:**

```ballerina
dsesign:BulkSendResponse result = check dsesignClient->sendBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    batchName: "Sample name",
    envelopeOrTemplateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "batchName": "Sample name",
  "totalQueued": "string",
  "queueLimit": "string",
  "envelopeOrTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "batchId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "batchSize": "string"
}
```

</div>
</details>

<details>
<summary>testBulkSendList</summary>

<div>

Creates a bulk send test.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bulkSendListId` | <code>string</code> | Yes | The GUID of the bulk send list. This property is created after you post a new bulk send list. |
| `payload` | <code>BulkSendRequest</code> | Yes | Bulk send request used to create a bulk send test. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkSendTestResponse|error`

**Sample code:**

```ballerina
dsesign:BulkSendTestResponse result = check dsesignClient->testBulkSendList("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    batchName: "Sample name",
    envelopeOrTemplateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "canBeSent": false,
  "validationErrorDetails": [
    "string"
  ],
  "validationErrors": [
    "string"
  ]
}
```

</div>
</details>

#### Captive recipients

<details>
<summary>deleteCaptiveRecipients</summary>

<div>

Deletes the signature for one or more captive recipient records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientPart` | <code>string</code> | Yes | Signature is the only supported value. |
| `payload` | <code>CaptiveRecipientInformation</code> | Yes | Captive recipient information for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CaptiveRecipientInformation|error`

**Sample code:**

```ballerina
dsesign:CaptiveRecipientInformation result = check dsesignClient->deleteCaptiveRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    captiveRecipients: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        userName: "Sample name",
        email: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "captiveRecipients": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "userName": "Sample name",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

#### Chunked uploads

<details>
<summary>createChunkedUpload</summary>

<div>

Initiate a new chunked upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ChunkedUploadRequest</code> | Yes | Chunked upload request used to initiate a new chunked upload. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ChunkedUploadResponse|error`

**Sample code:**

```ballerina
dsesign:ChunkedUploadResponse result = check dsesignClient->createChunkedUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    chunkedUploadId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    data: "string"
});
```

**Sample response:**

```json
{
  "maxTotalSize": "string",
  "chunkedUploadId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "chunkedUploadUri": "string",
  "committed": "string",
  "expirationDateTime": "2026-01-15T00:00:00",
  "chunkedUploadParts": [
    {
      "sequence": "string",
      "size": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getChunkedUpload</summary>

<div>

Retrieves metadata about a chunked upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `chunkedUploadId` | <code>string</code> | Yes | The ID of the chunked upload. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | (Optional) This parameter enables you to include additional attribute data in the response. The valid value for this method is `checksum`, which returns an SHA256 checksum of the content of the chunked upload in the response. You can use compare this checksum against your own checksum of the original content to verify that there are no missing parts before you attempt to commit the chunked upload. |

**Returns:** `ChunkedUploadResponse|error`

**Sample code:**

```ballerina
dsesign:ChunkedUploadResponse result = check dsesignClient->getChunkedUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "maxTotalSize": "string",
  "chunkedUploadId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "chunkedUploadUri": "string",
  "committed": "string",
  "expirationDateTime": "2026-01-15T00:00:00",
  "chunkedUploadParts": [
    {
      "sequence": "string",
      "size": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>commitChunkedUpload</summary>

<div>

Commit a chunked upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | (Required) The external account number (int) or account ID GUID. |
| `chunkedUploadId` | <code>string</code> | Yes | (Required) The ID of the chunked upload to commit. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `action` | <code>string</code> | No | (Required) You must use this query parameter with the value `commit`, which affirms the request to validate and prepare the chunked upload for use with other API calls. |

**Returns:** `ChunkedUploadResponse|error`

**Sample code:**

```ballerina
dsesign:ChunkedUploadResponse result = check dsesignClient->commitChunkedUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "maxTotalSize": "string",
  "chunkedUploadId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "chunkedUploadUri": "string",
  "committed": "string",
  "expirationDateTime": "2026-01-15T00:00:00",
  "chunkedUploadParts": [
    {
      "sequence": "string",
      "size": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteChunkedUpload</summary>

<div>

Deletes a chunked upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `chunkedUploadId` | <code>string</code> | Yes | The ID of the chunked upload. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ChunkedUploadResponse|error`

**Sample code:**

```ballerina
dsesign:ChunkedUploadResponse result = check dsesignClient->deleteChunkedUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "maxTotalSize": "string",
  "chunkedUploadId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "chunkedUploadUri": "string",
  "committed": "string",
  "expirationDateTime": "2026-01-15T00:00:00",
  "chunkedUploadParts": [
    {
      "sequence": "string",
      "size": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateChunkedUploadPart</summary>

<div>

Add a chunk to an existing chunked upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `chunkedUploadId` | <code>string</code> | Yes | The ID of the chunked upload. |
| `chunkedUploadPartSeq` | <code>string</code> | Yes | The sequence or order of the part in the chunked upload. By default, the sequence of the first part that is uploaded as part of the Create request is `0`. |
| `payload` | <code>ChunkedUploadRequest</code> | Yes | Chunked upload request used to add a chunk to an existing chunked upload. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ChunkedUploadResponse|error`

**Sample code:**

```ballerina
dsesign:ChunkedUploadResponse result = check dsesignClient->updateChunkedUploadPart("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    chunkedUploadId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    data: "string"
});
```

**Sample response:**

```json
{
  "maxTotalSize": "string",
  "chunkedUploadId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "chunkedUploadUri": "string",
  "committed": "string",
  "expirationDateTime": "2026-01-15T00:00:00",
  "chunkedUploadParts": [
    {
      "sequence": "string",
      "size": "string"
    }
  ]
}
```

</div>
</details>

#### Connect

<details>
<summary>listConnectConfigurations</summary>

<div>

Get Connect configuration information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectConfigResults|error`

**Sample code:**

```ballerina
dsesign:ConnectConfigResults result = check dsesignClient->listConnectConfigurations("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "totalRecords": "string",
  "configurations": [
    {
      "urlToPublishTo": "string",
      "senderOverride": "string",
      "allUsers": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateConnectConfiguration</summary>

<div>

Updates a specified Connect configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectCustomConfiguration</code> | Yes | Connect custom configuration used to update a specified Connect configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectCustomConfiguration|error`

**Sample code:**

```ballerina
dsesign:ConnectCustomConfiguration result = check dsesignClient->updateConnectConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    urlToPublishTo: "string",
    senderOverride: "string",
    sfObjects: [{
        onCompleteOnly: "string",
        active: "string",
        description: "Sample description"
    }],
    allUsers: "string"
});
```

**Sample response:**

```json
{
  "urlToPublishTo": "string",
  "senderOverride": "string",
  "sfObjects": [
    {
      "onCompleteOnly": "string",
      "active": "string",
      "description": "Sample description"
    }
  ],
  "allUsers": "string",
  "salesforceApiVersion": "string",
  "allUsersExcept": "string"
}
```

</div>
</details>

<details>
<summary>createConnectConfiguration</summary>

<div>

Creates a Connect configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectCustomConfiguration</code> | Yes | Connect custom configuration used to create a Connect configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectCustomConfiguration|error`

**Sample code:**

```ballerina
dsesign:ConnectCustomConfiguration result = check dsesignClient->createConnectConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    urlToPublishTo: "string",
    senderOverride: "string",
    sfObjects: [{
        onCompleteOnly: "string",
        active: "string",
        description: "Sample description"
    }],
    allUsers: "string"
});
```

**Sample response:**

```json
{
  "urlToPublishTo": "string",
  "senderOverride": "string",
  "sfObjects": [
    {
      "onCompleteOnly": "string",
      "active": "string",
      "description": "Sample description"
    }
  ],
  "allUsers": "string",
  "salesforceApiVersion": "string",
  "allUsersExcept": "string"
}
```

</div>
</details>

<details>
<summary>getConnectConfiguration</summary>

<div>

Gets the details about a Connect configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `connectId` | <code>string</code> | Yes | The ID of the custom Connect configuration being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectConfigResults|error`

**Sample code:**

```ballerina
dsesign:ConnectConfigResults result = check dsesignClient->getConnectConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "totalRecords": "string",
  "configurations": [
    {
      "urlToPublishTo": "string",
      "senderOverride": "string",
      "allUsers": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteConnectConfiguration</summary>

<div>

Deletes the specified Connect configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `connectId` | <code>string</code> | Yes | The ID of the custom Connect configuration being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteConnectConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listAllConnectUsers</summary>

<div>

Returns all users from the configured Connect service.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `connectId` | <code>string</code> | Yes | The ID of the custom Connect configuration being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `emailSubstring` | <code>string</code> | No | Filters returned user records by full email address or a substring of email address. |
| `domainUsersOnly` | <code>string</code> | No | When **true**, returns only users that belong to the account's claimed domains. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `userNameSubstring` | <code>string</code> | No | Filters results based on a full or partial user name. **Note:** When you enter a partial user name, you do not use a wildcard character. |
| `status` | <code>string</code> | No | The status of the item. |

**Returns:** `IntegratedConnectUserInfoList|error`

**Sample code:**

```ballerina
dsesign:IntegratedConnectUserInfoList result = check dsesignClient->listAllConnectUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>listConnectUsers</summary>

<div>

Returns users from the configured Connect service.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `connectId` | <code>string</code> | Yes | The ID of the custom Connect configuration being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `emailSubstring` | <code>string</code> | No | Filters returned user records by full email address or a substring of email address. |
| `listIncludedUsers` | <code>string</code> | No | When **true**, lists the users included in the Connect configuration. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |
| `userNameSubstring` | <code>string</code> | No | Filters results based on a full or partial user name. **Note:** When you enter a partial user name, you do not use a wildcard character. |
| `status` | <code>string</code> | No | Filters the results by user status. You can specify a comma-separated list of the following statuses: * ActivationRequired * ActivationSent * Active * Closed * Disabled. |

**Returns:** `IntegratedUserInfoList|error`

**Sample code:**

```ballerina
dsesign:IntegratedUserInfoList result = check dsesignClient->listConnectUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "allUsersSelected": "string",
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>retryConnectEnvelope</summary>

<div>

Republishes Connect information for the specified envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectFailureResults|error`

**Sample code:**

```ballerina
dsesign:ConnectFailureResults result = check dsesignClient->retryConnectEnvelope("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "retryQueue": [
    {
      "configUrl": "https://example.com/resource",
      "configId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>publishHistoricalEnvelopes</summary>

<div>

Submits a batch of historical envelopes for republish to a webhook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectHistoricalEnvelopeRepublish</code> | Yes | Connect historical envelope republish for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopePublishTransaction|error`

**Sample code:**

```ballerina
dsesign:EnvelopePublishTransaction result = check dsesignClient->publishHistoricalEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    envelopes: ["string"],
    config: {
        urlToPublishTo: "string",
        senderOverride: "string",
        allUsers: "string"
    }
});
```

**Sample response:**

```json
{
  "submittedForPublishingEnvelopeCount": "string",
  "submissionDate": "2026-01-15T00:00:00",
  "resultsUri": "string",
  "envelopePublishTransactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "fileLevelErrors": [
    "string"
  ],
  "noActionRequiredEnvelopeCount": "string"
}
```

</div>
</details>

<details>
<summary>retryConnectEnvelopes</summary>

<div>

Republishes Connect information for multiple envelopes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectFailureFilter</code> | Yes | Connect failure filter used to republish connect information for multiple envelopes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectFailureResults|error`

**Sample code:**

```ballerina
dsesign:ConnectFailureResults result = check dsesignClient->retryConnectEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    synchronous: "string",
    envelopeIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "retryQueue": [
    {
      "configUrl": "https://example.com/resource",
      "configId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listConnectFailures</summary>

<div>

Gets the Connect failure log information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromDate` | <code>string</code> | No | The start date for a date range in UTC DateTime format. **Note:** If this property is null, no date filtering is applied. |
| `toDate` | <code>string</code> | No | The end of a search date range in UTC DateTime format. When you use this parameter, only templates created up to this date and time are returned. **Note:** If this property is null, the value defaults to the current date. |

**Returns:** `ConnectLogs|error`

**Sample code:**

```ballerina
dsesign:ConnectLogs result = check dsesignClient->listConnectFailures("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "totalRecords": "string",
  "failures": [
    {
      "configUrl": "https://example.com/resource",
      "created": "string",
      "retryCount": "string"
    }
  ],
  "type": "string",
  "logs": [
    {
      "configUrl": "https://example.com/resource",
      "created": "string",
      "retryCount": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteConnectFailure</summary>

<div>

Deletes a Connect failure log entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `failureId` | <code>string</code> | Yes | The ID of the Connect post failure. Use `all` to delete all failures for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectDeleteFailureResult|error`

**Sample code:**

```ballerina
dsesign:ConnectDeleteFailureResult result = check dsesignClient->deleteConnectFailure("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>listConnectLogs</summary>

<div>

Gets the Connect log.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromDate` | <code>string</code> | No | The start date for a date range in UTC DateTime format. **Note:** If this property is null, no date filtering is applied. |
| `toDate` | <code>string</code> | No | The end of a search date range in UTC DateTime format. When you use this parameter, only templates created up to this date and time are returned. **Note:** If this property is null, the value defaults to the current date. |

**Returns:** `ConnectLogs|error`

**Sample code:**

```ballerina
dsesign:ConnectLogs result = check dsesignClient->listConnectLogs("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "totalRecords": "string",
  "failures": [
    {
      "configUrl": "https://example.com/resource",
      "created": "string",
      "retryCount": "string"
    }
  ],
  "type": "string",
  "logs": [
    {
      "configUrl": "https://example.com/resource",
      "created": "string",
      "retryCount": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteConnectLogs</summary>

<div>

Deletes a list of Connect log entries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteConnectLogs("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getConnectLog</summary>

<div>

Gets a Connect log entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `logId` | <code>string</code> | Yes | The ID of the Connect log entry. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `additionalInfo` | <code>string</code> | No | When **true,** the response includes the `connectDebugLog` information. |

**Returns:** `ConnectLog|error`

**Sample code:**

```ballerina
dsesign:ConnectLog result = check dsesignClient->getConnectLog("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "configUrl": "https://example.com/resource",
  "created": "string",
  "retryCount": "string",
  "subject": "string",
  "failureUri": "string",
  "retryUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteConnectLog</summary>

<div>

Deletes a specified Connect log entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `logId` | <code>string</code> | Yes | The ID of the Connect log entry. Use `all` to delete all entries for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteConnectLog("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getConnectOAuthConfig</summary>

<div>

Retrieves the Connect OAuth information for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectOAuthConfig|error`

**Sample code:**

```ballerina
dsesign:ConnectOAuthConfig result = check dsesignClient->getConnectOAuthConfig("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "authorizationServerUrl": "https://example.com/resource",
  "scope": "string",
  "clientSecret": "string"
}
```

</div>
</details>

<details>
<summary>updateConnectOAuthConfig</summary>

<div>

Updates the existing Connect OAuth configuration for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectOAuthConfig</code> | Yes | Connect OAuth config used to update the existing Connect OAuth configuration for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectOAuthConfig|error`

**Sample code:**

```ballerina
dsesign:ConnectOAuthConfig result = check dsesignClient->updateConnectOAuthConfig("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    clientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    authorizationServerUrl: "https://example.com/resource",
    scope: "string",
    clientSecret: "string"
});
```

**Sample response:**

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "authorizationServerUrl": "https://example.com/resource",
  "scope": "string",
  "clientSecret": "string"
}
```

</div>
</details>

<details>
<summary>createConnectOAuthConfig</summary>

<div>

Set up Connect OAuth for the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConnectOAuthConfig</code> | Yes | Connect OAuth config used to set up Connect OAuth for the specified account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectOAuthConfig|error`

**Sample code:**

```ballerina
dsesign:ConnectOAuthConfig result = check dsesignClient->createConnectOAuthConfig("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    clientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    authorizationServerUrl: "https://example.com/resource",
    scope: "string",
    clientSecret: "string"
});
```

**Sample response:**

```json
{
  "clientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "authorizationServerUrl": "https://example.com/resource",
  "scope": "string",
  "clientSecret": "string"
}
```

</div>
</details>

<details>
<summary>deleteConnectOAuthConfig</summary>

<div>

Delete the Connect OAuth configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteConnectOAuthConfig("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listConnectSecrets</summary>

<div>

Retrieves the Connect HMAC secrets for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->listConnectSecrets("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>createConnectSecret</summary>

<div>

Generates a new connect HMAC Secret.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->createConnectSecret("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>deleteConnectSecret</summary>

<div>

Deletes the connect HMAC Secret for specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `keyId` | <code>string</code> | Yes | The ID of the Connect HMAC secret key to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteConnectSecret("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Consumer disclosure

<details>
<summary>getConsumerDisclosure</summary>

<div>

Gets the default Electronic Record and Signature Disclosure for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `langCode` | <code>string</code> | No | The code for the signer language version of the disclosure that you want to retrieve. The following languages are supported: - Arabic (`ar`) - Bulgarian (`bg`) - Czech (`cs`) - Chinese Simplified (`zh_CN`) - Chinese Traditional (`zh_TW`) - Croatian (`hr`) - Danish (`da`) - Dutch (`nl`) - English US (`en`) - English UK (`en_GB`) - Estonian (`et`) - Farsi (`fa`) - Finnish (`fi`) - French (`fr`) - French Canadian (`fr_CA`) - German (`de`) - Greek (`el`) - Hebrew (`he`) - Hindi (`hi`) - Hungarian (`hu`) - Bahasa Indonesian (`id`) - Italian (`it`) - Japanese (`ja`) - Korean (`ko`) - Latvian (`lv`) - Lithuanian (`lt`) - Bahasa Melayu (`ms`) - Norwegian (`no`) - Polish (`pl`) - Portuguese (`pt`) - Portuguese Brazil (`pt_BR`) - Romanian (`ro`) - Russian (`ru`) - Serbian (`sr`) - Slovak (`sk`) - Slovenian (`sl`) - Spanish (`es`) - Spanish Latin America (`es_MX`) - Swedish (`sv`) - Thai (`th`) - Turkish (`tr`) - Ukrainian (`uk`) - Vietnamese (`vi`) Additionally, you can automatically detect the browser language being used by the viewer and display the disclosure in that language by setting the value to `browser`. |

**Returns:** `AccountConsumerDisclosures|error`

**Sample code:**

```ballerina
dsesign:AccountConsumerDisclosures result = check dsesignClient->getConsumerDisclosure("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "mustAgreeToEsign": "string",
  "withdrawPostalCode": "200",
  "withdrawAddressLine2": "string",
  "changeEmailOther": "user@example.com",
  "withdrawAddressLine1": "string",
  "useBrand": "string"
}
```

</div>
</details>

<details>
<summary>getConsumerDisclosureByLanguage</summary>

<div>

Gets the Electronic Record and Signature Disclosure for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `langCode` | <code>string</code> | Yes | The code for the signer language version of the disclosure that you want to retrieve. The following languages are supported:. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountConsumerDisclosures|error`

**Sample code:**

```ballerina
dsesign:AccountConsumerDisclosures result = check dsesignClient->getConsumerDisclosureByLanguage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "200");
```

**Sample response:**

```json
{
  "mustAgreeToEsign": "string",
  "withdrawPostalCode": "200",
  "withdrawAddressLine2": "string",
  "changeEmailOther": "user@example.com",
  "withdrawAddressLine1": "string",
  "useBrand": "string"
}
```

</div>
</details>

<details>
<summary>updateConsumerDisclosure</summary>

<div>

Updates the Electronic Record and Signature Disclosure for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `langCode` | <code>string</code> | Yes | The code for the signer language version of the disclosure that you want to update. The following languages are supported:. |
| `payload` | <code>ConsumerDisclosure</code> | Yes | Consumer disclosure used to update the Electronic Record and Signature Disclosure for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeMetadata` | <code>string</code> | No | (Optional) When true, the response includes metadata indicating which properties are editable. |

**Returns:** `ConsumerDisclosure|error`

**Sample code:**

```ballerina
dsesign:ConsumerDisclosure result = check dsesignClient->updateConsumerDisclosure("3fa85f64-5717-4562-b3fc-2c963f66afa6", "200", {
    withdrawPostalCode: "200",
    withdrawAddressLine2: "string",
    changeEmailOther: "user@example.com",
    withdrawAddressLine1: "string"
});
```

**Sample response:**

```json
{
  "mustAgreeToEsign": "string",
  "withdrawPostalCode": "200",
  "withdrawAddressLine2": "string",
  "changeEmailOther": "user@example.com",
  "withdrawAddressLine1": "string",
  "useBrand": "string"
}
```

</div>
</details>

#### Contacts

<details>
<summary>updateContacts</summary>

<div>

Updates one or more contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ContactModRequest</code> | Yes | Contact mod request used to update one or more contacts. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:ContactUpdateResponse result = check dsesignClient->updateContacts("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    contactList: [{
        shared: "string",
        signingGroup: "string",
        signingGroupName: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "contacts": [
    {
      "shared": "string",
      "signingGroup": "string",
      "signingGroupName": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContacts</summary>

<div>

Add contacts to a contacts list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ContactModRequest</code> | Yes | Contact mod request used to add contacts to a contacts list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:ContactUpdateResponse result = check dsesignClient->createContacts("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    contactList: [{
        shared: "string",
        signingGroup: "string",
        signingGroupName: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "contacts": [
    {
      "shared": "string",
      "signingGroup": "string",
      "signingGroupName": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteContacts</summary>

<div>

Deletes multiple contacts from an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ContactModRequest</code> | Yes | Contact mod request used to delete multiple contacts from an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:ContactUpdateResponse result = check dsesignClient->deleteContacts("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    contactList: [{
        shared: "string",
        signingGroup: "string",
        signingGroupName: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "contacts": [
    {
      "shared": "string",
      "signingGroup": "string",
      "signingGroupName": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getContact</summary>

<div>

Gets one or more contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `contactId` | <code>string</code> | Yes | The ID of a contact person in the account's address book. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cloudProvider` | <code>string</code> | No | (Optional) The cloud provider from which to retrieve the contacts. Valid values are: - `rooms` - `docusignCore` (default). |

**Returns:** `ContactGetResponse|error`

**Sample code:**

```ballerina
dsesign:ContactGetResponse result = check dsesignClient->getContact("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "contacts": [
    {
      "shared": "string",
      "signingGroup": "string",
      "signingGroupName": "Sample name"
    }
  ],
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteContact</summary>

<div>

Deletes a contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `contactId` | <code>string</code> | Yes | The ID of a contact person in the account's address book. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactUpdateResponse|error`

**Sample code:**

```ballerina
dsesign:ContactUpdateResponse result = check dsesignClient->deleteContact("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "contacts": [
    {
      "shared": "string",
      "signingGroup": "string",
      "signingGroupName": "Sample name"
    }
  ]
}
```

</div>
</details>

#### Custom fields

<details>
<summary>listAccountCustomFields</summary>

<div>

Gets a list of custom fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountCustomFields|error`

**Sample code:**

```ballerina
dsesign:AccountCustomFields result = check dsesignClient->listAccountCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createAccountCustomField</summary>

<div>

Creates an account custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>CustomField</code> | Yes | Custom field used to create an account custom field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `applyToTemplates` | <code>string</code> | No | (Optional) When **true,** the new custom field is applied to all of the templates on the account. |

**Returns:** `AccountCustomFields|error`

**Sample code:**

```ballerina
dsesign:AccountCustomFields result = check dsesignClient->createAccountCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    listItems: ["string"],
    name: "Sample name",
    show: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateAccountCustomField</summary>

<div>

Updates an account custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `customFieldId` | <code>string</code> | Yes | The ID of the custom field. |
| `payload` | <code>CustomField</code> | Yes | Custom field used to update an account custom field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `applyToTemplates` | <code>string</code> | No | When **true**, applies the custom field change to the account's templates. |

**Returns:** `AccountCustomFields|error`

**Sample code:**

```ballerina
dsesign:AccountCustomFields result = check dsesignClient->updateAccountCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    listItems: ["string"],
    name: "Sample name",
    show: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteAccountCustomField</summary>

<div>

Deletes an account custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `customFieldId` | <code>string</code> | Yes | The ID of the custom field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `applyToTemplates` | <code>string</code> | No | When **true**, also removes the custom field from the account's templates. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteAccountCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Envelopes

<details>
<summary>listEnvelopes</summary>

<div>

Search for specific sets of envelopes by using search filters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `searchMode` | <code>string</code> | No | The search mode used to match the `search_text` value against envelopes. |
| `userName` | <code>string</code> | No | Limit results to envelopes sent by the account user with this user name. `email` must be given as well, and both `email` and `user_name` must refer to an existing account user. |
| `queryBudget` | <code>string</code> | No | The time in seconds that the query should run before returning data. |
| `requesterDateFormat` | <code>string</code> | No | The date format used to interpret and return date values in the request. |
| `folderIds` | <code>string</code> | No | Returns the envelopes from specific folders. Enter as a comma-separated list of either valid folder GUIDs or the following values: - `awaiting_my_signature` - `completed` - `draft` - `drafts` - `expiring_soon` - `inbox` - `out_for_signature` - `recyclebin` - `sentitems` - `waiting_for_others`. |
| `cdseMode` | <code>string</code> | No | Reserved for Docusign. |
| `continuationToken` | <code>string</code> | No | Reserved for Docusign. |
| `toDate` | <code>string</code> | No | Specifies the date and time to stop looking for status changes. The default is the current date and time. Although you can use any date format supported by the .NET system library's ['DateTime.Parse()'][msoft] function, Docusign recommends using [ISO 8601][] format dates with an explicit time zone offset If you do not provide a time zone offset, the method uses the server's time zone. For example, the following dates and times refer to the same instant: * `2017-05-02T01:44Z` * `2017-05-01T21:44-04:00` * `2017-05-01T18:44-07:00` [msoft]: https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parse?redirectedfrom=MSDN&view=net-5.0#overloads [ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601. |
| `folderTypes` | <code>string</code> | No | Returns the envelopes from folders of a specific type. Enter as a comma-separated list of the following values: - `normal` - `inbox` - `sentitems` - `draft` - `templates`. |
| `block` | <code>string</code> | No | Reserved for Docusign. |
| `exclude` | <code>string</code> | No | Excludes information from the response. Enter as a comma-separated list (e.g., `folders,powerforms`). Valid values: - `recipients` - `powerforms` - `folders`. |
| `transactionIds` | <code>string</code> | No | A comma-separated list of envelope transaction IDs. Getting envelope status by transaction IDs is useful for offline signing situations to determine if an envelope was created or not. It can be used for the cases where a network connection was lost before the envelope status could be returned. **Note:** Transaction IDs are only valid in the Docusign system for seven days. |
| `email` | <code>string</code> | No | Limit results to envelopes sent by the account user with this email address. `user_name` must be given as well, and both `email` and `user_name` must refer to an existing account user. |
| `lastQueriedDate` | <code>string</code> | No | Returns envelopes that were modified prior to the specified date and time. Example: `2020-05-09T21:56:12.2500000Z`. |
| `'order` | <code>string</code> | No | Returns envelopes in either ascending (`asc`) or descending (`desc`) order. |
| `fromToStatus` | <code>string</code> | No | This is the status type checked for in the `from_date`/`to_date` period. For example, if `Created` is specified, then envelopes created during the period are found. If `Changed` is specified, then envelopes that changed status during the period are returned. The default value is `Changed`. Valid values: * `Changed` * `Voided` * `Created` * `Deleted` * `Sent` * `Delivered` * `Signed` * `Completed` * `Declined` * `TimedOut` * `Processing`. |
| `customField` | <code>string</code> | No | Optional. Specifies an envelope custom field name and value searched for in the envelopes. Format: `custom_envelope_field_name=desired_value` Example: If you have an envelope custom field named "Region" and you want to search for all envelopes where the value is "West" you would use set this parameter to `Region=West`. |
| `include` | <code>string</code> | No | Specifies additional information to return about the envelopes. Use a comma-separated list, such as `folders, recipients` to specify information. Valid values are: - `custom_fields`: The custom fields associated with the envelope. - `documents`: The documents associated with the envelope. - `attachments`: The attachments associated with the envelope. - `extensions`: Information about the email settings associated with the envelope. - `folders`: The folders where the envelope exists. - `recipients`: The recipients associated with the envelope. - `payment_tabs`: The payment tabs associated with the envelope. |
| `fromDate` | <code>string</code> | No | Specifies the date and time to start looking for status changes. This parameter is required unless `envelopeIds` or `transactionIds` are set. Although you can use any date format supported by the .NET system library's ['DateTime.Parse()'][msoft] function, Docusign recommends using [ISO 8601][] format dates with an explicit time zone offset. If you do not provide a time zone offset, the method uses the server's time zone. For example, the following dates and times refer to the same instant: * `2017-05-02T01:44Z` * `2017-05-01T21:44-04:00` * `2017-05-01T18:44-07:00` If this property is not included, envelopes from the last two years will be returned. [msoft]: https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parse?redirectedfrom=MSDN&view=net-5.0#overloads [ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601. |
| `powerformids` | <code>string</code> | No | A comma-separated list of `PowerFormId` values. |
| `count` | <code>string</code> | No | The maximum number of results to return. The maximum value is 1000. To get the next or previous set of envelopes, use `nextUri` or `previousUri` from the response. |
| `envelopeIds` | <code>string</code> | No | Comma separated list of `envelopeId` values. |
| `userFilter` | <code>string</code> | No | Returns envelopes where the current user is the recipient, the sender, or the recipient only. (For example, `user_filter=sender`.) Valid values are: - `sender` - `recipient` - `recipient_only`. |
| `acStatus` | <code>string</code> | No | Specifies the authoritative copy status for the envelopes. Valid values: * `Unknown` * `Original` * `Transferred` * `AuthoritativeCopy` * `AuthoritativeCopyExportPending` * `AuthoritativeCopyExported` * `DepositPending` * `Deposited` * `DepositedEO` * `DepositFailed`. |
| `includePurgeInformation` | <code>string</code> | No | When **true,** information about envelopes that have been deleted is included in the response. |
| `userId` | <code>string</code> | No | The ID of the user who created the envelopes to be retrieved. Note that an account can have multiple users, and any user with account access can retrieve envelopes by user_id from the account. |
| `orderBy` | <code>string</code> | No | Sorts results according to a specific property. Valid values: - `last_modified` - `action_required` - `created` - `completed` - `envelope_name` - `expire` - `sent` - `signer_list` - `status` - `subject` - `user_name` - `status_changed` - `last_modified`. |
| `intersectingFolderIds` | <code>string</code> | No | A comma-separated list of folders from which you want to get envelopes. Valid values: - `normal` - `inbox` - `sentitems` - `draft` - `templates`. |
| `searchText` | <code>string</code> | No | Free text search criteria that you can use to filter the list of envelopes that is returned. |
| `status` | <code>string</code> | No | A comma-separated list of current envelope statuses to be included in the response. Valid values: * `completed` * `created` * `declined` * `deleted` * `delivered` * `processing` * `sent` * `signed` * `timedout` * `voided` The `any` value is equivalent to any status. |

**Returns:** `EnvelopesInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopesInformation result = check dsesignClient->listEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lastQueriedDateTime": "2026-01-15T00:00:00",
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "envelopeTransactionStatuses": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "string"
    }
  ],
  "endPosition": "string",
  "envelopeSearchSource": "string",
  "totalSetSize": "string"
}
```

</div>
</details>

<details>
<summary>createEnvelope</summary>

<div>

Creates an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to create an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `mergeRolesOnDraft` | <code>string</code> | No | When **true,** template roles will be merged, and empty recipients will be removed. This parameter applies when you create a draft envelope with multiple templates. (To create a draft envelope, the `status` field is set to `created`.) **Note:** Docusign recommends that this parameter should be set to **true** whenever you create a draft envelope with multiple templates. |
| `changeRoutingOrder` | <code>string</code> | No | When true, users can define the routing order of recipients while sending documents for signature. |
| `completedDocumentsOnly` | <code>string</code> | No | Reserved for Docusign. |
| `cdseMode` | <code>string</code> | No | Reserved for Docusign. |

**Returns:** `EnvelopeSummary|error`

**Sample code:**

```ballerina
dsesign:EnvelopeSummary result = check dsesignClient->createEnvelope("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "recipientSigningUri": "string",
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "recipientSigningUriError": "string",
  "statusDateTime": "2026-01-15T00:00:00",
  "bulkEnvelopeStatus": {
    "queued": "string",
    "failed": "string",
    "batchId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "uri": "string"
}
```

</div>
</details>

<details>
<summary>getEnvelope</summary>

<div>

Gets the status of a single envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | Specifies additional information about the envelope to return. Enter a comma-separated list, such as `tabs,recipients`. Valid values are: - `custom_fields`: The custom fields associated with the envelope. - `documents`: The documents associated with the envelope. - `attachments`: The attachments associated with the envelope. - `extensions`: The email settings associated with the envelope. - `folders`: The folder where the envelope exists. - `recipients`: The recipients associated with the envelope. - `powerform`: The PowerForms associated with the envelope. - `prefill_tabs`: The pre-filled tabs associated with the envelope. - `tabs`: The tabs associated with the envelope. - `payment_tabs`: The payment tabs associated with the envelope. - `workflow`: The workflow definition associated with the envelope. |
| `includeAnchorTabLocations` | <code>string</code> | No | When **true,** all tabs with anchor tab properties are included in the response. The default value is **false.**. |
| `userId` | <code>string</code> | No | The ID of the user on whose behalf the envelope is retrieved. |
| `advancedUpdate` | <code>string</code> | No | When **true,** envelope information can be added or modified. |

**Returns:** `Envelope|error`

**Sample code:**

```ballerina
dsesign:Envelope result = check dsesignClient->getEnvelope("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "expireDateTime": "2026-01-15T00:00:00",
  "voidedReason": "string",
  "envelopeAttachments": [
    {
      "accessControl": "string",
      "data": "string",
      "attachmentType": "string"
    }
  ],
  "envelopeIdStamping": "string",
  "envelopeLocation": "string",
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelope</summary>

<div>

Send, void, or modify a draft envelope. Purge documents from a completed envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Envelope</code> | Yes | A container used to send documents to recipients. The envelope carries information about the sender and timestamps to indicate the progress of the delivery procedure. It can contain collections of Documents, Tabs and Recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `resendEnvelope` | <code>string</code> | No | When **true,** sends the specified envelope again. |
| `recycleOnVoid` | <code>string</code> | No | When **true**, moves the envelope to the recycle bin when it is voided. |
| `advancedUpdate` | <code>string</code> | No | When **true,** allows the caller to update recipients, tabs, custom fields, notification, email settings and other envelope attributes. |

**Returns:** `EnvelopeUpdateSummary|error`

**Sample code:**

```ballerina
dsesign:EnvelopeUpdateSummary result = check dsesignClient->updateEnvelope("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "textCustomFieldUpdateResults": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "recipientUpdateResults": [
    {
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "combined": "string"
    }
  ],
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lockInformation": {
    "lockedUntilDateTime": "2026-01-15T00:00:00",
    "useScratchPad": "string",
    "lockToken": "string"
  },
  "purgeState": "string",
  "bulkEnvelopeStatus": {
    "queued": "string",
    "failed": "string",
    "batchId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>listEnvelopeAttachments</summary>

<div>

Returns a list of envelope attachments associated with a specified envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeAttachmentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeAttachmentsResult result = check dsesignClient->listEnvelopeAttachments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "attachments": [
    {
      "accessControl": "string",
      "attachmentType": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addEnvelopeAttachments</summary>

<div>

Adds one or more envelope attachments to a draft or in-process envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeAttachmentsRequest</code> | Yes | Envelope attachments request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeAttachmentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeAttachmentsResult result = check dsesignClient->addEnvelopeAttachments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    attachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }]
});
```

**Sample response:**

```json
{
  "attachments": [
    {
      "accessControl": "string",
      "attachmentType": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeAttachments</summary>

<div>

Deletes one or more envelope attachments from a draft envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeAttachmentsRequest</code> | Yes | Envelope attachments request used to delete one or more envelope attachments from a draft envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeAttachmentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeAttachmentsResult result = check dsesignClient->deleteEnvelopeAttachments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    attachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }]
});
```

**Sample response:**

```json
{
  "attachments": [
    {
      "accessControl": "string",
      "attachmentType": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEnvelopeAttachment</summary>

<div>

Retrieves an envelope attachment from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `attachmentId` | <code>string</code> | Yes | The unique identifier for the attachment. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check dsesignClient->getEnvelopeAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateEnvelopeAttachment</summary>

<div>

Updates an envelope attachment in a draft or in-process envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `attachmentId` | <code>string</code> | Yes | The unique identifier for the attachment. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Attachment</code> | Yes | Attachment used to update an envelope attachment in a draft or in-process envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeAttachmentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeAttachmentsResult result = check dsesignClient->updateEnvelopeAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accessControl: "string",
    data: "string",
    attachmentType: "string",
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "attachments": [
    {
      "accessControl": "string",
      "attachmentType": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopeAuditEvents</summary>

<div>

Gets the envelope audit events for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `locale` | <code>string</code> | No | The user's locale code. Valid values are: - `zh_CN` - `zh_TW` - `nl` - `en` - `fr` - `de` - `it` - `ja` - `ko` - `pt` - `pt_BR` - `ru` - `es`. |

**Returns:** `EnvelopeAuditEventResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopeAuditEventResponse result = check dsesignClient->listEnvelopeAuditEvents("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>getCommentsTranscript</summary>

<div>

Gets a PDF transcript of all of the comments in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `encoding` | <code>string</code> | No | (Optional) The encoding to use for the file. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getCommentsTranscript("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>listEnvelopeCustomFields</summary>

<div>

Gets the custom field information for the specified envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFieldsEnvelope|error`

**Sample code:**

```ballerina
dsesign:CustomFieldsEnvelope result = check dsesignClient->listEnvelopeCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeCustomFields</summary>

<div>

Updates envelope custom fields in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeCustomFields</code> | Yes | Envelope custom fields used to update envelope custom fields in an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeCustomFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeCustomFields result = check dsesignClient->updateEnvelopeCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeCustomFields</summary>

<div>

Creates envelope custom fields for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeCustomFields</code> | Yes | Envelope custom fields used to create envelope custom fields for an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeCustomFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeCustomFields result = check dsesignClient->createEnvelopeCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeCustomFields</summary>

<div>

Deletes envelope custom fields for draft and in-process envelopes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeCustomFields</code> | Yes | Envelope custom fields used to delete envelope custom fields for draft and in-process envelopes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeCustomFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeCustomFields result = check dsesignClient->deleteEnvelopeCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopeDocGenFormFields</summary>

<div>

Returns sender fields for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocGenFormFieldResponse|error`

**Sample code:**

```ballerina
dsesign:DocGenFormFieldResponse result = check dsesignClient->listEnvelopeDocGenFormFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "docGenFormFields": [
    {
      "docGenDocumentStatus": "string",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errorDetails": {
    "errorCode": "200",
    "message": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateEnvelopeDocGenFormFields</summary>

<div>

Updates sender fields for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocGenFormFieldRequest</code> | Yes | Doc gen form field request used to update sender fields for an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `updateDocgenFormfieldsOnly` | <code>string</code> | No | When **false** or omitted, the documents are updated. When **true,** only the form fields are updated. The documents are unchanged. |

**Returns:** `DocGenFormFieldResponse|error`

**Sample code:**

```ballerina
dsesign:DocGenFormFieldResponse result = check dsesignClient->updateEnvelopeDocGenFormFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    docGenFormFields: [{
        documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "docGenFormFields": [
    {
      "docGenDocumentStatus": "string",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errorDetails": {
    "errorCode": "200",
    "message": "string"
  }
}
```

</div>
</details>

<details>
<summary>listEnvelopeDocuments</summary>

<div>

Gets a list of documents in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAgreementType` | <code>string</code> | No | When **true**, includes the agreement type of each document in the response. |
| `sharedUserId` | <code>string</code> | No | The ID of a shared user that you want to impersonate in order to retrieve their view of the list of documents. This parameter is used in the context of a shared inbox (i.e., when you share envelopes from one user to another through the Docusign Admin console). |
| `documentsByUserid` | <code>string</code> | No | When **true,** allows recipients to get documents by their user id. For example, if a user is included in two different routing orders with different visibilities, using this parameter returns all of the documents from both routing orders. |
| `includeDocgenFormfields` | <code>string</code> | No | Reserved for Docusign. |
| `includeIsEdited` | <code>string</code> | No | When **true**, indicates for each document whether it has been edited. |
| `includeMetadata` | <code>string</code> | No | When **true,** the response includes metadata that indicates which properties the sender can edit. |
| `includeTabs` | <code>string</code> | No | Reserved for Docusign. |
| `recipientId` | <code>string</code> | No | Allows the sender to retrieve the documents as one of the recipients that they control. The `documents_by_userid` parameter must be set to **false** for this to work. |

**Returns:** `EnvelopeDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentsResult result = check dsesignClient->listEnvelopeDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "envelopeDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>addEnvelopeDocuments</summary>

<div>

Adds one or more documents to an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to add one or more documents to an existing envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentsResult result = check dsesignClient->addEnvelopeDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "envelopeDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeDocuments</summary>

<div>

Deletes documents from a draft envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to delete documents from a draft envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentsResult result = check dsesignClient->deleteEnvelopeDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "envelopeDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getEnvelopeDocument</summary>

<div>

Retrieves a single document or all documents from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The ID of the document to retrieve. Alternatively, you can use one of the following special keywords:. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `watermark` | <code>string</code> | No | When **true,** the account has the watermark feature enabled, and the envelope is not complete, then the watermark for the account is added to the PDF documents. This option can remove the watermark. |
| `encrypt` | <code>string</code> | No | When **true,** the PDF bytes returned in the response are encrypted for all the key managers configured on your Docusign account. You can decrypt the documents by using the Key Manager DecryptDocument API method. For more information about Key Manager, see the Docusign Security Appliance Installation Guide that your organization received from Docusign. |
| `sharedUserId` | <code>string</code> | No | The ID of a shared user that you want to impersonate in order to retrieve their view of the list of documents. This parameter is used in the context of a shared inbox (i.e., when you share envelopes from one user to another through the Docusign Admin console). |
| `certificate` | <code>string</code> | No | Used only when the `documentId` parameter is the special keyword `combined`. When **true,** the certificate of completion is included in the combined PDF file. When **false,** (the default) the certificate of completion is not included in the combined PDF file. |
| `showChanges` | <code>string</code> | No | When **true,** any changed fields for the returned PDF are highlighted in yellow and optional signatures or initials outlined in red. The account must have the **Highlight Data Changes** feature enabled. |
| `language` | <code>string</code> | No | Specifies the language for the Certificate of Completion in the response. The supported languages are: Chinese Simplified (zh_CN), Chinese Traditional (zh_TW), Dutch (nl), English US (en), French (fr), German (de), Italian (it), Japanese (ja), Korean (ko), Portuguese (pt), Portuguese (Brazil) (pt_BR), Russian (ru), Spanish (es). |
| `documentsByUserid` | <code>string</code> | No | When **true,** allows recipients to get documents by their user id. For example, if a user is included in two different routing orders with different visibilities, using this parameter returns all of the documents from both routing orders. |
| `encoding` | <code>string</code> | No | Reserved for Docusign. |
| `recipientId` | <code>string</code> | No | Allows the sender to retrieve the documents as one of the recipients that they control. The `documents_by_userid` parameter must be set to **false** for this functionality to work. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getEnvelopeDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateEnvelopeDocument</summary>

<div>

Adds or replaces a document in an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `request` | <code>http:Request</code> | Yes | Updated document content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocument|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({});
dsesign:EnvelopeDocument result = check dsesignClient->updateEnvelopeDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", request);
```

**Sample response:**

```json
{
  "agreementType": "string",
  "templateLocked": "string",
  "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "isExternallyAvailable": "string",
  "agreementTypeSource": "string",
  "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listEnvelopeDocumentFields</summary>

<div>

Gets the custom document fields from an existing envelope document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentFields result = check dsesignClient->listEnvelopeDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeDocumentFields</summary>

<div>

Updates existing custom document fields in an existing envelope document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeDocumentFields</code> | Yes | Envelope document fields for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentFields result = check dsesignClient->updateEnvelopeDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeDocumentFields</summary>

<div>

Creates custom document fields in an existing envelope document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeDocumentFields</code> | Yes | Envelope document fields used to create custom document fields in an existing envelope document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentFields result = check dsesignClient->createEnvelopeDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeDocumentFields</summary>

<div>

Deletes custom document fields from an existing envelope document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeDocumentFields</code> | Yes | Envelope document fields used to delete custom document fields from an existing envelope document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentFields|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentFields result = check dsesignClient->deleteEnvelopeDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopeDocumentHtmlDefinitions</summary>

<div>

Retrieves the HTML definition used to generate a dynamically sized responsive document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The GUID of the document. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitionOriginals|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitionOriginals result = check dsesignClient->listEnvelopeDocumentHtmlDefinitions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    {
      "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopePageImages</summary>

<div>

Returns document page images based on input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `maxWidth` | <code>string</code> | No | Sets the maximum width of the returned images in pixels. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `nocache` | <code>string</code> | No | When **true,** using cache is disabled and image information is retrieved from a database. **True** is the default value. |
| `showChanges` | <code>string</code> | No | When **true,** changes display in the user interface. |
| `maxHeight` | <code>string</code> | No | Sets the maximum height of the returned images in pixels. |
| `dpi` | <code>string</code> | No | The number of dots per inch (DPI) for the resulting images. Valid values are 1-310 DPI. The default value is 94. |

**Returns:** `PageImages|error`

**Sample code:**

```ballerina
dsesign:PageImages result = check dsesignClient->listEnvelopePageImages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "pages": [
    {
      "sequence": "string",
      "width": "string",
      "imageBytes": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopePage</summary>

<div>

Deletes a page from a document in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopePage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001");
```

</div>
</details>

<details>
<summary>getEnvelopePageImage</summary>

<div>

Gets a page image from an envelope for display.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `maxWidth` | <code>string</code> | No | Sets the maximum width for the page image in pixels. The DPI is recalculated based on this setting. |
| `showChanges` | <code>string</code> | No | When **true,** changes display in the user interface. |
| `maxHeight` | <code>string</code> | No | Sets the maximum height for the page image in pixels. The DPI is recalculated based on this setting. |
| `dpi` | <code>string</code> | No | Sets the dots per inch (DPI) for the returned image. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check dsesignClient->getEnvelopePageImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>rotateEnvelopePageImage</summary>

<div>

Rotates page image from an envelope for display.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `payload` | <code>PageRequest</code> | Yes | Page request used to rotate page image from an envelope for display. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->rotateEnvelopePageImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001", {
    rotate: "string",
    password: "string"
});
```

</div>
</details>

<details>
<summary>listEnvelopePageTabs</summary>

<div>

Returns tabs on the specified page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeDocumentTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentTabs result = check dsesignClient->listEnvelopePageTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentResponsivePreview</summary>

<div>

Creates a preview of the responsive version of a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocumentHtmlDefinition</code> | Yes | Document HTML definition used to create a preview of the responsive version of a document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitions|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitions result = check dsesignClient->createDocumentResponsivePreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    headerLabel: "string",
    displayOrder: "string",
    documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    maxScreenWidth: "string"
});
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopeDocumentTabs</summary>

<div>

Returns the tabs on a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `pageNumbers` | <code>string</code> | No | Filters for tabs that occur on the pages that you specify. Enter as a comma-separated list of page GUIDs. Example: `page_numbers=2,6` Note: You can only enter individual page numbers, and not a page range. |
| `includeMetadata` | <code>string</code> | No | When **true,** the response includes metadata indicating which properties are editable. |

**Returns:** `EnvelopeDocumentTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocumentTabs result = check dsesignClient->listEnvelopeDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeDocumentTabs</summary>

<div>

Updates the tabs for document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Tabs</code> | Yes | A list of tabs, which are represented graphically as symbols on documents at the time of signing. Tabs show recipients where to sign, initial, or enter data. They may also display data to the recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->updateEnvelopeDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeDocumentTabs</summary>

<div>

Adds tabs to a document in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Tabs</code> | Yes | A list of tabs, which are represented graphically as symbols on documents at the time of signing. Tabs show recipients where to sign, initial, or enter data. They may also display data to the recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->createEnvelopeDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeDocumentTabs</summary>

<div>

Deletes tabs from a document in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Tabs</code> | Yes | A list of tabs, which are represented graphically as symbols on documents at the time of signing. Tabs show recipients where to sign, initial, or enter data. They may also display data to the recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->deleteEnvelopeDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listDocumentTemplates</summary>

<div>

Gets the templates associated with a document in an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list that limits the results. Valid values are: * `applied` * `matched`. |

**Returns:** `TemplateInformation|error`

**Sample code:**

```ballerina
dsesign:TemplateInformation result = check dsesignClient->listDocumentTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "templates": [
    {
      "applied": "string",
      "name": "Sample name",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addDocumentTemplates</summary>

<div>

Adds templates to a document in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocumentTemplateList</code> | Yes | Document template list used to add templates to a document in an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `preserveTemplateRecipient` | <code>string</code> | No | If omitted or set to false (the default), envelope recipients _will be removed_ if the template being applied includes only tabs positioned via anchor text for the recipient, and none of the documents include the anchor text. When **true,** the recipients _will be preserved_ after the template is applied. |

**Returns:** `DocumentTemplateList|error`

**Sample code:**

```ballerina
dsesign:DocumentTemplateList result = check dsesignClient->addDocumentTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentTemplates: [{
        documentEndPage: "string",
        documentStartPage: "string",
        documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentTemplates": [
    {
      "documentEndPage": "string",
      "documentStartPage": "string",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteDocumentTemplate</summary>

<div>

Deletes a template from a document in an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteDocumentTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getEmailSettings</summary>

<div>

Gets the email setting overrides for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailSettings|error`

**Sample code:**

```ballerina
dsesign:EmailSettings result = check dsesignClient->getEmailSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "replyEmailAddressOverride": "user@example.com",
  "replyEmailNameOverride": "user@example.com",
  "bccEmailAddresses": [
    {
      "bccEmailAddressId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEmailSettings</summary>

<div>

Updates the email setting overrides for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EmailSettings</code> | Yes | A complex type that contains email settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailSettings|error`

**Sample code:**

```ballerina
dsesign:EmailSettings result = check dsesignClient->updateEmailSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    replyEmailAddressOverride: "user@example.com",
    replyEmailNameOverride: "user@example.com",
    bccEmailAddresses: [{
        bccEmailAddressId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        email: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "replyEmailAddressOverride": "user@example.com",
  "replyEmailNameOverride": "user@example.com",
  "bccEmailAddresses": [
    {
      "bccEmailAddressId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEmailSettings</summary>

<div>

Adds email setting overrides to an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EmailSettings</code> | Yes | A complex type that contains email settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailSettings|error`

**Sample code:**

```ballerina
dsesign:EmailSettings result = check dsesignClient->createEmailSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    replyEmailAddressOverride: "user@example.com",
    replyEmailNameOverride: "user@example.com",
    bccEmailAddresses: [{
        bccEmailAddressId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        email: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "replyEmailAddressOverride": "user@example.com",
  "replyEmailNameOverride": "user@example.com",
  "bccEmailAddresses": [
    {
      "bccEmailAddressId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEmailSettings</summary>

<div>

Deletes the email setting overrides for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailSettings|error`

**Sample code:**

```ballerina
dsesign:EmailSettings result = check dsesignClient->deleteEmailSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "replyEmailAddressOverride": "user@example.com",
  "replyEmailNameOverride": "user@example.com",
  "bccEmailAddresses": [
    {
      "bccEmailAddressId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEnvelopeFormData</summary>

<div>

Returns envelope tab data for an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeFormData|error`

**Sample code:**

```ballerina
dsesign:EnvelopeFormData result = check dsesignClient->getEnvelopeFormData("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "prefillFormData": {
    "senderName": "Sample name",
    "senderUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "senderEmail": "user@example.com"
  },
  "formData": [
    {
      "numericalValue": "string",
      "originalNumericalValue": "string",
      "name": "Sample name"
    }
  ],
  "recipientFormData": [
    {
      "DeclinedTime": "string",
      "SentTime": "string",
      "SignedTime": "string"
    }
  ],
  "emailSubject": "user@example.com",
  "sentDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>listEnvelopeHtmlDefinitions</summary>

<div>

Gets the Original HTML Definition used to generate the Responsive HTML for the envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitionOriginals|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitionOriginals result = check dsesignClient->listEnvelopeHtmlDefinitions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    {
      "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEnvelopeLock</summary>

<div>

Gets envelope lock information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeLocks|error`

**Sample code:**

```ballerina
dsesign:EnvelopeLocks result = check dsesignClient->getEnvelopeLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeLock</summary>

<div>

Updates an envelope lock.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>LockRequest</code> | Yes | Lock request used to update an envelope lock. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeLocks|error`

**Sample code:**

```ballerina
dsesign:EnvelopeLocks result = check dsesignClient->updateEnvelopeLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    useScratchPad: "string",
    templatePassword: "string",
    lockType: "string",
    lockDurationInSeconds: "string"
});
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>createEnvelopeLock</summary>

<div>

Locks an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>LockRequest</code> | Yes | Lock request used to lock an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeLocks|error`

**Sample code:**

```ballerina
dsesign:EnvelopeLocks result = check dsesignClient->createEnvelopeLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    useScratchPad: "string",
    templatePassword: "string",
    lockType: "string",
    lockDurationInSeconds: "string"
});
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeLock</summary>

<div>

Deletes an envelope lock.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeLocks|error`

**Sample code:**

```ballerina
dsesign:EnvelopeLocks result = check dsesignClient->deleteEnvelopeLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>getEnvelopeNotification</summary>

<div>

Gets envelope notification information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notification|error`

**Sample code:**

```ballerina
dsesign:Notification result = check dsesignClient->getEnvelopeNotification("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "expirations": {
    "expireWarn": "string",
    "expireAfter": "string",
    "expireEnabled": "string"
  },
  "reminders": {
    "reminderEnabled": "string",
    "reminderFrequency": "string",
    "smartReminderEnabled": "string"
  },
  "useAccountDefaults": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeNotification</summary>

<div>

Sets envelope notifications for an existing envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeNotificationRequest</code> | Yes | Envelope notification request used to set envelope notifications for an existing envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notification|error`

**Sample code:**

```ballerina
dsesign:Notification result = check dsesignClient->updateEnvelopeNotification("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expirations: {
        expireWarn: "string",
        expireAfter: "string",
        expireEnabled: "string"
    },
    reminders: {
        reminderEnabled: "string",
        reminderFrequency: "string",
        smartReminderEnabled: "string"
    },
    useAccountDefaults: "string"
});
```

**Sample response:**

```json
{
  "expirations": {
    "expireWarn": "string",
    "expireAfter": "string",
    "expireEnabled": "string"
  },
  "reminders": {
    "reminderEnabled": "string",
    "reminderFrequency": "string",
    "smartReminderEnabled": "string"
  },
  "useAccountDefaults": "string"
}
```

</div>
</details>

<details>
<summary>listEnvelopeRecipients</summary>

<div>

Gets the status of recipients for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAnchorTabLocations` | <code>string</code> | No | When **true** and `include_tabs` value is set to **true,** all tabs with anchor tab properties are included in the response. |
| `includeExtended` | <code>string</code> | No | When **true,** the extended properties are included in the response. |
| `includeMetadata` | <code>string</code> | No | Boolean value that specifies whether to include metadata associated with the recipients (for envelopes only, not templates). |
| `includeTabs` | <code>string</code> | No | When **true,** the tab information associated with the recipient is included in the response. |

**Returns:** `EnvelopeRecipients|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipients result = check dsesignClient->listEnvelopeRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeRecipients</summary>

<div>

Updates recipients in a draft envelope or corrects recipient information for an in-process envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeRecipients</code> | Yes | Envelope recipients for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `resendEnvelope` | <code>string</code> | No | When **true,** forces the envelope to be resent if it would not be resent otherwise. Ordinarily, if the recipient's routing order is before or the same as the envelope's next recipient, the envelope is not resent. Setting this query parameter to **false** has no effect and is the same as omitting it altogether. |
| `combineSameOrderRecipients` | <code>string</code> | No | When **true,** recipients are combined or merged with matching recipients. Recipient matching occurs as part of [template matching](https://support.docusign.com/s/document-item?bundleId=jux1643235969954&topicId=fxo1578456612662.html), and is based on Recipient Role and Routing Order. |
| `offlineSigning` | <code>string</code> | No | Indicates if offline signing is enabled for the recipient when a network connection is unavailable. |

**Returns:** `RecipientsUpdateSummary|error`

**Sample code:**

```ballerina
dsesign:RecipientsUpdateSummary result = check dsesignClient->updateEnvelopeRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "recipientUpdateResults": [
    {
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "combined": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeRecipients</summary>

<div>

Adds one or more recipients to an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeRecipients</code> | Yes | Envelope recipients used to add one or more recipients to an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `resendEnvelope` | <code>string</code> | No | When **true,** forces the envelope to be resent if it would not be resent otherwise. Ordinarily, if the recipient's routing order is before or the same as the envelope's next recipient, the envelope is not resent. Setting this query parameter to **false** has no effect and is the same as omitting it altogether. |

**Returns:** `EnvelopeRecipients|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipients result = check dsesignClient->createEnvelopeRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeRecipients</summary>

<div>

Deletes recipients from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeRecipients</code> | Yes | Envelope recipients used to delete recipients from an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeRecipients|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipients result = check dsesignClient->deleteEnvelopeRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeRecipient</summary>

<div>

Deletes a recipient from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeRecipients|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipients result = check dsesignClient->deleteEnvelopeRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getRecipientConsumerDisclosure</summary>

<div>

Gets the default Electronic Record and Signature Disclosure for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `langCode` | <code>string</code> | No | (Optional) The code for the signer language version of the disclosure that you want to retrieve. The following languages are supported: - Arabic (`ar`) - Bulgarian (`bg`) - Czech (`cs`) - Chinese Simplified (`zh_CN`) - Chinese Traditional (`zh_TW`) - Croatian (`hr`) - Danish (`da`) - Dutch (`nl`) - English US (`en`) - English UK (`en_GB`) - Estonian (`et`) - Farsi (`fa`) - Finnish (`fi`) - French (`fr`) - French Canadian (`fr_CA`) - German (`de`) - Greek (`el`) - Hebrew (`he`) - Hindi (`hi`) - Hungarian (`hu`) - Bahasa Indonesian (`id`) - Italian (`it`) - Japanese (`ja`) - Korean (`ko`) - Latvian (`lv`) - Lithuanian (`lt`) - Bahasa Melayu (`ms`) - Norwegian (`no`) - Polish (`pl`) - Portuguese (`pt`) - Portuguese Brazil (`pt_BR`) - Romanian (`ro`) - Russian (`ru`) - Serbian (`sr`) - Slovak (`sk`) - Slovenian (`sl`) - Spanish (`es`) - Spanish Latin America (`es_MX`) - Swedish (`sv`) - Thai (`th`) - Turkish (`tr`) - Ukrainian (`uk`) - Vietnamese (`vi`) Additionally, you can automatically detect the browser language being used by the viewer and display the disclosure in that language by setting the value to `browser`. |

**Returns:** `ConsumerDisclosure|error`

**Sample code:**

```ballerina
dsesign:ConsumerDisclosure result = check dsesignClient->getRecipientConsumerDisclosure("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "mustAgreeToEsign": "string",
  "withdrawPostalCode": "200",
  "withdrawAddressLine2": "string",
  "changeEmailOther": "user@example.com",
  "withdrawAddressLine1": "string",
  "useBrand": "string"
}
```

</div>
</details>

<details>
<summary>getRecipientConsumerDisclosureByLang</summary>

<div>

Gets the Electronic Record and Signature Disclosure for a specific envelope recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `languageCode` | <code>string</code> | Yes | (Optional) The code for the signer language version of the disclosure that you want to retrieve, as a path parameter. The following languages are supported:. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `langCode` | <code>string</code> | No | (Optional) The code for the signer language version of the disclosure that you want to retrieve, as a query parameter. The following languages are supported: - Arabic (`ar`) - Bulgarian (`bg`) - Czech (`cs`) - Chinese Simplified (`zh_CN`) - Chinese Traditional (`zh_TW`) - Croatian (`hr`) - Danish (`da`) - Dutch (`nl`) - English US (`en`) - English UK (`en_GB`) - Estonian (`et`) - Farsi (`fa`) - Finnish (`fi`) - French (`fr`) - French Canadian (`fr_CA`) - German (`de`) - Greek (`el`) - Hebrew (`he`) - Hindi (`hi`) - Hungarian (`hu`) - Bahasa Indonesian (`id`) - Italian (`it`) - Japanese (`ja`) - Korean (`ko`) - Latvian (`lv`) - Lithuanian (`lt`) - Bahasa Melayu (`ms`) - Norwegian (`no`) - Polish (`pl`) - Portuguese (`pt`) - Portuguese Brazil (`pt_BR`) - Romanian (`ro`) - Russian (`ru`) - Serbian (`sr`) - Slovak (`sk`) - Slovenian (`sl`) - Spanish (`es`) - Spanish Latin America (`es_MX`) - Swedish (`sv`) - Thai (`th`) - Turkish (`tr`) - Ukrainian (`uk`) - Vietnamese (`vi`) Additionally, you can automatically detect the browser language being used by the viewer and display the disclosure in that language by setting the value to `browser`. |

**Returns:** `ConsumerDisclosure|error`

**Sample code:**

```ballerina
dsesign:ConsumerDisclosure result = check dsesignClient->getRecipientConsumerDisclosureByLang("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "200", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "mustAgreeToEsign": "string",
  "withdrawPostalCode": "200",
  "withdrawAddressLine2": "string",
  "changeEmailOther": "user@example.com",
  "withdrawAddressLine1": "string",
  "useBrand": "string"
}
```

</div>
</details>

<details>
<summary>getRecipientDocumentVisibility</summary>

<div>

Returns document visibility for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:DocumentVisibilityList result = check dsesignClient->getRecipientDocumentVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateRecipientDocumentVisibility</summary>

<div>

Updates document visibility for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `payload` | <code>DocumentVisibilityList</code> | Yes | Document visibility list used to update document visibility for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:DocumentVisibilityList result = check dsesignClient->updateRecipientDocumentVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentVisibility: [{
        visible: "string",
        rights: "string",
        recipientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createRecipientProofFileToken</summary>

<div>

Creates a resource token for a sender to request ID Evidence data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The account ID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | The `recipientIdGuid`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `tokenScopes` | <code>string</code> | No | The scopes to grant to the requested identity proof resource token. |

**Returns:** `IdEvidenceResourceToken|error`

**Sample code:**

```ballerina
dsesign:IdEvidenceResourceToken result = check dsesignClient->createRecipientProofFileToken("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "proofBaseURI": "string",
  "resourceToken": "string"
}
```

</div>
</details>

<details>
<summary>getRecipientInitialsImage</summary>

<div>

Gets the initials image for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeChrome` | <code>string</code> | No | Obsolete. The chrome is included in the image if it's present in the envelope. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getRecipientInitialsImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateRecipientInitialsImage</summary>

<div>

Sets the initials image for an accountless signer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateRecipientInitialsImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getRecipientSignature</summary>

<div>

Gets signature information for a signer or sign-in-person recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSignature|error`

**Sample code:**

```ballerina
dsesign:UserSignature result = check dsesignClient->getRecipientSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>getRecipientSignatureImage</summary>

<div>

Retrieve signature image information for a signer/sign-in-person recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeChrome` | <code>string</code> | No | Obsolete. The chrome is included in the image if it's present in the envelope. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getRecipientSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateRecipientSignatureImage</summary>

<div>

Sets the signature image for an accountless signer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateRecipientSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listEnvelopeRecipientTabs</summary>

<div>

Gets the tabs information for a signer or sign-in-person recipient in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAnchorTabLocations` | <code>string</code> | No | When **true,** all tabs with anchor tab properties are included in the response. The default value is **false.**. |
| `includeMetadata` | <code>string</code> | No | When **true,** the response includes metadata indicating which properties are editable. |

**Returns:** `EnvelopeRecipientTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipientTabs result = check dsesignClient->listEnvelopeRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeRecipientTabs</summary>

<div>

Updates the tabs for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `payload` | <code>EnvelopeRecipientTabs</code> | Yes | Envelope recipient tabs used to update the tabs for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeRecipientTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipientTabs result = check dsesignClient->updateEnvelopeRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeRecipientTabs</summary>

<div>

Adds tabs for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `payload` | <code>EnvelopeRecipientTabs</code> | Yes | Envelope recipient tabs used to add tabs for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeRecipientTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipientTabs result = check dsesignClient->createEnvelopeRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeRecipientTabs</summary>

<div>

Deletes the tabs associated with a recipient. **Note:** It is an error to delete a tab that has the `templateLocked` property set to true. This property corresponds to the **Restrict changes** option in the web app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `payload` | <code>EnvelopeRecipientTabs</code> | Yes | Envelope recipient tabs used to delete the tabs associated with a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeRecipientTabs|error`

**Sample code:**

```ballerina
dsesign:EnvelopeRecipientTabs result = check dsesignClient->deleteEnvelopeRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createRecipientManualReviewView</summary>

<div>

Create the link to the page for manually reviewing IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | A value that identifies your account. This value is automatically generated by Docusign for any account you create. Copy the value from the API Account ID field in the [AppsI and Keys](https://support.docusign.com/s/document-item?bundleId=pik1583277475390&topicId=pmp1583277397015.html) page. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `recipientId` | <code>string</code> | Yes | A GUID value that Docusign assigns to identify each recipient in an envelope. This value is globally unique for all recipients, not just those in your account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ViewUrl|error`

**Sample code:**

```ballerina
dsesign:ViewUrl result = check dsesignClient->createRecipientManualReviewView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>updateRecipientsDocumentVisibility</summary>

<div>

Updates document visibility for recipients.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocumentVisibilityList</code> | Yes | Document visibility list used to update document visibility for recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:DocumentVisibilityList result = check dsesignClient->updateRecipientsDocumentVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentVisibility: [{
        visible: "string",
        rights: "string",
        recipientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeResponsivePreview</summary>

<div>

Creates a preview of the responsive versions of all of the documents in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocumentHtmlDefinition</code> | Yes | Document HTML definition for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitions|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitions result = check dsesignClient->createEnvelopeResponsivePreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    headerLabel: "string",
    displayOrder: "string",
    documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    maxScreenWidth: "string"
});
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>listEnvelopeShares</summary>

<div>

Lists the users an envelope is shared with.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopesSharesResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopesSharesResponse result = check dsesignClient->listEnvelopeShares("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "shares": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subject": "string",
      "createdTimestamp": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEnvelopeShares</summary>

<div>

Updates the share permissions of an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopesSharesRequest</code> | Yes | Envelopes shares request used to update the share permissions of an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopesSharesResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopesSharesResponse result = check dsesignClient->updateEnvelopeShares("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    shares: [{
        customMessage: "string",
        permission: "string"
    }]
});
```

**Sample response:**

```json
{
  "shares": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subject": "string",
      "createdTimestamp": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeShares</summary>

<div>

Shares an envelope with one or more users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopesSharesRequest</code> | Yes | Envelopes shares request used to share an envelope with one or more users. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopesSharesResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopesSharesResponse result = check dsesignClient->createEnvelopeShares("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    shares: [{
        customMessage: "string",
        permission: "string"
    }]
});
```

**Sample response:**

```json
{
  "shares": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subject": "string",
      "createdTimestamp": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeShares</summary>

<div>

Removes one or more shares from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopesSharesRequest</code> | Yes | Envelopes shares request used to remove one or more shares from an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeShares("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    shares: [{
        customMessage: "string",
        permission: "string"
    }]
});
```

</div>
</details>

<details>
<summary>getEnvelopeShare</summary>

<div>

Retrieves a single envelope share.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `shareId` | <code>string</code> | Yes | The ID of the envelope share. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopesShareResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopesShareResponse result = check dsesignClient->getEnvelopeShare("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "senderInfo": {
    "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name",
    "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subject": "string",
  "createdTimestamp": "string",
  "modifiedTimestamp": "string",
  "permission": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeShare</summary>

<div>

Updates the permissions of a single envelope share.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `shareId` | <code>string</code> | Yes | The ID of the envelope share to update. |
| `payload` | <code>EnvelopesSharePermissionRequest</code> | Yes | Envelopes share permission request used to update the permissions of a single envelope share. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopesShareResponse|error`

**Sample code:**

```ballerina
dsesign:EnvelopesShareResponse result = check dsesignClient->updateEnvelopeShare("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    customMessage: "string",
    permission: "string"
});
```

**Sample response:**

```json
{
  "senderInfo": {
    "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name",
    "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "subject": "string",
  "createdTimestamp": "string",
  "modifiedTimestamp": "string",
  "permission": "string"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeShare</summary>

<div>

Removes a single share from an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `shareId` | <code>string</code> | Yes | The ID of the envelope share to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeShare("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getTabsBlob</summary>

<div>

Reserved for Docusign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->getTabsBlob("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateTabsBlob</summary>

<div>

Reserved for Docusign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateTabsBlob("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listEnvelopeTemplates</summary>

<div>

Gets templates used in an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | Filters the results by template type. Valid values: * `applied`: Returns the templates applied to an envelope. * `matching`: Returns the [matching templates](https://support.docusign.com/s/document-item?language=en_US&bundleId=jux1643235969954&topicId=far1578456612069.html&_LANG=enus) for an envelope. The default value is `applied`. |

**Returns:** `TemplateInformation|error`

**Sample code:**

```ballerina
dsesign:TemplateInformation result = check dsesignClient->listEnvelopeTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "templates": [
    {
      "applied": "string",
      "name": "Sample name",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addEnvelopeTemplates</summary>

<div>

Adds templates to an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>DocumentTemplateList</code> | Yes | Document template list used to add templates to an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `preserveTemplateRecipient` | <code>string</code> | No | If omitted or set to false (the default), envelope recipients _will be removed_ if the template being applied includes only tabs positioned via anchor text for the recipient, and none of the documents include the anchor text. When **true,** the recipients _will be preserved_ after the template is applied. |

**Returns:** `DocumentTemplateList|error`

**Sample code:**

```ballerina
dsesign:DocumentTemplateList result = check dsesignClient->addEnvelopeTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentTemplates: [{
        documentEndPage: "string",
        documentStartPage: "string",
        documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentTemplates": [
    {
      "documentEndPage": "string",
      "documentStartPage": "string",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEnvelopeCorrectView</summary>

<div>

Returns a URL to the envelope correction UI. Use after an envelope has been sent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeViewRequest</code> | Yes | Envelope view request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeViews|error`

**Sample code:**

```ballerina
dsesign:EnvelopeViews result = check dsesignClient->createEnvelopeCorrectView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        showHeaderActions: "string",
        sendButtonAction: "string",
        startingScreen: "string"
    },
    returnUrl: "https://example.com/resource",
    viewAccess: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeCorrectView</summary>

<div>

Revokes the correction view URL to the Envelope UI.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>CorrectViewRequest</code> | Yes | Correct view request used to revoke the correction view URL to the Envelope UI. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeCorrectView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    beginOnTagger: "string",
    suppressNavigation: "string",
    viewUrl: "https://example.com/resource",
    returnUrl: "https://example.com/resource"
});
```

</div>
</details>

<details>
<summary>createEnvelopeEditView</summary>

<div>

Returns a URL to the edit view UI. Use before an envelope has been sent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeViewRequest</code> | Yes | Envelope view request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeViews|error`

**Sample code:**

```ballerina
dsesign:EnvelopeViews result = check dsesignClient->createEnvelopeEditView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        showHeaderActions: "string",
        sendButtonAction: "string",
        startingScreen: "string"
    },
    returnUrl: "https://example.com/resource",
    viewAccess: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>createEnvelopeRecipientView</summary>

<div>

Returns a URL to the recipient view UI. For signer recipients, returns the embedded signing view. Can also be used for other recipient types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The ID of the draft envelope or template to preview. |
| `payload` | <code>RecipientViewRequest</code> | Yes | Recipient view request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeViews|error`

**Sample code:**

```ballerina
dsesign:EnvelopeViews result = check dsesignClient->createEnvelopeRecipientView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authenticationInstant: "string",
    clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    securityDomain: "string",
    xFrameOptionsAllowFromUrl: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>createEnvelopeRecipientPreview</summary>

<div>

Creates an envelope recipient preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>RecipientPreviewRequest</code> | Yes | Recipient preview request used to create an envelope recipient preview. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ViewUrl|error`

**Sample code:**

```ballerina
dsesign:ViewUrl result = check dsesignClient->createEnvelopeRecipientPreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authenticationInstant: "string",
    securityDomain: "string",
    assertionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    authenticationMethod: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>createEnvelopeSenderView</summary>

<div>

Returns a URL to the sender view UI. Used before an envelope has been sent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>EnvelopeViewRequest</code> | Yes | Envelope view request for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeViews|error`

**Sample code:**

```ballerina
dsesign:EnvelopeViews result = check dsesignClient->createEnvelopeSenderView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        showHeaderActions: "string",
        sendButtonAction: "string",
        startingScreen: "string"
    },
    returnUrl: "https://example.com/resource",
    viewAccess: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>createEnvelopeSharedView</summary>

<div>

Returns a URL to the shared recipient view UI for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>RecipientViewRequest</code> | Yes | Recipient view request used to return a URL to the shared recipient view UI for an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ViewUrl|error`

**Sample code:**

```ballerina
dsesign:ViewUrl result = check dsesignClient->createEnvelopeSharedView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authenticationInstant: "string",
    clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    securityDomain: "string",
    xFrameOptionsAllowFromUrl: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getEnvelopeWorkflow</summary>

<div>

Returns the workflow definition for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workflow|error`

**Sample code:**

```ballerina
dsesign:Workflow result = check dsesignClient->getEnvelopeWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workflowSteps": [
    {
      "triggeredDate": "2026-01-15T00:00:00",
      "triggerOnItem": "string",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "workflowStatus": "string",
  "currentWorkflowStepId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "scheduledSending": {
    "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "resumeDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeWorkflow</summary>

<div>

Updates the workflow definition for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>Workflow</code> | Yes | Workflow used to update the workflow definition for an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workflow|error`

**Sample code:**

```ballerina
dsesign:Workflow result = check dsesignClient->updateEnvelopeWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    workflowSteps: [{
        triggerOnItem: "string",
        itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        action: "string"
    }],
    workflowStatus: "string",
    currentWorkflowStepId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    scheduledSending: {
        bulkListId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "workflowSteps": [
    {
      "triggeredDate": "2026-01-15T00:00:00",
      "triggerOnItem": "string",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "workflowStatus": "string",
  "currentWorkflowStepId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "scheduledSending": {
    "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "resumeDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeWorkflow</summary>

<div>

Delete the workflow definition for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getEnvelopeScheduledSending</summary>

<div>

Returns the scheduled sending rules for an envelope's workflow definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ScheduledSending|error`

**Sample code:**

```ballerina
dsesign:ScheduledSending result = check dsesignClient->getEnvelopeScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeScheduledSending</summary>

<div>

Updates the scheduled sending rules for an envelope's workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>ScheduledSending</code> | Yes | An object that describes the settings for scheduled sending. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ScheduledSending|error`

**Sample code:**

```ballerina
dsesign:ScheduledSending result = check dsesignClient->updateEnvelopeScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    bulkListId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    rules: [{
        delay: "string",
        resumeDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeScheduledSending</summary>

<div>

Deletes the scheduled sending rules for the envelope's workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>createEnvelopeWorkflowStep</summary>

<div>

Adds a new step to an envelope's workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `payload` | <code>WorkflowStep</code> | Yes | Workflow step used to add a new step to an envelope's workflow. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->createEnvelopeWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    triggerOnItem: "string",
    itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    action: "string"
});
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>getEnvelopeWorkflowStep</summary>

<div>

Returns a specified workflow step for a specified template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->getEnvelopeWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeWorkflowStep</summary>

<div>

Updates the specified workflow step for an envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `payload` | <code>WorkflowStep</code> | Yes | Workflow step used to update the specified workflow step for an envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->updateEnvelopeWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    triggerOnItem: "string",
    itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    action: "string"
});
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeWorkflowStep</summary>

<div>

Deletes a workflow step from an envelope's workflow definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getEnvelopeDelayedRouting</summary>

<div>

Returns the delayed routing rules for an envelope's workflow step definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DelayedRouting|error`

**Sample code:**

```ballerina
dsesign:DelayedRouting result = check dsesignClient->getEnvelopeDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeDelayedRouting</summary>

<div>

Updates the delayed routing rules for an envelope's workflow step definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `payload` | <code>DelayedRouting</code> | Yes | A complex element that specifies the delayed routing settings for the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DelayedRouting|error`

**Sample code:**

```ballerina
dsesign:DelayedRouting result = check dsesignClient->updateEnvelopeDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    rules: [{
        delay: "string",
        resumeDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeDelayedRouting</summary>

<div>

Deletes the delayed routing rules for the specified envelope workflow step.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeId` | <code>string</code> | Yes | The envelope's GUID. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listSharedEnvelopes</summary>

<div>

Lists the envelopes shared with the current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `include` | <code>string</code> | No | A comma-separated list of additional information to include with each shared envelope. |
| `fromDate` | <code>string</code> | No | The start date for a date range in UTC DateTime format. **Note:** If this property is null, no date filtering is applied. |
| `toDate` | <code>string</code> | No | The end of a search date range in UTC DateTime format. When you use this parameter, only templates created up to this date and time are returned. **Note:** If this property is null, the value defaults to the current date. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `orderBy` | <code>string</code> | No | The file attribute to use to sort the results. Valid values are: * `modified` * `name`. |
| `'order` | <code>string</code> | No | The order in which to sort the results. Valid values are: * `asc`: Ascending order. * `desc`: Descending order. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |
| `status` | <code>string</code> | No | The status of the item. |

**Returns:** `EnvelopesInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopesInformation result = check dsesignClient->listSharedEnvelopes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lastQueriedDateTime": "2026-01-15T00:00:00",
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "envelopeTransactionStatuses": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "string"
    }
  ],
  "endPosition": "string",
  "envelopeSearchSource": "string",
  "totalSetSize": "string"
}
```

</div>
</details>

<details>
<summary>listEnvelopeStatuses</summary>

<div>

Gets envelope statuses for a set of envelopes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopeIdsRequest</code> | Yes | Envelope IDs request used to get envelope statuses for a set of envelopes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromToStatus` | <code>string</code> | No | The envelope status that you are checking for. Possible values are: - `Changed` (default) - `Completed` - `Created` - `Declined` - `Deleted` - `Delivered` - `Processing` - `Sent` - `Signed` - `TimedOut` - `Voided` For example, if you specify `Changed`, this method returns a list of envelopes that changed status during the `from_date` to `to_date` time period. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `fromDate` | <code>string</code> | No | The date/time setting that specifies when the request begins checking for status changes for envelopes in the account. This is required unless parameters `envelope_ids` and/or `transaction_Ids` are provided. **Note:** This parameter must be set to a valid `DateTime`, or `envelope_ids` and/or `transaction_ids` must be specified. |
| `toDate` | <code>string</code> | No | Optional date/time setting that specifies the last date/time or envelope status changes in the result set. The default value is the time that you call the method. |
| `userName` | <code>string</code> | No | Limits results to envelopes sent by the account user with this user name. `email` must be given as well, and both `email` and `user_name` must refer to an existing account user. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |
| `block` | <code>string</code> | No | When **true,** removes any results that match one of the provided `transaction_ids`. |
| `envelopeIds` | <code>string</code> | No | The envelope IDs to include in the results. The value of this property can be: * For the `GET` implementation of this method, use a comma-separated list of envelope IDs. * For the `PUT` implementation of this method, use the `request_body` value, and include the envelope IDs in the request body. |
| `transactionIds` | <code>string</code> | No | The transaction IDs to include in the results. Note that transaction IDs are valid for seven days. The value of this property can be: - A list of comma-separated transaction IDs - The special value `request_body`. In this case, this method uses the transaction IDs in the request body. |
| `email` | <code>string</code> | No | The email address of the sender. |
| `acStatus` | <code>string</code> | No | Specifies the Authoritative Copy Status for the envelopes. Valid values: - `Unknown` - `Original` - `Transferred` - `AuthoritativeCopy` - `AuthoritativeCopyExportPending` - `AuthoritativeCopyExported` - `DepositPending` - `Deposited` - `DepositedEO` - `DepositFailed`. |
| `status` | <code>string</code> | No | A comma-separated list of envelope status to search for. Possible values are: - `completed` - `created` - `declined` - `deleted` - `delivered` - `processing` - `sent` - `signed` - `template` - `voided`. |

**Returns:** `EnvelopesInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopesInformation result = check dsesignClient->listEnvelopeStatuses("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transactionIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    envelopeIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "lastQueriedDateTime": "2026-01-15T00:00:00",
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "envelopeTransactionStatuses": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "transactionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "string"
    }
  ],
  "endPosition": "string",
  "envelopeSearchSource": "string",
  "totalSetSize": "string"
}
```

</div>
</details>

<details>
<summary>listEnvelopeTransferRules</summary>

<div>

Gets envelope transfer rules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |

**Returns:** `EnvelopeTransferRuleInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTransferRuleInformation result = check dsesignClient->listEnvelopeTransferRules("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopeTransferRules": [
    {
      "carbonCopyOriginalOwner": "string",
      "envelopeTransferRuleId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "modifiedDate": "2026-01-15T00:00:00"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeTransferRules</summary>

<div>

Changes the status of multiple envelope transfer rules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopeTransferRuleInformation</code> | Yes | Envelope transfer rule information used to change the status of multiple envelope transfer rules. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeTransferRuleInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTransferRuleInformation result = check dsesignClient->updateEnvelopeTransferRules("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endPosition: "string",
    totalSetSize: "string",
    envelopeTransferRules: [{
        carbonCopyOriginalOwner: "string",
        envelopeTransferRuleId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        eventType: "string"
    }],
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopeTransferRules": [
    {
      "carbonCopyOriginalOwner": "string",
      "envelopeTransferRuleId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "modifiedDate": "2026-01-15T00:00:00"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>createEnvelopeTransferRules</summary>

<div>

Creates an envelope transfer rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopeTransferRuleRequest</code> | Yes | Envelope transfer rule request used to create an envelope transfer rule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeTransferRuleInformation|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTransferRuleInformation result = check dsesignClient->createEnvelopeTransferRules("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    toUser: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    carbonCopyOriginalOwner: "string",
    modifiedUser: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    fromGroups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopeTransferRules": [
    {
      "carbonCopyOriginalOwner": "string",
      "envelopeTransferRuleId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "modifiedDate": "2026-01-15T00:00:00"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopeTransferRule</summary>

<div>

Changes the status of an envelope transfer rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeTransferRuleId` | <code>string</code> | Yes | The ID of the envelope transfer rule. The system generates this ID when the rule is first created. |
| `payload` | <code>EnvelopeTransferRule</code> | Yes | Envelope transfer rule used to change the status of an envelope transfer rule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeTransferRule|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTransferRule result = check dsesignClient->updateEnvelopeTransferRule("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    toUser: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    carbonCopyOriginalOwner: "string",
    modifiedUser: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    fromUser: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    }
});
```

**Sample response:**

```json
{
  "toUser": {
    "lastLogin": "string",
    "lastName": "Sample name",
    "userStatus": "string"
  },
  "carbonCopyOriginalOwner": "string",
  "modifiedUser": {
    "lastLogin": "string",
    "lastName": "Sample name",
    "userStatus": "string"
  },
  "fromUser": {
    "lastLogin": "string",
    "lastName": "Sample name",
    "userStatus": "string"
  },
  "envelopeTransferRuleId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "toFolder": {
    "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "hasAccess": "string",
    "type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteEnvelopeTransferRule</summary>

<div>

Deletes an envelope transfer rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `envelopeTransferRuleId` | <code>string</code> | Yes | The ID of the envelope transfer rule. The system generates this ID when the rule is first created. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteEnvelopeTransferRule("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Favorite templates

<details>
<summary>listFavoriteTemplates</summary>

<div>

Retrieves the list of favorite templates for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FavoriteTemplatesInfo|error`

**Sample code:**

```ballerina
dsesign:FavoriteTemplatesInfo result = check dsesignClient->listFavoriteTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "templatesUpdatedCount": 1,
  "errorDetails": {
    "errorCode": "200",
    "message": "string"
  },
  "favoriteTemplates": [
    {
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "favoritedDate": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addFavoriteTemplates</summary>

<div>

Set one or more templates as account favorites.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>FavoriteTemplatesInfo</code> | Yes | Favorite templates info used to set one or more templates as account favorites. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FavoriteTemplatesInfo|error`

**Sample code:**

```ballerina
dsesign:FavoriteTemplatesInfo result = check dsesignClient->addFavoriteTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    errorDetails: {
        errorCode: "200",
        message: "string"
    },
    favoriteTemplates: [{
        templateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        favoritedDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "templatesUpdatedCount": 1,
  "errorDetails": {
    "errorCode": "200",
    "message": "string"
  },
  "favoriteTemplates": [
    {
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "favoritedDate": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>removeFavoriteTemplates</summary>

<div>

Remove one or more templates from the account favorites.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>FavoriteTemplatesInfo</code> | Yes | Favorite templates info used to remove one or more templates from the account favorites. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FavoriteTemplatesInfo|error`

**Sample code:**

```ballerina
dsesign:FavoriteTemplatesInfo result = check dsesignClient->removeFavoriteTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    errorDetails: {
        errorCode: "200",
        message: "string"
    },
    favoriteTemplates: [{
        templateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        favoritedDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "templatesUpdatedCount": 1,
  "errorDetails": {
    "errorCode": "200",
    "message": "string"
  },
  "favoriteTemplates": [
    {
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "favoritedDate": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

#### Folders

<details>
<summary>listFolders</summary>

<div>

Returns a list of the account's folders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. The default value is `0`. |
| `template` | <code>string</code> | No | This parameter is deprecated as of version 2.1. Use `include` instead. |
| `include` | <code>string</code> | No | A comma-separated list of folder types to include in the response. Valid values are: - `envelope_folders`: Returns a list of envelope folders. (Default) - `template_folders`: Returns a list of template folders. - `shared_template_folders`: Returns a list of shared template folders. |
| `includeItems` | <code>string</code> | No | Indicates whether folder items are included in the response. If this parameter is omitted, the default is false. |
| `subFolderDepth` | <code>string</code> | No | If missing or any value other than `-1`, the returned list contains only the top-level folders. A value of `-1` returns the complete folder hierarchy. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `userFilter` | <code>string</code> | No | Narrows down the resulting folder list by the following values: - `all`: Returns all templates owned or shared with the user. (default) - `owned_by_me`: Returns only templates the user owns. - `shared_with_me`: Returns only templates that are shared with the user. |

**Returns:** `FoldersResponse|error`

**Sample code:**

```ballerina
dsesign:FoldersResponse result = check dsesignClient->listFolders("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopes": [
    {
      "recipientSigningUri": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientSigningUriError": "string"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string"
}
```

</div>
</details>

<details>
<summary>listFolderItems</summary>

<div>

Gets information about items in a specified folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `ownerEmail` | <code>string</code> | No | Reserved for Docusign. |
| `startPosition` | <code>string</code> | No | Reserved for Docusign. |
| `includeItems` | <code>string</code> | No | Indicates whether folder items are included in the response. If this parameter is omitted, the default is false. |
| `ownerName` | <code>string</code> | No | Reserved for Docusign. |
| `fromDate` | <code>string</code> | No | Reserved for Docusign. |
| `toDate` | <code>string</code> | No | Reserved for Docusign. |
| `searchText` | <code>string</code> | No | Reserved for Docusign. |
| `status` | <code>string</code> | No | Reserved for Docusign. |

**Returns:** `FolderItemsResponse|error`

**Sample code:**

```ballerina
dsesign:FolderItemsResponse result = check dsesignClient->listFolderItems("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopes": [
    {
      "recipientSigningUri": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientSigningUriError": "string"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string"
}
```

</div>
</details>

<details>
<summary>moveEnvelopesToFolder</summary>

<div>

Moves a set of envelopes from their current folder to another folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `payload` | <code>FoldersRequest</code> | Yes | Folders request used to move a set of envelopes from their current folder to another folder. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FoldersResponse|error`

**Sample code:**

```ballerina
dsesign:FoldersResponse result = check dsesignClient->moveEnvelopesToFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    folders: [{
        parentFolderId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        hasAccess: "string",
        'type: "string"
    }],
    envelopeIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    fromFolderId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "envelopes": [
    {
      "recipientSigningUri": "string",
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientSigningUriError": "string"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string"
}
```

</div>
</details>

#### Groups

<details>
<summary>listGroups</summary>

<div>

Gets information about groups associated with the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `includeUsercount` | <code>string</code> | No | When **true,** every group returned in the response includes a `userCount` property that contains the total number of users in the group. The default is **true.**. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100`. |
| `groupType` | <code>string</code> | No | The type of group to return. Valid values: * `AdminGroup` * `CustomGroup` * `EveryoneGroup`. |
| `searchText` | <code>string</code> | No | Filters the results of a GET request based on the text that you specify. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->listGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>updateGroups</summary>

<div>

Updates the group information for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>GroupInformation</code> | Yes | Group information used to update the group information for a group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->updateGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endPosition: "string",
    groups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }],
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>createGroups</summary>

<div>

Creates one or more groups for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>GroupInformation</code> | Yes | Group information used to create one or more groups for the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->createGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endPosition: "string",
    groups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }],
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteGroups</summary>

<div>

Deletes an existing user group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>GroupInformation</code> | Yes | Group information used to delete an existing user group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->deleteGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endPosition: "string",
    groups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }],
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>listGroupBrands</summary>

<div>

Gets the brand information for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupBrands|error`

**Sample code:**

```ballerina
dsesign:GroupBrands result = check dsesignClient->listGroupBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string",
  "brandOptions": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>addGroupBrands</summary>

<div>

Adds an existing brand to a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group being accessed. |
| `payload` | <code>BrandsRequest</code> | Yes | Brands request used to add an existing brand to a group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupBrands|error`

**Sample code:**

```ballerina
dsesign:GroupBrands result = check dsesignClient->addGroupBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    brands: [{
        brandId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string",
  "brandOptions": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteGroupBrands</summary>

<div>

Deletes brand information from a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group. |
| `payload` | <code>BrandsRequest</code> | Yes | Brands request used to delete brand information from a group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupBrands|error`

**Sample code:**

```ballerina
dsesign:GroupBrands result = check dsesignClient->deleteGroupBrands("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    brands: [{
        brandId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "recipientBrandIdDefault": "string",
  "senderBrandIdDefault": "string",
  "brandOptions": [
    {
      "brandLanguages": [
        "string"
      ],
      "brandName": "Sample name",
      "isSendingDefault": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>listGroupUsers</summary>

<div>

Gets a list of users in a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100`&#60;br&#62; Default: `50`. |

**Returns:** `GroupUsersResponse|error`

**Sample code:**

```ballerina
dsesign:GroupUsersResponse result = check dsesignClient->listGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>addGroupUsers</summary>

<div>

Adds one or more users to an existing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group being accessed. |
| `payload` | <code>UserInfoList</code> | Yes | User info list used to add one or more users to an existing group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
dsesign:UsersResponse result = check dsesignClient->addGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    users: [{
        userStatus: "string",
        accountName: "Sample name",
        ipAddress: "string"
    }]
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteGroupUsers</summary>

<div>

Deletes one or more users from a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `groupId` | <code>string</code> | Yes | The ID of the group being accessed. |
| `payload` | <code>UserInfoList</code> | Yes | User info list used to delete one or more users from a group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
dsesign:UsersResponse result = check dsesignClient->deleteGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    users: [{
        userStatus: "string",
        accountName: "Sample name",
        ipAddress: "string"
    }]
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

#### Identity verification

<details>
<summary>getAccountIdentityVerification</summary>

<div>

Retrieves the Identity Verification workflows available to an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `identityVerificationWorkflowStatus` | <code>string</code> | No | Filters the workflows returned according to status. Valid values: - `active`: Only active workflows are returned. This is the default. - `deactivated`: Only deactivated workflows are returned. - `all`: All workflows are returned. |

**Returns:** `AccountIdentityVerificationResponse|error`

**Sample code:**

```ballerina
dsesign:AccountIdentityVerificationResponse result = check dsesignClient->getAccountIdentityVerification("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "identityVerification": [
    {
      "ownerType": "string",
      "workflowResourceKey": "string",
      "displayOrder": "string"
    }
  ]
}
```

</div>
</details>

#### Payment gateway accounts

<details>
<summary>listPaymentGatewayAccounts</summary>

<div>

List payment gateway accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaymentGatewayAccountsInfo|error`

**Sample code:**

```ballerina
dsesign:PaymentGatewayAccountsInfo result = check dsesignClient->listPaymentGatewayAccounts("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "paymentGatewayAccounts": [
    {
      "isLegacy": "string",
      "displayName": "Sample name",
      "allowCustomMetadata": false
    }
  ]
}
```

</div>
</details>

#### Permission profiles

<details>
<summary>listPermissionProfiles</summary>

<div>

Gets a list of permission profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list of additional properties to return in the response. Valid values are: - `user_count`: The total number of users associated with the permission profile. - `closed_users`: Includes closed users in the `user_count`. - `account_management`: The account management settings. - `metadata`: Metadata indicating whether the properties associated with the account permission profile are editable. Example: `user_count,closed_users`. |

**Returns:** `PermissionProfileInformation|error`

**Sample code:**

```ballerina
dsesign:PermissionProfileInformation result = check dsesignClient->listPermissionProfiles("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "permissionProfiles": [
    {
      "userCount": "string",
      "modifiedByUsername": "Sample name",
      "modifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPermissionProfile</summary>

<div>

Creates a new permission profile for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>PermissionProfile</code> | Yes | Permission profile used to create a new permission profile for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list of additional properties to return in the response. The only valid value for this request is `metadata`, which returns metadata indicating whether the properties associated with the account permission profile are editable. |

**Returns:** `PermissionProfile|error`

**Sample code:**

```ballerina
dsesign:PermissionProfile result = check dsesignClient->createPermissionProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        allowAutoTagging: "string",
        allowedDocumentTemplateLibraryAccess: "string",
        canCreateTransaction: "string"
    },
    userCount: "string",
    modifiedByUsername: "Sample name",
    modifiedDateTime: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "settings": {
    "allowAutoTagging": "string",
    "allowedDocumentTemplateLibraryAccess": "string",
    "canCreateTransaction": "string"
  },
  "userCount": "string",
  "modifiedByUsername": "Sample name",
  "modifiedDateTime": "2026-01-15T00:00:00",
  "permissionProfileId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "permissionProfileName": "import.csv"
}
```

</div>
</details>

<details>
<summary>getPermissionProfile</summary>

<div>

Returns a permission profile for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `permissionProfileId` | <code>string</code> | Yes | The ID of the permission profile. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list of additional properties to return in the response. The only valid value for this request is `metadata`, which returns metadata indicating whether the properties associated with the account permission profile are editable. |

**Returns:** `PermissionProfile|error`

**Sample code:**

```ballerina
dsesign:PermissionProfile result = check dsesignClient->getPermissionProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "settings": {
    "allowAutoTagging": "string",
    "allowedDocumentTemplateLibraryAccess": "string",
    "canCreateTransaction": "string"
  },
  "userCount": "string",
  "modifiedByUsername": "Sample name",
  "modifiedDateTime": "2026-01-15T00:00:00",
  "permissionProfileId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "permissionProfileName": "import.csv"
}
```

</div>
</details>

<details>
<summary>updatePermissionProfile</summary>

<div>

Updates a permission profile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `permissionProfileId` | <code>string</code> | Yes | The ID of the permission profile. |
| `payload` | <code>PermissionProfile</code> | Yes | Permission profile used to update a permission profile. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list of additional properties to return in the response. The only valid value for this request is `metadata`, which returns metadata indicating whether the properties associated with the account permission profile are editable. |

**Returns:** `PermissionProfile|error`

**Sample code:**

```ballerina
dsesign:PermissionProfile result = check dsesignClient->updatePermissionProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        allowAutoTagging: "string",
        allowedDocumentTemplateLibraryAccess: "string",
        canCreateTransaction: "string"
    },
    userCount: "string",
    modifiedByUsername: "Sample name",
    modifiedDateTime: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "settings": {
    "allowAutoTagging": "string",
    "allowedDocumentTemplateLibraryAccess": "string",
    "canCreateTransaction": "string"
  },
  "userCount": "string",
  "modifiedByUsername": "Sample name",
  "modifiedDateTime": "2026-01-15T00:00:00",
  "permissionProfileId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "permissionProfileName": "import.csv"
}
```

</div>
</details>

<details>
<summary>deletePermissionProfile</summary>

<div>

Deletes a permission profile from an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `permissionProfileId` | <code>string</code> | Yes | The ID of the permission profile. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `moveUsersTo` | <code>string</code> | No | The ID of the permission profile to move the deleted profile's users to. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deletePermissionProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Powerforms

<details>
<summary>listPowerForms</summary>

<div>

Returns a list of PowerForms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `fromDate` | <code>string</code> | No | The start date for a date range. **Note:** If no value is provided, no date filtering is applied. |
| `searchFields` | <code>string</code> | No | A comma-separated list of additional properties to include in a search. - `sender`: Include sender name and email in the search. - `recipients`: Include recipient names and emails in the search. - `envelope`: Include envelope information in the search. |
| `toDate` | <code>string</code> | No | The end date for a date range. **Note:** If no value is provided, this property defaults to the current date. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `orderBy` | <code>string</code> | No | The file attribute to use to sort the results. Valid values are: - `sender` - `auth` - `used` - `remaining` - `lastused` - `status` - `type` - `templatename` - `created`. |
| `'order` | <code>string</code> | No | The order in which to sort the results. Valid values are: * `asc`: Ascending order. * `desc`: Descending order. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |

**Returns:** `PowerFormsResponse|error`

**Sample code:**

```ballerina
dsesign:PowerFormsResponse result = check dsesignClient->listPowerForms("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": 1,
  "totalSetSize": 1,
  "resultSetSize": 1,
  "startPosition": 1,
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>createPowerForm</summary>

<div>

Creates a new PowerForm.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>PowerForm</code> | Yes | Information about any PowerForms that are included in the envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PowerForm|error`

**Sample code:**

```ballerina
dsesign:PowerForm result = check dsesignClient->createPowerForm("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    instructions: "string",
    limitUseIntervalUnits: "string",
    emailBody: "user@example.com",
    createdDateTime: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "instructions": "string",
  "limitUseIntervalUnits": "string",
  "emailBody": "user@example.com",
  "createdDateTime": "2026-01-15T00:00:00",
  "limitUseInterval": "string",
  "isActive": "string"
}
```

</div>
</details>

<details>
<summary>deletePowerForms</summary>

<div>

Deletes one or more PowerForms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>PowerFormsRequest</code> | Yes | Power forms request used to delete one or more PowerForms. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PowerFormsResponse|error`

**Sample code:**

```ballerina
dsesign:PowerFormsResponse result = check dsesignClient->deletePowerForms("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    powerForms: [{
        instructions: "string",
        limitUseIntervalUnits: "string",
        emailBody: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "endPosition": 1,
  "totalSetSize": 1,
  "resultSetSize": 1,
  "startPosition": 1,
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>getPowerForm</summary>

<div>

Returns a single PowerForm.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `powerFormId` | <code>string</code> | Yes | The ID of the PowerForm. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PowerForm|error`

**Sample code:**

```ballerina
dsesign:PowerForm result = check dsesignClient->getPowerForm("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "instructions": "string",
  "limitUseIntervalUnits": "string",
  "emailBody": "user@example.com",
  "createdDateTime": "2026-01-15T00:00:00",
  "limitUseInterval": "string",
  "isActive": "string"
}
```

</div>
</details>

<details>
<summary>updatePowerForm</summary>

<div>

Updates an existing PowerForm.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `powerFormId` | <code>string</code> | Yes | The ID of the PowerForm. |
| `payload` | <code>PowerForm</code> | Yes | Information about any PowerForms that are included in the envelope. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PowerForm|error`

**Sample code:**

```ballerina
dsesign:PowerForm result = check dsesignClient->updatePowerForm("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    instructions: "string",
    limitUseIntervalUnits: "string",
    emailBody: "user@example.com",
    createdDateTime: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "instructions": "string",
  "limitUseIntervalUnits": "string",
  "emailBody": "user@example.com",
  "createdDateTime": "2026-01-15T00:00:00",
  "limitUseInterval": "string",
  "isActive": "string"
}
```

</div>
</details>

<details>
<summary>deletePowerForm</summary>

<div>

Deletes a PowerForm.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `powerFormId` | <code>string</code> | Yes | The ID of the PowerForm. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deletePowerForm("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getPowerFormFormData</summary>

<div>

Returns the data that users entered in a PowerForm.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `powerFormId` | <code>string</code> | Yes | The ID of the PowerForm. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fromDate` | <code>string</code> | No | The start date for a date range in UTC DateTime format. **Note:** If this property is null, no date filtering is applied. |
| `toDate` | <code>string</code> | No | The end date of a date range in UTC DateTime format. The default value is `UtcNow`. |
| `dataLayout` | <code>string</code> | No | The layout in which to return the PowerForm data. For each of the following layouts, set the `Accept` header to the corresponding value. Valid values are: - `Native` (Set `Accept` header to `application/json`) - `Csv_Classic` (Set `Accept` header to `application/csv`) - `Csv_One_Envelope_Per_Line` (Set `Accept` header to `text/csv`) - `Xml_Classic` (Set `Accept` header to `application/xml`). |

**Returns:** `PowerFormsFormDataResponse|error`

**Sample code:**

```ballerina
dsesign:PowerFormsFormDataResponse result = check dsesignClient->getPowerFormFormData("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "envelopes": [
    {
      "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listPowerFormSenders</summary>

<div>

Gets PowerForm senders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |

**Returns:** `PowerFormSendersResponse|error`

**Sample code:**

```ballerina
dsesign:PowerFormSendersResponse result = check dsesignClient->listPowerFormSenders("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": 1,
  "powerFormSenders": [
    {
      "userStatus": "string",
      "accountName": "Sample name",
      "ipAddress": "string"
    }
  ],
  "totalSetSize": 1,
  "resultSetSize": 1,
  "startPosition": 1,
  "nextUri": "string"
}
```

</div>
</details>

#### Recipient names

<details>
<summary>listRecipientNames</summary>

<div>

Gets the recipient names associated with an email address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `email` | <code>string</code> | No | (Required) The email address for which you want to retrieve recipient names. |

**Returns:** `RecipientNamesResponse|error`

**Sample code:**

```ballerina
dsesign:RecipientNamesResponse result = check dsesignClient->listRecipientNames("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reservedRecipientEmail": "user@example.com",
  "multipleUsers": "string",
  "recipientNames": [
    "string"
  ]
}
```

</div>
</details>

#### Seals

<details>
<summary>listSealProviders</summary>

<div>

Returns available seals for specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSealProviders|error`

**Sample code:**

```ballerina
dsesign:AccountSealProviders result = check dsesignClient->listSealProviders("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "seals": [
    {
      "sealName": "Sample name",
      "sealDisplayName": "Sample name"
    }
  ]
}
```

</div>
</details>

#### Search folders

<details>
<summary>getSearchFolderContents</summary>

<div>

**Deprecated.** Deprecated. Use Envelopes: listStatusChanges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `searchFolderId` | <code>string</code> | Yes | Specifies the envelope group that is searched by the request. These are logical groupings, not actual folder names. Valid values are: drafts, awaiting_my_signature, completed, out_for_signature. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `all` | <code>string</code> | No | Specifies that all envelopes that match the criteria are returned. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `fromDate` | <code>string</code> | No | Specifies the start of the date range to return. If no value is provided, the default search is the previous 30 days. |
| `toDate` | <code>string</code> | No | Specifies the end of the date range to return. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100`. |
| `includeRecipients` | <code>string</code> | No | When **true,** the recipient information is returned in the response. |
| `orderBy` | <code>string</code> | No | Specifies the property used to sort the list. Valid values are: `action_required`, `created`, `completed`, `sent`, `signer_list`, `status`, or `subject`. |
| `'order` | <code>string</code> | No | Specifies the order in which the list is returned. Valid values are: `asc` for ascending order, and `desc` for descending order. |

**Returns:** `FolderItemResponse|error`

**Sample code:**

```ballerina
dsesign:FolderItemResponse result = check dsesignClient->getSearchFolderContents("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "folderItems": [
    {
      "expireDateTime": "2026-01-15T00:00:00",
      "lastModifiedDateTime": "2026-01-15T00:00:00",
      "senderCompany": "string"
    }
  ],
  "totalRows": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

#### Settings

<details>
<summary>getAccountSettings</summary>

<div>

Gets account settings information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:AccountSettingsInformation result = check dsesignClient->getAccountSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "captureVoiceRecordingMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "enableDSigIDCheckInPersonForQESPens": "string",
  "advancedCorrectMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "suppressCertificateEnforcementMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "allowAccountMemberNameChange": "string",
  "allowScheduledSending": "string"
}
```

</div>
</details>

<details>
<summary>updateAccountSettings</summary>

<div>

Updates the account settings for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>AccountSettingsInformation</code> | Yes | Account settings information used to update the account settings for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateAccountSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    captureVoiceRecordingMetadata: {
        is21CFRPart11: "string",
        rights: "string",
        options: ["string"]
    },
    enableDSigIDCheckInPersonForQESPens: "string",
    advancedCorrectMetadata: {
        is21CFRPart11: "string",
        rights: "string",
        options: ["string"]
    },
    suppressCertificateEnforcementMetadata: {
        is21CFRPart11: "string",
        rights: "string",
        options: ["string"]
    }
});
```

</div>
</details>

<details>
<summary>listBccEmailArchives</summary>

<div>

Gets the BCC email archive configurations for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |

**Returns:** `BccEmailArchiveList|error`

**Sample code:**

```ballerina
dsesign:BccEmailArchiveList result = check dsesignClient->listBccEmailArchives("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "bccEmailArchives": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created": "string",
      "emailNotificationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>createBccEmailArchive</summary>

<div>

Creates a BCC email archive configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>BccEmailArchive</code> | Yes | Boolean that specifies whether BCC for Email Archive is enabled for the account. BCC for Email Archive allows you to set up an archive email address so that a BCC copy of an envelope is sent only to that address. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BccEmailArchive|error`

**Sample code:**

```ballerina
dsesign:BccEmailArchive result = check dsesignClient->createBccEmailArchive("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    createdBy: {
        userStatus: "string",
        accountName: "Sample name",
        ipAddress: "string"
    },
    created: "string",
    emailNotificationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdBy": {
    "userStatus": "string",
    "accountName": "Sample name",
    "ipAddress": "string"
  },
  "created": "string",
  "emailNotificationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "modified": "string",
  "bccEmailArchiveId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listBccEmailArchiveHistory</summary>

<div>

Gets a BCC email archive configuration and its history.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bccEmailArchiveId` | <code>string</code> | Yes | The ID of the BCC email archive configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of items to skip. |

**Returns:** `BccEmailArchiveHistoryList|error`

**Sample code:**

```ballerina
dsesign:BccEmailArchiveHistoryList result = check dsesignClient->listBccEmailArchiveHistory("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "bccEmailArchiveHistory": [
    {
      "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "action": "string",
      "modified": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteBccEmailArchive</summary>

<div>

Deletes a BCC email archive configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `bccEmailArchiveId` | <code>string</code> | Yes | The ID of the BCC email archive configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteBccEmailArchive("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getENoteConfiguration</summary>

<div>

Returns the configuration information for the eNote eOriginal integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ENoteConfiguration|error`

**Sample code:**

```ballerina
dsesign:ENoteConfiguration result = check dsesignClient->getENoteConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "connectConfigured": "string",
  "password": "string",
  "apiKey": "string",
  "organization": "string",
  "eNoteConfigured": "string",
  "userName": "Sample name"
}
```

</div>
</details>

<details>
<summary>updateENoteConfiguration</summary>

<div>

Updates configuration information for the eNote eOriginal integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ENoteConfiguration</code> | Yes | E note configuration used to update configuration information for the eNote eOriginal integration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ENoteConfiguration|error`

**Sample code:**

```ballerina
dsesign:ENoteConfiguration result = check dsesignClient->updateENoteConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    connectConfigured: "string",
    password: "string",
    apiKey: "string",
    organization: "string"
});
```

**Sample response:**

```json
{
  "connectConfigured": "string",
  "password": "string",
  "apiKey": "string",
  "organization": "string",
  "eNoteConfigured": "string",
  "userName": "Sample name"
}
```

</div>
</details>

<details>
<summary>deleteENoteConfiguration</summary>

<div>

Deletes configuration information for the eNote eOriginal integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteENoteConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getEnvelopePurgeConfiguration</summary>

<div>

Gets the envelope purge configuration for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopePurgeConfiguration|error`

**Sample code:**

```ballerina
dsesign:EnvelopePurgeConfiguration result = check dsesignClient->getEnvelopePurgeConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "redactPII": "string",
  "removeTabsAndEnvelopeAttachments": "string",
  "retentionDays": "string",
  "purgeEnvelopes": "string"
}
```

</div>
</details>

<details>
<summary>updateEnvelopePurgeConfiguration</summary>

<div>

Sets the envelope purge configuration for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopePurgeConfiguration</code> | Yes | Envelope purge configuration used to set the envelope purge configuration for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopePurgeConfiguration|error`

**Sample code:**

```ballerina
dsesign:EnvelopePurgeConfiguration result = check dsesignClient->updateEnvelopePurgeConfiguration("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    redactPII: "string",
    removeTabsAndEnvelopeAttachments: "string",
    retentionDays: "string",
    purgeEnvelopes: "string"
});
```

**Sample response:**

```json
{
  "redactPII": "string",
  "removeTabsAndEnvelopeAttachments": "string",
  "retentionDays": "string",
  "purgeEnvelopes": "string"
}
```

</div>
</details>

<details>
<summary>getNotificationDefaults</summary>

<div>

Gets envelope notification defaults.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotificationDefaults|error`

**Sample code:**

```ballerina
dsesign:NotificationDefaults result = check dsesignClient->getNotificationDefaults("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>updateNotificationDefaults</summary>

<div>

Updates envelope notification default settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>NotificationDefaults</code> | Yes | Notification defaults used to update envelope notification default settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotificationDefaults|error`

**Sample code:**

```ballerina
dsesign:NotificationDefaults result = check dsesignClient->updateNotificationDefaults("3fa85f64-5717-4562-b3fc-2c963f66afa6", {});
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>getAccountPasswordRules</summary>

<div>

Gets the password rules for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountPasswordRules|error`

**Sample code:**

```ballerina
dsesign:AccountPasswordRules result = check dsesignClient->getAccountPasswordRules("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "minimumPasswordLength": "string",
  "minimumPasswordLengthMetadata": {
    "maximumLength": "string",
    "minimumLength": "string"
  },
  "questionsRequiredMetadata": {
    "maximumQuestions": "string",
    "minimumQuestions": "string"
  },
  "passwordIncludeDigitOrSpecialCharacter": "string",
  "lockoutDurationType": "string",
  "passwordStrengthType": "string"
}
```

</div>
</details>

<details>
<summary>updateAccountPasswordRules</summary>

<div>

Updates the password rules for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>AccountPasswordRules</code> | Yes | Account password rules used to update the password rules for an account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountPasswordRules|error`

**Sample code:**

```ballerina
dsesign:AccountPasswordRules result = check dsesignClient->updateAccountPasswordRules("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    minimumPasswordLength: "string",
    minimumPasswordLengthMetadata: {
        maximumLength: "string",
        minimumLength: "string"
    },
    questionsRequiredMetadata: {
        maximumQuestions: "string",
        minimumQuestions: "string"
    },
    passwordIncludeDigitOrSpecialCharacter: "string"
});
```

**Sample response:**

```json
{
  "minimumPasswordLength": "string",
  "minimumPasswordLengthMetadata": {
    "maximumLength": "string",
    "minimumLength": "string"
  },
  "questionsRequiredMetadata": {
    "maximumQuestions": "string",
    "minimumQuestions": "string"
  },
  "passwordIncludeDigitOrSpecialCharacter": "string",
  "lockoutDurationType": "string",
  "passwordStrengthType": "string"
}
```

</div>
</details>

<details>
<summary>getTabSettings</summary>

<div>

Returns tab settings list for specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TabAccountSettings|error`

**Sample code:**

```ballerina
dsesign:TabAccountSettings result = check dsesignClient->getTabSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "allowTabOrder": "string",
  "firstLastEmailTabsEnabled": "user@example.com",
  "approveDeclineTabsEnabled": "string",
  "senderToChangeTabAssignmentsMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "uriTabsEnabled": "string",
  "listTabsEnabled": "string"
}
```

</div>
</details>

<details>
<summary>updateTabSettings</summary>

<div>

Modifies tab settings for specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>TabAccountSettings</code> | Yes | Account-wide tab settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TabAccountSettings|error`

**Sample code:**

```ballerina
dsesign:TabAccountSettings result = check dsesignClient->updateTabSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    allowTabOrder: "string",
    firstLastEmailTabsEnabled: "user@example.com",
    approveDeclineTabsEnabled: "string",
    senderToChangeTabAssignmentsMetadata: {
        is21CFRPart11: "string",
        rights: "string",
        options: ["string"]
    }
});
```

**Sample response:**

```json
{
  "allowTabOrder": "string",
  "firstLastEmailTabsEnabled": "user@example.com",
  "approveDeclineTabsEnabled": "string",
  "senderToChangeTabAssignmentsMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "uriTabsEnabled": "string",
  "listTabsEnabled": "string"
}
```

</div>
</details>

#### Shared access

<details>
<summary>getSharedAccess</summary>

<div>

Reserved: Gets the shared item status for one or more users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `shared` | <code>string</code> | No | A comma-separated list of sharing filters that specifies which users appear in the response. - `not_shared`: The response lists users who do not share items of `item_type` with the current user. - `shared_to`: The response lists users in `user_list` who are sharing items to current user. - `shared_from`: The response lists users in `user_list` who are sharing items from the current user. - `shared_to_and_from`: The response lists users in `user_list` who are sharing items to and from the current user. If the current user does not have administrative privileges, only the `shared_to` option is valid. |
| `itemType` | <code>string</code> | No | Specifies the type of shared item being requested. Valid values: - `envelopes`: Get information about envelope sharing between users. - `templates`: Get information about template sharing among users and groups. - `folders`: Get information about folder sharing among users and groups. |
| `userIds` | <code>string</code> | No | A comma-separated list of user IDs for whom the shared item information is being requested. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Default: `1000`. |
| `envelopesNotSharedUserStatus` | <code>string</code> | No | This query parameter works in conjunction with `user_ids`. When you specify one of the following user statuses, the query limits the results to only users that match the specified status: - `ActivationRequired`: Membership Activation required - `ActivationSent`: Membership activation sent to user - `Active`: User Membership is active - `Closed`: User Membership is closed - `Disabled`: User Membership is disabled. |
| `folderIds` | <code>string</code> | No | A comma-separated list of folder IDs for which to return shared item information. If `item_type` is set to `folders`, at least one folder ID is required. |
| `searchText` | <code>string</code> | No | Filter user names based on the specified string. The wild-card '*' (asterisk) can be used in the string. |

**Returns:** `AccountSharedAccess|error`

**Sample code:**

```ballerina
dsesign:AccountSharedAccess result = check dsesignClient->getSharedAccess("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>updateSharedAccess</summary>

<div>

Reserved: Sets the shared access information for users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>AccountSharedAccess</code> | Yes | Account shared access used to set the shared access information for users. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `preserveExistingSharedAccess` | <code>string</code> | No | When **true,** preserve the existing shared access settings. |
| `itemType` | <code>string</code> | No | Specifies the type of shared item being set: - `envelopes`: Set envelope sharing between users. - `templates`: Set information about template sharing among users and groups. - `folders`: Get information about folder sharing among users and groups. |
| `userIds` | <code>string</code> | No | A comma-separated list of IDs for users whose shared item access is being set. |

**Returns:** `AccountSharedAccess|error`

**Sample code:**

```ballerina
dsesign:AccountSharedAccess result = check dsesignClient->updateSharedAccess("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    endPosition: "string",
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

#### Signature Providers

<details>
<summary>listSignatureProviders</summary>

<div>

Gets the available signature providers for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSignatureProviders|error`

**Sample code:**

```ballerina
dsesign:AccountSignatureProviders result = check dsesignClient->listSignatureProviders("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "signatureProviders": [
    {
      "signatureProviderName": "Sample name",
      "isRequired": "string",
      "signatureProviderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

#### Signatures

<details>
<summary>listAccountSignatures</summary>

<div>

Returns a list of stamps available in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `stampName` | <code>string</code> | No | The name associated with the stamps to return. This value can be a Japanese surname (up to 5 characters) or a purchase order ID. |
| `stampFormat` | <code>string</code> | No | The format of the stamp to return. Valid values: - `NameDateHanko` - `NameHanko` - `PlaceholderHanko`. |
| `stampType` | <code>string</code> | No | The type of the stamps to return. Valid values: - `name_stamp` - `stamp` - `signature`. |

**Returns:** `AccountSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:AccountSignaturesInformation result = check dsesignClient->listAccountSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "accountSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateAccountSignatures</summary>

<div>

Updates an account stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>AccountSignaturesInformation</code> | Yes | Account signatures information used to update an account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:AccountSignaturesInformation result = check dsesignClient->updateAccountSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountSignatures: [{
        nrdsLastName: "Sample name",
        signature150ImageId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        lastModifiedDateTime: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "accountSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createAccountSignatures</summary>

<div>

Adds or updates one or more account stamps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>AccountSignaturesInformation</code> | Yes | Account signatures information used to add or updates one or more account stamps. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `decodeOnly` | <code>string</code> | No | When **true**, only decodes the supplied signature data without saving it. |

**Returns:** `AccountSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:AccountSignaturesInformation result = check dsesignClient->createAccountSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountSignatures: [{
        nrdsLastName: "Sample name",
        signature150ImageId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        lastModifiedDateTime: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "accountSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getAccountSignature</summary>

<div>

Returns information about the specified stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSignature|error`

**Sample code:**

```ballerina
dsesign:AccountSignature result = check dsesignClient->getAccountSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateAccountSignature</summary>

<div>

Updates an account stamp by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `payload` | <code>AccountSignatureDefinition</code> | Yes | Account signature definition used to update an account stamp by ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `closeExistingSignature` | <code>string</code> | No | When **true,** closes the current signature. |

**Returns:** `AccountSignature|error`

**Sample code:**

```ballerina
dsesign:AccountSignature result = check dsesignClient->updateAccountSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    nrdsLastName: "Sample name",
    nrdsId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    phoneticName: "Sample name",
    signatureGroups: [{
        groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        rights: "string"
    }]
});
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteAccountSignature</summary>

<div>

Deletes an account stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteAccountSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getAccountSignatureImage</summary>

<div>

Returns the image for an account stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeChrome` | <code>string</code> | No | When **true,** the chrome (or frame containing the added line and identifier) is included with the signature image. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getAccountSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateAccountSignatureImage</summary>

<div>

Sets a signature image, initials, or stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `transparentPng` | <code>string</code> | No | When **true**, stores the uploaded signature image as a transparent PNG. |

**Returns:** `AccountSignature|error`

**Sample code:**

```ballerina
dsesign:AccountSignature result = check dsesignClient->updateAccountSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteAccountSignatureImage</summary>

<div>

Deletes the image for a stamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountSignature|error`

**Sample code:**

```ballerina
dsesign:AccountSignature result = check dsesignClient->deleteAccountSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

#### Signing groups

<details>
<summary>listSigningGroups</summary>

<div>

Gets a list of the Signing Groups in an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeUsers` | <code>string</code> | No | When **true,** the response includes the signing group members. |
| `groupType` | <code>string</code> | No | Filters by the type of signing group. Valid values: * `sharedSigningGroup` * `privateSigningGroup` * `systemSigningGroup`. |

**Returns:** `SigningGroupInformation|error`

**Sample code:**

```ballerina
dsesign:SigningGroupInformation result = check dsesignClient->listSigningGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "groups": [
    {
      "groupEmail": "user@example.com",
      "groupName": "Sample name",
      "groupType": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateSigningGroups</summary>

<div>

Updates signing group names.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>SigningGroupInformation</code> | Yes | Signing group information used to update signing group names. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupInformation|error`

**Sample code:**

```ballerina
dsesign:SigningGroupInformation result = check dsesignClient->updateSigningGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    groups: [{
        groupEmail: "user@example.com",
        groupName: "Sample name",
        groupType: "string"
    }]
});
```

**Sample response:**

```json
{
  "groups": [
    {
      "groupEmail": "user@example.com",
      "groupName": "Sample name",
      "groupType": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createSigningGroups</summary>

<div>

Creates a signing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>SigningGroupInformation</code> | Yes | Signing group information used to create a signing group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupInformation|error`

**Sample code:**

```ballerina
dsesign:SigningGroupInformation result = check dsesignClient->createSigningGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    groups: [{
        groupEmail: "user@example.com",
        groupName: "Sample name",
        groupType: "string"
    }]
});
```

**Sample response:**

```json
{
  "groups": [
    {
      "groupEmail": "user@example.com",
      "groupName": "Sample name",
      "groupType": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteSigningGroups</summary>

<div>

Deletes one or more signing groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>SigningGroupInformation</code> | Yes | Signing group information used to delete one or more signing groups. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupInformation|error`

**Sample code:**

```ballerina
dsesign:SigningGroupInformation result = check dsesignClient->deleteSigningGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    groups: [{
        groupEmail: "user@example.com",
        groupName: "Sample name",
        groupType: "string"
    }]
});
```

**Sample response:**

```json
{
  "groups": [
    {
      "groupEmail": "user@example.com",
      "groupName": "Sample name",
      "groupType": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getSigningGroup</summary>

<div>

Gets information about a signing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signingGroupId` | <code>string</code> | Yes | The ID of the [signing group](https://support.docusign.com/s/document-item?bundleId=gav1643676262430&topicId=zgn1578456447934.html). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroup|error`

**Sample code:**

```ballerina
dsesign:SigningGroup result = check dsesignClient->getSigningGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "groupEmail": "user@example.com",
  "groupName": "Sample name",
  "groupType": "string",
  "createdBy": "string",
  "created": "string",
  "signingGroupId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateSigningGroup</summary>

<div>

Updates a signing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signingGroupId` | <code>string</code> | Yes | The ID of the [signing group](https://support.docusign.com/s/document-item?bundleId=gav1643676262430&topicId=zgn1578456447934.html). |
| `payload` | <code>SigningGroup</code> | Yes | Signing group used to update a signing group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroup|error`

**Sample code:**

```ballerina
dsesign:SigningGroup result = check dsesignClient->updateSigningGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    groupEmail: "user@example.com",
    groupName: "Sample name",
    groupType: "string",
    signingGroupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "groupEmail": "user@example.com",
  "groupName": "Sample name",
  "groupType": "string",
  "createdBy": "string",
  "created": "string",
  "signingGroupId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listSigningGroupUsers</summary>

<div>

Gets a list of members in a Signing Group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signingGroupId` | <code>string</code> | Yes | The ID of the [signing group](https://support.docusign.com/s/document-item?bundleId=gav1643676262430&topicId=zgn1578456447934.html). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupUsers|error`

**Sample code:**

```ballerina
dsesign:SigningGroupUsers result = check dsesignClient->listSigningGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "users": [
    {
      "userName": "Sample name",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addSigningGroupUsers</summary>

<div>

Adds members to a signing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signingGroupId` | <code>string</code> | Yes | The ID of the [signing group](https://support.docusign.com/s/document-item?bundleId=gav1643676262430&topicId=zgn1578456447934.html). |
| `payload` | <code>SigningGroupUsers</code> | Yes | A complex type that contains information about users in the signing group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupUsers|error`

**Sample code:**

```ballerina
dsesign:SigningGroupUsers result = check dsesignClient->addSigningGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    users: [{
        userName: "Sample name",
        email: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "users": [
    {
      "userName": "Sample name",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteSigningGroupUsers</summary>

<div>

Deletes one or more members from a signing group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signingGroupId` | <code>string</code> | Yes | The ID of the [signing group](https://support.docusign.com/s/document-item?bundleId=gav1643676262430&topicId=zgn1578456447934.html). |
| `payload` | <code>SigningGroupUsers</code> | Yes | A complex type that contains information about users in the signing group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SigningGroupUsers|error`

**Sample code:**

```ballerina
dsesign:SigningGroupUsers result = check dsesignClient->deleteSigningGroupUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    users: [{
        userName: "Sample name",
        email: "user@example.com"
    }]
});
```

**Sample response:**

```json
{
  "users": [
    {
      "userName": "Sample name",
      "email": "user@example.com"
    }
  ]
}
```

</div>
</details>

#### Supported languages

<details>
<summary>listSupportedLanguages</summary>

<div>

Gets the supported languages for envelope recipients.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SupportedLanguages|error`

**Sample code:**

```ballerina
dsesign:SupportedLanguages result = check dsesignClient->listSupportedLanguages("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "languages": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

#### Tab definitions

<details>
<summary>listCustomTabs</summary>

<div>

Gets a list of all account tabs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `customTabOnly` | <code>string</code> | No | When **true,** only custom tabs are returned in the response. |

**Returns:** `TabMetadataList|error`

**Sample code:**

```ballerina
dsesign:TabMetadataList result = check dsesignClient->listCustomTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tabs": [
    {
      "validationPattern": "string",
      "numericalValue": "string",
      "tabLabel": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomTab</summary>

<div>

Creates a custom tab.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>TabMetadata</code> | Yes | Tab metadata used to create a custom tab. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TabMetadata|error`

**Sample code:**

```ballerina
dsesign:TabMetadata result = check dsesignClient->createCustomTab("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    validationPattern: "string",
    numericalValue: "string",
    tabLabel: "string",
    underline: "string"
});
```

**Sample response:**

```json
{
  "validationPattern": "string",
  "numericalValue": "string",
  "tabLabel": "string",
  "underline": "string",
  "anchorCaseSensitive": "string",
  "validationType": "string"
}
```

</div>
</details>

<details>
<summary>getCustomTab</summary>

<div>

Gets custom tab information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `customTabId` | <code>string</code> | Yes | The Docusign-generated custom tab ID for the custom tab to be applied. This can only be used when adding new tabs for a recipient. When used, the new tab inherits all the custom tab properties. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TabMetadata|error`

**Sample code:**

```ballerina
dsesign:TabMetadata result = check dsesignClient->getCustomTab("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "validationPattern": "string",
  "numericalValue": "string",
  "tabLabel": "string",
  "underline": "string",
  "anchorCaseSensitive": "string",
  "validationType": "string"
}
```

</div>
</details>

<details>
<summary>updateCustomTab</summary>

<div>

Updates custom tab information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `customTabId` | <code>string</code> | Yes | The Docusign-generated custom tab ID for the custom tab to be applied. This can only be used when adding new tabs for a recipient. When used, the new tab inherits all the custom tab properties. |
| `payload` | <code>TabMetadata</code> | Yes | Tab metadata used to update custom tab information. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TabMetadata|error`

**Sample code:**

```ballerina
dsesign:TabMetadata result = check dsesignClient->updateCustomTab("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    validationPattern: "string",
    numericalValue: "string",
    tabLabel: "string",
    underline: "string"
});
```

**Sample response:**

```json
{
  "validationPattern": "string",
  "numericalValue": "string",
  "tabLabel": "string",
  "underline": "string",
  "anchorCaseSensitive": "string",
  "validationType": "string"
}
```

</div>
</details>

<details>
<summary>deleteCustomTab</summary>

<div>

Deletes custom tab information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `customTabId` | <code>string</code> | Yes | The Docusign-generated custom tab ID for the custom tab to be applied. This can only be used when adding new tabs for a recipient. When used, the new tab inherits all the custom tab properties. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteCustomTab("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Templates

<details>
<summary>listTemplates</summary>

<div>

Gets the list of templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `include` | <code>string</code> | No | A comma-separated list of additional template attributes to include in the response. Valid values are: - `powerforms`: Includes details about the PowerForms associated with the templates. - `documents`: Includes information about template documents. - `folders`: Includes information about the folder that holds the template. - `favorite_template_status`: Includes the template `favoritedByMe` property. **Note:** You can mark a template as a favorite only in eSignature v2.1. - `advanced_templates`: Includes information about advanced templates. - `recipients`: Includes information about template recipients. - `custom_fields`: Includes information about template custom fields. - `notifications`: Includes information about the notification settings for templates. |
| `modifiedFromDate` | <code>string</code> | No | Lists templates modified on or after this date. |
| `modifiedToDate` | <code>string</code> | No | Lists templates modified before this date. |
| `fromDate` | <code>string</code> | No | Start of the search date range. Only returns templates created on or after this date/time. If no value is specified, there is no limit on the earliest date created. |
| `searchFields` | <code>string</code> | No | A comma-separated list of additional template properties to search. - `sender`: Include sender name and email in the search. - `recipients`: Include recipient names and emails in the search. - `envelope`: Not used in template searches. |
| `sharedByMe` | <code>string</code> | No | When **true,** the response only includes templates shared by the user. When **false,** the response only returns template not shared by the user. If not specified, templates are returned whether or not they have been shared by the user. |
| `usedToDate` | <code>string</code> | No | End of the search date range. Only returns templates used or edited up to this date/time. If no value is provided, this defaults to the current date. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. **Note:** If the `count` parameter is not used, `listTemplates` has a default limit of 2,000 templates. If the account has more than 2,000 templates, `listTemplates` will return the first 2,000 templates. To retrieve more than 2,000 templates, repeat the API call, specifying `start_position` and `count` to control the number of templates retrieved. |
| `isDeletedTemplateOnly` | <code>string</code> | No | When **true,** retrieves templates that have been permanently deleted. The default is **false.** **Note:** After you delete a template, you can see it in the `Deleted` bin in the UI for 24 hours. After 24 hours, the template is permanently deleted. |
| `templateIds` | <code>string</code> | No | A comma-separated list of template IDs to download. This value is valid only when `is_download` is **true.**. |
| `usedFromDate` | <code>string</code> | No | Start of the search date range. Only returns templates used or edited on or after this date/time. If no value is specified, there is no limit on the earliest date used. |
| `folderIds` | <code>string</code> | No | A comma-separated list of folder ID GUIDs. |
| `userFilter` | <code>string</code> | No | Filters the templates in the response. Valid values are: - `owned_by_me`: Results include only templates owned by the user. - `shared_with_me`: Results include only templates shared with the user. - `all`: Results include all templates owned or shared with the user. |
| `createdToDate` | <code>string</code> | No | Lists templates modified before this date. |
| `linkConfigurationId` | <code>string</code> | No | Filters the templates to those associated with the given link configuration ID. |
| `toDate` | <code>string</code> | No | The end of a search date range in UTC DateTime format. When you use this parameter, only templates created up to this date and time are returned. **Note:** If this property is null, the value defaults to the current date. |
| `folderTypes` | <code>string</code> | No | The type of folder to return templates for. Possible values are: - `templates`: Templates in the **My Templates** folder. Templates in the **Shared Templates** and **All Template** folders (if the request ID from and Admin) are excluded. - `templates_root`: Templates in the root level of the **My Templates** folder, but not in an actual folder. Note that the **My Templates** folder is not a real folder. - `recylebin`: Templates that have been deleted. |
| `userId` | <code>string</code> | No | The ID of the user. |
| `isDownload` | <code>string</code> | No | When **true,** downloads the templates listed in `template_ids` as a collection of JSON definitions in a single zip file. The `Content-Disposition` header is set in the response. The value of the header provides the filename of the file. The default is **false.** **Note:** This parameter only works when you specify a list of templates in the `template_ids` parameter. |
| `orderBy` | <code>string</code> | No | Specifies how the search results are listed. Valid values are: - `name`: template name - `modified`: date/time template was last modified - `used`: date/time the template was last used. |
| `createdFromDate` | <code>string</code> | No | Lists templates created on or after this date. |
| `'order` | <code>string</code> | No | Specifies the sort order of the search results. Valid values are: - `asc`: Ascending (A to Z) - `desc`: Descending (Z to A). |
| `searchText` | <code>string</code> | No | The text to use to search the names of templates. Limit: 48 characters. |

**Returns:** `EnvelopeTemplateResults|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTemplateResults result = check dsesignClient->listTemplates("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "envelopeTemplates": [
    {
      "expireDateTime": "2026-01-15T00:00:00",
      "voidedReason": "string",
      "envelopeIdStamping": "string"
    }
  ],
  "folders": [
    {
      "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hasAccess": "string",
      "type": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string"
}
```

</div>
</details>

<details>
<summary>updateTemplatesAutoMatch</summary>

<div>

Updates the auto-match setting for multiple templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>TemplateAutoMatchList</code> | Yes | Template auto match list used to update the auto-match setting for multiple templates. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateAutoMatchList|error`

**Sample code:**

```ballerina
dsesign:TemplateAutoMatchList result = check dsesignClient->updateTemplatesAutoMatch("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    templates: [{
        autoMatch: "string",
        templateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "templates": [
    {
      "autoMatch": "string",
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplate</summary>

<div>

Creates one or more templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | (Required) The external account number (int) or account ID GUID. |
| `payload` | <code>EnvelopeTemplate</code> | Yes | Envelope template used to create one or more templates. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateSummary|error`

**Sample code:**

```ballerina
dsesign:TemplateSummary result = check dsesignClient->createTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeIdStamping: "string",
    notificationUri: "string"
});
```

**Sample response:**

```json
{
  "applied": "string",
  "templateMatch": {
    "documentEndPage": "string",
    "matchPercentage": "string",
    "documentStartPage": "string"
  },
  "name": "Sample name",
  "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "documentName": "Sample name",
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getTemplate</summary>

<div>

Gets a specific template associated with a specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string</code> | No | A comma-separated list of additional template attributes to include in the response. Valid values are: - `powerforms`: Includes information about PowerForms. - `tabs`: Includes information about tabs. - `documents`: Includes information about documents. - `favorite_template_status`: : Includes the template `favoritedByMe` property in the response. **Note:** You can mark a template as a favorite only in eSignature v2.1. |

**Returns:** `EnvelopeTemplate|error`

**Sample code:**

```ballerina
dsesign:EnvelopeTemplate result = check dsesignClient->getTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "expireDateTime": "2026-01-15T00:00:00",
  "voidedReason": "string",
  "envelopeIdStamping": "string",
  "notificationUri": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "initialSentDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateTemplate</summary>

<div>

Updates an existing template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>EnvelopeTemplate</code> | Yes | Envelope template used to update an existing template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateUpdateSummary|error`

**Sample code:**

```ballerina
dsesign:TemplateUpdateSummary result = check dsesignClient->updateTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeIdStamping: "string",
    notificationUri: "string"
});
```

**Sample response:**

```json
{
  "textCustomFieldUpdateResults": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "recipientUpdateResults": [
    {
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "combined": "string"
    }
  ],
  "envelopeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lockInformation": {
    "lockedUntilDateTime": "2026-01-15T00:00:00",
    "useScratchPad": "string",
    "lockToken": "string"
  },
  "purgeState": "string",
  "bulkEnvelopeStatus": {
    "queued": "string",
    "failed": "string",
    "batchId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>shareTemplateWithGroup</summary>

<div>

Shares a template with a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `templatePart` | <code>string</code> | Yes | Currently, the only defined part is **groups.**. |
| `payload` | <code>GroupInformation</code> | Yes | Group information used to share a template with a group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->shareTemplateWithGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    endPosition: "string",
    groups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }],
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>unshareTemplateWithGroup</summary>

<div>

Removes a member group's sharing permissions for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `templatePart` | <code>string</code> | Yes | Currently, the only defined part is **groups.**. |
| `payload` | <code>GroupInformation</code> | Yes | Group information used to remove a member group's sharing permissions for a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GroupInformation|error`

**Sample code:**

```ballerina
dsesign:GroupInformation result = check dsesignClient->unshareTemplateWithGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    endPosition: "string",
    groups: [{
        accessType: "string",
        isManagedByScim: false,
        groupName: "Sample name"
    }],
    totalSetSize: "string",
    resultSetSize: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "groups": [
    {
      "accessType": "string",
      "isManagedByScim": false,
      "groupName": "Sample name"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>listTemplateCustomFields</summary>

<div>

Gets the custom document fields from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFields|error`

**Sample code:**

```ballerina
dsesign:CustomFields result = check dsesignClient->listTemplateCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateCustomFields</summary>

<div>

Updates envelope custom fields in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateCustomFields</code> | Yes | Template custom fields used to update envelope custom fields in a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFields|error`

**Sample code:**

```ballerina
dsesign:CustomFields result = check dsesignClient->updateTemplateCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateCustomFields</summary>

<div>

Creates custom document fields in an existing template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateCustomFields</code> | Yes | Template custom fields used to create custom document fields in an existing template document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFields|error`

**Sample code:**

```ballerina
dsesign:CustomFields result = check dsesignClient->createTemplateCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateCustomFields</summary>

<div>

Deletes envelope custom fields in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateCustomFields</code> | Yes | Template custom fields used to delete envelope custom fields in a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomFields|error`

**Sample code:**

```ballerina
dsesign:CustomFields result = check dsesignClient->deleteTemplateCustomFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    textCustomFields: [{
        name: "Sample name",
        show: "string",
        configurationType: "string"
    }],
    listCustomFields: [{
        listItems: ["string"],
        name: "Sample name",
        show: "string"
    }]
});
```

**Sample response:**

```json
{
  "textCustomFields": [
    {
      "name": "Sample name",
      "show": "string",
      "configurationType": "string"
    }
  ],
  "listCustomFields": [
    {
      "listItems": [
        "string"
      ],
      "name": "Sample name",
      "show": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateDocuments</summary>

<div>

Gets a list of documents associated with a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAgreementType` | <code>string</code> | No | When **true**, includes the agreement type of each document in the response. |
| `includeIsEdited` | <code>string</code> | No | When **true**, indicates for each document whether it has been edited. |
| `includeTabs` | <code>string</code> | No | Reserved for Docusign. |

**Returns:** `TemplateDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentsResult result = check dsesignClient->listTemplateDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "templateDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>addTemplateDocuments</summary>

<div>

Adds documents to a template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to add documents to a template document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentsResult result = check dsesignClient->addTemplateDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "templateDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteTemplateDocuments</summary>

<div>

Deletes documents from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to delete documents from a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDocumentsResult|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentsResult result = check dsesignClient->deleteTemplateDocuments("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "templateDocuments": [
    {
      "agreementType": "string",
      "templateLocked": "string",
      "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getTemplateDocument</summary>

<div>

Gets PDF documents from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `encrypt` | <code>string</code> | No | When **true,** the PDF bytes returned in the response are encrypted for all the key managers configured on your Docusign account. You can decrypt the documents by using the Key Manager DecryptDocument API method. For more information about Key Manager, see the Docusign Security Appliance Installation Guide that your organization received from Docusign. |
| `fileType` | <code>string</code> | No | The file type in which to return the template document. |
| `showChanges` | <code>string</code> | No | When **true,** any document fields that a recipient changed are highlighted in yellow in the returned PDF document, and optional signatures or initials are outlined in red. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getTemplateDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateTemplateDocument</summary>

<div>

Updates a template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>EnvelopeDefinition</code> | Yes | Envelope definition used to update a template document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `isEnvelopeDefinition` | <code>string</code> | No | When **true**, the request body is treated as an envelope definition. |

**Returns:** `EnvelopeDocument|error`

**Sample code:**

```ballerina
dsesign:EnvelopeDocument result = check dsesignClient->updateTemplateDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expireDateTime: "2026-01-15T00:00:00",
    voidedReason: "string",
    envelopeAttachments: [{
        accessControl: "string",
        data: "string",
        attachmentType: "string"
    }],
    envelopeIdStamping: "string"
});
```

**Sample response:**

```json
{
  "agreementType": "string",
  "templateLocked": "string",
  "documentTemplateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "isExternallyAvailable": "string",
  "agreementTypeSource": "string",
  "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listTemplateDocumentFields</summary>

<div>

Gets the custom document fields for a an existing template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentFieldsInformation|error`

**Sample code:**

```ballerina
dsesign:DocumentFieldsInformation result = check dsesignClient->listTemplateDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateDocumentFields</summary>

<div>

Updates existing custom document fields in an existing template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>DocumentFieldsInformation</code> | Yes | Document fields information for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentFieldsInformation|error`

**Sample code:**

```ballerina
dsesign:DocumentFieldsInformation result = check dsesignClient->updateTemplateDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateDocumentFields</summary>

<div>

Creates custom document fields in an existing template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>DocumentFieldsInformation</code> | Yes | Document fields information used to create custom document fields in an existing template document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentFieldsInformation|error`

**Sample code:**

```ballerina
dsesign:DocumentFieldsInformation result = check dsesignClient->createTemplateDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateDocumentFields</summary>

<div>

Deletes custom document fields from an existing template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>DocumentFieldsInformation</code> | Yes | Document fields information for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentFieldsInformation|error`

**Sample code:**

```ballerina
dsesign:DocumentFieldsInformation result = check dsesignClient->deleteTemplateDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentFields: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "documentFields": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateDocumentHtmlDefinitions</summary>

<div>

Gets the Original HTML Definition used to generate the Responsive HTML for a given document in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitionOriginals|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitionOriginals result = check dsesignClient->listTemplateDocumentHtmlDefinitions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    {
      "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTemplatePageImages</summary>

<div>

Returns document page images based on input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | (Required) The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | (Required) The ID of the document. |
| `templateId` | <code>string</code> | Yes | (Required) The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `maxWidth` | <code>string</code> | No | Sets the maximum width of the returned images in pixels. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `nocache` | <code>string</code> | No | When **true,** using cache is disabled and image information is retrieved from a database. **True** is the default value. |
| `showChanges` | <code>string</code> | No | When **true,** changes display in the user interface. |
| `maxHeight` | <code>string</code> | No | Sets the maximum height of the returned images in pixels. |
| `dpi` | <code>string</code> | No | The number of dots per inch (DPI) for the resulting images. Valid values are 1-310 DPI. The default value is 94. |

**Returns:** `PageImages|error`

**Sample code:**

```ballerina
dsesign:PageImages result = check dsesignClient->listTemplatePageImages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "pages": [
    {
      "sequence": "string",
      "width": "string",
      "imageBytes": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>deleteTemplatePage</summary>

<div>

Deletes a page from a document in an template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>PageRequest</code> | Yes | Page request used to delete a page from a document in an template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteTemplatePage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    rotate: "string",
    password: "string"
});
```

</div>
</details>

<details>
<summary>getTemplatePageImage</summary>

<div>

Gets a page image from a template for display.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `maxWidth` | <code>string</code> | No | Sets the maximum width of the returned images in pixels. |
| `showChanges` | <code>string</code> | No | When **true**, highlights changes made to the page in the returned image. |
| `maxHeight` | <code>string</code> | No | Sets the maximum height of the returned images in pixels. |
| `dpi` | <code>string</code> | No | The number of dots per inch (DPI) for the resulting images. Valid values are 1-310 DPI. The default value is 94. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check dsesignClient->getTemplatePageImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>rotateTemplatePageImage</summary>

<div>

Rotates page image from a template for display.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>PageRequest</code> | Yes | Page request used to rotate page image from a template for display. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->rotateTemplatePageImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    rotate: "string",
    password: "string"
});
```

</div>
</details>

<details>
<summary>listTemplatePageTabs</summary>

<div>

Returns tabs on the specified page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `pageNumber` | <code>string</code> | Yes | The page number being accessed. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDocumentTabs|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentTabs result = check dsesignClient->listTemplatePageTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "INV-0001", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateDocResponsivePreview</summary>

<div>

Creates a preview of the responsive version of a template document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>DocumentHtmlDefinition</code> | Yes | Document HTML definition used to create a preview of the responsive version of a template document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitions|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitions result = check dsesignClient->createTemplateDocResponsivePreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    headerLabel: "string",
    displayOrder: "string",
    documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    maxScreenWidth: "string"
});
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateDocumentTabs</summary>

<div>

Returns tabs on a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `pageNumbers` | <code>string</code> | No | Filters for tabs that occur on the pages that you specify. Enter as a comma-separated list of page Guids. Example: `page_numbers=2,6`. |

**Returns:** `TemplateDocumentTabs|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentTabs result = check dsesignClient->listTemplateDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateDocumentTabs</summary>

<div>

Updates the tabs for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to update the tabs for a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->updateTemplateDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateDocumentTabs</summary>

<div>

Adds tabs to a document in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to add tabs to a document in a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->createTemplateDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateDocumentTabs</summary>

<div>

Deletes tabs from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `documentId` | <code>string</code> | Yes | The unique ID of the document within the envelope. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to delete tabs from a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->deleteTemplateDocumentTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateHtmlDefinitions</summary>

<div>

Gets the Original HTML Definition used to generate the Responsive HTML for the template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitionOriginals|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitionOriginals result = check dsesignClient->listTemplateHtmlDefinitions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    {
      "documentIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "documentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTemplateLock</summary>

<div>

Gets template lock information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LockInformation|error`

**Sample code:**

```ballerina
dsesign:LockInformation result = check dsesignClient->getTemplateLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>updateTemplateLock</summary>

<div>

Updates a template lock.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>LockRequest</code> | Yes | Lock request used to update a template lock. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LockInformation|error`

**Sample code:**

```ballerina
dsesign:LockInformation result = check dsesignClient->updateTemplateLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    useScratchPad: "string",
    templatePassword: "string",
    lockType: "string",
    lockDurationInSeconds: "string"
});
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>createTemplateLock</summary>

<div>

Locks a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>LockRequest</code> | Yes | Lock request used to lock a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LockInformation|error`

**Sample code:**

```ballerina
dsesign:LockInformation result = check dsesignClient->createTemplateLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    useScratchPad: "string",
    templatePassword: "string",
    lockType: "string",
    lockDurationInSeconds: "string"
});
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>deleteTemplateLock</summary>

<div>

Deletes a template lock.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>LockRequest</code> | Yes | Lock request used to delete a template lock. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LockInformation|error`

**Sample code:**

```ballerina
dsesign:LockInformation result = check dsesignClient->deleteTemplateLock("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    useScratchPad: "string",
    templatePassword: "string",
    lockType: "string",
    lockDurationInSeconds: "string"
});
```

**Sample response:**

```json
{
  "lockedUntilDateTime": "2026-01-15T00:00:00",
  "useScratchPad": "string",
  "lockToken": "string",
  "lockType": "string",
  "lockDurationInSeconds": "string",
  "lockedByApp": "string"
}
```

</div>
</details>

<details>
<summary>getTemplateNotification</summary>

<div>

Gets template notification information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notification|error`

**Sample code:**

```ballerina
dsesign:Notification result = check dsesignClient->getTemplateNotification("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "expirations": {
    "expireWarn": "string",
    "expireAfter": "string",
    "expireEnabled": "string"
  },
  "reminders": {
    "reminderEnabled": "string",
    "reminderFrequency": "string",
    "smartReminderEnabled": "string"
  },
  "useAccountDefaults": "string"
}
```

</div>
</details>

<details>
<summary>updateTemplateNotification</summary>

<div>

Updates the notification structure for an existing template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateNotificationRequest</code> | Yes | Template notification request used to update the notification structure for an existing template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notification|error`

**Sample code:**

```ballerina
dsesign:Notification result = check dsesignClient->updateTemplateNotification("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    expirations: {
        expireWarn: "string",
        expireAfter: "string",
        expireEnabled: "string"
    },
    reminders: {
        reminderEnabled: "string",
        reminderFrequency: "string",
        smartReminderEnabled: "string"
    },
    password: "string",
    useAccountDefaults: "string"
});
```

**Sample response:**

```json
{
  "expirations": {
    "expireWarn": "string",
    "expireAfter": "string",
    "expireEnabled": "string"
  },
  "reminders": {
    "reminderEnabled": "string",
    "reminderFrequency": "string",
    "smartReminderEnabled": "string"
  },
  "useAccountDefaults": "string"
}
```

</div>
</details>

<details>
<summary>listTemplateRecipients</summary>

<div>

Gets recipient information from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAnchorTabLocations` | <code>string</code> | No | When **true** and `include_tabs` is set to **true,** all tabs with anchor tab properties are included in the response. |
| `includeExtended` | <code>string</code> | No | When **true,** the extended properties are included in the response. |
| `includeTabs` | <code>string</code> | No | When **true,** the tab information associated with the recipient is included in the response. |

**Returns:** `Recipients|error`

**Sample code:**

```ballerina
dsesign:Recipients result = check dsesignClient->listTemplateRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateRecipients</summary>

<div>

Updates recipients in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateRecipients</code> | Yes | Template recipients used to update recipients in a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `resendEnvelope` | <code>string</code> | No | When **true,** resends the envelope to the recipients that you specify in the request body. Use this parameter to resend the envelope to a recipient who deleted the original email notification. **Note:** Correcting an envelope is a different process. Docusign always resends an envelope when you correct it, regardless of the value that you enter here. |

**Returns:** `RecipientsUpdateSummary|error`

**Sample code:**

```ballerina
dsesign:RecipientsUpdateSummary result = check dsesignClient->updateTemplateRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "recipientUpdateResults": [
    {
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "combined": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateRecipients</summary>

<div>

Adds tabs for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateRecipients</code> | Yes | Template recipients used to add tabs for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `resendEnvelope` | <code>string</code> | No | When **true,** resends the envelope to the recipients that you specify in the request body. Use this parameter to resend the envelope to a recipient who deleted the original email notification. **Note:** Correcting an envelope is a different process. Docusign always resends an envelope when you correct it, regardless of the value that you enter here. |

**Returns:** `Recipients|error`

**Sample code:**

```ballerina
dsesign:Recipients result = check dsesignClient->createTemplateRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateRecipients</summary>

<div>

Deletes recipients from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateRecipients</code> | Yes | Template recipients used to delete recipients from a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Recipients|error`

**Sample code:**

```ballerina
dsesign:Recipients result = check dsesignClient->deleteTemplateRecipients("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateRecipient</summary>

<div>

Deletes the specified recipient file from a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateRecipients</code> | Yes | Template recipients used to delete the specified recipient file from a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Recipients|error`

**Sample code:**

```ballerina
dsesign:Recipients result = check dsesignClient->deleteTemplateRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    notaries: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        defaultRecipient: "string"
    }],
    currentRoutingOrder: "string",
    inPersonSigners: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        defaultRecipient: "string",
        signerEmail: "user@example.com"
    }],
    notaryWitnesses: [{
        clientUserId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        isBulkRecipient: "string",
        'type: "string"
    }]
});
```

**Sample response:**

```json
{
  "notaries": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ],
  "currentRoutingOrder": "string",
  "inPersonSigners": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "defaultRecipient": "string",
      "signerEmail": "user@example.com"
    }
  ],
  "notaryWitnesses": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "type": "string"
    }
  ],
  "agents": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "recipientIdGuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "signers": [
    {
      "clientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "isBulkRecipient": "string",
      "defaultRecipient": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getTemplateRecipientVisibility</summary>

<div>

Returns document visibility for a template recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:DocumentVisibilityList result = check dsesignClient->getTemplateRecipientVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateRecipientVisibility</summary>

<div>

Updates document visibility for a template recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateDocumentVisibilityList</code> | Yes | Template document visibility list used to update document visibility for a template recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentVisibilityList result = check dsesignClient->updateTemplateRecipientVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentVisibility: [{
        visible: "string",
        rights: "string",
        recipientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateRecipientTabs</summary>

<div>

Gets the tabs information for a signer or sign-in-person recipient in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeAnchorTabLocations` | <code>string</code> | No | When **true,** all tabs with anchor tab properties are included in the response. The default value is **false.**. |
| `includeMetadata` | <code>string</code> | No | When **true,** the response includes metadata indicating which properties are editable. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->listTemplateRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateRecipientTabs</summary>

<div>

Updates the tabs for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to update the tabs for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->updateTemplateRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateRecipientTabs</summary>

<div>

Adds tabs for a recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to add tabs for a recipient. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->createTemplateRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteTemplateRecipientTabs</summary>

<div>

Deletes the tabs associated with a recipient in a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `recipientId` | <code>string</code> | Yes | A local reference used to map. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateTabs</code> | Yes | Template tabs used to delete the tabs associated with a recipient in a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tabs|error`

**Sample code:**

```ballerina
dsesign:Tabs result = check dsesignClient->deleteTemplateRecipientTabs("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    firstNameTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        underline: "string",
        anchorCaseSensitive: "string"
    }],
    numericalTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        numericalValue: "string",
        underline: "string"
    }],
    initialHereTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }],
    commentThreadTabs: [{
        tabId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        templateLocked: "string",
        anchorTabProcessorVersion: "string"
    }]
});
```

**Sample response:**

```json
{
  "firstNameTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "numericalTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "numericalValue": "string",
      "underline": "string"
    }
  ],
  "initialHereTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "commentThreadTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "templateLocked": "string",
      "anchorTabProcessorVersion": "string"
    }
  ],
  "titleTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ],
  "viewTabs": [
    {
      "tabId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "underline": "string",
      "anchorCaseSensitive": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateRecipientsVisibility</summary>

<div>

Updates document visibility for template recipients.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateDocumentVisibilityList</code> | Yes | Template document visibility list used to update document visibility for template recipients. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDocumentVisibilityList|error`

**Sample code:**

```ballerina
dsesign:TemplateDocumentVisibilityList result = check dsesignClient->updateTemplateRecipientsVisibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    documentVisibility: [{
        visible: "string",
        rights: "string",
        recipientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "documentVisibility": [
    {
      "visible": "string",
      "rights": "string",
      "recipientId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateResponsivePreview</summary>

<div>

Creates a preview of the responsive versions of all of the documents associated with a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>DocumentHtmlDefinition</code> | Yes | Document HTML definition for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentHtmlDefinitions|error`

**Sample code:**

```ballerina
dsesign:DocumentHtmlDefinitions result = check dsesignClient->createTemplateResponsivePreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    headerLabel: "string",
    displayOrder: "string",
    documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    maxScreenWidth: "string"
});
```

**Sample response:**

```json
{
  "htmlDefinitions": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateEditView</summary>

<div>

Gets a URL for a template edit view.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>TemplateViewRequest</code> | Yes | Template view request used to get a URL for a template edit view. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ViewUrl|error`

**Sample code:**

```ballerina
dsesign:ViewUrl result = check dsesignClient->createTemplateEditView("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        showHeaderActions: "string",
        startingScreen: "string",
        showBackButton: "string"
    },
    returnUrl: "https://example.com/resource",
    viewAccess: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>createTemplateRecipientPreview</summary>

<div>

Creates a template recipient preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>RecipientPreviewRequest</code> | Yes | Recipient preview request used to create a template recipient preview. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ViewUrl|error`

**Sample code:**

```ballerina
dsesign:ViewUrl result = check dsesignClient->createTemplateRecipientPreview("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authenticationInstant: "string",
    securityDomain: "string",
    assertionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    authenticationMethod: "string"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getTemplateWorkflow</summary>

<div>

Returns the workflow definition for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workflow|error`

**Sample code:**

```ballerina
dsesign:Workflow result = check dsesignClient->getTemplateWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workflowSteps": [
    {
      "triggeredDate": "2026-01-15T00:00:00",
      "triggerOnItem": "string",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "workflowStatus": "string",
  "currentWorkflowStepId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "scheduledSending": {
    "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "resumeDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateTemplateWorkflow</summary>

<div>

Updates the workflow definition for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>Workflow</code> | Yes | Workflow used to update the workflow definition for a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workflow|error`

**Sample code:**

```ballerina
dsesign:Workflow result = check dsesignClient->updateTemplateWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    workflowSteps: [{
        triggerOnItem: "string",
        itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        action: "string"
    }],
    workflowStatus: "string",
    currentWorkflowStepId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    scheduledSending: {
        bulkListId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "workflowSteps": [
    {
      "triggeredDate": "2026-01-15T00:00:00",
      "triggerOnItem": "string",
      "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "workflowStatus": "string",
  "currentWorkflowStepId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "scheduledSending": {
    "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "resumeDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteTemplateWorkflow</summary>

<div>

Delete the workflow definition for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteTemplateWorkflow("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getTemplateScheduledSending</summary>

<div>

Returns the scheduled sending rules for a template's workflow definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ScheduledSending|error`

**Sample code:**

```ballerina
dsesign:ScheduledSending result = check dsesignClient->getTemplateScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>updateTemplateScheduledSending</summary>

<div>

Updates the scheduled sending rules for a template's workflow definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>ScheduledSending</code> | Yes | An object that describes the settings for scheduled sending. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ScheduledSending|error`

**Sample code:**

```ballerina
dsesign:ScheduledSending result = check dsesignClient->updateTemplateScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    bulkListId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    rules: [{
        delay: "string",
        resumeDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "bulkListId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>deleteTemplateScheduledSending</summary>

<div>

Deletes the scheduled sending rules for the template's workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteTemplateScheduledSending("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>createTemplateWorkflowStep</summary>

<div>

Adds a new step to a template's workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `payload` | <code>WorkflowStep</code> | Yes | Workflow step used to add a new step to a template's workflow. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->createTemplateWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    triggerOnItem: "string",
    itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    action: "string"
});
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>getTemplateWorkflowStep</summary>

<div>

Returns a specified workflow step for a specified envelope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->getTemplateWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateTemplateWorkflowStep</summary>

<div>

Updates a specified workflow step for a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `payload` | <code>WorkflowStep</code> | Yes | Workflow step used to update a specified workflow step for a template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkflowStep|error`

**Sample code:**

```ballerina
dsesign:WorkflowStep result = check dsesignClient->updateTemplateWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    triggerOnItem: "string",
    itemId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    action: "string"
});
```

**Sample response:**

```json
{
  "triggeredDate": "2026-01-15T00:00:00",
  "triggerOnItem": "string",
  "itemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "action": "string",
  "delayedRouting": {
    "resumeDate": "2026-01-15T00:00:00",
    "status": "string"
  },
  "completedDate": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteTemplateWorkflowStep</summary>

<div>

Deletes a workflow step from an template's workflow definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteTemplateWorkflowStep("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getTemplateDelayedRouting</summary>

<div>

Returns the delayed routing rules for a template's workflow step definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DelayedRouting|error`

**Sample code:**

```ballerina
dsesign:DelayedRouting result = check dsesignClient->getTemplateDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>updateTemplateDelayedRouting</summary>

<div>

Updates the delayed routing rules for a template's workflow step.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `payload` | <code>DelayedRouting</code> | Yes | A complex element that specifies the delayed routing settings for the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DelayedRouting|error`

**Sample code:**

```ballerina
dsesign:DelayedRouting result = check dsesignClient->updateTemplateDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    rules: [{
        delay: "string",
        resumeDate: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "rules": [
    {
      "delay": "string",
      "resumeDate": "2026-01-15T00:00:00"
    }
  ],
  "resumeDate": "2026-01-15T00:00:00",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>deleteTemplateDelayedRouting</summary>

<div>

Deletes the delayed routing rules for the specified template workflow step.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `templateId` | <code>string</code> | Yes | The ID of the template. |
| `workflowStepId` | <code>string</code> | Yes | The ID of the workflow step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteTemplateDelayedRouting("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>applyTemplatesAutoMatch</summary>

<div>

Updates the auto-match setting for multiple templates by using the auto-match endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>TemplateAutoMatchList</code> | Yes | Template auto match list for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateAutoMatchList|error`

**Sample code:**

```ballerina
dsesign:TemplateAutoMatchList result = check dsesignClient->applyTemplatesAutoMatch("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    templates: [{
        autoMatch: "string",
        templateId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "templates": [
    {
      "autoMatch": "string",
      "templateId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

#### Unsupported file types

<details>
<summary>listUnsupportedFileTypes</summary>

<div>

Gets a list of unsupported file types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FileTypeList|error`

**Sample code:**

```ballerina
dsesign:FileTypeList result = check dsesignClient->listUnsupportedFileTypes("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "fileTypes": [
    {
      "fileExtension": "string",
      "mimeType": "string"
    }
  ]
}
```

</div>
</details>

#### Users

<details>
<summary>listUsers</summary>

<div>

Retrieves the list of users for the specified account. You can filter the users list to get specific users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | (Required) The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeUsersettingsForCsv` | <code>string</code> | No | When **true,** the response includes the `userSettings` object data in CSV format. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `alternateAdminsOnly` | <code>string</code> | No | When **true,** returns only alternate administrators. These users are not administrators but will be set as such if all administrator memberships are closed. The default value is **false.**. |
| `domainUsersOnly` | <code>string</code> | No | When **true,** return only users in [domains](https://support.docusign.com/s/document-item?rsc_301=&bundleId=rrf1583359212854&topicId=jub1589318086105.html) claimed by your organization. The default value is **false.**. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100`. |
| `userNameSubstring` | <code>string</code> | No | Filters the user records returned by the user name or a sub-string of user name. |
| `loginStatus` | <code>string</code> | No | When **true,** the response includes the login status of each user. |
| `emailSubstring` | <code>string</code> | No | Filters results based on a fragment of an email address. For example, you could enter `gmail.com` to return all users who have Gmail addresses. **Note:** You do not use a wildcard character with this parameter. You can use either this parameter or the `email` parameter, but not both. |
| `includeLicense` | <code>string</code> | No | When **true**, includes license information for each user in the response. |
| `additionalInfo` | <code>string</code> | No | When **true,** the custom settings information is returned for each user in the account. If this parameter is omitted, the default behavior is **false.**. |
| `groupId` | <code>string</code> | No | Filters results based on one or more group IDs. |
| `email` | <code>string</code> | No | Filters results based on the email address associated with the user that you want to return. **Note:** You can use either this parameter or the `email_substring` parameter, but not both. For older accounts, this parameter might return multiple users who are associated with a single email address. |
| `notGroupId` | <code>string</code> | No | Return user records excluding the specified group IDs. |
| `status` | <code>string</code> | No | Filters results by user account status. A comma-separated list of any of the following: * `ActivationRequired` * `ActivationSent` * `Active` * `Closed` * `Disabled`. |

**Returns:** `UserInformationList|error`

**Sample code:**

```ballerina
dsesign:UserInformationList result = check dsesignClient->listUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>updateUsers</summary>

<div>

Changes one or more users in the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>UserInformationList</code> | Yes | User information list used to change one or more users in the specified account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `allowAllLanguages` | <code>string</code> | No | When **true**, allows every supported language to be set for the users. |

**Returns:** `UserInformationList|error`

**Sample code:**

```ballerina
dsesign:UserInformationList result = check dsesignClient->updateUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endPosition: "string",
    totalSetSize: "string",
    resultSetSize: "string",
    startPosition: "string"
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>createUsers</summary>

<div>

Adds new users to the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>NewUsersDefinition</code> | Yes | New users definition used to add new users to the specified account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NewUsersSummary|error`

**Sample code:**

```ballerina
dsesign:NewUsersSummary result = check dsesignClient->createUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    newUsers: [{
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    }]
});
```

**Sample response:**

```json
{
  "newUsers": [
    {
      "userStatus": "string",
      "createdDateTime": "2026-01-15T00:00:00",
      "apiPassword": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>closeUsers</summary>

<div>

Closes one or more users in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>UserInfoList</code> | Yes | User info list used to close one or more users in the account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `delete` | <code>string</code> | No | A list of groups to remove the user from. A comma-separated list of the following: - `Groups` - `PermissionSet` - `SigningGroupsEmail`. |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
dsesign:UsersResponse result = check dsesignClient->closeUsers("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    users: [{
        userStatus: "string",
        accountName: "Sample name",
        ipAddress: "string"
    }]
});
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string",
  "previousUri": "string"
}
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Gets the user information for a specified user using a userId (GUID). To find a user based on their email address, use the list endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLicense` | <code>string</code> | No | When **true**, includes the user's license information in the response. |
| `additionalInfo` | <code>string</code> | No | Setting this parameter has no effect in this operation. |
| `email` | <code>string</code> | No | Setting this parameter has no effect in this operation. |

**Returns:** `UserInformation|error`

**Sample code:**

```ballerina
dsesign:UserInformation result = check dsesignClient->getUser("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "lastLogin": "string",
  "lastName": "Sample name",
  "userStatus": "string",
  "jobTitle": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "title": "string"
}
```

</div>
</details>

<details>
<summary>updateUser</summary>

<div>

Updates user information for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserInformation</code> | Yes | User information used to update user information for the specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `allowAllLanguages` | <code>string</code> | No | When **true**, allows every supported language to be set for the user. |

**Returns:** `UserInformation|error`

**Sample code:**

```ballerina
dsesign:UserInformation result = check dsesignClient->updateUser("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    lastLogin: "string",
    lastName: "Sample name",
    userStatus: "string",
    jobTitle: "string"
});
```

**Sample response:**

```json
{
  "lastLogin": "string",
  "lastName": "Sample name",
  "userStatus": "string",
  "jobTitle": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "title": "string"
}
```

</div>
</details>

<details>
<summary>createUserAuthorization</summary>

<div>

Creates a user authorization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `payload` | <code>UserAuthorizationCreateRequest</code> | Yes | User authorization create request used to create a user authorization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserAuthorization|error`

**Sample code:**

```ballerina
dsesign:UserAuthorization result = check dsesignClient->createUserAuthorization("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    taskType: "string",
    endDate: "2026-01-15T00:00:00",
    permission: "string",
    agentUser: {
        accountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        name: "Sample name",
        userId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "taskType": "string",
  "createdBy": "string",
  "endDate": "2026-01-15T00:00:00",
  "created": "string",
  "authorizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "modified": "string"
}
```

</div>
</details>

<details>
<summary>getUserAuthorization</summary>

<div>

Returns the user authorization for a given authorization ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `authorizationId` | <code>string</code> | Yes | The ID of the user authorization. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserAuthorization|error`

**Sample code:**

```ballerina
dsesign:UserAuthorization result = check dsesignClient->getUserAuthorization("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "taskType": "string",
  "createdBy": "string",
  "endDate": "2026-01-15T00:00:00",
  "created": "string",
  "authorizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "modified": "string"
}
```

</div>
</details>

<details>
<summary>updateUserAuthorization</summary>

<div>

Updates the start or end date for a user authorization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `authorizationId` | <code>string</code> | Yes | The ID of the user authorization. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `payload` | <code>UserAuthorizationUpdateRequest</code> | Yes | User authorization update request used to update the start or end date for a user authorization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserAuthorization|error`

**Sample code:**

```ballerina
dsesign:UserAuthorization result = check dsesignClient->updateUserAuthorization("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    endDate: "2026-01-15T00:00:00",
    startDate: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "taskType": "string",
  "createdBy": "string",
  "endDate": "2026-01-15T00:00:00",
  "created": "string",
  "authorizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "modified": "string"
}
```

</div>
</details>

<details>
<summary>deleteUserAuthorization</summary>

<div>

Deletes the user authorization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `authorizationId` | <code>string</code> | Yes | The ID of the user authorization. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteUserAuthorization("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listPrincipalUserAuthorizations</summary>

<div>

Returns the authorizations for which the specified user is the principal user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `emailSubstring` | <code>string</code> | No | Filters returned user records by full email address or a substring of email address. |
| `taskSource` | <code>string</code> | No | Filters the authorizations by the source of the delegated task. |
| `activeOnly` | <code>string</code> | No | When **true,** return only active authorizations. The default value is **true.**. |
| `permissions` | <code>string</code> | No | Filters results by authorization permission. Valid values: * `Send` * `Manage` * `Sign`. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `includeClosedUsers` | <code>string</code> | No | When **true,** returns active and scheduled authorizations of closed users. The default value is **true.** This value is only applied when `active_only` is **false.**. |
| `taskType` | <code>string</code> | No | Filters the authorizations by the type of the delegated task. |
| `userNameSubstring` | <code>string</code> | No | Filters results based on a full or partial user name. **Note:** When you enter a partial user name, you do not use a wildcard character. |

**Returns:** `UserAuthorizations|error`

**Sample code:**

```ballerina
dsesign:UserAuthorizations result = check dsesignClient->listPrincipalUserAuthorizations("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "authorizations": [
    {
      "taskType": "string",
      "createdBy": "string",
      "endDate": "2026-01-15T00:00:00"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>upsertUserAuthorizations</summary>

<div>

Create or update multiple user authorizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `payload` | <code>UserAuthorizationsRequest</code> | Yes | User authorizations request used to create or update multiple user authorizations. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserAuthorizationsResponse|error`

**Sample code:**

```ballerina
dsesign:UserAuthorizationsResponse result = check dsesignClient->upsertUserAuthorizations("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authorizations: [{
        taskType: "string",
        endDate: "2026-01-15T00:00:00",
        authorizationId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "results": [
    {
      "success": "string",
      "errorMessage": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteUserAuthorizations</summary>

<div>

Delete multiple user authorizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the principal user. |
| `payload` | <code>UserAuthorizationsDeleteRequest</code> | Yes | User authorizations delete request used to delete multiple user authorizations. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserAuthorizationsDeleteResponse|error`

**Sample code:**

```ballerina
dsesign:UserAuthorizationsDeleteResponse result = check dsesignClient->deleteUserAuthorizations("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    authorizations: ["string"]
});
```

**Sample response:**

```json
{
  "results": [
    {
      "success": "string",
      "authorizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "errorMessage": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listAgentUserAuthorizations</summary>

<div>

Returns the authorizations for which the specified user is the agent user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The user who is acting as the agent. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `emailSubstring` | <code>string</code> | No | Filters returned user records by full email address or a substring of email address. |
| `taskSource` | <code>string</code> | No | Filters the authorizations by the source of the delegated task. |
| `activeOnly` | <code>string</code> | No | When **true,** only active users are returned. The default value is **false.**. |
| `permissions` | <code>string</code> | No | Filters the returned authorizations by permission level. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `includeClosedUsers` | <code>string</code> | No | When **true,** returns active and scheduled authorizations of closed users. The default value is **true.** This value is only applied when `active_only` is **false.**. |
| `taskType` | <code>string</code> | No | Filters the authorizations by the type of the delegated task. |
| `userNameSubstring` | <code>string</code> | No | Filters results based on a full or partial user name. **Note:** When you enter a partial user name, you do not use a wildcard character. |

**Returns:** `UserAuthorizations|error`

**Sample code:**

```ballerina
dsesign:UserAuthorizations result = check dsesignClient->listAgentUserAuthorizations("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "authorizations": [
    {
      "taskType": "string",
      "createdBy": "string",
      "endDate": "2026-01-15T00:00:00"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>listCloudStorageProviders</summary>

<div>

Get the Cloud Storage Provider configuration for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redirectUrl` | <code>string</code> | No | The URL the user is redirected to after the cloud storage provider authenticates the user. Using this will append the redirectUrl to the authenticationUrl. The redirectUrl is restricted to URLs in the docusign.com or docusign.net domains. |

**Returns:** `CloudStorageProviders|error`

**Sample code:**

```ballerina
dsesign:CloudStorageProviders result = check dsesignClient->listCloudStorageProviders("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "storageProviders": [
    {
      "redirectUrl": "https://example.com/resource",
      "service": "string",
      "authenticationUrl": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCloudStorageProvider</summary>

<div>

Configures the redirect URL information for one or more cloud storage providers for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>CloudStorageProviders</code> | Yes | Cloud storage providers for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CloudStorageProviders|error`

**Sample code:**

```ballerina
dsesign:CloudStorageProviders result = check dsesignClient->createCloudStorageProvider("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    storageProviders: [{
        redirectUrl: "https://example.com/resource",
        'service: "string",
        authenticationUrl: "https://example.com/resource"
    }]
});
```

**Sample response:**

```json
{
  "storageProviders": [
    {
      "redirectUrl": "https://example.com/resource",
      "service": "string",
      "authenticationUrl": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteCloudStorageProviders</summary>

<div>

Deletes the user authentication information for one or more cloud storage providers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>CloudStorageProviders</code> | Yes | Cloud storage providers for this request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CloudStorageProviders|error`

**Sample code:**

```ballerina
dsesign:CloudStorageProviders result = check dsesignClient->deleteCloudStorageProviders("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    storageProviders: [{
        redirectUrl: "https://example.com/resource",
        'service: "string",
        authenticationUrl: "https://example.com/resource"
    }]
});
```

**Sample response:**

```json
{
  "storageProviders": [
    {
      "redirectUrl": "https://example.com/resource",
      "service": "string",
      "authenticationUrl": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCloudStorageProvider</summary>

<div>

Gets the specified Cloud Storage Provider configuration for the User.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `serviceId` | <code>string</code> | Yes | The ID of the service to access. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redirectUrl` | <code>string</code> | No | The URL the user is redirected to after the cloud storage provider authenticates the user. Using this will append the redirectUrl to the authenticationUrl. The redirectUrl is restricted to URLs in the docusign.com or docusign.net domains. |

**Returns:** `CloudStorageProviders|error`

**Sample code:**

```ballerina
dsesign:CloudStorageProviders result = check dsesignClient->getCloudStorageProvider("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "storageProviders": [
    {
      "redirectUrl": "https://example.com/resource",
      "service": "string",
      "authenticationUrl": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteCloudStorageProvider</summary>

<div>

Deletes the user authentication information for the specified cloud storage provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `serviceId` | <code>string</code> | Yes | The ID of the service to access. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CloudStorageProviders|error`

**Sample code:**

```ballerina
dsesign:CloudStorageProviders result = check dsesignClient->deleteCloudStorageProvider("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "storageProviders": [
    {
      "redirectUrl": "https://example.com/resource",
      "service": "string",
      "authenticationUrl": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCloudStorageItems</summary>

<div>

Retrieves a list of all the items in a specified folder from the specified cloud storage provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `serviceId` | <code>string</code> | Yes | The ID of the service to access. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `cloudStorageFolderPath` | <code>string</code> | No | A comma separated list of folder IDs included in the request. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Default: `25`. |
| `orderBy` | <code>string</code> | No | The file attribute to use to sort the results. Valid values are: * `modified` * `name`. |
| `'order` | <code>string</code> | No | The order in which to sort the results. Valid values are: * `asc`: Ascending order. * `desc`: Descending order. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |

**Returns:** `ExternalFolder|error`

**Sample code:**

```ballerina
dsesign:ExternalFolder result = check dsesignClient->listCloudStorageItems("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "name": "Sample name",
  "totalSetSize": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "skyDriveSkipToken": "string",
  "items": [
    {
      "date": "2026-01-15T00:00:00",
      "hasCompositeTemplate": "string",
      "img": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCloudStorageFolder</summary>

<div>

Gets a list of items from a cloud storage provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `serviceId` | <code>string</code> | Yes | The ID of the service to access. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `cloudStorageFolderPath` | <code>string</code> | No | The file path to a cloud storage folder. |
| `skyDriveSkipToken` | <code>string</code> | No | A OneDrive paging token used to retrieve the next page of results. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Default: `25`. |
| `orderBy` | <code>string</code> | No | The file attribute to use to sort the results. Valid values are: * `modified` * `name`. |
| `cloudStorageFolderidPlain` | <code>string</code> | No | A plain-text folder ID that you can use as an alternative to the existing folder id. This property is mainly used for rooms. Enter multiple folder IDs as a comma-separated list. |
| `'order` | <code>string</code> | No | The order in which to sort the results. Valid values are: * `asc`: Ascending order. * `desc`: Descending order. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |

**Returns:** `ExternalFolder|error`

**Sample code:**

```ballerina
dsesign:ExternalFolder result = check dsesignClient->getCloudStorageFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "name": "Sample name",
  "totalSetSize": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "skyDriveSkipToken": "string",
  "items": [
    {
      "date": "2026-01-15T00:00:00",
      "hasCompositeTemplate": "string",
      "img": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCustomSettings</summary>

<div>

Retrieves the custom user settings for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:CustomSettingsInformation result = check dsesignClient->getCustomSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "customSettings": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateCustomSettings</summary>

<div>

Adds or updates custom user settings for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>CustomSettingsInformation</code> | Yes | Custom settings information used to add or updates custom user settings for the specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:CustomSettingsInformation result = check dsesignClient->updateCustomSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    customSettings: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "customSettings": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteCustomSettings</summary>

<div>

Deletes custom user settings for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>CustomSettingsInformation</code> | Yes | Custom settings information used to delete custom user settings for a specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:CustomSettingsInformation result = check dsesignClient->deleteCustomSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    customSettings: [{
        name: "Sample name",
        originalValue: "string",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "customSettings": [
    {
      "name": "Sample name",
      "originalValue": "string",
      "value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getUserProfile</summary>

<div>

Retrieves the user profile for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserProfile|error`

**Sample code:**

```ballerina
dsesign:UserProfile result = check dsesignClient->getUserProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "address": {
    "country": "string",
    "stateOrProvince": "string",
    "address2": "string"
  },
  "authenticationMethods": [
    {
      "lastTimestamp": "string",
      "authenticationType": "string",
      "totalCount": "string"
    }
  ],
  "companyName": "Sample name",
  "displayPersonalInfo": "string",
  "displayOrganizationInfo": "string",
  "displayUsageHistory": "string"
}
```

</div>
</details>

<details>
<summary>updateUserProfile</summary>

<div>

Updates the user profile information for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserProfile</code> | Yes | User profile used to update the user profile information for the specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateUserProfile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    address: {
        country: "string",
        stateOrProvince: "string",
        address2: "string"
    },
    authenticationMethods: [{
        lastTimestamp: "string",
        authenticationType: "string",
        totalCount: "string"
    }],
    companyName: "Sample name",
    displayPersonalInfo: "string"
});
```

</div>
</details>

<details>
<summary>getUserProfileImage</summary>

<div>

Retrieves the user profile image for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `encoding` | <code>string</code> | No | Reserved for Docusign. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getUserProfileImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateUserProfileImage</summary>

<div>

Updates the user profile image for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateUserProfileImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>deleteUserProfileImage</summary>

<div>

Deletes the user profile image for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteUserProfileImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getUserSettings</summary>

<div>

Gets the user account settings for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:UserSettingsInformation result = check dsesignClient->getUserSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "allowAutoTagging": "string",
  "allowedDocumentTemplateLibraryAccess": "string",
  "canCreateTransaction": "string",
  "modifiedDateMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "canDeleteDocumentsInTransactionMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  },
  "templateAutoMatchingMetadata": {
    "is21CFRPart11": "string",
    "rights": "string",
    "options": [
      "string"
    ]
  }
}
```

</div>
</details>

<details>
<summary>updateUserSettings</summary>

<div>

Updates the user account settings for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserSettingsInformation</code> | Yes | User settings information used to update the user account settings for a specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `allowAllLanguages` | <code>string</code> | No | When **true**, allows every supported language to be set for the user. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->updateUserSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    allowAutoTagging: "string",
    allowedDocumentTemplateLibraryAccess: "string",
    canCreateTransaction: "string",
    modifiedDateMetadata: {
        is21CFRPart11: "string",
        rights: "string",
        options: ["string"]
    }
});
```

</div>
</details>

<details>
<summary>listUserSignatures</summary>

<div>

Retrieves a list of signature definitions for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `stampType` | <code>string</code> | No | The type of stamps to return. Valid values are: - `signature`: Returns information about signature images only. This is the default value. - `stamp`: Returns information about eHanko and custom stamps only. - null. |

**Returns:** `UserSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:UserSignaturesInformation result = check dsesignClient->listUserSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "userSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateUserSignatures</summary>

<div>

Adds/updates a user signature.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserSignaturesInformation</code> | Yes | User signatures information used to adds/update a user signature. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:UserSignaturesInformation result = check dsesignClient->updateUserSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    userSignatures: [{
        nrdsLastName: "Sample name",
        signature150ImageId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        lastModifiedDateTime: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "userSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserSignatures</summary>

<div>

Adds user Signature and initials images to a Signature.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserSignaturesInformation</code> | Yes | User signatures information used to add user Signature and initials images to a Signature. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSignaturesInformation|error`

**Sample code:**

```ballerina
dsesign:UserSignaturesInformation result = check dsesignClient->createUserSignatures("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    userSignatures: [{
        nrdsLastName: "Sample name",
        signature150ImageId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        lastModifiedDateTime: "2026-01-15T00:00:00"
    }]
});
```

**Sample response:**

```json
{
  "userSignatures": [
    {
      "nrdsLastName": "Sample name",
      "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "lastModifiedDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getUserSignature</summary>

<div>

Gets the user signature information for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSignature|error`

**Sample code:**

```ballerina
dsesign:UserSignature result = check dsesignClient->getUserSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>updateUserSignature</summary>

<div>

Updates the user signature for a specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `payload` | <code>UserSignatureDefinition</code> | Yes | User signature definition used to update the user signature for a specified user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `closeExistingSignature` | <code>string</code> | No | When **true,** closes the current signature. |

**Returns:** `UserSignature|error`

**Sample code:**

```ballerina
dsesign:UserSignature result = check dsesignClient->updateUserSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    nrdsLastName: "Sample name",
    nrdsId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    phoneticName: "Sample name",
    signatureType: "string"
});
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteUserSignature</summary>

<div>

Removes removes signature information for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteUserSignature("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getUserSignatureImage</summary>

<div>

Retrieves the user initials image or the user signature image for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeChrome` | <code>string</code> | No | When **true,** the chrome (or frame containing the added line and identifier) is included with the signature image. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check dsesignClient->getUserSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>updateUserSignatureImage</summary>

<div>

Updates the user signature image or user initials image for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `request` | <code>http:Request</code> | Yes | Updated image content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `transparentPng` | <code>string</code> | No | When **true**, stores the uploaded signature image as a transparent PNG. |

**Returns:** `UserSignature|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({});
dsesign:UserSignature result = check dsesignClient->updateUserSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", request);
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteUserSignatureImage</summary>

<div>

Deletes the user initials image or the user signature image for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `imageType` | <code>string</code> | Yes | Specificies the type of image. Valid values:. |
| `signatureId` | <code>string</code> | Yes | The ID of the account stamp. |
| `userId` | <code>string</code> | Yes | The ID of the user to access. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserSignature|error`

**Sample code:**

```ballerina
dsesign:UserSignature result = check dsesignClient->deleteUserSignatureImage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "nrdsLastName": "Sample name",
  "signature150ImageId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "phoneticName": "Sample name",
  "stampType": "string",
  "createdDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

#### Views

<details>
<summary>createConsoleView</summary>

<div>

Returns a URL to the Docusign eSignature web application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>ConsoleViewRequest</code> | Yes | Console view request used to return a URL to the Docusign eSignature web application. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EnvelopeViews|error`

**Sample code:**

```ballerina
dsesign:EnvelopeViews result = check dsesignClient->createConsoleView("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    envelopeId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    returnUrl: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "url": "https://example.com/resource"
}
```

</div>
</details>

#### Watermark

<details>
<summary>getWatermark</summary>

<div>

Get watermark information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Watermark|error`

**Sample code:**

```ballerina
dsesign:Watermark result = check dsesignClient->getWatermark("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "imageBase64": "string",
  "transparency": "string",
  "fontSize": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "displayAngle": "string",
  "watermarkText": "string"
}
```

</div>
</details>

<details>
<summary>updateWatermark</summary>

<div>

Update watermark information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>Watermark</code> | Yes | When **true,** the account has the watermark feature enabled, and the envelope is not complete, then the watermark for the account is added to the PDF documents. This option can remove the watermark. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Watermark|error`

**Sample code:**

```ballerina
dsesign:Watermark result = check dsesignClient->updateWatermark("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transparency: "string",
    fontSize: "string",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    displayAngle: "string"
});
```

**Sample response:**

```json
{
  "imageBase64": "string",
  "transparency": "string",
  "fontSize": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "displayAngle": "string",
  "watermarkText": "string"
}
```

</div>
</details>

<details>
<summary>previewWatermark</summary>

<div>

Get watermark preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>Watermark</code> | Yes | When **true,** the account has the watermark feature enabled, and the envelope is not complete, then the watermark for the account is added to the PDF documents. This option can remove the watermark. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Watermark|error`

**Sample code:**

```ballerina
dsesign:Watermark result = check dsesignClient->previewWatermark("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    transparency: "string",
    fontSize: "string",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    displayAngle: "string"
});
```

**Sample response:**

```json
{
  "imageBase64": "string",
  "transparency": "string",
  "fontSize": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "displayAngle": "string",
  "watermarkText": "string"
}
```

</div>
</details>

#### Workspaces

<details>
<summary>listWorkspaces</summary>

<div>

List Workspaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkspaceList|error`

**Sample code:**

```ballerina
dsesign:WorkspaceList result = check dsesignClient->listWorkspaces("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "endPosition": "string",
  "totalSetSize": "string",
  "workspaces": [
    {
      "workspaceUri": "string",
      "billableAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created": "string"
    }
  ],
  "resultSetSize": "string",
  "startPosition": "string"
}
```

</div>
</details>

<details>
<summary>createWorkspace</summary>

<div>

Create a Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `payload` | <code>Workspace</code> | Yes | Workspace used to create a Workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workspace|error`

**Sample code:**

```ballerina
dsesign:Workspace result = check dsesignClient->createWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        commentsAllowed: "string"
    },
    workspaceUri: "string",
    billableAccountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    callerInformation: {
        accountName: "Sample name",
        workspaceUserUri: "string",
        created: "string"
    }
});
```

**Sample response:**

```json
{
  "settings": {
    "commentsAllowed": "string"
  },
  "workspaceUri": "string",
  "billableAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "callerInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  },
  "created": "string",
  "createdByInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  }
}
```

</div>
</details>

<details>
<summary>getWorkspace</summary>

<div>

Get Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workspace|error`

**Sample code:**

```ballerina
dsesign:Workspace result = check dsesignClient->getWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "settings": {
    "commentsAllowed": "string"
  },
  "workspaceUri": "string",
  "billableAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "callerInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  },
  "created": "string",
  "createdByInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  }
}
```

</div>
</details>

<details>
<summary>updateWorkspace</summary>

<div>

Update Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `payload` | <code>Workspace</code> | Yes | Workspace used to update workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workspace|error`

**Sample code:**

```ballerina
dsesign:Workspace result = check dsesignClient->updateWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        commentsAllowed: "string"
    },
    workspaceUri: "string",
    billableAccountId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    callerInformation: {
        accountName: "Sample name",
        workspaceUserUri: "string",
        created: "string"
    }
});
```

**Sample response:**

```json
{
  "settings": {
    "commentsAllowed": "string"
  },
  "workspaceUri": "string",
  "billableAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "callerInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  },
  "created": "string",
  "createdByInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteWorkspace</summary>

<div>

Delete Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workspace|error`

**Sample code:**

```ballerina
dsesign:Workspace result = check dsesignClient->deleteWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "settings": {
    "commentsAllowed": "string"
  },
  "workspaceUri": "string",
  "billableAccountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "callerInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  },
  "created": "string",
  "createdByInformation": {
    "accountName": "Sample name",
    "workspaceUserUri": "string",
    "created": "string"
  }
}
```

</div>
</details>

<details>
<summary>getWorkspaceFolder</summary>

<div>

List workspace folder contents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `includeSubFolders` | <code>string</code> | No | When **true,** the response includes information about the sub-folders of the current folder. The default is **false.**. |
| `includeThumbnails` | <code>string</code> | No | When **true,** the response returns thumbnails. The default is **false.**. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |
| `includeUserDetail` | <code>string</code> | No | When **true,** the response includes extended details about the user. The default is **false.**. |
| `includeFiles` | <code>string</code> | No | When **true,** the response includes file information (in addition to folder information). The default is **false.**. |
| `workspaceUserId` | <code>string</code> | No | If set, the response only includes results associated with the `userId` that you specify. |

**Returns:** `WorkspaceFolderContents|error`

**Sample code:**

```ballerina
dsesign:WorkspaceFolderContents result = check dsesignClient->getWorkspaceFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "folder": {
    "thumbHeight": "string",
    "extension": "string",
    "pageCount": "string"
  },
  "endPosition": "string",
  "parentFolders": [
    {
      "thumbHeight": "string",
      "extension": "string",
      "pageCount": "string"
    }
  ],
  "totalSetSize": "string",
  "items": [
    {
      "thumbHeight": "string",
      "extension": "string",
      "pageCount": "string"
    }
  ],
  "resultSetSize": "string"
}
```

</div>
</details>

<details>
<summary>deleteWorkspaceItems</summary>

<div>

Deletes files or sub-folders from a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `payload` | <code>WorkspaceItemList</code> | Yes | Workspace item list used to delete files or sub-folders from a workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteWorkspaceItems("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    items: [{
        thumbHeight: "string",
        extension: "string",
        pageCount: "string"
    }]
});
```

</div>
</details>

<details>
<summary>createWorkspaceFile</summary>

<div>

Creates a workspace file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkspaceItem|error`

**Sample code:**

```ballerina
dsesign:WorkspaceItem result = check dsesignClient->createWorkspaceFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "thumbHeight": "string",
  "extension": "string",
  "pageCount": "string",
  "thumbnail": {
    "sequence": "string",
    "width": "string",
    "imageBytes": "string"
  },
  "sha256": "string",
  "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getWorkspaceFile</summary>

<div>

Gets a workspace file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `fileId` | <code>string</code> | Yes | The ID of the file. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `isDownload` | <code>string</code> | No | When **true,** the `Content-Disposition` header is set in the response. The value of the header provides the filename of the file. The default is **false.**. |
| `pdfVersion` | <code>string</code> | No | When **true** the file is returned in PDF format. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->getWorkspaceFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateWorkspaceFile</summary>

<div>

Update workspace file or folder metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `fileId` | <code>string</code> | Yes | The ID of the file. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkspaceItem|error`

**Sample code:**

```ballerina
dsesign:WorkspaceItem result = check dsesignClient->updateWorkspaceFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "thumbHeight": "string",
  "extension": "string",
  "pageCount": "string",
  "thumbnail": {
    "sequence": "string",
    "width": "string",
    "imageBytes": "string"
  },
  "sha256": "string",
  "parentFolderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listWorkspaceFilePages</summary>

<div>

List File Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | The external account number (int) or account ID GUID. |
| `fileId` | <code>string</code> | Yes | The ID of the file. |
| `folderId` | <code>string</code> | Yes | The ID of the folder. |
| `workspaceId` | <code>string</code> | Yes | The ID of the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `maxWidth` | <code>string</code> | No | Sets the maximum width of the returned images in pixels. |
| `startPosition` | <code>string</code> | No | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |
| `count` | <code>string</code> | No | The maximum number of results to return. Use `start_position` to specify the number of results to skip. |
| `maxHeight` | <code>string</code> | No | Sets the maximum height of the returned images in pixels. |
| `dpi` | <code>string</code> | No | The number of dots per inch (DPI) for the resulting images. Valid values are 1-310 DPI. The default value is 94. |

**Returns:** `PageImages|error`

**Sample code:**

```ballerina
dsesign:PageImages result = check dsesignClient->listWorkspaceFilePages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "pages": [
    {
      "sequence": "string",
      "width": "string",
      "imageBytes": "string"
    }
  ],
  "endPosition": "string",
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

#### Provisioning

<details>
<summary>getAccountProvisioning</summary>

<div>

Retrieves the account provisioning information for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProvisioningInformation|error`

**Sample code:**

```ballerina
dsesign:ProvisioningInformation result = check dsesignClient->getAccountProvisioning();
```

**Sample response:**

```json
{
  "distributorPassword": "string",
  "defaultPlanId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "purchaseOrderOrPromAllowed": "string",
  "defaultConnectionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "distributorCode": "200",
  "passwordRuleText": "string"
}
```

</div>
</details>

#### Billing plans

<details>
<summary>listBillingPlans</summary>

<div>

Gets a list of available billing plans.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingPlansResponse|error`

**Sample code:**

```ballerina
dsesign:BillingPlansResponse result = check dsesignClient->listBillingPlans();
```

**Sample response:**

```json
{
  "billingPlans": [
    {
      "enableSupport": "string",
      "otherDiscountPercent": "string",
      "includedSeats": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getBillingPlan</summary>

<div>

Gets billing plan details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `billingPlanId` | <code>string</code> | Yes | The ID of the billing plan being accessed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BillingPlanResponse|error`

**Sample code:**

```ballerina
dsesign:BillingPlanResponse result = check dsesignClient->getBillingPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "successorPlans": [
    {
      "enableSupport": "string",
      "otherDiscountPercent": "string",
      "includedSeats": "string"
    }
  ],
  "billingPlan": {
    "enableSupport": "string",
    "otherDiscountPercent": "string",
    "includedSeats": "string"
  }
}
```

</div>
</details>

#### Current user

<details>
<summary>getNotary</summary>

<div>

Gets settings for a notary user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeJurisdictions` | <code>string</code> | No | When **true,** the response will include a `jurisdiction` property that contains an array of all supported jurisdictions for the current user. |

**Returns:** `NotaryResult|error`

**Sample code:**

```ballerina
dsesign:NotaryResult result = check dsesignClient->getNotary();
```

**Sample response:**

```json
{
  "notary": {
    "createdDate": "2026-01-15T00:00:00",
    "enabled": "string",
    "searchable": "string"
  },
  "jurisdictions": [
    {
      "allowUserUploadedSeal": "string",
      "allowSystemCreatedSeal": "string",
      "stateNameInSeal": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateNotary</summary>

<div>

Updates notary information for the current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Notary</code> | Yes | Notary used to update notary information for the current user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notary|error`

**Sample code:**

```ballerina
dsesign:Notary result = check dsesignClient->updateNotary({
    userInfo: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    createdDate: "2026-01-15T00:00:00",
    enabled: "string",
    searchable: "string"
});
```

**Sample response:**

```json
{
  "userInfo": {
    "lastLogin": "string",
    "lastName": "Sample name",
    "userStatus": "string"
  },
  "createdDate": "2026-01-15T00:00:00",
  "enabled": "string",
  "searchable": "string"
}
```

</div>
</details>

<details>
<summary>registerNotary</summary>

<div>

Registers the current user as a notary.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Notary</code> | Yes | Notary used to register the current user as a notary. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notary|error`

**Sample code:**

```ballerina
dsesign:Notary result = check dsesignClient->registerNotary({
    userInfo: {
        lastLogin: "string",
        lastName: "Sample name",
        userStatus: "string"
    },
    createdDate: "2026-01-15T00:00:00",
    enabled: "string",
    searchable: "string"
});
```

**Sample response:**

```json
{
  "userInfo": {
    "lastLogin": "string",
    "lastName": "Sample name",
    "userStatus": "string"
  },
  "createdDate": "2026-01-15T00:00:00",
  "enabled": "string",
  "searchable": "string"
}
```

</div>
</details>

<details>
<summary>listNotaryJournals</summary>

<div>

Gets notary jurisdictions for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startPosition` | <code>string</code> | No | The position within the total result set from which to start returning values. The value **thumbnail** may be used to return the page image. |
| `count` | <code>string</code> | No | The maximum number of results to return. |
| `searchText` | <code>string</code> | No | Use this parameter to search for specific text. |

**Returns:** `NotaryJournalList|error`

**Sample code:**

```ballerina
dsesign:NotaryJournalList result = check dsesignClient->listNotaryJournals();
```

**Sample response:**

```json
{
  "endPosition": "string",
  "notaryJournals": [
    {
      "createdDate": "2026-01-15T00:00:00",
      "documentName": "Sample name",
      "notaryJournalId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>listNotaryJurisdictions</summary>

<div>

Returns a list of jurisdictions that the notary is registered in.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotaryJurisdictionList|error`

**Sample code:**

```ballerina
dsesign:NotaryJurisdictionList result = check dsesignClient->listNotaryJurisdictions();
```

**Sample response:**

```json
{
  "endPosition": "string",
  "notaryJurisdictions": [
    {
      "commissionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "registeredName": "Sample name",
      "commissionExpiration": "string"
    }
  ],
  "totalSetSize": "string",
  "resultSetSize": "string",
  "startPosition": "string",
  "nextUri": "string"
}
```

</div>
</details>

<details>
<summary>createNotaryJurisdiction</summary>

<div>

Creates a jurisdiction object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NotaryJurisdiction</code> | Yes | Notary jurisdiction used to create a jurisdiction object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotaryJurisdiction|error`

**Sample code:**

```ballerina
dsesign:NotaryJurisdiction result = check dsesignClient->createNotaryJurisdiction({
    commissionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    registeredName: "Sample name",
    commissionExpiration: "string",
    county: "string"
});
```

**Sample response:**

```json
{
  "commissionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "registeredName": "Sample name",
  "commissionExpiration": "string",
  "jurisdiction": {
    "allowUserUploadedSeal": "string",
    "allowSystemCreatedSeal": "string",
    "stateNameInSeal": "string"
  },
  "county": "string",
  "sealType": "string"
}
```

</div>
</details>

<details>
<summary>getNotaryJurisdiction</summary>

<div>

Gets a jurisdiction object for the current user. The user must be a notary.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jurisdictionId` | <code>string</code> | Yes | The ID of the jurisdiction. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotaryJurisdiction|error`

**Sample code:**

```ballerina
dsesign:NotaryJurisdiction result = check dsesignClient->getNotaryJurisdiction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "commissionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "registeredName": "Sample name",
  "commissionExpiration": "string",
  "jurisdiction": {
    "allowUserUploadedSeal": "string",
    "allowSystemCreatedSeal": "string",
    "stateNameInSeal": "string"
  },
  "county": "string",
  "sealType": "string"
}
```

</div>
</details>

<details>
<summary>updateNotaryJurisdiction</summary>

<div>

Updates the jurisdiction information about a notary.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jurisdictionId` | <code>string</code> | Yes | The ID of the jurisdiction. |
| `payload` | <code>NotaryJurisdiction</code> | Yes | Notary jurisdiction used to update the jurisdiction information about a notary. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotaryJurisdiction|error`

**Sample code:**

```ballerina
dsesign:NotaryJurisdiction result = check dsesignClient->updateNotaryJurisdiction("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commissionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    registeredName: "Sample name",
    commissionExpiration: "string",
    county: "string"
});
```

**Sample response:**

```json
{
  "commissionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "registeredName": "Sample name",
  "commissionExpiration": "string",
  "jurisdiction": {
    "allowUserUploadedSeal": "string",
    "allowSystemCreatedSeal": "string",
    "stateNameInSeal": "string"
  },
  "county": "string",
  "sealType": "string"
}
```

</div>
</details>

<details>
<summary>deleteNotaryJurisdiction</summary>

<div>

Deletes the specified jurisdiction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jurisdictionId` | <code>string</code> | Yes | The ID of the jurisdiction. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteNotaryJurisdiction("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getCurrentUserPasswordRules</summary>

<div>

Gets membership account password rules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserPasswordRules|error`

**Sample code:**

```ballerina
dsesign:UserPasswordRules result = check dsesignClient->getCurrentUserPasswordRules();
```

**Sample response:**

```json
{
  "passwordRules": {
    "minimumPasswordLength": "string",
    "passwordIncludeDigitOrSpecialCharacter": "string",
    "lockoutDurationType": "string"
  },
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Diagnostics

<details>
<summary>listRequestLogs</summary>

<div>

Gets the API request logging log files.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `encoding` | <code>string</code> | No | Reserved for Docusign. |

**Returns:** `ApiRequestLogsResult|error`

**Sample code:**

```ballerina
dsesign:ApiRequestLogsResult result = check dsesignClient->listRequestLogs();
```

**Sample response:**

```json
{
  "apiRequestLogs": [
    {
      "requestLogId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00",
      "description": "Sample description"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteRequestLogs</summary>

<div>

Deletes the request log files.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check dsesignClient->deleteRequestLogs();
```

</div>
</details>

<details>
<summary>getRequestLog</summary>

<div>

Gets a request logging log file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `requestLogId` | <code>string</code> | Yes | The ID of the log entry. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check dsesignClient->getRequestLog("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getRequestLogSettings</summary>

<div>

Gets the API request logging settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DiagnosticsSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:DiagnosticsSettingsInformation result = check dsesignClient->getRequestLogSettings();
```

**Sample response:**

```json
{
  "apiRequestLogMaxEntries": "string",
  "apiRequestLogging": "string",
  "apiRequestLogRemainingEntries": "string"
}
```

</div>
</details>

<details>
<summary>updateRequestLogSettings</summary>

<div>

Enables or disables API request logging for troubleshooting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DiagnosticsSettingsInformation</code> | Yes | Diagnostics settings information used to enable or disable API request logging for troubleshooting. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DiagnosticsSettingsInformation|error`

**Sample code:**

```ballerina
dsesign:DiagnosticsSettingsInformation result = check dsesignClient->updateRequestLogSettings({
    apiRequestLogMaxEntries: "string",
    apiRequestLogging: "string",
    apiRequestLogRemainingEntries: "string"
});
```

**Sample response:**

```json
{
  "apiRequestLogMaxEntries": "string",
  "apiRequestLogging": "string",
  "apiRequestLogRemainingEntries": "string"
}
```

</div>
</details>
