---
connector: true
connector_name: "amadeus.flightcreateorders"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Amadeus Flightcreateorders connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Submit flight order creation requests to the Amadeus booking engine |

---

## Client

The `Client` creates flight orders with the Amadeus booking engine by submitting priced flight offers and traveler details, using OAuth 2.0 client credentials for authentication.

### Configuration

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | Configurations related to client authentication |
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
import ballerinax/amadeus.flightcreateorders;

flightcreateorders:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
flightcreateorders:Client client = check new (config);
```

### Operations

#### Flight Order Creation

<details>
<summary>createFlightOrder</summary>

<div>

Creates a flight order from one or more priced flight offers returned by the Amadeus Flight Offers Price API. The request must include at least one flight offer and one traveler with identity and contact details. Up to 18 travelers may be included in a single order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FlightOrderQuery</code> | Yes | List of elements needed to book a flight order, including priced flight offers and traveler information |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Success_Booking|error`

**Sample code:**

```ballerina
flightcreateorders:FlightOrderQuery payload = {
    data: {
        'type: "flight-order",
        flightOffers: flightOffers,
        travelers: [
            {
                id: "1",
                dateOfBirth: "1990-01-15",
                name: {firstName: "John", lastName: "Doe"},
                contact: {
                    emailAddress: "john.doe@example.com",
                    phones: [
                        {deviceType: "MOBILE", countryCallingCode: "1", number: "5551234567"}
                    ]
                }
            }
        ]
    }
};
flightcreateorders:Success_Booking result = check client->createFlightOrder(payload);
```

**Sample response:**

```json
{
  "meta": {
    "count": 1
  },
  "data": {
    "type": "flight-order",
    "id": "eJzTd9f39AA=",
    "flightOffers": [
      {
        "type": "flight-offer",
        "id": "1",
        "source": "GDS",
        "instantTicketingRequired": false,
        "nonHomogeneous": false,
        "oneWay": false,
        "lastTicketingDate": "2026-07-01",
        "numberOfBookableSeats": 9,
        "itineraries": [
          {
            "duration": "PT14H15M",
            "segments": [
              {
                "departure": {"iataCode": "SYD", "terminal": "1", "at": "2026-11-01T17:35:00"},
                "arrival": {"iataCode": "DXB", "terminal": "3", "at": "2026-11-01T22:20:00"},
                "carrierCode": "EK",
                "number": "415",
                "aircraft": {"code": "77W"},
                "operating": {"carrierCode": "EK"},
                "duration": "PT13H45M",
                "id": "1",
                "numberOfStops": 0,
                "blacklistedInEU": false
              }
            ]
          }
        ],
        "price": {
          "currency": "USD",
          "total": "843.50",
          "base": "710.00",
          "fees": [
            {"amount": "0.00", "type": "SUPPLIER"},
            {"amount": "0.00", "type": "TICKETING"}
          ],
          "grandTotal": "843.50"
        },
        "pricingOptions": {"fareType": ["PUBLISHED"], "includedCheckedBagsOnly": true},
        "validatingAirlineCodes": ["EK"],
        "travelerPricings": [
          {
            "travelerId": "1",
            "fareOption": "STANDARD",
            "travelerType": "ADULT",
            "price": {"currency": "USD", "total": "843.50", "base": "710.00"},
            "fareDetailsBySegment": [
              {
                "segmentId": "1",
                "cabin": "ECONOMY",
                "fareBasis": "YOWUS",
                "class": "Y",
                "includedCheckedBags": {"quantity": 1}
              }
            ]
          }
        ]
      }
    ],
    "travelers": [
      {
        "id": "1",
        "dateOfBirth": "1990-01-15",
        "name": {"firstName": "John", "lastName": "Doe"},
        "gender": "MALE",
        "contact": {
          "emailAddress": "john.doe@example.com",
          "phones": [
            {"deviceType": "MOBILE", "countryCallingCode": "1", "number": "5551234567"}
          ]
        }
      }
    ],
    "associatedRecords": [
      {
        "reference": "YQOQSM",
        "originSystemCode": "GDS",
        "creationDate": "2026-07-01T09:30:00.000",
        "flightOfferId": "1"
      }
    ]
  },
  "dictionaries": {
    "carriers": {
      "EK": "EMIRATES"
    },
    "aircraft": {
      "77W": "BOEING 777-300ER"
    },
    "currencies": {
      "USD": "US DOLLAR"
    },
    "locations": {
      "SYD": {"cityCode": "SYD", "countryCode": "AU"},
      "DXB": {"cityCode": "DXB", "countryCode": "AE"}
    }
  }
}
```

</div>
</details>