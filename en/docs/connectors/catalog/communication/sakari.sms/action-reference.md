---
connector: true
connector_name: "sakari.sms"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Sakari Sms connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides access to all Sakari SMS platform operations including contacts, messages, conversations, templates, campaigns, drip campaigns, autoresponders, tracked links, and webhooks. |

---

## Client

The `Client` provides access to all Sakari SMS platform operations, including contacts, messaging, conversations, templates, campaigns, drip campaigns, autoresponders, tracked links, webhooks, and account management.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | `{}` | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | `{}` | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting forwarded/x-forwarded header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | `{}` | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (accept-encoding) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | `{}` | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | `{}` | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side |

### Initializing the client

```ballerina
import ballerinax/sakari.sms;

sms:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
sms:Client client = check new (config);
```

### Operations

#### Account

<details>
<summary>getBalance</summary>

<div>

Retrieves the current balance of a Sakari account, including the remaining message segments that the balance can pay for.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `BalanceResponse|error`

**Sample code:**

```ballerina
sms:BalanceResponse result = check client->getBalance("acc_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "country": "US",
    "balance": 10.50,
    "segmentPrice": 0.015,
    "segments": 700
  }
}
```

</div>
</details>

#### Contacts

<details>
<summary>listContacts</summary>

<div>

Retrieves a paginated list of contacts in the account, optionally filtered by name, mobile number, email address, or tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `firstName` | <code>string</code> | No | Filter by first name or part of |
| `lastName` | <code>string</code> | No | Filter by last name or part of |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |
| `mobile` | <code>string</code> | No | Filter by mobile or part of |
| `email` | <code>string</code> | No | Filter by email or part of |
| `tags` | <code>string</code> | No | Filter by tag(s) |

**Returns:** `ContactsResponse|error`

**Sample code:**

```ballerina
sms:ContactsResponse result = check client->listContacts("acc_01", offset = 0, 'limit = 10);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "c_01",
      "firstName": "Jane",
      "lastName": "Doe",
      "mobile": {"number": "+15550001234", "country": "US", "valid": true},
      "email": "jane.doe@example.com",
      "valid": true,
      "created": {"at": "2024-01-15T10:00:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContact</summary>

<div>

Creates a new contact in the account. The `mergeStrategy` query parameter controls how existing contacts with matching mobile numbers are handled.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>ContactRequest</code> | Yes | Contact to create, as JSON, or a CSV file of contacts to upload |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `mergeStrategy` | `"append"\|"core"\|"remove"` | No | Determines how existing contacts with matching mobile numbers are treated |

**Returns:** `CreateContactResponse|error`

**Sample code:**

```ballerina
sms:CreateContactResponse result = check client->createContact("acc_01", {
    firstName: "Jane",
    lastName: "Doe",
    mobile: {number: "+15550001234", country: "US"}
}, mergeStrategy = "append");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 1, "hasNext": false},
  "data": [
    {
      "id": "c_01",
      "firstName": "Jane",
      "lastName": "Doe",
      "mobile": {"number": "+15550001234", "country": "US", "valid": true},
      "valid": true,
      "created": {"at": "2024-01-15T10:00:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>getContact</summary>

<div>

Retrieves a single contact by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `contactId` | <code>string</code> | Yes | ID of contact to return |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `ContactResponse|error`

**Sample code:**

```ballerina
sms:ContactResponse result = check client->getContact("acc_01", "c_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "c_01",
    "firstName": "Jane",
    "lastName": "Doe",
    "mobile": {"number": "+15550001234", "country": "US", "valid": true},
    "email": "jane.doe@example.com",
    "valid": true,
    "created": {"at": "2024-01-15T10:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>updateContact</summary>

<div>

Updates an existing contact's details by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `contactId` | <code>string</code> | Yes | ID of contact |
| `payload` | <code>ContactRequest</code> | Yes | Contact fields to update |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `ContactResponse|error`

**Sample code:**

```ballerina
sms:ContactResponse result = check client->updateContact("acc_01", "c_01", {
    firstName: "Janet"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "c_01",
    "firstName": "Janet",
    "lastName": "Doe",
    "mobile": {"number": "+15550001234", "country": "US", "valid": true},
    "valid": true
  }
}
```

</div>
</details>

<details>
<summary>deleteContact</summary>

<div>

Permanently deletes a contact by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `contactId` | <code>string</code> | Yes | Contact id to delete |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->deleteContact("acc_01", "c_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

#### Messages

<details>
<summary>listMessages</summary>

<div>

Retrieves a paginated list of messages, optionally filtered by contact or conversation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `contactId` | <code>string</code> | No | ID of contact |
| `conversationId` | <code>string</code> | No | ID of conversation |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |

**Returns:** `MessagesResponse|error`

**Sample code:**

```ballerina
sms:MessagesResponse result = check client->listMessages("acc_01", conversationId = "conv_01", 'limit = 5);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 5, "hasNext": false},
  "data": [
    {
      "id": "msg_01",
      "message": "Hi Jane, welcome aboard!",
      "outgoing": true,
      "read": true,
      "status": "delivered",
      "type": "SMS",
      "phoneNumber": "+15550009999",
      "segments": 1,
      "price": 0.015,
      "created": {"at": "2024-01-15T10:05:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>sendMessages</summary>

<div>

Sends SMS or MMS messages to one or more recipients, identified by contacts, conversations, or a filter over the contact list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>SendMessagesRequest</code> | Yes | Message to send and the recipients to send it to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SendMessagesResponse|error`

**Sample code:**

```ballerina
sms:SendMessagesResponse result = check client->sendMessages("acc_01", {
    template: "Hi {{{firstName}}}, welcome aboard! Reply STOP to opt out.",
    contacts: [{id: "c_01"}]
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "valid": 1,
    "requested": 1,
    "jobId": "job_01",
    "estimatedPrice": 0.015,
    "invalid": [],
    "messages": [
      {
        "id": "msg_01",
        "status": "queued",
        "message": "Hi Jane, welcome aboard! Reply STOP to opt out.",
        "outgoing": true,
        "type": "SMS",
        "created": {"at": "2024-01-15T10:05:00Z"}
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>getMessage</summary>

<div>

Retrieves a single message by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `messageId` | <code>string</code> | Yes | ID of message to return |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `MessageResponse|error`

**Sample code:**

```ballerina
sms:MessageResponse result = check client->getMessage("acc_01", "msg_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "msg_01",
    "message": "Hi Jane, welcome aboard!",
    "outgoing": true,
    "read": true,
    "status": "delivered",
    "type": "SMS",
    "phoneNumber": "+15550009999",
    "segments": 1,
    "price": 0.015,
    "created": {"at": "2024-01-15T10:05:00Z"}
  }
}
```

</div>
</details>

#### Conversations

<details>
<summary>listConversations</summary>

<div>

Retrieves a paginated list of message threads between the account and its contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |

**Returns:** `ConversationsResponse|error`

**Sample code:**

```ballerina
sms:ConversationsResponse result = check client->listConversations("acc_01", offset = 0, 'limit = 50);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 50, "hasNext": false},
  "data": [
    {
      "id": "conv_01",
      "type": "SMS",
      "contact": {"id": "c_01", "firstName": "Jane", "lastName": "Doe"},
      "lastMessage": {
        "id": "msg_01",
        "message": "Hi Jane, welcome aboard!",
        "status": "delivered",
        "created": {"at": "2024-01-15T10:05:00Z"}
      },
      "created": {"at": "2024-01-15T10:00:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>getConversation</summary>

<div>

Retrieves a single conversation by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `conversationId` | <code>string</code> | Yes | ID of conversation to return |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `ConversationResponse|error`

**Sample code:**

```ballerina
sms:ConversationResponse result = check client->getConversation("acc_01", "conv_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "conv_01",
    "type": "SMS",
    "contact": {"id": "c_01", "firstName": "Jane", "lastName": "Doe"},
    "lastMessage": {
      "id": "msg_01",
      "message": "Hi Jane, welcome aboard!",
      "status": "delivered",
      "created": {"at": "2024-01-15T10:05:00Z"}
    },
    "created": {"at": "2024-01-15T10:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>closeConversation</summary>

<div>

Closes an open conversation by its unique identifier, marking it as resolved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `conversationId` | <code>string</code> | Yes | ID of conversation |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `ConversationResponse|error`

**Sample code:**

```ballerina
sms:ConversationResponse result = check client->closeConversation("acc_01", "conv_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "conv_01",
    "type": "SMS",
    "closed": "2024-01-15T11:00:00Z",
    "contact": {"id": "c_01", "firstName": "Jane", "lastName": "Doe"},
    "created": {"at": "2024-01-15T10:00:00Z"}
  }
}
```

</div>
</details>

#### Templates

<details>
<summary>listTemplates</summary>

<div>

Retrieves a paginated list of message templates, optionally filtered by name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |
| `name` | <code>string</code> | No | Filter by name or part of |

**Returns:** `TemplatesResponse|error`

**Sample code:**

```ballerina
sms:TemplatesResponse result = check client->listTemplates("acc_01", 'limit = 10);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "tmpl_01",
      "name": "Welcome message",
      "template": "Hi {{{firstName}}}, welcome aboard!",
      "type": "SMS",
      "created": {"at": "2024-01-15T09:00:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplate</summary>

<div>

Creates a new reusable message template in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>Template</code> | Yes | Template to create |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `TemplateResponse|error`

**Sample code:**

```ballerina
sms:TemplateResponse result = check client->createTemplate("acc_01", {
    name: "Welcome message",
    template: "Hi {{{firstName}}}, welcome aboard! Reply STOP to opt out.",
    'type: "SMS"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "tmpl_01",
    "name": "Welcome message",
    "template": "Hi {{{firstName}}}, welcome aboard! Reply STOP to opt out.",
    "type": "SMS",
    "created": {"at": "2024-01-15T09:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>getTemplate</summary>

<div>

Retrieves a single message template by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `templateId` | <code>string</code> | Yes | ID of template to return |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `TemplateResponse|error`

**Sample code:**

```ballerina
sms:TemplateResponse result = check client->getTemplate("acc_01", "tmpl_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "tmpl_01",
    "name": "Welcome message",
    "template": "Hi {{{firstName}}}, welcome aboard!",
    "type": "SMS",
    "created": {"at": "2024-01-15T09:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>updateTemplate</summary>

<div>

Updates an existing message template's fields by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `templateId` | <code>string</code> | Yes | ID of template |
| `payload` | <code>Template</code> | Yes | Template fields to update |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `TemplateResponse|error`

**Sample code:**

```ballerina
sms:TemplateResponse result = check client->updateTemplate("acc_01", "tmpl_01", {
    name: "Welcome message v2",
    template: "Hi {{{firstName}}}, thanks for joining!",
    'type: "SMS"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "tmpl_01",
    "name": "Welcome message v2",
    "template": "Hi {{{firstName}}}, thanks for joining!",
    "type": "SMS",
    "updated": {"at": "2024-01-16T09:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>deleteTemplate</summary>

<div>

Permanently deletes a message template by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `templateId` | <code>string</code> | Yes | Template id to delete |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->deleteTemplate("acc_01", "tmpl_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

#### Campaigns

<details>
<summary>listCampaigns</summary>

<div>

Retrieves a paginated list of campaigns in the account, optionally filtered by name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |
| `name` | <code>string</code> | No | Filter by name or part of |

**Returns:** `CampaignsResponse|error`

**Sample code:**

```ballerina
sms:CampaignsResponse result = check client->listCampaigns("acc_01", 'limit = 10);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "camp_01",
      "name": "January Promo",
      "template": "Hi {{{firstName}}}, check out our January deals!",
      "created": {"at": "2024-01-10T08:00:00Z"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCampaign</summary>

<div>

Creates a new broadcast campaign in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>CampaignRequest</code> | Yes | Campaign to create |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `CampaignResponse|error`

**Sample code:**

```ballerina
sms:CampaignResponse result = check client->createCampaign("acc_01", {
    template: "Hi {{{firstName}}}, check out our January deals!"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "camp_01",
    "name": "January Promo",
    "template": "Hi {{{firstName}}}, check out our January deals!",
    "created": {"at": "2024-01-10T08:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>createAndExecuteCampaign</summary>

<div>

Creates a new campaign and immediately executes it, sending messages to all contacts in the specified list via the specified group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>QuickCampaignRequest</code> | Yes | Campaign to create and execute |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `QuickCampaignResponse|error`

**Sample code:**

```ballerina
sms:QuickCampaignResponse result = check client->createAndExecuteCampaign("acc_01", {
    name: "Welcome Campaign",
    listId: "list_01",
    groupId: "grp_01",
    message: {message: "Hi {{{firstName}}}, welcome!"}
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "campaign": {
      "id": "camp_01",
      "name": "Welcome Campaign"
    },
    "job": {
      "id": "job_01",
      "status": "running",
      "submitted": 100,
      "failures": 0,
      "price": 1.50,
      "invalid": [],
      "created": {"at": "2024-01-15T10:00:00Z"}
    }
  }
}
```

</div>
</details>

<details>
<summary>getCampaign</summary>

<div>

Retrieves a single campaign by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `campaignId` | <code>string</code> | Yes | ID of campaign to return |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `CampaignResponse|error`

**Sample code:**

```ballerina
sms:CampaignResponse result = check client->getCampaign("acc_01", "camp_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "camp_01",
    "name": "January Promo",
    "template": "Hi {{{firstName}}}, check out our January deals!",
    "created": {"at": "2024-01-10T08:00:00Z"},
    "updated": {"at": "2024-01-10T08:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>updateCampaign</summary>

<div>

Updates an existing campaign's fields by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `campaignId` | <code>string</code> | Yes | ID of campaign |
| `payload` | <code>CampaignRequest</code> | Yes | Campaign fields to update |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `CampaignResponse|error`

**Sample code:**

```ballerina
sms:CampaignResponse result = check client->updateCampaign("acc_01", "camp_01", {
    template: "Hi {{{firstName}}}, updated message!"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "camp_01",
    "name": "January Promo",
    "template": "Hi {{{firstName}}}, updated message!",
    "updated": {"at": "2024-01-16T08:00:00Z"}
  }
}
```

</div>
</details>

<details>
<summary>deleteCampaign</summary>

<div>

Permanently deletes a campaign by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `campaignId` | <code>string</code> | Yes | Campaign id to delete |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->deleteCampaign("acc_01", "camp_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

#### Drip Campaigns

<details>
<summary>listDripCampaigns</summary>

<div>

Retrieves a paginated list of drip campaigns in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |
| `'limit` | <code>int</code> | No | Maximum number of results to return (1 to 100) |

**Returns:** `DripCampaignsResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignsResponse result = check client->listDripCampaigns("acc_01", 'limit = 10);
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "drip_01",
      "name": "Onboarding sequence",
      "active": true,
      "messages": [
        {"id": "dm_01", "message": "Welcome! Day 1 message.", "delay": {"days": 0, "hours": 0, "minutes": 0}}
      ],
      "trigger": {"type": "list", "delay": {"days": 0, "hours": 0, "minutes": 0}}
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDripCampaign</summary>

<div>

Creates a new drip campaign that sends a sequence of timed messages to contacts after a trigger event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>CreateUpdateDripCampaign</code> | Yes | Drip campaign to create |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `DripCampaignResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignResponse result = check client->createDripCampaign("acc_01", {
    name: "Onboarding sequence",
    messages: [{
        message: "Welcome! Here is what to expect.",
        delay: {days: 0, hours: 0, minutes: 0}
    }],
    trigger: {'type: "list", delay: {days: 0, hours: 0, minutes: 0}}
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "drip_01",
    "name": "Onboarding sequence",
    "active": false,
    "messages": [
      {"id": "dm_01", "message": "Welcome! Here is what to expect.", "delay": {"days": 0, "hours": 0, "minutes": 0}}
    ],
    "trigger": {"type": "list", "delay": {"days": 0, "hours": 0, "minutes": 0}}
  }
}
```

</div>
</details>

<details>
<summary>getDripCampaign</summary>

<div>

Retrieves a single drip campaign by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `DripCampaignResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignResponse result = check client->getDripCampaign("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "drip_01",
    "name": "Onboarding sequence",
    "active": true,
    "messages": [
      {"id": "dm_01", "message": "Welcome! Here is what to expect.", "delay": {"days": 0, "hours": 0, "minutes": 0}}
    ],
    "trigger": {"type": "list", "delay": {"days": 0, "hours": 0, "minutes": 0}}
  }
}
```

</div>
</details>

<details>
<summary>updateDripCampaign</summary>

<div>

Updates an existing drip campaign's definition by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `payload` | <code>CreateUpdateDripCampaign</code> | Yes | Updated drip campaign |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `DripCampaignResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignResponse result = check client->updateDripCampaign("acc_01", "drip_01", {
    name: "Onboarding sequence v2",
    messages: [
        {message: "Welcome!", delay: {days: 0, hours: 0, minutes: 0}},
        {message: "Day 3 check-in!", delay: {days: 3, hours: 0, minutes: 0}}
    ],
    trigger: {'type: "list", delay: {days: 0, hours: 0, minutes: 0}}
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "drip_01",
    "name": "Onboarding sequence v2",
    "active": false,
    "messages": [
      {"id": "dm_01", "message": "Welcome!", "delay": {"days": 0, "hours": 0, "minutes": 0}},
      {"id": "dm_02", "message": "Day 3 check-in!", "delay": {"days": 3, "hours": 0, "minutes": 0}}
    ],
    "trigger": {"type": "list", "delay": {"days": 0, "hours": 0, "minutes": 0}}
  }
}
```

</div>
</details>

<details>
<summary>deleteDripCampaign</summary>

<div>

Permanently deletes a drip campaign by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->deleteDripCampaign("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

<details>
<summary>duplicateDripCampaign</summary>

<div>

Creates a copy of an existing drip campaign with the same messages and settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `DripCampaignResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignResponse result = check client->duplicateDripCampaign("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "drip_02",
    "name": "Onboarding sequence (copy)",
    "active": false,
    "messages": [
      {"id": "dm_03", "message": "Welcome! Here is what to expect.", "delay": {"days": 0, "hours": 0, "minutes": 0}}
    ],
    "trigger": {"type": "list", "delay": {"days": 0, "hours": 0, "minutes": 0}}
  }
}
```

</div>
</details>

<details>
<summary>activateDripCampaign</summary>

<div>

Activates a drip campaign so it begins enrolling contacts when trigger events occur.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->activateDripCampaign("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

<details>
<summary>deactivateDripCampaign</summary>

<div>

Deactivates a drip campaign, stopping it from enrolling new contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `SuccessResponse|error`

**Sample code:**

```ballerina
sms:SuccessResponse result = check client->deactivateDripCampaign("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

<details>
<summary>migrateDripCampaignToWorkflow</summary>

<div>

Converts a drip campaign to the newer workflow format, returning the resulting workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `WorkflowResponse|error`

**Sample code:**

```ballerina
sms:WorkflowResponse result = check client->migrateDripCampaignToWorkflow("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "wf_01",
    "name": "Onboarding sequence",
    "created": {"at": "2024-01-15T12:00:00Z", "by": {"id": "usr_01"}},
    "updated": {"at": "2024-01-15T12:00:00Z", "by": {"id": "usr_01"}},
    "versions": []
  }
}
```

</div>
</details>

<details>
<summary>listDripCampaignExecutions</summary>

<div>

Retrieves the contact executions for a drip campaign, showing each contact's progress and current status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `dripCampaignId` | <code>string</code> | Yes | Drip Campaign to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `versionId` | <code>string</code> | No | versionId of the desired Workflow Version |
| `offset` | <code>int</code> | No | Results to skip when paginating through a result set |

**Returns:** `DripCampaignExecutionsResponse|error`

**Sample code:**

```ballerina
sms:DripCampaignExecutionsResponse result = check client->listDripCampaignExecutions("acc_01", "drip_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "exec_01",
      "status": "active",
      "entered": "2024-01-15T10:00:00Z",
      "contact": {
        "id": "c_01",
        "firstName": "Jane",
        "lastName": "Doe"
      }
    }
  ]
}
```

</div>
</details>

#### Autoresponders

<details>
<summary>listAutoresponders</summary>

<div>

Retrieves all autoresponder rules configured for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `AutorespondersResponse|error`

**Sample code:**

```ballerina
sms:AutorespondersResponse result = check client->listAutoresponders("acc_01");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 50, "hasNext": false},
  "data": [
    {
      "id": "ar_01",
      "match": "HELP",
      "response": "Need help? Call us at 1-800-555-0100.",
      "advanced": false,
      "scheduleType": "in office"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createAutoresponder</summary>

<div>

Creates a new autoresponder rule that automatically replies to incoming messages matching a pattern.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>AutoresponderRequest</code> | Yes | Autoresponder to create |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `AutoresponderResponse|error`

**Sample code:**

```ballerina
sms:AutoresponderResponse result = check client->createAutoresponder("acc_01", {
    'match: "HELP",
    response: "Need help? Call us at 1-800-555-0100.",
    scheduleType: "in office"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "ar_01",
    "match": "HELP",
    "response": "Need help? Call us at 1-800-555-0100.",
    "advanced": false,
    "scheduleType": "in office"
  }
}
```

</div>
</details>

<details>
<summary>getAutoresponder</summary>

<div>

Retrieves a single autoresponder rule by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `autoresponderId` | <code>string</code> | Yes | Autoresponder to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `AutoresponderResponse|error`

**Sample code:**

```ballerina
sms:AutoresponderResponse result = check client->getAutoresponder("acc_01", "ar_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "ar_01",
    "match": "HELP",
    "response": "Need help? Call us at 1-800-555-0100.",
    "advanced": false,
    "scheduleType": "in office"
  }
}
```

</div>
</details>

<details>
<summary>updateAutoresponder</summary>

<div>

Updates an existing autoresponder rule's fields by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `autoresponderId` | <code>string</code> | Yes | Autoresponder to apply operations to |
| `payload` | <code>AutoresponderRequest</code> | Yes | Autoresponder fields to update |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `AutoresponderResponse|error`

**Sample code:**

```ballerina
sms:AutoresponderResponse result = check client->updateAutoresponder("acc_01", "ar_01", {
    'match: "HELP",
    response: "Updated help response. Call 1-800-555-9999.",
    scheduleType: "in office"
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "ar_01",
    "match": "HELP",
    "response": "Updated help response. Call 1-800-555-9999.",
    "advanced": false,
    "scheduleType": "in office"
  }
}
```

</div>
</details>

<details>
<summary>deleteAutoresponder</summary>

<div>

Removes an autoresponder rule by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `autoresponderId` | <code>string</code> | Yes | Autoresponder to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `BasicResponse|error`

**Sample code:**

```ballerina
sms:BasicResponse result = check client->deleteAutoresponder("acc_01", "ar_01");
```

**Sample response:**

```json
{
  "success": true
}
```

</div>
</details>

#### Tracked Links

<details>
<summary>listLinks</summary>

<div>

Retrieves a paginated list of tracked short links in the account, optionally filtered by a search term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `q` | <code>string</code> | No | General search term that searches across multiple fields |

**Returns:** `LinksResponse|error`

**Sample code:**

```ballerina
sms:LinksResponse result = check client->listLinks("acc_01", q = "promo");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "lnk_01",
      "name": "January Promo",
      "destinationUrl": "https://example.com/promo",
      "shortenedUrl": "https://sms.to/p/abc123",
      "keyId": "abc123",
      "contactTracking": true,
      "sourceTracking": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLink</summary>

<div>

Retrieves a single tracked short link by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `linkId` | <code>string</code> | Yes | ID of link |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `LinkResponse|error`

**Sample code:**

```ballerina
sms:LinkResponse result = check client->getLink("acc_01", "lnk_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "lnk_01",
    "name": "January Promo",
    "destinationUrl": "https://example.com/promo",
    "shortenedUrl": "https://sms.to/p/abc123",
    "keyId": "abc123",
    "contactTracking": true,
    "sourceTracking": false,
    "stats": {
      "totalClicks": 150,
      "uniqueClicks": 120,
      "ctr": 0.08
    }
  }
}
```

</div>
</details>

<details>
<summary>deleteLink</summary>

<div>

Permanently deletes a tracked short link by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `linkId` | <code>string</code> | Yes | ID of link |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteLink("acc_01", "lnk_01");
```

</div>
</details>

<details>
<summary>listLinkSources</summary>

<div>

Retrieves the click sources of a tracked link, showing which senders or campaigns generated clicks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `linkId` | <code>string</code> | Yes | ID of link |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `sources` | <code>string</code> | No | Sources to analyse |

**Returns:** `LinkSourcesResponse|error`

**Sample code:**

```ballerina
sms:LinkSourcesResponse result = check client->listLinkSources("acc_01", "lnk_01");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 10, "hasNext": false},
  "data": [
    {
      "id": "src_01",
      "name": "campaign:camp_01",
      "stats": {
        "totalClicks": 80,
        "uniqueClicks": 65,
        "ctr": 0.065
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLinkSource</summary>

<div>

Retrieves a single click source of a tracked link by its source identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `linkId` | <code>string</code> | Yes | ID of link to return |
| `sourceId` | <code>string</code> | Yes | Source to analyse |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `LinkSourceResponse|error`

**Sample code:**

```ballerina
sms:LinkSourceResponse result = check client->getLinkSource("acc_01", "lnk_01", "src_01");
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "src_01",
    "name": "campaign:camp_01",
    "stats": {
      "totalClicks": 80,
      "uniqueClicks": 65,
      "ctr": 0.065
    }
  }
}
```

</div>
</details>

<details>
<summary>getLinkSourceStats</summary>

<div>

Retrieves daily click statistics for a specific source of a tracked link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `linkId` | <code>string</code> | Yes | ID of link to return |
| `sourceId` | <code>string</code> | Yes | Source to analyse |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `LinkSourceStatsResponse|error`

**Sample code:**

```ballerina
sms:LinkSourceStatsResponse result = check client->getLinkSourceStats("acc_01", "lnk_01", "src_01");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 30, "hasNext": false},
  "data": [
    {"date": "2024-01-15", "value": 25},
    {"date": "2024-01-16", "value": 30}
  ]
}
```

</div>
</details>

#### Webhooks

<details>
<summary>listWebhooks</summary>

<div>

Retrieves all active webhook subscriptions configured for the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `WebhooksResponse|error`

**Sample code:**

```ballerina
sms:WebhooksResponse result = check client->listWebhooks("acc_01");
```

**Sample response:**

```json
{
  "success": true,
  "pagination": {"offset": 0, "limit": 50, "hasNext": false},
  "data": [
    {
      "id": "wh_01",
      "destination": "https://my-app.example.com/webhook",
      "type": "message",
      "eventTypes": ["message-received", "message-sent"]
    }
  ]
}
```

</div>
</details>

<details>
<summary>subscribeWebhook</summary>

<div>

Creates a new webhook subscription that notifies a callback URL when selected events occur.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `payload` | <code>SubscribeWebhookRequest</code> | Yes | Callback URL and the event types to subscribe to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `WebhookResponse|error`

**Sample code:**

```ballerina
sms:WebhookResponse result = check client->subscribeWebhook("acc_01", {
    url: "https://my-app.example.com/webhook",
    eventTypes: ["message-received", "message-sent"]
});
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "id": "wh_01",
    "destination": "https://my-app.example.com/webhook",
    "type": "message",
    "eventTypes": ["message-received", "message-sent"]
  }
}
```

</div>
</details>

<details>
<summary>unsubscribeWebhook</summary>

<div>

Removes a webhook subscription identified by its callback URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `url` | <code>string</code> | Yes | Callback URL of the webhook subscription to remove, as a plain URL |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->unsubscribeWebhook("acc_01", "https://my-app.example.com/webhook");
```

</div>
</details>

#### Available Phone Numbers

<details>
<summary>listAvailablePhoneNumbers</summary>

<div>

Retrieves phone numbers that are available to add to the account, filtered by country, area code, features, or other criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>string</code> | Yes | Account to apply operations to |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |
| `country` | <code>string</code> | No | Country in question |
| `features` | <code>string</code> | No | Features for phone number |
| `contains` | <code>string</code> | No | What should be in the string |
| `areaCode` | <code>string</code> | No | Area Code for phone number |
| `postalCode` | <code>string</code> | No | Postal code for Number |
| `'type` | <code>string</code> | No | Phone number type |

**Returns:** `AvailablePhoneNumbersResponse|error`

**Sample code:**

```ballerina
sms:AvailablePhoneNumbersResponse result = check client->listAvailablePhoneNumbers("acc_01", country = "US", areaCode = "415");
```

**Sample response:**

```json
{
  "success": true,
  "data": [
    {
      "number": "+14155550100",
      "country": "US",
      "type": "local",
      "features": ["SMS", "MMS"],
      "price": "$1.00/month"
    }
  ]
}
```

</div>
</details>

#### File Sharing

<details>
<summary>shareFile</summary>

<div>

Uploads a file to Sakari's hosting and returns a short link that can be embedded in messages or used as MMS media.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>byte[]</code> | Yes | File to share |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `ShareFileResponse|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("image.png");
sms:ShareFileResponse result = check client->shareFile(fileContent);
```

**Sample response:**

```json
{
  "success": true,
  "data": {
    "link": "https://cdn.sakari.io/f/abc123",
    "expires": "2024-02-15T10:00:00Z"
  }
}
```

</div>
</details>