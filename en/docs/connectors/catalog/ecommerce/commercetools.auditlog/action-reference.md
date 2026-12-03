---
connector: true
connector_name: "commercetools.auditlog"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The commercetools Audit Log connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Query the commercetools Change History API to retrieve and filter audit records for all resources in a project |

---

## Client

Queries the change history of commercetools project resources, including who changed what and when, using REST or GraphQL requests.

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
import ballerinax/commercetools.auditlog;

auditlog:ConnectionConfig config = {
    auth: {
        tokenUrl: "https://auth.us-central1.gcp.commercetools.com/oauth/token",
        clientId: "<client-id>",
        clientSecret: "<client-secret>"
    }
};
auditlog:Client client = check new (config);
```

### Operations

#### Change History Queries

<details>
<summary>List change history of project resources</summary>

<div>

Returns a paged list of change records across all resources of a commercetools Project, optionally filtered by resource type, time range, user, store, change type, and other criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The key of the commercetools Project whose change history to read |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `resourceTypes` | <code>ChangeHistoryResourceType[]</code> | No | Resource types to include in the change history |
| `resourceId` | <code>string</code> | No | Filter records by the ID of the changed resource |
| `resourceKey` | <code>string</code> | No | Filter records by the keys of the changed resources |
| `clientId` | <code>string</code> | No | Filter changes made through the API client with this ID |
| `businessUnit` | <code>string</code> | No | Filter changes made on behalf of the business unit with this key |
| `offset` | <code>int:Signed32</code> | No | Number of records to skip, for pagination |
| `limit` | <code>int:Signed32</code> | No | Maximum number of records to return. Defaults to 20 |
| `excludePlatformInitiatedChanges` | <code>PlatformInitiatedChange[]</code> | No | Whether to leave out changes made by the commercetools platform itself |
| `stores` | <code>string[]</code> | No | Filter changes made in the stores with these keys |
| `changes` | <code>string[]</code> | No | Filter records by the type of change, for example `addLineItem` or `setName` |
| `source` | <code>Source</code> | No | Filter records by the origin of the change, for example the Merchant Center or the API |
| `type` | <code>string</code> | No | Filter records by the type of the change |
| `userId` | <code>string</code> | No | Filter changes made by the user with this ID |
| `userIds` | <code>string[]</code> | No | Filter changes made by the users with these IDs |
| `associateId` | <code>string</code> | No | Filter changes made by the associate with this ID |
| `customerId` | <code>string</code> | No | Filter changes made by the customer with this ID |
| `expand` | <code>boolean</code> | No | Reference expansion paths to resolve in the returned records |
| `withTotal` | <code>boolean</code> | No | Whether to include the total number of matching records in the response |
| `dateFrom` | <code>DateFilter</code> | No | Start of the time range, as a date-time or a number of hours before now. Defaults to 24 hours ago |
| `dateTo` | <code>DateFilter</code> | No | End of the time range, as a date-time or `now`. Defaults to `now` |
| `resourceIds` | <code>string[]</code> | No | Filter records by the IDs of the changed resources |

**Returns:** `RecordPagedQueryResponse|error`

**Sample code:**

```ballerina
auditlog:RecordPagedQueryResponse page = check client->listChangeHistory(
    projectKey,
    dateFrom = <auditlog:HoursAgoFilterValue>24,
    'limit = 50,
    offset = 0
);
```

**Sample response:**

```json
{
  "count": 2,
  "offset": 0,
  "limit": 50,
  "total": 2,
  "results": [
    {
      "type": "ResourceUpdated",
      "version": 3,
      "previousVersion": 2,
      "modifiedAt": "2024-06-01T12:00:00.000Z",
      "withoutChanges": false,
      "resource": {
        "typeId": "product",
        "id": "abc123"
      },
      "stores": [],
      "label": {
        "type": "LocalizedLabel"
      },
      "previousLabel": {
        "type": "LocalizedLabel"
      },
      "changes": [
        {
          "type": "ChangeEnumValueLabel",
          "change": "setName"
        }
      ],
      "modifiedBy": {
        "type": "ExternalUser",
        "isPlatformClient": false,
        "clientId": "my-client-id"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>List change history of a resource type</summary>

<div>

Returns a paged list of change records for all resources of a specific resource type (such as `product` or `order`) within a commercetools Project, with the same filtering options as the project-level history endpoint except that resource type filtering is handled by the path parameter.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The key of the commercetools Project whose change history to read |
| `resourceType` | <code>string</code> | Yes | The type of resource to read the change history for, such as `product` or `order` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `clientId` | <code>string</code> | No | Filter changes made through the API client with this ID |
| `businessUnit` | <code>string</code> | No | Filter changes made on behalf of the business unit with this key |
| `offset` | <code>int:Signed32</code> | No | Number of records to skip, for pagination |
| `limit` | <code>int:Signed32</code> | No | Maximum number of records to return. Defaults to 20 |
| `resourceKey` | <code>string</code> | No | Filter records by the keys of the changed resources |
| `excludePlatformInitiatedChanges` | <code>PlatformInitiatedChange[]</code> | No | Whether to leave out changes made by the commercetools platform itself |
| `stores` | <code>string[]</code> | No | Filter changes made in the stores with these keys |
| `changes` | <code>string[]</code> | No | Filter records by the type of change, for example `addLineItem` or `setName` |
| `source` | <code>Source</code> | No | Filter records by the origin of the change, for example the Merchant Center or the API |
| `type` | <code>string</code> | No | Filter records by the type of the change |
| `userId` | <code>string</code> | No | Filter changes made by the user with this ID |
| `userIds` | <code>string[]</code> | No | Filter changes made by the users with these IDs |
| `associateId` | <code>string</code> | No | Filter changes made by the associate with this ID |
| `customerId` | <code>string</code> | No | Filter changes made by the customer with this ID |
| `expand` | <code>boolean</code> | No | Reference expansion paths to resolve in the returned records |
| `withTotal` | <code>boolean</code> | No | Whether to include the total number of matching records in the response |
| `dateFrom` | <code>DateFilter</code> | No | Start of the time range, as a date-time or a number of hours before now. Defaults to 24 hours ago |
| `dateTo` | <code>DateFilter</code> | No | End of the time range, as a date-time or `now`. Defaults to `now` |
| `resourceIds` | <code>string[]</code> | No | Filter records by the IDs of the changed resources |

**Returns:** `RecordPagedQueryResponse|error`

**Sample code:**

```ballerina
auditlog:RecordPagedQueryResponse latest = check client->listResourceTypeChangeHistory(
    projectKey,
    "product",
    dateFrom = <auditlog:HoursAgoFilterValue>720,
    'limit = 1
);
```

**Sample response:**

```json
{
  "count": 1,
  "offset": 0,
  "limit": 1,
  "total": 10,
  "results": [
    {
      "type": "ResourceUpdated",
      "version": 5,
      "previousVersion": 4,
      "modifiedAt": "2024-06-01T09:30:00.000Z",
      "withoutChanges": false,
      "resource": {
        "typeId": "product",
        "id": "prod-456"
      },
      "stores": [],
      "label": {
        "type": "LocalizedLabel"
      },
      "previousLabel": {
        "type": "LocalizedLabel"
      },
      "changes": [
        {
          "type": "ChangeEnumValueLabel",
          "change": "addPrice"
        }
      ],
      "modifiedBy": {
        "type": "ExternalUser",
        "isPlatformClient": false,
        "id": "user-789"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get change history of a resource</summary>

<div>

Returns the complete paged change history of a single resource identified by its type and ID, optionally filtered by time range, user, store, change type, and other criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The key of the commercetools Project whose change history to read |
| `resourceType` | <code>string</code> | Yes | The type of resource to read the change history for, such as `product` or `order` |
| `iD` | <code>string</code> | Yes | The ID of the resource whose change history to read |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `clientId` | <code>string</code> | No | Filter changes made through the API client with this ID |
| `businessUnit` | <code>string</code> | No | Filter changes made on behalf of the business unit with this key |
| `offset` | <code>int:Signed32</code> | No | Number of records to skip, for pagination |
| `limit` | <code>int:Signed32</code> | No | Maximum number of records to return. Defaults to 20 |
| `excludePlatformInitiatedChanges` | <code>PlatformInitiatedChange[]</code> | No | Whether to leave out changes made by the commercetools platform itself |
| `stores` | <code>string[]</code> | No | Filter changes made in the stores with these keys |
| `changes` | <code>string[]</code> | No | Filter records by the type of change, for example `addLineItem` or `setName` |
| `source` | <code>Source</code> | No | Filter records by the origin of the change, for example the Merchant Center or the API |
| `type` | <code>string</code> | No | Filter records by the type of the change |
| `userId` | <code>string</code> | No | Filter changes made by the user with this ID |
| `userIds` | <code>string[]</code> | No | Filter changes made by the users with these IDs |
| `associateId` | <code>string</code> | No | Filter changes made by the associate with this ID |
| `customerId` | <code>string</code> | No | Filter changes made by the customer with this ID |
| `expand` | <code>boolean</code> | No | Reference expansion paths to resolve in the returned records |
| `withTotal` | <code>boolean</code> | No | Whether to include the total number of matching records in the response |
| `dateFrom` | <code>DateFilter</code> | No | Start of the time range, as a date-time or a number of hours before now. Defaults to 24 hours ago |
| `dateTo` | <code>DateFilter</code> | No | End of the time range, as a date-time or `now`. Defaults to `now` |

**Returns:** `RecordPagedQueryResponse|error`

**Sample code:**

```ballerina
auditlog:RecordPagedQueryResponse page = check client->getResourceChangeHistory(
    projectKey,
    "product",
    "prod-456",
    dateFrom = <auditlog:HoursAgoFilterValue>720,
    'limit = 50,
    offset = 0
);
```

**Sample response:**

```json
{
  "count": 3,
  "offset": 0,
  "limit": 50,
  "total": 3,
  "results": [
    {
      "type": "ResourceUpdated",
      "version": 5,
      "previousVersion": 4,
      "modifiedAt": "2024-06-01T09:30:00.000Z",
      "withoutChanges": false,
      "resource": {
        "typeId": "product",
        "id": "prod-456"
      },
      "stores": [],
      "label": {
        "type": "LocalizedLabel"
      },
      "previousLabel": {
        "type": "LocalizedLabel"
      },
      "changes": [
        {
          "type": "ChangeEnumValueLabel",
          "change": "addPrice"
        }
      ],
      "modifiedBy": {
        "type": "ExternalUser",
        "isPlatformClient": false,
        "id": "user-789"
      }
    },
    {
      "type": "ResourceUpdated",
      "version": 4,
      "previousVersion": 3,
      "modifiedAt": "2024-05-30T14:00:00.000Z",
      "withoutChanges": false,
      "resource": {
        "typeId": "product",
        "id": "prod-456"
      },
      "stores": [],
      "label": {
        "type": "LocalizedLabel"
      },
      "previousLabel": {
        "type": "LocalizedLabel"
      },
      "changes": [
        {
          "type": "ChangeEnumValueLabel",
          "change": "setName"
        }
      ],
      "modifiedBy": {
        "type": "ExternalUser",
        "isPlatformClient": false,
        "clientId": "my-client-id"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Query change history with GraphQL</summary>

<div>

Sends a GraphQL query against the commercetools Change History API for a project, allowing the caller to retrieve exactly the fields they need from the change history.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The key of the commercetools Project whose change history to read |
| `payload` | <code>GraphQLRequest</code> | Yes | GraphQL query and variables to run against the change history |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GraphQLResponse|error`

**Sample code:**

```ballerina
auditlog:GraphQLRequest gqlRequest = {
    query: "{ changes(projectKey: \"my-project\") { results { version modifiedAt } } }"
};
auditlog:GraphQLResponse result = check client->queryChangeHistory(projectKey, gqlRequest);
```

**Sample response:**

```json
{
  "data": {
    "changes": {
      "results": [
        {
          "version": 3,
          "modifiedAt": "2024-06-01T12:00:00.000Z"
        }
      ]
    }
  },
  "errors": null
}
```

</div>
</details>