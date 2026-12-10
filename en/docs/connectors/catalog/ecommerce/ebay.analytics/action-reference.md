---
connector: true
connector_name: "ebay.analytics"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Analytics connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve traffic reports, seller standards profiles, and customer service metrics for eBay seller analytics |

---

## Client

Provides access to eBay's Analytics API for retrieving seller performance data including traffic reports, seller standards profiles, and customer service metrics.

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.analytics;

analytics:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>",
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
};
analytics:Client client = check new (config);
```

### Operations

#### Customer Service Metrics

<details>
<summary>getCustomerServiceMetric</summary>

<div>

Returns benchmark data and a metric rating pertaining to a seller's customer service performance as compared to other sellers in the same peer group, for a given customer service metric type and evaluation period.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customerServiceMetricType` | <code>string</code> | Yes | The type of customer service metrics to retrieve. Supported values: `ITEM_NOT_AS_DESCRIBED`, `ITEM_NOT_RECEIVED` |
| `evaluationType` | <code>string</code> | Yes | The evaluation period for the performance metrics. See `EvaluationTypeEnum` for supported values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetCustomerServiceMetricQueries</code> | No | Query parameters; `evaluationMarketplaceId` specifies the eBay Marketplace ID to evaluate |

**Returns:** `GetCustomerServiceMetricResponse|error`

**Sample code:**

```ballerina
analytics:GetCustomerServiceMetricResponse metrics = check client->getCustomerServiceMetric(
    "ITEM_NOT_AS_DESCRIBED", "CURRENT", {}, {evaluationMarketplaceId: "EBAY_US"});
```

**Sample response:**

```json
{
  "marketplaceId": "EBAY_US",
  "evaluationCycle": {
    "evaluationType": "CURRENT",
    "evaluationDate": "2024-01-20T00:00:00.000Z",
    "startDate": "2023-10-20T07:00:00.000Z",
    "endDate": "2024-01-19T07:00:00.000Z"
  },
  "dimensionMetrics": [
    {
      "dimension": {
        "dimensionKey": "LISTING_CATEGORY",
        "name": "Electronics",
        "value": "293"
      },
      "metrics": [
        {
          "metricKey": "RATE",
          "value": "0.005",
          "benchmark": {
            "basis": "PEER_BENCHMARK",
            "rating": "LOW",
            "metadata": {
              "average": "0.012"
            }
          }
        }
      ]
    }
  ]
}
```

</div>
</details>

#### Seller Standards Profiles

<details>
<summary>findSellerStandardsProfiles</summary>

<div>

Returns standards profiles for all programs the seller participates in. Each profile contains the seller's overall standards level, evaluation reason, and per-metric details for a given program and cycle combination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FindSellerStandardsProfilesResponse|error`

**Sample code:**

```ballerina
analytics:FindSellerStandardsProfilesResponse profiles = check client->findSellerStandardsProfiles();
```

**Sample response:**

```json
{
  "standardsProfiles": [
    {
      "program": "PROGRAM_US",
      "defaultProgram": true,
      "standardsLevel": "TOP_RATED",
      "evaluationReason": "Seller level generated by standards monthly evaluation cycle.",
      "cycle": {
        "cycleType": "CURRENT",
        "evaluationMonth": "2024-01",
        "evaluationDate": "2024-01-20T00:00:00.000Z"
      },
      "metrics": [
        {
          "metricKey": "RATE",
          "value": "0.003"
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>getSellerStandardsProfile</summary>

<div>

Returns a single seller standards profile for the specified program and evaluation cycle, including the seller's overall standards level and all individual metric values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `cycle` | <code>string</code> | Yes | The cycle for which metrics will be retrieved. See `CycleTypeEnum` for supported values (e.g., `CURRENT`, `PROJECTED`) |
| `program` | <code>string</code> | Yes | The seller standards program for which metrics will be retrieved. See `ProgramEnum` for supported values (e.g., `PROGRAM_US`, `PROGRAM_UK`) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `StandardsProfile|error?`

**Sample code:**

```ballerina
analytics:StandardsProfile? profile = check client->getSellerStandardsProfile("CURRENT", "PROGRAM_US");
```

**Sample response:**

```json
{
  "program": "PROGRAM_US",
  "defaultProgram": true,
  "standardsLevel": "TOP_RATED",
  "evaluationReason": "Seller level generated by standards monthly evaluation cycle.",
  "cycle": {
    "cycleType": "CURRENT",
    "evaluationMonth": "2024-01",
    "evaluationDate": "2024-01-20T00:00:00.000Z"
  },
  "metrics": [
    {
      "metricKey": "TRANSACTION_COUNT",
      "value": "152"
    },
    {
      "metricKey": "COUNT",
      "value": "1"
    },
    {
      "metricKey": "RATE",
      "value": "0.0066",
      "benchmark": {
        "basis": "PEER_BENCHMARK",
        "rating": "LOW",
        "metadata": {
          "average": "0.0145"
        }
      }
    }
  ]
}
```

</div>
</details>

#### Traffic Reports

<details>
<summary>getTrafficReport</summary>

<div>

Returns data showing how buyers are engaging with the seller's listings, including impressions, click-through rates, listing views, and transaction counts. Results can be broken down by day or by individual listing, filtered by marketplace and date range, and sorted by any requested metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetTrafficReportQueries</code> | No | Query parameters to configure the report |
| `queries.dimension` | <code>string</code> | No | The dimension applied to the report metrics. Valid values: `DAY` or `LISTING` |
| `queries.metric` | <code>string</code> | No | Comma-separated list of metrics to include (e.g., `LISTING_IMPRESSION_TOTAL`, `CLICK_THROUGH_RATE`, `TRANSACTION`) |
| `queries.filter` | <code>string</code> | No | Refines the report by `date_range` (required), `marketplace_ids`, and `listing_ids` |
| `queries.sort` | <code>string</code> | No | Sorts the report by the specified metric; prepend `-` for descending order |

**Returns:** `Report|error`

**Sample code:**

```ballerina
string filter = string `marketplace_ids:{EBAY_US},date_range:[20240101..20240131]`;
analytics:Report report = check client->getTrafficReport({}, {
    dimension: "DAY",
    metric: "LISTING_IMPRESSION_TOTAL",
    filter: filter
});
```

**Sample response:**

```json
{
  "startDate": "2024-01-01T00:00:00.000Z",
  "endDate": "2024-01-31T00:00:00.000Z",
  "lastUpdatedDate": "2024-01-31T08:00:00.000Z",
  "header": {
    "dimensionKeys": [
      {
        "key": "DAY",
        "localizedName": "Day",
        "dataType": "DATE"
      }
    ],
    "metrics": [
      {
        "key": "LISTING_IMPRESSION_TOTAL",
        "localizedName": "Total listing impressions",
        "dataType": "LONG"
      }
    ]
  },
  "records": [
    {
      "dimensionValues": [
        {
          "value": "2024-01-01",
          "applicable": true
        }
      ],
      "metricValues": [
        {
          "value": 1245,
          "applicable": true
        }
      ]
    }
  ],
  "dimensionMetadata": []
}
```

</div>
</details>