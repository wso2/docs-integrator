---
connector: true
connector_name: "pandadoc"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The PandaDoc connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Create, send, e-sign and track documents, and manage templates, content library items, folders, contacts, recipients, webhooks, the product catalog, quotes and workspace administration in PandaDoc. |

---

## Client

The `Client` connects to the PandaDoc Public API (`https://api.pandadoc.com`). It exposes 126 operations.

### Configuration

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
import ballerinax/pandadoc;

configurable string apiKey = ?;

final pandadoc:Client pandadocClient = check new ({auth: {authorization: "API-Key " + apiKey}});
```

### Operations

#### OAuth

<details>
<summary>createAccessToken</summary>

<div>

Create/Refresh Access Token.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccessTokenRequest</code> | Yes | Grant type and credentials used to create or refresh an access token. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OAuth2AccessTokenResponse|error`

**Sample code:**

```ballerina
pandadoc:OAuth2AccessTokenResponse result = check pandadocClient->createAccessToken({
    code: "200",
    clientSecret: "string",
    clientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "access_token": "string",
  "refresh_token": "string",
  "scope": "string",
  "token_type": "string",
  "expires_in": 100.00
}
```

</div>
</details>

#### Documents

<details>
<summary>listDocuments</summary>

<div>

List Documents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `metadata` | <code>string[]</code> | No | Filters documents by metadata. Pass metadata in the format of `metadata_{metadata-key}={metadata-value}` such as `metadata_opportunity_id=2181432`. The `metadata_` prefix is always required. |
| `modifiedTo` | <code>string</code> | No | Limits results to the documents with the `date_modified` less than this value. |
| `statusNe` | <code>DocumentStatusRequestEnum</code> | No | Exludes documents with this status. * 0: document.draft * 1: document.sent * 2: document.completed * 3: document.uploaded * 4: document.error * 5: document.viewed * 6: document.waiting_approval * 7: document.approved * 8: document.rejected * 9: document.waiting_pay * 10: document.paid * 11: document.voided * 12: document.declined * 13: document.external_review * 14: document.scheduled. |
| `membershipId` | <code>string</code> | No | Filter documents by the owner's 'membership_id'. |
| `formId` | <code>string</code> | No | Filters by parent form. This parameter can't be used with template_id. |
| `count` | <code>int</code> | No | Limits the size of the response. Default is 50 documents, maximum is 100 documents. |
| `modifiedFrom` | <code>string</code> | No | Limits results to the documents with the `date_modified` greater than or equal to this value. |
| `contactId` | <code>string</code> | No | Filters by recipient or approver with this 'contact_id'. |
| `createdTo` | <code>string</code> | No | Limits results to the documents with the `date_created` less than this value. |
| `completedFrom` | <code>string</code> | No | Limits results to the documents with the `date_completed` greater than or equal to this value. |
| `q` | <code>string</code> | No | Filters documents by name or reference number (stored on the template level). |
| `deleted` | <code>boolean</code> | No | Returns only the deleted documents. |
| `folderUuid` | <code>string</code> | No | Filters by the folder where the documents are stored. |
| `orderBy` | <code>DocumentOrderingFieldsEnum</code> | No | Defines the sorting of the result. Use `date_created` for ASC and `-date_created` for DESC sorting. |
| `completedTo` | <code>string</code> | No | Limits results to the documents with the `date_completed` less than this value. |
| `templateId` | <code>string</code> | No | Filters by parent template. This Parameter can't be used with form_id. |
| `page` | <code>int</code> | No | Paginates the search result. Increase value to get the next page of results. |
| `id` | <code>string</code> | No | Searches for document by it's id. |
| `tag` | <code>string</code> | No | Filters documents by tag. |
| `createdFrom` | <code>string</code> | No | Limits results to the documents with the `date_created` greater than or equal to this value. |
| `status` | <code>DocumentStatusRequestEnum</code> | No | Filters documents by the status. * 0: document.draft * 1: document.sent * 2: document.completed * 3: document.uploaded * 4: document.error * 5: document.viewed * 6: document.waiting_approval * 7: document.approved * 8: document.rejected * 9: document.waiting_pay * 10: document.paid * 11: document.voided * 12: document.declined * 13: document.external_review * 14: document.scheduled. |

**Returns:** `DocumentListResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentListResponse result = check pandadocClient->listDocuments();
```

**Sample response:**

```json
{
  "results": [
    {
      "date_sent": "2026-01-15T00:00:00",
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocument</summary>

<div>

Create Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentCreateRequest</code> | Yes | Document details, recipients, and content used to create a document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `editorVer` | <code>string</code> | No | Set this parameter as `ev1` if you want to create a document from PDF with Classic Editor when both editors are enabled for the workspace # Deprecated. |
| `useFormFieldProperties` | <code>string</code> | No | Set this parameter as `yes` or `1` or `true` (only when upload pdf with form fields) if you want to respect form fields properties, like `required`. |

**Returns:** `DocumentCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentCreateResponse result = check pandadocClient->createDocument({
    templateUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    recipients: [{}],
    images: [{
        urls: ["string"],
        name: "Sample name"
    }]
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "links": [
    {
      "rel": "string",
      "href": "string",
      "type": "string"
    }
  ],
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiration_date": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>bulkDeleteDocuments</summary>

<div>

Delete documents (bulk).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BulkDeleteDocumentsRequest</code> | Yes | List of document IDs to delete in bulk. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BulkDeleteDocumentsResponse|error`

**Sample code:**

```ballerina
pandadoc:BulkDeleteDocumentsResponse result = check pandadocClient->bulkDeleteDocuments([{
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}]);
```

**Sample response:**

```json
{
  "id": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentFromUpload</summary>

<div>

Create Document from File Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateDocumentFromUploadRequest</code> | Yes | Uploaded file and document creation parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `editorVer` | <code>string</code> | No | Set this parameter as `ev1` if you want to create a document from PDF with Classic Editor when both editors are enabled for the workspace # Deprecated. |
| `useFormFieldProperties` | <code>string</code> | No | Set this parameter as `yes` or `1` or `true` (only when upload pdf with form fields) if you want to respect form fields properties, like `required`. |

**Returns:** `DocumentCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentCreateResponse result = check pandadocClient->createDocumentFromUpload({
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    data: {
        name: "Sample name",
        editable: false,
        folderUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "links": [
    {
      "rel": "string",
      "href": "string",
      "type": "string"
    }
  ],
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiration_date": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>getDocumentStatus</summary>

<div>

Document Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentStatusResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentStatusResponse result = check pandadocClient->getDocumentStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "date_completed": "2026-01-15T00:00:00",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiration_date": "2026-01-15T00:00:00"
}
```

</div>
</details>

<details>
<summary>deleteDocument</summary>

<div>

Delete Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateDocument</summary>

<div>

Update Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>DocumentUpdateRequest</code> | Yes | Document fields to update, such as recipients, tokens, and metadata. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    tables: [{
        data: {
            sections: [{
                header: [{
                    text: "string"
                }],
                rows: [[{
                    text: "string"
                }]]
            }]
        },
        name: "Sample name"
    }],
    images: [{
        urls: ["string"],
        name: "Sample name"
    }],
    texts: [{
        data: "string",
        name: "Sample name"
    }],
    recipients: [{
        phone: "string",
        lastName: "Sample name",
        firstName: "Sample name"
    }]
});
```

</div>
</details>

<details>
<summary>getDocumentAutoReminderSettings</summary>

<div>

Document Auto Reminder Settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AutoReminders|error`

**Sample code:**

```ballerina
pandadoc:AutoReminders result = check pandadocClient->getDocumentAutoReminderSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "enabled": false,
  "initial_delay_days": 1,
  "recurrence_frequency_days": 1,
  "delivery_method": "email",
  "is_recurring": false
}
```

</div>
</details>

<details>
<summary>updateDocumentAutoReminderSettings</summary>

<div>

Update Document Auto Reminder Settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document. |
| `payload` | <code>UpdateDocumentAutoRemindersRequest</code> | Yes | Auto reminder settings to apply to the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateDocumentAutoRemindersResponse|error`

**Sample code:**

```ballerina
pandadoc:UpdateDocumentAutoRemindersResponse result = check pandadocClient->updateDocumentAutoReminderSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    enabled: false,
    initialDelayDays: 1,
    recurrenceFrequencyDays: 1,
    deliveryMethod: "email"
});
```

**Sample response:**

```json
{
  "enabled": false,
  "initial_delay_days": 1,
  "recurrence_frequency_days": 1,
  "delivery_method": "email",
  "is_recurring": false
}
```

</div>
</details>

<details>
<summary>getDocumentAutoReminderStatus</summary>

<div>

Document Auto Reminder Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentAutoRemindersResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentAutoRemindersResponse result = check pandadocClient->getDocumentAutoReminderStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "reminders": [
    {
      "recipient_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "sent"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDocumentESignDisclosure</summary>

<div>

Document eSign disclosure.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentESignDisclosure|error`

**Sample code:**

```ballerina
pandadoc:DocumentESignDisclosure result = check pandadocClient->getDocumentESignDisclosure("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "result": {
    "is_enabled": false,
    "esign_disclosure_text": "string",
    "company_name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>changeDocumentStatus</summary>

<div>

Document Status Change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `payload` | <code>DocumentStatusChangeRequest</code> | Yes | New status to set on the document and optional notification settings. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->changeDocumentStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    status: 2,
    note: "string",
    notifyRecipients: false
});
```

</div>
</details>

<details>
<summary>changeDocumentStatusWithUpload</summary>

<div>

Document Status Change with Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `payload` | <code>ChangeDocumentStatusWithUploadRequest</code> | Yes | Uploaded file and the new document status parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->changeDocumentStatusWithUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    data: {
        status: 2,
        note: "string",
        notifyRecipients: false
    }
});
```

</div>
</details>

<details>
<summary>revertDocumentToDraft</summary>

<div>

Move Document to Draft.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentRevertToDraftResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentRevertToDraftResponse result = check pandadocClient->revertDocumentToDraft("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "expiration_date": "2026-01-15T00:00:00",
  "version": "string"
}
```

</div>
</details>

<details>
<summary>getDocumentDetails</summary>

<div>

Document Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentDetailsResponse result = check pandadocClient->getDocumentDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "template": {
    "name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "ref_number": "INV-0001",
  "expiration_date": "2026-01-15T00:00:00",
  "autonumbering_sequence_name_prefix": "string",
  "tables": [
    {
      "name": "Sample name"
    }
  ],
  "sent_by": {
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "avatar": "string"
  }
}
```

</div>
</details>

<details>
<summary>sendDocument</summary>

<div>

Send Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>DocumentSendRequest</code> | Yes | Message, subject, and delivery options used to send the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentSendResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentSendResponse result = check pandadocClient->sendDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    silent: false,
    replyTo: "string",
    sender: {
        membershipId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        email: "user@example.com"
    },
    subject: "string"
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "recipients": [
    {
      "recipient_type": "signer",
      "phone": "string",
      "last_name": "Sample name"
    }
  ],
  "name": "Sample name",
  "date_completed": "2026-01-15T00:00:00",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>createDocumentEditingSession</summary>

<div>

Create Document Editing Session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>EditingSessionRequest</code> | Yes | Recipient and lifetime options for the document editing session. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentEditingSessionResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentEditingSessionResponse result = check pandadocClient->createDocumentEditingSession("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    email: "user@example.com",
    lifetime: 1
});
```

**Sample response:**

```json
{
  "expires_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "key": "string",
  "token": "string",
  "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>createDocumentLink</summary>

<div>

Create Document Session for Embedded Sign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>DocumentCreateLinkRequest</code> | Yes | Recipient and lifetime options for the embedded signing session. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentCreateLinkResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentCreateLinkResponse result = check pandadocClient->createDocumentLink("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    recipient: "string",
    lifetime: 100.00
});
```

**Sample response:**

```json
{
  "expires_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>downloadDocument</summary>

<div>

Document Download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `watermarkOpacity` | <code>float</code> | No | In range 0.0-1.0. |
| `watermarkColor` | <code>string</code> | No | HEX code (for example `#FF5733`). |
| `watermarkFontSize` | <code>int</code> | No | Font size of the watermark. |
| `separateFiles` | <code>boolean</code> | No | Download document bundle as a zip-archive of separate PDFs (1 file per section). Defaults to `false`. |
| `watermarkText` | <code>string</code> | No | Specify watermark text. |

**Returns:** `http:Response|error?`

**Sample code:**

```ballerina
http:Response? result = check pandadocClient->downloadDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `http:Response?`.

</div>
</details>

<details>
<summary>downloadProtectedDocument</summary>

<div>

Download Completed Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `separateFiles` | <code>boolean</code> | No | Download document bundle as a zip-archive of separate PDFs (1 file per section). Defaults to `false`. |

**Returns:** `http:Response|error?`

**Sample code:**

```ballerina
http:Response? result = check pandadocClient->downloadProtectedDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `http:Response?`.

</div>
</details>

<details>
<summary>listDocumentsByLinkedObject</summary>

<div>

List Documents by Linked Object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `entityType` | <code>string</code> | Yes | See the available entity types: https://developers.pandadoc.com/reference/link-service#examples-of-the-most-popular-crms. |
| `provider` | <code>string</code> | Yes | See the available providers: https://developers.pandadoc.com/reference/link-service#examples-of-the-most-popular-crms. |
| `orderBy` | <code>string</code> | No | Field to sort the results by. Prefix with `-` for descending order. Defaults to `"-date_created"`. |
| `entityId` | <code>string</code> | Yes | You can get entity id from your integration, for example, from a url of a HubSpot deal. |
| `ownerIds` | <code>string[]</code> | No | Return only documents owned by these users. Defaults to `["[]"]`. |

**Returns:** `ListDocumentsByLinkedObjectsResponse|error`

**Sample code:**

```ballerina
pandadoc:ListDocumentsByLinkedObjectsResponse result = check pandadocClient->listDocumentsByLinkedObject(entityType = "string", provider = "string", entityId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `ListDocumentsByLinkedObjectsResponse`.

</div>
</details>

<details>
<summary>listLinkedObjects</summary>

<div>

List Linked Objects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LinkedObjectListResponse|error`

**Sample code:**

```ballerina
pandadoc:LinkedObjectListResponse result = check pandadocClient->listLinkedObjects("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "linked_objects": [
    {
      "entity_type": "string",
      "provider": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createLinkedObject</summary>

<div>

Create Linked Object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `payload` | <code>LinkedObjectCreateRequest</code> | Yes | Provider and entity details of the object to link to the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `LinkedObjectCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:LinkedObjectCreateResponse result = check pandadocClient->createLinkedObject("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    entityType: "string",
    provider: "string",
    entityId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "entity_type": "string",
  "provider": "string",
  "children": [
    {
      "entity_type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "entity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "entity_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteLinkedObject</summary>

<div>

Delete Linked Object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `linkedObjectId` | <code>string</code> | Yes | Specify linked object ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteLinkedObject("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listDocumentAttachments</summary>

<div>

List Document Attachments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentAttachmentResponse[]|error`

**Sample code:**

```ballerina
pandadoc:DocumentAttachmentResponse[] result = check pandadocClient->listDocumentAttachments("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `DocumentAttachmentResponse[]`.

</div>
</details>

<details>
<summary>createDocumentAttachment</summary>

<div>

Create Document Attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `payload` | <code>DocumentAttachmentRequest</code> | Yes | Source URL and name of the attachment to add to the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentAttachmentResponse result = check pandadocClient->createDocumentAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'source: "string",
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_by": {
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "avatar": "string"
  }
}
```

</div>
</details>

<details>
<summary>createDocumentAttachmentFromFileUpload</summary>

<div>

Create Document Attachment From Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `payload` | <code>DocumentAttachmentCreateFromFile</code> | Yes | Uploads attachment to document by using Multipart Form Data. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentAttachmentResponse result = check pandadocClient->createDocumentAttachmentFromFileUpload("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_by": {
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "avatar": "string"
  }
}
```

</div>
</details>

<details>
<summary>getDocumentAttachmentDetails</summary>

<div>

Document Attachment Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentAttachmentResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentAttachmentResponse result = check pandadocClient->getDocumentAttachmentDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_by": {
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "avatar": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteDocumentAttachment</summary>

<div>

Delete Document Attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocumentAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>downloadDocumentAttachment</summary>

<div>

Download Document Attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `attachmentId` | <code>string</code> | Yes | Attachment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check pandadocClient->downloadDocumentAttachment("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>listDocumentFields</summary>

<div>

List Document Fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ListDocumentFieldsResponse|error`

**Sample code:**

```ballerina
pandadoc:ListDocumentFieldsResponse result = check pandadocClient->listDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "fields": [
    {
      "field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "layout": {
        "style": {
          "width": 1,
          "height": 1
        },
        "page": 1,
        "position": {
          "offset_x": 100.00,
          "offset_y": 100.00,
          "anchor_point": "topleft"
        }
      },
      "section_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentFields</summary>

<div>

Create Document Fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `payload` | <code>CreateDocumentFieldsRequest</code> | Yes | Fields to create on the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateDocumentFieldsResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateDocumentFieldsResponse result = check pandadocClient->createDocumentFields("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    fields: [{
        layout: {
            style: {
                width: 1,
                height: 1
            },
            page: 1,
            position: {
                offsetX: 100.00,
                offsetY: 100.00,
                anchorPoint: "topleft"
            }
        },
        'type: "checkbox",
        fieldId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "fields": [
    {
      "field_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "layout": {
        "style": {
          "width": 1,
          "height": 1
        },
        "page": 1,
        "position": {
          "offset_x": 100.00,
          "offset_y": 100.00,
          "anchor_point": "topleft"
        }
      },
      "section_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateDocumentFieldsAssignment</summary>

<div>

Update Document Fields Assignment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `payload` | <code>UpdateDocumentFieldsAssignmentRequest</code> | Yes | A list of field assignment operations to apply to the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateDocumentFieldsAssignment("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    fields: [{
        fieldId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        assignedTo: "string"
    }]
});
```

</div>
</details>

<details>
<summary>listDocumentAuditTrail</summary>

<div>

List Document Audit Trail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Unique identifier of the document to retrieve the audit trail for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `offset` | <code>int</code> | No | Number of items to skip before starting to collect the result set. Defaults to `0`. |
| `'limit` | <code>int</code> | No | Maximum number of items to return. Defaults to `20`. |

**Returns:** `DocumentAuditTrailResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentAuditTrailResponse result = check pandadocClient->listDocumentAuditTrail("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "count": 1,
  "results": [
    {
      "reason": "string",
      "date_created": "2026-01-15T00:00:00",
      "action": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDocumentSettings</summary>

<div>

Get document settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Unique identifier of the document to retrieve settings for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentSettingsResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentSettingsResponse result = check pandadocClient->getDocumentSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "language": "en-US",
  "qualified_electronic_signature": false,
  "expires_in": 1,
  "suggest_edits": false
}
```

</div>
</details>

<details>
<summary>updateDocumentSettings</summary>

<div>

Update document settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Unique identifier of the document to update settings for. |
| `payload` | <code>UpdateDocumentSettingsRequest</code> | Yes | Document settings to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentSettingsResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentSettingsResponse result = check pandadocClient->updateDocumentSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    language: "en-US",
    qualifiedElectronicSignature: false,
    expiresIn: 1,
    suggestEdits: false
});
```

**Sample response:**

```json
{
  "language": "en-US",
  "qualified_electronic_signature": false,
  "expires_in": 1,
  "suggest_edits": false
}
```

</div>
</details>

<details>
<summary>transferDocumentOwnership</summary>

<div>

Update document ownership.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `payload` | <code>DocumentTransferOwnershipRequest</code> | Yes | New owner of the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->transferDocumentOwnership("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    silent: false,
    membershipId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

</div>
</details>

<details>
<summary>transferAllDocumentsOwnership</summary>

<div>

Transfer all documents ownership.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentTransferAllOwnershipRequest</code> | Yes | Current and new owners for transferring all documents. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->transferAllDocumentsOwnership({
    silent: false,
    fromMembershipId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    toMembershipId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

</div>
</details>

<details>
<summary>moveDocumentToFolder</summary>

<div>

Document move to folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document ID. |
| `folderId` | <code>string</code> | Yes | Specify folder ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->moveDocumentToFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>appendContentLibraryItemToDocument</summary>

<div>

Append Content Library Item to a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Specify document id. |
| `payload` | <code>AppendCLIDataRequest</code> | Yes | Content library item to append to the document and its variables. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `AppendCLIDataResponse|error`

**Sample code:**

```ballerina
pandadoc:AppendCLIDataResponse result = check pandadocClient->appendContentLibraryItemToDocument("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    cli: {
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
});
```

**Sample response:**

```json
{
  "cli": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

</div>
</details>

<details>
<summary>addDocumentRecipient</summary>

<div>

Add Document Recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `payload` | <code>DocumentRecipientCreateRequest</code> | Yes | Details of the recipient to add to the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentRecipientResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentRecipientResponse result = check pandadocClient->addDocumentRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    kind: "contact",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "recipient_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteDocumentRecipient</summary>

<div>

Delete Document Recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `recipientId` | <code>string</code> | Yes | Recipient UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteDocumentRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>editDocumentRecipient</summary>

<div>

Update Document Recipient.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `recipientId` | <code>string</code> | Yes | Recipient UUID. |
| `payload` | <code>EditDocumentRecipientBody</code> | Yes | Recipient details to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->editDocumentRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", <pandadoc:DocumentRecipientEditRequest>{firstName: "Jane", lastName: "Doe", email: "jane.doe@example.com"});
```

</div>
</details>

<details>
<summary>reassignDocumentRecipient</summary>

<div>

Change Signer (Reassign Document Recipient).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Document UUID. |
| `recipientId` | <code>string</code> | Yes | Recipient UUID. |
| `payload` | <code>DocumentRecipientCreateRequest</code> | Yes | Replacement recipient details for the reassignment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentRecipientResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentRecipientResponse result = check pandadocClient->reassignDocumentRecipient("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    kind: "contact",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "recipient_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>createManualReminder</summary>

<div>

Send Manual Reminder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | The UUID of the document. |
| `payload` | <code>DocumentSendManualReminderRequest</code> | Yes | Recipients and customization options for the manual reminder. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentSendManualReminder200Response|error`

**Sample code:**

```ballerina
pandadoc:DocumentSendManualReminder200Response result = check pandadocClient->createManualReminder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    reminders: [{
        recipientId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "result": [
    {
      "recipient_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listSections</summary>

<div>

List Document Sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UploadSectionListResponse|error`

**Sample code:**

```ballerina
pandadoc:UploadSectionListResponse result = check pandadocClient->listSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "results": [
    {
      "name": "Sample name",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>uploadSection</summary>

<div>

Create Document Section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>UploadSectionRequestBody</code> | Yes | Template or file source and options for the new document section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `mergeFieldScope` | <code>"document"&#124;"upload"</code> | No | Determines how the fields are mapped when creating a section. * document: Default value. The fields of the entire document are updated. * upload: Only the fields from the created section are updated. The merge field is appended with the upload ID. |

**Returns:** `UploadSectionResponse|error`

**Sample code:**

```ballerina
pandadoc:UploadSectionResponse result = check pandadocClient->uploadSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    templateUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    recipients: [{}],
    pricingTables: [{
        name: "Sample name",
        sections: [{
            default: false,
            title: "string"
        }]
    }]
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "date_completed": "2026-01-15T00:00:00",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "document_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>uploadSectionFromFile</summary>

<div>

Create Document Section from File Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>UploadSectionWithUploadRequest</code> | Yes | Uploaded file and options for the new document section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `mergeFieldScope` | <code>"document"&#124;"upload"</code> | No | Determines how the fields are mapped when creating a section. * document: Default value. The fields of the entire document are updated. * upload: Only the fields from the created section are updated. The merge field is appended with the upload ID. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check pandadocClient->uploadSectionFromFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    data: {
        recipients: [{}],
        parseFormFields: false,
        parseTextTags: false
    }
});
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>getSectionUploadStatus</summary>

<div>

Document Section Upload Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `uploadId` | <code>string</code> | Yes | Upload ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UploadSectionStatusResponse|error`

**Sample code:**

```ballerina
pandadoc:UploadSectionStatusResponse result = check pandadocClient->getSectionUploadStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "sections_uuids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "document_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getSectionDetails</summary>

<div>

Document Section Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `sectionId` | <code>string</code> | Yes | Section ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionInfoResponse|error`

**Sample code:**

```ballerina
pandadoc:SectionInfoResponse result = check pandadocClient->getSectionDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "document_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteSection</summary>

<div>

Delete Document Section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Specify document ID. |
| `sectionId` | <code>string</code> | Yes | Specify section ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>listDocumentFolders</summary>

<div>

List Documents Folders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `parentUuid` | <code>string</code> | No | The UUID of the folder containing folders. To list the folders located in the root folder, remove this parameter in the request. |
| `count` | <code>int:Signed32</code> | No | Optionally, specify how many folders to return. Defaults to `50`. |
| `page` | <code>int:Signed32</code> | No | Optionally, specify which page of the dataset to return. |

**Returns:** `DocumentsFolderListResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentsFolderListResponse result = check pandadocClient->listDocumentFolders();
```

**Sample response:**

```json
{
  "results": [
    {
      "has_folders": false,
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createDocumentFolder</summary>

<div>

Create Documents Folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentsFolderCreateRequest</code> | Yes | Name and parent of the documents folder to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentsFolderCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentsFolderCreateResponse result = check pandadocClient->createDocumentFolder({
    name: "Sample name",
    parentUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>renameDocumentFolder</summary>

<div>

Rename Documents Folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID of the folder that you are renaming. |
| `payload` | <code>DocumentsFolderRenameRequest</code> | Yes | New name of the documents folder. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentsFolderRenameResponse|error`

**Sample code:**

```ballerina
pandadoc:DocumentsFolderRenameResponse result = check pandadocClient->renameDocumentFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateQuote</summary>

<div>

Quote update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `quoteId` | <code>string</code> | Yes | Quote ID. |
| `payload` | <code>QuoteUpdateRequest</code> | Yes | Quote data to update on the document. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `QuoteResponse|error`

**Sample code:**

```ballerina
pandadoc:QuoteResponse result = check pandadocClient->updateQuote("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    settings: {
        selectionType: "custom"
    },
    currency: "string",
    sections: [{
        name: "Sample name",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

**Sample response:**

```json
{
  "summary": {
    "total_discount": "string",
    "total_qty": "string",
    "total_tax": "string"
  },
  "settings": {
    "selection_type": "custom"
  },
  "total": "string",
  "currency": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "merge_rules": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "enabled": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateQuotesBatch</summary>

<div>

[Beta] Update Multiple Quotes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Document ID. |
| `payload` | <code>QuotesBatchUpdateRequest</code> | Yes | List of quote updates to apply in a single batch. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `QuotesBatchUpdateResponse|error`

**Sample code:**

```ballerina
pandadoc:QuotesBatchUpdateResponse result = check pandadocClient->updateQuotesBatch("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    quotes: [{
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        currency: "string"
    }]
});
```

**Sample response:**

```json
{
  "count": 1,
  "results": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "ok",
      "quote": {}
    }
  ]
}
```

</div>
</details>

<details>
<summary>createExportDocxTask</summary>

<div>

[Beta] Create DOCX Export Task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Specify document id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocumentDocxExport|error`

**Sample code:**

```ballerina
pandadoc:DocumentDocxExport result = check pandadocClient->createExportDocxTask("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "created"
}
```

</div>
</details>

<details>
<summary>getDocxExportTask</summary>

<div>

[Beta] DOCX Export Task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `documentId` | <code>string</code> | Yes | Specify document id. |
| `taskId` | <code>string</code> | Yes | Specify Task id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DocxExportTaskResponse|error`

**Sample code:**

```ballerina
pandadoc:DocxExportTaskResponse result = check pandadocClient->getDocxExportTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "document_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "created",
  "docx_items": [
    {
      "section_title": "string",
      "url": "https://example.com/resource"
    }
  ]
}
```

</div>
</details>

#### Content Library Items

<details>
<summary>listContentLibraryItems</summary>

<div>

List Content Library Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Search query. Filter by content library item name. |
| `deleted` | <code>boolean</code> | No | Returns only the deleted content library items. |
| `folderUuid` | <code>string</code> | No | The UUID of the folder where the content library items are stored. |
| `count` | <code>int:Signed32</code> | No | Specify how many content library items to return. Default is 50 content library items, maximum is 100 content library items. |
| `id` | <code>string</code> | No | Specify content library item ID. |
| `page` | <code>int:Signed32</code> | No | Specify which page of the dataset to return. |
| `tag` | <code>string</code> | No | Search tag. Filter by content library item tag. |

**Returns:** `ContentLibraryItemListResponse|error`

**Sample code:**

```ballerina
pandadoc:ContentLibraryItemListResponse result = check pandadocClient->listContentLibraryItems();
```

**Sample response:**

```json
{
  "results": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContentLibraryItem</summary>

<div>

Create Content Library Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContentLibraryItemCreateFromUrlRequest</code> | Yes | Content library item name and source to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
pandadoc:ContentLibraryResponse result = check pandadocClient->createContentLibraryItem({
    url: "https://example.com/resource",
    editable: false,
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string",
  "status": "cli.UPLOADED"
}
```

</div>
</details>

<details>
<summary>createContentLibraryItemFromUpload</summary>

<div>

Create Content Library Item from File Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateContentLibraryItemFromUploadRequest</code> | Yes | Uploaded file and content library item creation parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
pandadoc:ContentLibraryResponse result = check pandadocClient->createContentLibraryItemFromUpload({
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    data: {
        editable: false,
        name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string",
  "status": "cli.UPLOADED"
}
```

</div>
</details>

<details>
<summary>getContentLibraryItemStatus</summary>

<div>

Content Library Item Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Content Library Item ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContentLibraryResponse|error`

**Sample code:**

```ballerina
pandadoc:ContentLibraryResponse result = check pandadocClient->getContentLibraryItemStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string",
  "status": "cli.UPLOADED"
}
```

</div>
</details>

<details>
<summary>getContentLibraryItemDetails</summary>

<div>

Content Library Item Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Content Library Item ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContentLibraryItemResponse|error`

**Sample code:**

```ballerina
pandadoc:ContentLibraryItemResponse result = check pandadocClient->getContentLibraryItemDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "content_date_modified": "2026-01-15T00:00:00",
  "created_by": {
    "membership_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "version": "string",
  "tags": [
    "string"
  ],
  "tables": [
    {
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

#### Templates

<details>
<summary>listTemplates</summary>

<div>

List Templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Search query. Filter by template name. |
| `shared` | <code>boolean</code> | No | Returns only the shared templates. |
| `deleted` | <code>boolean</code> | No | Returns only the deleted templates. |
| `folderUuid` | <code>string</code> | No | UUID of the folder where the templates are stored. |
| `count` | <code>int:Signed32</code> | No | Specify how many templates to return. Defaults to `50`. |
| `page` | <code>int:Signed32</code> | No | Specify which page of the dataset to return. |
| `id` | <code>string</code> | No | Specify template ID. |
| `tag` | <code>string[]</code> | No | Search tag. Filter by template tag. |
| `fields` | <code>("content_date_modified")[]</code> | No | A comma-separated list of additional fields to include in the response. |

**Returns:** `TemplateListResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateListResponse result = check pandadocClient->listTemplates();
```

**Sample response:**

```json
{
  "results": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplate</summary>

<div>

Create Template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTemplateFromUrlRequest</code> | Yes | Template name, content source, and roles to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fields` | <code>("content_date_modified")[]</code> | No | A comma-separated list of additional fields to include in the response. |

**Returns:** `TemplateCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateCreateResponse result = check pandadocClient->createTemplate({
    url: "https://example.com/resource",
    owner: {
        membershipId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        email: "user@example.com"
    },
    editable: false,
    folderUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "content_date_modified": "2026-01-15T00:00:00",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string"
}
```

</div>
</details>

<details>
<summary>createTemplateWithUpload</summary>

<div>

Create Template from File Upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateTemplateWithUploadRequest</code> | Yes | Uploaded file and template creation parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `fields` | <code>("content_date_modified")[]</code> | No | A comma-separated list of additional fields to include in the response. |

**Returns:** `TemplateCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateCreateResponse result = check pandadocClient->createTemplateWithUpload({
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    },
    data: {
        editable: false,
        folderUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "content_date_modified": "2026-01-15T00:00:00",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string"
}
```

</div>
</details>

<details>
<summary>duplicateTemplate</summary>

<div>

Duplicate Template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `payload` | <code>TemplateDuplicateRequest</code> | Yes | Optional payload with a custom name for the duplicated template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDuplicateResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateDuplicateResponse result = check pandadocClient->duplicateTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "meta": {
    "source_template_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getTemplateDetails</summary>

<div>

Template Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateDetailsResponse result = check pandadocClient->getTemplateDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "images": [
    {
      "block_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "urls": [
        "string"
      ],
      "name": "Sample name"
    }
  ],
  "date_created": "2026-01-15T00:00:00",
  "roles": [
    {
      "name": "Sample name",
      "signing_order": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "content_date_modified": "2026-01-15T00:00:00",
  "created_by": {
    "last_name": "Sample name",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "avatar": "string"
  },
  "version": "string"
}
```

</div>
</details>

<details>
<summary>getTemplateStatus</summary>

<div>

Template Status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateStatusResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateStatusResponse result = check pandadocClient->getTemplateStatus("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "date_modified": "2026-01-15T00:00:00",
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "version": "string",
  "status": "template.PROCESSED"
}
```

</div>
</details>

<details>
<summary>deleteTemplate</summary>

<div>

Delete Template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateTemplate</summary>

<div>

Template Update.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `payload` | <code>TemplateUpdateRequest</code> | Yes | Partial template update. All fields are optional. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->updateTemplate("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    roles: [{
        name: "Sample name",
        signingOrder: 1,
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }]
});
```

</div>
</details>

<details>
<summary>createTemplateEditingSession</summary>

<div>

Create Template Editing Session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Template ID. |
| `payload` | <code>EditingSessionRequest</code> | Yes | Options for the template editing session. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateEditingSessionResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateEditingSessionResponse result = check pandadocClient->createTemplateEditingSession("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    email: "user@example.com",
    lifetime: 1
});
```

**Sample response:**

```json
{
  "expires_at": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "key": "string",
  "token": "string",
  "template_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getTemplateSettings</summary>

<div>

Get template settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Unique identifier of the template to retrieve settings for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateSettingsResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateSettingsResponse result = check pandadocClient->getTemplateSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "language": "en-US"
}
```

</div>
</details>

<details>
<summary>updateTemplateSettings</summary>

<div>

Update template settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Unique identifier of the template to update settings for. |
| `payload` | <code>UpdateTemplateSettingsRequest</code> | Yes | Template settings to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateSettingsResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateSettingsResponse result = check pandadocClient->updateTemplateSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    language: "en-US"
});
```

**Sample response:**

```json
{
  "language": "en-US"
}
```

</div>
</details>

<details>
<summary>getTemplateShares</summary>

<div>

Get Template Sharing Settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Unique identifier of the Template to retrieve Shares for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateSharesResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateSharesResponse result = check pandadocClient->getTemplateShares("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workspace_ids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

</div>
</details>

<details>
<summary>updateTemplateSharingSettings</summary>

<div>

Update Template Sharing Settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `templateId` | <code>string</code> | Yes | Unique identifier of the Template whose Shares are being replaced. |
| `payload` | <code>TemplateSharesRequest</code> | Yes | Sharing settings to apply to the template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplateSharesResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplateSharesResponse result = check pandadocClient->updateTemplateSharingSettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    workspaceIds: ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
});
```

**Sample response:**

```json
{
  "workspace_ids": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

</div>
</details>

<details>
<summary>listTemplateFolders</summary>

<div>

List Templates Folders.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `parentUuid` | <code>string</code> | No | The UUID of the folder containing folders. To list the folders located in the root folder, remove this parameter in the request. |
| `count` | <code>int:Signed32</code> | No | Optionally, specify how many folders to return. Defaults to `50`. |
| `page` | <code>int:Signed32</code> | No | Optionally, specify which page of the dataset to return. |

**Returns:** `TemplatesFolderListResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplatesFolderListResponse result = check pandadocClient->listTemplateFolders();
```

**Sample response:**

```json
{
  "results": [
    {
      "has_folders": false,
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createTemplateFolder</summary>

<div>

Create Templates Folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TemplatesFolderCreateRequest</code> | Yes | Name and parent of the templates folder to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplatesFolderCreateResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplatesFolderCreateResponse result = check pandadocClient->createTemplateFolder({
    name: "Sample name",
    parentUuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>renameTemplateFolder</summary>

<div>

Rename Templates Folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The UUID of the folder which you are renaming. |
| `payload` | <code>TemplatesFolderRenameRequest</code> | Yes | New name of the templates folder. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `TemplatesFolderRenameResponse|error`

**Sample code:**

```ballerina
pandadoc:TemplatesFolderRenameResponse result = check pandadocClient->renameTemplateFolder("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Forms

<details>
<summary>listForms</summary>

<div>

List Forms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `asc` | <code>boolean</code> | No | Specify sorting the result-set in ascending or descending order. |
| `count` | <code>int:Signed32</code> | No | Specify how many forms to return. Default is 50 forms, maximum is 100 forms. |
| `name` | <code>string</code> | No | Specify the form name. |
| `orderBy` | <code>"name"&#124;"responses"&#124;"status"&#124;"created_date"&#124;"modified_date"</code> | No | Specify the form dataset order to return. |
| `page` | <code>int:Signed32</code> | No | Specify which page of the dataset to return. |
| `status` | <code>("draft"&#124;"active"&#124;"disabled")[]</code> | No | Specify which status of the forms dataset to return. |

**Returns:** `FormListResponse|error`

**Sample code:**

```ballerina
pandadoc:FormListResponse result = check pandadocClient->listForms();
```

**Sample response:**

```json
{
  "has_next_page": false,
  "results": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

#### Logs

<details>
<summary>listLogs</summary>

<div>

**Deprecated.** List API Log.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `search` | <code>string</code> | No | Returns the results containing a string. |
| `methods` | <code>ApiLogMethodEnum[]</code> | No | Returns only the predefined HTTP methods. Allows GET, POST, PUT, PATCH, and DELETE. |
| `count` | <code>int:Signed32</code> | No | The amount of items on each page. The total number of accessible items (`count × page`) must not exceed 10,000. Defaults to `100`. |
| `statuses` | <code>ApiLogStatusEnum[]</code> | No | Returns only the predefined status codes. |
| `to` | <code>string</code> | No | Determines a point in time from which logs should be fetched. Either a specific ISO 8601 datetime or a relative identifier such as "-10d" (for past 10 days) or a special "now" value. |
| `page` | <code>int:Signed32</code> | No | Returns page of the results by number. The total number of accessible items (`count × page`) must not exceed 10,000. Defaults to `1`. |
| `environmentType` | <code>ApiLogEnvironmentTypeEnum</code> | No | Returns logs for production/sandbox. |
| `since` | <code>string</code> | No | Determines a point in time from which logs should be fetched. Either a specific ISO 8601 datetime or a relative identifier such as "-90d" (for past 90 days). Defaults to `"-90d"`. |

**Returns:** `APILogListResponse|error`

**Sample code:**

```ballerina
pandadoc:APILogListResponse result = check pandadocClient->listLogs();
```

**Sample response:**

```json
{
  "results": [
    {
      "request_time": "string",
      "response_time": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLogDetails</summary>

<div>

**Deprecated.** API Log Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Log event id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `APILogDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:APILogDetailsResponse result = check pandadocClient->getLogDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "user_email": "user@example.com",
  "method": "string",
  "query_params_string": "string",
  "token_type": "string",
  "url": "https://example.com/resource",
  "request_time": "string"
}
```

</div>
</details>

<details>
<summary>listLogsV2</summary>

<div>

List API Log (v2).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `search` | <code>string</code> | No | Returns the results containing a string. |
| `methods` | <code>ApiLogMethodEnum[]</code> | No | Returns only the predefined HTTP methods. Allows GET, POST, PUT, PATCH, and DELETE. |
| `count` | <code>int:Signed32</code> | No | The amount of items on each page. The total number of accessible items (`count × page`) must not exceed 10,000. Defaults to `100`. |
| `statuses` | <code>ApiLogStatusEnum[]</code> | No | Returns only the predefined status codes. |
| `to` | <code>string</code> | No | Determines a point in time from which logs should be fetched. Either a specific ISO 8601 datetime or a relative identifier such as "-10d" (for past 10 days) or a special "now" value. |
| `page` | <code>int:Signed32</code> | No | Returns page of the results by number. The total number of accessible items (`count × page`) must not exceed 10,000. Defaults to `1`. |
| `environmentType` | <code>ApiLogEnvironmentTypeEnum</code> | No | Returns logs for production/sandbox. |
| `since` | <code>string</code> | No | Determines a point in time from which logs should be fetched. Either a specific ISO 8601 datetime or a relative identifier such as "-90d" (for past 90 days). Defaults to `"-90d"`. |

**Returns:** `APILogListResponse|error`

**Sample code:**

```ballerina
pandadoc:APILogListResponse result = check pandadocClient->listLogsV2();
```

**Sample response:**

```json
{
  "results": [
    {
      "request_time": "string",
      "response_time": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getLogDetailsV2</summary>

<div>

API Log Details (v2).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Log event id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `APILogDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:APILogDetailsResponse result = check pandadocClient->getLogDetailsV2("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "user_email": "user@example.com",
  "method": "string",
  "query_params_string": "string",
  "token_type": "string",
  "url": "https://example.com/resource",
  "request_time": "string"
}
```

</div>
</details>

#### Contacts

<details>
<summary>listContacts</summary>

<div>

List contacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `email` | <code>string</code> | No | Optional search parameter. Filter results by exact match. |

**Returns:** `ContactListResponse|error`

**Sample code:**

```ballerina
pandadoc:ContactListResponse result = check pandadocClient->listContacts();
```

**Sample response:**

```json
{
  "results": [
    {
      "country": "string",
      "street_address": "string",
      "phone": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContact</summary>

<div>

Create contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactCreateRequest</code> | Yes | Contact details used to create the contact. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:ContactDetailsResponse result = check pandadocClient->createContact({
    country: "string",
    streetAddress: "string",
    phone: "string",
    city: "string"
});
```

**Sample response:**

```json
{
  "country": "string",
  "street_address": "string",
  "phone": "string",
  "city": "string",
  "last_name": "Sample name",
  "company": "string"
}
```

</div>
</details>

<details>
<summary>getContactDetails</summary>

<div>

Contact Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:ContactDetailsResponse result = check pandadocClient->getContactDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "country": "string",
  "street_address": "string",
  "phone": "string",
  "city": "string",
  "last_name": "Sample name",
  "company": "string"
}
```

</div>
</details>

<details>
<summary>deleteContact</summary>

<div>

Delete Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteContact("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateContact</summary>

<div>

Update Contact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Contact id. |
| `payload` | <code>ContactUpdateRequest</code> | Yes | Contact fields to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ContactDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:ContactDetailsResponse result = check pandadocClient->updateContact("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    streetAddress: "string",
    phone: "string",
    city: "string",
    lastName: "Sample name"
});
```

**Sample response:**

```json
{
  "country": "string",
  "street_address": "string",
  "phone": "string",
  "city": "string",
  "last_name": "Sample name",
  "company": "string"
}
```

</div>
</details>

#### Members

<details>
<summary>listMembers</summary>

<div>

List Members.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MemberListResponse|error`

**Sample code:**

```ballerina
pandadoc:MemberListResponse result = check pandadocClient->listMembers();
```

**Sample response:**

```json
{
  "results": [
    {
      "workspace": "string",
      "is_active": false,
      "role": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCurrentMemberDetails</summary>

<div>

Current Member Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MemberDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:MemberDetailsResponse result = check pandadocClient->getCurrentMemberDetails();
```

**Sample response:**

```json
{
  "workspace": "string",
  "is_active": false,
  "role": "string",
  "date_created": "2026-01-15T00:00:00",
  "membership_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "last_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>getMemberDetails</summary>

<div>

Member Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Membership id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `MemberDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:MemberDetailsResponse result = check pandadocClient->getMemberDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workspace": "string",
  "is_active": false,
  "role": "string",
  "date_created": "2026-01-15T00:00:00",
  "membership_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "last_name": "Sample name"
}
```

</div>
</details>

<details>
<summary>createMemberToken</summary>

<div>

Create Member Token.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `memberId` | <code>string</code> | Yes | Member id. |
| `payload` | <code>CreateMemberTokenRequest</code> | Yes | Token creation options for the member. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateMemberTokenResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateMemberTokenResponse result = check pandadocClient->createMemberToken("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    lifetime: 1
});
```

**Sample response:**

```json
{
  "token": "string"
}
```

</div>
</details>

#### Webhook Subscriptions

<details>
<summary>listWebhookSubscriptions</summary>

<div>

List Webhook Subscriptions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscriptionListResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookSubscriptionListResponse result = check pandadocClient->listWebhookSubscriptions();
```

**Sample response:**

```json
{
  "items": [
    {
      "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "payload": [
        "metadata"
      ],
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWebhookSubscription</summary>

<div>

Create Webhook Subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookSubscriptionCreateRequest</code> | Yes | Name, endpoint, triggers, and payload options of the webhook subscription. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookSubscriptionItemResponse result = check pandadocClient->createWebhookSubscription({
    name: "Sample name",
    triggers: ["recipient_completed"],
    url: "https://example.com/resource",
    payload: ["metadata"]
});
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payload": [
    "metadata"
  ],
  "name": "Sample name",
  "active": false,
  "triggers": [
    "recipient_completed"
  ],
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getWebhookSubscriptionDetails</summary>

<div>

Webhook Subscription Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookSubscriptionItemResponse result = check pandadocClient->getWebhookSubscriptionDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payload": [
    "metadata"
  ],
  "name": "Sample name",
  "active": false,
  "triggers": [
    "recipient_completed"
  ],
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteWebhookSubscription</summary>

<div>

Delete Webhook Subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateWebhookSubscription</summary>

<div>

Update Webhook Subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription uuid. |
| `payload` | <code>WebhookSubscriptionPatchRequest</code> | Yes | Webhook subscription fields to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscriptionItemResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookSubscriptionItemResponse result = check pandadocClient->updateWebhookSubscription("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    payload: ["metadata"],
    name: "Sample name",
    active: false,
    triggers: ["recipient_completed"]
});
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payload": [
    "metadata"
  ],
  "name": "Sample name",
  "active": false,
  "triggers": [
    "recipient_completed"
  ],
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>updateWebhookSubscriptionSharedKey</summary>

<div>

Update Webhook Subscription Shared Key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook subscription uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscriptionSharedKeyResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookSubscriptionSharedKeyResponse result = check pandadocClient->updateWebhookSubscriptionSharedKey("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "shared_key": "string"
}
```

</div>
</details>

#### Webhook Events

<details>
<summary>listWebhookEvents</summary>

<div>

List Webhook Events.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `httpStatusCode` | <code>WebhookEventHttpStatusCodeGroupEnum[]</code> | No | Returns results with the specified HTTP status codes. |
| `count` | <code>int:Signed32</code> | Yes | Specify how many event results to return. |
| `page` | <code>int:Signed32</code> | Yes | Specify which page of the dataset to return. |
| `to` | <code>string</code> | No | Return results where the event creation time is less than this value. |
| `'type` | <code>WebhookEventTriggerEnum[]</code> | No | Returns results by the specified event types. |
| `'error` | <code>WebhookEventErrorEnum[]</code> | No | Returns results with the following errors. |
| `since` | <code>string</code> | No | Return results where the event creation time is greater than or equal to this value. |

**Returns:** `WebhookEventPageResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookEventPageResponse result = check pandadocClient->listWebhookEvents(count = 1, page = 1);
```

**Sample response:**

```json
{
  "items": [
    {
      "http_status_code": 1,
      "name": "Sample name",
      "delivery_time": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getWebhookEventDetails</summary>

<div>

Webhook Event Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Webhook event uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookEventDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:WebhookEventDetailsResponse result = check pandadocClient->getWebhookEventDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "response_headers": "string",
  "request_body": "string",
  "http_status_code": 1,
  "signature": "string",
  "name": "Sample name",
  "response_body": "string"
}
```

</div>
</details>

#### Notarization

<details>
<summary>listNotaries</summary>

<div>

List Notaries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `offset` | <code>int</code> | No | Number of results to skip. Defaults to `0`. |
| `'limit` | <code>int</code> | No | Maximum number of results to return. Defaults to `50`. |
| `commissionState` | <code>ListNotariesQueriesCommissionstateItemsString[]</code> | No | Filter by commission state (comma-separated values supported). |
| `orderBy` | <code>"email"&#124;"-email"&#124;"status"&#124;"-status"&#124;"name"&#124;"-name"</code> | No | Sort by name, email, or status (default is email). Use a - prefix for descending order (e.g., -email). Defaults to `"email"`. |
| `status` | <code>("INVITED"&#124;"UNDER_REVIEW"&#124;"ACTIVE"&#124;"REJECTED"&#124;"INACTIVE")[]</code> | No | Filter by status (comma-separated values supported). Valid values are INVITED, UNDER_REVIEW, ACTIVE, REJECTED, INACTIVE. |

**Returns:** `ListNotariesResponse|error`

**Sample code:**

```ballerina
pandadoc:ListNotariesResponse result = check pandadocClient->listNotaries();
```

**Sample response:**

```json
{
  "count": 1,
  "results": [
    {
      "name": "Sample name",
      "commission_state": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listNotarizationRequests</summary>

<div>

List Notarization Requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `offset` | <code>int</code> | No | Number of results to skip. Defaults to `0`. |
| `'limit` | <code>int</code> | No | Maximum number of results to return. Defaults to `50`. |
| `orderBy` | <code>"status"&#124;"-status"&#124;"date_created"&#124;"-date_created"&#124;"date_completed"&#124;"-date_completed"</code> | No | Sort field. Use a `-` prefix for descending order (e.g., `-date_created`). When omitted, results are sorted by `date_created` ascending (oldest first). Defaults to `"date_created"`. |
| `documentId` | <code>string[]</code> | No | Filter by document ID (comma-separated values supported). |
| `createdByUserId` | <code>string[]</code> | No | Filter by creator user ID (comma-separated values supported). |
| `status` | <code>("DRAFT"&#124;"SENT"&#124;"WAITING_FOR_NOTARY"&#124;"ACCEPTED"&#124;"LIVE"&#124;"COMPLETED"&#124;"INCOMPLETE"&#124;"CANCELLED")[]</code> | No | Filter by status (comma-separated values supported). |

**Returns:** `ListNotarizationRequestsResponse|error`

**Sample code:**

```ballerina
pandadoc:ListNotarizationRequestsResponse result = check pandadocClient->listNotarizationRequests();
```

**Sample response:**

```json
{
  "count": 1,
  "results": [
    {
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name",
      "date_completed": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNotarizationRequest</summary>

<div>

Create Notarization Request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateNotarizationRequest</code> | Yes | Document, invitees, and notary details of the notarization request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateNotarizationResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateNotarizationResponse result = check pandadocClient->createNotarizationRequest({
    invitation: {
        invitees: [{
            email: "user@example.com"
        }],
        message: "string"
    },
    documentId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    notary: {
        scheduledAt: "string",
        id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        message: "string"
    },
    disableInviteesNotifications: false
});
```

**Sample response:**

```json
{
  "date_accepted": "2026-01-15T00:00:00",
  "invitees": [
    {
      "notarization_link": "string",
      "last_name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "date_created": "2026-01-15T00:00:00",
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_by": {
    "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "last_name": "Sample name",
    "first_name": "Sample name"
  }
}
```

</div>
</details>

<details>
<summary>getNotarizationRequestDetails</summary>

<div>

Notarization Request Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sessionRequestId` | <code>string</code> | Yes | Notarization Request ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `NotarizationRequestDetailsResponse|error`

**Sample code:**

```ballerina
pandadoc:NotarizationRequestDetailsResponse result = check pandadocClient->getNotarizationRequestDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "invitees": [
    {
      "last_name": "Sample name",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "first_name": "Sample name"
    }
  ],
  "date_created": "2026-01-15T00:00:00",
  "termination_reason": "SIGNER_NO_SHOW",
  "date_completed": "2026-01-15T00:00:00",
  "recording": {
    "size": 100.00,
    "name": "Sample name",
    "url": "https://example.com/resource"
  },
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteNotarizationRequest</summary>

<div>

Delete Notarization Request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sessionRequestId` | <code>string</code> | Yes | Notarization Request ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteNotarizationRequest("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

#### Product Catalog

<details>
<summary>searchCatalogItems</summary>

<div>

List Catalog Items Search.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `perPage` | <code>decimal</code> | No | Items per page. |
| `types` | <code>ProductCatalogTypeEnum[]</code> | No | Filter by catalog item types. |
| `categoryId` | <code>string</code> | No | Category id. |
| `query` | <code>string</code> | No | Search query. Searches the following fields: Title, SKU, description, category name, custom fields name and value. |
| `noCategory` | <code>boolean</code> | No | Return only items that are not assigned to any category. |
| `orderBy` | <code>"sku"&#124;"-sku"&#124;"title"&#124;"-title"&#124;"price"&#124;"-price"&#124;"date_modified"&#124;"-date_modified"</code> | No | Ordering principle for displaying search results. |
| `excludeUuids` | <code>string[]</code> | No | A list of item uuids to be excluded from search. |
| `page` | <code>decimal</code> | No | Page number. |
| `billingTypes` | <code>("one_time"&#124;"recurring")[]</code> | No | Filter by billing types. |

**Returns:** `ListCatalogItemsSearchResponse|error`

**Sample code:**

```ballerina
pandadoc:ListCatalogItemsSearchResponse result = check pandadocClient->searchCatalogItems();
```

**Sample response:**

```json
{
  "total": 100.00,
  "has_more_items": false,
  "items": [
    {
      "category_name": "Sample name",
      "description": "Sample description",
      "title": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCatalogItem</summary>

<div>

Create Catalog Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProductCatalogItemRequest</code> | Yes | Catalog item details to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
pandadoc:ProductCatalogItemResponse result = check pandadocClient->createCatalogItem({
    priceConfiguration: {
        currency: "string",
        pricingMethod: 0,
        tiers: [{
            minQty: 100.00,
            value: 100.00
        }]
    },
    title: "string",
    images: [{
        src: "string",
        isMain: false,
        'order: 100.00
    }],
    categoryId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "category_name": "Sample name",
  "date_modified": "2026-01-15T00:00:00",
  "category_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "date_created": "2026-01-15T00:00:00",
  "modified_by": "string",
  "variants": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "description": "Sample description"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCatalogItem</summary>

<div>

Catalog Item Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
pandadoc:ProductCatalogItemResponse result = check pandadocClient->getCatalogItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "category_name": "Sample name",
  "date_modified": "2026-01-15T00:00:00",
  "category_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "date_created": "2026-01-15T00:00:00",
  "modified_by": "string",
  "variants": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "description": "Sample description"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteCatalogItem</summary>

<div>

Delete Catalog Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->deleteCatalogItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateCatalogItem</summary>

<div>

Update Catalog Item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemUuid` | <code>string</code> | Yes | Catalog item UUID. |
| `payload` | <code>ProductCatalogItemPatchRequest</code> | Yes | Catalog item fields to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProductCatalogItemResponse|error`

**Sample code:**

```ballerina
pandadoc:ProductCatalogItemResponse result = check pandadocClient->updateCatalogItem("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    categoryId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    productVariant: {
        priceConfiguration: {
            currency: "string",
            pricingMethod: 0
        },
        description: "Sample description",
        sku: "string"
    },
    title: "string",
    'type: "regular"
});
```

**Sample response:**

```json
{
  "category_name": "Sample name",
  "date_modified": "2026-01-15T00:00:00",
  "category_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "date_created": "2026-01-15T00:00:00",
  "modified_by": "string",
  "variants": [
    {
      "date_modified": "2026-01-15T00:00:00",
      "date_created": "2026-01-15T00:00:00",
      "description": "Sample description"
    }
  ]
}
```

</div>
</details>

#### Privacy Settings

<details>
<summary>getWorkspacePrivacySettings</summary>

<div>

[Beta] Workspace Privacy Settings Details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PrivacySettings|error`

**Sample code:**

```ballerina
pandadoc:PrivacySettings result = check pandadocClient->getWorkspacePrivacySettings("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "ai_features_enabled": false,
  "ai_on_premises_training_enabled": false,
  "ai_third_party_training_enabled": false,
  "cfr11_compliance_enabled": false,
  "hipaa_compliance_enabled": false,
  "ai_on_premises_processing_enabled": false,
  "ai_cloud_third_party_enabled": false
}
```

</div>
</details>

<details>
<summary>updateWorkspacePrivacySettings</summary>

<div>

[Beta] Update Workspace Privacy Settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `payload` | <code>UpdatePrivacySettings</code> | Yes | AI privacy settings to change. Omit fields you want to leave unchanged. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PrivacySettings|error`

**Sample code:**

```ballerina
pandadoc:PrivacySettings result = check pandadocClient->updateWorkspacePrivacySettings("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    aiFeaturesEnabled: false,
    aiThirdPartyTrainingEnabled: false,
    aiOnPremisesProcessingEnabled: false,
    aiCloudThirdPartyEnabled: false
});
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "ai_features_enabled": false,
  "ai_on_premises_training_enabled": false,
  "ai_third_party_training_enabled": false,
  "cfr11_compliance_enabled": false,
  "hipaa_compliance_enabled": false,
  "ai_on_premises_processing_enabled": false,
  "ai_cloud_third_party_enabled": false
}
```

</div>
</details>

#### Workspaces

<details>
<summary>listWorkspaces</summary>

<div>

List Workspaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Filters workspaces by name (case-insensitive). |
| `count` | <code>int:Signed32</code> | No | Number of elements in page. Defaults to `50`. |
| `page` | <code>int:Signed32</code> | No | Page number. Defaults to `1`. |

**Returns:** `ListWorkspacesResponse|error`

**Sample code:**

```ballerina
pandadoc:ListWorkspacesResponse result = check pandadocClient->listWorkspaces();
```

**Sample response:**

```json
{
  "total": 1,
  "results": [
    {
      "owner": "string",
      "date_created": "2026-01-15T00:00:00",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWorkspace</summary>

<div>

Create Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateWorkspaceRequest</code> | Yes | Name and settings of the workspace to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateWorkspaceResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateWorkspaceResponse result = check pandadocClient->createWorkspace({
    name: "Sample name",
    iconUrl: "https://example.com/resource",
    settings: {
        allowJoinByDomain: false,
        allowRequestAccess: false
    }
});
```

**Sample response:**

```json
{
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deactivateWorkspace</summary>

<div>

Deactivate Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | ID of the workspace to deactivate. |
| `payload` | <code>record &#123;&#125;</code> | Yes | Options for deactivating the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check pandadocClient->deactivateWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", {});
```

**Sample response:**

The raw response content as `record {}`.

</div>
</details>

<details>
<summary>addMember</summary>

<div>

Add Member to Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | ID of the workspace to add the member to. |
| `payload` | <code>AddMemberRequest</code> | Yes | User and role to add to the workspace. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `notifyUser` | <code>boolean</code> | No | Send a confirmation email to the user that was added to workspace(s). |
| `notifyWsAdmins` | <code>boolean</code> | No | Send a confirmation email to all workspace admins indicating that the user has been added to the workspace. |

**Returns:** `AddMemberResponse|error`

**Sample code:**

```ballerina
pandadoc:AddMemberResponse result = check pandadocClient->addMember("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    role: "Admin",
    userId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "role": "Admin",
  "last_name": "Sample name",
  "first_name": "Sample name",
  "email": "user@example.com"
}
```

</div>
</details>

<details>
<summary>removeMember</summary>

<div>

Remove Member from Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `memberId` | <code>string</code> | Yes | Member id. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check pandadocClient->removeMember("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>changeMemberRole</summary>

<div>

Change Member Role in Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `memberId` | <code>string</code> | Yes | Member id. |
| `payload` | <code>UpdateMemberRoleRequest</code> | Yes | New role to assign to the workspace member. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateMemberRoleResponse|error`

**Sample code:**

```ballerina
pandadoc:UpdateMemberRoleResponse result = check pandadocClient->changeMemberRole("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    role: "Admin"
});
```

**Sample response:**

```json
{
  "member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "role": "Admin",
  "email": "user@example.com"
}
```

</div>
</details>

<details>
<summary>createApiKey</summary>

<div>

Create API Key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `payload` | <code>CreateApiKeyRequest</code> | Yes | Name and options of the API key to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CreateApiKeyResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateApiKeyResponse result = check pandadocClient->createApiKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "production",
    userId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "type": "production",
  "key": "string"
}
```

</div>
</details>

<details>
<summary>updateWorkspace</summary>

<div>

[Beta] Update Workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspaceId` | <code>string</code> | Yes | Workspace id. |
| `payload` | <code>UpdateWorkspaceRequest</code> | Yes | Workspace fields to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `UpdateWorkspaceResponse|error`

**Sample code:**

```ballerina
pandadoc:UpdateWorkspaceResponse result = check pandadocClient->updateWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    iconUrl: "https://example.com/resource",
    branding: {
        accentColor: "string",
        logoUrl: "https://example.com/resource"
    },
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "branding": {
    "accent_color": "string",
    "logo_url": "https://example.com/resource"
  },
  "name": "Sample name",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

#### Users

<details>
<summary>listUsers</summary>

<div>

List Users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `count` | <code>int:Signed32</code> | No | Number of elements in page. Defaults to `50`. |
| `page` | <code>int:Signed32</code> | No | Page number. Defaults to `1`. |
| `showRemoved` | <code>boolean</code> | No | Filter option - show users with removed memberships. Defaults to `true`. |

**Returns:** `ListUsersResponse|error`

**Sample code:**

```ballerina
pandadoc:ListUsersResponse result = check pandadocClient->listUsers();
```

**Sample response:**

```json
{
  "total": 1,
  "results": [
    {
      "license": "string",
      "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "last_name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUser</summary>

<div>

Create User.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateUserRequest</code> | Yes | User and workspace details used to create the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `notifyUser` | <code>boolean</code> | No | Send a confirmation email to the user that was added to workspace(s). |
| `notifyWsAdmins` | <code>boolean</code> | No | Send a confirmation email to all workspace admins indicating that the user has been added to the workspace. |

**Returns:** `CreateUserResponse|error`

**Sample code:**

```ballerina
pandadoc:CreateUserResponse result = check pandadocClient->createUser({
    license: "Full",
    workspaces: [{
        workspaceId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        role: "Admin"
    }],
    user: {
        lastName: "Sample name",
        phoneNumber: "INV-0001",
        firstName: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "workspaces": [
    {
      "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "member_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "role": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getUserDetails</summary>

<div>

Get User Details by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | A unique identifier of the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GetUserResponse|error`

**Sample code:**

```ballerina
pandadoc:GetUserResponse result = check pandadocClient->getUserDetails("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "license": "string",
  "user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "last_name": "Sample name",
  "phone_number": "INV-0001",
  "is_organization_owner": false,
  "workspaces": [
    {
      "workspace_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "role": "Admin",
      "membership_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

#### SMS Opt-Outs

<details>
<summary>listRecentSmsOptOuts</summary>

<div>

Recent SMS Opt-out.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `timestampTo` | <code>string</code> | No | The end of the timestamp range. If no timestamp is provided the current time will be used. |
| `timestampFrom` | <code>string</code> | No | The start of the timestamp. If no timestamp is provided, 1 hour before the current time will be used. |

**Returns:** `ListSmsOptOutChangelogResponse|error`

**Sample code:**

```ballerina
pandadoc:ListSmsOptOutChangelogResponse result = check pandadocClient->listRecentSmsOptOuts();
```

**Sample response:**

```json
{
  "results": [
    {
      "opt_out_changed": "string",
      "phone_number": "INV-0001",
      "status": "opt-in"
    }
  ]
}
```

</div>
</details>
