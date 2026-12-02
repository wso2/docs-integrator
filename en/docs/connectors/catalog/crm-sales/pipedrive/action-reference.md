---
connector: true
connector_name: "pipedrive"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Pipedrive connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage deals, persons, organizations, activities, tasks, leads, pipelines, stages, products, projects and custom fields in Pipedrive, and search across them through the Pipedrive API v2. |

---

## Client

The `Client` connects to the Pipedrive API v2 (`https://api.pipedrive.com/api/v2`). It exposes 158 operations.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `xApiToken` | <code>string</code> | Required | API token supplied in the x-api-token request header |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;http:CredentialsConfig&#124;ApiKeysConfig</code> | Required | Provides Auth configurations needed when communicating with a remote HTTP endpoint. |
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
configurable string apiToken = ?;

public function main() returns error? {
    pipedriveClient:Client pipedriveClient = check new ({auth: {xApiToken: apiToken}});
    pipedriveClient:GetPipelinesResponse _ = check pipedriveClient->getPipelines();
}
```

### Operations

#### Activities

<details>
<summary>getActivities</summary>

<div>

Get all activities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `ownerId` | <code>int</code> | No | If supplied, only activities owned by the specified user are returned. If filter_id is provided, this is ignored. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"&#124;"due_date"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`, `due_date`. Defaults to `"id"`. |
| `done` | <code>boolean</code> | No | If supplied, only activities with specified 'done' flag value are returned. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | If supplied, only activities matching the specified filter are returned. |
| `orgId` | <code>int</code> | No | If supplied, only activities linked to the specified organization are returned. If filter_id is provided, this is ignored. |
| `updatedUntil` | <code>string</code> | No | If set, only activities with an `update_time` earlier than this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `updatedSince` | <code>string</code> | No | If set, only activities with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `includeFields` | <code>("attendees")[]</code> | No | Optional comma separated string array of additional fields to include. |
| `dealId` | <code>int</code> | No | If supplied, only activities linked to the specified deal are returned. If filter_id is provided, this is ignored. |
| `leadId` | <code>string</code> | No | If supplied, only activities linked to the specified lead are returned. If filter_id is provided, this is ignored. |
| `personId` | <code>int</code> | No | If supplied, only activities whose primary participant is the given person are returned. If filter_id is provided, this is ignored. |

**Returns:** `GetActivitiesResponse|error`

**Sample code:**

```ballerina
pipedrive:GetActivitiesResponse result = check pipedriveClient->getActivities();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "due_time": "string",
      "note": "string",
      "public_description": "Sample description"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addActivity</summary>

<div>

Add a new activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddActivityRequest</code> | Yes | Request payload to add a new activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertActivityResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertActivityResponse result = check pipedriveClient->addActivity({
    dueTime: "string",
    note: "string",
    publicDescription: "Sample description",
    subject: "string"
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "due_time": "string",
    "note": "string",
    "public_description": "Sample description"
  }
}
```

</div>
</details>

<details>
<summary>getActivity</summary>

<div>

Get details of an activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("attendees")[]</code> | No | Optional comma separated string array of additional fields to include. |

**Returns:** `UpsertActivityResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertActivityResponse result = check pipedriveClient->getActivity(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "due_time": "string",
    "note": "string",
    "public_description": "Sample description"
  }
}
```

</div>
</details>

<details>
<summary>deleteActivity</summary>

<div>

Delete an activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteActivityResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteActivityResponse result = check pipedriveClient->deleteActivity(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateActivity</summary>

<div>

Update an activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the activity. |
| `payload` | <code>AddActivityRequest</code> | Yes | Request payload to update an activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertActivityResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertActivityResponse result = check pipedriveClient->updateActivity(1, {
    dueTime: "string",
    note: "string",
    publicDescription: "Sample description",
    subject: "string"
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "due_time": "string",
    "note": "string",
    "public_description": "Sample description"
  }
}
```

</div>
</details>

#### Activity Fields

<details>
<summary>getActivityFields</summary>

<div>

Get all activity fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `includeFields` | <code>("ui_visibility")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetActivityFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetActivityFieldsResponse result = check pipedriveClient->getActivityFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>getActivityField</summary>

<div>

Get one activity field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("ui_visibility")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetActivityFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:GetActivityFieldResponse result = check pipedriveClient->getActivityField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

#### Deals

<details>
<summary>getDeals</summary>

<div>

Get all deals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `ownerId` | <code>int</code> | No | If supplied, only deals owned by the specified user are returned. If filter_id is provided, this is ignored. |
| `stageId` | <code>int</code> | No | If supplied, only deals in the specified stage are returned. If filter_id is provided, this is ignored. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`. Defaults to `"id"`. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | If supplied, only deals matching the specified filter are returned. |
| `orgId` | <code>int</code> | No | If supplied, only deals linked to the specified organization are returned. If filter_id is provided, this is ignored. |
| `updatedUntil` | <code>string</code> | No | If set, only deals with an `update_time` earlier than this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `pipelineId` | <code>int</code> | No | If supplied, only deals in the specified pipeline are returned. If filter_id is provided, this is ignored. |
| `updatedSince` | <code>string</code> | No | If set, only deals with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"first_won_time"&#124;"products_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"email_messages_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"participants_count"&#124;"last_incoming_mail_time"&#124;"last_outgoing_mail_time"&#124;"smart_bcc_email"&#124;"source_lead_id")[]</code> | No | Optional comma separated string array of additional fields to include. |
| `personId` | <code>int</code> | No | If supplied, only deals linked to the specified person are returned. If filter_id is provided, this is ignored. |
| `status` | <code>("open"&#124;"won"&#124;"lost"&#124;"deleted")[]</code> | No | Only fetch deals with a specific status. If omitted, all not deleted deals are returned. If set to deleted, deals that have been deleted up to 30 days ago will be included. Multiple statuses can be included as a comma separated array. If filter_id is provided, this is ignored. |

**Returns:** `GetDealsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealsResponse result = check pipedriveClient->getDeals();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "owner_id": 1,
      "origin": "string",
      "channel": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>addDeal</summary>

<div>

Add a new deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddDealRequest</code> | Yes | Request payload to add a new deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertDealResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertDealResponse result = check pipedriveClient->addDeal({
    title: "string",
    expectedCloseDate: "2026-01-15T00:00:00",
    ownerId: 1,
    stageId: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "owner_id": 1,
    "origin": "string",
    "channel": 1
  }
}
```

</div>
</details>

<details>
<summary>getArchivedDeals</summary>

<div>

Get all archived deals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `ownerId` | <code>int</code> | No | If supplied, only deals owned by the specified user are returned. If filter_id is provided, this is ignored. |
| `stageId` | <code>int</code> | No | If supplied, only deals in the specified stage are returned. If filter_id is provided, this is ignored. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`. Defaults to `"id"`. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | If supplied, only deals matching the specified filter are returned. |
| `orgId` | <code>int</code> | No | If supplied, only deals linked to the specified organization are returned. If filter_id is provided, this is ignored. |
| `updatedUntil` | <code>string</code> | No | If set, only deals with an `update_time` earlier than this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `pipelineId` | <code>int</code> | No | If supplied, only deals in the specified pipeline are returned. If filter_id is provided, this is ignored. |
| `updatedSince` | <code>string</code> | No | If set, only deals with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"first_won_time"&#124;"products_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"email_messages_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"participants_count"&#124;"last_incoming_mail_time"&#124;"last_outgoing_mail_time"&#124;"smart_bcc_email"&#124;"source_lead_id")[]</code> | No | Optional comma separated string array of additional fields to include. |
| `personId` | <code>int</code> | No | If supplied, only deals linked to the specified person are returned. If filter_id is provided, this is ignored. |
| `status` | <code>("open"&#124;"won"&#124;"lost"&#124;"deleted")[]</code> | No | Only fetch deals with a specific status. If omitted, all not deleted deals are returned. If set to deleted, deals that have been deleted up to 30 days ago will be included. Multiple statuses can be included as a comma separated array. If filter_id is provided, this is ignored. |

**Returns:** `GetDealsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealsResponse result = check pipedriveClient->getArchivedDeals();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "owner_id": 1,
      "origin": "string",
      "channel": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDeal</summary>

<div>

Get details of a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"first_won_time"&#124;"products_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"email_messages_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"participants_count"&#124;"last_incoming_mail_time"&#124;"last_outgoing_mail_time"&#124;"smart_bcc_email"&#124;"source_lead_id")[]</code> | No | Optional comma separated string array of additional fields to include. |

**Returns:** `UpsertDealResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertDealResponse result = check pipedriveClient->getDeal(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "owner_id": 1,
    "origin": "string",
    "channel": 1
  }
}
```

</div>
</details>

<details>
<summary>deleteDeal</summary>

<div>

Delete a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteDealResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteDealResponse result = check pipedriveClient->deleteDeal(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateDeal</summary>

<div>

Update a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>UpdateDealRequest</code> | Yes | Request payload to update a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertDealResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertDealResponse result = check pipedriveClient->updateDeal(1, {
    expectedCloseDate: "2026-01-15T00:00:00",
    ownerId: 1,
    stageId: 1,
    probability: 100.00
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "owner_id": 1,
    "origin": "string",
    "channel": 1
  }
}
```

</div>
</details>

<details>
<summary>getDealFollowers</summary>

<div>

List followers of a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowersResponse result = check pipedriveClient->getDealFollowers(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "user_id": 1,
      "add_time": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addDealFollower</summary>

<div>

Add a follower to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>AddFollowerRequest</code> | Yes | Request payload to add a follower to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:AddFollowerResponse result = check pipedriveClient->addDealFollower(1, {
    userId: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "user_id": 1,
    "add_time": "string"
  }
}
```

</div>
</details>

<details>
<summary>getDealFollowersChangelog</summary>

<div>

List followers changelog of a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowerChangelogsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowerChangelogsResponse result = check pipedriveClient->getDealFollowersChangelog(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "actor_user_id": 1,
      "follower_user_id": 1,
      "action": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteDealFollower</summary>

<div>

Delete a follower from a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `followerId` | <code>int</code> | Yes | The ID of the following user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFollowerResponse result = check pipedriveClient->deleteDealFollower(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "user_id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getDealsProducts</summary>

<div>

Get deal products of several deals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `dealIds` | <code>int[]</code> | Yes | An array of integers with the IDs of the deals for which the attached products will be returned. A maximum of 100 deal IDs can be provided. |
| `sortBy` | <code>"id"&#124;"deal_id"&#124;"add_time"&#124;"update_time"&#124;"order_nr"</code> | No | The field to sort by. Supported fields: `id`, `deal_id`, `add_time`, `update_time`, `order_nr`. Defaults to `"id"`. |

**Returns:** `GetDealsProductsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealsProductsResponse result = check pipedriveClient->getDealsProducts(dealIds = [1]);
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "comments": "string",
      "quantity": 100.00,
      "item_price": 100.00
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>searchDeals</summary>

<div>

Search deals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `organizationId` | <code>int</code> | No | Will filter deals by the provided organization ID. The upper limit of found deals associated with the organization is 2000. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `includeFields` | <code>("deal.cc_email")[]</code> | No | Supports including optional fields in the results which are not provided by default. |
| `fields` | <code>("custom_fields"&#124;"notes"&#124;"title")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |
| `personId` | <code>int</code> | No | Will filter deals by the provided person ID. The upper limit of found deals associated with the person is 2000. |
| `status` | <code>("open"&#124;"won"&#124;"lost")[]</code> | No | Will filter deals by the provided specific status. open = Open, won = Won, lost = Lost. The upper limit of found deals associated with the status is 2000. |

**Returns:** `GetDealSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealSearchResponse result = check pipedriveClient->searchDeals(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

<details>
<summary>getDealProducts</summary>

<div>

List products attached to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `sortBy` | <code>"id"&#124;"add_time"&#124;"update_time"&#124;"order_nr"</code> | No | The field to sort by. Supported fields: `id`, `add_time`, `update_time`, `order_nr`. Defaults to `"id"`. |

**Returns:** `GetDealsProductsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealsProductsResponse result = check pipedriveClient->getDealProducts(1);
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "comments": "string",
      "quantity": 100.00,
      "item_price": 100.00
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addDealProduct</summary>

<div>

Add a product to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>AddDealProductRequest</code> | Yes | Request payload to add a product to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddDealProductResponse|error`

**Sample code:**

```ballerina
pipedrive:AddDealProductResponse result = check pipedriveClient->addDealProduct(1, {
    quantity: 100.00,
    itemPrice: 100.00,
    productId: 1,
    isEnabled: false
});
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteManyDealProducts</summary>

<div>

Delete many products from a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `ids` | <code>int[]</code> | No | Comma-separated list of deal product IDs to delete. If not provided, all deal products will be deleted up to 100 items. Maximum 100 IDs allowed. |

**Returns:** `DeleteManyDealProductResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteManyDealProductResponse result = check pipedriveClient->deleteManyDealProducts(1);
```

**Sample response:**

```json
{
  "additional_data": {
    "more_items_in_collection": false
  },
  "data": {
    "ids": [
      1
    ]
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteDealProduct</summary>

<div>

Delete an attached product from a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `productAttachmentId` | <code>int</code> | Yes | The product attachment ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteDealProductResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteDealProductResponse result = check pipedriveClient->deleteDealProduct(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateDealProduct</summary>

<div>

Update the product attached to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `productAttachmentId` | <code>int</code> | Yes | The ID of the deal-product (the ID of the product attached to the deal). |
| `payload` | <code>UpdateDealProductRequest</code> | Yes | Request payload to update the product attached to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddDealProductResponse|error`

**Sample code:**

```ballerina
pipedrive:AddDealProductResponse result = check pipedriveClient->updateDealProduct(1, 1, {
    isEnabled: false,
    quantity: 100.00,
    comments: "string",
    itemPrice: 100.00
});
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>addManyDealProducts</summary>

<div>

Add multiple products to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>CreateManyDealProductRequest</code> | Yes | Request payload to add multiple products to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddManyDealProductResponse|error`

**Sample code:**

```ballerina
pipedrive:AddManyDealProductResponse result = check pipedriveClient->addManyDealProducts(1, {
    data: [{
        quantity: 100.00,
        itemPrice: 100.00,
        productId: 1
    }]
});
```

**Sample response:**

```json
{
  "data": [
    {
      "comments": "string",
      "quantity": 100.00,
      "item_price": 100.00
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>getAdditionalDiscounts</summary>

<div>

List discounts added to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetAdditionalDiscountsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetAdditionalDiscountsResponse result = check pipedriveClient->getAdditionalDiscounts(1);
```

**Sample response:**

```json
{
  "data": [
    {
      "amount": 100.00,
      "updated_at": "2026-01-15T00:00:00",
      "updated_by": 1
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addAdditionalDiscount</summary>

<div>

Add a discount to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>AddAdditionalDiscountRequest</code> | Yes | Request payload to add a discount to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddAdditionalDiscountResponse|error`

**Sample code:**

```ballerina
pipedrive:AddAdditionalDiscountResponse result = check pipedriveClient->addAdditionalDiscount(1, {
    description: "Sample description",
    amount: 100.00,
    'type: "percentage"
});
```

**Sample response:**

```json
{
  "data": {
    "amount": 100.00,
    "updated_at": "2026-01-15T00:00:00",
    "updated_by": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteAdditionalDiscount</summary>

<div>

Delete a discount from a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `discountId` | <code>string</code> | Yes | The ID of the discount. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteAdditionalDiscountResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteAdditionalDiscountResponse result = check pipedriveClient->deleteAdditionalDiscount(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateAdditionalDiscount</summary>

<div>

Update a discount added to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `discountId` | <code>string</code> | Yes | The ID of the discount. |
| `payload` | <code>UpdateAdditionalDiscountRequest</code> | Yes | Request payload to update a discount added to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateAdditionalDiscountResponse|error`

**Sample code:**

```ballerina
pipedrive:UpdateAdditionalDiscountResponse result = check pipedriveClient->updateAdditionalDiscount(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    description: "Sample description",
    amount: 100.00,
    'type: "percentage"
});
```

**Sample response:**

```json
{
  "data": {
    "amount": 100.00,
    "updated_at": "2026-01-15T00:00:00",
    "updated_by": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getInstallments</summary>

<div>

List installments added to a list of deals.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `dealIds` | <code>int[]</code> | Yes | An array of integers with the IDs of the deals for which the attached installments will be returned. A maximum of 100 deal IDs can be provided. |
| `sortBy` | <code>"id"&#124;"billing_date"&#124;"deal_id"</code> | No | The field to sort by. Supported fields: `id`, `billing_date`, `deal_id`. Defaults to `"id"`. |

**Returns:** `GetInstallmentsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetInstallmentsResponse result = check pipedriveClient->getInstallments(dealIds = [1]);
```

**Sample response:**

```json
{
  "data": [
    {
      "amount": 100.00,
      "description": "Sample description",
      "id": 1
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addInstallment</summary>

<div>

Add an installment to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `payload` | <code>AddInstallmentRequest</code> | Yes | Request payload to add an installment to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddAInstallmentResponse|error`

**Sample code:**

```ballerina
pipedrive:AddAInstallmentResponse result = check pipedriveClient->addInstallment(1, {
    description: "Sample description",
    amount: 100.00,
    billing_date: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "data": {
    "amount": 100.00,
    "description": "Sample description",
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteInstallment</summary>

<div>

Delete an installment from a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `installmentId` | <code>int</code> | Yes | The ID of the installment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteInstallmentResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteInstallmentResponse result = check pipedriveClient->deleteInstallment(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateInstallment</summary>

<div>

Update an installment added to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal. |
| `installmentId` | <code>int</code> | Yes | The ID of the installment. |
| `payload` | <code>UpdateInstallmentRequest</code> | Yes | Request payload to update an installment added to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateInstallmentResponse|error`

**Sample code:**

```ballerina
pipedrive:UpdateInstallmentResponse result = check pipedriveClient->updateInstallment(1, 1, {
    description: "Sample description",
    amount: 100.00,
    billing_date: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "data": {
    "amount": 100.00,
    "description": "Sample description",
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>convertDealToLead</summary>

<div>

Convert a deal to a lead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the deal to convert. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddConvertDealToLeadResponse|error`

**Sample code:**

```ballerina
pipedrive:AddConvertDealToLeadResponse result = check pipedriveClient->convertDealToLead(1);
```

**Sample response:**

```json
{
  "data": {
    "conversion_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getDealConversionStatus</summary>

<div>

Get Deal conversion status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of a deal. |
| `conversionId` | <code>string</code> | Yes | The ID of the conversion. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConversionStatusResponse|error`

**Sample code:**

```ballerina
pipedrive:ConversionStatusResponse result = check pipedriveClient->getDealConversionStatus(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "data": {
    "conversion_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "status": "not_started",
    "deal_id": 1
  },
  "success": false
}
```

</div>
</details>

#### Deal Fields

<details>
<summary>getDealFields</summary>

<div>

Get all deal fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetDealFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetDealFieldsResponse result = check pipedriveClient->getDealFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addDealField</summary>

<div>

Create one deal field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddDealFieldRequest</code> | Yes | Request payload to create one deal field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DealFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DealFieldResponse result = check pipedriveClient->addDealField({
    fieldType: "varchar",
    fieldName: "Sample name",
    requiredFields: {
        enabled: false,
        stage_ids: [1]
    },
    options: [{
        label: "string"
    }]
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getDealField</summary>

<div>

Get one deal field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `DealFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DealFieldResponse result = check pipedriveClient->getDealField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteDealField</summary>

<div>

Delete one deal field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteDealFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteDealFieldResponse result = check pipedriveClient->deleteDealField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "string",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateDealField</summary>

<div>

Update one deal field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateDealFieldRequest</code> | Yes | Request payload to update one deal field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DealFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DealFieldResponse result = check pipedriveClient->updateDealField("200", {
    requiredFields: {
        enabled: false,
        stage_ids: [1]
    },
    importantFields: {
        enabled: false,
        stage_ids: [1]
    },
    description: "Sample description",
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false,
        projects_detail_visible_flag: false
    }
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>addDealFieldOptions</summary>

<div>

Add deal field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>AddFieldOptionsRequest[]</code> | Yes | Request payload to add deal field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->addDealFieldOptions("200", [{
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteDealFieldOptions</summary>

<div>

Delete deal field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>DeleteFieldOptionsRequest[]</code> | Yes | Request payload to delete deal field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->deleteDealFieldOptions("200", [{
    id: 1
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>updateDealFieldOptions</summary>

<div>

Update deal field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateFieldOptionsRequest[]</code> | Yes | Request payload to update deal field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->updateDealFieldOptions("200", [{
    id: 1,
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Persons

<details>
<summary>getPersons</summary>

<div>

Get all persons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `ownerId` | <code>int</code> | No | If supplied, only persons owned by the specified user are returned. If filter_id is provided, this is ignored. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`. Defaults to `"id"`. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | If supplied, only persons matching the specified filter are returned. |
| `orgId` | <code>int</code> | No | If supplied, only persons linked to the specified organization are returned. If filter_id is provided, this is ignored. |
| `updatedUntil` | <code>string</code> | No | If set, only persons with an `update_time` earlier than this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `updatedSince` | <code>string</code> | No | If set, only persons with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"open_deals_count"&#124;"related_open_deals_count"&#124;"closed_deals_count"&#124;"related_closed_deals_count"&#124;"participant_open_deals_count"&#124;"participant_closed_deals_count"&#124;"email_messages_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"won_deals_count"&#124;"related_won_deals_count"&#124;"lost_deals_count"&#124;"related_lost_deals_count"&#124;"last_incoming_mail_time"&#124;"last_outgoing_mail_time"&#124;"marketing_status"&#124;"doi_status"&#124;"smart_bcc_email")[]</code> | No | Optional comma separated string array of additional fields to include. `marketing_status` and `doi_status` can only be included if the company has marketing app enabled. |
| `dealId` | <code>int</code> | No | If supplied, only persons linked to the specified deal are returned. If filter_id is provided, this is ignored. |

**Returns:** `GetPersonsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetPersonsResponse result = check pipedriveClient->getPersons();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "birthday": "string",
      "notes": "string",
      "owner_id": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>addPerson</summary>

<div>

Add a new person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddPersonRequest</code> | Yes | Request payload to add a new person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertPersonResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPersonResponse result = check pipedriveClient->addPerson({
    name: "Sample name",
    postalAddress: {
        country: "string",
        route: "string",
        locality: "string"
    },
    birthday: "string",
    notes: "string"
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "birthday": "string",
    "notes": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

<details>
<summary>getPerson</summary>

<div>

Get details of a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"open_deals_count"&#124;"related_open_deals_count"&#124;"closed_deals_count"&#124;"related_closed_deals_count"&#124;"participant_open_deals_count"&#124;"participant_closed_deals_count"&#124;"email_messages_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"won_deals_count"&#124;"related_won_deals_count"&#124;"lost_deals_count"&#124;"related_lost_deals_count"&#124;"last_incoming_mail_time"&#124;"last_outgoing_mail_time"&#124;"marketing_status"&#124;"doi_status"&#124;"smart_bcc_email")[]</code> | No | Optional comma separated string array of additional fields to include. `marketing_status` and `doi_status` can only be included if the company has marketing app enabled. |

**Returns:** `UpsertPersonResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPersonResponse result = check pipedriveClient->getPerson(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "birthday": "string",
    "notes": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

<details>
<summary>deletePerson</summary>

<div>

Delete a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeletePersonResponse|error`

**Sample code:**

```ballerina
pipedrive:DeletePersonResponse result = check pipedriveClient->deletePerson(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updatePerson</summary>

<div>

Update a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `payload` | <code>UpdatePersonRequest</code> | Yes | Request payload to update a person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertPersonResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPersonResponse result = check pipedriveClient->updatePerson(1, {
    postalAddress: {
        country: "string",
        route: "string",
        locality: "string"
    },
    birthday: "string",
    notes: "string",
    im: [{
        label: "string",
        value: "string",
        primary: false
    }]
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "birthday": "string",
    "notes": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

<details>
<summary>getPersonFollowers</summary>

<div>

List followers of a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowersResponse result = check pipedriveClient->getPersonFollowers(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "user_id": 1,
      "add_time": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addPersonFollower</summary>

<div>

Add a follower to a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `payload` | <code>AddFollowerRequest</code> | Yes | Request payload to add a follower to a person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:AddFollowerResponse result = check pipedriveClient->addPersonFollower(1, {
    userId: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "user_id": 1,
    "add_time": "string"
  }
}
```

</div>
</details>

<details>
<summary>getPersonFollowersChangelog</summary>

<div>

List followers changelog of a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowerChangelogsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowerChangelogsResponse result = check pipedriveClient->getPersonFollowersChangelog(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "actor_user_id": 1,
      "follower_user_id": 1,
      "action": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deletePersonFollower</summary>

<div>

Delete a follower from a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `followerId` | <code>int</code> | Yes | The ID of the following user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFollowerResponse result = check pipedriveClient->deletePersonFollower(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "user_id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getPersonPicture</summary>

<div>

Get picture of a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the person. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetPersonPictureResponse|error`

**Sample code:**

```ballerina
pipedrive:GetPersonPictureResponse result = check pipedriveClient->getPersonPicture(1);
```

**Sample response:**

```json
{
  "data": {
    "added_by_user_id": 1,
    "item_id": 1,
    "item_type": "string"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>searchPersons</summary>

<div>

Search persons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `organizationId` | <code>int</code> | No | Will filter persons by the provided organization ID. The upper limit of found persons associated with the organization is 2000. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `includeFields` | <code>("person.picture")[]</code> | No | Supports including optional fields in the results which are not provided by default. |
| `fields` | <code>("custom_fields"&#124;"email"&#124;"notes"&#124;"phone"&#124;"name")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |

**Returns:** `GetPersonSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetPersonSearchResponse result = check pipedriveClient->searchPersons(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

#### Person Fields

<details>
<summary>getPersonFields</summary>

<div>

Get all person fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetPersonFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetPersonFieldsResponse result = check pipedriveClient->getPersonFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addPersonField</summary>

<div>

Create one person field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddPersonFieldRequest</code> | Yes | Request payload to create one person field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PersonFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:PersonFieldResponse result = check pipedriveClient->addPersonField({
    fieldType: "varchar",
    fieldName: "Sample name",
    requiredFields: {
        enabled: false
    },
    options: [{
        label: "string"
    }]
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getPersonField</summary>

<div>

Get one person field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `PersonFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:PersonFieldResponse result = check pipedriveClient->getPersonField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deletePersonField</summary>

<div>

Delete one person field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFieldResponse result = check pipedriveClient->deletePersonField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "string",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updatePersonField</summary>

<div>

Update one person field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdatePersonFieldRequest</code> | Yes | Request payload to update one person field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PersonFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:PersonFieldResponse result = check pipedriveClient->updatePersonField("200", {
    requiredFields: {
        enabled: false
    },
    importantFields: {
        enabled: false,
        stage_ids: [1]
    },
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false
    },
    fieldName: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>addPersonFieldOptions</summary>

<div>

Add person field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>AddFieldOptionsRequest[]</code> | Yes | Request payload to add person field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->addPersonFieldOptions("200", [{
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>deletePersonFieldOptions</summary>

<div>

Delete person field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>DeleteFieldOptionsRequest[]</code> | Yes | Request payload to delete person field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->deletePersonFieldOptions("200", [{
    id: 1
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>updatePersonFieldOptions</summary>

<div>

Update person field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateFieldOptionsRequest[]</code> | Yes | Request payload to update person field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->updatePersonFieldOptions("200", [{
    id: 1,
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Organizations

<details>
<summary>getOrganizations</summary>

<div>

Get all organizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `ownerId` | <code>int</code> | No | If supplied, only organizations owned by the specified user are returned. If filter_id is provided, this is ignored. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`. Defaults to `"id"`. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | If supplied, only organizations matching the specified filter are returned. |
| `updatedUntil` | <code>string</code> | No | If set, only organizations with an `update_time` earlier than this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `updatedSince` | <code>string</code> | No | If set, only organizations with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"open_deals_count"&#124;"related_open_deals_count"&#124;"closed_deals_count"&#124;"related_closed_deals_count"&#124;"email_messages_count"&#124;"people_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"won_deals_count"&#124;"related_won_deals_count"&#124;"lost_deals_count"&#124;"related_lost_deals_count"&#124;"smart_bcc_email")[]</code> | No | Optional comma separated string array of additional fields to include. |

**Returns:** `GetOrganizationsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetOrganizationsResponse result = check pipedriveClient->getOrganizations();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "employee_count": 1,
      "website": "string",
      "owner_id": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>addOrganization</summary>

<div>

Add a new organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddOrganizationRequest</code> | Yes | Request payload to add a new organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertOrganizationResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertOrganizationResponse result = check pipedriveClient->addOrganization({
    name: "Sample name",
    employeeCount: 1,
    website: "string",
    address: {
        country: "string",
        route: "string",
        locality: "string"
    }
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "employee_count": 1,
    "website": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

<details>
<summary>getOrganization</summary>

<div>

Get details of a organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeLabels` | <code>boolean</code> | No | When provided with 'true' value, response will include an array of label objects in the form of '&#123; id: number, label: string &#125;'. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `includeOptionLabels` | <code>boolean</code> | No | When provided with a 'true' value, single option and multiple option custom fields values contain objects in the form of '&#123; id: number, label: string &#125;' instead of plain id. |
| `includeFields` | <code>("next_activity_id"&#124;"last_activity_id"&#124;"open_deals_count"&#124;"related_open_deals_count"&#124;"closed_deals_count"&#124;"related_closed_deals_count"&#124;"email_messages_count"&#124;"people_count"&#124;"activities_count"&#124;"done_activities_count"&#124;"undone_activities_count"&#124;"files_count"&#124;"notes_count"&#124;"followers_count"&#124;"won_deals_count"&#124;"related_won_deals_count"&#124;"lost_deals_count"&#124;"related_lost_deals_count"&#124;"smart_bcc_email")[]</code> | No | Optional comma separated string array of additional fields to include. |

**Returns:** `UpsertOrganizationResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertOrganizationResponse result = check pipedriveClient->getOrganization(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "employee_count": 1,
    "website": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

<details>
<summary>deleteOrganization</summary>

<div>

Delete a organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteOrganizationResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteOrganizationResponse result = check pipedriveClient->deleteOrganization(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateOrganization</summary>

<div>

Update a organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `payload` | <code>UpdateOrganizationRequest</code> | Yes | Request payload to update a organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertOrganizationResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertOrganizationResponse result = check pipedriveClient->updateOrganization(1, {
    employeeCount: 1,
    website: "string",
    address: {
        country: "string",
        route: "string",
        locality: "string"
    },
    visibleTo: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "employee_count": 1,
    "website": "string",
    "owner_id": 1
  }
}
```

</div>
</details>

#### Followers

<details>
<summary>getOrganizationFollowers</summary>

<div>

List followers of an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowersResponse result = check pipedriveClient->getOrganizationFollowers(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "user_id": 1,
      "add_time": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addOrganizationFollower</summary>

<div>

Add a follower to an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `payload` | <code>AddFollowerRequest</code> | Yes | Request payload to add a follower to an organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:AddFollowerResponse result = check pipedriveClient->addOrganizationFollower(1, {
    userId: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "user_id": 1,
    "add_time": "string"
  }
}
```

</div>
</details>

<details>
<summary>getOrganizationFollowersChangelog</summary>

<div>

List followers changelog of an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowerChangelogsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowerChangelogsResponse result = check pipedriveClient->getOrganizationFollowersChangelog(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "actor_user_id": 1,
      "follower_user_id": 1,
      "action": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteOrganizationFollower</summary>

<div>

Delete a follower from an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the organization. |
| `followerId` | <code>int</code> | Yes | The ID of the following user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFollowerResponse result = check pipedriveClient->deleteOrganizationFollower(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "user_id": 1
  },
  "success": false
}
```

</div>
</details>

#### Organization Fields

<details>
<summary>getOrganizationFields</summary>

<div>

Get all organization fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetOrganizationFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetOrganizationFieldsResponse result = check pipedriveClient->getOrganizationFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addOrganizationField</summary>

<div>

Create one organization field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddOrganizationFieldRequest</code> | Yes | Request payload to create one organization field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OrganizationFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:OrganizationFieldResponse result = check pipedriveClient->addOrganizationField({
    fieldType: "varchar",
    fieldName: "Sample name",
    requiredFields: {
        enabled: false
    },
    options: [{
        label: "string"
    }]
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getOrganizationField</summary>

<div>

Get one organization field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("ui_visibility"&#124;"important_fields"&#124;"required_fields")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `OrganizationFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:OrganizationFieldResponse result = check pipedriveClient->getOrganizationField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteOrganizationField</summary>

<div>

Delete one organization field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFieldResponse result = check pipedriveClient->deleteOrganizationField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "string",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateOrganizationField</summary>

<div>

Update one organization field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateOrganizationFieldRequest</code> | Yes | Request payload to update one organization field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OrganizationFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:OrganizationFieldResponse result = check pipedriveClient->updateOrganizationField("200", {
    requiredFields: {
        enabled: false
    },
    importantFields: {
        enabled: false,
        stage_ids: [1]
    },
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false
    },
    fieldName: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>addOrganizationFieldOptions</summary>

<div>

Add organization field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>AddFieldOptionsRequest[]</code> | Yes | Request payload to add organization field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->addOrganizationFieldOptions("200", [{
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteOrganizationFieldOptions</summary>

<div>

Delete organization field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>DeleteFieldOptionsRequest[]</code> | Yes | Request payload to delete organization field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->deleteOrganizationFieldOptions("200", [{
    id: 1
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>updateOrganizationFieldOptions</summary>

<div>

Update organization field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateFieldOptionsRequest[]</code> | Yes | Request payload to update organization field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->updateOrganizationFieldOptions("200", [{
    id: 1,
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Products

<details>
<summary>getProducts</summary>

<div>

Get all products.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `filterId` | <code>int</code> | No | The ID of the filter to use. |
| `ownerId` | <code>int</code> | No | If supplied, only products owned by the given user will be returned. |
| `customFields` | <code>string[]</code> | No | Optional comma separated string array of custom fields keys to include. If you are only interested in a particular set of custom fields, please use this parameter for faster results and smaller response.&#60;br/&#62;A maximum of 15 keys is allowed. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `updatedSince` | <code>string</code> | No | If set, only products with an `update_time` later than or equal to this time are returned. In RFC3339 format, e.g. 2025-01-01T10:20:00Z. |
| `ids` | <code>string[]</code> | No | Optional comma separated string array of up to 100 entity ids to fetch. If filter_id is provided, this is ignored. If any of the requested entities do not exist or are not visible, they are not included in the response. |
| `sortBy` | <code>"id"&#124;"name"&#124;"add_time"&#124;"update_time"</code> | No | The field to sort by. Supported fields: `id`, `name`, `add_time`, `update_time`. Defaults to `"id"`. |

**Returns:** `GetProductsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductsResponse result = check pipedriveClient->getProducts();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "code": "200",
      "owner_id": 1,
      "description": "Sample description"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProduct</summary>

<div>

Add a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProductRequest</code> | Yes | Request payload to add a product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductResponse result = check pipedriveClient->addProduct({
    name: "Sample name",
    unit: "string",
    code: "200",
    visibleTo: 1
});
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>getProductFollowers</summary>

<div>

List followers of a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowersResponse result = check pipedriveClient->getProductFollowers(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "user_id": 1,
      "add_time": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>addProductFollower</summary>

<div>

Add a follower to a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `payload` | <code>AddFollowerRequest</code> | Yes | Request payload to add a follower to a product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:AddFollowerResponse result = check pipedriveClient->addProductFollower(1, {
    userId: 1
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "user_id": 1,
    "add_time": "string"
  }
}
```

</div>
</details>

<details>
<summary>getProductFollowersChangelog</summary>

<div>

List followers changelog of a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowerChangelogsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowerChangelogsResponse result = check pipedriveClient->getProductFollowersChangelog(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "actor_user_id": 1,
      "follower_user_id": 1,
      "action": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteProductFollower</summary>

<div>

Delete a follower from a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `followerId` | <code>int</code> | Yes | The ID of the following user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFollowerResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFollowerResponse result = check pipedriveClient->deleteProductFollower(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "user_id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>searchProducts</summary>

<div>

Search products.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `includeFields` | <code>("product.price")[]</code> | No | Supports including optional fields in the results which are not provided by default. |
| `fields` | <code>("code"&#124;"custom_fields"&#124;"name")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |

**Returns:** `GetProductSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductSearchResponse result = check pipedriveClient->searchProducts(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

<details>
<summary>getProduct</summary>

<div>

Get one product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductResponse result = check pipedriveClient->getProduct(1);
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProduct</summary>

<div>

Delete a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProductResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProductResponse result = check pipedriveClient->deleteProduct(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProduct</summary>

<div>

Update a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `payload` | <code>UpdateProductRequest</code> | Yes | Request payload to update a product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateProductResponse|error`

**Sample code:**

```ballerina
pipedrive:UpdateProductResponse result = check pipedriveClient->updateProduct(1, {
    name: "Sample name",
    unit: "string",
    code: "200",
    visibleTo: 1
});
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>duplicateProduct</summary>

<div>

Duplicate a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductResponse result = check pipedriveClient->duplicateProduct(1);
```

**Sample response:**

```json
{
  "success": false
}
```

</div>
</details>

<details>
<summary>getProductVariations</summary>

<div>

Get all product variations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetProductVariationsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductVariationsResponse result = check pipedriveClient->getProductVariations(1);
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "product_id": 1,
      "name": "Sample name",
      "id": 1
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProductVariation</summary>

<div>

Add a product variation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `payload` | <code>AddProductVariationRequest</code> | Yes | Request payload to add a product variation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductVariationResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductVariationResponse result = check pipedriveClient->addProductVariation(1, {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "product_id": 1,
    "name": "Sample name",
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProductVariation</summary>

<div>

Delete a product variation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `productVariationId` | <code>int</code> | Yes | The ID of the product variation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProductVariationResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProductVariationResponse result = check pipedriveClient->deleteProductVariation(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProductVariation</summary>

<div>

Update a product variation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `productVariationId` | <code>int</code> | Yes | The ID of the product variation. |
| `payload` | <code>UpdateProductVariationRequest</code> | Yes | Request payload to update a product variation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductVariationResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductVariationResponse result = check pipedriveClient->updateProductVariation(1, 1, {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "product_id": 1,
    "name": "Sample name",
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getProductImage</summary>

<div>

Get image of a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProductImageResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductImageResponse result = check pipedriveClient->getProductImage(1);
```

**Sample response:**

```json
{
  "data": {
    "public_url": "https://example.com/resource",
    "company_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "mime_type": "string"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProductImage</summary>

<div>

Update an image for a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `payload` | <code>UpdateProductImageRequest</code> | Yes | Request payload to update an image for a product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateProductImageResponse|error`

**Sample code:**

```ballerina
pipedrive:UpdateProductImageResponse result = check pipedriveClient->updateProductImage(1, {
    data: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "data": {
    "company_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "product_id": 1,
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>uploadProductImage</summary>

<div>

Upload an image for a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `payload` | <code>UploadProductImageRequest</code> | Yes | Request payload to upload an image for a product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddProductImageResponse|error`

**Sample code:**

```ballerina
pipedrive:AddProductImageResponse result = check pipedriveClient->uploadProductImage(1, {
    data: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "data": {
    "company_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "product_id": 1,
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProductImage</summary>

<div>

Delete an image of a product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the product. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProductImageResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProductImageResponse result = check pipedriveClient->deleteProductImage(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

#### Product Fields

<details>
<summary>getProductFields</summary>

<div>

Get all product fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `includeFields` | <code>("ui_visibility")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `GetProductFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProductFieldsResponse result = check pipedriveClient->getProductFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProductField</summary>

<div>

Create one product field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProductFieldRequest</code> | Yes | Request payload to create one product field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProductFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProductFieldResponse result = check pipedriveClient->addProductField({
    fieldType: "varchar",
    fieldName: "Sample name",
    options: [{
        label: "string"
    }],
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false
    }
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getProductField</summary>

<div>

Get one product field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeFields` | <code>("ui_visibility")[]</code> | No | Optional comma separated string array of additional data namespaces to include in response. |

**Returns:** `ProductFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProductFieldResponse result = check pipedriveClient->getProductField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProductField</summary>

<div>

Delete one product field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteFieldResponse result = check pipedriveClient->deleteProductField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "string",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProductField</summary>

<div>

Update one product field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateProductFieldRequest</code> | Yes | Request payload to update one product field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProductFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProductFieldResponse result = check pipedriveClient->updateProductField("200", {
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false
    },
    fieldName: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>addProductFieldOptions</summary>

<div>

Add product field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>AddFieldOptionsRequest[]</code> | Yes | Request payload to add product field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->addProductFieldOptions("200", [{
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProductFieldOptions</summary>

<div>

Delete product field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>DeleteFieldOptionsRequest[]</code> | Yes | Request payload to delete product field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->deleteProductFieldOptions("200", [{
    id: 1
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProductFieldOptions</summary>

<div>

Update product field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateFieldOptionsRequest[]</code> | Yes | Request payload to update product field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->updateProductFieldOptions("200", [{
    id: 1,
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Leads

<details>
<summary>searchLeads</summary>

<div>

Search leads.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `organizationId` | <code>int</code> | No | Will filter leads by the provided organization ID. The upper limit of found leads associated with the organization is 2000. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `includeFields` | <code>("lead.was_seen")[]</code> | No | Supports including optional fields in the results which are not provided by default. |
| `fields` | <code>("custom_fields"&#124;"notes"&#124;"title")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. |
| `personId` | <code>int</code> | No | Will filter leads by the provided person ID. The upper limit of found leads associated with the person is 2000. |

**Returns:** `GetLeadSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetLeadSearchResponse result = check pipedriveClient->searchLeads(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

<details>
<summary>convertLeadToDeal</summary>

<div>

Convert a lead to a deal.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the lead to convert. |
| `payload` | <code>ConvertLeadToDealRequest</code> | Yes | Request payload to convert a lead to a deal. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddConvertLeadToDealResponse|error`

**Sample code:**

```ballerina
pipedrive:AddConvertLeadToDealResponse result = check pipedriveClient->convertLeadToDeal("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    stageId: 1,
    pipelineId: 1
});
```

**Sample response:**

```json
{
  "data": {
    "conversion_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getLeadConversionStatus</summary>

<div>

Get Lead conversion status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of a lead. |
| `conversionId` | <code>string</code> | Yes | The ID of the conversion. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConversionStatusResponse|error`

**Sample code:**

```ballerina
pipedrive:ConversionStatusResponse result = check pipedriveClient->getLeadConversionStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "data": {
    "conversion_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "status": "not_started",
    "deal_id": 1
  },
  "success": false
}
```

</div>
</details>

#### Search

<details>
<summary>searchOrganization</summary>

<div>

Search organizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `fields` | <code>("address"&#124;"custom_fields"&#124;"notes"&#124;"name")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |

**Returns:** `GetOrganizationSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetOrganizationSearchResponse result = check pipedriveClient->searchOrganization(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

#### Item Search

<details>
<summary>searchItem</summary>

<div>

Perform a search from multiple item types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `searchForRelatedItems` | <code>boolean</code> | No | When enabled, the response will include up to 100 newest related leads and 100 newest related deals for each found person and organization and up to 100 newest related persons for each found organization. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 100 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `itemTypes` | <code>("deal"&#124;"person"&#124;"organization"&#124;"product"&#124;"lead"&#124;"file"&#124;"mail_attachment"&#124;"project")[]</code> | No | A comma-separated string array. The type of items to perform the search from. Defaults to all. |
| `includeFields` | <code>("deal.cc_email"&#124;"person.picture"&#124;"product.price")[]</code> | No | A comma-separated string array. Supports including optional fields in the results which are not provided by default. |
| `fields` | <code>("address"&#124;"code"&#124;"custom_fields"&#124;"email"&#124;"name"&#124;"notes"&#124;"phone"&#124;"title"&#124;"description")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all. Relevant for each item type are:&#60;br&#62; &#60;table&#62; &#60;tr&#62;&#60;th&#62;&#60;b&#62;Item type&#60;/b&#62;&#60;/th&#62;&#60;th&#62;&#60;b&#62;Field&#60;/b&#62;&#60;/th&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Deal&#60;/td&#62;&#60;td&#62;`custom_fields`, `notes`, `title`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Person&#60;/td&#62;&#60;td&#62;`custom_fields`, `email`, `name`, `notes`, `phone`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Organization&#60;/td&#62;&#60;td&#62;`address`, `custom_fields`, `name`, `notes`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Product&#60;/td&#62;&#60;td&#62;`code`, `custom_fields`, `name`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Lead&#60;/td&#62;&#60;td&#62;`custom_fields`, `notes`, `title`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;File&#60;/td&#62;&#60;td&#62;`name`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Mail attachment&#60;/td&#62;&#60;td&#62;`name`&#60;/td&#62;&#60;/tr&#62; &#60;tr&#62;&#60;td&#62;Project&#60;/td&#62;&#60;td&#62; `custom_fields`, `notes`, `title`, `description` &#60;/td&#62;&#60;/tr&#62; &#60;/table&#62; &#60;br&#62; Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |

**Returns:** `GetItemSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetItemSearchResponse result = check pipedriveClient->searchItem(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

<details>
<summary>searchItemByField</summary>

<div>

Perform a search using a specific field from an item type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `entityType` | <code>"deal"&#124;"lead"&#124;"person"&#124;"organization"&#124;"product"&#124;"project"</code> | Yes | The type of the field to perform the search from. |
| `'field` | <code>string</code> | Yes | The key of the field to search from. The field key can be obtained by fetching the list of the fields using any of the fields' API GET methods (dealFields, personFields, etc.). Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |
| `'match` | <code>"exact"&#124;"beginning"&#124;"middle"</code> | No | The type of match used against the term. The search &#60;b&#62;is&#60;/b&#62; case sensitive.&#60;br/&#62;&#60;br/&#62; E.g. in case of searching for a value `monkey`, &#60;ul&#62; &#60;li&#62;with `exact` match, you will only find it if term is `monkey`&#60;/li&#62; &#60;li&#62;with `beginning` match, you will only find it if the term matches the beginning or the whole string, e.g. `monk` and `monkey`&#60;/li&#62; &#60;li&#62;with `middle` match, you will find the it if the term matches any substring of the value, e.g. `onk` and `ke`&#60;/li&#62; &#60;/ul&#62;. Defaults to `"exact"`. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if `match` is `exact`). Please note that the search term has to be URL encoded. |

**Returns:** `GetItemSearchFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:GetItemSearchFieldResponse result = check pipedriveClient->searchItemByField(entityType = "deal", 'field = "string", term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "result_score": 100.00
    }
  ]
}
```

</div>
</details>

#### Stages

<details>
<summary>getStages</summary>

<div>

Get all stages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `pipelineId` | <code>int</code> | No | The ID of the pipeline to fetch stages for. If omitted, stages for all pipelines will be fetched. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"&#124;"order_nr"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`, `order_nr`. Defaults to `"id"`. |

**Returns:** `GetStagesResponse|error`

**Sample code:**

```ballerina
pipedrive:GetStagesResponse result = check pipedriveClient->getStages();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "update_time": "2026-01-15T00:00:00",
      "is_deleted": false,
      "is_deal_rot_enabled": false
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addStage</summary>

<div>

Add a new stage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddStageRequest</code> | Yes | Request payload to add a new stage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertStageResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertStageResponse result = check pipedriveClient->addStage({
    name: "Sample name",
    pipelineId: 1,
    isDealRotEnabled: false,
    dealProbability: 1
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "is_deal_rot_enabled": false
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getStage</summary>

<div>

Get one stage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the stage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertStageResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertStageResponse result = check pipedriveClient->getStage(1);
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "is_deal_rot_enabled": false
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteStage</summary>

<div>

Delete a stage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the stage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteStageResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteStageResponse result = check pipedriveClient->deleteStage(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateStage</summary>

<div>

Update stage details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the stage. |
| `payload` | <code>UpdateStageRequest</code> | Yes | Request payload to update stage details. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertStageResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertStageResponse result = check pipedriveClient->updateStage(1, {
    isDealRotEnabled: false,
    name: "Sample name",
    pipelineId: 1,
    dealProbability: 1
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "is_deal_rot_enabled": false
  },
  "success": false
}
```

</div>
</details>

#### Pipelines

<details>
<summary>getPipelines</summary>

<div>

Get all pipelines.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `sortDirection` | <code>"asc"&#124;"desc"</code> | No | The sorting direction. Supported values: `asc`, `desc`. Defaults to `"asc"`. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `sortBy` | <code>"id"&#124;"update_time"&#124;"add_time"</code> | No | The field to sort by. Supported fields: `id`, `update_time`, `add_time`. Defaults to `"id"`. |

**Returns:** `GetPipelinesResponse|error`

**Sample code:**

```ballerina
pipedrive:GetPipelinesResponse result = check pipedriveClient->getPipelines();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "update_time": "2026-01-15T00:00:00",
      "is_deleted": false,
      "order_nr": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>addPipeline</summary>

<div>

Add a new pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddPipelineRequest</code> | Yes | Request payload to add a new pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertPipelineResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPipelineResponse result = check pipedriveClient->addPipeline({
    name: "Sample name",
    isDealProbabilityEnabled: false
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "order_nr": 1
  }
}
```

</div>
</details>

<details>
<summary>getPipeline</summary>

<div>

Get one pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertPipelineResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPipelineResponse result = check pipedriveClient->getPipeline(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "order_nr": 1
  }
}
```

</div>
</details>

<details>
<summary>deletePipeline</summary>

<div>

Delete a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeletePipelineResponse|error`

**Sample code:**

```ballerina
pipedrive:DeletePipelineResponse result = check pipedriveClient->deletePipeline(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updatePipeline</summary>

<div>

Update a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the pipeline. |
| `payload` | <code>UpdatePipelineRequest</code> | Yes | Request payload to update a pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertPipelineResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertPipelineResponse result = check pipedriveClient->updatePipeline(1, {
    name: "Sample name",
    isDealProbabilityEnabled: false
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "is_deleted": false,
    "order_nr": 1
  }
}
```

</div>
</details>

#### Project Fields

<details>
<summary>getProjectFields</summary>

<div>

Get all project fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetProjectFieldsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectFieldsResponse result = check pipedriveClient->getProjectFields();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_optional_response_field": false,
      "field_code": "200",
      "is_custom_field": false,
      "field_type": "int",
      "field_name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProjectField</summary>

<div>

Create one project field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProjectFieldRequest</code> | Yes | Request payload to create one project field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProjectFieldResponse result = check pipedriveClient->addProjectField({
    fieldType: "varchar",
    fieldName: "Sample name",
    requiredFields: {
        enabled: false
    },
    options: [{
        label: "string"
    }]
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getProjectField</summary>

<div>

Get one project field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProjectFieldResponse result = check pipedriveClient->getProjectField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProjectField</summary>

<div>

Delete one project field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProjectFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProjectFieldResponse result = check pipedriveClient->deleteProjectField("200");
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "string",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProjectField</summary>

<div>

Update one project field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateProjectFieldRequest</code> | Yes | Request payload to update one project field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectFieldResponse|error`

**Sample code:**

```ballerina
pipedrive:ProjectFieldResponse result = check pipedriveClient->updateProjectField("200", {
    requiredFields: {
        enabled: false
    },
    importantFields: {
        enabled: false,
        stage_ids: [1]
    },
    uiVisibility: {
        add_visible_flag: false,
        details_visible_flag: false
    },
    fieldName: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "is_optional_response_field": false,
    "field_code": "200",
    "is_custom_field": false,
    "field_type": "int",
    "field_name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>addProjectFieldOptions</summary>

<div>

Add project field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>AddFieldOptionsRequest[]</code> | Yes | Request payload to add project field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->addProjectFieldOptions("200", [{
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProjectFieldOptions</summary>

<div>

Delete project field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>DeleteFieldOptionsRequest[]</code> | Yes | Request payload to delete project field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->deleteProjectFieldOptions("200", [{
    id: 1
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProjectFieldOptions</summary>

<div>

Update project field options in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fieldCode` | <code>string</code> | Yes | The unique code identifying the field. |
| `payload` | <code>UpdateFieldOptionsRequest[]</code> | Yes | Request payload to update project field options in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `FieldOptionsResponse|error`

**Sample code:**

```ballerina
pipedrive:FieldOptionsResponse result = check pipedriveClient->updateProjectFieldOptions("200", [{
    id: 1,
    label: "string"
}]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 1,
      "label": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Projects

<details>
<summary>getProjects</summary>

<div>

Get all projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `filterId` | <code>int</code> | No | If supplied, only projects matching the specified filter are returned. |
| `orgId` | <code>int</code> | No | If supplied, only projects associated with the specified organization are returned. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `phaseId` | <code>int</code> | No | If supplied, only projects in the specified phase are returned. |
| `dealId` | <code>int</code> | No | If supplied, only projects associated with the specified deal are returned. |
| `status` | <code>string</code> | No | If supplied, includes only projects with the specified statuses. Possible values are `open`, `completed`, `canceled` and `deleted`. By default `deleted` projects are not returned. |
| `personId` | <code>int</code> | No | If supplied, only projects associated with the specified person are returned. |

**Returns:** `GetProjectsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectsResponse result = check pipedriveClient->getProjects();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "end_date": "2026-01-15T00:00:00",
      "owner_id": 1,
      "label_ids": [
        1
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>addProject</summary>

<div>

Add a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProjectRequest</code> | Yes | Request payload to add a project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectResponse result = check pipedriveClient->addProject({
    title: "string",
    endDate: "2026-01-15T00:00:00",
    ownerId: 1,
    labelIds: [1]
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "end_date": "2026-01-15T00:00:00",
    "owner_id": 1,
    "label_ids": [
      1
    ]
  }
}
```

</div>
</details>

<details>
<summary>getArchivedProjects</summary>

<div>

Get all archived projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `filterId` | <code>int</code> | No | If supplied, only projects matching the specified filter are returned. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `phaseId` | <code>int</code> | No | If supplied, only projects in the specified phase are returned. |
| `status` | <code>string</code> | No | If supplied, includes only projects with the specified statuses. Possible values are `open`, `completed`, `canceled` and `deleted`. By default `deleted` projects are not returned. |

**Returns:** `GetProjectsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectsResponse result = check pipedriveClient->getArchivedProjects();
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "end_date": "2026-01-15T00:00:00",
      "owner_id": 1,
      "label_ids": [
        1
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>getProject</summary>

<div>

Get details of a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectResponse result = check pipedriveClient->getProject(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "end_date": "2026-01-15T00:00:00",
    "owner_id": 1,
    "label_ids": [
      1
    ]
  }
}
```

</div>
</details>

<details>
<summary>deleteProject</summary>

<div>

Delete a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProjectResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProjectResponse result = check pipedriveClient->deleteProject(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProject</summary>

<div>

Update a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `payload` | <code>UpdateProjectRequest</code> | Yes | Request payload to update a project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectResponse result = check pipedriveClient->updateProject(1, {
    endDate: "2026-01-15T00:00:00",
    ownerId: 1,
    labelIds: [1],
    description: "Sample description"
});
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "end_date": "2026-01-15T00:00:00",
    "owner_id": 1,
    "label_ids": [
      1
    ]
  }
}
```

</div>
</details>

<details>
<summary>searchProjects</summary>

<div>

Search projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `exactMatch` | <code>boolean</code> | No | When enabled, only full exact matches against the given term are returned. It is &#60;b&#62;not&#60;/b&#62; case sensitive. |
| `organizationId` | <code>int</code> | No | Will filter projects by the provided organization ID. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `term` | <code>string</code> | Yes | The search term to look for. Minimum 2 characters (or 1 if using `exact_match`). Please note that the search term has to be URL encoded. |
| `fields` | <code>("custom_fields"&#124;"notes"&#124;"title"&#124;"description")[]</code> | No | A comma-separated string array. The fields to perform the search from. Defaults to all of them. Only the following custom field types are searchable: `address`, `varchar`, `text`, `varchar_auto`, `double`, `monetary` and `phone`. Read more about searching by custom fields &#60;a href="https://support.pipedrive.com/en/article/search-finding-what-you-need#searching-by-custom-fields" target="_blank" rel="noopener noreferrer"&#62;here&#60;/a&#62;. |
| `personId` | <code>int</code> | No | Will filter projects by the provided person ID. |

**Returns:** `GetProjectSearchResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectSearchResponse result = check pipedriveClient->searchProjects(term = "string");
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  }
}
```

</div>
</details>

<details>
<summary>archiveProject</summary>

<div>

Archive a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectResponse result = check pipedriveClient->archiveProject(1);
```

**Sample response:**

```json
{
  "success": false,
  "data": {
    "end_date": "2026-01-15T00:00:00",
    "owner_id": 1,
    "label_ids": [
      1
    ]
  }
}
```

</div>
</details>

<details>
<summary>getProjectUsers</summary>

<div>

List permitted users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProjectPermittedUsersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectPermittedUsersResponse result = check pipedriveClient->getProjectUsers(1);
```

**Sample response:**

```json
{
  "data": [
    1
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>getProjectChangelog</summary>

<div>

List updates about project field values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetProjectChangelogResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectChangelogResponse result = check pipedriveClient->getProjectChangelog(1);
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "actor_user_id": 1,
      "change_source_user_agent": "string",
      "change_source": "string"
    }
  ],
  "success": false
}
```

</div>
</details>

#### Project Templates

<details>
<summary>getProjectTemplates</summary>

<div>

Get all project templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetProjectTemplatesResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectTemplatesResponse result = check pipedriveClient->getProjectTemplates();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "projects_board_id": 1,
      "update_time": "2026-01-15T00:00:00",
      "owner_id": 1
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>getProjectTemplate</summary>

<div>

Get details of a template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProjectTemplateResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectTemplateResponse result = check pipedriveClient->getProjectTemplate(1);
```

**Sample response:**

```json
{
  "data": {
    "projects_board_id": 1,
    "update_time": "2026-01-15T00:00:00",
    "owner_id": 1
  },
  "success": false
}
```

</div>
</details>

#### Tasks

<details>
<summary>getTasks</summary>

<div>

Get all tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `isDone` | <code>boolean</code> | No | Whether the task is done or not. If omitted, both done and not done tasks are returned. |
| `parentTaskId` | <code>string</code> | No | If `null` is supplied, only root-level tasks (without a parent) are returned. If an integer is supplied, only subtasks of that specific task are returned. By default all tasks are returned. |
| `isMilestone` | <code>boolean</code> | No | Whether the task is a milestone or not. If omitted, both milestone and non-milestone tasks are returned. |
| `projectId` | <code>int</code> | No | If supplied, only tasks belonging to this project are returned. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |
| `assigneeId` | <code>int</code> | No | If supplied, only tasks assigned to this user are returned. |

**Returns:** `GetTasksResponse|error`

**Sample code:**

```ballerina
pipedrive:GetTasksResponse result = check pipedriveClient->getTasks();
```

**Sample response:**

```json
{
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "is_done": false,
      "parent_task_id": 1,
      "is_milestone": false
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addTask</summary>

<div>

Add a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddTaskRequest</code> | Yes | Request payload to add a task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AddTaskResponse|error`

**Sample code:**

```ballerina
pipedrive:AddTaskResponse result = check pipedriveClient->addTask({
    projectId: 1,
    title: "string",
    parentTaskId: 1,
    milestone: 0
});
```

**Sample response:**

```json
{
  "data": {
    "is_done": false,
    "parent_task_id": 1,
    "is_milestone": false
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Get details of a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetTaskResponse|error`

**Sample code:**

```ballerina
pipedrive:GetTaskResponse result = check pipedriveClient->getTask(1);
```

**Sample response:**

```json
{
  "data": {
    "is_done": false,
    "parent_task_id": 1,
    "is_milestone": false
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteTask</summary>

<div>

Delete a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteTaskResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteTaskResponse result = check pipedriveClient->deleteTask(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateTask</summary>

<div>

Update a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the task. |
| `payload` | <code>UpdateTaskRequest</code> | Yes | Request payload to update a task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateTaskResponse|error`

**Sample code:**

```ballerina
pipedrive:UpdateTaskResponse result = check pipedriveClient->updateTask(1, {
    parentTaskId: 1,
    milestone: 0,
    projectId: 1,
    dueDate: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "data": {
    "is_done": false,
    "parent_task_id": 1,
    "is_milestone": false
  },
  "success": false
}
```

</div>
</details>

#### Project boards

<details>
<summary>getProjectBoards</summary>

<div>

Get all project boards.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetProjectBoardsResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectBoardsResponse result = check pipedriveClient->getProjectBoards();
```

**Sample response:**

```json
{
  "data": [
    {
      "update_time": "2026-01-15T00:00:00",
      "order_nr": 1,
      "name": "Sample name"
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProjectBoard</summary>

<div>

Add a project board.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProjectBoardRequest</code> | Yes | Request payload to add a project board. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectBoardResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectBoardResponse result = check pipedriveClient->addProjectBoard({
    name: "Sample name",
    orderNr: 1
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "order_nr": 1,
    "name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getProjectBoard</summary>

<div>

Get details of a project board.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project board. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectBoardResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectBoardResponse result = check pipedriveClient->getProjectBoard(1);
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "order_nr": 1,
    "name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProjectBoard</summary>

<div>

Delete a project board.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project board. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProjectBoardResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProjectBoardResponse result = check pipedriveClient->deleteProjectBoard(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProjectBoard</summary>

<div>

Update a project board.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project board. |
| `payload` | <code>UpdateProjectBoardRequest</code> | Yes | Request payload to update a project board. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectBoardResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectBoardResponse result = check pipedriveClient->updateProjectBoard(1, {
    orderNr: 1,
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "order_nr": 1,
    "name": "Sample name"
  },
  "success": false
}
```

</div>
</details>

#### Project phases

<details>
<summary>getProjectPhases</summary>

<div>

Get project phases.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `boardId` | <code>int</code> | Yes | The ID of the board for which phases are requested. |

**Returns:** `GetProjectPhasesResponse|error`

**Sample code:**

```ballerina
pipedrive:GetProjectPhasesResponse result = check pipedriveClient->getProjectPhases(boardId = 1);
```

**Sample response:**

```json
{
  "data": [
    {
      "update_time": "2026-01-15T00:00:00",
      "board_id": 1,
      "order_nr": 1
    }
  ],
  "success": false
}
```

</div>
</details>

<details>
<summary>addProjectPhase</summary>

<div>

Add a project phase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddProjectPhaseRequest</code> | Yes | Request payload to add a project phase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectPhaseResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectPhaseResponse result = check pipedriveClient->addProjectPhase({
    boardId: 1,
    name: "Sample name",
    orderNr: 1
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "board_id": 1,
    "order_nr": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>getProjectPhase</summary>

<div>

Get details of a project phase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project phase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectPhaseResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectPhaseResponse result = check pipedriveClient->getProjectPhase(1);
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "board_id": 1,
    "order_nr": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>deleteProjectPhase</summary>

<div>

Delete a project phase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project phase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeleteProjectPhaseResponse|error`

**Sample code:**

```ballerina
pipedrive:DeleteProjectPhaseResponse result = check pipedriveClient->deleteProjectPhase(1);
```

**Sample response:**

```json
{
  "data": {
    "id": 1
  },
  "success": false
}
```

</div>
</details>

<details>
<summary>updateProjectPhase</summary>

<div>

Update a project phase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the project phase. |
| `payload` | <code>UpdateProjectPhaseRequest</code> | Yes | Request payload to update a project phase. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpsertProjectPhaseResponse|error`

**Sample code:**

```ballerina
pipedrive:UpsertProjectPhaseResponse result = check pipedriveClient->updateProjectPhase(1, {
    boardId: 1,
    orderNr: 1,
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "data": {
    "update_time": "2026-01-15T00:00:00",
    "board_id": 1,
    "order_nr": 1
  },
  "success": false
}
```

</div>
</details>

#### Users and followers

<details>
<summary>getUserFollowers</summary>

<div>

List followers of a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `cursor` | <code>string</code> | No | For pagination, the marker (an opaque string value) representing the first item on the next page. |
| `'limit` | <code>int</code> | No | For pagination, the limit of entries to be returned. If not provided, 100 items will be returned. Please note that a maximum value of 500 is allowed. |

**Returns:** `GetFollowersResponse|error`

**Sample code:**

```ballerina
pipedrive:GetFollowersResponse result = check pipedriveClient->getUserFollowers(1);
```

**Sample response:**

```json
{
  "success": false,
  "additional_data": {
    "next_cursor": "string"
  },
  "data": [
    {
      "user_id": 1,
      "add_time": "string"
    }
  ]
}
```

</div>
</details>
