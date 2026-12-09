---
connector: true
connector_name: "ebay.account"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Account connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the eBay Account API to manage business policies, custom policies, seller programs, sales tax tables, and account information. |

---

## Client

The `Client` enables applications to configure eBay seller accounts by managing business policies, sales tax tables, seller programs, and account information through the eBay Account API.

### Configuration

#### `ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Authentication credentials — either a bearer token or OAuth2 refresh token grant |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Whether to set `forwarded`/`x-forwarded` headers |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | HTTP/1.x protocol configurations |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | HTTP/2 protocol configurations |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Compression handling for the `accept-encoding` header |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry configurations |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker configurations |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Inbound response size limit configurations |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation using the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Treats `nil` values as optional and absent fields as nilable types |

#### `OAuth2RefreshTokenGrantConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clientId` | <code>string</code> | Required | OAuth2 client ID for the eBay application |
| `clientSecret` | <code>string</code> | Required | OAuth2 client secret for the eBay application |
| `refreshToken` | <code>string</code> | Required | OAuth2 refresh token obtained after user authorization |
| `refreshUrl` | <code>string</code> | <code>"https://api.ebay.com/identity/v1/oauth2/token"</code> | URL to refresh the OAuth2 access token |

### Initializing the client

```ballerina
import ballerinax/ebay.account;

account:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>",
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
};
account:Client client = check new (config);
```

### Operations

#### Custom Policy Operations

<details>
<summary>List custom policies</summary>

<div>

Retrieves all custom policies defined for the seller's account. Results can be filtered by policy type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |
| `policyTypes` | <code>string</code> | No | Comma-separated list of custom policy types to filter results (e.g., `PRODUCT_COMPLIANCE`, `TAKE_BACK`) |

**Returns:** `CustomPolicyResponse|error`

**Sample code:**

```ballerina
account:CustomPolicyResponse result = check client->getCustomPolicies(policyTypes = "PRODUCT_COMPLIANCE");
```

**Sample response:**

```json
{
  "customPolicies": [
    {
      "customPolicyId": "123456789",
      "name": "Battery Compliance Policy",
      "policyType": "PRODUCT_COMPLIANCE",
      "label": "Battery Disposal"
    }
  ],
  "total": 1
}
```

</div>
</details>

<details>
<summary>Create a custom policy</summary>

<div>

Creates a new custom policy of a specified type (product compliance or takeback) for the seller's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateCustomPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>CustomPolicyCreateRequest</code> | Yes | Custom policy definition including name, type, label, and description |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check client->createCustomPolicy(
    {contentType: "application/json"},
    {
        policyType: "PRODUCT_COMPLIANCE",
        name: "Battery Compliance Policy",
        label: "Battery Disposal",
        description: "Sellers must comply with battery disposal regulations."
    }
);
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>Get a custom policy</summary>

<div>

Retrieves the details of a specific custom policy using its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customPolicyId` | <code>string</code> | Yes | Unique identifier of the custom policy to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `CustomPolicy|error`

**Sample code:**

```ballerina
account:CustomPolicy result = check client->getCustomPolicy("123456789");
```

**Sample response:**

```json
{
  "customPolicyId": "123456789",
  "name": "Battery Compliance Policy",
  "policyType": "PRODUCT_COMPLIANCE",
  "label": "Battery Disposal",
  "description": "Sellers must comply with battery disposal regulations."
}
```

</div>
</details>

<details>
<summary>Update a custom policy</summary>

<div>

Updates an existing custom policy. All fields (name, label, description) should be supplied; any omitted field will have its previous value removed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customPolicyId` | <code>string</code> | Yes | Unique identifier of the custom policy to update |
| `headers` | <code>UpdateCustomPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>CustomPolicyRequest</code> | Yes | Updated custom policy fields (name, label, description) |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->updateCustomPolicy(
    "123456789",
    {contentType: "application/json"},
    {
        name: "Updated Battery Compliance Policy",
        label: "Battery Disposal Information",
        description: "Updated compliance terms for battery disposal."
    }
);
```

</div>
</details>

#### Fulfillment Policy Operations

<details>
<summary>Create a fulfillment policy</summary>

<div>

Creates a new fulfillment business policy for a specified eBay marketplace, defining shipping options, handling time, and ship-to locations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateFulfillmentPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>FulfillmentPolicyRequest</code> | Yes | Fulfillment policy definition including marketplace, shipping options, and handling time |

**Returns:** `SetFulfillmentPolicyResponse|error`

**Sample code:**

```ballerina
account:SetFulfillmentPolicyResponse result = check client->createFulfillmentPolicy(
    {contentType: "application/json"},
    {
        name: "Standard Fulfillment",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        handlingTime: {unit: "DAY", value: 1},
        shippingOptions: [
            {
                optionType: "DOMESTIC",
                costType: "FLAT_RATE",
                shippingServices: [
                    {
                        sortOrder: 1,
                        shippingCarrierCode: "USPS",
                        shippingServiceCode: "USPSPriority",
                        freeShipping: true
                    }
                ]
            }
        ]
    }
);
```

**Sample response:**

```json
{
  "fulfillmentPolicyId": "6196932000",
  "name": "Standard Fulfillment",
  "marketplaceId": "EBAY_US",
  "handlingTime": {"unit": "DAY", "value": 1},
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Get a fulfillment policy</summary>

<div>

Retrieves the details of a specific fulfillment policy using its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fulfillmentPolicyId` | <code>string</code> | Yes | Unique identifier of the fulfillment policy to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `FulfillmentPolicy|error`

**Sample code:**

```ballerina
account:FulfillmentPolicy result = check client->getFulfillmentPolicy("6196932000");
```

**Sample response:**

```json
{
  "fulfillmentPolicyId": "6196932000",
  "name": "Standard Fulfillment",
  "marketplaceId": "EBAY_US",
  "handlingTime": {"unit": "DAY", "value": 1},
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "localPickup": false,
  "globalShipping": false,
  "freightShipping": false
}
```

</div>
</details>

<details>
<summary>Update a fulfillment policy</summary>

<div>

Updates an existing fulfillment policy with the provided policy definition. All desired settings must be supplied in the request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fulfillmentPolicyId` | <code>string</code> | Yes | Unique identifier of the fulfillment policy to update |
| `headers` | <code>UpdateFulfillmentPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>FulfillmentPolicyRequest</code> | Yes | Updated fulfillment policy definition |

**Returns:** `SetFulfillmentPolicyResponse|error`

**Sample code:**

```ballerina
account:SetFulfillmentPolicyResponse result = check client->updateFulfillmentPolicy(
    "6196932000",
    {contentType: "application/json"},
    {
        name: "Standard Fulfillment",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        handlingTime: {unit: "DAY", value: 2}
    }
);
```

**Sample response:**

```json
{
  "fulfillmentPolicyId": "6196932000",
  "name": "Standard Fulfillment",
  "marketplaceId": "EBAY_US",
  "handlingTime": {"unit": "DAY", "value": 2},
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete a fulfillment policy</summary>

<div>

Deletes a specific fulfillment policy from the seller's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fulfillmentPolicyId` | <code>string</code> | Yes | Unique identifier of the fulfillment policy to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteFulfillmentPolicy("6196932000");
```

</div>
</details>

<details>
<summary>List fulfillment policies</summary>

<div>

Retrieves all fulfillment policies defined for the seller's account on a specified eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetFulfillmentPoliciesHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID for which to retrieve fulfillment policies (e.g., `EBAY_US`) |

**Returns:** `FulfillmentPolicyResponse|error`

**Sample code:**

```ballerina
account:FulfillmentPolicyResponse result = check client->getFulfillmentPolicies(marketplaceId = "EBAY_US");
```

**Sample response:**

```json
{
  "fulfillmentPolicies": [
    {
      "fulfillmentPolicyId": "6196932000",
      "name": "Standard Fulfillment",
      "marketplaceId": "EBAY_US",
      "handlingTime": {"unit": "DAY", "value": 1},
      "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
    }
  ],
  "total": 1
}
```

</div>
</details>

<details>
<summary>Get a fulfillment policy by name</summary>

<div>

Retrieves the fulfillment policy with a specified seller-defined name on a given eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetFulfillmentPolicyByNameHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID of the policy to retrieve |
| `name` | <code>string</code> | Yes | Seller-defined name of the fulfillment policy to retrieve |

**Returns:** `FulfillmentPolicy|error`

**Sample code:**

```ballerina
account:FulfillmentPolicy result = check client->getFulfillmentPolicyByName(
    marketplaceId = "EBAY_US",
    name = "Standard Fulfillment"
);
```

**Sample response:**

```json
{
  "fulfillmentPolicyId": "6196932000",
  "name": "Standard Fulfillment",
  "marketplaceId": "EBAY_US",
  "handlingTime": {"unit": "DAY", "value": 1},
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
}
```

</div>
</details>

#### Payment Policy Operations

<details>
<summary>List payment policies</summary>

<div>

Retrieves all payment business policies defined for the seller's account on a specified eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetPaymentPoliciesHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID for which to retrieve payment policies (e.g., `EBAY_US`) |

**Returns:** `PaymentPolicyResponse|error`

**Sample code:**

```ballerina
account:PaymentPolicyResponse result = check client->getPaymentPolicies(marketplaceId = "EBAY_US");
```

**Sample response:**

```json
{
  "paymentPolicies": [
    {
      "paymentPolicyId": "7891234000",
      "name": "Immediate Payment Policy",
      "marketplaceId": "EBAY_US",
      "immediatePay": true,
      "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
    }
  ],
  "total": 1
}
```

</div>
</details>

<details>
<summary>Create a payment policy</summary>

<div>

Creates a new payment business policy for a specified eBay marketplace, defining payment methods and payment timing requirements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreatePaymentPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>PaymentPolicyRequest</code> | Yes | Payment policy definition including marketplace, category types, and payment settings |

**Returns:** `SetPaymentPolicyResponse|error`

**Sample code:**

```ballerina
account:SetPaymentPolicyResponse result = check client->createPaymentPolicy(
    {contentType: "application/json"},
    {
        name: "Immediate Payment Policy",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        immediatePay: true
    }
);
```

**Sample response:**

```json
{
  "paymentPolicyId": "7891234000",
  "name": "Immediate Payment Policy",
  "marketplaceId": "EBAY_US",
  "immediatePay": true,
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Get a payment policy</summary>

<div>

Retrieves the details of a specific payment policy using its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentPolicyId` | <code>string</code> | Yes | Unique identifier of the payment policy to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `PaymentPolicy|error`

**Sample code:**

```ballerina
account:PaymentPolicy result = check client->getPaymentPolicy("7891234000");
```

**Sample response:**

```json
{
  "paymentPolicyId": "7891234000",
  "name": "Immediate Payment Policy",
  "marketplaceId": "EBAY_US",
  "immediatePay": true,
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
}
```

</div>
</details>

<details>
<summary>Update a payment policy</summary>

<div>

Updates an existing payment policy with the provided policy definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentPolicyId` | <code>string</code> | Yes | Unique identifier of the payment policy to update |
| `headers` | <code>UpdatePaymentPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>PaymentPolicyRequest</code> | Yes | Updated payment policy definition |

**Returns:** `SetPaymentPolicyResponse|error`

**Sample code:**

```ballerina
account:SetPaymentPolicyResponse result = check client->updatePaymentPolicy(
    "7891234000",
    {contentType: "application/json"},
    {
        name: "Immediate Payment Policy",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        immediatePay: false
    }
);
```

**Sample response:**

```json
{
  "paymentPolicyId": "7891234000",
  "name": "Immediate Payment Policy",
  "marketplaceId": "EBAY_US",
  "immediatePay": false,
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete a payment policy</summary>

<div>

Deletes a specific payment policy from the seller's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentPolicyId` | <code>string</code> | Yes | Unique identifier of the payment policy to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deletePaymentPolicy("7891234000");
```

</div>
</details>

<details>
<summary>Get a payment policy by name</summary>

<div>

Retrieves the payment policy with a specified seller-defined name on a given eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetPaymentPolicyByNameHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID of the policy to retrieve |
| `name` | <code>string</code> | Yes | Seller-defined name of the payment policy to retrieve |

**Returns:** `PaymentPolicy|error`

**Sample code:**

```ballerina
account:PaymentPolicy result = check client->getPaymentPolicyByName(
    marketplaceId = "EBAY_US",
    name = "Immediate Payment Policy"
);
```

**Sample response:**

```json
{
  "paymentPolicyId": "7891234000",
  "name": "Immediate Payment Policy",
  "marketplaceId": "EBAY_US",
  "immediatePay": true,
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
}
```

</div>
</details>

#### Payments Program Operations

<details>
<summary>Get payments program status</summary>

<div>

Retrieves the status of a specific payments program (such as eBay Payments) for the seller's account on a given marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID of the payments program |
| `paymentsProgramType` | <code>string</code> | Yes | Payments program type to query (e.g., `EBAY_PAYMENTS`) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `PaymentsProgramResponse|error`

**Sample code:**

```ballerina
account:PaymentsProgramResponse result = check client->getPaymentsProgram("EBAY_US", "EBAY_PAYMENTS");
```

**Sample response:**

```json
{
  "marketplaceId": "EBAY_US",
  "paymentsProgramType": "EBAY_PAYMENTS",
  "status": "OPTED_IN",
  "wasPreviouslyOptedIn": false
}
```

</div>
</details>

<details>
<summary>Get payments program onboarding status</summary>

<div>

Retrieves the onboarding status and active process steps for a payments program on a specified marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID associated with the onboarding status |
| `paymentsProgramType` | <code>string</code> | Yes | Payments program type whose onboarding status is returned |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `PaymentsProgramOnboardingResponse|error`

**Sample code:**

```ballerina
account:PaymentsProgramOnboardingResponse result = check client->getPaymentsProgramOnboarding("EBAY_US", "EBAY_PAYMENTS");
```

**Sample response:**

```json
{
  "onboardingStatus": "COMPLETE",
  "steps": [
    {
      "name": "CONNECT_BANK_ACCOUNT",
      "status": "COMPLETE",
      "webUrl": "https://www.ebay.com/sp/pay"
    }
  ]
}
```

</div>
</details>

#### Seller Privileges

<details>
<summary>Get seller privileges</summary>

<div>

Retrieves the selling privileges of the seller's account, including whether seller registration is complete and the monthly selling limit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `SellingPrivileges|error`

**Sample code:**

```ballerina
account:SellingPrivileges result = check client->getPrivileges();
```

**Sample response:**

```json
{
  "sellerRegistrationCompleted": true,
  "sellingLimit": {
    "amount": {
      "currency": "USD",
      "value": "50000.00"
    },
    "quantity": 1000
  }
}
```

</div>
</details>

#### Seller Program Operations

<details>
<summary>List opted-in programs</summary>

<div>

Retrieves a list of all seller programs that the seller's account is currently opted in to.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `Programs|error`

**Sample code:**

```ballerina
account:Programs result = check client->getOptedInPrograms();
```

**Sample response:**

```json
{
  "programs": [
    {
      "programType": "OUT_OF_STOCK_CONTROL"
    },
    {
      "programType": "SELLING_POLICY_MANAGEMENT"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Opt in to a program</summary>

<div>

Opts the seller's account into a specified eBay seller program such as Out of Stock Control or Selling Policy Management.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>OptInToProgramHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>Program</code> | Yes | The seller program to opt in to, specified by `programType` |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check client->optInToProgram(
    {contentType: "application/json"},
    {programType: "OUT_OF_STOCK_CONTROL"}
);
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>Opt out of a program</summary>

<div>

Opts the seller's account out of a specified eBay seller program.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>OptOutOfProgramHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>Program</code> | Yes | The seller program to opt out of, specified by `programType` |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check client->optOutOfProgram(
    {contentType: "application/json"},
    {programType: "OUT_OF_STOCK_CONTROL"}
);
```

**Sample response:**

```json
{}
```

</div>
</details>

#### Shipping Rate Tables

<details>
<summary>List shipping rate tables</summary>

<div>

Retrieves all shipping rate tables defined for the seller's account, optionally filtered by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |
| `countryCode` | <code>string</code> | No | ISO 3166 two-letter country code to filter rate tables by marketplace country |

**Returns:** `RateTableResponse|error`

**Sample code:**

```ballerina
account:RateTableResponse result = check client->getRateTables(countryCode = "US");
```

**Sample response:**

```json
{
  "rateTables": [
    {
      "rateTableId": "54321",
      "name": "US Domestic Rates",
      "countryCode": "US",
      "locality": "DOMESTIC"
    }
  ]
}
```

</div>
</details>

#### Return Policy Operations

<details>
<summary>List return policies</summary>

<div>

Retrieves all return business policies defined for the seller's account on a specified eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetReturnPoliciesHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID for which to retrieve return policies (e.g., `EBAY_US`) |

**Returns:** `ReturnPolicyResponse|error`

**Sample code:**

```ballerina
account:ReturnPolicyResponse result = check client->getReturnPolicies(marketplaceId = "EBAY_US");
```

**Sample response:**

```json
{
  "returnPolicies": [
    {
      "returnPolicyId": "5555678000",
      "name": "30-Day Returns",
      "marketplaceId": "EBAY_US",
      "returnsAccepted": true,
      "returnPeriod": {"unit": "DAY", "value": 30},
      "refundMethod": "MONEY_BACK",
      "returnShippingCostPayer": "BUYER"
    }
  ],
  "total": 1
}
```

</div>
</details>

<details>
<summary>Create a return policy</summary>

<div>

Creates a new return business policy for a specified eBay marketplace, defining whether returns are accepted and the terms under which they are handled.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateReturnPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>ReturnPolicyRequest</code> | Yes | Return policy definition including marketplace, return period, and refund method |

**Returns:** `SetReturnPolicyResponse|error`

**Sample code:**

```ballerina
account:SetReturnPolicyResponse result = check client->createReturnPolicy(
    {contentType: "application/json"},
    {
        name: "30-Day Returns",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        returnsAccepted: true,
        returnPeriod: {unit: "DAY", value: 30},
        refundMethod: "MONEY_BACK",
        returnShippingCostPayer: "BUYER"
    }
);
```

**Sample response:**

```json
{
  "returnPolicyId": "5555678000",
  "name": "30-Day Returns",
  "marketplaceId": "EBAY_US",
  "returnsAccepted": true,
  "returnPeriod": {"unit": "DAY", "value": 30},
  "refundMethod": "MONEY_BACK",
  "returnShippingCostPayer": "BUYER",
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Get a return policy</summary>

<div>

Retrieves the details of a specific return policy using its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `returnPolicyId` | <code>string</code> | Yes | Unique identifier of the return policy to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `ReturnPolicy|error`

**Sample code:**

```ballerina
account:ReturnPolicy result = check client->getReturnPolicy("5555678000");
```

**Sample response:**

```json
{
  "returnPolicyId": "5555678000",
  "name": "30-Day Returns",
  "marketplaceId": "EBAY_US",
  "returnsAccepted": true,
  "returnPeriod": {"unit": "DAY", "value": 30},
  "refundMethod": "MONEY_BACK",
  "returnShippingCostPayer": "BUYER",
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
}
```

</div>
</details>

<details>
<summary>Update a return policy</summary>

<div>

Updates an existing return policy with the provided policy definition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `returnPolicyId` | <code>string</code> | Yes | Unique identifier of the return policy to update |
| `headers` | <code>UpdateReturnPolicyHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>ReturnPolicyRequest</code> | Yes | Updated return policy definition |

**Returns:** `SetReturnPolicyResponse|error`

**Sample code:**

```ballerina
account:SetReturnPolicyResponse result = check client->updateReturnPolicy(
    "5555678000",
    {contentType: "application/json"},
    {
        name: "30-Day Returns",
        marketplaceId: "EBAY_US",
        categoryTypes: [{name: "ALL_EXCLUDING_MOTORS_VEHICLES"}],
        returnsAccepted: true,
        returnPeriod: {unit: "DAY", value: 30},
        refundMethod: "MONEY_BACK",
        returnShippingCostPayer: "SELLER"
    }
);
```

**Sample response:**

```json
{
  "returnPolicyId": "5555678000",
  "name": "30-Day Returns",
  "marketplaceId": "EBAY_US",
  "returnsAccepted": true,
  "returnPeriod": {"unit": "DAY", "value": 30},
  "refundMethod": "MONEY_BACK",
  "returnShippingCostPayer": "SELLER",
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}],
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete a return policy</summary>

<div>

Deletes a specific return policy from the seller's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `returnPolicyId` | <code>string</code> | Yes | Unique identifier of the return policy to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteReturnPolicy("5555678000");
```

</div>
</details>

<details>
<summary>Get a return policy by name</summary>

<div>

Retrieves the return policy with a specified seller-defined name on a given eBay marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetReturnPolicyByNameHeaders</code> | No | Optional headers including `Content-Language` for locale-specific results |
| `marketplaceId` | <code>string</code> | Yes | eBay marketplace ID of the policy to retrieve |
| `name` | <code>string</code> | Yes | Seller-defined name of the return policy to retrieve |

**Returns:** `ReturnPolicy|error`

**Sample code:**

```ballerina
account:ReturnPolicy result = check client->getReturnPolicyByName(
    marketplaceId = "EBAY_US",
    name = "30-Day Returns"
);
```

**Sample response:**

```json
{
  "returnPolicyId": "5555678000",
  "name": "30-Day Returns",
  "marketplaceId": "EBAY_US",
  "returnsAccepted": true,
  "returnPeriod": {"unit": "DAY", "value": 30},
  "refundMethod": "MONEY_BACK",
  "returnShippingCostPayer": "BUYER",
  "categoryTypes": [{"name": "ALL_EXCLUDING_MOTORS_VEHICLES"}]
}
```

</div>
</details>

#### Sales Tax Operations

<details>
<summary>Bulk create or replace sales tax entries</summary>

<div>

Creates or replaces multiple sales tax table entries in a single request for the US or Canada marketplace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkSalesTaxInput</code> | Yes | Array of sales tax input entries to create or replace |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `UpdatedSalesTaxResponse|error?`

**Sample code:**

```ballerina
account:UpdatedSalesTaxResponse? result = check client->bulkCreateOrReplaceSalesTax({
    salesTaxInputList: [
        {
            countryCode: "US",
            salesTaxJurisdictionId: "CA",
            salesTaxPercentage: "7.25",
            shippingAndHandlingTaxed: false
        },
        {
            countryCode: "US",
            salesTaxJurisdictionId: "NY",
            salesTaxPercentage: "8.00",
            shippingAndHandlingTaxed: true
        }
    ]
});
```

**Sample response:**

```json
{
  "updatedSalesTaxEntries": [
    {
      "countryCode": "US",
      "jurisdictionId": "CA",
      "statusCode": 204
    },
    {
      "countryCode": "US",
      "jurisdictionId": "NY",
      "statusCode": 204
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a sales tax entry</summary>

<div>

Retrieves the sales tax rate for a specific country and jurisdiction. Sales tax tables are available only for the US and Canada marketplaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `countryCode` | <code>string</code> | Yes | ISO 3166 two-letter country code (`US` or `CA`) |
| `jurisdictionId` | <code>string</code> | Yes | Identifier of the sales tax jurisdiction (e.g., a US state code like `CA`) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `SalesTax|error?`

**Sample code:**

```ballerina
account:SalesTax? result = check client->getSalesTax("US", "CA");
```

**Sample response:**

```json
{
  "countryCode": "US",
  "salesTaxJurisdictionId": "CA",
  "salesTaxPercentage": "7.25",
  "shippingAndHandlingTaxed": false
}
```

</div>
</details>

<details>
<summary>Create or replace a sales tax entry</summary>

<div>

Creates or replaces the sales tax rate for a specific country and jurisdiction. Sales tax tables are available only for US and Canada marketplaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `countryCode` | <code>string</code> | Yes | ISO 3166 two-letter country code (`US` or `CA`) |
| `jurisdictionId` | <code>string</code> | Yes | Identifier of the sales tax jurisdiction for which to create or replace the entry |
| `headers` | <code>CreateOrReplaceSalesTaxHeaders</code> | Yes | Request headers; `contentType` must be `"application/json"` |
| `payload` | <code>SalesTaxBase</code> | Yes | Sales tax rate and shipping/handling tax setting for the jurisdiction |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->createOrReplaceSalesTax(
    "US",
    "CA",
    {contentType: "application/json"},
    {
        salesTaxPercentage: "7.25",
        shippingAndHandlingTaxed: false
    }
);
```

</div>
</details>

<details>
<summary>Delete a sales tax entry</summary>

<div>

Deletes the sales tax rate entry for a specific country and jurisdiction from the seller's sales tax table.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `countryCode` | <code>string</code> | Yes | ISO 3166 two-letter country code (`US` or `CA`) |
| `jurisdictionId` | <code>string</code> | Yes | Identifier of the sales tax jurisdiction whose entry to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteSalesTax("US", "CA");
```

</div>
</details>

<details>
<summary>List sales tax entries</summary>

<div>

Retrieves all sales tax rate entries in the seller's tax table for a specified country. Only US and Canada marketplaces are supported.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |
| `countryCode` | <code>string</code> | Yes | ISO 3166 two-letter country code for the tax table to retrieve (`US` or `CA`) |

**Returns:** `SalesTaxes|error`

**Sample code:**

```ballerina
account:SalesTaxes result = check client->getSalesTaxes(countryCode = "US");
```

**Sample response:**

```json
{
  "salesTaxes": [
    {
      "countryCode": "US",
      "salesTaxJurisdictionId": "CA",
      "salesTaxPercentage": "7.25",
      "shippingAndHandlingTaxed": false
    },
    {
      "countryCode": "US",
      "salesTaxJurisdictionId": "NY",
      "salesTaxPercentage": "8.00",
      "shippingAndHandlingTaxed": true
    }
  ]
}
```

</div>
</details>

#### Subscriptions

<details>
<summary>List seller subscriptions</summary>

<div>

Retrieves a list of subscriptions associated with the seller's account, such as eBay Store subscriptions at various service levels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |
| `continuationToken` | <code>string</code> | No | Token for future pagination support (reserved for future use) |
| `limit` | <code>string</code> | No | Maximum number of subscriptions to return (reserved for future use) |

**Returns:** `SubscriptionResponse|error`

**Sample code:**

```ballerina
account:SubscriptionResponse result = check client->getSubscription();
```

**Sample response:**

```json
{
  "subscriptions": [
    {
      "subscriptionId": "STORE_BASIC_12345",
      "subscriptionType": "STORE",
      "subscriptionLevel": "STARTER",
      "marketplaceId": "EBAY_US",
      "term": {"unit": "MONTH", "value": 1}
    }
  ],
  "total": 1
}
```

</div>
</details>

#### KYC and Advertising Eligibility

<details>
<summary>Get seller KYC status</summary>

<div>

Retrieves the Know Your Customer (KYC) status of a managed payments seller, including any outstanding KYC checks that require the seller's attention.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to include with the request |

**Returns:** `KycResponse|error?`

**Sample code:**

```ballerina
account:KycResponse? result = check client->getKYC();
```

**Sample response:**

```json
{
  "kycChecks": [
    {
      "dataRequired": "PERSONAL_ID",
      "alert": "Upload ID document now.",
      "detailMessage": "Please upload a government-issued ID document by 2026-03-01 to keep your account in good standing.",
      "dueDate": "03-01-2026 00:00:00",
      "remedyUrl": "https://www.ebay.com/kyc/personal-id"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get advertising eligibility</summary>

<div>

Retrieves the seller's eligibility status for one or more eBay advertising programs, optionally filtered by specific program types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetAdvertisingEligibilityHeaders</code> | Yes | Request headers; `xEBAYCMARKETPLACEID` (the `X-EBAY-C-MARKETPLACE-ID` header) is required and specifies the target marketplace |
| `programTypes` | <code>string</code> | No | Comma-separated list of advertising program types to check eligibility for; omit to check all programs |

**Returns:** `SellerEligibilityMultiProgramResponse|error`

**Sample code:**

```ballerina
account:SellerEligibilityMultiProgramResponse result = check client->getAdvertisingEligibility(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    programTypes = "PROMOTED_LISTINGS"
);
```

**Sample response:**

```json
{
  "advertisingEligibility": [
    {
      "programType": "PROMOTED_LISTINGS",
      "status": "ELIGIBLE"
    },
    {
      "programType": "PROMOTED_LISTINGS_ADVANCED",
      "status": "INELIGIBLE",
      "reason": "BELOW_STANDARD_SELLER"
    }
  ]
}
```

</div>
</details>