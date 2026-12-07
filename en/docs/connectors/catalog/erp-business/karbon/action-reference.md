---
connector: true
connector_name: "karbon"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Karbon connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with Karbon practice management resources including contacts, organizations, work items, timesheets, invoices, payments, files, and more. |

---

## Client

Provides access to the full Karbon practice management platform, covering contacts, organizations, work items, billing, files, and all related practice management resources through a single API key-authenticated client.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `authorization` | <code>string</code> | Required | The Application ID for your API application, supplied by secure message when your Application is first registered. Send it as `Bearer <application ID>` |
| `accessKey` | <code>string</code> | Required | The AccessKey for your API application, found in Settings > Connected Apps in Karbon |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the compression (`accept-encoding`) header |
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
import ballerinax/karbon;

karbon:ApiKeysConfig apiKeyConfig = {
    authorization: "Bearer <application_id>",
    accessKey: "<access_key>"
};
karbon:Client karbonClient = check new (apiKeyConfig);
```

### Operations

#### Contacts

<details>
<summary>Gets a list of Contacts</summary>

<div>

Retrieves a paginated list of all Contacts in the Karbon account, with optional filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Contacts |
| `orderby` | <code>"FullName"&#124;"FullName desc"&#124;"LastModifiedDateTime"&#124;"LastModifiedDateTime desc"</code> | No | Sort order for the returned Contacts |

**Returns:** `GetContacts|error`

**Sample code:**

```ballerina
karbon:GetContacts contacts = check karbonClient->listContacts(top = 10, orderby = "FullName");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Contacts",
  "@odata.count": 2,
  "value": [
    {
      "ContactKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
      "FullName": "Alice Johnson",
      "LastModifiedDateTime": "2024-06-15T10:00:00Z",
      "@odata.type": "#karbon.Contact"
    },
    {
      "ContactKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5",
      "FullName": "Bob Smith",
      "LastModifiedDateTime": "2024-06-14T09:30:00Z",
      "@odata.type": "#karbon.Contact"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new Contact</summary>

<div>

Creates a new Contact record in Karbon with the provided details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateContact</code> | Yes | Contact details to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ResponseCreateContact|error`

**Sample code:**

```ballerina
karbon:ResponseCreateContact newContact = check karbonClient->createContact({
    fullName: "Jane Doe",
    emailAddresses: [{address: "jane.doe@example.com", type: "Work"}]
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Contacts/$entity",
  "ContactKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
  "FullName": "Jane Doe",
  "LastModifiedDateTime": "2024-06-15T12:00:00Z",
  "@odata.type": "#karbon.Contact"
}
```

</div>
</details>

<details>
<summary>Gets a Contact using UserDefinedIdentifier</summary>

<div>

Retrieves a single Contact by the unique identifier you assigned when creating or updating the Contact. The lookup is not case sensitive.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userDefinedIdentifier` | <code>string</code> | Yes | A unique identifier that you created to identify this Contact. Not case sensitive |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"BusinessCards"&#124;"ServiceTypes"</code> | No | Also return the Business Cards or Service Types of the Contact |

**Returns:** `ResponseCreateContact|error`

**Sample code:**

```ballerina
karbon:ResponseCreateContact contact = check karbonClient->getContactByIdentifier("MY-CLIENT-001");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Contacts/$entity",
  "ContactKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
  "FullName": "Jane Doe",
  "UserDefinedIdentifier": "MY-CLIENT-001",
  "LastModifiedDateTime": "2024-06-15T12:00:00Z",
  "@odata.type": "#karbon.Contact"
}
```

</div>
</details>

<details>
<summary>Gets a Contact using Contactkey</summary>

<div>

Retrieves a single Contact by its Karbon-generated key, with an option to expand related Business Cards, Client Team, Client Access, or Service Types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactkey` | <code>string</code> | Yes | The Karbon-generated Contact key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"BusinessCards"&#124;"ClientTeam"&#124;"ClientAccess"&#124;"ServiceTypes"</code> | No | Also return one or more of: Business Cards, Client Team, Client Access, or Service Types |

**Returns:** `ResponseCreateContact|error`

**Sample code:**

```ballerina
karbon:ResponseCreateContact contact = check karbonClient->getContact("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Contacts/$entity",
  "ContactKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
  "FullName": "Jane Doe",
  "LastModifiedDateTime": "2024-06-15T12:00:00Z",
  "@odata.type": "#karbon.Contact"
}
```

</div>
</details>

<details>
<summary>Updates a Contact (Full)</summary>

<div>

Performs a full replacement update on a Contact. All fields in the payload replace the existing values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactkey` | <code>string</code> | Yes | The Karbon-generated Contact key |
| `payload` | <code>CreateContact</code> | Yes | Full Contact details to replace the existing record |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateContact("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6", {
    fullName: "Jane Doe",
    emailAddresses: [{address: "jane.new@example.com", type: "Work"}]
});
```

</div>
</details>

<details>
<summary>Updates a Contact (Partial)</summary>

<div>

Performs a partial update on a Contact, changing only the fields provided in the payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `contactkey` | <code>string</code> | Yes | The Karbon-generated Contact key |
| `payload` | <code>PartialContactUpdateRequest</code> | Yes | Fields to update on the Contact |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PartiallyUpdatedContact|error`

**Sample code:**

```ballerina
karbon:PartiallyUpdatedContact updated = check karbonClient->partiallyUpdateContact(
    "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
    {contactType: "Individual"}
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Contacts/$entity",
  "ContactKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
  "FullName": "Jane Doe",
  "ContactType": "Individual",
  "LastModifiedDateTime": "2024-06-15T13:00:00Z",
  "@odata.type": "#karbon.Contact"
}
```

</div>
</details>

#### Organizations

<details>
<summary>Gets a list of Organizations</summary>

<div>

Retrieves a paginated list of all Organizations in the Karbon account, with optional filtering and sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Organizations |
| `orderby` | <code>"FullName"&#124;"FullName desc"&#124;"LastModifiedDateTime"&#124;"LastModifiedDateTime desc"</code> | No | Sort order for the returned Organizations |

**Returns:** `GetOrganizations|error`

**Sample code:**

```ballerina
karbon:GetOrganizations orgs = check karbonClient->listOrganizations(top = 20);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Organizations",
  "@odata.count": 1,
  "value": [
    {
      "OrganizationKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
      "FullName": "Acme Corp",
      "LastModifiedDateTime": "2024-06-14T08:00:00Z",
      "@odata.type": "#karbon.Organization"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new Organization</summary>

<div>

Creates a new Organization record in Karbon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateOrganization</code> | Yes | Organization details to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CreateOrganizationResponse|error`

**Sample code:**

```ballerina
karbon:CreateOrganizationResponse org = check karbonClient->createOrganization({fullName: "Acme Corp"});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Organizations/$entity",
  "OrganizationKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "FullName": "Acme Corp",
  "LastModifiedDateTime": "2024-06-15T14:00:00Z"
}
```

</div>
</details>

<details>
<summary>Gets an Organization using UserDefinedIdentifier</summary>

<div>

Retrieves a single Organization by the unique identifier you assigned. The lookup is not case sensitive.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userDefinedIdentifier` | <code>string</code> | Yes | A unique identifier that you created to identify this Organization. Not case sensitive |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"BusinessCards"&#124;"ServiceTypes"</code> | No | Also return the Business Cards or Service Types of the Organization |

**Returns:** `WithBusinessCardsCreateOrganizationResponse|error`

**Sample code:**

```ballerina
karbon:WithBusinessCardsCreateOrganizationResponse org = check karbonClient->getOrganizationByIdentifier("ORG-ACME-001");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Organizations/$entity",
  "OrganizationKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "FullName": "Acme Corp",
  "UserDefinedIdentifier": "ORG-ACME-001",
  "LastModifiedDateTime": "2024-06-15T14:00:00Z"
}
```

</div>
</details>

<details>
<summary>Gets an Organization using Organizationkey</summary>

<div>

Retrieves a single Organization by its Karbon-generated key, with an option to expand Business Cards, Client Team, Contacts, and/or Service Types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationkey` | <code>string</code> | Yes | The Karbon-generated Organization key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string</code> | No | Comma-separated list of related resources to include: `BusinessCards`, `ClientTeam`, `Contacts`, `ServiceTypes` |

**Returns:** `OrganizationDetails|error`

**Sample code:**

```ballerina
karbon:OrganizationDetails org = check karbonClient->getOrganization("d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Organizations/$entity",
  "OrganizationKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "FullName": "Acme Corp",
  "ContactType": "Company",
  "LastModifiedDateTime": "2024-06-15T14:00:00Z",
  "@odata.type": "#karbon.Organization"
}
```

</div>
</details>

<details>
<summary>Updates an Organization (Full)</summary>

<div>

Performs a full replacement update on an Organization. All fields in the payload replace the existing values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationkey` | <code>string</code> | Yes | The Karbon-generated Organization key |
| `payload` | <code>UpdateOrganization</code> | Yes | Full Organization details to replace the existing record |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateOrganization("d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1", {fullName: "Acme Corporation"});
```

</div>
</details>

<details>
<summary>Updates an Organization (Partial)</summary>

<div>

Performs a partial update on an Organization, changing only the fields provided in the payload. Supply the `Prefer: return=representation` header to receive the updated record in the response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationkey` | <code>string</code> | Yes | The Karbon-generated Organization key |
| `payload` | <code>PartialOrganizationUpdateRequest</code> | Yes | Fields to update on the Organization |
| `headers` | <code>PartiallyUpdateOrganizationHeaders</code> | No | Optional `Prefer` header to return the updated record |

**Returns:** `PartiallyUpdatedOrganization|error`

**Sample code:**

```ballerina
karbon:PartiallyUpdatedOrganization updated = check karbonClient->partiallyUpdateOrganization(
    "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
    {contactType: "Company"}
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Organizations/$entity",
  "OrganizationKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "FullName": "Acme Corporation",
  "ContactType": "Company",
  "LastModifiedDateTime": "2024-06-15T15:00:00Z",
  "@odata.type": "#karbon.Organization"
}
```

</div>
</details>

#### Client Groups

<details>
<summary>Gets a list of Client Groups</summary>

<div>

Retrieves a paginated list of all Client Groups in the Karbon account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Client Groups |
| `orderby` | <code>string</code> | No | Sort order; defaults to `ClientGroupKey` |

**Returns:** `GetClientGroup|error`

**Sample code:**

```ballerina
karbon:GetClientGroup groups = check karbonClient->listClientGroups(top = 10);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#ClientGroups",
  "@odata.count": 1,
  "value": [
    {
      "ClientGroupKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
      "FullName": "Smith Family Trust",
      "LastModifiedDateTime": "2024-06-10T07:00:00Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new Client Group</summary>

<div>

Creates a new Client Group record in Karbon, including optional accounting details, business card, and client team information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateClientGroupRequest</code> | Yes | Client Group details to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClientGroupDetails|error`

**Sample code:**

```ballerina
karbon:ClientGroupDetails group = check karbonClient->createClientGroup({fullName: "Smith Family Trust"});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#ClientGroups/$entity",
  "ClientGroupKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
  "FullName": "Smith Family Trust",
  "LastModifiedDateTime": "2024-06-15T16:00:00Z"
}
```

</div>
</details>

<details>
<summary>Gets a Client Group using UserDefinedIdentifier</summary>

<div>

Retrieves a single Client Group by the unique identifier you assigned. The lookup is not case sensitive.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userDefinedIdentifier` | <code>string</code> | Yes | A unique identifier that you created to identify this Client Group. Not case sensitive |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"BusinessCard"</code> | No | Also return the Business Card of the Client Group |

**Returns:** `ClientGroupDetails|error`

**Sample code:**

```ballerina
karbon:ClientGroupDetails group = check karbonClient->getClientGroupByIdentifier("GRP-SMITH-001");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#ClientGroups/$entity",
  "ClientGroupKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
  "FullName": "Smith Family Trust",
  "UserDefinedIdentifier": "GRP-SMITH-001",
  "LastModifiedDateTime": "2024-06-10T07:00:00Z"
}
```

</div>
</details>

<details>
<summary>Gets a Client Group using ClientGroupkey</summary>

<div>

Retrieves a single Client Group by its Karbon-generated key, with an option to expand the Business Card and/or Client Team.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `clientGroupkey` | <code>string</code> | Yes | The Karbon-generated Client Group key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string</code> | No | Also return the Business Card and/or Client Team of the Client Group |

**Returns:** `ClientGroupDetails|error`

**Sample code:**

```ballerina
karbon:ClientGroupDetails group = check karbonClient->getClientGroup("e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#ClientGroups/$entity",
  "ClientGroupKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2",
  "FullName": "Smith Family Trust",
  "LastModifiedDateTime": "2024-06-10T07:00:00Z"
}
```

</div>
</details>

<details>
<summary>Updates a Client Group (Full)</summary>

<div>

Performs a full replacement update on a Client Group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `clientGroupkey` | <code>string</code> | Yes | The Karbon-generated Client Group key |
| `payload` | <code>UpdateClientGroupRequest</code> | Yes | Full Client Group details to replace the existing record |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateClientGroup("e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2", {fullName: "Smith Family Trust Updated"});
```

</div>
</details>

<details>
<summary>Updates a Client Group (Partial)</summary>

<div>

Performs a partial update on a Client Group, changing only the fields provided in the payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `clientGroupkey` | <code>string</code> | Yes | The Karbon-generated Client Group key |
| `payload` | <code>PartialClientGroupUpdateRequest</code> | Yes | Fields to update on the Client Group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->partiallyUpdateClientGroup("e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2", {fullName: "Smith & Jones Trust"});
```

</div>
</details>

#### Business Cards

<details>
<summary>Gets a single Business Card</summary>

<div>

Retrieves a single Business Card by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `businessCardKey` | <code>string</code> | Yes | The Karbon-generated Business Card key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BusinessCardResponse|error`

**Sample code:**

```ballerina
karbon:BusinessCardResponse card = check karbonClient->getBusinessCard("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#BusinessCards/$entity",
  "BusinessCardKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3",
  "PhoneNumbers": [
    {"Number": "+61299999999", "Type": "Work"}
  ],
  "WebSites": ["https://acmecorp.example.com"],
  "Addresses": [
    {"Street": "123 Main St", "City": "Sydney", "Country": "AU"}
  ]
}
```

</div>
</details>

<details>
<summary>Updates a single Business Card</summary>

<div>

Replaces the Business Card fields with the values provided in the payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `businessCardKey` | <code>string</code> | Yes | The Karbon-generated Business Card key |
| `payload` | <code>UpdateBusinessCardRequest</code> | Yes | Business Card fields to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateBusinessCard("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3", {
    webSites: ["https://acmecorp.example.com"]
});
```

</div>
</details>

#### Work Items

<details>
<summary>Gets a list of Work Items</summary>

<div>

Retrieves a paginated list of Work Items in the Karbon account, with optional filtering and sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Work Items |
| `orderby` | <code>"StartDate"&#124;"StartDate desc"&#124;"DeadlineDate"&#124;"DeadlineDate desc"</code> | No | Sort order for the returned Work Items |

**Returns:** `GetWorkItems|error`

**Sample code:**

```ballerina
karbon:GetWorkItems workItems = check karbonClient->listWorkItems(top = 50, orderby = "StartDate desc");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkItems",
  "@odata.count": 1,
  "value": [
    {
      "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
      "Title": "2024 Tax Return",
      "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
      "ClientType": "Organization",
      "WorkStatus": "InProgress",
      "PrimaryStatus": "InProgress",
      "StartDate": "2024-07-01",
      "DueDate": "2024-10-31"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new Work Item</summary>

<div>

Creates a new Work Item in Karbon with the provided details, including client assignment, dates, fee settings, and user role assignments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateWorkItemRequest</code> | Yes | Work Item details to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CreatedWorkItem|error`

**Sample code:**

```ballerina
karbon:CreatedWorkItem workItem = check karbonClient->createWorkItem({
    clientKey: "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
    clientType: "Organization",
    title: "2024 Tax Return",
    startDate: "2024-07-01",
    assigneeEmailAddress: "advisor@myfirm.com"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkItems/$entity",
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "Title": "2024 Tax Return",
  "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "ClientType": "Organization",
  "StartDate": "2024-07-01",
  "PrimaryStatus": "Planned"
}
```

</div>
</details>

<details>
<summary>Gets a Work Item using WorkItemKey</summary>

<div>

Retrieves the full details of a single Work Item by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WorkItemDetails|error`

**Sample code:**

```ballerina
karbon:WorkItemDetails detail = check karbonClient->getWorkItem("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5");
```

**Sample response:**

```json
{
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "Title": "2024 Tax Return",
  "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "ClientName": "Acme Corp",
  "ClientType": "Organization",
  "WorkStatus": "InProgress",
  "PrimaryStatus": "InProgress",
  "StartDate": "2024-07-01",
  "DueDate": "2024-10-31",
  "AssigneeName": "Alex Advisor",
  "AssigneeEmailAddress": "advisor@myfirm.com"
}
```

</div>
</details>

<details>
<summary>Updates a Work Item (Full)</summary>

<div>

Performs a full replacement update on a Work Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `payload` | <code>CreateWorkItemRequest</code> | Yes | Full Work Item details to replace the existing record |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateWorkItem("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5", {
    clientKey: "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
    clientType: "Organization",
    title: "2024 Tax Return — Updated",
    startDate: "2024-07-01"
});
```

</div>
</details>

<details>
<summary>Updates a Work Item (Partial)</summary>

<div>

Performs a partial update on a Work Item, changing only the fields provided in the payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `payload` | <code>UpdateWorkItem</code> | Yes | Fields to update on the Work Item |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->partiallyUpdateWorkItem("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5", {
    primaryStatus: "Completed"
});
```

</div>
</details>

#### Work Schedules

<details>
<summary>Creates a new Work Schedule</summary>

<div>

Creates a new Work Schedule that will automatically generate Work Items on a recurring basis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WorkScheduleRequest</code> | Yes | Work Schedule configuration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetWorkSchedule|error`

**Sample code:**

```ballerina
karbon:GetWorkSchedule schedule = check karbonClient->createWorkSchedule({
    clientKey: "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
    clientType: "Organization",
    workTemplateKey: "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkSchedules/$entity",
  "WorkScheduleKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6",
  "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "ClientType": "Organization",
  "WorkTemplateKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5",
  "IsActive": true
}
```

</div>
</details>

<details>
<summary>Gets a Work Schedule using WorkSchedulekey</summary>

<div>

Retrieves a single Work Schedule by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workSchedulekey` | <code>string</code> | Yes | The Karbon-generated Work Schedule key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetWorkSchedule|error`

**Sample code:**

```ballerina
karbon:GetWorkSchedule schedule = check karbonClient->getWorkSchedule("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkSchedules/$entity",
  "WorkScheduleKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6",
  "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1",
  "ClientType": "Organization",
  "IsActive": true,
  "ScheduleEndDate": null
}
```

</div>
</details>

<details>
<summary>Updates a Work Schedule (Full)</summary>

<div>

Performs a full replacement update on a Work Schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workSchedulekey` | <code>string</code> | Yes | The Karbon-generated Work Schedule key |
| `payload` | <code>UpdateWorkScheduleRequest</code> | Yes | Full Work Schedule details to replace the existing record |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateWorkSchedule("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6", {
    workScheduleKey: "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6",
    scheduleEndDate: "2025-12-31"
});
```

</div>
</details>

<details>
<summary>Updates a Work Schedule (Partial)</summary>

<div>

Performs a partial update on a Work Schedule, changing only the fields provided in the payload. Accepts `AssigneeUserKey` and/or `ScheduleEndDate`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workSchedulekey` | <code>string</code> | Yes | The Karbon-generated Work Schedule key |
| `payload` | <code>UpdateWorkSchedule</code> | Yes | Fields to update on the Work Schedule |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->partiallyUpdateWorkSchedule("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e6", {
    scheduleEndDate: "2025-06-30"
});
```

</div>
</details>

#### Work Templates

<details>
<summary>Gets a list of Work Templates</summary>

<div>

Retrieves a paginated list of Work Templates in the Karbon account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Work Templates |
| `orderby` | <code>"WorkTypeKey"&#124;"WorkTypeKey desc"&#124;"PublishedDate"&#124;"PublishedDate desc"&#124;"NumberOfWorkItemsCreated"&#124;"NumberOfWorkItemsCreated desc"&#124;"DateLastWorkItemCreated"&#124;"DateLastWorkItemCreateddesc"&#124;"DateModified"&#124;"DateModified desc"</code> | No | Sort order; defaults to `WorkTypeKey` |

**Returns:** `GetWorkTemplates|error`

**Sample code:**

```ballerina
karbon:GetWorkTemplates templates = check karbonClient->listWorkTemplates(top = 20);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkTemplates",
  "@odata.count": 1,
  "value": [
    {
      "WorkTemplateKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5",
      "Title": "Annual Tax Return",
      "WorkType": "Tax",
      "HasScheduledClientTaskGroups": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a Work Template using WorkTemplatekey</summary>

<div>

Retrieves the full details of a single Work Template by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workTemplatekey` | <code>string</code> | Yes | The Karbon-generated Work Template key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WorkTemplateResponse|error`

**Sample code:**

```ballerina
karbon:WorkTemplateResponse template = check karbonClient->getWorkTemplate("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WorkTemplates/$entity",
  "WorkTemplateKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5",
  "Title": "Annual Tax Return",
  "WorkType": "Tax",
  "Description": "Standard annual tax return template",
  "HasScheduledClientTaskGroups": false
}
```

</div>
</details>

#### Teams

<details>
<summary>Gets a list of Teams</summary>

<div>

Retrieves a paginated list of Teams in the Karbon account, with optional filtering.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression; only `Name` with the `eq` operator is supported |

**Returns:** `GetTeams|error`

**Sample code:**

```ballerina
karbon:GetTeams teams = check karbonClient->listTeams();
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Teams",
  "@odata.count": 2,
  "value": [
    {
      "TeamKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f7",
      "Name": "Tax Team"
    },
    {
      "TeamKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a2",
      "Name": "Advisory Team"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a single Team, including its members</summary>

<div>

Retrieves the profile and member list of a single Team by its key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamKey` | <code>string</code> | Yes | The key of the Team to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TeamProfile|error`

**Sample code:**

```ballerina
karbon:TeamProfile team = check karbonClient->getTeam("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f7");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Teams/$entity",
  "TeamKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f7",
  "Name": "Tax Team",
  "Members": [
    {
      "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
      "FullName": "Alex Advisor",
      "EmailAddress": "alex@myfirm.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Adds one or more members to a Team</summary>

<div>

Adds one or more users to an existing Team by their user profile keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamKey` | <code>string</code> | Yes | The key of the Team to add members to |
| `payload` | <code>AddTeamMembers</code> | Yes | The user profile keys to add as members |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->addTeamMembers("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f7", {
    userProfileKeys: ["e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3"]
});
```

</div>
</details>

<details>
<summary>Removes a member from a Team</summary>

<div>

Removes a single user from a Team by their user profile key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `teamKey` | <code>string</code> | Yes | The key of the Team to remove a member from |
| `payload` | <code>RemoveTeamMember</code> | Yes | The user profile key to remove from the Team |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->removeTeamMember("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f7", {
    userProfileKey: "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3"
});
```

</div>
</details>

#### Roles

<details>
<summary>Gets a list of Roles</summary>

<div>

Retrieves a paginated list of Roles defined in the Karbon account, with optional filtering.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression; only `Name` with the `eq` operator is supported |

**Returns:** `GetRoles|error`

**Sample code:**

```ballerina
karbon:GetRoles roles = check karbonClient->listRoles();
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Roles",
  "@odata.count": 2,
  "value": [
    {
      "RoleKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c4",
      "Name": "Partner"
    },
    {
      "RoleKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d6",
      "Name": "Manager"
    }
  ]
}
```

</div>
</details>

#### Users

<details>
<summary>Gets a list of Users</summary>

<div>

Retrieves a paginated list of Users in the Karbon account, with optional filtering.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Users |

**Returns:** `GetUsers|error`

**Sample code:**

```ballerina
karbon:GetUsers users = check karbonClient->listUsers(top = 10);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Users",
  "@odata.count": 1,
  "value": [
    {
      "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
      "FullName": "Alex Advisor",
      "EmailAddress": "alex@myfirm.com",
      "IsActive": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new User</summary>

<div>

Creates a new User in the Karbon account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateUserRequest</code> | Yes | User details to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserResponse|error`

**Sample code:**

```ballerina
karbon:UserResponse newUser = check karbonClient->createUser({
    emailAddress: "newuser@myfirm.com",
    fullName: "New User"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Users/$entity",
  "UserProfileKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c5",
  "FullName": "New User",
  "EmailAddress": "newuser@myfirm.com",
  "IsActive": true
}
```

</div>
</details>

<details>
<summary>Gets the details of a single User</summary>

<div>

Retrieves the details of a single User by their unique user ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique ID of the User to get |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetUserById|error`

**Sample code:**

```ballerina
karbon:GetUserById user = check karbonClient->getUser("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c5");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Users/$entity",
  "UserProfileKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c5",
  "FullName": "New User",
  "EmailAddress": "newuser@myfirm.com",
  "IsActive": true,
  "RoleKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d6"
}
```

</div>
</details>

#### Timesheets (Deprecated)

> **Deprecated:** These operations are deprecated. Use [Individual Time Entries](#individual-time-entries) instead.

<details>
<summary>Gets a list of Timesheets</summary>

<div>

> **Deprecated**

Retrieves a paginated list of Timesheets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression to return a subset of Timesheets |
| `orderby` | <code>"StartDate"&#124;"StartDate desc"&#124;"EndDate"&#124;"EndDate desc"</code> | No | Sort order |
| `expand` | <code>"TimeEntries"</code> | No | Also return the Time Entries associated with the Timesheets |

**Returns:** `GetTimeSheets|error`

**Sample code:**

```ballerina
karbon:GetTimeSheets timesheets = check karbonClient->listTimesheets(top = 10);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Timesheets",
  "@odata.count": 1,
  "value": [
    {
      "TimesheetKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d7",
      "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
      "StartDate": "2024-06-10",
      "EndDate": "2024-06-16"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a Timesheets using Timesheetkey</summary>

<div>

> **Deprecated**

Retrieves a single Timesheet by its Karbon-generated key, with an option to expand associated Time Entries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timesheetkey` | <code>string</code> | Yes | The Karbon-generated Timesheet key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"TimeEntries"</code> | No | Also return the Time Entries associated with the Timesheet |

**Returns:** `TimesheetResponse|error`

**Sample code:**

```ballerina
karbon:TimesheetResponse timesheet = check karbonClient->getTimesheet("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d7");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Timesheets/$entity",
  "TimesheetKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d7",
  "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
  "StartDate": "2024-06-10",
  "EndDate": "2024-06-16",
  "TotalMinutes": 480
}
```

</div>
</details>

#### Individual Time Entries

<details>
<summary>Gets a list of individual time entries</summary>

<div>

Retrieves a paginated list of individual time entries, with filtering, sorting, and pagination support.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items. No upper limit |
| `top` | <code>int</code> | No | Limit the number of items returned. Maximum value is 1000 |
| `filter` | <code>string</code> | No | Filter expression to return a subset of individual time entries |
| `orderby` | <code>"Date"&#124;"Date desc"</code> | No | Sort results by date; defaults to `Date` |
| `count` | <code>boolean</code> | No | When `true`, includes the total count of matching entries in `@odata.count` |

**Returns:** `GetIndividualTimeEntries|error`

**Sample code:**

```ballerina
karbon:GetIndividualTimeEntries entries = check karbonClient->listIndividualTimeEntries(
    top = 100,
    filter = "WorkItemKey eq 'a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5'"
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#IndividualTimeEntries",
  "@odata.count": 1,
  "value": [
    {
      "IndividualTimeEntryKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e7",
      "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
      "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
      "Date": "2024-06-15",
      "DurationMinutes": 60,
      "Description": "Tax planning review"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets an individual time entry by key</summary>

<div>

Retrieves a single individual time entry by its Karbon-generated GUID key (32-character hex string, no hyphens).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `individualTimeEntryKey` | <code>string</code> | Yes | The Karbon-generated GUID key for the individual time entry (32-character hex string, no hyphens) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IndividualTimeEntryResponse|error`

**Sample code:**

```ballerina
karbon:IndividualTimeEntryResponse entry = check karbonClient->getIndividualTimeEntry("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e7");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#IndividualTimeEntries/$entity",
  "IndividualTimeEntryKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e7",
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "UserProfileKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b3",
  "Date": "2024-06-15",
  "DurationMinutes": 60,
  "Description": "Tax planning review",
  "IsBillable": true
}
```

</div>
</details>

#### Invoices

<details>
<summary>Gets a list of Invoices</summary>

<div>

Retrieves a paginated list of Invoices in the Karbon account, with optional filtering and sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |
| `filter` | <code>string</code> | No | Filter expression; `InvoiceStatus` supports the `eq` operator |
| `orderby` | <code>string</code> | No | Sort order for the returned Invoices |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
karbon:InvoiceList invoices = check karbonClient->listInvoices(
    filter = "InvoiceStatus eq 'Sent'"
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Invoices",
  "@odata.count": 1,
  "value": [
    {
      "InvoiceKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
      "InvoiceNumber": "INV-2024-001",
      "InvoiceStatus": "Sent",
      "Total": 1500.00,
      "CurrencyCode": "AUD",
      "InvoiceDate": "2024-06-01"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a single Invoice</summary>

<div>

Retrieves a single Invoice by its Karbon-generated key, with an option to expand Line Items, Payments, and/or invoice Data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoiceKey` | <code>string</code> | Yes | The Karbon-generated Invoice key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>"LineItems"&#124;"Payments"&#124;"Data"&#124;"LineItems,Data"&#124;"LineItems,Payments"&#124;"LineItems,Payments,Data"&#124;"Payments,Data"</code> | No | Additional invoice properties to include |

**Returns:** `InvoiceResponse|error`

**Sample code:**

```ballerina
karbon:InvoiceResponse invoice = check karbonClient->getInvoice(
    "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
    expand = "LineItems,Payments"
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Invoices/$entity",
  "InvoiceKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
  "InvoiceNumber": "INV-2024-001",
  "InvoiceStatus": "Sent",
  "Total": 1500.00,
  "CurrencyCode": "AUD",
  "InvoiceDate": "2024-06-01",
  "ClientKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1"
}
```

</div>
</details>

#### Payments and Manual Payments

<details>
<summary>Gets a list of Payments</summary>

<div>

Retrieves a paginated list of Payments in the Karbon account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Limit the number of items returned |

**Returns:** `PaymentList|error`

**Sample code:**

```ballerina
karbon:PaymentList payments = check karbonClient->listPayments(top = 20);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Payments",
  "@odata.count": 1,
  "value": [
    {
      "PaymentKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a3",
      "InvoiceKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
      "Amount": 1500.00,
      "PaymentDate": "2024-06-20",
      "CurrencyCode": "AUD"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a single Payment</summary>

<div>

Retrieves a single Payment by its unique key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `paymentKey` | <code>string</code> | Yes | The unique key of the payment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PaymentResponse|error`

**Sample code:**

```ballerina
karbon:PaymentResponse payment = check karbonClient->getPayment("d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a3");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Payments/$entity",
  "PaymentKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a3",
  "InvoiceKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
  "Amount": 1500.00,
  "PaymentDate": "2024-06-20",
  "CurrencyCode": "AUD"
}
```

</div>
</details>

<details>
<summary>Create a manual payment against an Invoice</summary>

<div>

Records a manual payment against an Invoice in Karbon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateManualPaymentRequest</code> | Yes | Manual payment details including invoice key and amount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ManualPaymentResponse|error`

**Sample code:**

```ballerina
karbon:ManualPaymentResponse manualPayment = check karbonClient->createManualPayment({
    invoiceKey: "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
    amount: 500.00,
    paymentDate: "2024-06-25"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#ManualPayments/$entity",
  "ManualPaymentKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b4",
  "InvoiceKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f8",
  "Amount": 500.00,
  "PaymentDate": "2024-06-25"
}
```

</div>
</details>

<details>
<summary>Delete a manual payment</summary>

<div>

Deletes a manual payment record by its key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `manualPaymentKey` | <code>string</code> | Yes | The Manual Payment key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->deleteManualPayment("e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b4");
```

</div>
</details>

<details>
<summary>Reverse a manual payment</summary>

<div>

Creates a reversal entry for a previously recorded manual payment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReverseManualPaymentRequest</code> | Yes | The reverse manual payment details |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->reverseManualPayment({
    manualPaymentKey: "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b4"
});
```

</div>
</details>

#### Notes

<details>
<summary>Gets a Note using NoteID</summary>

<div>

Retrieves a single Note by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `noteID` | <code>string</code> | Yes | The Karbon-generated Note key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `NoteResponse|error`

**Sample code:**

```ballerina
karbon:NoteResponse note = check karbonClient->getNote("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c6");
```

**Sample response:**

```json
{
  "Id": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c6",
  "Subject": "Onboarding started for Acme Corp",
  "Body": "Work item has been created. Please collect the engagement documents.",
  "AuthorEmailAddress": "advisor@myfirm.com",
  "AssigneeEmailAddress": "advisor@myfirm.com",
  "CreatedDateTime": "2024-06-15T14:00:00Z"
}
```

</div>
</details>

<details>
<summary>Creates a new Note</summary>

<div>

Creates a new Note in Karbon and attaches it to one or more timeline entities such as Work Items, Contacts, or Organizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NoteRequest</code> | Yes | Note details including subject, body, author, and timeline attachments |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `NoteResponse|error`

**Sample code:**

```ballerina
karbon:NoteResponse note = check karbonClient->createNote({
    subject: "Onboarding started for Acme Corp",
    body: "Work item has been created. Please collect the engagement documents.",
    authorEmailAddress: "advisor@myfirm.com",
    assigneeEmailAddress: "advisor@myfirm.com",
    timelines: [{entityType: "WorkItem", entityKey: "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5"}]
});
```

**Sample response:**

```json
{
  "Id": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c6",
  "Subject": "Onboarding started for Acme Corp",
  "Body": "Work item has been created. Please collect the engagement documents.",
  "AuthorEmailAddress": "advisor@myfirm.com",
  "AssigneeEmailAddress": "advisor@myfirm.com",
  "CreatedDateTime": "2024-06-15T14:00:00Z"
}
```

</div>
</details>

#### Files

<details>
<summary>Get a File using its token</summary>

<div>

Downloads the raw bytes of a file using a Karbon-generated JWT download token.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `token` | <code>string</code> | Yes | A Karbon-generated JWT token that is used to identify the File |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] fileBytes = check karbonClient->downloadFile(token = "eyJhbGc...");
```

**Sample response:**

```json
<binary file content>
```

</div>
</details>

<details>
<summary>Uploads and links a file</summary>

<div>

Uploads a file and links it to one or more Karbon entities (contacts, organizations, client groups, or work items). Files are submitted as multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UploadFileRequest</code> | Yes | File content and entity linkage details |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UploadedFile|error`

**Sample code:**

```ballerina
karbon:UploadedFile uploaded = check karbonClient->uploadFile({
    file: fileBytes,
    fileName: "engagement-letter.pdf",
    workitemKeys: ["a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5"]
});
```

**Sample response:**

```json
{
  "FileContextKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d8",
  "FileName": "engagement-letter.pdf",
  "MimeType": "application/pdf",
  "FileSize": 102400,
  "DateCreated": "2024-06-15T15:00:00Z"
}
```

</div>
</details>

<details>
<summary>Get the details of a single File</summary>

<div>

Retrieves metadata for a single file by its FileContextKey, without downloading the file content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `key` | <code>string</code> | Yes | The FileContextKey of the file to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FileListItem|error`

**Sample code:**

```ballerina
karbon:FileListItem fileDetails = check karbonClient->getFileDetails("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d8");
```

**Sample response:**

```json
{
  "FileContextKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d8",
  "FileName": "engagement-letter.pdf",
  "MimeType": "application/pdf",
  "FileSize": 102400,
  "DateCreated": "2024-06-15T15:00:00Z",
  "IsArchived": false,
  "IsShared": false
}
```

</div>
</details>

<details>
<summary>Redirect to download a single File</summary>

<div>

Initiates a redirect to a freshly-signed, time-limited download URL for the specified file. The HTTP client follows the redirect and returns the file content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `key` | <code>string</code> | Yes | The FileContextKey of the file to download |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->downloadFileByKey("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d8");
```

</div>
</details>

<details>
<summary>Get a list of Files for a given entity</summary>

<div>

Retrieves a list of files attached to a specific entity (Work Item, Contact, or Organization), identified by entity type and key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityType` | <code>"WorkItem"&#124;"Contact"&#124;"Organization"</code> | Yes | The entity type related to the entity key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `entityKey` | <code>string</code> | Yes | The unique key to list files for |
| `skip` | <code>int</code> | No | Skip the first n files after filtering and sorting |
| `top` | <code>int</code> | No | Limit the number of files returned, up to 100 |
| `filter` | <code>string</code> | No | Filter expression; supports `IsArchived`, `IsShared`, `Source`, and `MimeType` with `eq`, combined with `and` |
| `orderby` | <code>"DateCreated"&#124;"DateCreated desc"</code> | No | Sort order; defaults to `DateCreated desc` |

**Returns:** `FileList|error`

**Sample code:**

```ballerina
karbon:FileList files = check karbonClient->listFiles(
    "WorkItem",
    entityKey = "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
    top = 20
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Files",
  "@odata.count": 1,
  "value": [
    {
      "FileContextKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d8",
      "FileName": "engagement-letter.pdf",
      "MimeType": "application/pdf",
      "FileSize": 102400,
      "DateCreated": "2024-06-15T15:00:00Z",
      "IsArchived": false,
      "IsShared": false
    }
  ]
}
```

</div>
</details>

#### Custom Fields

<details>
<summary>Gets all custom field definitions for the current tenant</summary>

<div>

Retrieves all custom field definitions configured for the Karbon tenant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CustomFieldDefinitions|error`

**Sample code:**

```ballerina
karbon:CustomFieldDefinitions definitions = check karbonClient->listCustomFieldDefinitions();
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#CustomFields",
  "value": [
    {
      "CustomFieldDefinitionKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f1",
      "Name": "Industry",
      "FieldType": "Text",
      "EntityType": "Contact",
      "IsRequired": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>Creates a new custom field definition</summary>

<div>

Creates a new custom field definition for the Karbon tenant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomFieldDefinition</code> | Yes | Custom field definition details |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CustomFieldDefinition|error`

**Sample code:**

```ballerina
karbon:CustomFieldDefinition definition = check karbonClient->createCustomFieldDefinition({
    name: "Industry",
    fieldType: "Text",
    entityType: "Contact"
});
```

**Sample response:**

```json
{
  "CustomFieldDefinitionKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f1",
  "Name": "Industry",
  "FieldType": "Text",
  "EntityType": "Contact",
  "IsRequired": false
}
```

</div>
</details>

<details>
<summary>Deletes a custom field definition by key</summary>

<div>

Deletes a custom field definition and all associated values from the Karbon tenant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldDefinitionKey` | <code>string</code> | Yes | The key of the custom field definition to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->deleteCustomFieldDefinition("b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f1");
```

</div>
</details>

<details>
<summary>Gets custom field values for a specific entity</summary>

<div>

Retrieves all custom field values set on a Contact or Organization entity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityKey` | <code>string</code> | Yes | The key to get custom field values for a Contact or Organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CustomFieldValues|error`

**Sample code:**

```ballerina
karbon:CustomFieldValues values = check karbonClient->getCustomFieldValues("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#CustomFieldValues",
  "EntityKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
  "Values": [
    {
      "CustomFieldDefinitionKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f1",
      "Name": "Industry",
      "Value": "Accounting"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Updates custom field values for a specific entity</summary>

<div>

Replaces all custom field values on a Contact or Organization entity with the values provided in the payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityKey` | <code>string</code> | Yes | The key to update custom field values for a Contact or Organization |
| `payload` | <code>CustomFieldValues</code> | Yes | The updated custom field values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateCustomFieldValues("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6", {
    entityKey: "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6",
    values: [{customFieldDefinitionKey: "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f1", value: "Accounting"}]
});
```

</div>
</details>

#### Webhook Subscriptions

<details>
<summary>Creates a new Webhook Subscription</summary>

<div>

Creates a new Webhook Subscription for one or more Karbon entity types. Provide either `WebhookType` for a single-type subscription or `WebhookTypes` for a multi-type subscription — not both.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateWebhookSubscriptionRequest</code> | Yes | Webhook subscription details including callback URL and entity type(s) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetWebhookSubscriptions|error`

**Sample code:**

```ballerina
karbon:GetWebhookSubscriptions sub = check karbonClient->createWebhookSubscription({
    webhookType: "Contact",
    callbackUrl: "https://myapp.example.com/webhooks/karbon"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WebhookSubscriptions/$entity",
  "WebhookSubscriptionKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a4",
  "WebhookType": "Contact",
  "CallbackUrl": "https://myapp.example.com/webhooks/karbon",
  "IsActive": true
}
```

</div>
</details>

<details>
<summary>Gets a Webhook Subscription</summary>

<div>

Retrieves the Webhook Subscription for a specific entity type. Use `Multi` to retrieve the multi-type subscription created via `WebhookTypes`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookType` | <code>"Contact"&#124;"CustomField"&#124;"Work"&#124;"Note"&#124;"User"&#124;"IntegrationTask"&#124;"Invoice"&#124;"EstimateSummary"&#124;"Multi"</code> | Yes | The entity type the subscription is associated with |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetWebhookSubscriptions|error`

**Sample code:**

```ballerina
karbon:GetWebhookSubscriptions sub = check karbonClient->getWebhookSubscription("Contact");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#WebhookSubscriptions/$entity",
  "WebhookSubscriptionKey": "d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a4",
  "WebhookType": "Contact",
  "CallbackUrl": "https://myapp.example.com/webhooks/karbon",
  "IsActive": true
}
```

</div>
</details>

<details>
<summary>Updates the multi-type Webhook Subscription's subscribed types</summary>

<div>

Replaces the full set of subscribed resource types on the multi-type Webhook Subscription. The `webhookType` parameter must be `"Multi"`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookType` | <code>"Multi"</code> | Yes | Must be `Multi` — this action only applies to the multi-type Webhook Subscription |
| `payload` | <code>UpdateWebhookSubscriptionRequest</code> | Yes | The full replacement set of subscribed resource types |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateWebhookSubscription("Multi", {
    webhookTypes: ["Contact", "Work", "Invoice"]
});
```

</div>
</details>

<details>
<summary>Deletes a Webhook Subscription</summary>

<div>

Deletes the Webhook Subscription for a specific entity type. Use `Multi` to delete the multi-type subscription created via `WebhookTypes`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookType` | <code>"Contact"&#124;"CustomField"&#124;"Work"&#124;"Note"&#124;"User"&#124;"IntegrationTask"&#124;"Invoice"&#124;"EstimateSummary"&#124;"Multi"</code> | Yes | The entity type the subscription is associated with |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->deleteWebhookSubscription("Contact");
```

</div>
</details>

<details>
<summary>Deletes all Webhook Subscriptions</summary>

<div>

Deletes all Webhook Subscriptions for the current tenant in a single operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->deleteAllWebhookSubscriptions();
```

</div>
</details>

#### Integration Tasks

<details>
<summary>Get a list of integration task definitions</summary>

<div>

Retrieves all integration task definitions available for the current tenant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IntegrationTaskDefinitions|error`

**Sample code:**

```ballerina
karbon:IntegrationTaskDefinitions definitions = check karbonClient->listIntegrationTaskDefinitions();
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#IntegrationTaskDefinitions",
  "value": [
    {
      "IntegrationTaskDefinitionKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b5",
      "Name": "Sync Tax Data",
      "Description": "Synchronises tax data from the accounting system"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a list of integration tasks</summary>

<div>

Retrieves a list of integration tasks, with optional filtering and sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `filter` | <code>string</code> | No | A filter applied to the list of integration tasks before they are returned |
| `orderby` | <code>string</code> | No | Order responses by a field such as invoice date |

**Returns:** `IntegrationTasks|error`

**Sample code:**

```ballerina
karbon:IntegrationTasks tasks = check karbonClient->listIntegrationTasks(
    filter = "Status eq 'Pending'"
);
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#IntegrationTasks",
  "value": [
    {
      "IntegrationTaskKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c7",
      "IntegrationTaskDefinitionKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b5",
      "Status": "Pending",
      "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get an integration task details</summary>

<div>

Retrieves the full details of a single integration task by its key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `integrationTaskKey` | <code>string</code> | Yes | The unique key for a specific integration task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IntegrationTask|error`

**Sample code:**

```ballerina
karbon:IntegrationTask task = check karbonClient->getIntegrationTask("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c7");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#IntegrationTasks/$entity",
  "IntegrationTaskKey": "f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c7",
  "IntegrationTaskDefinitionKey": "e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b5",
  "Status": "Pending",
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "Locale": "en-AU"
}
```

</div>
</details>

<details>
<summary>Update an integration task</summary>

<div>

Performs a full replacement update on an integration task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `integrationTaskKey` | <code>string</code> | Yes | The unique key for a specific integration task |
| `payload` | <code>IntegrationTaskWriteable</code> | Yes | An integration task request body |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateIntegrationTask("f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c7", {
    status: "Completed"
});
```

</div>
</details>

#### Estimate Summaries

<details>
<summary>Gets estimate summaries using WorkItemKey</summary>

<div>

Retrieves a list of all estimate summaries for a given Work Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EstimateSummaryList|error`

**Sample code:**

```ballerina
karbon:EstimateSummaryList estimates = check karbonClient->listEstimateSummaries("a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#EstimateSummaries",
  "value": [
    {
      "EstimateSummaryKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d9",
      "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
      "EstimateMinutes": 240,
      "HourlyRate": 250.00
    }
  ]
}
```

</div>
</details>

<details>
<summary>Gets a single Estimate Summary using WorkItemKey and EstimateSummaryKey</summary>

<div>

Retrieves a single estimate summary identified by both its Work Item key and Estimate Summary key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `estimateSummaryKey` | <code>string</code> | Yes | The Karbon-generated Estimate Summary key, as returned by GET /v3/EstimateSummaries/&#123;WorkItemKey&#125; |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EstimateSummary|error`

**Sample code:**

```ballerina
karbon:EstimateSummary estimate = check karbonClient->getEstimateSummary(
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d9"
);
```

**Sample response:**

```json
{
  "EstimateSummaryKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d9",
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "EstimateMinutes": 240,
  "HourlyRate": 250.00,
  "EstimateAmount": null
}
```

</div>
</details>

<details>
<summary>Updates a single Estimate Summary</summary>

<div>

Updates the estimate fields of a single Estimate Summary. Only `EstimateMinutes`, `EstimateAmount`, and `HourlyRate` are accepted; `EstimateMinutes` and `EstimateAmount` cannot be supplied together.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workItemKey` | <code>string</code> | Yes | The Karbon-generated Work Item key |
| `estimateSummaryKey` | <code>string</code> | Yes | The Karbon-generated Estimate Summary key, as returned by GET /v3/EstimateSummaries/&#123;WorkItemKey&#125; |
| `payload` | <code>UpdateEstimateSummaryRequest</code> | Yes | Fields to update: `EstimateMinutes`, `EstimateAmount`, and/or `HourlyRate` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check karbonClient->updateEstimateSummary(
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d9",
    {estimateMinutes: 300, hourlyRate: 275.00}
);
```

</div>
</details>

#### Expenses

<details>
<summary>Creates a new Expense</summary>

<div>

Creates a new Expense record in Karbon and associates it with a Work Item or other entity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExpenseRequest</code> | Yes | Expense details including amount, description, and entity association |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseResponse|error`

**Sample code:**

```ballerina
karbon:ExpenseResponse expense = check karbonClient->createExpense({
    workItemKey: "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
    amount: 85.00,
    description: "Client filing fee"
});
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Expenses/$entity",
  "ExpenseKey": "b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4f2",
  "WorkItemKey": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d5",
  "Amount": 85.00,
  "Description": "Client filing fee",
  "CurrencyCode": "AUD",
  "DateCreated": "2024-06-15T16:00:00Z"
}
```

</div>
</details>

#### Comments

<details>
<summary>Gets a Comment using CommentKey</summary>

<div>

Retrieves a single Comment by its Karbon-generated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentkey` | <code>string</code> | Yes | A Karbon-generated unique value that is used to identify the comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetComment|error`

**Sample code:**

```ballerina
karbon:GetComment comment = check karbonClient->getComment("c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f9");
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#Comments/$entity",
  "CommentKey": "c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f9",
  "AuthorEmailAddress": "advisor@myfirm.com",
  "Body": "Please review the attached documents before the client meeting.",
  "CreatedDateTime": "2024-06-15T10:30:00Z"
}
```

</div>
</details>

#### Tenant Settings

<details>
<summary>Gets lists of customer specific Contact and Work settings</summary>

<div>

Retrieves the tenant-specific configuration for Contacts and Work Items, such as available Contact Types, Work Types, and Service Types configured for the Karbon account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GetTenantSettings|error`

**Sample code:**

```ballerina
karbon:GetTenantSettings settings = check karbonClient->getTenantSettings();
```

**Sample response:**

```json
{
  "@odata.context": "https://api.karbonhq.com/v3/$metadata#TenantSettings",
  "ContactTypes": ["Individual", "Company", "Trust", "Partnership"],
  "WorkTypes": ["Tax", "Advisory", "Bookkeeping", "Payroll"],
  "ServiceTypes": ["Tax Compliance", "Business Advisory", "SMSF"]
}
```

</div>
</details>