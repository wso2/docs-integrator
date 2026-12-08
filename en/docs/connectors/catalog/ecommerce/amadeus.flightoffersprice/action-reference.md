---
connector: true
connector_name: "amadeus.flightoffersprice"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Amadeus Flight Offers Price connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Confirm the price and availability of flight offers before booking |

---

## Client

Confirms the final price and availability of flight offers before they are booked.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | Configurations related to client authentication |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/amadeus.flightoffersprice;

flightoffersprice:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
flightoffersprice:Client client = check new (config);
```

### Operations

#### Flight Offer Pricing

<details>
<summary>quoteAirOffers</summary>

<div>

Confirms the price and availability of one or more flight offers. Accepts a list of flight offers returned from a flight search and returns confirmed fares, booking requirements, and optional ancillary services such as extra bags or seat upgrades. Optionally includes sub-resources such as credit card fees, bag options, other services, and detailed fare rules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>QuoteAirOffersRequest</code> | Yes | List of criteria to confirm the price of dedicated flight offers. Contains the `data` field with a `FlightOfferPricingIn` record holding the flight offers to price |
| `headers` | <code>QuoteAirOffersHeaders</code> | No | Headers to be sent with the request. Defaults to `&#123;xHTTPMethodOverride: "GET"&#125;` |
| `queries` | <code>QuoteAirOffersQueries</code> | No | Query parameters: `include` to request sub-resources (`"credit-card-fees"`, `"bags"`, `"other-services"`, `"detailed-fare-rules"`); `forceClass` (default `false`) to force pricing with the booking class specified in the offer |

**Returns:** `QuoteAirOffersResponse|error`

**Sample code:**

```ballerina
flightoffersprice:QuoteAirOffersResponse quote = check client->quoteAirOffers({
    data: {
        'type: "flight-offers-pricing",
        flightOffers: [offer]
    }
});
```

To include bag options as a sub-resource:

```ballerina
flightoffersprice:QuoteAirOffersResponse withBags = check client->quoteAirOffers(
    {data: {'type: "flight-offers-pricing", flightOffers: [offer]}},
    {},
    {include: ["bags"]}
);
```

**Sample response:**

```json
{
  "warnings": [],
  "data": {
    "type": "flight-offers-pricing",
    "flightOffers": [
      {
        "type": "flight-offer",
        "id": "1",
        "source": "GDS",
        "instantTicketingRequired": false,
        "nonHomogeneous": false,
        "oneWay": false,
        "lastTicketingDate": "2024-07-02",
        "numberOfBookableSeats": 9,
        "itineraries": [
          {
            "duration": "PT14H15M",
            "segments": [
              {
                "departure": {
                  "iataCode": "SYD",
                  "terminal": "1",
                  "at": "2024-07-02T11:35:00"
                },
                "arrival": {
                  "iataCode": "MNL",
                  "terminal": "2",
                  "at": "2024-07-02T16:50:00"
                },
                "carrierCode": "PR",
                "number": "212",
                "aircraft": {
                  "code": "333"
                },
                "duration": "PT8H15M",
                "id": "1",
                "numberOfStops": 0,
                "blacklistedInEU": false
              }
            ]
          }
        ],
        "price": {
          "currency": "USD",
          "total": "1234.56",
          "base": "900.00",
          "fees": [
            {
              "amount": "0.00",
              "type": "SUPPLIER"
            }
          ],
          "taxes": [
            {
              "amount": "334.56",
              "code": "YQ"
            }
          ],
          "grandTotal": "1234.56"
        },
        "pricingOptions": {
          "fareType": ["PUBLISHED"],
          "includedCheckedBagsOnly": true
        },
        "validatingAirlineCodes": ["PR"],
        "travelerPricings": [
          {
            "travelerId": "1",
            "fareOption": "STANDARD",
            "travelerType": "ADULT",
            "price": {
              "currency": "USD",
              "total": "1234.56",
              "base": "900.00"
            },
            "fareDetailsBySegment": [
              {
                "segmentId": "1",
                "cabin": "ECONOMY",
                "fareBasis": "EOBAU",
                "class": "E",
                "includedCheckedBags": {
                  "quantity": 2
                }
              }
            ]
          }
        ]
      }
    ],
    "bookingRequirements": {
      "emailAddressRequired": true,
      "mobilePhoneNumberRequired": true,
      "travelerRequirements": [
        {
          "travelerId": "1",
          "dateOfBirthRequired": false,
          "documentRequired": false
        }
      ]
    }
  },
  "dictionaries": {
    "locations": {
      "SYD": {
        "cityCode": "SYD",
        "countryCode": "AU"
      },
      "MNL": {
        "cityCode": "MNL",
        "countryCode": "PH"
      }
    },
    "aircraft": {
      "333": "AIRBUS A330-300"
    },
    "currencies": {
      "USD": "US DOLLAR"
    },
    "carriers": {
      "PR": "PHILIPPINE AIRLINES"
    }
  }
}
```

</div>
</details>