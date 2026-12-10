---
connector: true
connector_name: "ebay.finances"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Finances connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve seller payouts, monetary transactions, order earnings, billing activity, fund summaries, and transfer details from the eBay Finances API |

---

## Client

The `Client` connects to the eBay Finances API to retrieve seller payouts, monetary transactions, order earnings, billing activities, fund transfers, and seller funds information.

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side |

### Initializing the client

```ballerina
import ballerinax/ebay.finances;

finances:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>",
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
};
finances:Client ebayClient = check new (config);
```

### Operations

#### Order Earnings Operations

<details>
<summary>List order earnings</summary>

<div>

Retrieves a list of order earnings for the seller. Use the `filter` parameter to scope results by order creation date range, and use `offset`/`limit` for pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListOrderEarningsHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | No | Filter by `orderCreationDate` date range; defaults to the past year |
| `queries.offset` | <code>int</code> | No | Number of records to skip; default `0`, max `10000` |
| `queries.limit` | <code>int</code> | No | Records per page; default `20`, max `200` |
| `queries.sort` | <code>string[]</code> | No | Sort by `orderCreationDate` |

**Returns:** `OrderEarnings|error`

**Sample code:**

```ballerina
finances:OrderEarnings result = check ebayClient->listOrderEarnings(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["orderCreationDate:[2024-01-01T00:00:00.000Z..2024-12-31T23:59:59.000Z]"], 'limit: 20}
);
```

**Sample response:**

```json
{
  "total": 2,
  "next": "https://apiz.ebay.com/sell/finances/v1/order_earnings?offset=20&limit=20",
  "offset": 0,
  "limit": 20,
  "orderEarnings": [
    {
      "orderId": "12-34567-89012",
      "orderCreationDate": "2024-06-15T10:30:00.000Z",
      "orderLastModifiedDate": "2024-06-15T11:00:00.000Z",
      "orderEarningsSummary": {
        "grossAmount": {"value": "79.99", "currency": "USD"},
        "expenses": {"value": "9.80", "currency": "USD"},
        "orderEarnings": {"value": "70.19", "currency": "USD"},
        "refunds": {"value": "0.00", "currency": "USD"}
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get order earnings by order ID</summary>

<div>

Retrieves earnings details for a single order identified by its order ID, including the order summary, buyer information, and an earnings breakdown.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderId` | <code>string</code> | Yes | The unique identifier of the order for which earnings information is requested |
| `headers` | <code>GetOrderEarningHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |

**Returns:** `OrderEarning|error`

**Sample code:**

```ballerina
finances:OrderEarning result = check ebayClient->getOrderEarning(
    "12-34567-89012",
    {xEBAYCMARKETPLACEID: "EBAY_US"}
);
```

**Sample response:**

```json
{
  "orderId": "12-34567-89012",
  "orderCreationDate": "2024-06-15T10:30:00.000Z",
  "orderLastModifiedDate": "2024-06-15T11:00:00.000Z",
  "buyer": {
    "userId": "usr_abc123",
    "username": "buyer1234"
  },
  "orderSummary": {
    "itemSubtotal": {"value": "74.99", "currency": "USD"},
    "shippingAndHandlingCosts": {"value": "5.00", "currency": "USD"},
    "sellerCollectedTaxes": {"value": "0.00", "currency": "USD"},
    "discounts": {"value": "0.00", "currency": "USD"}
  },
  "orderEarningsSummary": {
    "grossAmount": {"value": "79.99", "currency": "USD"},
    "expenses": {"value": "9.80", "currency": "USD"},
    "orderEarnings": {"value": "70.19", "currency": "USD"},
    "refunds": {"value": "0.00", "currency": "USD"}
  }
}
```

</div>
</details>

<details>
<summary>Get order earnings summary</summary>

<div>

Returns aggregate order earnings statistics (total order count, gross amount, expenses, earnings, and refunds) for orders matching the specified filter criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetOrderEarningsSummaryHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | No | Filter by `orderCreationDate` date range |

**Returns:** `OrderEarningsSummary|error`

**Sample code:**

```ballerina
finances:OrderEarningsSummary result = check ebayClient->getOrderEarningsSummary(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["orderCreationDate:[2024-01-01T00:00:00.000Z..2024-12-31T23:59:59.000Z]"]}
);
```

**Sample response:**

```json
{
  "orderCount": 42,
  "grossAmount": {"value": "3450.00", "currency": "USD"},
  "expenses": {"value": "423.75", "currency": "USD"},
  "orderEarnings": {"value": "3026.25", "currency": "USD"},
  "refunds": {"value": "75.00", "currency": "USD"}
}
```

</div>
</details>

#### Payout Operations

<details>
<summary>List payouts</summary>

<div>

Retrieves a paginated list of seller payouts matching the specified filter criteria. Supports filtering by payout date range and payout status, and sorting by payout date or amount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListPayoutsHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | No | Filter by `payoutDate` date range or `payoutStatus` value |
| `queries.offset` | <code>int</code> | No | Number of records to skip; default `0` |
| `queries.limit` | <code>int</code> | No | Records per page; default `20`, max `200` |
| `queries.sort` | <code>string[]</code> | No | Sort field for payout results |

**Returns:** `Payouts|error?`

**Sample code:**

```ballerina
finances:Payouts? result = check ebayClient->listPayouts(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["payoutStatus:{SUCCEEDED}"], 'limit: 3}
);
```

**Sample response:**

```json
{
  "total": 15,
  "offset": 0,
  "limit": 3,
  "href": "https://apiz.ebay.com/sell/finances/v1/payout?limit=3&offset=0",
  "next": "https://apiz.ebay.com/sell/finances/v1/payout?limit=3&offset=3",
  "payouts": [
    {
      "payoutId": "5000012345678",
      "payoutStatus": "SUCCEEDED",
      "payoutStatusDescription": "Funds sent",
      "payoutDate": "2024-06-20T08:00:00.000Z",
      "amount": {"value": "250.00", "currency": "USD"},
      "transactionCount": 3,
      "payoutInstrument": {
        "instrumentType": "BANK",
        "accountLastFourDigits": "1234",
        "nickname": "My Checking Account"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a payout</summary>

<div>

Retrieves the details of a single seller payout identified by its payout ID, including the payout status, amount, instrument, and associated transaction count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payoutId` | <code>string</code> | Yes | The unique identifier of the payout to retrieve |
| `headers` | <code>GetPayoutHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |

**Returns:** `Payout|error`

**Sample code:**

```ballerina
finances:Payout result = check ebayClient->getPayout(
    "5000012345678",
    {xEBAYCMARKETPLACEID: "EBAY_US"}
);
```

**Sample response:**

```json
{
  "payoutId": "5000012345678",
  "payoutStatus": "SUCCEEDED",
  "payoutStatusDescription": "Funds sent",
  "payoutDate": "2024-06-20T08:00:00.000Z",
  "amount": {"value": "250.00", "currency": "USD"},
  "totalAmount": {"value": "250.00", "currency": "USD"},
  "transactionCount": 3,
  "payoutInstrument": {
    "instrumentType": "BANK",
    "accountLastFourDigits": "1234",
    "nickname": "My Checking Account"
  }
}
```

</div>
</details>

<details>
<summary>Get payout summary</summary>

<div>

Returns summary-level totals for seller payouts that match the specified filter criteria, including the total payout count, transaction count, and aggregate payout amount.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetPayoutSummaryHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | No | Filter by `payoutDate` date range or `payoutStatus` |

**Returns:** `PayoutSummaryResponse|error`

**Sample code:**

```ballerina
finances:PayoutSummaryResponse result = check ebayClient->getPayoutSummary(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["payoutDate:[2024-12-17T00:00:01.000Z..2024-12-24T00:00:01.000Z]"]}
);
```

**Sample response:**

```json
{
  "payoutCount": 5,
  "transactionCount": 23,
  "amount": {"value": "1250.00", "currency": "USD"}
}
```

</div>
</details>

#### Transaction Operations

<details>
<summary>List transactions</summary>

<div>

Retrieves a paginated list of monetary transactions for the seller. Supports filtering by transaction date, type, status, buyer username, payout ID, order ID, or transaction ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListTransactionsHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | No | One or more filter expressions (e.g., `transactionStatus`, `transactionDate`, `payoutId`) |
| `queries.offset` | <code>int</code> | No | Number of records to skip; default `0` |
| `queries.limit` | <code>int</code> | No | Records per page; default `20`, max `200` |
| `queries.sort` | <code>string[]</code> | No | Sort field for transaction results |

**Returns:** `Transactions|error?`

**Sample code:**

```ballerina
finances:Transactions? result = check ebayClient->listTransactions(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["payoutId:{5000012345678}"], 'limit: 200, offset: 0}
);
```

**Sample response:**

```json
{
  "total": 3,
  "offset": 0,
  "limit": 200,
  "href": "https://apiz.ebay.com/sell/finances/v1/transaction?limit=200&offset=0",
  "transactions": [
    {
      "transactionId": "tx_001",
      "transactionType": "SALE",
      "transactionStatus": "PAYOUT",
      "transactionDate": "2024-06-18T14:22:00.000Z",
      "orderId": "12-34567-89012",
      "payoutId": "5000012345678",
      "amount": {"value": "79.99", "currency": "USD"},
      "bookingEntry": "CREDIT",
      "salesRecordReference": "0",
      "buyer": {"username": "buyer1234"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get transaction summary</summary>

<div>

Returns aggregate counts and amounts for monetary transactions matching the given filter criteria. The `transactionStatus` filter is required; all other filters are optional.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetTransactionSummaryHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |
| `queries.filter` | <code>string[]</code> | Yes | Required filter expressions; must include `transactionStatus` |

**Returns:** `TransactionSummaryResponse|error`

**Sample code:**

```ballerina
finances:TransactionSummaryResponse result = check ebayClient->getTransactionSummary(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {filter: ["transactionStatus:{PAYOUT}", "transactionDate:[2024-10-23T00:00:01.000Z..2024-11-09T00:00:01.000Z]"]}
);
```

**Sample response:**

```json
{
  "creditCount": 18,
  "creditAmount": {"value": "1430.50", "currency": "USD"},
  "creditBookingEntry": "CREDIT",
  "refundCount": 2,
  "refundAmount": {"value": "55.00", "currency": "USD"},
  "refundBookingEntry": "DEBIT",
  "nonSaleChargeCount": 3,
  "nonSaleChargeAmount": {"value": "12.75", "currency": "USD"},
  "nonSaleChargeBookingEntry": "DEBIT",
  "shippingLabelCount": 1,
  "shippingLabelAmount": {"value": "8.50", "currency": "USD"}
}
```

</div>
</details>

#### Seller Funds Operations

<details>
<summary>Get seller funds summary</summary>

<div>

Returns a summary of the seller's current fund balances: available funds ready for payout, funds currently processing, and funds on hold. Returns `()` with HTTP 204 if no unpaid funds exist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetSellerFundsSummaryHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>MarketplaceIdEnum</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |

**Returns:** `SellerFundsSummaryResponse|error?`

**Sample code:**

```ballerina
finances:SellerFundsSummaryResponse? result = check ebayClient->getSellerFundsSummary(
    {xEBAYCMARKETPLACEID: "EBAY_US"}
);
```

**Sample response:**

```json
{
  "availableFunds": {"value": "320.75", "currency": "USD"},
  "processingFunds": {"value": "89.50", "currency": "USD"},
  "fundsOnHold": {"value": "45.00", "currency": "USD"},
  "totalFunds": {"value": "455.25", "currency": "USD"}
}
```

</div>
</details>

#### Transfer Operations

<details>
<summary>Get a transfer</summary>

<div>

Retrieves details of a single `TRANSFER` transaction by its transfer ID, including the transfer amount, funding source, associated charges, and balance adjustment information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `transferId` | <code>string</code> | Yes | The unique identifier of the `TRANSFER` transaction to retrieve (same as the `transaction_id` returned when filtering transactions by `transactionType:TRANSFER`) |
| `headers` | <code>GetTransferHeaders</code> | Yes | Request headers including the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The seller's eBay marketplace (e.g., `"EBAY_US"`) |

**Returns:** `Transfer|error`

**Sample code:**

```ballerina
finances:Transfer result = check ebayClient->getTransfer(
    "transfer_98765",
    {xEBAYCMARKETPLACEID: "EBAY_US"}
);
```

**Sample response:**

```json
{
  "transferId": "transfer_98765",
  "transactionDate": "2024-06-10T09:15:00.000Z",
  "transferAmount": {"value": "35.00", "currency": "USD"},
  "fundingSource": {
    "type": "AVAILABLE_FUNDS",
    "brand": "eBay"
  },
  "transferDetail": {
    "totalChargeNetAmount": {"value": "35.00", "currency": "USD"},
    "charges": [
      {
        "chargeNetAmount": {"value": "35.00", "currency": "USD"}
      }
    ]
  }
}
```

</div>
</details>

#### Billing Activity Operations

<details>
<summary>List billing activities</summary>

<div>

Retrieves a paginated list of billing activity entries, including fees, credits, and promotional offers charged to or applied to the seller's account, filtered by date range and other criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBillingActivitiesHeaders</code> | No | Optional request headers |
| `headers.acceptLanguage` | <code>string</code> | No | Natural language and locale preference for the response; defaults to `en-US` |
| `queries.filter` | <code>string</code> | No | Filter expression; e.g., `transactionDate:[2024-01-01T00:00:00.000Z..2024-12-31T23:59:59.000Z]` |
| `queries.offset` | <code>string</code> | No | Number of records to skip |
| `queries.limit` | <code>string</code> | No | Records per page |
| `queries.sort` | <code>string</code> | No | Sort field for billing activity results |

**Returns:** `BillingActivityResponse|error`

**Sample code:**

```ballerina
finances:BillingActivityResponse result = check ebayClient->listBillingActivities({}, {
    filter: "transactionDate:[2024-01-01T00:00:00.000Z..2024-12-31T23:59:59.000Z]",
    'limit: "100",
    offset: "0"
});
```

**Sample response:**

```json
{
  "total": 12,
  "offset": 0,
  "limit": 100,
  "count": 12,
  "billingActivities": [
    {
      "billingTransactionId": "bta_001",
      "billingTransactionDate": "2024-06-18T12:00:00.000Z",
      "bookingEntry": "DEBIT",
      "feeType": "FinalValueFee",
      "feeTypeDescription": "Final Value Fee",
      "amount": {"value": "9.80", "currency": "USD"},
      "orderId": "12-34567-89012"
    },
    {
      "billingTransactionId": "bta_002",
      "billingTransactionDate": "2024-06-18T12:00:00.000Z",
      "bookingEntry": "DEBIT",
      "feeType": "FinalValueFeeFixedFeePerOrder",
      "feeTypeDescription": "Final Value Fee - Fixed Fee Per Order",
      "amount": {"value": "0.30", "currency": "USD"},
      "orderId": "12-34567-89012"
    }
  ]
}
```

</div>
</details>