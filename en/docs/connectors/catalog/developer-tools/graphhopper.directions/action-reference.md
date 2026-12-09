---
connector: true
connector_name: "graphhopper.directions"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The GraphHopper Directions connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the GraphHopper Directions API for route planning, navigation, geocoding, map matching, matrix computation, route optimization, and location clustering |

---

## Client

The `Client` provides access to all GraphHopper Directions API capabilities, covering route planning, isochrone computation, travel time matrices, map matching, geocoding, vehicle routing optimization, location clustering, and custom profile management.

### Configuration

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `key` | <code>string</code> | Required | GraphHopper API key supplied as the `key` query parameter |

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting the `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the compression (accept-encoding) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the circuit breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional and absent fields as nilable types |

### Initializing the client

```ballerina
import ballerinax/graphhopper.directions;

directions:ApiKeysConfig config = {
    'key: "<API_KEY>"
};
directions:Client client = check new (config);
```

### Operations

#### Route Calculation

<details>
<summary>getRoute</summary>

<div>

Calculates a route between two or more waypoints via a GET request, returning turn-by-turn instructions, total distance, travel time, and optional path details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `point` | <code>string[]</code> | Yes | Route waypoints in `latitude,longitude` format; specify at least two (start and destination) |
| `profile` | <code>VehicleProfileId</code> | No | Routing profile (e.g., `"car"`, `"bike"`, `"foot"`) determining network, speed, and physical attributes |
| `elevation` | <code>boolean</code> | No | If `true`, include altitude as a third coordinate in route geometry; default `false` |
| `instructions` | <code>boolean</code> | No | If `true`, include turn-by-turn navigation instructions; default `true` |
| `locale` | <code>string</code> | No | Locale for turn instructions, e.g., `"de"` for German; default `"en"` |
| `optimize` | <code>string</code> | No | If `"true"`, reorder via-points to minimize total travel time; default `"false"` |
| `pointsEncoded` | <code>boolean</code> | No | If `true`, encode route geometry as a polyline string; default `true` |
| `calcPoints` | <code>boolean</code> | No | If `false`, skip geometry calculation; default `true` |
| `chDisable` | <code>boolean</code> | No | Set to `true` to enable flexible mode for custom models or heading constraints; default `false` |
| `pointHint` | <code>string[]</code> | No | Street-name hints to improve snapping accuracy for each corresponding point |
| `snapPrevention` | <code>string[]</code> | No | Road types to avoid when snapping, e.g., `"bridge"`, `"tunnel"`, `"ferry"` |
| `curbside` | <code>("any"&#124;"right"&#124;"left")[]</code> | No | Per-point curbside preference relative to the driver direction; requires motor vehicle profile |
| `heading` | <code>int:Signed32[]</code> | No | North-based clockwise headings (0–360°) to favour at corresponding points; requires `chDisable=true` |
| `headingPenalty` | <code>int:Signed32</code> | No | Time penalty in seconds for not obeying a specified heading; default `300` |
| `passThrough` | <code>boolean</code> | No | If `true`, avoid U-turns at via-points; requires `chDisable=true`; default `false` |
| `details` | <code>string[]</code> | No | Path detail keys to include, e.g., `"street_name"`, `"max_speed"`, `"surface"`, `"toll"` |
| `algorithm` | <code>"round_trip"&#124;"alternative_route"</code> | No | `"alternative_route"` returns multiple near-optimal routes; `"round_trip"` generates a circular tour |
| `roundTripDistance` | <code>int:Signed32</code> | No | Approximate length in meters for `algorithm=round_trip`; default `10000` |
| `roundTripSeed` | <code>int</code> | No | Random seed for `algorithm=round_trip` to vary the generated tour |
| `alternativeRouteMaxPaths` | <code>int:Signed32</code> | No | Maximum number of alternative routes to calculate; default `2` |
| `alternativeRouteMaxWeightFactor` | <code>decimal</code> | No | Maximum length factor for alternatives relative to the optimal route; default `1.4` |
| `alternativeRouteMaxShareFactor` | <code>decimal</code> | No | Maximum road-network similarity between alternative routes; default `0.6` |
| `debug` | <code>boolean</code> | No | If `true`, format the response output; default `false` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `RouteResponse|error`

**Sample code:**

```ballerina
directions:RouteResponse result = check client->getRoute(point = ["52.5170365,13.3888599", "52.512434,13.29779"], profile = "car");
```

**Sample response:**

```json
{
  "paths": [
    {
      "distance": 2345.6,
      "time": 187000,
      "points_encoded": true,
      "points": "gfp_Iqvp_@...",
      "bbox": [13.29779, 52.509535, 13.31543, 52.512434],
      "ascend": 12.5,
      "descend": 8.3,
      "instructions": [
        {
          "text": "Turn right onto Frankfurter Straße",
          "street_name": "Frankfurter Straße",
          "distance": 400.0,
          "time": 48000,
          "sign": 2,
          "interval": [0, 2]
        },
        {
          "text": "Arrive at destination",
          "distance": 0.0,
          "time": 0,
          "sign": 4,
          "interval": [5, 5]
        }
      ]
    }
  ],
  "info": {
    "took": 12,
    "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
  }
}
```

</div>
</details>

<details>
<summary>calculateRoute</summary>

<div>

Calculates a route using a POST request body, supporting the same options as `getRoute` plus custom routing models for fine-grained speed, priority, and area-based adjustments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RouteRequest</code> | Yes | Route calculation request; key fields include `points` (`decimal[][]` in [lon, lat] order), `profile`, `instructions`, `elevation`, `calcPoints`, `pointsEncoded`, `chDisable`, `customModel`, and `algorithm` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `RouteResponse|error`

**Sample code:**

```ballerina
directions:RouteRequest payload = {
    points: [[13.3888599, 52.5170365], [13.29779, 52.512434]],
    profile: "car",
    instructions: true
};
directions:RouteResponse result = check client->calculateRoute(payload);
```

**Sample response:**

```json
{
  "paths": [
    {
      "distance": 2345.6,
      "time": 187000,
      "points_encoded": true,
      "points": "gfp_Iqvp_@...",
      "bbox": [13.29779, 52.509535, 13.31543, 52.512434],
      "instructions": [
        {
          "text": "Continue onto Zollweg",
          "street_name": "Zollweg",
          "distance": 850.0,
          "time": 102000,
          "sign": 0,
          "interval": [2, 5]
        }
      ]
    }
  ],
  "info": {
    "took": 15,
    "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
  }
}
```

</div>
</details>

#### Isochrone Computation

<details>
<summary>getIsochrone</summary>

<div>

Computes an isochrone: one or more polygons representing the area reachable from a given point within a specified travel time or distance limit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `point` | <code>string</code> | Yes | Starting coordinate in `latitude,longitude` format |
| `profile` | <code>VehicleProfileId</code> | No | Routing profile (e.g., `"car"`, `"bike"`) determining travel speed and network |
| `timeLimit` | <code>int:Signed32</code> | No | Maximum travel time in seconds; default `600` |
| `distanceLimit` | <code>int:Signed32</code> | No | Maximum travel distance in meters; use instead of or alongside `timeLimit` |
| `buckets` | <code>int:Signed32</code> | No | Number of nested isochrone contours to generate, dividing the limit into equal intervals; default `1` |
| `reverseFlow` | <code>boolean</code> | No | If `true`, compute reach-to-point flow (how customers reach you) instead of point-to-reach; default `false` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `IsochroneResponse|error`

**Sample code:**

```ballerina
directions:IsochroneResponse result = check client->getIsochrone(point = "52.5170365,13.3888599", timeLimit = 900, profile = "car", buckets = 3);
```

**Sample response:**

```json
{
  "polygons": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[13.29779, 52.509535], [13.31543, 52.512434], [13.3888599, 52.5170365], [13.29779, 52.509535]]]
      },
      "properties": {
        "bucket": 0
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[13.25, 52.49], [13.42, 52.53], [13.3888599, 52.5170365], [13.25, 52.49]]]
      },
      "properties": {
        "bucket": 1
      }
    }
  ]
}
```

</div>
</details>

#### Matrix Computation

<details>
<summary>getMatrix</summary>

<div>

Computes a symmetrical or asymmetrical travel time, distance, and weight matrix for a set of points via a GET request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `point` | <code>string[]</code> | No | Symmetric matrix points in `latitude,longitude` format; specify at least 3; cannot be combined with `fromPoint`/`toPoint` |
| `fromPoint` | <code>string[]</code> | No | Origin points in `latitude,longitude` for an asymmetric matrix |
| `toPoint` | <code>string[]</code> | No | Destination points in `latitude,longitude` for an asymmetric matrix |
| `profile` | <code>VehicleProfileId</code> | No | Routing profile to determine travel times and distances |
| `outArray` | <code>string[]</code> | No | Arrays to include in the response: `"weights"`, `"times"`, `"distances"` |
| `failFast` | <code>boolean</code> | No | If `false`, compute partial results when some points are unroutable; default `true` |
| `pointHint` | <code>string[]</code> | No | Street-name hints for snapping symmetric `point` entries |
| `fromPointHint` | <code>string[]</code> | No | Street-name hints for snapping `fromPoint` entries |
| `toPointHint` | <code>string[]</code> | No | Street-name hints for snapping `toPoint` entries |
| `snapPrevention` | <code>string[]</code> | No | Road types to avoid when snapping, e.g., `"bridge"`, `"tunnel"` |
| `curbside` | <code>("any"&#124;"right"&#124;"left")[]</code> | No | Curbside preferences for symmetric `point` entries |
| `fromCurbside` | <code>("any"&#124;"right"&#124;"left")[]</code> | No | Curbside preferences for `fromPoint` entries |
| `toCurbside` | <code>("any"&#124;"right"&#124;"left")[]</code> | No | Curbside preferences for `toPoint` entries |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `MatrixResponse|error`

**Sample code:**

```ballerina
directions:MatrixResponse result = check client->getMatrix(
    point = ["52.5170365,13.3888599", "52.512434,13.29779", "52.509535,13.31543"],
    outArray = ["times", "distances"]
);
```

**Sample response:**

```json
{
  "times": [[0, 480, 720], [510, 0, 300], [740, 285, 0]],
  "distances": [[0, 4200, 7100], [4350, 0, 2800], [7200, 2750, 0]],
  "info": {
    "took": 35,
    "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
  }
}
```

</div>
</details>

<details>
<summary>calculateMatrix</summary>

<div>

Computes a travel time, distance, and weight matrix via a POST request body, supporting both symmetric and asymmetric point configurations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MatrixBody</code> | Yes | Matrix request body; either a `SymmetricalMatrixRequest` (with `points` as `decimal[][]` in [lon, lat] order) or a `MatrixRequest` (with `fromPoints` and `toPoints`) |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `MatrixResponse|error`

**Sample code:**

```ballerina
directions:MatrixBody payload = {
    points: [[13.3888599, 52.5170365], [13.29779, 52.512434], [13.31543, 52.509535]],
    profile: "car",
    outArrays: ["times", "distances"]
};
directions:MatrixResponse result = check client->calculateMatrix(payload);
```

**Sample response:**

```json
{
  "times": [[0, 480, 720], [510, 0, 300], [740, 285, 0]],
  "distances": [[0, 4200, 7100], [4350, 0, 2800], [7200, 2750, 0]],
  "info": {
    "took": 42,
    "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
  }
}
```

</div>
</details>

<details>
<summary>submitMatrixJob</summary>

<div>

Submits a matrix computation as an asynchronous job, returning a job ID that can be used to poll for the result with `getMatrixSolution`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MatrixCalculateBody</code> | Yes | Matrix job request body; either a `SymmetricalMatrixRequest` or a `MatrixRequest` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `JobId|error`

**Sample code:**

```ballerina
directions:MatrixCalculateBody payload = {
    points: [[13.3888599, 52.5170365], [13.29779, 52.512434]],
    profile: "car"
};
directions:JobId result = check client->submitMatrixJob(payload);
```

**Sample response:**

```json
{
  "job_id": "4b3e6bf9-8a1c-4b3e-b34a-8f7e3c1b2a4d"
}
```

</div>
</details>

<details>
<summary>getMatrixSolution</summary>

<div>

Retrieves the result of a previously submitted asynchronous matrix job. Poll until `status` is `"finished"` to access the full matrix solution.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The job ID received from `submitMatrixJob` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `MatrixJobResponse|error`

**Sample code:**

```ballerina
directions:MatrixJobResponse result = check client->getMatrixSolution("4b3e6bf9-8a1c-4b3e-b34a-8f7e3c1b2a4d");
```

**Sample response:**

```json
{
  "status": "finished",
  "solution": {
    "times": [[0, 480], [510, 0]],
    "distances": [[0, 4200], [4350, 0]],
    "info": {
      "took": 35,
      "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
    }
  }
}
```

</div>
</details>

#### GPX Map Matching

<details>
<summary>matchGpx</summary>

<div>

Map-matches a GPX track to the road network, snapping raw GPS coordinates to actual road segments and returning a corrected route response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>xml</code> | Yes | A GPX XML document containing the GPS track to map-match |
| `profile` | <code>VehicleProfileId</code> | No | Routing profile to use when snapping to the road network |
| `gpsAccuracy` | <code>int</code> | No | Precision of the GPS points in meters; affects snapping tolerance |
| `elevation` | <code>boolean</code> | No | If `true`, include altitude in route geometry; default `false` |
| `instructions` | <code>boolean</code> | No | If `true`, include turn-by-turn instructions; default `true` |
| `locale` | <code>string</code> | No | Locale for turn instructions; default `"en"` |
| `calcPoints` | <code>boolean</code> | No | If `false`, skip geometry calculation; default `true` |
| `pointsEncoded` | <code>boolean</code> | No | If `true`, encode route geometry as a polyline string; default `true` |
| `details` | <code>string[]</code> | No | Path detail keys to include, e.g., `"street_name"`, `"surface"` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `RouteResponse|error`

**Sample code:**

```ballerina
xml gpxData = xml `<gpx><trk><trkseg><trkpt lat="52.517" lon="13.389"/><trkpt lat="52.512" lon="13.298"/></trkseg></trk></gpx>`;
directions:RouteResponse result = check client->matchGpx(gpxData, profile = "car");
```

**Sample response:**

```json
{
  "paths": [
    {
      "distance": 7823.4,
      "time": 621000,
      "points_encoded": true,
      "points": "mfp_Iqvp_@...",
      "instructions": [
        {
          "text": "Continue onto Hauptstraße",
          "street_name": "Hauptstraße",
          "distance": 7823.4,
          "time": 621000,
          "sign": 0,
          "interval": [0, 10]
        }
      ]
    }
  ],
  "info": {
    "took": 28,
    "copyrights": ["GraphHopper", "OpenStreetMap contributors"]
  }
}
```

</div>
</details>

#### Geocoding

<details>
<summary>getGeocode</summary>

<div>

Performs forward geocoding (address to coordinates) or reverse geocoding (coordinates to address), returning a ranked list of matching locations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | No | Search query for forward geocoding (e.g., `"Berlin, Germany"`); required for forward geocoding |
| `point` | <code>string</code> | No | Location bias in `latitude,longitude` for forward geocoding, or the lookup coordinate for reverse geocoding |
| `reverse` | <code>boolean</code> | No | If `true`, perform reverse geocoding; `point` must be provided and `q` must not be used; default `false` |
| `locale` | <code>string</code> | No | Language for results (e.g., `"de"`, `"fr"`); default `"en - for the default provider"` |
| `limit` | <code>int:Signed32</code> | No | Maximum number of results to return; default `5` |
| `provider` | <code>string</code> | No | Geocoding provider: `"default"`, `"nominatim"`, `"gisgraphy"`, or `"opencagedata"`; default `"default"` |
| `debug` | <code>boolean</code> | No | If `true`, format the response output; default `false` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `GeocodingResponse|error`

**Sample code:**

```ballerina
directions:GeocodingResponse result = check client->getGeocode(q = "Berlin, Germany", 'limit = 3);
```

**Sample response:**

```json
{
  "hits": [
    {
      "name": "Berlin",
      "country": "Germany",
      "city": "Berlin",
      "state": "Berlin",
      "postcode": "10117",
      "street": "Unter den Linden",
      "point": {
        "lat": 52.5170365,
        "lng": 13.3888599
      },
      "osm_id": 62422,
      "osm_type": "R",
      "osm_key": "place"
    }
  ],
  "took": 5
}
```

</div>
</details>

#### Route Optimization (VRP)

<details>
<summary>solveVrp</summary>

<div>

Synchronously solves a vehicle routing problem (VRP), optimizing stop assignments and sequencing across a fleet of vehicles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OptimizationRequest</code> | Yes | VRP request including `vehicles`, `services` or `shipments`, optional `vehicleTypes`, `objectives`, `relations`, and `costMatrices` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `OptimizationResponse|error`

**Sample code:**

```ballerina
directions:OptimizationRequest payload = {
    vehicles: [{vehicleId: "van-1", startAddress: {locationId: "depot", lat: 52.5170365, lon: 13.3888599}}],
    services: [{id: "order-1", address: {locationId: "customer-1", lat: 52.512434, lon: 13.29779}}]
};
directions:OptimizationResponse result = check client->solveVrp(payload);
```

**Sample response:**

```json
{
  "status": "finished",
  "waiting_time_in_queue": 0,
  "processing_time": 1240,
  "copyrights": ["GraphHopper"],
  "solution": {
    "distance": 15200,
    "transport_time": 1860,
    "completion_time": 2100,
    "no_vehicles": 1,
    "no_unassigned": 0,
    "routes": [
      {
        "vehicle_id": "van-1",
        "distance": 15200,
        "transport_time": 1860,
        "activities": [
          {"type": "start", "location_id": "depot"},
          {"type": "service", "id": "order-1", "location_id": "customer-1"},
          {"type": "end", "location_id": "depot"}
        ]
      }
    ],
    "unassigned": {
      "services": [],
      "shipments": []
    }
  }
}
```

</div>
</details>

<details>
<summary>submitVrpJob</summary>

<div>

Submits a vehicle routing problem as an asynchronous optimization job, returning a job ID to retrieve the solution later with `getVrpSolution`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OptimizationRequest</code> | Yes | VRP request including `vehicles`, `services` or `shipments`, optional `vehicleTypes`, `objectives`, `relations`, and `costMatrices` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `JobId|error`

**Sample code:**

```ballerina
directions:OptimizationRequest payload = {
    vehicles: [{vehicleId: "van-1", startAddress: {locationId: "depot", lat: 52.5170365, lon: 13.3888599}}],
    services: [{id: "order-1", address: {locationId: "customer-1", lat: 52.512434, lon: 13.29779}}]
};
directions:JobId result = check client->submitVrpJob(payload);
```

**Sample response:**

```json
{
  "job_id": "7c2f4e91-3d5b-4a7e-c56b-9g8d4e3c5b6e"
}
```

</div>
</details>

<details>
<summary>getVrpSolution</summary>

<div>

Retrieves the solution of a previously submitted asynchronous VRP optimization job. Poll until `status` is `"finished"` to access the full route assignments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The job ID received from `submitVrpJob` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `OptimizationResponse|error`

**Sample code:**

```ballerina
directions:OptimizationResponse result = check client->getVrpSolution("7c2f4e91-3d5b-4a7e-c56b-9g8d4e3c5b6e");
```

**Sample response:**

```json
{
  "status": "finished",
  "waiting_time_in_queue": 0,
  "processing_time": 2341,
  "copyrights": ["GraphHopper"],
  "solution": {
    "distance": 15200,
    "transport_time": 1860,
    "completion_time": 2100,
    "no_vehicles": 1,
    "no_unassigned": 0,
    "routes": [
      {
        "vehicle_id": "van-1",
        "distance": 15200,
        "transport_time": 1860,
        "activities": [
          {"type": "start", "location_id": "depot"},
          {"type": "service", "id": "order-1", "location_id": "customer-1"},
          {"type": "end", "location_id": "depot"}
        ]
      }
    ],
    "unassigned": {
      "services": [],
      "shipments": []
    }
  }
}
```

</div>
</details>

#### Location Clustering

<details>
<summary>solveClustering</summary>

<div>

Synchronously solves a location clustering problem, partitioning customers into groups subject to quantity constraints and optional geographic centers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ClusterRequest</code> | Yes | Clustering request including `customers` (each with an `address` and optional `quantity`), `configuration` (with `clustering` settings for `numClusters`, `minQuantity`, `maxQuantity` and optional `routing`), and optional pre-defined `clusters` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ClusterResponse|error`

**Sample code:**

```ballerina
directions:ClusterRequest payload = {
    customers: [
        {id: "c1", address: {lat: 52.5170365, lon: 13.3888599}, quantity: 1},
        {id: "c2", address: {lat: 52.512434, lon: 13.29779}, quantity: 1},
        {id: "c3", address: {lat: 52.509535, lon: 13.31543}, quantity: 1}
    ],
    configuration: {clustering: {numClusters: 2}}
};
directions:ClusterResponse result = check client->solveClustering(payload);
```

**Sample response:**

```json
{
  "status": "finished",
  "waiting_time_in_queue": 0,
  "processing_time": 342,
  "copyrights": ["GraphHopper"],
  "clusters": [
    {
      "quantity": 2.0,
      "ids": ["c1", "c3"]
    },
    {
      "quantity": 1.0,
      "ids": ["c2"]
    }
  ]
}
```

</div>
</details>

<details>
<summary>submitClusteringJob</summary>

<div>

Submits a location clustering problem as an asynchronous job, returning a job ID to retrieve the solution with `getClusteringSolution`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ClusterRequest</code> | Yes | Clustering request including `customers`, cluster `configuration`, and optional pre-defined `clusters` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `JobId|error`

**Sample code:**

```ballerina
directions:ClusterRequest payload = {
    customers: [
        {id: "c1", address: {lat: 52.5170365, lon: 13.3888599}, quantity: 1},
        {id: "c2", address: {lat: 52.512434, lon: 13.29779}, quantity: 1}
    ],
    configuration: {clustering: {numClusters: 2}}
};
directions:JobId result = check client->submitClusteringJob(payload);
```

**Sample response:**

```json
{
  "job_id": "9e4a2c71-5f7d-4b8f-d78c-0h9e5f4d7c8f"
}
```

</div>
</details>

<details>
<summary>getClusteringSolution</summary>

<div>

Retrieves the solution of a previously submitted asynchronous clustering job. Poll until `status` is `"finished"` to access the cluster assignments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The job ID received from `submitClusteringJob` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ClusterResponse|error`

**Sample code:**

```ballerina
directions:ClusterResponse result = check client->getClusteringSolution("9e4a2c71-5f7d-4b8f-d78c-0h9e5f4d7c8f");
```

**Sample response:**

```json
{
  "status": "finished",
  "waiting_time_in_queue": 0,
  "processing_time": 580,
  "copyrights": ["GraphHopper"],
  "clusters": [
    {
      "quantity": 5.0,
      "ids": ["customer-1", "customer-2", "customer-3", "customer-4", "customer-5"]
    },
    {
      "quantity": 4.0,
      "ids": ["customer-6", "customer-7", "customer-8", "customer-9"]
    }
  ]
}
```

</div>
</details>

#### Custom Routing Profiles

<details>
<summary>listProfiles</summary>

<div>

Lists all custom routing profiles associated with the API key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ProfileGetResponse|error`

**Sample code:**

```ballerina
directions:ProfileGetResponse result = check client->listProfiles();
```

**Sample response:**

```json
[
  {
    "id": "my-custom-car",
    "profile": "car",
    "custom_model": {
      "speed": [{"if": "true", "limit_to": 80}],
      "distance_influence": 70
    }
  }
]
```

</div>
</details>

<details>
<summary>createProfile</summary>

<div>

Synchronously creates a new custom routing profile based on a built-in profile with optional speed, priority, and area-based customizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProfileRequest</code> | Yes | Profile creation request including the base `profile` (`"car"`, `"bike"`, `"foot"`, etc.), optional geographic `bounds` (as `BBox` or `FeatureCollection`), and `customModel` with speed, priority, and distance-influence adjustments |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ProfileResponse|error`

**Sample code:**

```ballerina
directions:ProfileRequest payload = {
    profile: "car",
    customModel: {
        speed: [{"if": "true", "limit_to": 80}],
        distanceInfluence: 100.0
    }
};
directions:ProfileResponse result = check client->createProfile(payload);
```

**Sample response:**

```json
{
  "id": "my-custom-car",
  "profile": "car",
  "custom_model": {
    "speed": [{"if": "true", "limit_to": 80}],
    "distance_influence": 100.0
  }
}
```

</div>
</details>

<details>
<summary>submitProfileJob</summary>

<div>

Submits a custom routing profile creation as an asynchronous job, returning a job ID to retrieve the finished profile with `getProfileSolution`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProfileRequest</code> | Yes | Profile job request including the base `profile`, optional geographic `bounds`, and `customModel` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `JobId|error`

**Sample code:**

```ballerina
directions:ProfileRequest payload = {
    profile: "car",
    customModel: {speed: [{"if": "true", "limit_to": 80}]}
};
directions:JobId result = check client->submitProfileJob(payload);
```

**Sample response:**

```json
{
  "job_id": "2a8b6d43-7e1c-4f9a-e89d-1i0f6g5e8d9g"
}
```

</div>
</details>

<details>
<summary>getProfileSolution</summary>

<div>

Retrieves the result of a previously submitted asynchronous profile creation job. Poll until `status` is `"finished"` to access the created profile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The job ID received from `submitProfileJob` |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ProfileJobResponse|error`

**Sample code:**

```ballerina
directions:ProfileJobResponse result = check client->getProfileSolution("2a8b6d43-7e1c-4f9a-e89d-1i0f6g5e8d9g");
```

**Sample response:**

```json
{
  "status": "finished",
  "solution": {
    "id": "my-custom-car",
    "profile": "car",
    "custom_model": {
      "speed": [{"if": "true", "limit_to": 80}],
      "distance_influence": 70
    }
  }
}
```

</div>
</details>

<details>
<summary>deleteProfile</summary>

<div>

Deletes a custom routing profile by its ID, removing it from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `profileId` | <code>string</code> | Yes | The ID of the custom routing profile to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `DeleteProfileResponse|error`

**Sample code:**

```ballerina
directions:DeleteProfileResponse result = check client->deleteProfile("my-custom-car");
```

**Sample response:**

```json
{
  "status": "success"
}
```

</div>
</details>
