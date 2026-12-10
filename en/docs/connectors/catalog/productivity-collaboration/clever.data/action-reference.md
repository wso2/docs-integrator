---
connector: true
connector_name: "clever.data"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Clever Data connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with districts, schools, terms, courses, sections, students, teachers, assignments, submissions, attendance records, and change events through the Clever Data API. |

---

## Client

Provides access to the Clever Data API, letting applications read and manage education roster data such as districts, schools, courses, sections, students, teachers, assignments, submissions, and attendance records.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting forwarded/x-forwarded header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (accept-encoding) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional and absent fields are handled as nilable types |

### Initializing the client

```ballerina
import ballerinax/clever.data;

data:ConnectionConfig config = {
    auth: {token: "<bearer-token>"}
};
data:Client client = check new (config);
```

### Operations

#### Districts

<details>
<summary>getDistricts</summary>

<div>

Returns a list of districts the application can access.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictsResponse|error`

**Sample code:**

```ballerina
data:DistrictsResponse result = check client->getDistricts();
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8c2",
        "name": "Demo District",
        "state": "running",
        "sisType": "Infinite Campus",
        "portalUrl": "https://clever.com/oauth/authorize",
        "lastSync": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
      "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/districts"}]
}
```

</div>
</details>

<details>
<summary>getDistrict</summary>

<div>

Returns a single district by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the district |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrict("59e68d842f56b6080000b8c2");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running",
    "sisType": "Infinite Campus",
    "lmsType": "canvas",
    "lmsState": "success",
    "portalUrl": "https://clever.com/oauth/authorize",
    "lastSync": "2024-09-01T12:00:00.000Z",
    "launchDate": "2022-08-15"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

#### Schools

<details>
<summary>getSchools</summary>

<div>

Returns a paginated list of all schools accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolsResponse|error`

**Sample code:**

```ballerina
data:SchoolsResponse result = check client->getSchools(queries = {'limit: 50});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8c5",
        "name": "Lincoln Elementary",
        "district": "59e68d842f56b6080000b8c2",
        "schoolNumber": "001",
        "phone": "(555) 555-1234",
        "created": "2024-01-15T00:00:00.000Z",
        "lastModified": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"}],
      "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/schools"},
    {"rel": "next", "uri": "/v3.1/schools?starting_after=59e68d842f56b6080000b8c5"}
  ]
}
```

</div>
</details>

<details>
<summary>getSchool</summary>

<div>

Returns a single school by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolResponse|error`

**Sample code:**

```ballerina
data:SchoolResponse result = check client->getSchool("59e68d842f56b6080000b8c5");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c5",
    "name": "Lincoln Elementary",
    "district": "59e68d842f56b6080000b8c2",
    "schoolNumber": "001",
    "sisId": "12345",
    "phone": "(555) 555-1234",
    "lowGrade": "Kindergarten",
    "highGrade": "5",
    "created": "2024-01-15T00:00:00.000Z",
    "lastModified": "2024-09-01T12:00:00.000Z"
  },
  "links": [
    {"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"},
    {"rel": "district", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/district"}
  ],
  "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
}
```

</div>
</details>

<details>
<summary>getDistrictForSchool</summary>

<div>

Returns the district that the specified school belongs to.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrictForSchool("59e68d842f56b6080000b8c5");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running",
    "sisType": "Infinite Campus"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

<details>
<summary>getCoursesForSchool</summary>

<div>

Returns a paginated list of courses associated with the specified school.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `CoursesResponse|error`

**Sample code:**

```ballerina
data:CoursesResponse result = check client->getCoursesForSchool("59e68d842f56b6080000b8c5");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8e1",
        "name": "Algebra I",
        "number": "MATH101",
        "district": "59e68d842f56b6080000b8c2"
      },
      "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"}],
      "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/courses"}]
}
```

</div>
</details>

<details>
<summary>getSectionsForSchool</summary>

<div>

Returns a paginated list of sections taught at the specified school.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSectionsForSchool("59e68d842f56b6080000b8c5", queries = {'limit: 50});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "subject": "math",
        "grade": "9",
        "period": "3",
        "lastModified": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/sections"},
    {"rel": "next", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/sections?starting_after=59e68d842f56b6080000b8f1"}
  ]
}
```

</div>
</details>

<details>
<summary>getTermsForSchool</summary>

<div>

Returns a paginated list of academic terms associated with the specified school.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `TermsResponse|error`

**Sample code:**

```ballerina
data:TermsResponse result = check client->getTermsForSchool("59e68d842f56b6080000b8c5");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8d1",
        "name": "Fall 2024",
        "district": "59e68d842f56b6080000b8c2",
        "startDate": "2024-09-03",
        "endDate": "2024-12-20"
      },
      "links": [{"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"}],
      "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/terms"}]
}
```

</div>
</details>

<details>
<summary>getUsersForSchool</summary>

<div>

Returns a paginated list of users (students, teachers, and staff) associated with the specified school.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the school |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `role` | <code>"staff" &#124; "student" &#124; "teacher"</code> | No | Restrict the results to users with this role |
| `primary` | <code>"" &#124; "true"</code> | No | Set to `true` to return only users whose relationship to the entity is marked as primary |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getUsersForSchool("59e68d842f56b6080000b8c5", queries = {role: "student"});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b921",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Alex", "last": "Johnson"},
        "email": "alex.johnson@demo-school.edu",
        "lastModified": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b921"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b921"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5/users"}]
}
```

</div>
</details>

#### Terms

<details>
<summary>getTerms</summary>

<div>

Returns a paginated list of all academic terms accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `TermsResponse|error`

**Sample code:**

```ballerina
data:TermsResponse result = check client->getTerms(queries = {'limit: 20});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8d1",
        "name": "Fall 2024",
        "district": "59e68d842f56b6080000b8c2",
        "startDate": "2024-09-03",
        "endDate": "2024-12-20"
      },
      "links": [{"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"}],
      "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/terms"},
    {"rel": "next", "uri": "/v3.1/terms?starting_after=59e68d842f56b6080000b8d1"}
  ]
}
```

</div>
</details>

<details>
<summary>getTerm</summary>

<div>

Returns a single academic term by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the term |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `TermResponse|error`

**Sample code:**

```ballerina
data:TermResponse result = check client->getTerm("59e68d842f56b6080000b8d1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8d1",
    "name": "Fall 2024",
    "district": "59e68d842f56b6080000b8c2",
    "startDate": "2024-09-03",
    "endDate": "2024-12-20"
  },
  "links": [
    {"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"},
    {"rel": "district", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1/district"},
    {"rel": "schools", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1/schools"},
    {"rel": "sections", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1/sections"}
  ],
  "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"
}
```

</div>
</details>

<details>
<summary>getDistrictForTerm</summary>

<div>

Returns the district associated with the specified academic term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the term |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrictForTerm("59e68d842f56b6080000b8d1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

<details>
<summary>getSectionsForTerm</summary>

<div>

Returns a paginated list of sections associated with the specified academic term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the term |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSectionsForTerm("59e68d842f56b6080000b8d1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "subject": "math",
        "grade": "9"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1/sections"}]
}
```

</div>
</details>

<details>
<summary>getSchoolsForTerm</summary>

<div>

Returns a paginated list of schools associated with the specified academic term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the term |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolsResponse|error`

**Sample code:**

```ballerina
data:SchoolsResponse result = check client->getSchoolsForTerm("59e68d842f56b6080000b8d1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8c5",
        "name": "Lincoln Elementary",
        "district": "59e68d842f56b6080000b8c2",
        "schoolNumber": "001"
      },
      "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"}],
      "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1/schools"}]
}
```

</div>
</details>

#### Courses

<details>
<summary>getCourses</summary>

<div>

Returns a paginated list of all courses accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `CoursesResponse|error`

**Sample code:**

```ballerina
data:CoursesResponse result = check client->getCourses(queries = {'limit: 20});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8e1",
        "name": "Algebra I",
        "number": "MATH101",
        "district": "59e68d842f56b6080000b8c2"
      },
      "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"}],
      "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/courses"},
    {"rel": "next", "uri": "/v3.1/courses?starting_after=59e68d842f56b6080000b8e1"}
  ]
}
```

</div>
</details>

<details>
<summary>getCourse</summary>

<div>

Returns a single course by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the course |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `CourseResponse|error`

**Sample code:**

```ballerina
data:CourseResponse result = check client->getCourse("59e68d842f56b6080000b8e1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8e1",
    "name": "Algebra I",
    "number": "MATH101",
    "district": "59e68d842f56b6080000b8c2"
  },
  "links": [
    {"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"},
    {"rel": "district", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/district"},
    {"rel": "schools", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/schools"},
    {"rel": "sections", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/sections"}
  ],
  "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"
}
```

</div>
</details>

<details>
<summary>getDistrictForCourse</summary>

<div>

Returns the district associated with the specified course.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the course |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrictForCourse("59e68d842f56b6080000b8e1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

<details>
<summary>getResourcesForCourse</summary>

<div>

Returns a paginated list of resources linked to the specified course.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the course |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `ResourcesResponse|error`

**Sample code:**

```ballerina
data:ResourcesResponse result = check client->getResourcesForCourse("59e68d842f56b6080000b8e1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b911",
        "title": "Khan Academy",
        "resourceId": "khan-academy-math",
        "district": "59e68d842f56b6080000b8c2",
        "roles": ["teacher", "student"],
        "created": "2024-01-01T00:00:00.000Z"
      }
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/resources"}]
}
```

</div>
</details>

<details>
<summary>getSchoolsForCourse</summary>

<div>

Returns a paginated list of schools that offer the specified course.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the course |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolsResponse|error`

**Sample code:**

```ballerina
data:SchoolsResponse result = check client->getSchoolsForCourse("59e68d842f56b6080000b8e1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8c5",
        "name": "Lincoln Elementary",
        "district": "59e68d842f56b6080000b8c2",
        "schoolNumber": "001"
      },
      "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"}],
      "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/schools"}]
}
```

</div>
</details>

<details>
<summary>getSectionsForCourse</summary>

<div>

Returns a paginated list of sections that are instances of the specified course.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the course |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSectionsForCourse("59e68d842f56b6080000b8e1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "course": "59e68d842f56b6080000b8e1",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "subject": "math",
        "grade": "9"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1/sections"}]
}
```

</div>
</details>

#### Sections

<details>
<summary>getSections</summary>

<div>

Returns a paginated list of all sections accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSections(queries = {'limit: 50});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "course": "59e68d842f56b6080000b8e1",
        "subject": "math",
        "grade": "9",
        "period": "3",
        "sisId": "ALG-P3",
        "created": "2024-08-01T00:00:00.000Z",
        "lastModified": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/sections"},
    {"rel": "next", "uri": "/v3.1/sections?starting_after=59e68d842f56b6080000b8f1"}
  ]
}
```

</div>
</details>

<details>
<summary>getSection</summary>

<div>

Returns a single section by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionResponse|error`

**Sample code:**

```ballerina
data:SectionResponse result = check client->getSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8f1",
    "name": "Algebra I - Period 3",
    "school": "59e68d842f56b6080000b8c5",
    "district": "59e68d842f56b6080000b8c2",
    "course": "59e68d842f56b6080000b8e1",
    "teacher": "59e68d842f56b6080000b901",
    "teachers": ["59e68d842f56b6080000b901"],
    "students": ["59e68d842f56b6080000b921", "59e68d842f56b6080000b922"],
    "subject": "math",
    "grade": "9",
    "period": "3",
    "sisId": "ALG-P3",
    "created": "2024-08-01T00:00:00.000Z",
    "lastModified": "2024-09-01T12:00:00.000Z"
  },
  "links": [
    {"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"},
    {"rel": "district", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/district"},
    {"rel": "school", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/school"},
    {"rel": "course", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/course"},
    {"rel": "users", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/users"}
  ],
  "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
}
```

</div>
</details>

<details>
<summary>getCourseForSection</summary>

<div>

Returns the course associated with the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `CourseResponse|error`

**Sample code:**

```ballerina
data:CourseResponse result = check client->getCourseForSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8e1",
    "name": "Algebra I",
    "number": "MATH101",
    "district": "59e68d842f56b6080000b8c2"
  },
  "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"}],
  "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"
}
```

</div>
</details>

<details>
<summary>getDistrictForSection</summary>

<div>

Returns the district associated with the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrictForSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

<details>
<summary>getSchoolForSection</summary>

<div>

Returns the school where the specified section is taught.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolResponse|error`

**Sample code:**

```ballerina
data:SchoolResponse result = check client->getSchoolForSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c5",
    "name": "Lincoln Elementary",
    "district": "59e68d842f56b6080000b8c2",
    "schoolNumber": "001"
  },
  "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"}],
  "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
}
```

</div>
</details>

<details>
<summary>getTermForSection</summary>

<div>

Returns the academic term associated with the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `TermResponse|error`

**Sample code:**

```ballerina
data:TermResponse result = check client->getTermForSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8d1",
    "name": "Fall 2024",
    "district": "59e68d842f56b6080000b8c2",
    "startDate": "2024-09-03",
    "endDate": "2024-12-20"
  },
  "links": [{"rel": "self", "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"}],
  "uri": "/v3.1/terms/59e68d842f56b6080000b8d1"
}
```

</div>
</details>

<details>
<summary>getResourcesForSection</summary>

<div>

Returns a paginated list of resources linked to the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `ResourcesResponse|error`

**Sample code:**

```ballerina
data:ResourcesResponse result = check client->getResourcesForSection("59e68d842f56b6080000b8f1");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b911",
        "title": "Khan Academy",
        "resourceId": "khan-academy-math",
        "district": "59e68d842f56b6080000b8c2",
        "roles": ["teacher", "student"]
      }
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/resources"}]
}
```

</div>
</details>

<details>
<summary>getUsersForSection</summary>

<div>

Returns a paginated list of users (students and teachers) enrolled in or teaching the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the section |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `role` | <code>"student" &#124; "teacher"</code> | No | Restrict the results to users with this role |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getUsersForSection("59e68d842f56b6080000b8f1", queries = {role: "student"});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b921",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Alex", "last": "Johnson"},
        "email": "alex.johnson@demo-school.edu",
        "lastModified": "2024-09-01T12:00:00.000Z"
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b921"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b921"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/users"}]
}
```

</div>
</details>

#### Users

<details>
<summary>getUsers</summary>

<div>

Returns a paginated list of all users (students, teachers, staff, contacts, and district admins) accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `count` | <code>"" &#124; "true" &#124; "false" &#124; "undefined"</code> | No | If "true", returns a CountResponse instead of the normal list response |
| `role` | <code>"contact" &#124; "district_admin" &#124; "staff" &#124; "student" &#124; "teacher"</code> | No | Restrict the results to users with this role |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getUsers(queries = {role: "teacher", 'limit: 25});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b901",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Jane", "last": "Smith"},
        "email": "jane.smith@demo-school.edu",
        "created": "2024-01-10T00:00:00.000Z",
        "lastModified": "2024-09-01T12:00:00.000Z",
        "roles": {
          "teacher": {
            "school": "59e68d842f56b6080000b8c5",
            "sisId": "TCH-001",
            "teacherNumber": "1042"
          }
        }
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b901"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/users"},
    {"rel": "next", "uri": "/v3.1/users?starting_after=59e68d842f56b6080000b901"}
  ]
}
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Returns a single user by their ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UserResponse|error`

**Sample code:**

```ballerina
data:UserResponse result = check client->getUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b901",
    "district": "59e68d842f56b6080000b8c2",
    "name": {"first": "Jane", "middle": "A.", "last": "Smith"},
    "email": "jane.smith@demo-school.edu",
    "created": "2024-01-10T00:00:00.000Z",
    "lastModified": "2024-09-01T12:00:00.000Z",
    "roles": {
      "teacher": {
        "school": "59e68d842f56b6080000b8c5",
        "schools": ["59e68d842f56b6080000b8c5"],
        "sisId": "TCH-001",
        "teacherNumber": "1042"
      }
    }
  },
  "links": [
    {"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901"},
    {"rel": "district", "uri": "/v3.1/users/59e68d842f56b6080000b901/district"},
    {"rel": "schools", "uri": "/v3.1/users/59e68d842f56b6080000b901/schools"},
    {"rel": "sections", "uri": "/v3.1/users/59e68d842f56b6080000b901/sections"}
  ],
  "uri": "/v3.1/users/59e68d842f56b6080000b901"
}
```

</div>
</details>

<details>
<summary>getDistrictForUser</summary>

<div>

Returns the district associated with the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `DistrictResponse|error`

**Sample code:**

```ballerina
data:DistrictResponse result = check client->getDistrictForUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b8c2",
    "name": "Demo District",
    "state": "running"
  },
  "links": [{"rel": "self", "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"}],
  "uri": "/v3.1/districts/59e68d842f56b6080000b8c2"
}
```

</div>
</details>

<details>
<summary>getContactsForUser</summary>

<div>

Returns a paginated list of contacts associated with the specified user (applicable to student users).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getContactsForUser("59e68d842f56b6080000b921");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b931",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Maria", "last": "Johnson"},
        "email": "maria.johnson@email.com",
        "roles": {
          "contact": {
            "phone": "(555) 555-9876",
            "phoneType": "Cell",
            "studentRelationships": [
              {"student": "59e68d842f56b6080000b921", "relationship": "Parent", "type": "Parent/Guardian"}
            ]
          }
        }
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b931"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b931"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b921/mycontacts"}]
}
```

</div>
</details>

<details>
<summary>getStudentsForUser</summary>

<div>

Returns a paginated list of students associated with the specified user (applicable to teacher and contact users).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getStudentsForUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b921",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Alex", "last": "Johnson"},
        "email": "alex.johnson@demo-school.edu",
        "roles": {
          "student": {
            "school": "59e68d842f56b6080000b8c5",
            "sisId": "STU-2024-001",
            "grade": "9"
          }
        }
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b921"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b921"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901/mystudents"}]
}
```

</div>
</details>

<details>
<summary>getTeachersForUser</summary>

<div>

Returns a paginated list of teachers associated with the specified user (applicable to student users).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getTeachersForUser("59e68d842f56b6080000b921");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b901",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Jane", "last": "Smith"},
        "email": "jane.smith@demo-school.edu"
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b901"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b921/myteachers"}]
}
```

</div>
</details>

<details>
<summary>getResourcesForUser</summary>

<div>

Returns a paginated list of resources accessible to the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `ResourcesResponse|error`

**Sample code:**

```ballerina
data:ResourcesResponse result = check client->getResourcesForUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b911",
        "title": "Khan Academy",
        "resourceId": "khan-academy-math",
        "district": "59e68d842f56b6080000b8c2",
        "roles": ["teacher", "student"],
        "created": "2024-01-01T00:00:00.000Z"
      }
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901/resources"}]
}
```

</div>
</details>

<details>
<summary>getSchoolsForUser</summary>

<div>

Returns a paginated list of schools associated with the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `primary` | <code>"" &#124; "true"</code> | No | Set to `true` to return only schools whose relationship to the user is marked as primary |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SchoolsResponse|error`

**Sample code:**

```ballerina
data:SchoolsResponse result = check client->getSchoolsForUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8c5",
        "name": "Lincoln Elementary",
        "district": "59e68d842f56b6080000b8c2",
        "schoolNumber": "001"
      },
      "links": [{"rel": "self", "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"}],
      "uri": "/v3.1/schools/59e68d842f56b6080000b8c5"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901/schools"}]
}
```

</div>
</details>

<details>
<summary>getSectionsForUser</summary>

<div>

Returns a paginated list of sections associated with the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the user |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSectionsForUser("59e68d842f56b6080000b901");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "subject": "math",
        "grade": "9"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901/sections"}]
}
```

</div>
</details>

#### Resources

<details>
<summary>getResources</summary>

<div>

Returns a paginated list of all resources accessible to the application.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `ResourcesResponse|error`

**Sample code:**

```ballerina
data:ResourcesResponse result = check client->getResources(queries = {'limit: 20});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b911",
        "title": "Khan Academy",
        "resourceId": "khan-academy-math",
        "district": "59e68d842f56b6080000b8c2",
        "roles": ["teacher", "student"],
        "created": "2024-01-01T00:00:00.000Z",
        "updated": "2024-09-01T00:00:00.000Z"
      }
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/resources"},
    {"rel": "next", "uri": "/v3.1/resources?starting_after=59e68d842f56b6080000b911"}
  ]
}
```

</div>
</details>

<details>
<summary>getResource</summary>

<div>

Returns a single resource by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the resource |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `ResourceResponse|error`

**Sample code:**

```ballerina
data:ResourceResponse result = check client->getResource("59e68d842f56b6080000b911");
```

**Sample response:**

```json
{
  "data": {
    "id": "59e68d842f56b6080000b911",
    "title": "Khan Academy",
    "resourceId": "khan-academy-math",
    "district": "59e68d842f56b6080000b8c2",
    "roles": ["teacher", "student"],
    "created": "2024-01-01T00:00:00.000Z",
    "updated": "2024-09-01T00:00:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>getCoursesForResource</summary>

<div>

Returns a paginated list of courses linked to the specified resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the resource |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `CoursesResponse|error`

**Sample code:**

```ballerina
data:CoursesResponse result = check client->getCoursesForResource("59e68d842f56b6080000b911");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8e1",
        "name": "Algebra I",
        "number": "MATH101",
        "district": "59e68d842f56b6080000b8c2"
      },
      "links": [{"rel": "self", "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"}],
      "uri": "/v3.1/courses/59e68d842f56b6080000b8e1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/resources/59e68d842f56b6080000b911/courses"}]
}
```

</div>
</details>

<details>
<summary>getSectionsForResource</summary>

<div>

Returns a paginated list of sections linked to the specified resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the resource |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SectionsResponse|error`

**Sample code:**

```ballerina
data:SectionsResponse result = check client->getSectionsForResource("59e68d842f56b6080000b911");
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b8f1",
        "name": "Algebra I - Period 3",
        "school": "59e68d842f56b6080000b8c5",
        "district": "59e68d842f56b6080000b8c2",
        "subject": "math",
        "grade": "9"
      },
      "links": [{"rel": "self", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"}],
      "uri": "/v3.1/sections/59e68d842f56b6080000b8f1"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/resources/59e68d842f56b6080000b911/sections"}]
}
```

</div>
</details>

<details>
<summary>getUsersForResource</summary>

<div>

Returns a paginated list of users who have access to the specified resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the resource |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `role` | <code>"student" &#124; "teacher"</code> | No | Restrict the results to users with this role |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
data:UsersResponse result = check client->getUsersForResource("59e68d842f56b6080000b911", queries = {role: "teacher"});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "59e68d842f56b6080000b901",
        "district": "59e68d842f56b6080000b8c2",
        "name": {"first": "Jane", "last": "Smith"},
        "email": "jane.smith@demo-school.edu"
      },
      "links": [{"rel": "self", "uri": "/v3.1/users/59e68d842f56b6080000b901"}],
      "uri": "/v3.1/users/59e68d842f56b6080000b901"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/resources/59e68d842f56b6080000b911/users"}]
}
```

</div>
</details>

#### Assignments

<details>
<summary>createAssignmentForSection</summary>

<div>

Creates a new assignment within the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `payload` | <code>AssignmentRequest</code> | Yes | Assignment details to create in the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**`AssignmentRequest` fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | <code>string?</code> | No | Title of the assignment |
| `description` | <code>string?</code> | No | HTML description of the assignment |
| `descriptionPlaintext` | <code>string?</code> | No | Plain-text description of the assignment |
| `dueDate` | <code>string?</code> | No | Due date in ISO 8601 format |
| `startDate` | <code>string?</code> | No | Start date in ISO 8601 format |
| `endDate` | <code>string?</code> | No | End date in ISO 8601 format |
| `displayDate` | <code>string?</code> | No | Display date in ISO 8601 format |
| `pointsPossible` | <code>float?</code> | No | Maximum points for the assignment |
| `gradingType` | <code>"points" &#124; "percent" &#124; "pass_fail" &#124; "letter_grade"</code> | No | Grading type for the assignment |
| `assigneeMode` | <code>"all" &#124; "individuals"</code> | No | Whether the assignment is for all students or specific individuals |
| `assigneeIds` | <code>string[]</code> | No | IDs of individual assignees when assigneeMode is "individuals" |
| `submissionTypes` | <code>("link" &#124; "file" &#124; "text" &#124; "discussion")[]</code> | No | Allowed submission types |
| `maxAttempts` | <code>int</code> | No | Maximum number of submission attempts |
| `termId` | <code>string?</code> | No | ID of the academic term for the assignment |
| `attachments` | <code>AttachmentRequest[]</code> | No | Attachments to include with the assignment |

**Returns:** `AssignmentResponse|error`

**Sample code:**

```ballerina
data:AssignmentResponse result = check client->createAssignmentForSection("59e68d842f56b6080000b8f1", {
    title: "Chapter 3 Review",
    description: "Complete all exercises in Chapter 3",
    dueDate: "2024-10-15",
    pointsPossible: 100.0,
    submissionTypes: ["link", "file"]
});
```

**Sample response:**

```json
{
  "data": {
    "id": "assign-001",
    "title": "Chapter 3 Review",
    "description": "Complete all exercises in Chapter 3",
    "dueDate": "2024-10-15",
    "pointsPossible": 100.0,
    "gradingType": "points",
    "state": "draft",
    "assigneeMode": "all",
    "submissionTypes": ["link", "file"],
    "created": "2024-10-01T00:00:00.000Z",
    "lastModified": "2024-10-01T00:00:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>getAssignmentForSection</summary>

<div>

Returns a single assignment from the specified section by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `AssignmentResponse|error`

**Sample code:**

```ballerina
data:AssignmentResponse result = check client->getAssignmentForSection("59e68d842f56b6080000b8f1", "assign-001");
```

**Sample response:**

```json
{
  "data": {
    "id": "assign-001",
    "title": "Chapter 3 Review",
    "description": "Complete all exercises in Chapter 3",
    "dueDate": "2024-10-15",
    "pointsPossible": 100.0,
    "gradingType": "points",
    "state": "open",
    "assigneeMode": "all",
    "submissionTypes": ["link", "file"],
    "maxAttempts": 3,
    "created": "2024-10-01T00:00:00.000Z",
    "lastModified": "2024-10-02T09:00:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>updateAssignmentForSection</summary>

<div>

Updates an existing assignment within the specified section. Only the fields included in the request body are changed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `payload` | <code>AssignmentRequest</code> | Yes | Assignment fields to update |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `AssignmentResponse|error`

**Sample code:**

```ballerina
data:AssignmentResponse result = check client->updateAssignmentForSection(
    "59e68d842f56b6080000b8f1", "assign-001", {title: "Chapter 3 Review - Updated"});
```

**Sample response:**

```json
{
  "data": {
    "id": "assign-001",
    "title": "Chapter 3 Review - Updated",
    "dueDate": "2024-10-15",
    "pointsPossible": 100.0,
    "state": "open",
    "lastModified": "2024-10-05T14:30:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>deleteAssignmentForSection</summary>

<div>

Deletes an assignment from the specified section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAssignmentForSection("59e68d842f56b6080000b8f1", "assign-001");
```

</div>
</details>

#### Submissions

<details>
<summary>getSubmissionsForAssignment</summary>

<div>

Returns a paginated list of student submissions for the specified assignment. This endpoint uses opaque cursor-based pagination via the `cursor` query parameter, not the standard `starting_after`/`ending_before` pattern.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `cursor` | <code>string</code> | No | Opaque pagination cursor taken from the `next` link of the previous page of submissions |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page (1–100) |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SubmissionsResponse|error`

**Sample code:**

```ballerina
data:SubmissionsResponse result = check client->getSubmissionsForAssignment(
    "59e68d842f56b6080000b8f1", "assign-001", queries = {'limit: 100});
```

**Sample response:**

```json
{
  "data": [
    {
      "assignmentId": "assign-001",
      "userId": "59e68d842f56b6080000b921",
      "state": "submitted",
      "grade": "A",
      "gradePoints": 95.0,
      "created": "2024-10-10T10:30:00.000Z",
      "lastModified": "2024-10-14T08:00:00.000Z"
    },
    {
      "assignmentId": "assign-001",
      "userId": "59e68d842f56b6080000b922",
      "state": "returned",
      "gradePoints": 82.0,
      "created": "2024-10-11T14:15:00.000Z",
      "lastModified": "2024-10-14T08:00:00.000Z"
    }
  ],
  "links": [
    {"rel": "next", "uri": "/v3.1/sections/59e68d842f56b6080000b8f1/assignments/assign-001/submissions?cursor=eyJsYXN0SWQiOiI1OWU2OGQ4NDJmNTZiNjA4MDAwMGI5MjIifQ=="}
  ]
}
```

</div>
</details>

<details>
<summary>getSubmissionForAssignment</summary>

<div>

Returns the submission made by a specific user for the specified assignment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `userId` | <code>string</code> | Yes | ID of the user who owns the submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `SubmissionResponse|error`

**Sample code:**

```ballerina
data:SubmissionResponse result = check client->getSubmissionForAssignment(
    "59e68d842f56b6080000b8f1", "assign-001", "59e68d842f56b6080000b921");
```

**Sample response:**

```json
{
  "data": {
    "assignmentId": "assign-001",
    "userId": "59e68d842f56b6080000b921",
    "state": "submitted",
    "grade": "A",
    "gradePoints": 95.0,
    "gradeComment": "Excellent work!",
    "flags": [],
    "created": "2024-10-10T10:30:00.000Z",
    "lastModified": "2024-10-14T08:00:00.000Z"
  }
}
```

</div>
</details>

<details>
<summary>updateSubmissionForAssignment</summary>

<div>

Updates a student's submission for the specified assignment, such as recording a grade or adding a comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `assignmentId` | <code>string</code> | Yes | ID of the assignment in the section |
| `userId` | <code>string</code> | Yes | ID of the user who owns the submission |
| `payload` | <code>SubmissionRequest</code> | Yes | Submission fields to update, such as grade or comments |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**`SubmissionRequest` fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `grade` | <code>string?</code> | No | Letter or percentage grade |
| `gradePoints` | <code>float</code> | No | Numeric grade points awarded |
| `gradeComment` | <code>string?</code> | No | Instructor comment on the submission |
| `state` | <code>"created" &#124; "submitted" &#124; "returned" &#124; "reclaimed"</code> | No | Submission state |
| `flags` | <code>("excused" &#124; "late" &#124; "missing")[]</code> | No | Flags to apply to the submission |
| `extraAttempts` | <code>int</code> | No | Number of additional submission attempts granted |
| `overrideDueDate` | <code>string?</code> | No | Per-student override for the assignment due date |
| `graderId` | <code>string?</code> | No | ID of the user who graded the submission |
| `attachments` | <code>AttachmentRequest[]</code> | No | Attachments to add to the submission |

**Returns:** `SubmissionResponse|error`

**Sample code:**

```ballerina
data:SubmissionResponse result = check client->updateSubmissionForAssignment(
    "59e68d842f56b6080000b8f1", "assign-001", "59e68d842f56b6080000b921",
    {gradePoints: 95.0, gradeComment: "Excellent work!", state: "returned"});
```

**Sample response:**

```json
{
  "data": {
    "assignmentId": "assign-001",
    "userId": "59e68d842f56b6080000b921",
    "state": "returned",
    "gradePoints": 95.0,
    "gradeComment": "Excellent work!",
    "graderId": "59e68d842f56b6080000b901",
    "lastModified": "2024-10-14T08:00:00.000Z"
  }
}
```

</div>
</details>

#### Attendance

<details>
<summary>listAttendanceForSchool</summary>

<div>

Returns a list of attendance records for a school, optionally filtered by date range and status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `schoolId` | <code>string</code> | Yes | ID of the school |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page (1–1000) |
| `dateRangeStart` | <code>string</code> | No | First attendance date to include, in YYYY-MM-DD format |
| `dateRangeEnd` | <code>string</code> | No | Last attendance date to include, in YYYY-MM-DD format |
| `attendanceStatus` | <code>"present" &#124; "absent" &#124; "tardy"</code> | No | Restrict the results to attendance records with this status |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `AttendanceResponse|error`

**Sample code:**

```ballerina
data:AttendanceResponse result = check client->listAttendanceForSchool(
    "59e68d842f56b6080000b8c5",
    queries = {dateRangeStart: "2024-10-01", dateRangeEnd: "2024-10-31", attendanceStatus: "absent"});
```

**Sample response:**

```json
{
  "data": [
    {
      "schoolId": "59e68d842f56b6080000b8c5",
      "studentId": "59e68d842f56b6080000b921",
      "districtId": "59e68d842f56b6080000b8c2",
      "attendanceDate": "2024-10-07",
      "attendanceStatus": "absent",
      "attendanceType": "daily",
      "sisId": "ATT-20241007-001",
      "created": "2024-10-07T18:00:00.000Z",
      "lastModified": "2024-10-07T18:00:00.000Z"
    },
    {
      "schoolId": "59e68d842f56b6080000b8c5",
      "studentId": "59e68d842f56b6080000b922",
      "districtId": "59e68d842f56b6080000b8c2",
      "attendanceDate": "2024-10-09",
      "attendanceStatus": "absent",
      "attendanceType": "daily",
      "excuseCode": "ILLNESS",
      "created": "2024-10-09T18:00:00.000Z",
      "lastModified": "2024-10-09T18:00:00.000Z"
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/attendance/schools/59e68d842f56b6080000b8c5"},
    {"rel": "next", "uri": "/v3.1/attendance/schools/59e68d842f56b6080000b8c5?starting_after=ATT-20241009-002"}
  ]
}
```

</div>
</details>

<details>
<summary>listAttendanceForSection</summary>

<div>

Returns a list of attendance records for a section, optionally filtered by date range and status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionId` | <code>string</code> | Yes | ID of the section |
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page (1–1000) |
| `dateRangeStart` | <code>string</code> | No | First attendance date to include, in YYYY-MM-DD format |
| `dateRangeEnd` | <code>string</code> | No | Last attendance date to include, in YYYY-MM-DD format |
| `attendanceStatus` | <code>"present" &#124; "absent" &#124; "tardy"</code> | No | Restrict the results to attendance records with this status |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `AttendanceResponse|error`

**Sample code:**

```ballerina
data:AttendanceResponse result = check client->listAttendanceForSection(
    "59e68d842f56b6080000b8f1",
    queries = {dateRangeStart: "2024-10-01", dateRangeEnd: "2024-10-31"});
```

**Sample response:**

```json
{
  "data": [
    {
      "sectionId": "59e68d842f56b6080000b8f1",
      "schoolId": "59e68d842f56b6080000b8c5",
      "studentId": "59e68d842f56b6080000b921",
      "districtId": "59e68d842f56b6080000b8c2",
      "attendanceDate": "2024-10-07",
      "attendanceStatus": "present",
      "attendanceType": "section",
      "created": "2024-10-07T18:00:00.000Z",
      "lastModified": "2024-10-07T18:00:00.000Z"
    }
  ],
  "links": [{"rel": "self", "uri": "/v3.1/attendance/sections/59e68d842f56b6080000b8f1"}]
}
```

</div>
</details>

#### Events

<details>
<summary>getEvents</summary>

<div>

Returns a paginated list of data change events, which can be used to track roster updates such as new users, deleted sections, or modified courses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `startingAfter` | <code>string</code> | No | Cursor for forward pagination: the ID of the last record of the previous page, so the page returned starts after it |
| `endingBefore` | <code>string</code> | No | Cursor for backward pagination: the ID of the first record of the next page, so the page returned ends before it |
| `limit` | <code>int</code> | No | Maximum number of records to return in one page |
| `school` | <code>string</code> | No | ID of a school; only events for this school are returned |
| `recordType` | <code>string[]</code> | No | Restrict the events to these record types, such as `users.updated` or `sections.created`; may be repeated |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `EventsResponse|error`

**Sample code:**

```ballerina
data:EventsResponse result = check client->getEvents(queries = {recordType: ["users.created", "users.updated"], 'limit: 50});
```

**Sample response:**

```json
{
  "data": [
    {
      "data": {
        "id": "evt-001",
        "type": "users.created",
        "created": "2024-10-01T09:00:00.000Z"
      }
    },
    {
      "data": {
        "id": "evt-002",
        "type": "sections.updated",
        "created": "2024-10-01T09:05:00.000Z"
      }
    }
  ],
  "links": [
    {"rel": "self", "uri": "/v3.1/events"},
    {"rel": "next", "uri": "/v3.1/events?starting_after=evt-002"}
  ]
}
```

</div>
</details>

<details>
<summary>getEvent</summary>

<div>

Returns a single data change event by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | ID of the event |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional headers to send with the request |

**Returns:** `EventResponse|error`

**Sample code:**

```ballerina
data:EventResponse result = check client->getEvent("evt-001");
```

**Sample response:**

```json
{
  "data": {
    "id": "evt-001",
    "type": "users.created",
    "created": "2024-10-01T09:00:00.000Z"
  }
}
```

</div>
</details>