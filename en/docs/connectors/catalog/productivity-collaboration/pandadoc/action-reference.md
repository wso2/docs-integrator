---
connector: true
connector_name: "pandadoc"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The PandaDoc connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Create, send, and track documents, templates, forms, and e-signatures via the PandaDoc Public API. |

---

## Client

The `pandadoc:Client` provides a single entry point to all PandaDoc Public API resources, covering the full document lifecycle from creation and sending through signature collection, plus templates, webhooks, contacts, workspaces, and administration.

### Configuration

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Authentication configuration: Bearer token, OAuth2 refresh token grant, or API key |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time (in seconds) to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | None | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | None | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | None | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | None | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | None | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | None | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | None | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as nilable types |

### Initializing the client

```ballerina
import ballerinax/pandadoc;

pandadoc:ConnectionConfig config = {
    auth: {
        authorization: "API-Key <YOUR_API_KEY>"
    }
};
pandadoc:Client pandadocClient = check new (config);
```

### Operations

#### Authentication

<details>
<summary>createAccessToken</summary>

<div>

Create or refresh a PandaDoc OAuth 2.0 access token using grant type credentials submitted as a URL-encoded form body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccessTokenRequest</code> | Yes | Grant type and credentials used to create or refresh an access token |

**Returns:** `OAuth2AccessTokenResponse|error`

**Sample code:**

```ballerina
OAuth2AccessTokenResponse response = check pandadocClient->createAccessToken({
    grantType: "refresh_token",
    clientId: "CLIENT_ID",
    clientSecret: "CLIENT_SECRET",
    refreshToken: "REFRESH_TOKEN"
});
```

**Sample response:**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4...",
  "scope": "read write",
  "token_type": "Bearer"
}
```

</div>
</details>

#### Documents

<details>
<summary>listDocuments</summary>

<div>

Retrieve a paginated list of documents in the workspace with optional filters for status, date range, search terms, and metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListDocumentsQueries</code> | No | Optional query filters such as status, date range, search term, metadata, page, and count |

**Returns:** `DocumentListResponse|error`

**Sample code:**

```ballerina
DocumentListResponse response = check pandadocClient->listDocuments();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "msFYActMfJHqNTKH8YSe6F",
      "name": "Service Agreement",
      "status": "document.sent",
      "date_created": "2024-01-15T10:30:00.000000Z",
      "date_modified": "2024-01-15T11:00:00.000000Z",
      "expiration_date": null,
      "version": 1,
      "uuid": "msFYActMfJHqNTKH8YSe6F",
      "created_by": {
        "id": "usr_12345",
        "email": "sender@example.com",
        "first_name": "Jane",
        "last_name": "Doe"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocument</summary>

<div>

Create a new document from a template, a URL source, or content library items, with optional recipients and tokens.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentCreateRequest</code> | Yes | Document details, recipients, and content used to create a document |
| `queries` | <code>CreateDocumentQueries</code> | No | Optional query parameters (e.g., `editorVer`) |

**Returns:** `DocumentCreateResponse|error`

**Sample code:**

```ballerina
DocumentCreateResponse response = check pandadocClient->createDocument({
    name: "Service Agreement",
    templateUuid: "9zmMH3iEdHDfRMz9tdL7MN",
    recipients: [{
        email: "client@example.com",
        firstName: "John",
        lastName: "Smith",
        role: "Client"
    }]
});
```

**Sample response:**

```json
{
  "id": "msFYActMfJHqNTKH8YSe6F",
  "name": "Service Agreement",
  "status": "document.uploaded",
  "date_created": "2024-01-15T10:30:00.000000Z",
  "date_modified": "2024-01-15T10:30:00.000000Z",
  "uuid": "msFYActMfJHqNTKH8YSe6F"
}
```

</div>
</details>

<details>
<summary>bulkDeleteDocuments</summary>

<div>

Delete multiple documents in a single request by providing a list of document IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteDocumentsRequest</code> | Yes | List of document IDs to delete in bulk |

**Returns:** `BulkDeleteDocumentsResponse|error`

**Sample code:**

```ballerina
BulkDeleteDocumentsResponse response = check pandadocClient->bulkDeleteDocuments({
    documentIds: ["msFYActMfJHqNTKH8YSe6F", "nkGZBdtMgKJrQUL9zXTf3A"]
});
```

**Sample response:**

```json
{
  "deleted": ["msFYActMfJHqNTKH8YSe6F", "nkGZBdtMgKJrQUL9zXTf3A"]
}
```

</div>
</details>

<details>
<summary>createDocumentFromUpload</summary>

<div>

Create a document by uploading a file (PDF, DOCX, etc.) using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateDocumentFromUploadRequest</code> | Yes | Uploaded file and document creation parameters |
| `queries` | <code>CreateDocumentFromUploadQueries</code> | No | Optional query parameters |

**Returns:** `DocumentCreateResponse|error`

**Sample code:**

```ballerina
DocumentCreateResponse response = check pandadocClient->createDocumentFromUpload({
    file: {fileContent: fileBytes, fileName: "contract.pdf"},
    name: "Client Contract"
});
```

**Sample response:**

```json
{
  "id": "pqRTBcsMhLKrVNM0yWUg5B",
  "name": "Client Contract",
  "status": "document.uploaded",
  "date_created": "2024-01-15T12:00:00.000000Z",
  "uuid": "pqRTBcsMhLKrVNM0yWUg5B"
}
```

</div>
</details>

<details>
<summary>getDocumentStatus</summary>

<div>

Retrieve the current processing status of a document by its ID. Poll this after creating a document to detect when it reaches `document.draft`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |

**Returns:** `DocumentStatusResponse|error`

**Sample code:**

```ballerina
DocumentStatusResponse response = check pandadocClient->getDocumentStatus("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "id": "msFYActMfJHqNTKH8YSe6F",
  "status": "document.draft",
  "name": "Service Agreement",
  "date_created": "2024-01-15T10:30:00.000000Z",
  "date_modified": "2024-01-15T10:30:05.000000Z"
}
```

</div>
</details>

<details>
<summary>deleteDocument</summary>

<div>

Permanently delete a document by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocument("msFYActMfJHqNTKH8YSe6F");
```

</div>
</details>

<details>
<summary>updateDocument</summary>

<div>

Update an existing document's recipients, tokens, metadata, or other mutable fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>DocumentUpdateRequest</code> | Yes | Document fields to update, such as recipients, tokens, and metadata |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateDocument("msFYActMfJHqNTKH8YSe6F", {
    metadata: {"externalId": "CRM-456"}
});
```

</div>
</details>

<details>
<summary>changeDocumentStatus</summary>

<div>

Change the lifecycle status of a document, for example to void or mark it as completed, with optional recipient notification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>DocumentStatusChangeRequest</code> | Yes | New status to set on the document and optional notification settings |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->changeDocumentStatus("msFYActMfJHqNTKH8YSe6F", {
    status: 1,
    notify: true
});
```

</div>
</details>

<details>
<summary>changeDocumentStatusWithUpload</summary>

<div>

Change a document's status while simultaneously uploading an associated file using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>ChangeDocumentStatusWithUploadRequest</code> | Yes | Uploaded file and the new document status parameters |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->changeDocumentStatusWithUpload("msFYActMfJHqNTKH8YSe6F", {
    file: {fileContent: fileBytes, fileName: "signed.pdf"},
    status: 2
});
```

</div>
</details>

<details>
<summary>revertDocumentToDraft</summary>

<div>

Move a sent or viewed document back to draft status so it can be edited again.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |

**Returns:** `DocumentRevertToDraftResponse|error`

**Sample code:**

```ballerina
DocumentRevertToDraftResponse response = check pandadocClient->revertDocumentToDraft("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "id": "msFYActMfJHqNTKH8YSe6F",
  "status": "document.draft"
}
```

</div>
</details>

<details>
<summary>getDocumentDetails</summary>

<div>

Retrieve full details of a document including its fields, recipients, tokens, and pricing tables.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |

**Returns:** `DocumentDetailsResponse|error`

**Sample code:**

```ballerina
DocumentDetailsResponse details = check pandadocClient->getDocumentDetails("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "id": "msFYActMfJHqNTKH8YSe6F",
  "name": "Service Agreement",
  "status": "document.sent",
  "date_created": "2024-01-15T10:30:00.000000Z",
  "date_modified": "2024-01-15T11:00:00.000000Z",
  "template": {
    "id": "9zmMH3iEdHDfRMz9tdL7MN",
    "name": "Service Agreement Template"
  },
  "recipients": [
    {
      "id": "rcpt_abc123",
      "email": "client@example.com",
      "first_name": "John",
      "last_name": "Smith",
      "role": "Client",
      "has_completed": false
    }
  ],
  "tokens": [],
  "fields": []
}
```

</div>
</details>

<details>
<summary>sendDocument</summary>

<div>

Send a draft document to its recipients via email for review and e-signature.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>DocumentSendRequest</code> | Yes | Message, subject, and delivery options used to send the document |

**Returns:** `DocumentSendResponse|error`

**Sample code:**

```ballerina
DocumentSendResponse response = check pandadocClient->sendDocument("msFYActMfJHqNTKH8YSe6F", {
    subject: "Please sign this agreement",
    message: "Hi, please review and sign the attached service agreement."
});
```

**Sample response:**

```json
{
  "id": "msFYActMfJHqNTKH8YSe6F",
  "name": "Service Agreement",
  "status": "document.sent",
  "date_created": "2024-01-15T10:30:00.000000Z",
  "date_modified": "2024-01-15T11:05:00.000000Z",
  "uuid": "msFYActMfJHqNTKH8YSe6F"
}
```

</div>
</details>

<details>
<summary>downloadDocument</summary>

<div>

Download the PDF of a document as a raw HTTP response containing the binary file content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `queries` | <code>DownloadDocumentQueries</code> | No | Optional download options (e.g., `separate`, `watermarkColor`) |

**Returns:** `http:Response|error?`

**Sample code:**

```ballerina
http:Response? response = check pandadocClient->downloadDocument("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "status": 200,
  "content-type": "application/pdf"
}
```

</div>
</details>

<details>
<summary>downloadProtectedDocument</summary>

<div>

Download the completed and certificate-protected PDF of a fully-signed document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `queries` | <code>DownloadProtectedDocumentQueries</code> | No | Optional download options |

**Returns:** `http:Response|error?`

**Sample code:**

```ballerina
http:Response? response = check pandadocClient->downloadProtectedDocument("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "status": 200,
  "content-type": "application/pdf"
}
```

</div>
</details>

<details>
<summary>transferDocumentOwnership</summary>

<div>

Transfer ownership of a single document to another workspace member.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>DocumentTransferOwnershipRequest</code> | Yes | New owner of the document |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->transferDocumentOwnership("msFYActMfJHqNTKH8YSe6F", {
    userId: "usr_newowner"
});
```

</div>
</details>

<details>
<summary>transferAllDocumentsOwnership</summary>

<div>

Transfer ownership of all documents belonging to one member to another member in a single operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentTransferAllOwnershipRequest</code> | Yes | Current and new owners for transferring all documents |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->transferAllDocumentsOwnership({
    fromMembership: "usr_oldowner",
    toMembership: "usr_newowner"
});
```

</div>
</details>

<details>
<summary>moveDocumentToFolder</summary>

<div>

Move a document into a specified documents folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `folderId` | <code>string</code> | Yes | Folder ID to move the document into |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->moveDocumentToFolder("msFYActMfJHqNTKH8YSe6F", "fldr_xyz789");
```

</div>
</details>

<details>
<summary>appendContentLibraryItemToDocument</summary>

<div>

Append a content library item to an existing document, optionally substituting its variables.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>AppendCLIDataRequest</code> | Yes | Content library item to append to the document and its variables |

**Returns:** `AppendCLIDataResponse|error`

**Sample code:**

```ballerina
AppendCLIDataResponse response = check pandadocClient->appendContentLibraryItemToDocument("msFYActMfJHqNTKH8YSe6F", {
    contentLibraryItems: [{id: "cli_item123"}]
});
```

**Sample response:**

```json
{
  "uuid": "msFYActMfJHqNTKH8YSe6F",
  "status": "document.draft"
}
```

</div>
</details>

<details>
<summary>listDocumentsByLinkedObject</summary>

<div>

List all documents linked to a specific external object, identified by provider and entity ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListDocumentsByLinkedObjectQueries</code> | No | Query filters including provider, entity ID, and owner IDs |

**Returns:** `ListDocumentsByLinkedObjectsResponse|error`

**Sample code:**

```ballerina
ListDocumentsByLinkedObjectsResponse response = check pandadocClient->listDocumentsByLinkedObject();
```

**Sample response:**

```json
{
  "results": [
    {
      "document_id": "msFYActMfJHqNTKH8YSe6F",
      "linked_object_id": "ext_entity_001",
      "provider": "salesforce"
    }
  ]
}
```

</div>
</details>

#### Document Auto Reminders

<details>
<summary>getDocumentAutoReminderSettings</summary>

<div>

Retrieve the automatic reminder settings configured for a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document |

**Returns:** `AutoReminders|error`

**Sample code:**

```ballerina
AutoReminders settings = check pandadocClient->getDocumentAutoReminderSettings("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "is_active": true,
  "reminders_count": 3,
  "first_reminder": 1,
  "every_reminder": 3,
  "expire_in": 14
}
```

</div>
</details>

<details>
<summary>updateDocumentAutoReminderSettings</summary>

<div>

Update the automatic reminder schedule applied to a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document |
| `payload` | <code>UpdateDocumentAutoRemindersRequest</code> | Yes | Auto reminder settings to apply to the document |

**Returns:** `UpdateDocumentAutoRemindersResponse|error`

**Sample code:**

```ballerina
UpdateDocumentAutoRemindersResponse response = check pandadocClient->updateDocumentAutoReminderSettings(
    "msFYActMfJHqNTKH8YSe6F",
    {isActive: true, remindersCount: 3, firstReminder: 1, everyReminder: 3, expireIn: 14}
);
```

**Sample response:**

```json
{
  "is_active": true,
  "reminders_count": 3,
  "first_reminder": 1,
  "every_reminder": 3,
  "expire_in": 14
}
```

</div>
</details>

<details>
<summary>getDocumentAutoReminderStatus</summary>

<div>

Retrieve the current status of automatic reminders for a document, including pending and sent reminder details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document |

**Returns:** `DocumentAutoRemindersResponse|error`

**Sample code:**

```ballerina
DocumentAutoRemindersResponse status = check pandadocClient->getDocumentAutoReminderStatus("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "is_active": true,
  "next_reminder": "2024-01-18T10:30:00.000000Z",
  "expire_at": "2024-01-29T10:30:00.000000Z"
}
```

</div>
</details>

#### Document eSign Disclosure

<details>
<summary>getDocumentESignDisclosure</summary>

<div>

Retrieve the electronic signature disclosure text associated with a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document |

**Returns:** `DocumentESignDisclosure|error`

**Sample code:**

```ballerina
DocumentESignDisclosure disclosure = check pandadocClient->getDocumentESignDisclosure("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "disclosure_text": "By signing this document electronically, you agree to the Electronic Signature disclosure and consent.",
  "is_enabled": true
}
```

</div>
</details>

#### Document Sessions

<details>
<summary>createDocumentEditingSession</summary>

<div>

Create an editing session for a document, returning a session URL that lets a recipient edit the document in the PandaDoc editor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>EditingSessionRequest</code> | Yes | Recipient and lifetime options for the document editing session |

**Returns:** `DocumentEditingSessionResponse|error`

**Sample code:**

```ballerina
DocumentEditingSessionResponse session = check pandadocClient->createDocumentEditingSession("msFYActMfJHqNTKH8YSe6F", {
    recipientEmail: "client@example.com",
    lifetime: 900
});
```

**Sample response:**

```json
{
  "id": "session_abc123",
  "expires_at": "2024-01-15T11:15:00.000000Z",
  "url": "https://app.pandadoc.com/s/session_abc123"
}
```

</div>
</details>

<details>
<summary>createDocumentLink</summary>

<div>

Create an embedded signing session for a document, returning a URL that lets a recipient sign within an iframe.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>DocumentCreateLinkRequest</code> | Yes | Recipient and lifetime options for the embedded signing session |

**Returns:** `DocumentCreateLinkResponse|error`

**Sample code:**

```ballerina
DocumentCreateLinkResponse response = check pandadocClient->createDocumentLink("msFYActMfJHqNTKH8YSe6F", {
    recipientEmail: "client@example.com",
    lifetime: 900
});
```

**Sample response:**

```json
{
  "id": "link_session_xyz",
  "expires_at": "2024-01-15T11:15:00.000000Z",
  "url": "https://app.pandadoc.com/s/link_session_xyz"
}
```

</div>
</details>

#### Document Audit Trail & Settings

<details>
<summary>listDocumentAuditTrail</summary>

<div>

Retrieve a paginated audit trail of events for a document, tracking all status changes and actions taken.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID to retrieve the audit trail for |
| `queries` | <code>ListDocumentAuditTrailQueries</code> | No | Optional pagination parameters |

**Returns:** `DocumentAuditTrailResponse|error`

**Sample code:**

```ballerina
DocumentAuditTrailResponse trail = check pandadocClient->listDocumentAuditTrail("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "evt_001",
      "type": "document_created",
      "date": "2024-01-15T10:30:00.000000Z",
      "actor": {
        "id": "usr_12345",
        "email": "sender@example.com"
      }
    },
    {
      "id": "evt_002",
      "type": "document_sent",
      "date": "2024-01-15T11:05:00.000000Z",
      "actor": {
        "id": "usr_12345",
        "email": "sender@example.com"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDocumentSettings</summary>

<div>

Retrieve the settings for a specific document, such as signing order and expiration options.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID to retrieve settings for |

**Returns:** `DocumentSettingsResponse|error`

**Sample code:**

```ballerina
DocumentSettingsResponse settings = check pandadocClient->getDocumentSettings("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "tracking_enabled": true,
  "forwarding_allowed": false,
  "require_all_signatures": true,
  "expiration_days": 30
}
```

</div>
</details>

<details>
<summary>updateDocumentSettings</summary>

<div>

Update the settings for a specific document, such as tracking and forwarding options.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID to update settings for |
| `payload` | <code>UpdateDocumentSettingsRequest</code> | Yes | Document settings to update |

**Returns:** `DocumentSettingsResponse|error`

**Sample code:**

```ballerina
DocumentSettingsResponse settings = check pandadocClient->updateDocumentSettings("msFYActMfJHqNTKH8YSe6F", {
    trackingEnabled: true,
    forwardingAllowed: false
});
```

**Sample response:**

```json
{
  "tracking_enabled": true,
  "forwarding_allowed": false,
  "require_all_signatures": true,
  "expiration_days": 30
}
```

</div>
</details>

#### Document Linked Objects

<details>
<summary>listLinkedObjects</summary>

<div>

List all external objects linked to a specific document, such as CRM records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |

**Returns:** `LinkedObjectListResponse|error`

**Sample code:**

```ballerina
LinkedObjectListResponse response = check pandadocClient->listLinkedObjects("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "lo_abc123",
      "entity_id": "opp_salesforce_001",
      "entity_type": "opportunity",
      "provider": "salesforce"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLinkedObject</summary>

<div>

Link an external CRM or business object to a document by specifying the provider and entity details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `payload` | <code>LinkedObjectCreateRequest</code> | Yes | Provider and entity details of the object to link to the document |

**Returns:** `LinkedObjectCreateResponse|error`

**Sample code:**

```ballerina
LinkedObjectCreateResponse response = check pandadocClient->createLinkedObject("msFYActMfJHqNTKH8YSe6F", {
    provider: "salesforce",
    entityType: "opportunity",
    entityId: "opp_salesforce_001"
});
```

**Sample response:**

```json
{
  "id": "lo_abc123",
  "entity_id": "opp_salesforce_001",
  "entity_type": "opportunity",
  "provider": "salesforce"
}
```

</div>
</details>

<details>
<summary>deleteLinkedObject</summary>

<div>

Remove a linked external object from a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID |
| `linkedObjectId` | <code>string</code> | Yes | Linked object ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteLinkedObject("msFYActMfJHqNTKH8YSe6F", "lo_abc123");
```

</div>
</details>

#### Document Attachments

<details>
<summary>listDocumentAttachments</summary>

<div>

List all file attachments associated with a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |

**Returns:** `DocumentAttachmentResponse[]|error`

**Sample code:**

```ballerina
DocumentAttachmentResponse[] attachments = check pandadocClient->listDocumentAttachments("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
[
  {
    "uuid": "att_001",
    "name": "terms.pdf",
    "date_created": "2024-01-15T10:35:00.000000Z",
    "created_by": {
      "id": "usr_12345",
      "email": "sender@example.com"
    }
  }
]
```

</div>
</details>

<details>
<summary>createDocumentAttachment</summary>

<div>

Attach a file to a document by providing a source URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `payload` | <code>DocumentAttachmentRequest</code> | Yes | Source URL and name of the attachment to add to the document |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
DocumentAttachmentResponse response = check pandadocClient->createDocumentAttachment("msFYActMfJHqNTKH8YSe6F", {
    name: "terms.pdf",
    sourceUrl: "https://example.com/files/terms.pdf"
});
```

**Sample response:**

```json
{
  "uuid": "att_001",
  "name": "terms.pdf",
  "date_created": "2024-01-15T10:35:00.000000Z",
  "created_by": {
    "id": "usr_12345",
    "email": "sender@example.com"
  }
}
```

</div>
</details>

<details>
<summary>createDocumentAttachmentFromFileUpload</summary>

<div>

Attach a file to a document by uploading it directly using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `payload` | <code>DocumentAttachmentCreateFromFile</code> | Yes | Uploads attachment to document by using Multipart Form Data |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
DocumentAttachmentResponse response = check pandadocClient->createDocumentAttachmentFromFileUpload(
    "msFYActMfJHqNTKH8YSe6F",
    {file: {fileContent: fileBytes, fileName: "appendix.pdf"}}
);
```

**Sample response:**

```json
{
  "uuid": "att_002",
  "name": "appendix.pdf",
  "date_created": "2024-01-15T10:40:00.000000Z",
  "created_by": {
    "id": "usr_12345",
    "email": "sender@example.com"
  }
}
```

</div>
</details>

<details>
<summary>getDocumentAttachmentDetails</summary>

<div>

Retrieve the metadata for a specific attachment on a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
DocumentAttachmentResponse response = check pandadocClient->getDocumentAttachmentDetails(
    "msFYActMfJHqNTKH8YSe6F",
    "att_001"
);
```

**Sample response:**

```json
{
  "uuid": "att_001",
  "name": "terms.pdf",
  "date_created": "2024-01-15T10:35:00.000000Z",
  "created_by": {
    "id": "usr_12345",
    "email": "sender@example.com"
  }
}
```

</div>
</details>

<details>
<summary>deleteDocumentAttachment</summary>

<div>

Remove an attachment from a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocumentAttachment("msFYActMfJHqNTKH8YSe6F", "att_001");
```

</div>
</details>

<details>
<summary>downloadDocumentAttachment</summary>

<div>

Download the binary content of a specific document attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check pandadocClient->downloadDocumentAttachment(
    "msFYActMfJHqNTKH8YSe6F",
    "att_001"
);
```

**Sample response:**

```json
{
  "status": 200,
  "content-type": "application/pdf"
}
```

</div>
</details>

#### Document Fields

<details>
<summary>listDocumentFields</summary>

<div>

List all fields defined on a document, including their values and assignments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |

**Returns:** `ListDocumentFieldsResponse|error`

**Sample code:**

```ballerina
ListDocumentFieldsResponse response = check pandadocClient->listDocumentFields("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "fields": [
    {
      "uuid": "fld_001",
      "name": "signature_1",
      "field_type": "signature",
      "assigned_to": {
        "id": "rcpt_abc123",
        "type": "recipient"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentFields</summary>

<div>

Add new fields to an existing document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `payload` | <code>CreateDocumentFieldsRequest</code> | Yes | Fields to create on the document |

**Returns:** `CreateDocumentFieldsResponse|error`

**Sample code:**

```ballerina
CreateDocumentFieldsResponse response = check pandadocClient->createDocumentFields("msFYActMfJHqNTKH8YSe6F", {
    fields: [{name: "signature_2", fieldType: "signature"}]
});
```

**Sample response:**

```json
{
  "fields": [
    {
      "uuid": "fld_002",
      "name": "signature_2",
      "field_type": "signature"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateDocumentFieldsAssignment</summary>

<div>

Update the recipient assignment of one or more fields on a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `payload` | <code>UpdateDocumentFieldsAssignmentRequest</code> | Yes | A list of field assignment operations to apply to the document |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateDocumentFieldsAssignment("msFYActMfJHqNTKH8YSe6F", {
    fields: [{uuid: "fld_001", assignedTo: {recipientId: "rcpt_abc123"}}]
});
```

</div>
</details>

#### Document Recipients

<details>
<summary>addDocumentRecipient</summary>

<div>

Add a new recipient to an existing document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `payload` | <code>DocumentRecipientCreateRequest</code> | Yes | Details of the recipient to add to the document |

**Returns:** `DocumentRecipientResponse|error`

**Sample code:**

```ballerina
DocumentRecipientResponse response = check pandadocClient->addDocumentRecipient("msFYActMfJHqNTKH8YSe6F", {
    email: "approver@example.com",
    firstName: "Alice",
    lastName: "Johnson",
    role: "Approver"
});
```

**Sample response:**

```json
{
  "id": "rcpt_def456",
  "email": "approver@example.com",
  "first_name": "Alice",
  "last_name": "Johnson",
  "role": "Approver",
  "has_completed": false
}
```

</div>
</details>

<details>
<summary>deleteDocumentRecipient</summary>

<div>

Remove a recipient from an existing document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `recipientId` | <code>string</code> | Yes | Recipient UUID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocumentRecipient("msFYActMfJHqNTKH8YSe6F", "rcpt_def456");
```

</div>
</details>

<details>
<summary>editDocumentRecipient</summary>

<div>

Update the details of an existing document recipient, such as their name or email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `recipientId` | <code>string</code> | Yes | Recipient UUID |
| `payload` | <code>EditDocumentRecipientBody</code> | Yes | Recipient details to update |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->editDocumentRecipient("msFYActMfJHqNTKH8YSe6F", "rcpt_abc123", {
    firstName: "Jonathan",
    lastName: "Smith"
});
```

</div>
</details>

<details>
<summary>reassignDocumentRecipient</summary>

<div>

Reassign a document recipient to a different person (change signer), replacing the original recipient with the provided details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID |
| `recipientId` | <code>string</code> | Yes | Recipient UUID to reassign |
| `payload` | <code>DocumentRecipientCreateRequest</code> | Yes | Replacement recipient details for the reassignment |

**Returns:** `DocumentRecipientResponse|error`

**Sample code:**

```ballerina
DocumentRecipientResponse response = check pandadocClient->reassignDocumentRecipient(
    "msFYActMfJHqNTKH8YSe6F",
    "rcpt_abc123",
    {
        email: "newsigner@example.com",
        firstName: "New",
        lastName: "Signer",
        role: "Client"
    }
);
```

**Sample response:**

```json
{
  "id": "rcpt_new789",
  "email": "newsigner@example.com",
  "first_name": "New",
  "last_name": "Signer",
  "role": "Client",
  "has_completed": false
}
```

</div>
</details>

<details>
<summary>createManualReminder</summary>

<div>

Send a manual reminder to one or more document recipients, with optional customization of the reminder message.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document |
| `payload` | <code>DocumentSendManualReminderRequest</code> | Yes | Recipients and customization options for the manual reminder |

**Returns:** `DocumentSendManualReminder200Response|error`

**Sample code:**

```ballerina
DocumentSendManualReminder200Response response = check pandadocClient->createManualReminder(
    "msFYActMfJHqNTKH8YSe6F",
    {
        recipients: ["client@example.com"],
        message: "Just a friendly reminder to sign the agreement."
    }
);
```

**Sample response:**

```json
{
  "results": [
    {
      "recipient": "client@example.com",
      "status": "success"
    }
  ]
}
```

</div>
</details>

#### Document Sections

<details>
<summary>listSections</summary>

<div>

List all sections within a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |

**Returns:** `UploadSectionListResponse|error`

**Sample code:**

```ballerina
UploadSectionListResponse response = check pandadocClient->listSections("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "results": [
    {
      "uuid": "sec_001",
      "name": "Introduction",
      "status": "document.draft",
      "date_created": "2024-01-15T10:30:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>uploadSection</summary>

<div>

Add a new section to a document from a template or URL source.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `payload` | <code>UploadSectionRequestBody</code> | Yes | Template or file source and options for the new document section |
| `queries` | <code>UploadSectionQueries</code> | No | Optional query parameters |

**Returns:** `UploadSectionResponse|error`

**Sample code:**

```ballerina
UploadSectionResponse response = check pandadocClient->uploadSection("msFYActMfJHqNTKH8YSe6F", {
    templateUuid: "tpl_section_xyz"
});
```

**Sample response:**

```json
{
  "uuid": "upload_sec_001",
  "status": "document.uploaded"
}
```

</div>
</details>

<details>
<summary>uploadSectionFromFile</summary>

<div>

Add a new section to a document by uploading a file using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `payload` | <code>UploadSectionWithUploadRequest</code> | Yes | Uploaded file and options for the new document section |
| `queries` | <code>UploadSectionFromFileQueries</code> | No | Optional query parameters |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check pandadocClient->uploadSectionFromFile("msFYActMfJHqNTKH8YSe6F", {
    file: {fileContent: sectionBytes, fileName: "appendix.pdf"}
});
```

**Sample response:**

```json
{
  "status": 200,
  "content-type": "application/json"
}
```

</div>
</details>

<details>
<summary>getSectionUploadStatus</summary>

<div>

Poll the processing status of a section upload by its upload ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `uploadId` | <code>string</code> | Yes | Upload ID |

**Returns:** `UploadSectionStatusResponse|error`

**Sample code:**

```ballerina
UploadSectionStatusResponse response = check pandadocClient->getSectionUploadStatus(
    "msFYActMfJHqNTKH8YSe6F",
    "upload_sec_001"
);
```

**Sample response:**

```json
{
  "uuid": "upload_sec_001",
  "status": "document.draft"
}
```

</div>
</details>

<details>
<summary>getSectionDetails</summary>

<div>

Retrieve detailed information about a specific section in a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `sectionId` | <code>string</code> | Yes | Section ID |

**Returns:** `SectionInfoResponse|error`

**Sample code:**

```ballerina
SectionInfoResponse response = check pandadocClient->getSectionDetails("msFYActMfJHqNTKH8YSe6F", "sec_001");
```

**Sample response:**

```json
{
  "uuid": "sec_001",
  "name": "Introduction",
  "status": "document.draft",
  "date_created": "2024-01-15T10:30:00.000000Z",
  "date_modified": "2024-01-15T10:30:05.000000Z"
}
```

</div>
</details>

<details>
<summary>deleteSection</summary>

<div>

Remove a section from a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `sectionId` | <code>string</code> | Yes | Section ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteSection("msFYActMfJHqNTKH8YSe6F", "sec_001");
```

</div>
</details>

#### Content Library Items

<details>
<summary>listContentLibraryItems</summary>

<div>

Retrieve a paginated list of content library items in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListContentLibraryItemsQueries</code> | No | Optional filters for status, search term, and pagination |

**Returns:** `ContentLibraryItemListResponse|error`

**Sample code:**

```ballerina
ContentLibraryItemListResponse response = check pandadocClient->listContentLibraryItems();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "cli_item123",
      "name": "Pricing Table Block",
      "status": "content_library_item.active",
      "date_created": "2023-12-01T09:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContentLibraryItem</summary>

<div>

Create a new content library item from a source URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContentLibraryItemCreateFromUrlRequest</code> | Yes | Content library item name and source to create |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
ContentLibraryResponse response = check pandadocClient->createContentLibraryItem({
    name: "Terms Block",
    url: "https://example.com/terms-template.pdf"
});
```

**Sample response:**

```json
{
  "uuid": "cli_item456",
  "name": "Terms Block",
  "status": "content_library_item.uploaded",
  "date_created": "2024-01-15T14:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>createContentLibraryItemFromUpload</summary>

<div>

Create a new content library item by uploading a file using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateContentLibraryItemFromUploadRequest</code> | Yes | Uploaded file and content library item creation parameters |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
ContentLibraryResponse response = check pandadocClient->createContentLibraryItemFromUpload({
    file: {fileContent: fileBytes, fileName: "terms-block.pdf"},
    name: "Terms Block v2"
});
```

**Sample response:**

```json
{
  "uuid": "cli_item789",
  "name": "Terms Block v2",
  "status": "content_library_item.uploaded",
  "date_created": "2024-01-15T14:05:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getContentLibraryItemStatus</summary>

<div>

Retrieve the processing status of a content library item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Content Library Item ID |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
ContentLibraryResponse response = check pandadocClient->getContentLibraryItemStatus("cli_item123");
```

**Sample response:**

```json
{
  "uuid": "cli_item123",
  "name": "Pricing Table Block",
  "status": "content_library_item.active",
  "date_created": "2023-12-01T09:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getContentLibraryItemDetails</summary>

<div>

Retrieve full details of a content library item, including its roles and variables.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Content Library Item ID |

**Returns:** `ContentLibraryItemResponse|error`

**Sample code:**

```ballerina
ContentLibraryItemResponse response = check pandadocClient->getContentLibraryItemDetails("cli_item123");
```

**Sample response:**

```json
{
  "id": "cli_item123",
  "name": "Pricing Table Block",
  "status": "content_library_item.active",
  "roles": [
    {"id": "role_01", "name": "Client"}
  ],
  "tokens": []
}
```

</div>
</details>

#### Templates

<details>
<summary>listTemplates</summary>

<div>

Retrieve a paginated list of templates in the workspace with optional filters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListTemplatesQueries</code> | No | Optional filters for tag, search term, fields, and pagination |

**Returns:** `TemplateListResponse|error`

**Sample code:**

```ballerina
TemplateListResponse response = check pandadocClient->listTemplates();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "9zmMH3iEdHDfRMz9tdL7MN",
      "name": "Service Agreement Template",
      "date_created": "2023-11-01T08:00:00.000000Z",
      "date_modified": "2023-12-15T10:00:00.000000Z",
      "created_by": {
        "id": "usr_12345",
        "email": "admin@example.com"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplate</summary>

<div>

Create a new template from a source URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTemplateFromUrlRequest</code> | Yes | Template name, content source, and roles to create |
| `queries` | <code>CreateTemplateQueries</code> | No | Optional query parameters (e.g., `fields`) |

**Returns:** `TemplateCreateResponse|error`

**Sample code:**

```ballerina
TemplateCreateResponse response = check pandadocClient->createTemplate({
    name: "NDA Template",
    url: "https://example.com/nda-template.pdf",
    roles: [{name: "Signer"}]
});
```

**Sample response:**

```json
{
  "uuid": "tpl_new123",
  "name": "NDA Template",
  "status": "template.uploaded",
  "date_created": "2024-01-15T14:30:00.000000Z"
}
```

</div>
</details>

<details>
<summary>createTemplateWithUpload</summary>

<div>

Create a new template by uploading a file using multipart form data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTemplateWithUploadRequest</code> | Yes | Uploaded file and template creation parameters |
| `queries` | <code>CreateTemplateWithUploadQueries</code> | No | Optional query parameters (e.g., `fields`) |

**Returns:** `TemplateCreateResponse|error`

**Sample code:**

```ballerina
TemplateCreateResponse response = check pandadocClient->createTemplateWithUpload({
    file: {fileContent: fileBytes, fileName: "nda.pdf"},
    name: "NDA Template v2"
});
```

**Sample response:**

```json
{
  "uuid": "tpl_new456",
  "name": "NDA Template v2",
  "status": "template.uploaded",
  "date_created": "2024-01-15T14:35:00.000000Z"
}
```

</div>
</details>

<details>
<summary>duplicateTemplate</summary>

<div>

Create a copy of an existing template, optionally under a new name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |
| `payload` | <code>TemplateDuplicateRequest</code> | Yes | Optional payload with a custom name for the duplicated template |

**Returns:** `TemplateDuplicateResponse|error`

**Sample code:**

```ballerina
TemplateDuplicateResponse response = check pandadocClient->duplicateTemplate("9zmMH3iEdHDfRMz9tdL7MN", {
    name: "Service Agreement Template - Copy"
});
```

**Sample response:**

```json
{
  "uuid": "tpl_copy789",
  "name": "Service Agreement Template - Copy",
  "status": "template.active",
  "date_created": "2024-01-15T15:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getTemplateDetails</summary>

<div>

Retrieve full details of a template, including its roles, tokens, and fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |

**Returns:** `TemplateDetailsResponse|error`

**Sample code:**

```ballerina
TemplateDetailsResponse response = check pandadocClient->getTemplateDetails("9zmMH3iEdHDfRMz9tdL7MN");
```

**Sample response:**

```json
{
  "id": "9zmMH3iEdHDfRMz9tdL7MN",
  "name": "Service Agreement Template",
  "roles": [
    {"id": "role_01", "name": "Client"}
  ],
  "tokens": [
    {"name": "Client.Company"}
  ],
  "fields": []
}
```

</div>
</details>

<details>
<summary>getTemplateStatus</summary>

<div>

Retrieve the current processing status of a template by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |

**Returns:** `TemplateStatusResponse|error`

**Sample code:**

```ballerina
TemplateStatusResponse response = check pandadocClient->getTemplateStatus("9zmMH3iEdHDfRMz9tdL7MN");
```

**Sample response:**

```json
{
  "id": "9zmMH3iEdHDfRMz9tdL7MN",
  "name": "Service Agreement Template",
  "status": "template.active",
  "date_created": "2023-11-01T08:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>deleteTemplate</summary>

<div>

Permanently delete a template by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteTemplate("9zmMH3iEdHDfRMz9tdL7MN");
```

</div>
</details>

<details>
<summary>updateTemplate</summary>

<div>

Partially update a template's metadata such as its name or tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |
| `payload` | <code>TemplateUpdateRequest</code> | Yes | Partial template update. All fields are optional |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateTemplate("9zmMH3iEdHDfRMz9tdL7MN", {
    name: "Service Agreement Template v2"
});
```

</div>
</details>

<details>
<summary>createTemplateEditingSession</summary>

<div>

Create an editing session for a template, returning a session URL for editing in the PandaDoc editor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID |
| `payload` | <code>EditingSessionRequest</code> | Yes | Options for the template editing session |

**Returns:** `TemplateEditingSessionResponse|error`

**Sample code:**

```ballerina
TemplateEditingSessionResponse session = check pandadocClient->createTemplateEditingSession("9zmMH3iEdHDfRMz9tdL7MN", {
    lifetime: 1800
});
```

**Sample response:**

```json
{
  "id": "tpl_session_abc",
  "expires_at": "2024-01-15T11:30:00.000000Z",
  "url": "https://app.pandadoc.com/s/tpl_session_abc"
}
```

</div>
</details>

<details>
<summary>getTemplateSettings</summary>

<div>

Retrieve settings for a specific template, such as signing order and expiration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Template ID |

**Returns:** `TemplateSettingsResponse|error`

**Sample code:**

```ballerina
TemplateSettingsResponse settings = check pandadocClient->getTemplateSettings("9zmMH3iEdHDfRMz9tdL7MN");
```

**Sample response:**

```json
{
  "tracking_enabled": true,
  "forwarding_allowed": false,
  "require_all_signatures": true
}
```

</div>
</details>

<details>
<summary>updateTemplateSettings</summary>

<div>

Update settings for a specific template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Template ID |
| `payload` | <code>UpdateTemplateSettingsRequest</code> | Yes | Template settings to update |

**Returns:** `TemplateSettingsResponse|error`

**Sample code:**

```ballerina
TemplateSettingsResponse settings = check pandadocClient->updateTemplateSettings("9zmMH3iEdHDfRMz9tdL7MN", {
    trackingEnabled: true,
    forwardingAllowed: false
});
```

**Sample response:**

```json
{
  "tracking_enabled": true,
  "forwarding_allowed": false,
  "require_all_signatures": true
}
```

</div>
</details>

<details>
<summary>getTemplateShares</summary>

<div>

Retrieve the sharing settings for a template, showing which workspaces or users can access it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Template ID |

**Returns:** `TemplateSharesResponse|error`

**Sample code:**

```ballerina
TemplateSharesResponse response = check pandadocClient->getTemplateShares("9zmMH3iEdHDfRMz9tdL7MN");
```

**Sample response:**

```json
{
  "shares": [
    {
      "workspace_id": "ws_abc",
      "workspace_name": "Sales Team"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateSharingSettings</summary>

<div>

Replace the sharing settings for a template with a new set of workspace or user shares.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Template ID |
| `payload` | <code>TemplateSharesRequest</code> | Yes | Sharing settings to apply to the template |

**Returns:** `TemplateSharesResponse|error`

**Sample code:**

```ballerina
TemplateSharesResponse response = check pandadocClient->updateTemplateSharingSettings("9zmMH3iEdHDfRMz9tdL7MN", {
    shares: [{workspaceId: "ws_abc"}]
});
```

**Sample response:**

```json
{
  "shares": [
    {
      "workspace_id": "ws_abc",
      "workspace_name": "Sales Team"
    }
  ]
}
```

</div>
</details>

#### Forms

<details>
<summary>listForms</summary>

<div>

Retrieve a paginated list of forms in the workspace with optional status filters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListFormsQueries</code> | No | Optional query filters such as status and pagination |

**Returns:** `FormListResponse|error`

**Sample code:**

```ballerina
FormListResponse response = check pandadocClient->listForms();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "form_001",
      "name": "Contact Form",
      "status": "form.active",
      "date_created": "2023-10-01T07:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

#### Folders

<details>
<summary>listDocumentFolders</summary>

<div>

Retrieve a list of document folders in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListDocumentFoldersQueries</code> | No | Optional query filters (parent folder ID, page, count) |

**Returns:** `DocumentsFolderListResponse|error`

**Sample code:**

```ballerina
DocumentsFolderListResponse response = check pandadocClient->listDocumentFolders();
```

**Sample response:**

```json
{
  "results": [
    {
      "uuid": "fldr_xyz789",
      "name": "Client Contracts",
      "date_created": "2023-09-01T06:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentFolder</summary>

<div>

Create a new document folder, optionally nested under a parent folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentsFolderCreateRequest</code> | Yes | Name and parent of the documents folder to create |

**Returns:** `DocumentsFolderCreateResponse|error`

**Sample code:**

```ballerina
DocumentsFolderCreateResponse response = check pandadocClient->createDocumentFolder({
    name: "Q1 Contracts",
    parentUuid: "fldr_xyz789"
});
```

**Sample response:**

```json
{
  "uuid": "fldr_new001",
  "name": "Q1 Contracts",
  "date_created": "2024-01-15T16:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>renameDocumentFolder</summary>

<div>

Rename an existing document folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID of the folder to rename |
| `payload` | <code>DocumentsFolderRenameRequest</code> | Yes | New name of the documents folder |

**Returns:** `DocumentsFolderRenameResponse|error`

**Sample code:**

```ballerina
DocumentsFolderRenameResponse response = check pandadocClient->renameDocumentFolder("fldr_xyz789", {
    name: "Client Contracts 2024"
});
```

**Sample response:**

```json
{
  "uuid": "fldr_xyz789",
  "name": "Client Contracts 2024"
}
```

</div>
</details>

<details>
<summary>listTemplateFolders</summary>

<div>

Retrieve a list of template folders in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListTemplateFoldersQueries</code> | No | Optional query filters (parent folder ID, page, count) |

**Returns:** `TemplatesFolderListResponse|error`

**Sample code:**

```ballerina
TemplatesFolderListResponse response = check pandadocClient->listTemplateFolders();
```

**Sample response:**

```json
{
  "results": [
    {
      "uuid": "tfldr_001",
      "name": "Sales Templates",
      "date_created": "2023-09-01T06:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateFolder</summary>

<div>

Create a new template folder, optionally nested under a parent folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TemplatesFolderCreateRequest</code> | Yes | Name and parent of the templates folder to create |

**Returns:** `TemplatesFolderCreateResponse|error`

**Sample code:**

```ballerina
TemplatesFolderCreateResponse response = check pandadocClient->createTemplateFolder({
    name: "Legal Templates",
    parentUuid: "tfldr_001"
});
```

**Sample response:**

```json
{
  "uuid": "tfldr_new002",
  "name": "Legal Templates",
  "date_created": "2024-01-15T16:30:00.000000Z"
}
```

</div>
</details>

<details>
<summary>renameTemplateFolder</summary>

<div>

Rename an existing template folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID of the folder to rename |
| `payload` | <code>TemplatesFolderRenameRequest</code> | Yes | New name of the templates folder |

**Returns:** `TemplatesFolderRenameResponse|error`

**Sample code:**

```ballerina
TemplatesFolderRenameResponse response = check pandadocClient->renameTemplateFolder("tfldr_001", {
    name: "Sales & Marketing Templates"
});
```

**Sample response:**

```json
{
  "uuid": "tfldr_001",
  "name": "Sales & Marketing Templates"
}
```

</div>
</details>

#### Contacts

<details>
<summary>listContacts</summary>

<div>

Retrieve a paginated list of contacts in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListContactsQueries</code> | No | Optional search and pagination parameters |

**Returns:** `ContactListResponse|error`

**Sample code:**

```ballerina
ContactListResponse response = check pandadocClient->listContacts();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "ctr_001",
      "email": "contact@example.com",
      "first_name": "Alice",
      "last_name": "Cooper",
      "company": "Acme Corp"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContact</summary>

<div>

Create a new contact in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactCreateRequest</code> | Yes | Contact details used to create the contact |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
ContactDetailsResponse response = check pandadocClient->createContact({
    email: "newcontact@example.com",
    firstName: "Bob",
    lastName: "Martin",
    company: "Globex Corp"
});
```

**Sample response:**

```json
{
  "id": "ctr_002",
  "email": "newcontact@example.com",
  "first_name": "Bob",
  "last_name": "Martin",
  "company": "Globex Corp",
  "date_created": "2024-01-15T17:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getContactDetails</summary>

<div>

Retrieve details of a specific contact by their ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact ID |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
ContactDetailsResponse response = check pandadocClient->getContactDetails("ctr_001");
```

**Sample response:**

```json
{
  "id": "ctr_001",
  "email": "contact@example.com",
  "first_name": "Alice",
  "last_name": "Cooper",
  "company": "Acme Corp",
  "phone": "+1-555-0100"
}
```

</div>
</details>

<details>
<summary>deleteContact</summary>

<div>

Delete a contact from the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteContact("ctr_001");
```

</div>
</details>

<details>
<summary>updateContact</summary>

<div>

Update the details of an existing contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact ID |
| `payload` | <code>ContactUpdateRequest</code> | Yes | Contact fields to update |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
ContactDetailsResponse response = check pandadocClient->updateContact("ctr_001", {
    phone: "+1-555-0199",
    company: "Acme Corporation"
});
```

**Sample response:**

```json
{
  "id": "ctr_001",
  "email": "contact@example.com",
  "first_name": "Alice",
  "last_name": "Cooper",
  "company": "Acme Corporation",
  "phone": "+1-555-0199"
}
```

</div>
</details>

#### Members

<details>
<summary>listMembers</summary>

<div>

Retrieve a list of all members in the current workspace.

**Returns:** `MemberListResponse|error`

**Sample code:**

```ballerina
MemberListResponse response = check pandadocClient->listMembers();
```

**Sample response:**

```json
{
  "results": [
    {
      "user_id": "usr_12345",
      "membership_id": "mem_abc",
      "email": "admin@example.com",
      "first_name": "Jane",
      "last_name": "Doe",
      "is_active": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCurrentMemberDetails</summary>

<div>

Retrieve details of the workspace member associated with the current API credentials.

**Returns:** `MemberDetailsResponse|error`

**Sample code:**

```ballerina
MemberDetailsResponse response = check pandadocClient->getCurrentMemberDetails();
```

**Sample response:**

```json
{
  "user_id": "usr_12345",
  "membership_id": "mem_abc",
  "email": "admin@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "is_active": true,
  "workspace_id": "ws_main"
}
```

</div>
</details>

<details>
<summary>getMemberDetails</summary>

<div>

Retrieve details of a specific workspace member by their membership ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Membership ID |

**Returns:** `MemberDetailsResponse|error`

**Sample code:**

```ballerina
MemberDetailsResponse response = check pandadocClient->getMemberDetails("mem_abc");
```

**Sample response:**

```json
{
  "user_id": "usr_12345",
  "membership_id": "mem_abc",
  "email": "admin@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "is_active": true
}
```

</div>
</details>

<details>
<summary>createMemberToken</summary>

<div>

Create an authentication token for a specific workspace member.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `memberId` | <code>string</code> | Yes | Member ID |
| `payload` | <code>CreateMemberTokenRequest</code> | Yes | Token creation options for the member |

**Returns:** `CreateMemberTokenResponse|error`

**Sample code:**

```ballerina
CreateMemberTokenResponse response = check pandadocClient->createMemberToken("mem_abc", {
    lifetime: 3600
});
```

**Sample response:**

```json
{
  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_at": "2024-01-15T18:00:00.000000Z"
}
```

</div>
</details>

#### Webhook Subscriptions

<details>
<summary>listWebhookSubscriptions</summary>

<div>

Retrieve all webhook subscriptions configured for the workspace.

**Returns:** `WebhookSubscriptionListResponse|error`

**Sample code:**

```ballerina
WebhookSubscriptionListResponse response = check pandadocClient->listWebhookSubscriptions();
```

**Sample response:**

```json
{
  "items": [
    {
      "uuid": "wh_sub_001",
      "name": "Document Events",
      "url": "https://example.com/webhooks/pandadoc",
      "status": "ACTIVE",
      "active": true,
      "triggers": ["document_state_changed", "document_completed_pdf_ready"]
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWebhookSubscription</summary>

<div>

Create a new webhook subscription to receive event notifications at a specified endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookSubscriptionCreateRequest</code> | Yes | Name, endpoint, triggers, and payload options of the webhook subscription |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
WebhookSubscriptionItemResponse response = check pandadocClient->createWebhookSubscription({
    name: "Document Events",
    url: "https://example.com/webhooks/pandadoc",
    triggers: ["document_state_changed", "recipient_completed", "document_completed_pdf_ready"]
});
```

**Sample response:**

```json
{
  "uuid": "wh_sub_002",
  "name": "Document Events",
  "url": "https://example.com/webhooks/pandadoc",
  "status": "ACTIVE",
  "active": true,
  "triggers": ["document_state_changed", "recipient_completed", "document_completed_pdf_ready"]
}
```

</div>
</details>

<details>
<summary>getWebhookSubscriptionDetails</summary>

<div>

Retrieve details of a specific webhook subscription by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription UUID |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
WebhookSubscriptionItemResponse response = check pandadocClient->getWebhookSubscriptionDetails("wh_sub_001");
```

**Sample response:**

```json
{
  "uuid": "wh_sub_001",
  "name": "Document Events",
  "url": "https://example.com/webhooks/pandadoc",
  "status": "ACTIVE",
  "active": true,
  "triggers": ["document_state_changed", "document_completed_pdf_ready"]
}
```

</div>
</details>

<details>
<summary>deleteWebhookSubscription</summary>

<div>

Delete a webhook subscription by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription UUID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteWebhookSubscription("wh_sub_001");
```

</div>
</details>

<details>
<summary>updateWebhookSubscription</summary>

<div>

Update the configuration of an existing webhook subscription, such as its URL, triggers, or active status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription UUID |
| `payload` | <code>WebhookSubscriptionPatchRequest</code> | Yes | Webhook subscription fields to update |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
WebhookSubscriptionItemResponse response = check pandadocClient->updateWebhookSubscription("wh_sub_001", {
    url: "https://example.com/webhooks/pandadoc-v2",
    active: true
});
```

**Sample response:**

```json
{
  "uuid": "wh_sub_001",
  "name": "Document Events",
  "url": "https://example.com/webhooks/pandadoc-v2",
  "status": "ACTIVE",
  "active": true,
  "triggers": ["document_state_changed", "document_completed_pdf_ready"]
}
```

</div>
</details>

<details>
<summary>updateWebhookSubscriptionSharedKey</summary>

<div>

Regenerate the shared key used to sign webhook payloads for a specific subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription UUID |

**Returns:** `WebhookSubscriptionSharedKeyResponse|error`

**Sample code:**

```ballerina
WebhookSubscriptionSharedKeyResponse response = check pandadocClient->updateWebhookSubscriptionSharedKey("wh_sub_001");
```

**Sample response:**

```json
{
  "uuid": "wh_sub_001",
  "shared_key": "sk_live_abcdef1234567890"
}
```

</div>
</details>

#### Webhook Events

<details>
<summary>listWebhookEvents</summary>

<div>

Retrieve a paginated list of webhook events, with optional filters for event type, HTTP status code, and error state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListWebhookEventsQueries</code> | No | Optional filters for event type, HTTP status code, error, and pagination |

**Returns:** `WebhookEventPageResponse|error`

**Sample code:**

```ballerina
WebhookEventPageResponse response = check pandadocClient->listWebhookEvents();
```

**Sample response:**

```json
{
  "results": [
    {
      "uuid": "whe_001",
      "type": "document_state_changed",
      "created_at": "2024-01-15T11:05:00.000000Z",
      "http_status_code": 200,
      "error": null
    }
  ],
  "cursor": "next_page_cursor_token"
}
```

</div>
</details>

<details>
<summary>getWebhookEventDetails</summary>

<div>

Retrieve details of a specific webhook event by its UUID, including the payload that was delivered.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook event UUID |

**Returns:** `WebhookEventDetailsResponse|error`

**Sample code:**

```ballerina
WebhookEventDetailsResponse response = check pandadocClient->getWebhookEventDetails("whe_001");
```

**Sample response:**

```json
{
  "uuid": "whe_001",
  "type": "document_state_changed",
  "created_at": "2024-01-15T11:05:00.000000Z",
  "http_status_code": 200,
  "url": "https://example.com/webhooks/pandadoc",
  "payload": {
    "id": "msFYActMfJHqNTKH8YSe6F",
    "status": "document.sent"
  }
}
```

</div>
</details>

#### Notarization

<details>
<summary>listNotaries</summary>

<div>

Retrieve a list of available notaries, with optional filters for status and commission state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListNotariesQueries</code> | No | Optional filters for notary status and commission state |

**Returns:** `ListNotariesResponse|error`

**Sample code:**

```ballerina
ListNotariesResponse response = check pandadocClient->listNotaries();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "not_001",
      "first_name": "Robert",
      "last_name": "Notary",
      "status": "active",
      "commission_state": "CA"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listNotarizationRequests</summary>

<div>

Retrieve a paginated list of notarization requests in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListNotarizationRequestsQueries</code> | No | Optional filters for status, creator user ID, and document ID |

**Returns:** `ListNotarizationRequestsResponse|error`

**Sample code:**

```ballerina
ListNotarizationRequestsResponse response = check pandadocClient->listNotarizationRequests();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "nreq_001",
      "document_id": "msFYActMfJHqNTKH8YSe6F",
      "status": "pending",
      "date_created": "2024-01-15T10:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNotarizationRequest</summary>

<div>

Submit a new notarization request for a document, specifying invitees and the notary to use.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateNotarizationRequest</code> | Yes | Document, invitees, and notary details of the notarization request |

**Returns:** `CreateNotarizationResponse|error`

**Sample code:**

```ballerina
CreateNotarizationResponse response = check pandadocClient->createNotarizationRequest({
    documentId: "msFYActMfJHqNTKH8YSe6F",
    notaryId: "not_001",
    invitees: [
        {email: "signer@example.com", firstName: "John", lastName: "Smith"}
    ]
});
```

**Sample response:**

```json
{
  "id": "nreq_002",
  "document_id": "msFYActMfJHqNTKH8YSe6F",
  "status": "pending",
  "invitees": [
    {
      "id": "inv_001",
      "email": "signer@example.com",
      "notarization_link": "https://app.pandadoc.com/notarize/inv_001"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getNotarizationRequestDetails</summary>

<div>

Retrieve details of a specific notarization request by its session request ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sessionRequestId` | <code>string</code> | Yes | Notarization Request ID |

**Returns:** `NotarizationRequestDetailsResponse|error`

**Sample code:**

```ballerina
NotarizationRequestDetailsResponse response = check pandadocClient->getNotarizationRequestDetails("nreq_001");
```

**Sample response:**

```json
{
  "id": "nreq_001",
  "document_id": "msFYActMfJHqNTKH8YSe6F",
  "status": "completed",
  "date_created": "2024-01-15T10:00:00.000000Z",
  "date_modified": "2024-01-15T14:30:00.000000Z"
}
```

</div>
</details>

<details>
<summary>deleteNotarizationRequest</summary>

<div>

Delete a pending notarization request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sessionRequestId` | <code>string</code> | Yes | Notarization Request ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteNotarizationRequest("nreq_001");
```

</div>
</details>

#### Product Catalog

<details>
<summary>searchCatalogItems</summary>

<div>

Search the product catalog with optional filters for type, billing type, and excluded UUIDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>SearchCatalogItemsQueries</code> | No | Optional filters including search term, item types, billing types, and excluded UUIDs |

**Returns:** `ListCatalogItemsSearchResponse|error`

**Sample code:**

```ballerina
ListCatalogItemsSearchResponse response = check pandadocClient->searchCatalogItems();
```

**Sample response:**

```json
{
  "results": [
    {
      "uuid": "cat_item_001",
      "name": "Professional Services",
      "price": "150.00",
      "currency": "USD",
      "billing_frequency": "one_time"
    }
  ],
  "total": 1
}
```

</div>
</details>

<details>
<summary>createCatalogItem</summary>

<div>

Add a new item to the product catalog.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProductCatalogItemRequest</code> | Yes | Catalog item details to create |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
ProductCatalogItemResponse response = check pandadocClient->createCatalogItem({
    name: "Consulting Hour",
    price: "200.00",
    currency: "USD"
});
```

**Sample response:**

```json
{
  "uuid": "cat_item_002",
  "name": "Consulting Hour",
  "price": "200.00",
  "currency": "USD",
  "date_created": "2024-01-15T18:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getCatalogItem</summary>

<div>

Retrieve details of a specific product catalog item by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
ProductCatalogItemResponse response = check pandadocClient->getCatalogItem("cat_item_001");
```

**Sample response:**

```json
{
  "uuid": "cat_item_001",
  "name": "Professional Services",
  "price": "150.00",
  "currency": "USD",
  "date_created": "2023-11-01T09:00:00.000000Z",
  "date_modified": "2024-01-10T12:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>deleteCatalogItem</summary>

<div>

Remove an item from the product catalog.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteCatalogItem("cat_item_001");
```

</div>
</details>

<details>
<summary>updateCatalogItem</summary>

<div>

Update fields of an existing product catalog item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID |
| `payload` | <code>ProductCatalogItemPatchRequest</code> | Yes | Catalog item fields to update |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
ProductCatalogItemResponse response = check pandadocClient->updateCatalogItem("cat_item_001", {
    price: "175.00"
});
```

**Sample response:**

```json
{
  "uuid": "cat_item_001",
  "name": "Professional Services",
  "price": "175.00",
  "currency": "USD",
  "date_modified": "2024-01-15T18:30:00.000000Z"
}
```

</div>
</details>

#### Quotes

<details>
<summary>updateQuote</summary>

<div>

Replace the content of a specific quote on a document with new pricing data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `quoteId` | <code>string</code> | Yes | Quote ID |
| `payload` | <code>QuoteUpdateRequest</code> | Yes | Quote data to update on the document |

**Returns:** `QuoteResponse|error`

**Sample code:**

```ballerina
QuoteResponse response = check pandadocClient->updateQuote("msFYActMfJHqNTKH8YSe6F", "quote_001", {
    sections: [{
        title: "Services",
        rows: [{options: {qty: 5, unitPrice: "200.00"}}]
    }]
});
```

**Sample response:**

```json
{
  "id": "quote_001",
  "document_id": "msFYActMfJHqNTKH8YSe6F",
  "status": "pending",
  "grand_total": "1000.00",
  "currency": "USD"
}
```

</div>
</details>

<details>
<summary>updateQuotesBatch</summary>

<div>

Update multiple quotes on a document in a single batch request. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `payload` | <code>QuotesBatchUpdateRequest</code> | Yes | List of quote updates to apply in a single batch |

**Returns:** `QuotesBatchUpdateResponse|error`

**Sample code:**

```ballerina
QuotesBatchUpdateResponse response = check pandadocClient->updateQuotesBatch("msFYActMfJHqNTKH8YSe6F", {
    quotes: [
        {id: "quote_001", sections: [{title: "Services"}]},
        {id: "quote_002", sections: [{title: "Support"}]}
    ]
});
```

**Sample response:**

```json
{
  "results": [
    {"id": "quote_001", "status": "success"},
    {"id": "quote_002", "status": "success"}
  ]
}
```

</div>
</details>

#### Workspaces

<details>
<summary>listWorkspaces</summary>

<div>

Retrieve a paginated list of workspaces accessible to the current account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListWorkspacesQueries</code> | No | Optional pagination parameters |

**Returns:** `ListWorkspacesResponse|error`

**Sample code:**

```ballerina
ListWorkspacesResponse response = check pandadocClient->listWorkspaces();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "ws_main",
      "name": "Main Workspace",
      "date_created": "2022-01-01T00:00:00.000000Z",
      "is_current": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWorkspace</summary>

<div>

Create a new workspace within the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateWorkspaceRequest</code> | Yes | Name and settings of the workspace to create |

**Returns:** `CreateWorkspaceResponse|error`

**Sample code:**

```ballerina
CreateWorkspaceResponse response = check pandadocClient->createWorkspace({
    name: "APAC Sales"
});
```

**Sample response:**

```json
{
  "id": "ws_apac",
  "name": "APAC Sales",
  "date_created": "2024-01-15T19:00:00.000000Z"
}
```

</div>
</details>

<details>
<summary>deactivateWorkspace</summary>

<div>

Deactivate a workspace, preventing further use while retaining its data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | ID of the workspace to deactivate |
| `payload` | <code>record &#123;&#125;</code> | Yes | Options for deactivating the workspace |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} response = check pandadocClient->deactivateWorkspace("ws_apac", {});
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>updateWorkspace</summary>

<div>

Update the name or settings of an existing workspace. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |
| `payload` | <code>UpdateWorkspaceRequest</code> | Yes | Workspace fields to update |

**Returns:** `UpdateWorkspaceResponse|error`

**Sample code:**

```ballerina
UpdateWorkspaceResponse response = check pandadocClient->updateWorkspace("ws_apac", {
    name: "APAC & ANZ Sales"
});
```

**Sample response:**

```json
{
  "id": "ws_apac",
  "name": "APAC & ANZ Sales",
  "date_modified": "2024-01-15T19:30:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getWorkspacePrivacySettings</summary>

<div>

Retrieve the AI privacy settings for a specific workspace. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |

**Returns:** `PrivacySettings|error`

**Sample code:**

```ballerina
PrivacySettings settings = check pandadocClient->getWorkspacePrivacySettings("ws_main");
```

**Sample response:**

```json
{
  "ai_enabled": true,
  "data_sharing_enabled": false
}
```

</div>
</details>

<details>
<summary>updateWorkspacePrivacySettings</summary>

<div>

Update the AI privacy settings for a specific workspace. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |
| `payload` | <code>UpdatePrivacySettings</code> | Yes | AI privacy settings to change. Omit fields to leave them unchanged |

**Returns:** `PrivacySettings|error`

**Sample code:**

```ballerina
PrivacySettings settings = check pandadocClient->updateWorkspacePrivacySettings("ws_main", {
    aiEnabled: false
});
```

**Sample response:**

```json
{
  "ai_enabled": false,
  "data_sharing_enabled": false
}
```

</div>
</details>

#### Users

<details>
<summary>listUsers</summary>

<div>

Retrieve a paginated list of users in the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListUsersQueries</code> | No | Optional search and pagination parameters |

**Returns:** `ListUsersResponse|error`

**Sample code:**

```ballerina
ListUsersResponse response = check pandadocClient->listUsers();
```

**Sample response:**

```json
{
  "results": [
    {
      "user_id": "usr_12345",
      "email": "admin@example.com",
      "first_name": "Jane",
      "last_name": "Doe",
      "is_active": true,
      "license": "regular"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUser</summary>

<div>

Create a new user and optionally add them to a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateUserRequest</code> | Yes | User and workspace details used to create the user |
| `queries` | <code>CreateUserQueries</code> | No | Optional query parameters |

**Returns:** `CreateUserResponse|error`

**Sample code:**

```ballerina
CreateUserResponse response = check pandadocClient->createUser({
    email: "newuser@example.com",
    firstName: "Tom",
    lastName: "Harris",
    workspaceId: "ws_main"
});
```

**Sample response:**

```json
{
  "user_id": "usr_new001",
  "email": "newuser@example.com",
  "first_name": "Tom",
  "last_name": "Harris",
  "is_active": true
}
```

</div>
</details>

<details>
<summary>getUserDetails</summary>

<div>

Retrieve details of a specific user by their user ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | A unique identifier of the user |

**Returns:** `GetUserResponse|error`

**Sample code:**

```ballerina
GetUserResponse response = check pandadocClient->getUserDetails("usr_12345");
```

**Sample response:**

```json
{
  "user_id": "usr_12345",
  "email": "admin@example.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "is_active": true,
  "license": "regular"
}
```

</div>
</details>

#### Workspace Members

<details>
<summary>addMember</summary>

<div>

Add an existing user to a workspace with a specified role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | ID of the workspace to add the member to |
| `payload` | <code>AddMemberRequest</code> | Yes | User and role to add to the workspace |
| `queries` | <code>AddMemberQueries</code> | No | Optional query parameters |

**Returns:** `AddMemberResponse|error`

**Sample code:**

```ballerina
AddMemberResponse response = check pandadocClient->addMember("ws_main", {
    userId: "usr_new001",
    role: "regular"
});
```

**Sample response:**

```json
{
  "membership_id": "mem_new001",
  "user_id": "usr_new001",
  "workspace_id": "ws_main",
  "role": "regular",
  "is_active": true
}
```

</div>
</details>

<details>
<summary>removeMember</summary>

<div>

Remove a member from a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |
| `memberId` | <code>string</code> | Yes | Member ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->removeMember("ws_main", "mem_new001");
```

</div>
</details>

<details>
<summary>changeMemberRole</summary>

<div>

Change the role of a member within a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |
| `memberId` | <code>string</code> | Yes | Member ID |
| `payload` | <code>UpdateMemberRoleRequest</code> | Yes | New role to assign to the workspace member |

**Returns:** `UpdateMemberRoleResponse|error`

**Sample code:**

```ballerina
UpdateMemberRoleResponse response = check pandadocClient->changeMemberRole("ws_main", "mem_abc", {
    role: "manager"
});
```

**Sample response:**

```json
{
  "membership_id": "mem_abc",
  "workspace_id": "ws_main",
  "role": "manager"
}
```

</div>
</details>

#### API Keys

<details>
<summary>createApiKey</summary>

<div>

Create a new API key for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace ID |
| `payload` | <code>CreateApiKeyRequest</code> | Yes | Name and options of the API key to create |

**Returns:** `CreateApiKeyResponse|error`

**Sample code:**

```ballerina
CreateApiKeyResponse response = check pandadocClient->createApiKey("ws_main", {
    name: "Integration Key"
});
```

**Sample response:**

```json
{
  "id": "key_001",
  "name": "Integration Key",
  "api_key": "API-Key abc123def456...",
  "date_created": "2024-01-15T20:00:00.000000Z"
}
```

</div>
</details>

#### SMS Opt-outs

<details>
<summary>listRecentSmsOptOuts</summary>

<div>

Retrieve a list of phone numbers and their current SMS opt-out statuses with the timestamp of the most recent change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListRecentSmsOptOutsQueries</code> | No | Optional pagination parameters |

**Returns:** `ListSmsOptOutChangelogResponse|error`

**Sample code:**

```ballerina
ListSmsOptOutChangelogResponse response = check pandadocClient->listRecentSmsOptOuts();
```

**Sample response:**

```json
{
  "results": [
    {
      "phone_number": "+1-555-0100",
      "opted_out": true,
      "changed_at": "2024-01-10T08:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

#### API Logs

<details>
<summary>listLogsV2</summary>

<div>

Retrieve a paginated list of API request log entries (v2), with optional filters for status codes and HTTP methods.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListLogsV2Queries</code> | No | Optional filters for statuses, methods, date range, and pagination |

**Returns:** `APILogListResponse|error`

**Sample code:**

```ballerina
APILogListResponse response = check pandadocClient->listLogsV2();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "log_001",
      "method": "POST",
      "url": "/public/v1/documents",
      "status": 200,
      "date_created": "2024-01-15T10:30:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLogDetailsV2</summary>

<div>

Retrieve full details of a specific API log event (v2), including request and response payloads.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Log event ID |

**Returns:** `APILogDetailsResponse|error`

**Sample code:**

```ballerina
APILogDetailsResponse response = check pandadocClient->getLogDetailsV2("log_001");
```

**Sample response:**

```json
{
  "id": "log_001",
  "method": "POST",
  "url": "/public/v1/documents",
  "status": 200,
  "date_created": "2024-01-15T10:30:00.000000Z",
  "request_body": "{\"name\":\"Service Agreement\"}",
  "response_body": "{\"id\":\"msFYActMfJHqNTKH8YSe6F\"}"
}
```

</div>
</details>

<details>
<summary>listLogs (deprecated)</summary>

<div>

> **Deprecated.** Use `listLogsV2` instead.

Retrieve a paginated list of API request log entries (v1).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>ListLogsQueries</code> | No | Optional filters for statuses, methods, date range, and pagination |

**Returns:** `APILogListResponse|error`

**Sample code:**

```ballerina
APILogListResponse response = check pandadocClient->listLogs();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "log_001",
      "method": "GET",
      "url": "/public/v1/documents",
      "status": 200,
      "date_created": "2024-01-14T09:00:00.000000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLogDetails (deprecated)</summary>

<div>

> **Deprecated.** Use `getLogDetailsV2` instead.

Retrieve details of a specific API log event (v1).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Log event ID |

**Returns:** `APILogDetailsResponse|error`

**Sample code:**

```ballerina
APILogDetailsResponse response = check pandadocClient->getLogDetails("log_001");
```

**Sample response:**

```json
{
  "id": "log_001",
  "method": "GET",
  "url": "/public/v1/documents",
  "status": 200,
  "date_created": "2024-01-14T09:00:00.000000Z",
  "request_body": "",
  "response_body": "{\"results\":[]}"
}
```

</div>
</details>

#### Document Export (Beta)

<details>
<summary>createExportDocxTask</summary>

<div>

Create an asynchronous task to export a document as a DOCX file. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |

**Returns:** `DocumentDocxExport|error`

**Sample code:**

```ballerina
DocumentDocxExport response = check pandadocClient->createExportDocxTask("msFYActMfJHqNTKH8YSe6F");
```

**Sample response:**

```json
{
  "id": "export_task_001",
  "document_id": "msFYActMfJHqNTKH8YSe6F",
  "status": "pending",
  "date_created": "2024-01-15T20:30:00.000000Z"
}
```

</div>
</details>

<details>
<summary>getDocxExportTask</summary>

<div>

Poll the status of a DOCX export task and retrieve the download URL when it is complete. *(Beta)*

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID |
| `taskId` | <code>string</code> | Yes | Export task ID |

**Returns:** `DocxExportTaskResponse|error`

**Sample code:**

```ballerina
DocxExportTaskResponse response = check pandadocClient->getDocxExportTask(
    "msFYActMfJHqNTKH8YSe6F",
    "export_task_001"
);
```

**Sample response:**

```json
{
  "id": "export_task_001",
  "document_id": "msFYActMfJHqNTKH8YSe6F",
  "status": "completed",
  "download_url": "https://storage.pandadoc.com/exports/export_task_001.docx",
  "date_created": "2024-01-15T20:30:00.000000Z",
  "date_modified": "2024-01-15T20:30:45.000000Z"
}
```

</div>
</details>
