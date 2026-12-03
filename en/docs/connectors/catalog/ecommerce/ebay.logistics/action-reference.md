---
connector: true
connector_name: "ebay.logistics"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Logistics connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with eBay Logistics API endpoints for managing shipping quotes and shipments |

---

## Client

The `Client` enables approved eBay sellers to request live shipping rates, purchase shipping labels, manage shipments, and handle cancellations through the eBay Logistics API.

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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.logistics;

configurable string accessToken = ?;

final logistics:Client ebay = check new ({auth: {token: accessToken}});
```

### Operations

#### Shipping Quote Operations

<details>
<summary>Create a shipping quote</summary>

<div>

Requests live shipping rates for a package from multiple carriers. The seller provides origin and destination addresses, package specifications, and order references. The API returns a list of available rates from which the seller can choose one to create a shipment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateShippingQuoteHeaders</code> | Yes | Headers including the eBay marketplace ID (`X-EBAY-C-MARKETPLACE-ID`) and `Content-Type` |
| `payload` | <code>ShippingQuoteRequest</code> | Yes | The shipping quote request containing shipFrom, shipTo, packageSpecification, and orders |

**Returns:** `ShippingQuote|error`

**Sample code:**

```ballerina
logistics:CreateShippingQuoteHeaders quoteHeaders = {
    xEBAYCMARKETPLACEID: "EBAY_US",
    contentType: "application/json"
};
logistics:ShippingQuote quote = check ebay->createShippingQuote(quoteHeaders, {
    orders: [{orderId: "12-34567-89012", channel: "EBAY"}],
    packageSpecification: {
        dimensions: {unit: "INCH", length: "10", width: "8", height: "4"},
        weight: {unit: "POUND", value: "2.5"}
    },
    shipFrom: {
        fullName: "Jane Seller",
        primaryPhone: {phoneNumber: "5551234567"},
        contactAddress: {
            addressLine1: "123 Main St",
            city: "Austin",
            stateOrProvince: "TX",
            postalCode: "78701",
            county: "Travis",
            countryCode: "US"
        }
    },
    shipTo: {
        fullName: "John Buyer",
        primaryPhone: {phoneNumber: "5559876543"},
        contactAddress: {
            addressLine1: "456 Oak Ave",
            city: "Seattle",
            stateOrProvince: "WA",
            postalCode: "98101",
            county: "King",
            countryCode: "US"
        }
    }
});
```

**Sample response:**

```json
{
  "shippingQuoteId": "q-abc12345",
  "creationDate": "2026-12-03T10:00:00.000Z",
  "expirationDate": "2026-12-03T12:00:00.000Z",
  "orders": [
    {
      "orderId": "12-34567-89012",
      "channel": "EBAY"
    }
  ],
  "rates": [
    {
      "rateId": "r-usps-prio-001",
      "shippingCarrierCode": "USPS",
      "shippingCarrierName": "USPS",
      "shippingServiceCode": "USPS_PRIORITY",
      "shippingServiceName": "Priority Mail",
      "baseShippingCost": {
        "currency": "USD",
        "value": "8.95"
      },
      "minEstimatedDeliveryDate": "2026-12-05T00:00:00.000Z",
      "maxEstimatedDeliveryDate": "2026-12-07T00:00:00.000Z",
      "destinationTimeZone": "America/Los_Angeles",
      "pickupType": "DROP_OFF",
      "rateRecommendation": ["CHEAPEST_ON_TIME"]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a shipping quote</summary>

<div>

Retrieves a previously created shipping quote by its unique ID, including all available carrier rates and their current pricing. This can be used to review quote details before or after creating a shipment from it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shippingQuoteId` | <code>string</code> | Yes | The unique eBay-assigned ID of the shipping quote to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to send with the request |

**Returns:** `ShippingQuote|error`

**Sample code:**

```ballerina
logistics:ShippingQuote quote = check ebay->getShippingQuote("q-abc12345");
```

**Sample response:**

```json
{
  "shippingQuoteId": "q-abc12345",
  "creationDate": "2026-12-03T10:00:00.000Z",
  "expirationDate": "2026-12-03T12:00:00.000Z",
  "orders": [
    {
      "orderId": "12-34567-89012",
      "channel": "EBAY"
    }
  ],
  "rates": [
    {
      "rateId": "r-usps-prio-001",
      "shippingCarrierCode": "USPS",
      "shippingCarrierName": "USPS",
      "shippingServiceCode": "USPS_PRIORITY",
      "shippingServiceName": "Priority Mail",
      "baseShippingCost": {
        "currency": "USD",
        "value": "8.95"
      },
      "minEstimatedDeliveryDate": "2026-12-05T00:00:00.000Z",
      "maxEstimatedDeliveryDate": "2026-12-07T00:00:00.000Z",
      "destinationTimeZone": "America/Los_Angeles",
      "pickupType": "DROP_OFF"
    }
  ]
}
```

</div>
</details>

#### Shipment Operations

<details>
<summary>Create a shipment from a shipping quote</summary>

<div>

Creates a shipment by purchasing a specific shipping rate from an existing quote. The seller selects a `rateId` from the quote and optionally adds shipping options such as insurance or signature confirmation. On success, eBay returns a shipment record with a tracking number and a URL to download the shipping label.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateFromShippingQuoteHeaders</code> | Yes | Headers including the eBay marketplace ID (`X-EBAY-C-MARKETPLACE-ID`) and `Content-Type` |
| `payload` | <code>CreateShipmentFromQuoteRequest</code> | Yes | The request containing `shippingQuoteId`, `rateId`, and optional fields such as `labelCustomMessage`, `labelSize`, `additionalOptions`, and `returnTo` |

**Returns:** `Shipment|error`

**Sample code:**

```ballerina
logistics:CreateFromShippingQuoteHeaders shipHeaders = {
    xEBAYCMARKETPLACEID: "EBAY_US",
    contentType: "application/json"
};
logistics:Shipment shipment = check ebay->createFromShippingQuote(shipHeaders, {
    shippingQuoteId: "q-abc12345",
    rateId: "r-usps-prio-001"
});
```

**Sample response:**

```json
{
  "shipmentId": "s-xyz99999",
  "shipmentTrackingNumber": "9400111899223456789012",
  "creationDate": "2026-12-03T10:30:00.000Z",
  "labelDownloadUrl": "https://api.ebay.com/sell/logistics/v1_beta/shipment/s-xyz99999/download_label_file",
  "rate": {
    "rateId": "r-usps-prio-001",
    "shippingQuoteId": "q-abc12345",
    "shippingCarrierCode": "USPS",
    "shippingCarrierName": "USPS",
    "shippingServiceCode": "USPS_PRIORITY",
    "shippingServiceName": "Priority Mail",
    "baseShippingCost": {
      "currency": "USD",
      "value": "8.95"
    },
    "totalShippingCost": {
      "currency": "USD",
      "value": "8.95"
    },
    "minEstimatedDeliveryDate": "2026-12-05T00:00:00.000Z",
    "maxEstimatedDeliveryDate": "2026-12-07T00:00:00.000Z",
    "pickupType": "DROP_OFF"
  },
  "orders": [
    {
      "orderId": "12-34567-89012",
      "channel": "EBAY"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a shipment</summary>

<div>

Retrieves the details of an existing shipment by its unique eBay-assigned ID, including the purchased rate, tracking number, label download URL, and any cancellation status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shipmentId` | <code>string</code> | Yes | The unique eBay-assigned ID of the shipment to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to send with the request |

**Returns:** `Shipment|error`

**Sample code:**

```ballerina
logistics:Shipment shipment = check ebay->getShipment("s-xyz99999");
```

**Sample response:**

```json
{
  "shipmentId": "s-xyz99999",
  "shipmentTrackingNumber": "9400111899223456789012",
  "creationDate": "2026-12-03T10:30:00.000Z",
  "labelDownloadUrl": "https://api.ebay.com/sell/logistics/v1_beta/shipment/s-xyz99999/download_label_file",
  "rate": {
    "rateId": "r-usps-prio-001",
    "shippingQuoteId": "q-abc12345",
    "shippingCarrierCode": "USPS",
    "shippingServiceCode": "USPS_PRIORITY",
    "totalShippingCost": {
      "currency": "USD",
      "value": "8.95"
    }
  },
  "orders": [
    {
      "orderId": "12-34567-89012",
      "channel": "EBAY"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Download a shipment label file</summary>

<div>

Downloads the shipping label file for a purchased shipment. The caller specifies the desired file format via the `Accept` request header (e.g., `application/pdf`). The raw binary response can be written directly to a local file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shipmentId` | <code>string</code> | Yes | The unique eBay-assigned identifier of the shipment whose label to download |
| `headers` | <code>DownloadLabelFileHeaders</code> | Yes | Headers including `Accept` to specify the response format (e.g., `application/pdf`) |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response label = check ebay->downloadLabelFile("s-xyz99999", {accept: "application/pdf"});
byte[] pdf = check label.getBinaryPayload();
```

</div>
</details>

<details>
<summary>Cancel a shipment</summary>

<div>

Submits a cancellation request for the specified shipment. The carrier decides whether to accept or reject the cancellation; the returned `Shipment` record includes a `cancellation` field with the current cancellation status (`CANCELLATION_REQUESTED`, `CANCELLATION_ACCEPTED`, or `CANCELLATION_REJECTED`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `shipmentId` | <code>string</code> | Yes | The unique eBay-assigned ID of the shipment to cancel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Optional headers to send with the request |

**Returns:** `Shipment|error`

**Sample code:**

```ballerina
logistics:Shipment cancelled = check ebay->cancelShipment("s-xyz99999");
```

**Sample response:**

```json
{
  "shipmentId": "s-xyz99999",
  "shipmentTrackingNumber": "9400111899223456789012",
  "creationDate": "2026-12-03T10:30:00.000Z",
  "cancellation": {
    "cancellationStatus": "CANCELLATION_REQUESTED",
    "cancellationRequestedDate": "2026-12-03T11:00:00.000Z"
  },
  "rate": {
    "rateId": "r-usps-prio-001",
    "shippingCarrierCode": "USPS",
    "shippingServiceCode": "USPS_PRIORITY",
    "totalShippingCost": {
      "currency": "USD",
      "value": "8.95"
    }
  },
  "orders": [
    {
      "orderId": "12-34567-89012",
      "channel": "EBAY"
    }
  ]
}
```

</div>
</details>