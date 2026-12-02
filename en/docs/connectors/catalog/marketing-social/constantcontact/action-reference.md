---
connector: true
connector_name: "constantcontact"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Constant Contact connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage contacts, contact lists, tags, custom fields, segments, email campaigns and their reports, automations, events, social posts and partner accounts through version 3 of the Constant Contact API. |

---

## Client

The `Client` connects to the Constant Contact V3 API (`https://api.cc.email/v3`). It exposes 131 operations. Authenticate with an OAuth 2.0 access token, or with a refresh token and client credentials.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `xApiKey` | <code>string</code> | Required | API key issued for the application, sent in the x-api-key header |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Provides Auth configurations needed when communicating with a remote HTTP endpoint. |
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
import ballerinax/constantcontact;

final constantcontact:Client constantContactClient = check new ({auth: {token: accessToken}});
```

### Operations

#### Account

<details>
<summary>getUserPrivileges</summary>

<div>

GET User Privileges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UserPrivilegesResource|error`

**Sample code:**

```ballerina
constantcontact:UserPrivilegesResource result = check constantContactClient->getUserPrivileges();
```

**Sample response:**

The raw response content as `UserPrivilegesResource`.

</div>
</details>

<details>
<summary>getAccountSummary</summary>

<div>

GET a Summary of Account Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `extraFields` | <code>"physical_address"&#124;"company_logo"</code> | No | Use the `extra_fields` query parameter to include the `physical_address` and/or `company_logo` details in the response body. Use a comma separated list to include both (physical_address, company logo). |

**Returns:** `Customer|error`

**Sample code:**

```ballerina
constantcontact:Customer result = check constantContactClient->getAccountSummary();
```

**Sample response:**

```json
{
  "physical_address": {
    "country_code": "200",
    "address_line1": "string",
    "city": "string"
  },
  "website": "string",
  "contact_phone": "string",
  "last_name": "Sample name",
  "organization_name": "Sample name",
  "contact_email": "user@example.com"
}
```

</div>
</details>

<details>
<summary>updateAccountSummary</summary>

<div>

PUT (update) Account Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerPut</code> | Yes | In the request body, specify changes to account details by including and modifying all or select `CustomerPut` properties. Changes to read-only fields (`encoded_account_id`) are ignored. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomerPut|error`

**Sample code:**

```ballerina
constantcontact:CustomerPut result = check constantContactClient->updateAccountSummary({
    countryCode: "200",
    website: "string",
    contactPhone: "string",
    organizationPhone: "string"
});
```

**Sample response:**

```json
{
  "country_code": "200",
  "encoded_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "website": "string",
  "contact_phone": "string",
  "organization_phone": "string",
  "last_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getPhysicalAddress</summary>

<div>

GET the Physical Address for the Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountPhysicalAddress|error`

**Sample code:**

```ballerina
constantcontact:AccountPhysicalAddress result = check constantContactClient->getPhysicalAddress();
```

**Sample response:**

```json
{
  "country_code": "200",
  "address_line1": "string",
  "city": "string",
  "address_line3": "string",
  "address_line2": "string",
  "state_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>updatePhysicalAddress</summary>

<div>

PUT (update) the Physical Address for an Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountPhysicalAddress</code> | Yes | Include all `AccountPhysicalAddress` properties required for the specified `country_code` and then update only those properties that you want to change. Excluding a non-read only field from the request body removes it from the physical address. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountPhysicalAddress|error`

**Sample code:**

```ballerina
constantcontact:AccountPhysicalAddress result = check constantContactClient->updatePhysicalAddress({
    countryCode: "200",
    addressLine1: "string",
    city: "string",
    addressLine3: "string"
});
```

**Sample response:**

```json
{
  "country_code": "200",
  "address_line1": "string",
  "city": "string",
  "address_line3": "string",
  "address_line2": "string",
  "state_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>createPhysicalAddress</summary>

<div>

POST the Physical Address for the Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountPhysicalAddress</code> | Yes | Include all `AccountPhysicalAddress` properties required for the specified `country_code`. If a required property is not included or incorrectly formatted, a 400 error message is returned. If the address already exists, a 409 error message is returned. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountPhysicalAddress|error`

**Sample code:**

```ballerina
constantcontact:AccountPhysicalAddress result = check constantContactClient->createPhysicalAddress({
    countryCode: "200",
    addressLine1: "string",
    city: "string",
    addressLine3: "string"
});
```

**Sample response:**

```json
{
  "country_code": "200",
  "address_line1": "string",
  "city": "string",
  "address_line3": "string",
  "address_line2": "string",
  "state_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getCompanyLogo</summary>

<div>

GET the Company Logo for the Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CompanyLogo|error?`

**Sample code:**

```ballerina
constantcontact:CompanyLogo? result = check constantContactClient->getCompanyLogo();
```

**Sample response:**

```json
{
  "external_url": "https://example.com/resource",
  "internal_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>updateCompanyLogo</summary>

<div>

PUT (update) the Company Logo for the Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CompanyLogo</code> | Yes | Specify the company logo by including either `internal_id` or `external_url`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CompanyLogo|error`

**Sample code:**

```ballerina
constantcontact:CompanyLogo result = check constantContactClient->updateCompanyLogo({
    externalUrl: "https://example.com/resource",
    internalId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    url: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "external_url": "https://example.com/resource",
  "internal_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>listAccountEmailAddresses</summary>

<div>

GET a Collection of Account Email Addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `emailAddress` | <code>string</code> | No | Use the `email_address` query parameter to search for a specific account email address. |
| `roleCode` | <code>"CONTACT"&#124;"C"&#124;"BILLING"&#124;"B"&#124;"JOURNALING"&#124;"J"&#124;"REPLY_TO"&#124;"R"&#124;"OTHER"&#124;"O"</code> | No | Use the `role_code` query parameter to search for account emails that have a specific role. Each each email address in an account can have multiple roles or no role. Possible values are `CONTACT`, `BILLING`, `REPLY_TO`, `JOURNALING`, or `OTHER`. You can also abbreviate the value of this query parameter and use `C`,`B`,`R`,`J`, or `O`. |
| `confirmStatus` | <code>"CONFIRMED"&#124;"C"&#124;"UNCONFIRMED"&#124;"U"</code> | No | Use the `confirm_status` query parameter to search for account emails using the email status. Possible values are `CONFIRMED` or `UNCONFIRMED`. You can also abbreviate the values of this query parameter and use `C` or `U`. |

**Returns:** `AccountEmails|error`

**Sample code:**

```ballerina
constantcontact:AccountEmails result = check constantContactClient->listAccountEmailAddresses();
```

**Sample response:**

The raw response content as `AccountEmails`.

</div>
</details>

<details>
<summary>createAccountEmailAddress</summary>

<div>

POST Add an Account Email Address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccountEmailInput</code> | Yes | A JSON request payload containing the new email address you want to add to the Constant Contact account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountEmailCreateResponse|error`

**Sample code:**

```ballerina
constantcontact:AccountEmailCreateResponse result = check constantContactClient->createAccountEmailAddress({
    emailAddress: "user@example.com"
});
```

**Sample response:**

```json
{
  "email_id": 1,
  "email_address": "user@example.com",
  "confirm_status": "string"
}
```

</div>
</details>

#### Activities

<details>
<summary>listActivities</summary>

<div>

GET Activity Status Collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Specifies the number of results displayed per page of output, from 1 - 500, default = 50. Defaults to `50`. |
| `state` | <code>"processing"&#124;"completed"&#124;"cancelled"&#124;"failed"&#124;"timed_out"</code> | No | Use this parameter to filter the response to include only activities in one of the following states: cancelled, completed, failed, processing, or timed_out. |

**Returns:** `Activities|error`

**Sample code:**

```ballerina
constantcontact:Activities result = check constantContactClient->listActivities();
```

**Sample response:**

```json
{
  "activities": [
    {
      "completed_at": "string",
      "percent_done": 1,
      "updated_at": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getActivity</summary>

<div>

GET an Activity Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `activityId` | <code>string</code> | Yes | The unique ID of the activity to GET. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Activity|error`

**Sample code:**

```ballerina
constantcontact:Activity result = check constantContactClient->getActivity("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createContactsExport</summary>

<div>

Export Contacts to a File.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactsExport</code> | Yes | A JSON payload that specifies the contacts (rows in the CSV file) and contact properties (columns in the CSV file) you want to export. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityExportStatus|error`

**Sample code:**

```ballerina
constantcontact:ActivityExportStatus result = check constantContactClient->createContactsExport({
    tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    exclude: {
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    newSubscriber: false,
    segmentId: 1
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createContactDeleteActivity</summary>

<div>

Delete Contacts in Bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactDelete</code> | Yes | The request body contains an array of contact_ids &#60;em&#62;or&#60;/em&#62; list_ids. All contact_ids provided are deleted, or all members of each specified list_id are deleted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityDeleteStatus|error`

**Sample code:**

```ballerina
constantcontact:ActivityDeleteStatus result = check constantContactClient->createContactDeleteActivity({
    contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>importContactsCsv</summary>

<div>

Import Contacts using a CSV File.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ActivitiesContactsFileImportBody</code> | Yes | CSV file and import options for bulk contact import. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityImport|error`

**Sample code:**

```ballerina
constantcontact:ActivityImport result = check constantContactClient->importContactsCsv({
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    listIds: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    smsPermissionToSend: "not_set"
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>importContactsJson</summary>

<div>

Import Contacts using a JSON Payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactsJsonImport</code> | Yes | The JSON request payload that contains the contact data and contact lists for the import. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityImport|error`

**Sample code:**

```ballerina
constantcontact:ActivityImport result = check constantContactClient->importContactsJson({
    importData: [{
        country: "string",
        homeCountry: "string",
        city: "string"
    }],
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    smsPermissionToSend: "string"
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createListRemoveContactsActivity</summary>

<div>

Remove Contacts from Lists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ListActivityRemoveContacts</code> | Yes | The JSON payload used to create the Remove Contacts from Lists' activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityListsMembership|error`

**Sample code:**

```ballerina
constantcontact:ActivityListsMembership result = check constantContactClient->createListRemoveContactsActivity({
    'source: {
        tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        engagementLevel: "string",
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    exclude: {
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    }
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createListAddContactsActivity</summary>

<div>

Add Contacts to Lists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ListActivityAddContacts</code> | Yes | The JSON payload used to create the 'add contacts to lists' activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityListsMembership|error`

**Sample code:**

```ballerina
constantcontact:ActivityListsMembership result = check constantContactClient->createListAddContactsActivity({
    'source: {
        tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        engagementLevel: "string",
        segmentId: 1
    },
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    exclude: {
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    }
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createListDeleteActivity</summary>

<div>

Delete Contact Lists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ListIdList100</code> | Yes | An array of `list_id`'s to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityDeleteListsResponse|error`

**Sample code:**

```ballerina
constantcontact:ActivityDeleteListsResponse result = check constantContactClient->createListDeleteActivity({
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

<details>
<summary>createTagRemoveContactsActivity</summary>

<div>

Remove Tags from Contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TagAddRemoveContacts</code> | Yes | The JSON payload used to create an asynchronous activity that removes tags from contacts meeting your specified contact filtering criteria. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityTagging|error`

**Sample code:**

```ballerina
constantcontact:ActivityTagging result = check constantContactClient->createTagRemoveContactsActivity({
    tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    'source: {
        tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        newSubscriber: false,
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    exclude: {
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    }
});
```

**Sample response:**

```json
{
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "string",
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_errors": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>createTagAddContactsActivity</summary>

<div>

Add Tags to Contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TagAddRemoveContacts</code> | Yes | The JSON payload used to create an asynchronous activity that adds tags to contacts that meet your specified contact filtering criteria. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityTagging|error`

**Sample code:**

```ballerina
constantcontact:ActivityTagging result = check constantContactClient->createTagAddContactsActivity({
    tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    'source: {
        tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        newSubscriber: false,
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    },
    exclude: {
        contactIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
    }
});
```

**Sample response:**

```json
{
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "string",
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_errors": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>createTagDeleteActivity</summary>

<div>

Delete Tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TagIdList500Limit</code> | Yes | An array of string values (`tag_id`s) to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityTagging|error`

**Sample code:**

```ballerina
constantcontact:ActivityTagging result = check constantContactClient->createTagDeleteActivity({
    tagIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "string",
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_errors": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>createCustomFieldDeleteActivity</summary>

<div>

Delete Custom Fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomFieldId100</code> | Yes | An array of `custom_field_id`'s to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityDeleteCustomFields|error`

**Sample code:**

```ballerina
constantcontact:ActivityDeleteCustomFields result = check constantContactClient->createCustomFieldDeleteActivity({
    customFieldIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "completed_at": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "started_at": "string"
}
```

</div>
</details>

#### Contact exports

<details>
<summary>getContactsExport</summary>

<div>

Retrieve Exported Contacts File.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fileExportId` | <code>string</code> | Yes | The unique ID of the exported file provided in the results: section of the export contacts activity response. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check constantContactClient->getContactsExport("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Events

<details>
<summary>listEvents</summary>

<div>

GET a collection of events.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `next` | <code>string</code> | No | Cursor for retrieving the next page of results. This value is obtained from the `next_cursor` field in a previous response. |
| `prev` | <code>string</code> | No | Cursor for retrieving the previous page of results. This value is obtained from the `prev_cursor` field in a previous response. |
| `'limit` | <code>string</code> | No | Limit the number of results to return per page. Default and maximum is `100`. |
| `sortBy` | <code>string</code> | No | Use to sort resulting events by one of the following properties: `name`, `start_time`, `end_time`, `created_time`, or `updated_time`. |
| `sortOrder` | <code>string</code> | No | Sort order for the `sort_by parameter`. Accepted values include `ASC` (ascending) or `DESC` (descending). Defaults to `ASC` if `sort_by` is provided. |
| `eventStatus` | <code>string</code> | No | Use to return only events that meet the specified status. Acceptable values include `ACTIVE`,`DRAFT`, `COMPLETE`, `DELETED`,`CANCELLED`, and `ERROR`. |
| `searchText` | <code>string</code> | No | Use to return only events that include the specified text. |

**Returns:** `PaginationDtoEventListingDto|error`

**Sample code:**

```ballerina
constantcontact:PaginationDtoEventListingDto result = check constantContactClient->listEvents();
```

**Sample response:**

```json
{
  "prev_cursor": "string",
  "next_cursor": "string",
  "records": [
    {
      "registration_url": "https://example.com/resource",
      "address": {
        "address_type": "string"
      },
      "create_time": "string"
    }
  ],
  "total_records": 1
}
```

</div>
</details>

<details>
<summary>createDefaultEvent</summary>

<div>

POST (create) a new event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `startTime` | <code>string</code> | No | Event start time in ISO 8601 format. If not provided, defaults to a future date. |
| `name` | <code>string</code> | No | Name for the new event. If not provided, a default name will be generated. |
| `endTime` | <code>string</code> | No | Event end time in ISO 8601 format. If not provided, defaults to one hour after start time. |
| `placeholderCampaignId` | <code>string</code> | No | Placeholder campaign ID for the event. |

**Returns:** `EventDto|error`

**Sample code:**

```ballerina
constantcontact:EventDto result = check constantContactClient->createDefaultEvent();
```

**Sample response:**

```json
{
  "description": "Sample description",
  "default_track": {
    "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "restrict_to_single_ticket_flag": false,
    "create_time": "string"
  },
  "title": "string",
  "event_end": "string",
  "event_type": "string",
  "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "time_zone": "string",
  "location_type": "string",
  "event_start": "string",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getEvent</summary>

<div>

GET details for a single event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>boolean</code> | No | Use to include (`true`) or exclude (`false`) event setting properties in the results. |

**Returns:** `EventDto|error`

**Sample code:**

```ballerina
constantcontact:EventDto result = check constantContactClient->getEvent("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "description": "Sample description",
  "default_track": {
    "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "restrict_to_single_ticket_flag": false,
    "create_time": "string"
  },
  "title": "string",
  "event_end": "string",
  "event_type": "string",
  "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "time_zone": "string",
  "location_type": "string",
  "event_start": "string",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>updateEvent</summary>

<div>

PATCH (update) an event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event to update. |
| `payload` | <code>EventDto</code> | Yes | A JSON request body containing the event fields to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->updateEvent("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    description: "Sample description",
    defaultTrack: {
        campaignActivityId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        restrictToSingleTicketFlag: false,
        createTime: "string"
    },
    title: "string",
    eventEnd: "string",
    eventType: "string",
    campaignId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    timeZone: "string",
    locationType: "string",
    eventStart: "string",
    name: "Sample name"
});
```

</div>
</details>

<details>
<summary>copyEvent</summary>

<div>

POST (copy) an existing event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID of the event to copy. |
| `payload` | <code>EventCopyRequestDto</code> | Yes | A JSON request body containing the copy options. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EventDto|error`

**Sample code:**

```ballerina
constantcontact:EventDto result = check constantContactClient->copyEvent("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    targetEventName: "Sample name",
    sourceCampaignActivities: ["string"]
});
```

**Sample response:**

```json
{
  "description": "Sample description",
  "default_track": {
    "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "restrict_to_single_ticket_flag": false,
    "create_time": "string"
  },
  "title": "string",
  "event_end": "string",
  "event_type": "string",
  "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "time_zone": "string",
  "location_type": "string",
  "event_start": "string",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>checkInTickets</summary>

<div>

Check in event tickets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `payload` | <code>OrderTicketKeysRequestDto</code> | Yes | Set of order ticket keys to mark as checked in. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->checkInTickets("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    orderTicketKeys: ["string"]
});
```

</div>
</details>

<details>
<summary>undoCheckInTickets</summary>

<div>

Undo event ticket check-in.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `payload` | <code>OrderTicketKeysRequestDto</code> | Yes | Set of order ticket keys to mark as not checked in. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->undoCheckInTickets("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    orderTicketKeys: ["string"]
});
```

</div>
</details>

<details>
<summary>getEventRegistration</summary>

<div>

Get registration details for an event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `trackId` | <code>string</code> | Yes | The track key that uniquely identifies the event track. |
| `registrationId` | <code>string</code> | Yes | The ID that uniquely identifies the registration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DetailedRegistrationDto|error`

**Sample code:**

```ballerina
constantcontact:DetailedRegistrationDto result = check constantContactClient->getEventRegistration("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "checkedIn_tickets": 1,
  "display_physical_tickets": false,
  "registration_date": "2026-01-15T00:00:00",
  "tickets": [
    {
      "ticket_name": "Sample name",
      "editable": false,
      "price": 100.00
    }
  ],
  "registration_status": "string",
  "contact": [
    {
      "field_label": "string",
      "display_order": 1,
      "field_value": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listEventRegistrations</summary>

<div>

Get a list of registrations for an event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `trackId` | <code>string</code> | Yes | The track ID that uniquely identifies the event track. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `next` | <code>string</code> | No | Cursor for pagination used to get the next page of results (mutually exclusive with &#60;code&#62;prev&#60;/code&#62;). |
| `registrationStatus` | <code>"PENDING"&#124;"REGISTERED"&#124;"CANCELED"&#124;"EXPIRED"&#124;"IN_PROGRESS, FAILED"</code> | No | Filter registration results by status. |
| `paymentStatus` | <code>"PENDING"&#124;"PAID"&#124;"REFUNDED"&#124;"CANCELLED"&#124;"FAILED"&#124;"CHARGED_BACK"</code> | No | Filter registration results by payment status. |
| `prev` | <code>string</code> | No | Cursor for pagination used to get the previous page of results (mutually exclusive with &#60;code&#62;next&#60;/code&#62;). |
| `'limit` | <code>string</code> | No | Limit the number of results returned per page. If specifying both the &#60;code&#62;limit&#60;/code&#62; and &#60;code&#62;page_size&#60;/code&#62; query parameters, they must be the same value. |
| `sortBy` | <code>"first_name"&#124;"last_name"&#124;"email_address"&#124;"registration_status"&#124;"payment_status"&#124;"tickets"&#124;"total"</code> | No | Specify the field to use to sort the results. |
| `sortOrder` | <code>"ASC"&#124;"DESC"</code> | No | Use to specify how you want the results sorted. |
| `searchText` | <code>string</code> | No | Filter registration results by first name, last name, or email address. |
| `pageSize` | <code>string</code> | No | Alternative to the &#60;code&#62;limit&#60;/code&#62; parameter to limit the number of results returned per page. If specifying both the &#60;code&#62;limit&#60;/code&#62; and &#60;code&#62;page_size&#60;/code&#62; query parameters, they must be the same value. |

**Returns:** `PaginatedRegistrations|error`

**Sample code:**

```ballerina
constantcontact:PaginatedRegistrations result = check constantContactClient->listEventRegistrations("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "prev_cursor": "string",
  "next_cursor": "string",
  "records": [
    {
      "tickets": 1,
      "registration_status": "string",
      "payment_status": "string"
    }
  ],
  "total_records": 1
}
```

</div>
</details>

<details>
<summary>updateEventRegistrationStatus</summary>

<div>

Update status for event registrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `trackId` | <code>string</code> | Yes | The track key that uniquely identifies the event track. |
| `payload` | <code>RegistrationStatusUpdateRequestDto</code> | Yes | Registration status update request data. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `increaseCount` | <code>boolean</code> | No | Override count flag. |
| `increaseItemCount` | <code>boolean</code> | No | Override item count flag. |
| `returnItemsToInventory` | <code>boolean</code> | No | Return items to inventory flag. Defaults to `true`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->updateEventRegistrationStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    registrationStatus: "string",
    registrationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

</div>
</details>

<details>
<summary>updateEventRegistrationPaymentStatus</summary>

<div>

Update payment status for event registrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `eventId` | <code>string</code> | Yes | The ID that uniquely identifies the event. |
| `trackId` | <code>string</code> | Yes | The track key that uniquely identifies the event track. |
| `payload` | <code>PaymentStatusUpdateRequestDto</code> | Yes | Payment status update request data. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->updateEventRegistrationPaymentStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    paymentStatus: "string",
    registrationIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

</div>
</details>

#### Social

<details>
<summary>listSocialProfiles</summary>

<div>

GET social media profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>string[]</code> | No | Optional sub-resources to include. Use `accessible` to check if profiles are accessible on the network. |

**Returns:** `Profiles|error`

**Sample code:**

```ballerina
constantcontact:Profiles result = check constantContactClient->listSocialProfiles();
```

**Sample response:**

The raw response content as `Profiles`.

</div>
</details>

<details>
<summary>listSocialConnections</summary>

<div>

GET social network connections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ConnectionResponseDto|error`

**Sample code:**

```ballerina
constantcontact:ConnectionResponseDto result = check constantContactClient->listSocialConnections();
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>listSocialHashtagGroups</summary>

<div>

GET hashtag groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Maximum number of hashtag groups to retrieve per page. Default and maximum is `5`. Defaults to `5`. |
| `page` | <code>int</code> | No | Page number to retrieve (0-based). Defaults to `0`. |

**Returns:** `PagedHashtagGroupsDto|error`

**Sample code:**

```ballerina
constantcontact:PagedHashtagGroupsDto result = check constantContactClient->listSocialHashtagGroups();
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "hashtag_groups": [
    {
      "hashtag_group_name": "Sample name",
      "hashtag_names": [
        "string"
      ],
      "hashtag_group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "page": {
    "size": 1,
    "total_elements": 1,
    "page": 1,
    "total_pages": 1
  }
}
```

</div>
</details>

<details>
<summary>createSocialPost</summary>

<div>

POST (create) a social media post.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PostCreateDto</code> | Yes | The social post content and configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PostDto|error`

**Sample code:**

```ballerina
constantcontact:PostDto result = check constantContactClient->createSocialPost({
    profilePosts: [{
        profiles: [{
            profileId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }],
        images: [{
            url: "https://example.com/resource"
        }],
        postContentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }],
    status: "string",
    name: "Sample name",
    scheduledTime: "string"
});
```

**Sample response:**

```json
{
  "profile_posts": [
    {
      "profiles": [
        {
          "profile_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }
      ],
      "images": [
        {
          "url": "https://example.com/resource"
        }
      ],
      "post_content_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "status": "string",
  "name": "Sample name",
  "scheduled_time": "string",
  "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Segments

<details>
<summary>listSegments</summary>

<div>

GET all Segments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of segments to return on a page. Defaults to `"1000"`. |
| `sortBy` | <code>string</code> | No | Specify the segment sort order to use. Sort by name (`sort_by=name`) in ascending order, or sort by date (`sort_by=date`) in descending order with the most recently updated segments listed first. Defaults to `"date"`. |

**Returns:** `SegmentsDTO|error`

**Sample code:**

```ballerina
constantcontact:SegmentsDTO result = check constantContactClient->listSegments();
```

**Sample response:**

```json
{
  "segments": [
    {
      "name": "Sample name",
      "created_at": "string",
      "edited_at": "string"
    }
  ],
  "_links": {
    "next": {
      "href": "string"
    }
  }
}
```

</div>
</details>

<details>
<summary>createSegment</summary>

<div>

POST (create) a Segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SegmentData</code> | Yes | The segment `name` and `segment_criteria` (requires single-string escaped JSON). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SegmentDetail|error`

**Sample code:**

```ballerina
constantcontact:SegmentDetail result = check constantContactClient->createSegment({
    segmentCriteria: "string",
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "segment_criteria": "string",
  "name": "Sample name",
  "created_at": "string",
  "edited_at": "string",
  "segment_id": 1
}
```

</div>
</details>

<details>
<summary>getSegment</summary>

<div>

GET a Segment's Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `segmentId` | <code>int:Signed32</code> | Yes | The system-generated unique ID that identifies a segment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SegmentDetail|error`

**Sample code:**

```ballerina
constantcontact:SegmentDetail result = check constantContactClient->getSegment(1);
```

**Sample response:**

```json
{
  "segment_criteria": "string",
  "name": "Sample name",
  "created_at": "string",
  "edited_at": "string",
  "segment_id": 1
}
```

</div>
</details>

<details>
<summary>updateSegment</summary>

<div>

PUT (update) a Segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `segmentId` | <code>int:Signed32</code> | Yes | The system generated ID that uniquely identifies the segment that you want to modify. |
| `payload` | <code>SegmentData</code> | Yes | Include both the `name` and `segment_criteria` (single-string escaped JSON) in the body request, then make updates to either or both. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SegmentDetail|error`

**Sample code:**

```ballerina
constantcontact:SegmentDetail result = check constantContactClient->updateSegment(1, {
    segmentCriteria: "string",
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "segment_criteria": "string",
  "name": "Sample name",
  "created_at": "string",
  "edited_at": "string",
  "segment_id": 1
}
```

</div>
</details>

<details>
<summary>deleteSegment</summary>

<div>

DELETE a Segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `segmentId` | <code>int:Signed32</code> | Yes | The system generated ID that uniquely identifies the segment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteSegment(1);
```

</div>
</details>

<details>
<summary>renameSegment</summary>

<div>

PATCH (rename) a Segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `segmentId` | <code>int:Signed32</code> | Yes | The system generated ID that uniquely identifies the segment that you want to modify. |
| `payload` | <code>SegmentName</code> | Yes | Include the existing segment `name` in the body request, then rename the segment using a unique new name. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SegmentDetail|error`

**Sample code:**

```ballerina
constantcontact:SegmentDetail result = check constantContactClient->renameSegment(1, {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "segment_criteria": "string",
  "name": "Sample name",
  "created_at": "string",
  "edited_at": "string",
  "segment_id": 1
}
```

</div>
</details>

#### Contacts

<details>
<summary>getContact</summary>

<div>

GET a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | Unique ID of contact to GET. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>"custom_fields"&#124;"list_memberships"&#124;"phone_numbers"&#124;"street_addresses"&#124;"taggings"&#124;"notes"</code> | No | Use `include` to specify which contact sub-resources to include in the response. Use a comma to separate multiple sub-resources. Valid values: `custom_fields`, `list_memberships`, `phone_numbers`, `street_addresses`, `notes`, and `taggings`. |

**Returns:** `ContactResource|error`

**Sample code:**

```ballerina
constantcontact:ContactResource result = check constantContactClient->getContact("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "notes": [
    {
      "note_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string",
      "content": "string"
    }
  ],
  "custom_fields": [
    {
      "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "choice_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "value": "string"
    }
  ],
  "street_addresses": [
    {
      "kind": "string",
      "country": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "sms_channel": {
    "create_source": "string",
    "country_code": "200",
    "dial_code": "200"
  },
  "last_name": "Sample name",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>updateContact</summary>

<div>

PUT (update) a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | Unique ID of contact to update. |
| `payload` | <code>ContactPutRequest</code> | Yes | JSON payload defining the contact object, with updates. Any properties left blank or not included in the PUT payload are overwritten with null value - does not apply to contact subresources. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactResource|error`

**Sample code:**

```ballerina
constantcontact:ContactResource result = check constantContactClient->updateContact("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    updateSource: "2026-01-15T00:00:00",
    notes: [{
        noteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string",
        content: "string"
    }],
    customFields: [{
        customFieldId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        choiceIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        value: "string"
    }],
    streetAddresses: [{
        kind: "string",
        country: "string",
        city: "string"
    }]
});
```

**Sample response:**

```json
{
  "notes": [
    {
      "note_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string",
      "content": "string"
    }
  ],
  "custom_fields": [
    {
      "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "choice_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "value": "string"
    }
  ],
  "street_addresses": [
    {
      "kind": "string",
      "country": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "sms_channel": {
    "create_source": "string",
    "country_code": "200",
    "dial_code": "200"
  },
  "last_name": "Sample name",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>deleteContact</summary>

<div>

DELETE a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | Unique ID of contact to DELETE. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteContact("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listContacts</summary>

<div>

GET Contacts Collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `updatedBefore` | <code>string</code> | No | Use `updated_before` to search for contacts that have been updated before a specified date. To search for updated contacts within a date range, specify both `updated_after` and `updated_before` dates. Accepts ISO-8601 formatted dates. |
| `include` | <code>"custom_fields"&#124;"list_memberships"&#124;"phone_numbers"&#124;"street_addresses"&#124;"taggings"&#124;"notes"</code> | No | Use `include` to specify which contact sub-resources to include in the response. Use a comma to separate multiple sub-resources. Valid values: `custom_fields`, `list_memberships`, `taggings`, `notes`,`phone_numbers`, `street_addresses`. |
| `createdAfter` | <code>string</code> | No | Use `created_after` to search for contacts created after a specified date. To search for contacts created within a date range, specify both `created_after` and `created_before` dates. Accepts ISO-8601 formatted dates. |
| `includeCount` | <code>boolean</code> | No | Set `include_count=true` to include the total number of contacts (`contacts_count`) that meet all search criteria in the response body. |
| `tags` | <code>string</code> | No | Use to get contact details for up to 50 specified tags. Use a comma to separate each `tag_id`. |
| `optoutAfter` | <code>string</code> | No | Use `optout_after` to search for contacts that unsubscribed after a specified date. |
| `createdBefore` | <code>string</code> | No | Use `created_before` to search for contacts created before a specified date. To search for contacts created within a date range, specify both `created_after` and `created_before` dates. Accepts ISO-8601 formatted dates. |
| `lists` | <code>string</code> | No | Use the `lists` query parameter to search for contacts that are members of one or more specified lists. Use a comma to separate multiple `list_id` values, up to a maximum of 25. |
| `updatedAfter` | <code>string</code> | No | Use `updated_after` to search for contacts that have been updated after the date you specify. To search for updated contacts within a date range, specify both `updated_after` and `updated_before` dates. Accepts ISO-8601 formatted dates. |
| `'limit` | <code>int</code> | No | Specifies the number of results displayed per page of output in the response, from 1 - 500, default = 50. Defaults to `50`. |
| `optoutBefore` | <code>string</code> | No | Use `optout_before` to search for contacts that unsubscribed before a specified date. |
| `segmentId` | <code>string</code> | No | Use to get contacts that meet the segment criteria for a single specified `segment_id`. This query parameter can only be combined with the limit query parameter. When using the `segment_id` query parameter, the V3 API may return a 202 response code instead of a 200 response. The 202 response code indicates that your request has been accepted, but not fully completed. Retry sending your API request to return the completed results and a 200 response code. |
| `email` | <code>string</code> | No | Use the `email` query parameter to search for a contact using a specific email address. |
| `smsStatus` | <code>"all"&#124;"explicit"&#124;"unsubscribed"&#124;"pending_confirmation"&#124;"not_set"</code> | No | Use to get contacts by their SMS status. This parameter accepts one or more comma separated values: `all`, `explicit`, `unsubscribed`, `pending_confirmation`, `not_set`. |
| `status` | <code>"all"&#124;"active"&#124;"deleted"&#124;"not_set"&#124;"pending_confirmation"&#124;"temp_hold"&#124;"unsubscribed"</code> | No | Use the `status` query parameter to search for contacts by status. This parameter accepts one or more comma separated values: `all`, `active`, `deleted`, `not_set`, `pending_confirmation`, `temp_hold`, and `unsubscribed`. |

**Returns:** `Contacts|error`

**Sample code:**

```ballerina
constantcontact:Contacts result = check constantContactClient->listContacts();
```

**Sample response:**

```json
{
  "contacts_count": 1,
  "contacts": [
    {
      "custom_fields": [
        {
          "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
        }
      ],
      "street_addresses": [
        {
          "kind": "string"
        }
      ],
      "last_name": "Sample name"
    }
  ],
  "status": "string"
}
```

</div>
</details>

<details>
<summary>createContact</summary>

<div>

POST (create) a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactPostRequest</code> | Yes | The JSON payload defining the contact. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactResource|error`

**Sample code:**

```ballerina
constantcontact:ContactResource result = check constantContactClient->createContact({
    notes: [{
        noteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        createdAt: "string",
        content: "string"
    }],
    customFields: [{
        customFieldId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        choiceIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
        value: "string"
    }],
    streetAddresses: [{
        kind: "string",
        country: "string",
        city: "string"
    }],
    smsChannel: {
        fullSmsAddress: "string",
        smsChannelConsents: [{
            smsConsentPermission: "string",
            consentType: "string"
        }]
    }
});
```

**Sample response:**

```json
{
  "notes": [
    {
      "note_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "created_at": "string",
      "content": "string"
    }
  ],
  "custom_fields": [
    {
      "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "choice_ids": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "value": "string"
    }
  ],
  "street_addresses": [
    {
      "kind": "string",
      "country": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ],
  "sms_channel": {
    "create_source": "string",
    "country_code": "200",
    "dial_code": "200"
  },
  "last_name": "Sample name",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>createOrUpdateContact</summary>

<div>

Create or Update a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactCreateOrUpdateInput</code> | Yes | A JSON request body payload that contains the contact resource you are creating or updating. The request body must contain the `email_address` property and `list_memberships` array, or the `sms_channel` object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactCreateOrUpdateResponse|error`

**Sample code:**

```ballerina
constantcontact:ContactCreateOrUpdateResponse result = check constantContactClient->createOrUpdateContact({
    listMemberships: ["string"],
    streetAddress: {
        kind: "string",
        country: "string",
        city: "string"
    },
    customFields: [{
        customFieldId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        value: "string"
    }],
    smsChannel: {
        countryCode: "200",
        dialCode: "200",
        smsAddress: "string",
        smsChannelConsents: [{
            consentMediumDetails: "string",
            consentMediumType: "string",
            smsConsentPermission: "string",
            consentMediumUrl: "https://example.com/resource",
            consentType: "string"
        }]
    }
});
```

**Sample response:**

```json
{
  "action": "string",
  "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listContactIdXrefs</summary>

<div>

GET a collection of V2 and V3 API contact IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sequenceIds` | <code>string</code> | Yes | Comma delimited list of V2 API contact `ids` to cross-reference with the V3 API `contact_id` value. Endpoint accepts a maximum of 500 ids at a time. |

**Returns:** `ContactXrefs|error`

**Sample code:**

```ballerina
constantcontact:ContactXrefs result = check constantContactClient->listContactIdXrefs(sequenceIds = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "xrefs": [
    {
      "sequence_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getSmsEngagementHistory</summary>

<div>

GET SMS Engagement History for a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | The contact's unique ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SmsEngagementHistory|error`

**Sample code:**

```ballerina
constantcontact:SmsEngagementHistory result = check constantContactClient->getSmsEngagementHistory("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `SmsEngagementHistory`.

</div>
</details>

<details>
<summary>getContactConsentCounts</summary>

<div>

GET Contact Consent Counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>"new_subscriber"</code> | No | Use to return the total number of contacts that subscribed within the last 30 days in the results. |

**Returns:** `ContactsCounts|error`

**Sample code:**

```ballerina
constantcontact:ContactsCounts result = check constantContactClient->getContactConsentCounts();
```

**Sample response:**

```json
{
  "explicit": 1,
  "implicit": 1,
  "total": 1,
  "unsubscribed": 1,
  "pending": 1,
  "new_subscriber": 1
}
```

</div>
</details>

<details>
<summary>resubscribeContact</summary>

<div>

PUT Resubscribe a Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | The ID that uniquely identifies the contact to resubscribe. |
| `payload` | <code>ContactResubscribeRequest</code> | Yes | The JSON payload used to specify one (or more) contact lists to which the contact requested to be resubscribed. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->resubscribeContact("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    listIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

</div>
</details>

#### Contact custom fields

<details>
<summary>getCustomField</summary>

<div>

GET a custom_field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldId` | <code>string</code> | Yes | The ID that uniquely identifies the custom field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomField|error`

**Sample code:**

```ballerina
constantcontact:CustomField result = check constantContactClient->getCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "label": "string",
  "type": "string",
  "metadata": {
    "display_type": "string",
    "allow_negative": false,
    "display_format": "string"
  },
  "updated_at": "2026-01-15T00:00:00",
  "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>updateCustomField</summary>

<div>

Update a custom field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldId` | <code>string</code> | Yes | The ID that uniquely identifies the custom field to update. |
| `payload` | <code>CustomFieldPutRequest</code> | Yes | The JSON payload used to update an existing custom field. Any properties omitted in the PUT request are overwritten with a null value. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomField|error`

**Sample code:**

```ballerina
constantcontact:CustomField result = check constantContactClient->updateCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    label: "string",
    choices: [{
        displayOrder: 1,
        choiceLabel: "string",
        choiceId: 1
    }]
});
```

**Sample response:**

```json
{
  "label": "string",
  "type": "string",
  "metadata": {
    "display_type": "string",
    "allow_negative": false,
    "display_format": "string"
  },
  "updated_at": "2026-01-15T00:00:00",
  "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name"
}
```

</div>
</details>

<details>
<summary>deleteCustomField</summary>

<div>

DELETE a custom_field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldId` | <code>string</code> | Yes | The ID that uniquely identifies the custom field to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteCustomField("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listCustomFields</summary>

<div>

GET custom_fields Collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Specifies the number of results displayed per page of output, from 1 - 100, default = 50. Defaults to `50`. |

**Returns:** `CustomFields|error`

**Sample code:**

```ballerina
constantcontact:CustomFields result = check constantContactClient->listCustomFields();
```

**Sample response:**

```json
{
  "custom_fields": [
    {
      "label": "string",
      "type": "string",
      "updated_at": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCustomField</summary>

<div>

POST (create) a custom_field.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomFieldRequest</code> | Yes | The JSON payload required to create a new custom field. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CustomField|error`

**Sample code:**

```ballerina
constantcontact:CustomField result = check constantContactClient->createCustomField({
    metadata: {
        displayType: "string",
        allowNegative: false,
        displayFormat: "string"
    },
    label: "string",
    'type: "string",
    choices: [{
        displayOrder: 1,
        choiceLabel: "string"
    }]
});
```

**Sample response:**

```json
{
  "label": "string",
  "type": "string",
  "metadata": {
    "display_type": "string",
    "allow_negative": false,
    "display_format": "string"
  },
  "updated_at": "2026-01-15T00:00:00",
  "custom_field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name"
}
```

</div>
</details>

#### Contact lists

<details>
<summary>getList</summary>

<div>

GET a List.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>string</code> | Yes | The system generated ID that uniquely identifies a contact list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeMembershipCount` | <code>"all"&#124;"active"</code> | No | Returns the total number of contacts per list that meet your selection criteria. Set the `include_membership_count` to `active`, to count only active contacts, or `all` to include all contacts in the count. |

**Returns:** `ContactList|error`

**Sample code:**

```ballerina
constantcontact:ContactList result = check constantContactClient->getList("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "membership_count": 1,
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>updateList</summary>

<div>

PUT (update) a List.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>string</code> | Yes | Unique ID of the contact list to update. |
| `payload` | <code>ListInput</code> | Yes | JSON payload containing updates to the specified contact list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactListPutPost|error`

**Sample code:**

```ballerina
constantcontact:ContactListPutPost result = check constantContactClient->updateList("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name",
    description: "Sample description",
    favorite: false
});
```

**Sample response:**

```json
{
  "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string",
  "favorite": false
}
```

</div>
</details>

<details>
<summary>deleteList</summary>

<div>

DELETE a List.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>string</code> | Yes | Unique ID of the list to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityDeleteListResponse|error`

**Sample code:**

```ballerina
constantcontact:ActivityDeleteListResponse result = check constantContactClient->deleteList("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "activity_errors": [
    "string"
  ],
  "created_at": "string",
  "state": "string"
}
```

</div>
</details>

<details>
<summary>listLists</summary>

<div>

GET Lists Collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Use to specify the number of results displayed per page of output, from 1 - 500, default = 50. Defaults to `50`. |
| `name` | <code>string</code> | No | Use to get details for a single list by entering the full name of the list. |
| `includeMembershipCount` | <code>"all"&#124;"active"</code> | No | Use to include the total number of contacts per list. Set to `active`, to count only active (mailable) contacts, or `all` to count all contacts. |
| `includeCount` | <code>boolean</code> | No | Set `include_count` to `true` to return the total number of contact lists that meet your selection criteria. Defaults to `false`. |
| `channelType` | <code>"email"&#124;"sms"</code> | No | Use to return lists by channel type. The default value is `email`. |
| `includeSmsMembershipCount` | <code>boolean</code> | No | Set to `true` to return the total number of SMS members in each list. Only applicable when `channel_type` is `sms`. Default is `false`. |
| `status` | <code>"all"&#124;"active"&#124;"deleted"</code> | No | Use to get lists by status. Accepts comma-separated status values. |

**Returns:** `ContactListArray|error`

**Sample code:**

```ballerina
constantcontact:ContactListArray result = check constantContactClient->listLists();
```

**Sample response:**

```json
{
  "lists_count": 1,
  "lists": [
    {
      "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Sample name",
      "membership_count": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>createList</summary>

<div>

POST (create) a List.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ListInput</code> | Yes | JSON payload defining the new contact list. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactListPutPost|error`

**Sample code:**

```ballerina
constantcontact:ContactListPutPost result = check constantContactClient->createList({
    name: "Sample name",
    description: "Sample description",
    favorite: false
});
```

**Sample response:**

```json
{
  "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "updated_at": "2026-01-15T00:00:00",
  "description": "Sample description",
  "created_at": "string",
  "favorite": false
}
```

</div>
</details>

<details>
<summary>listListIdXrefs</summary>

<div>

GET a collection of V2 and V3 API List IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sequenceIds` | <code>string</code> | Yes | Comma delimited list of V2 API list `ids` to cross-reference with the V3 API `list_id` value. Endpoint accepts a maximum of 500 ids at a time. |

**Returns:** `ListXrefs|error`

**Sample code:**

```ballerina
constantcontact:ListXrefs result = check constantContactClient->listListIdXrefs(sequenceIds = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "xrefs": [
    {
      "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "sequence_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

#### Contact tags

<details>
<summary>getTag</summary>

<div>

GET Tag Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tagId` | <code>string</code> | Yes | The ID that uniquely identifies a tag (UUID format). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `includeCount` | <code>boolean</code> | No | Use to include (`true`) or exclude (`false`) the total number of tagged contacts (`contacts_count`) from the results. Defaults to `false`. |

**Returns:** `Tag|error`

**Sample code:**

```ballerina
constantcontact:Tag result = check constantContactClient->getTag("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "tag_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "string",
  "contacts_count": 1,
  "tag_source": "string"
}
```

</div>
</details>

<details>
<summary>updateTag</summary>

<div>

PUT (Update) a Tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tagId` | <code>string</code> | Yes | The system generated ID used to uniquely identify the tag that you want to rename (UUID format). |
| `payload` | <code>TagPut</code> | Yes | The JSON payload used to update the tag name (`name`). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tag|error`

**Sample code:**

```ballerina
constantcontact:Tag result = check constantContactClient->updateTag("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "tag_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "string",
  "contacts_count": 1,
  "tag_source": "string"
}
```

</div>
</details>

<details>
<summary>deleteTag</summary>

<div>

DELETE a Tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tagId` | <code>string</code> | Yes | The ID that uniquely identifies a tag in UUID format. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ActivityGeneric|error`

**Sample code:**

```ballerina
constantcontact:ActivityGeneric result = check constantContactClient->deleteTag("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": "string",
  "percent_done": 1,
  "updated_at": "2026-01-15T00:00:00",
  "activity_errors": [
    {
      "message": "string"
    }
  ],
  "created_at": "string"
}
```

</div>
</details>

<details>
<summary>listTags</summary>

<div>

GET Details for All Tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>int</code> | No | Use to specify the number of tag results (up to `500`) to display per page of output. The default is `50`. Defaults to `50`. |
| `includeCount` | <code>boolean</code> | No | Returns the total number of contacts (`contacts_count`) to which a tag applies. Defaults to `false`. |

**Returns:** `Tags|error`

**Sample code:**

```ballerina
constantcontact:Tags result = check constantContactClient->listTags();
```

**Sample response:**

```json
{
  "tags": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "tag_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTag</summary>

<div>

POST (Create) a Tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TagPost</code> | Yes | The JSON payload to use to create a new tag. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tag|error`

**Sample code:**

```ballerina
constantcontact:Tag result = check constantContactClient->createTag({
    name: "Sample name",
    tagSource: "string"
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "tag_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "string",
  "contacts_count": 1,
  "tag_source": "string"
}
```

</div>
</details>

#### Emails

<details>
<summary>listEmailCampaigns</summary>

<div>

GET a Collection of Email Campaigns.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `afterDate` | <code>string</code> | No | Use to return email campaigns with last `updated_at` timestamps that are after a specific date and time (in ISO-8601 format). Use with the `before_date` query parameter to get email campaigns sent within a specific date range. |
| `'limit` | <code>int:Signed32</code> | No | Specifies the number of campaigns to display on each page of output that is returned (from return 1 - 500). The default returns 50 campaigns per page. Defaults to `50`. |
| `beforeDate` | <code>string</code> | No | Use to return email campaigns with `updated_at` timestamps that are before a specific date and time (in ISO-8601 format). Use with the `after_date` query parameter to get email campaigns sent within a specific date range. |

**Returns:** `PagedEmailCampaignResponse|error`

**Sample code:**

```ballerina
constantcontact:PagedEmailCampaignResponse result = check constantContactClient->listEmailCampaigns();
```

**Sample response:**

```json
{
  "campaigns": [
    {
      "updated_at": "2026-01-15T00:00:00",
      "name": "Sample name",
      "created_at": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createEmailCampaign</summary>

<div>

POST (Create) a New Email Campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EmailCampaignComplete</code> | Yes | A JSON request body that contains the email content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailCampaign|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaign result = check constantContactClient->createEmailCampaign({
    name: "Sample name",
    emailCampaignActivities: [{
        formatType: 1,
        replyToEmail: "user@example.com",
        htmlContent: "string",
        fromEmail: "user@example.com",
        subject: "string",
        fromName: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "current_status": "string",
  "campaign_activities": [
    {
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "role": "string",
      "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "type": "string"
}
```

</div>
</details>

<details>
<summary>getEmailCampaign</summary>

<div>

GET Details About a Single Email Campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignId` | <code>string</code> | Yes | The ID (UUID format) that uniquely identifies this email campaign. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailCampaign|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaign result = check constantContactClient->getEmailCampaign("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "current_status": "string",
  "campaign_activities": [
    {
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "role": "string",
      "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "type": "string"
}
```

</div>
</details>

<details>
<summary>deleteEmailCampaign</summary>

<div>

DELETE an Email Campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignId` | <code>string</code> | Yes | The unique ID for the email campaign you are deleting. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteEmailCampaign("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>renameEmailCampaign</summary>

<div>

PATCH (Update) an Email Campaign Name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignId` | <code>string</code> | Yes | The unique identifier for an email campaign. |
| `payload` | <code>EmailCampaignName</code> | Yes | A JSON payload that contains the new email campaign name. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailCampaign|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaign result = check constantContactClient->renameEmailCampaign("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "updated_at": "2026-01-15T00:00:00",
  "name": "Sample name",
  "created_at": "string",
  "current_status": "string",
  "campaign_activities": [
    {
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "role": "string",
      "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "type": "string"
}
```

</div>
</details>

<details>
<summary>listEmailCampaignIdXrefs</summary>

<div>

GET a Collection of V2 and V3 API Email Campaign Identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `v2EmailCampaignIds` | <code>string</code> | Yes | Comma separated list of V2 API `campaignId` values. You can enter up to 50 V2 `campaignId` values in each request. |

**Returns:** `CrossReferenceResponse|error`

**Sample code:**

```ballerina
constantcontact:CrossReferenceResponse result = check constantContactClient->listEmailCampaignIdXrefs(v2EmailCampaignIds = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "xrefs": [
    {
      "v2_email_campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailCampaignActivity</summary>

<div>

GET a Single Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `include` | <code>"physical_address_in_footer"&#124;"permalink_url"&#124;"html_content"&#124;"document_properties"</code> | No | Use the `include` query parameter to enter a comma separated list of additional email campaign activity properties for the V3 API to return. Valid values are `physical_address_in_footer`, `permalink_url`, `html_content`, and `document_properties`. |

**Returns:** `EmailCampaignActivity|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaignActivity result = check constantContactClient->getEmailCampaignActivity("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "from_email": "user@example.com",
  "subject": "string",
  "from_name": "Sample name",
  "reply_to_email": "user@example.com",
  "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "role": "string"
}
```

</div>
</details>

<details>
<summary>updateEmailCampaignActivity</summary>

<div>

PUT (Update) An Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the email campaign activity you are updating. |
| `payload` | <code>EmailCampaignActivity</code> | Yes | A request body payload that contains the complete email campaign activity with your changes. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailCampaignActivity|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaignActivity result = check constantContactClient->updateEmailCampaignActivity("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    fromEmail: "user@example.com",
    subject: "string",
    fromName: "Sample name",
    replyToEmail: "user@example.com"
});
```

**Sample response:**

```json
{
  "from_email": "user@example.com",
  "subject": "string",
  "from_name": "Sample name",
  "reply_to_email": "user@example.com",
  "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "role": "string"
}
```

</div>
</details>

<details>
<summary>listEmailSchedules</summary>

<div>

GET an Email Campaign Activity Schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailScheduleResponse|error`

**Sample code:**

```ballerina
constantcontact:EmailScheduleResponse result = check constantContactClient->listEmailSchedules("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `EmailScheduleResponse`.

</div>
</details>

<details>
<summary>createEmailSchedule</summary>

<div>

POST (Create) an Email Campaign Activity Schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. You can only schedule email campaign activities that have the `primary_email` role. |
| `payload` | <code>EmailScheduleInput</code> | Yes | A request body payload that contains the date that you want Constant Contact to send your email campaign activity on. Use `"0"` as the date to have Constant Contact immediately send the email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailScheduleResponse|error`

**Sample code:**

```ballerina
constantcontact:EmailScheduleResponse result = check constantContactClient->createEmailSchedule("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    scheduledDate: "2026-01-15T00:00:00"
});
```

**Sample response:**

The raw response content as `EmailScheduleResponse`.

</div>
</details>

<details>
<summary>deleteEmailSchedules</summary>

<div>

DELETE an Email Campaign Activity Schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteEmailSchedules("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>createEmailTestSend</summary>

<div>

POST Test Send an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. You can only test send email campaign activities that have the `primary_email` role. |
| `payload` | <code>EmailTestSendInput</code> | Yes | A JSON request body that contains the recipients of the test email and an optional personal message. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->createEmailTestSend("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    emailAddresses: ["user@example.com"],
    personalMessage: "string"
});
```

</div>
</details>

<details>
<summary>getEmailCampaignActivityPreview</summary>

<div>

GET the HTML Preview of an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailCampaignActivityPreview|error`

**Sample code:**

```ballerina
constantcontact:EmailCampaignActivityPreview result = check constantContactClient->getEmailCampaignActivityPreview("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "preheader": "string",
  "reply_to_email": "user@example.com",
  "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "from_email": "user@example.com",
  "subject": "string",
  "preview_html_content": "string"
}
```

</div>
</details>

<details>
<summary>listEmailSendHistory</summary>

<div>

GET the Send History of an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. You can return the send history for `primary_email` and `resend` role email campaign activities. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EmailSendHistory|error`

**Sample code:**

```ballerina
constantcontact:EmailSendHistory result = check constantContactClient->listEmailSendHistory("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `EmailSendHistory`.

</div>
</details>

<details>
<summary>getNonOpenerResend</summary>

<div>

GET Details for a Resend to Non-openers Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ResendToNonOpeners|error`

**Sample code:**

```ballerina
constantcontact:ResendToNonOpeners result = check constantContactClient->getNonOpenerResend("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `ResendToNonOpeners`.

</div>
</details>

<details>
<summary>createNonOpenerResend</summary>

<div>

POST a Resend to Non-openers Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `payload` | <code>ResendToNonOpenersInput</code> | Yes | A JSON request body that specifies when to resend the campaign activity to non-openers. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ResendToNonOpenersObject|error`

**Sample code:**

```ballerina
constantcontact:ResendToNonOpenersObject result = check constantContactClient->createNonOpenerResend("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    resendSubject: "string",
    delayMinutes: 1,
    delayDays: 1
});
```

**Sample response:**

```json
{
  "resend_date": "2026-01-15T00:00:00",
  "delay_minutes": 1,
  "resend_request_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "resend_subject": "string",
  "delay_days": 1
}
```

</div>
</details>

<details>
<summary>deleteNonOpenerResend</summary>

<div>

DELETE a Resend to Non Openers Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `resendRequestId` | <code>string</code> | Yes | The unique ID associated with the resend for the email campaign activity (for example: `389093`). If the email campaign activity is currently in draft status, specify `DRAFT` as the ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteNonOpenerResend("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>getEmailCampaignAbTest</summary>

<div>

GET A/B Test Details for an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ABTestData|error`

**Sample code:**

```ballerina
constantcontact:ABTestData result = check constantContactClient->getEmailCampaignAbTest("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "winner_wait_duration": 1,
  "test_size": 1,
  "alternative_subject": "string"
}
```

</div>
</details>

<details>
<summary>createEmailCampaignAbTest</summary>

<div>

POST (Create) an A/B Test for an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `payload` | <code>ABTestData</code> | Yes | Specify the `alternative_subject` line, `test_size` percentage of contacts (value must from `5` to `50` inclusively), and the `winner_wait_duration` (value must be `6`, `12`, `24`, or `48` hours). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ABTestData|error`

**Sample code:**

```ballerina
constantcontact:ABTestData result = check constantContactClient->createEmailCampaignAbTest("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    winnerWaitDuration: 1,
    testSize: 1,
    alternativeSubject: "string"
});
```

**Sample response:**

```json
{
  "winner_wait_duration": 1,
  "test_size": 1,
  "alternative_subject": "string"
}
```

</div>
</details>

<details>
<summary>deleteEmailCampaignAbTest</summary>

<div>

DELETE an A/B Test for an Email Campaign Activity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for the primary email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteEmailCampaignAbTest("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Automations

<details>
<summary>listAutomations</summary>

<div>

List All Automations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `sortDirection` | <code>"ASC"&#124;"DESC"</code> | No | Sort direction, ASC or DESC. Defaults to DESC. |
| `channel` | <code>string</code> | No | Filter by channel. |
| `name` | <code>string</code> | No | Find by workflow name (exact match). |
| `createdFrom` | <code>"SCRATCH"&#124;"TEMPLATE"</code> | No | Filter by how the workflow was created. |
| `goals` | <code>string</code> | No | Filter by goal tags (e.g. post_purchase_followup, up_sell_and_cross_sell). |

**Returns:** `ListAutomationFlowsResponseDto|error`

**Sample code:**

```ballerina
constantcontact:ListAutomationFlowsResponseDto result = check constantContactClient->listAutomations();
```

**Sample response:**

```json
{
  "flow_summaries": [
    {
      "description": "Sample description",
      "promoted_by_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "update_date": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createAutomation</summary>

<div>

Create an Automation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TriggerDefDto</code> | Yes | Automation trigger definition (type, action_name, parameters, optional trigger_date and bounds). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `workflowName` | <code>string</code> | No | Use this query parameter to provide a workflow name and override the default name. |

**Returns:** `AutomationCampaign|error`

**Sample code:**

```ballerina
constantcontact:AutomationCampaign result = check constantContactClient->createAutomation({
    engagementLevel: "string",
    actionName: "Sample name",
    bounds: {
        before: "string",
        after: "string"
    },
    triggerDate: {
        monthField: "string",
        'type: "string",
        dayField: "string"
    }
});
```

**Sample response:**

```json
{
  "active_definition": {
    "state": "string"
  },
  "draft_definition": {
    "state": "string"
  },
  "name_explicitly_set": false,
  "name": "Sample name",
  "description": "Sample description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getAutomation</summary>

<div>

Retrieve an Automation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `automationFlowId` | <code>string</code> | Yes | Automation workflow identifier. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AutomationCampaign|error`

**Sample code:**

```ballerina
constantcontact:AutomationCampaign result = check constantContactClient->getAutomation("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "active_definition": {
    "state": "string"
  },
  "draft_definition": {
    "state": "string"
  },
  "name_explicitly_set": false,
  "name": "Sample name",
  "description": "Sample description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateAutomation</summary>

<div>

Update an Automation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `automationFlowId` | <code>string</code> | Yes | Automation workflow identifier. |
| `payload` | <code>AutomationCampaignUpdate</code> | Yes | Automation trigger definition (type, action_name, parameters, optional trigger_date and bounds). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AutomationCampaign|error`

**Sample code:**

```ballerina
constantcontact:AutomationCampaign result = check constantContactClient->updateAutomation("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    automationFlow: {
        nameExplicitlySet: false,
        name: "Sample name",
        description: "Sample description"
    }
});
```

**Sample response:**

```json
{
  "active_definition": {
    "state": "string"
  },
  "draft_definition": {
    "state": "string"
  },
  "name_explicitly_set": false,
  "name": "Sample name",
  "description": "Sample description",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Reports

<details>
<summary>getContactTracking</summary>

<div>

GET Contact Activity Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | The contact's ID for which tracking activity data is requested. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `trackingActivitiesList` | <code>string</code> | No | Specify one or more tracking activity types to include as a comma-delimited string. The `tracking_activities_list` and `tracking_activities_type` query parameters are mutually exclusive. |
| `trackingActivityType` | <code>string[]</code> | No | Specify one or more tracking activity types to include as an array. The `tracking_activities_list` and `tracking_activities_type` query parameters are mutually exclusive. |
| `includeCampaignActivityNames` | <code>boolean</code> | No | Default (`true`) returns campaign activity names in the results. Not including campaign activity names in the results (`false`), is more efficient. Defaults to `true`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return in a single page. Valid values are 1 to 100. Default is 100. Defaults to `"100"`. |

**Returns:** `ContactTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:ContactTrackingActivitiesPage result = check constantContactClient->getContactTracking("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "tracking_activity_type": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getContactOpenClickRate</summary>

<div>

GET Average Open and Click Rates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | The contact id which is requesting tracking activity data (e.g. aa9ff7b0-478d-11e6-8059-00163e3c8e19). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'start` | <code>string</code> | Yes | The starting date, in ISO 8601 format, to use to get campaigns. For example: 2019-01-01T00:00:00-0500. |
| `end` | <code>string</code> | Yes | The ending date, in ISO 8601 format, to use to get campaigns. For example: 2019-12-01T00:00:00-0500. |

**Returns:** `ContactOpenAndClickRates|error`

**Sample code:**

```ballerina
constantcontact:ContactOpenAndClickRates result = check constantContactClient->getContactOpenClickRate("3fa85f64-5717-4562-b3fc-2c963f66afa6", 'start = "string", end = "string");
```

**Sample response:**

```json
{
  "average_open_rate": 100.00,
  "average_click_rate": 100.00,
  "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "included_activities_count": 1
}
```

</div>
</details>

<details>
<summary>getContactActivitySummary</summary>

<div>

GET Contact Action Summary.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactId` | <code>string</code> | Yes | The contact id which is requesting tracking activity data (e.g. aa9ff7b0-478d-11e6-8059-00163e3c8e19). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'start` | <code>string</code> | Yes | The starting date, in ISO 8601 format, to use to get campaigns. For example: 2019-01-01T00:00:00-0500. |
| `end` | <code>string</code> | Yes | The ending date, in ISO 8601 format, to use to get campaigns. For example: 2019-12-01T00:00:00-0500. |

**Returns:** `ContactCampaignActivitiesSummary|error`

**Sample code:**

```ballerina
constantcontact:ContactCampaignActivitiesSummary result = check constantContactClient->getContactActivitySummary("3fa85f64-5717-4562-b3fc-2c963f66afa6", 'start = "string", end = "string");
```

**Sample response:**

```json
{
  "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "campaign_activities": [
    {
      "start_on": "string",
      "em_clicks": 1,
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "em_forwards": 1,
      "em_opens": 1,
      "em_bounces": 1,
      "em_unsubscribes": 1,
      "em_sends": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailLinksReport</summary>

<div>

GET an Email Links Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `noClicks` | <code>boolean</code> | No | Set this query parameter to `true` to return details for links that were not clicked in the response results. Defaults to `false`. |

**Returns:** `EmailLinks|error`

**Sample code:**

```ballerina
constantcontact:EmailLinks result = check constantContactClient->getEmailLinksReport("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "link_click_counts": [
    {
      "list_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "unique_clicks": 1,
      "link_tag": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailSends</summary>

<div>

GET an Email Sends Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `SendsTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:SendsTrackingActivitiesPage result = check constantContactClient->getEmailSends("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailOpens</summary>

<div>

GET an Email Opens Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The unique ID for an email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `OpensTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:OpensTrackingActivitiesPage result = check constantContactClient->getEmailOpens("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailUniqueOpens</summary>

<div>

GET an Email Unique Opens Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `OpensTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:OpensTrackingActivitiesPage result = check constantContactClient->getEmailUniqueOpens("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailDidNotOpens</summary>

<div>

GET an Email Did Not Opens Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `DidNotOpensTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:DidNotOpensTrackingActivitiesPage result = check constantContactClient->getEmailDidNotOpens("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailClicks</summary>

<div>

GET an Email Clicks Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |
| `urlId` | <code>int</code> | No | The ID that uniquely identifies a single link URL for which you want to get a clicks report. |

**Returns:** `ClicksTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:ClicksTrackingActivitiesPage result = check constantContactClient->getEmailClicks("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "link_url": "https://example.com/resource",
      "url_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailForwards</summary>

<div>

GET an Email Forwards Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `ForwardsTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:ForwardsTrackingActivitiesPage result = check constantContactClient->getEmailForwards("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailOptouts</summary>

<div>

GET an Email Opt-outs Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |

**Returns:** `OptoutsTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:OptoutsTrackingActivitiesPage result = check constantContactClient->getEmailOptouts("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {},
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailBounces</summary>

<div>

GET an Email Bounces Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The ID that uniquely identifies the email campaign activity to use for this report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | The number of tracking activities to return on a page. Defaults to `"500"`. |
| `bounceCode` | <code>("B"&#124;"D"&#124;"F"&#124;"S"&#124;"V"&#124;"X"&#124;"Z")[]</code> | No | To return results for a specific bounce code, select the `bounce_code` from the drop-down list. To return results for multiple codes, repeat the bounce code parameter for each. For example, to return results for bounce codes `B` and `D` use `bounce_code=B&bounce_code=D`. |

**Returns:** `BouncesTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:BouncesTrackingActivitiesPage result = check constantContactClient->getEmailBounces("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {},
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "bounce_code": "200"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCampaignPerformanceStats</summary>

<div>

GET Campaign Performance Statistics.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter campaigns by adjusted_timestamp (default) or start_at. Defaults to `"adjusted_timestamp"`. |
| `endAt` | <code>string</code> | No | The date range end in ISO 8601 format (e.g. '2016-01-27T21:56:37.011Z'). |
| `count` | <code>string</code> | No | Number of campaign stats to return in a single request. |
| `startAt` | <code>string</code> | No | The date range start in ISO 8601 format (e.g. '2016-01-27T21:56:37.011Z'). |

**Returns:** `CampaignPerformanceStatsQueryResult|error`

**Sample code:**

```ballerina
constantcontact:CampaignPerformanceStatsQueryResult result = check constantContactClient->getCampaignPerformanceStats();
```

**Sample response:**

```json
{
  "errors": [
    {
      "error_message": "string",
      "error_key": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailCampaignSummaries</summary>

<div>

GET an Email Campaigns Summary Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `'limit` | <code>string</code> | No | Use the `limit` query parameter to limit the number of email campaign summaries to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `BulkEmailCampaignSummariesPage|error`

**Sample code:**

```ballerina
constantcontact:BulkEmailCampaignSummariesPage result = check constantContactClient->getEmailCampaignSummaries();
```

**Sample response:**

```json
{
  "bulk_email_campaign_summaries": [
    {
      "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "campaign_type": "string",
      "last_sent_date": "2026-01-15T00:00:00"
    }
  ],
  "aggregate_percents": {
    "bounce": 100.00,
    "unsubscribe": 100.00,
    "did_not_open": 100.00
  }
}
```

</div>
</details>

<details>
<summary>getEmailCampaignStats</summary>

<div>

GET an Email Campaign Stats Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignIds` | <code>string</code> | Yes | A comma-separated list of `campaign_id`s (UUID's). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CampaignStatsQueryResultEmail|error`

**Sample code:**

```ballerina
constantcontact:CampaignStatsQueryResultEmail result = check constantContactClient->getEmailCampaignStats("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "results": [
    {
      "last_refresh_time": "string",
      "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "error_message": "string",
      "error_key": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getEmailCampaignActivityStats</summary>

<div>

GET an Email Campaign Activity Stats Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityIds` | <code>string</code> | Yes | A comma-separated list of `campaign_activity_id`s (UUID's). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CampaignActivityStatsQueryResultEmail|error`

**Sample code:**

```ballerina
constantcontact:CampaignActivityStatsQueryResultEmail result = check constantContactClient->getEmailCampaignActivityStats("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "results": [
    {
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "last_refresh_time": "string",
      "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "errors": [
    {
      "error_message": "string",
      "error_key": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageUniqueContactClicks</summary>

<div>

GET a Unique Contacts Clicks Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact click results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to return only contacts that match a contacts full or partial first or last name, or email. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactClickTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactClickTrackingActivitiesPage result = check constantContactClient->getLandingPageUniqueContactClicks("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "link_url": "https://example.com/resource",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageUniqueContactOpens</summary>

<div>

GET a Unique Contacts Opens Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact open results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to only include contacts that contain a certain value. This parameter does full and partial matches and applies to the contact first name, last name, and email fields. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactOpensTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactOpensTrackingActivitiesPage result = check constantContactClient->getLandingPageUniqueContactOpens("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageContactOpens</summary>

<div>

GET a Contacts Opens Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact open results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to only include contacts that contain a certain value. This parameter does full and partial matches and applies to the contact first name, last name, and email fields. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactOpensTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactOpensTrackingActivitiesPage result = check constantContactClient->getLandingPageContactOpens("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageUniqueContactUpdates</summary>

<div>

GET a Unique Contacts Updates Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact open results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to only include contacts that contain a certain value. This parameter does full and partial matches and applies to the contact first name, last name, and email fields. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactUpdateTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactUpdateTrackingActivitiesPage result = check constantContactClient->getLandingPageUniqueContactUpdates("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageUniqueContactAdds</summary>

<div>

GET a Unique Contacts Adds Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to only include contacts that contain a certain value. This parameter does full and partial matches and applies to the contact first name, last name, and email fields. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactAddTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactAddTrackingActivitiesPage result = check constantContactClient->getLandingPageUniqueContactAdds("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLandingPageUniqueContactSmsOptIns</summary>

<div>

GET a Unique Contacts SMS Opt-In Landing Page Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignActivityId` | <code>string</code> | Yes | The landing page `campaign_activity_id` (UUID's) to use to get unique contact click results. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `contactsFilter` | <code>string</code> | No | Use to filter the results to return only contacts that match a contacts full or partial first or last name, or email. For example: Josie or Jo. |
| `'limit` | <code>string</code> | No | Use to limit the number of contact tracking activities to return on a single page. The default is `50` and the maximum is `500` per page. Defaults to `"50"`. |

**Returns:** `PContactSMSOptInTrackingActivitiesPage|error`

**Sample code:**

```ballerina
constantcontact:PContactSMSOptInTrackingActivitiesPage result = check constantContactClient->getLandingPageUniqueContactSmsOptIns("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "tracking_activities": [
    {
      "tracking_activity_type": "string",
      "created_time": "string",
      "campaign_activity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "email_address": "user@example.com",
      "contact_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getSmsCampaignSummaries</summary>

<div>

GET an SMS Campaigns Summary Report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `endAt` | <code>string</code> | No | Use to limit the results to include SMS campaign summary details for SMS campaigns sent on or before the `end_at` date you specify. ISO 8601 format. |
| `'limit` | <code>string</code> | No | Use to limit the number of results to return on a single page (from 1 to 50). The default setting is 50. Defaults to `"50"`. |
| `startAt` | <code>string</code> | Yes | Use to limit the results to include SMS campaign summary details for SMS campaigns sent on or after the required `start_at` date you specify. ISO 8601 format. |

**Returns:** `SmsCampaignSummariesPage|error`

**Sample code:**

```ballerina
constantcontact:SmsCampaignSummariesPage result = check constantContactClient->getSmsCampaignSummaries(startAt = "string");
```

**Sample response:**

```json
{
  "_links": {
    "next": {
      "href": "string"
    }
  },
  "bulk_sms_campaign_summaries": [
    {
      "campaign_name": "Sample name",
      "campaign_type": "string",
      "unique_counts": {
        "optouts": 1,
        "clicks": 1,
        "delivers": 1,
        "sends": 1
      },
      "campaign_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "last_sent_date": "2026-01-15T00:00:00"
    }
  ],
  "aggregate_percents": {
    "bounce": 100.00,
    "unsubscribe": 100.00,
    "deliver": 100.00
  }
}
```

</div>
</details>

#### Partner

<details>
<summary>listPartnerAccounts</summary>

<div>

GET Partner Client Accounts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `accountType` | <code>"all"&#124;"managed"&#124;"unmanaged"</code> | No | Filters client account results by account type: `all` (default), `managed`, or `unmanaged`. Excluding the `account_type` query parameter returns all client accounts for the partner. Defaults to `"all"`. |
| `offset` | <code>string</code> | No | Depending on the `limit` you specify, the system determines the `offset` parameter to use (number of records to skip) and includes it in the link used to get the next page of results. |
| `'limit` | <code>string</code> | No | The number of client accounts to return on each page of results. The default value is `50`. Entering a `limit` value less than the minimum (`10`) or greater than the maximum (`50`) is ignored and the system uses the default values. Depending on the `limit` you specify, the system determines the `offset` parameter to use (number of records to skip) and includes it in the link used to get the next page of results. Defaults to `"50"`. |

**Returns:** `PartnerAccount|error`

**Sample code:**

```ballerina
constantcontact:PartnerAccount result = check constantContactClient->listPartnerAccounts();
```

**Sample response:**

```json
{
  "site_owner_list": [
    {
      "encoded_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "subscriber_count": 1,
      "billing_status": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPartnerAccount</summary>

<div>

POST (create) a Partner Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Provision</code> | Yes | Create a new Constant Contact client account under your partner account. All required properties must be included in the JSON payload request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProvisionResponse|error`

**Sample code:**

```ballerina
constantcontact:ProvisionResponse result = check constantContactClient->createPartnerAccount({
    contactEmail: "user@example.com",
    countryCode: "200",
    loginName: "Sample name",
    stateCode: "200"
});
```

**Sample response:**

```json
{
  "provision_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "encoded_account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getPartnerAccountPlan</summary>

<div>

GET Billing Plan Details for a Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | Specify the client's unique `encoded_account_id`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PlanTiersObject|error`

**Sample code:**

```ballerina
constantcontact:PlanTiersObject result = check constantContactClient->getPartnerAccountPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "plan_type": "string",
  "current_tiers": [
    {
      "tier": 1,
      "tier_max": 100.00,
      "usage_type": "string"
    }
  ],
  "billing_day_of_month": 1,
  "billing_status": "string"
}
```

</div>
</details>

<details>
<summary>updatePartnerAccountPlan</summary>

<div>

PUT (update) Billing Plan Details for a Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | Specify the client's unique `encoded_account_id`. |
| `payload` | <code>PlanInfo</code> | Yes | `plan_type`: Updates the billing plan assigned to a client account to a different `plan_type`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PlanTiersObject|error`

**Sample code:**

```ballerina
constantcontact:PlanTiersObject result = check constantContactClient->updatePartnerAccountPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    planType: "string",
    billingDayOfMonth: 1,
    planGroupId: 1
});
```

**Sample response:**

```json
{
  "plan_type": "string",
  "current_tiers": [
    {
      "tier": 1,
      "tier_max": 100.00,
      "usage_type": "string"
    }
  ],
  "billing_day_of_month": 1,
  "billing_status": "string"
}
```

</div>
</details>

<details>
<summary>cancelPartnerAccountPlan</summary>

<div>

PUT Cancel the Billing Plan for a Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | The system generated ID that uniquely identifies the client account. |
| `payload` | <code>AccountCancellation</code> | Yes | By default, the current date and time is automatically used as the cancellation date. However, you can specify a future date and time to cancel the account (`effective_date`) in the request body in ISO format. You can also enter the client's cancellation reason (`reason_id`). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AccountCancellation|error`

**Sample code:**

```ballerina
constantcontact:AccountCancellation result = check constantContactClient->cancelPartnerAccountPlan("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    effectiveDate: "2026-01-15T00:00:00",
    reasonId: 1
});
```

**Sample response:**

```json
{
  "effective_date": "2026-01-15T00:00:00",
  "reason_id": 1
}
```

</div>
</details>

<details>
<summary>sendPartnerAccountRequest</summary>

<div>

POST Send an API request on Behalf of a Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | An encoded account id for a managed account in your partnership. |
| `payload` | <code>PartnerAccountOperationsRequest</code> | Yes | A JSON request body that contains the structure of the HTTP request you are instructing Constant Contact to send on behalf of specific managed account in your partnership. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->sendPartnerAccountRequest("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    accountOperationMethod: "string",
    accountOperationUrl: "https://example.com/resource",
    accountOperationPayload: "string",
    accountOperationPathParameters: [{
        pathParamKey: "string",
        pathParamValue: "string"
    }]
});
```

</div>
</details>

<details>
<summary>createPartnerSsoUser</summary>

<div>

POST a User Under a Partner's SSO-Enabled Client Account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | The encoded account ID that identifies the partner's client account to which to add the new user. |
| `payload` | <code>SSOUser</code> | Yes | The JSON payload used to create a new user under the specified partner's client account. All request body properties are required (`first_name`, `last_name`, `role_name`, `contact_email`, `login_name`, `external_id`, `external_provider`). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->createPartnerSsoUser("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    roleName: "Sample name",
    loginName: "Sample name",
    lastName: "Sample name",
    externalId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    firstName: "Sample name",
    externalProvider: "string",
    contactEmail: "user@example.com"
});
```

</div>
</details>

<details>
<summary>unsubscribePartnerContacts</summary>

<div>

POST Unsubscribe Contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedAccountId` | <code>string</code> | Yes | The encoded account ID that uniquely identifies the partner's client account. |
| `payload` | <code>ContactsUnsubscribeBody</code> | Yes | The JSON payload. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PartnerUnsubscribeResponse|error`

**Sample code:**

```ballerina
constantcontact:PartnerUnsubscribeResponse result = check constantContactClient->unsubscribePartnerContacts("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    updateSource: "Account",
    emailAddresses: ["user@example.com"],
    optOutReason: "string",
    deleteContacts: false
});
```

**Sample response:**

```json
{
  "unsubscribed_count": 1
}
```

</div>
</details>

<details>
<summary>listWebhookSubscriptions</summary>

<div>

GET a Collection of Webhook Topic Subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhooksSubscriptionCollection|error`

**Sample code:**

```ballerina
constantcontact:WebhooksSubscriptionCollection result = check constantContactClient->listWebhookSubscriptions();
```

**Sample response:**

The raw response content as `WebhooksSubscriptionCollection`.

</div>
</details>

<details>
<summary>getWebhookSubscription</summary>

<div>

GET Webhook Topic Subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `topicId` | <code>string</code> | Yes | Identifies a webhook topic. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhooksSubscriptionResponse|error`

**Sample code:**

```ballerina
constantcontact:WebhooksSubscriptionResponse result = check constantContactClient->getWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "topic_description": "Sample description",
  "hook_uri": "string",
  "topic_name": "Sample name",
  "topic_id": 1
}
```

</div>
</details>

<details>
<summary>updateWebhookSubscription</summary>

<div>

PUT Webhook Topic Subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `topicId` | <code>string</code> | Yes | Identifies a webhook topic. |
| `payload` | <code>WebhooksSubscriptionBody</code> | Yes | A JSON payload containing a callback URI. Constant Contact uses this callback URI to notify you about your chosen topic. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhooksSubscriptionPutResp|error`

**Sample code:**

```ballerina
constantcontact:WebhooksSubscriptionPutResp result = check constantContactClient->updateWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    hookUri: "string"
});
```

**Sample response:**

```json
{
  "hook_uri": "string",
  "topic_id": 1
}
```

</div>
</details>

<details>
<summary>deleteWebhookSubscription</summary>

<div>

DELETE Webhook Topic Subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `topicId` | <code>string</code> | Yes | Identifies a webhook topic. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check constantContactClient->deleteWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>sendTestWebhook</summary>

<div>

POST Test Send Webhook Notification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `topicId` | <code>string</code> | Yes | Identifies a webhook topic. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhooksTestSend|error`

**Sample code:**

```ballerina
constantcontact:WebhooksTestSend result = check constantContactClient->sendTestWebhook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "topic_description": "Sample description",
  "hook_uri": "string",
  "topic_name": "Sample name",
  "topic_id": 1
}
```

</div>
</details>
