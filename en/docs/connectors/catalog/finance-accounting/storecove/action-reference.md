---
connector: true
connector_name: "storecove"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Storecove connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the Storecove API to manage legal entities, Peppol identifiers, document submission, recipient discovery, and webhooks |

---

## Client

The `storecove:Client` connects to the Storecove API (v2) to manage legal entities, Peppol and tax identifiers, submit and receive documents, discover network participants, and manage webhooks.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token authentication configuration |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/storecove;

configurable string apiKey = ?;

final storecove:Client storecoveClient = check new ({auth: {token: apiKey}});
```

### Operations

#### Legal Entity Management

<details>
<summary>createLegalEntity</summary>

<div>

Creates a new LegalEntity on the Storecove platform, registering a company with its address and country so that it can send and receive documents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LegalEntityCreate</code> | Yes | LegalEntity to create |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `LegalEntity|error`

**Sample code:**

```ballerina
storecove:LegalEntity legalEntity = check storecoveClient->createLegalEntity({
    partyName: "Acme Corp",
    line1: "123 Main Street",
    city: "Amsterdam",
    zip: "1011AA",
    country: "NL"
});
```

**Sample response:**

```json
{
  "id": 42,
  "party_name": "Acme Corp",
  "line1": "123 Main Street",
  "city": "Amsterdam",
  "zip": "1011AA",
  "country": "NL",
  "acts_as_sender": true,
  "acts_as_receiver": true,
  "public": true,
  "tax_registered": true
}
```

</div>
</details>

<details>
<summary>getLegalEntity</summary>

<div>

Retrieves a LegalEntity by its Storecove-assigned numeric ID, returning all registered details including identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | legal_entity id |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `LegalEntity|error`

**Sample code:**

```ballerina
storecove:LegalEntity legalEntity = check storecoveClient->getLegalEntity(42);
```

**Sample response:**

```json
{
  "id": 42,
  "party_name": "Acme Corp",
  "line1": "123 Main Street",
  "city": "Amsterdam",
  "zip": "1011AA",
  "country": "NL",
  "acts_as_sender": true,
  "acts_as_receiver": true,
  "public": true
}
```

</div>
</details>

<details>
<summary>updateLegalEntity</summary>

<div>

Updates one or more fields on an existing LegalEntity; only fields provided in the payload are modified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | legal_entity id |
| `payload` | <code>LegalEntityUpdate</code> | Yes | LegalEntity updates |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `LegalEntity|error`

**Sample code:**

```ballerina
storecove:LegalEntity updated = check storecoveClient->updateLegalEntity(42, {
    partyName: "Acme Corporation"
});
```

**Sample response:**

```json
{
  "id": 42,
  "party_name": "Acme Corporation",
  "line1": "123 Main Street",
  "city": "Amsterdam",
  "zip": "1011AA",
  "country": "NL",
  "acts_as_sender": true,
  "acts_as_receiver": true
}
```

</div>
</details>

<details>
<summary>deleteLegalEntity</summary>

<div>

Permanently deletes a LegalEntity from the Storecove platform, removing all associated identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | legal_entity id |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deleteLegalEntity(42);
```

</div>
</details>

#### Peppol Identifier Management

<details>
<summary>createPeppolIdentifier</summary>

<div>

Registers a Peppol identifier for a LegalEntity so it can be addressed on the Peppol network under the given scheme.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the PeppolIdentifier |
| `payload` | <code>PeppolIdentifierCreate</code> | Yes | PeppolIdentifier to create |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `PeppolIdentifier|error`

**Sample code:**

```ballerina
storecove:PeppolIdentifier peppol = check storecoveClient->createPeppolIdentifier(42, {
    superscheme: "iso6523-actorid-upis",
    scheme: "NL:KVK",
    identifier: "90000740"
});
```

**Sample response:**

```json
{
  "superscheme": "iso6523-actorid-upis",
  "scheme": "NL:KVK",
  "identifier": "90000740"
}
```

</div>
</details>

<details>
<summary>updatePeppolIdentifier</summary>

<div>

Updates the Annuaire (DGFiP directory) data for an existing Peppol identifier on a LegalEntity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity this PeppolIdentifier belongs to |
| `superscheme` | <code>string</code> | Yes | The superscheme of the identifier. Should always be "iso6523-actorid-upis" |
| `scheme` | <code>string</code> | Yes | PEPPOL identifier scheme id, e.g. "FR:CTC" |
| `identifier` | <code>string</code> | Yes | PEPPOL identifier |
| `payload` | <code>PeppolIdentifierAnnuaireUpdate</code> | Yes | The annuaire data to update |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `PeppolIdentifier|error`

**Sample code:**

```ballerina
storecove:PeppolIdentifier updated = check storecoveClient->updatePeppolIdentifier(
    42,
    "iso6523-actorid-upis",
    "FR:CTC",
    "0009:12345678900015",
    {annuaire: {routingCode: "RC001"}}
);
```

**Sample response:**

```json
{
  "superscheme": "iso6523-actorid-upis",
  "scheme": "FR:CTC",
  "identifier": "0009:12345678900015",
  "annuaire_line_id_instance": "ppf-line-abc123"
}
```

</div>
</details>

<details>
<summary>deletePeppolIdentifier</summary>

<div>

Removes a Peppol identifier from a LegalEntity, deregistering the entity from the Peppol network under that scheme.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity this PeppolIdentifier belongs to |
| `superscheme` | <code>string</code> | Yes | The superscheme of the identifier. Should always be "iso6523-actorid-upis" |
| `scheme` | <code>string</code> | Yes | PEPPOL identifier scheme id, e.g. "DE:VAT" |
| `identifier` | <code>string</code> | Yes | PEPPOL identifier |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deletePeppolIdentifier(42, "iso6523-actorid-upis", "NL:KVK", "90000740");
```

</div>
</details>

#### Additional Tax Identifier Management

<details>
<summary>createAdditionalTaxIdentifier</summary>

<div>

Creates a new additional (secondary) tax identifier for a LegalEntity, used in consumer tax mode or cross-country VAT scenarios.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the AdditionalTaxIdentifier |
| `payload` | <code>AdditionalTaxIdentifierCreate</code> | Yes | AdditionalTaxIdentifier to create |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `AdditionalTaxIdentifier|error`

**Sample code:**

```ballerina
storecove:AdditionalTaxIdentifier taxId = check storecoveClient->createAdditionalTaxIdentifier(42, {
    country: "DE",
    superscheme: "iso6523-actorid-upis",
    scheme: "DE:VAT",
    identifier: "DE123456789"
});
```

**Sample response:**

```json
{
  "id": 10,
  "country": "DE",
  "scheme": "DE:VAT",
  "identifier": "DE123456789",
  "superscheme": "iso6523-actorid-upis"
}
```

</div>
</details>

<details>
<summary>getAdditionalTaxIdentifier</summary>

<div>

Retrieves a specific additional tax identifier belonging to a LegalEntity by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the AdditionalTaxIdentifier belongs to |
| `id` | <code>int</code> | Yes | The id of the AdditionalTaxIdentifier |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `AdditionalTaxIdentifier|error`

**Sample code:**

```ballerina
storecove:AdditionalTaxIdentifier taxId = check storecoveClient->getAdditionalTaxIdentifier(42, 10);
```

**Sample response:**

```json
{
  "id": 10,
  "country": "DE",
  "scheme": "DE:VAT",
  "identifier": "DE123456789",
  "superscheme": "iso6523-actorid-upis"
}
```

</div>
</details>

<details>
<summary>updateAdditionalTaxIdentifier</summary>

<div>

Updates the identifier value or authentication credentials of an existing additional tax identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the AdditionalTaxIdentifier belongs to |
| `id` | <code>int</code> | Yes | The id of the AdditionalTaxIdentifier to be updated |
| `payload` | <code>AdditionalTaxIdentifierUpdate</code> | Yes | AdditionalTaxIdentifier to update |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `AdditionalTaxIdentifier|error`

**Sample code:**

```ballerina
storecove:AdditionalTaxIdentifier updated = check storecoveClient->updateAdditionalTaxIdentifier(42, 10, {
    identifier: "DE987654321"
});
```

**Sample response:**

```json
{
  "id": 10,
  "country": "DE",
  "scheme": "DE:VAT",
  "identifier": "DE987654321",
  "superscheme": "iso6523-actorid-upis"
}
```

</div>
</details>

<details>
<summary>deleteAdditionalTaxIdentifier</summary>

<div>

Removes an additional tax identifier from a LegalEntity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the AdditionalTaxIdentifier belongs to |
| `id` | <code>int</code> | Yes | The id of the AdditionalTaxIdentifier |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deleteAdditionalTaxIdentifier(42, 10);
```

</div>
</details>

#### Document Submission

<details>
<summary>createDocumentSubmission</summary>

<div>

Submits a business document (invoice, credit note, order response, etc.) for delivery to its recipient via the Peppol network or email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DocumentSubmission</code> | Yes | Document to submit |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `DocumentSubmissionResult|error`

**Sample code:**

```ballerina
storecove:DocumentSubmissionResult result = check storecoveClient->createDocumentSubmission({
    legalEntityId: 42,
    idempotencyGuid: "550e8400-e29b-41d4-a716-446655440000",
    document: {
        documentType: "invoice",
        invoice: {
            invoiceNumber: "INV-001",
            issueDate: "2024-01-15",
            accountingCustomerParty: {
                party: {companyName: "Buyer Corp", address: {country: "NL"}}
            },
            invoiceLines: [{
                lineId: "1",
                description: "Consulting services",
                amountExcludingTax: 1000.00,
                tax: {percentage: 21.0, country: "NL", category: "standard"}
            }]
        }
    },
    routing: {eIdentifiers: [{scheme: "NL:KVK", id: "90000741"}]}
});
```

**Sample response:**

```json
{
  "guid": "7c3c6a68-05b1-4b5a-8f4e-9edbfa2c0d3a"
}
```

</div>
</details>

<details>
<summary>getDocumentSubmissionEvidence</summary>

<div>

Retrieves delivery evidence for a submitted document, including network, sender, receiver, and the transmitted document artifact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | DocumentSubmission GUID |
| `evidenceType` | <code>"sending"&#124;"clearing"</code> | Yes | Type of evidence requested |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `DocumentSubmissionEvidence|error`

**Sample code:**

```ballerina
storecove:DocumentSubmissionEvidence evidence = check storecoveClient->getDocumentSubmissionEvidence(
    "7c3c6a68-05b1-4b5a-8f4e-9edbfa2c0d3a",
    "sending"
);
```

**Sample response:**

```json
{
  "guid": "7c3c6a68-05b1-4b5a-8f4e-9edbfa2c0d3a",
  "network": "peppol",
  "sender": "NL:KVK:90000740",
  "receiver": "NL:KVK:90000741",
  "documents": [
    {
      "mime_type": "application/xml",
      "expires_at": "2024-02-14 12:00:00.",
      "document": "https://evidence.storecove.com/documents/abc123"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createReceivedDocument</summary>

<div>

Processes an incoming document (e.g., an email with an attached invoice) on behalf of a LegalEntity so it can be retrieved via the received documents endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which the document was received |
| `payload` | <code>ReceivedDocumentCreate</code> | Yes | Received document to process |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `ReceivedDocument|error`

**Sample code:**

```ballerina
storecove:ReceivedDocument received = check storecoveClient->createReceivedDocument(42, {
    document: "<base64-encoded-rfc822-email>",
    parseStrategy: "rfc822"
});
```

**Sample response:**

```json
{
  "guid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

</div>
</details>

<details>
<summary>getReceivedDocument</summary>

<div>

Retrieves a received document by its GUID in the requested format (JSON or the original wire format).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | The guid of the document that was received, from the "document_guid" property of the "received_document" webhook |
| `format` | <code>"json"&#124;"original"</code> | Yes | The format in which to receive the received document |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |
| `version` | <code>string</code> | <code>"1970-01-01"</code> | The JSON content version date, used only for `"json"` packaging |

**Returns:** `Transportable|error`

**Sample code:**

```ballerina
storecove:Transportable doc = check storecoveClient->getReceivedDocument(
    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "json"
);
```

**Sample response:**

```json
{
  "guid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "direction": "in",
  "legalEntityId": 42,
  "document": {
    "documentType": "invoice"
  }
}
```

</div>
</details>

#### Peppol Recipient Discovery

<details>
<summary>discoverReceives</summary>

<div>

Checks which document types a network participant can receive, confirming capability before submitting a document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DiscoverableParticipant</code> | Yes | The participant to check |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `DiscoveredParticipant|error`

**Sample code:**

```ballerina
storecove:DiscoveredParticipant capabilities = check storecoveClient->discoverReceives({
    scheme: "NL:KVK",
    identifier: "90000741",
    documentTypes: ["invoice", "creditnote"]
});
```

**Sample response:**

```json
{
  "code": "OK"
}
```

</div>
</details>

<details>
<summary>discoverExists</summary>

<div>

Checks whether a network participant with a given identifier exists on the Peppol network.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DiscoverableParticipant</code> | Yes | The participant to check |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `DiscoveredParticipant|error`

**Sample code:**

```ballerina
storecove:DiscoveredParticipant existence = check storecoveClient->discoverExists({
    scheme: "NL:KVK",
    identifier: "90000741"
});
```

**Sample response:**

```json
{
  "code": "OK"
}
```

</div>
</details>

<details>
<summary>discoverIdentifiers</summary>

<div>

Returns the country-level identifier specifications (routing, legal, and tax schemes) supported by Storecove for each country. This is an experimental endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `CountrySpecifications|error`

**Sample code:**

```ballerina
storecove:CountrySpecifications specifications = check storecoveClient->discoverIdentifiers();
```

**Sample response:**

```json
{
  "countries": [
    {
      "country": "NL",
      "region": "eu_eea",
      "receiver": {
        "business": {
          "routing": {
            "scheme": "NL:KVK",
            "description": "KvK number"
          }
        }
      }
    }
  ]
}
```

</div>
</details>

#### C5 (Singapore IRAS) Activation

<details>
<summary>activateC5Email</summary>

<div>

Initiates a C5 email-based activation for a LegalEntity so that it can receive Singapore IRAS documents via email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5EmailRequest |
| `payload` | <code>C5EmailRequest</code> | Yes | The C5EmailRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->activateC5Email(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    name: "John Doe",
    email: "john.doe@example.com"
});
```

</div>
</details>

<details>
<summary>deactivateC5Email</summary>

<div>

Initiates a C5 email-based deactivation for a LegalEntity, removing its Singapore IRAS email document receipt capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5EmailRequest |
| `payload` | <code>C5EmailRequest</code> | Yes | The C5EmailRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deactivateC5Email(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    name: "John Doe",
    email: "john.doe@example.com"
});
```

</div>
</details>

<details>
<summary>cancelC5Email</summary>

<div>

Cancels a previously initiated C5 email activation or deactivation request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>string</code> | Yes | Legal entity ID |
| `payload` | <code>C5EmailCancellationRequest</code> | Yes | The C5EmailCancellationRequest to cancel |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->cancelC5Email("42", {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R"
});
```

</div>
</details>

<details>
<summary>activateC5Redirect</summary>

<div>

Initiates a C5 redirect-based activation, returning a redirect URL to which the LegalEntity representative should be directed to complete the Singapore IRAS authorization flow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5RedirectRequest |
| `payload` | <code>C5RedirectRequest</code> | Yes | The C5RedirectRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `C5RedirectResponse|error`

**Sample code:**

```ballerina
storecove:C5RedirectResponse response = check storecoveClient->activateC5Redirect(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    clientRedirectSuccessUrl: "https://example.com/success",
    clientRedirectFailUrl: "https://example.com/fail"
});
```

**Sample response:**

```json
{
  "redirect_url": "https://dex.iras.gov.sg/authorize?client_id=storecove&redirect_uri=https%3A%2F%2Fexample.com%2Fsuccess"
}
```

</div>
</details>

<details>
<summary>deactivateC5Redirect</summary>

<div>

Initiates a C5 redirect-based deactivation, returning a URL to which the representative should be directed to authorize removal of the Singapore IRAS document receipt capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5RedirectRequest |
| `payload` | <code>C5RedirectRequest</code> | Yes | The C5RedirectRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `C5RedirectResponse|error`

**Sample code:**

```ballerina
storecove:C5RedirectResponse response = check storecoveClient->deactivateC5Redirect(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    clientRedirectSuccessUrl: "https://example.com/success",
    clientRedirectFailUrl: "https://example.com/fail"
});
```

**Sample response:**

```json
{
  "redirect_url": "https://dex.iras.gov.sg/deauthorize?client_id=storecove&redirect_uri=https%3A%2F%2Fexample.com%2Fsuccess"
}
```

</div>
</details>

<details>
<summary>cancelC5Redirect</summary>

<div>

Cancels a previously initiated C5 redirect activation or deactivation request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>string</code> | Yes | Legal entity ID |
| `payload` | <code>C5RedirectCancellationRequest</code> | Yes | The C5RedirectCancellationRequest to cancel |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->cancelC5Redirect("42", {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R"
});
```

</div>
</details>

#### Webhook Management

<details>
<summary>getWebhookInstance</summary>

<div>

Retrieves the pending webhook instance for the authenticated account, returning the next queued webhook body for pull-mode document receipt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `WebhookInstance|error?`

**Sample code:**

```ballerina
storecove:WebhookInstance? instance = check storecoveClient->getWebhookInstance();
```

**Sample response:**

```json
{
  "guid": "wh-guid-abc123",
  "body": "{\"event\":\"document_received\",\"document_guid\":\"a1b2c3d4-e5f6-7890-abcd-ef1234567890\"}"
}
```

</div>
</details>

<details>
<summary>deleteWebhookInstance</summary>

<div>

Acknowledges and deletes a processed WebhookInstance by its GUID, allowing the next queued webhook to be retrieved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | WebhookInstance guid |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deleteWebhookInstance("wh-guid-abc123");
```

</div>
</details>

#### Administration (Deprecated)

<details>
<summary>createAdministration</summary>

<div>

**DEPRECATED.** Creates a new Administration record linking a LegalEntity to an email address for receiving packaged purchase invoices. Use the received documents endpoint instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the Administration |
| `payload` | <code>AdministrationCreate</code> | Yes | Administration to create |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `Administration|error`

**Sample code:**

```ballerina
storecove:Administration admin = check storecoveClient->createAdministration(42, {
    email: "invoices@example.com",
    packaging: "ubl"
});
```

**Sample response:**

```json
{
  "id": 5,
  "legal_entity_id": 42,
  "email": "invoices@example.com",
  "packaging": "ubl"
}
```

</div>
</details>

<details>
<summary>getAdministration</summary>

<div>

**DEPRECATED.** Retrieves an Administration record by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the Administration belongs to |
| `id` | <code>int</code> | Yes | The id of the Administration |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `Administration|error`

**Sample code:**

```ballerina
storecove:Administration admin = check storecoveClient->getAdministration(42, 5);
```

**Sample response:**

```json
{
  "id": 5,
  "legal_entity_id": 42,
  "email": "invoices@example.com",
  "packaging": "ubl"
}
```

</div>
</details>

<details>
<summary>updateAdministration</summary>

<div>

**DEPRECATED.** Updates the email address or packaging version of an Administration record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the Administration belongs to |
| `id` | <code>int</code> | Yes | The id of the Administration to be updated |
| `payload` | <code>AdministrationUpdate</code> | Yes | Administration to update |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `Administration|error`

**Sample code:**

```ballerina
storecove:Administration admin = check storecoveClient->updateAdministration(42, 5, {
    email: "new-invoices@example.com"
});
```

**Sample response:**

```json
{
  "id": 5,
  "legal_entity_id": 42,
  "email": "new-invoices@example.com",
  "packaging": "ubl"
}
```

</div>
</details>

<details>
<summary>deleteAdministration</summary>

<div>

**DEPRECATED.** Removes an Administration record from a LegalEntity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity the Administration belongs to |
| `id` | <code>int</code> | Yes | The id of the Administration |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check storecoveClient->deleteAdministration(42, 5);
```

</div>
</details>

#### Deprecated Invoice Operations

<details>
<summary>createInvoiceSubmission</summary>

<div>

**DEPRECATED.** Submits an invoice for delivery. Use `createDocumentSubmission` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InvoiceSubmission</code> | Yes | Invoice to submit |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `InvoiceSubmissionResult|error`

**Sample code:**

```ballerina
storecove:InvoiceSubmissionResult result = check storecoveClient->createInvoiceSubmission({
    legalEntityId: 42,
    invoice: {
        invoiceNumber: "INV-001",
        issueDate: "2024-01-15",
        accountingCustomerParty: {
            party: {companyName: "Buyer Corp", address: {country: "NL"}}
        },
        invoiceLines: [{
            lineId: "1",
            description: "Services",
            amountExcludingTax: 500.00,
            tax: {percentage: 21.0, country: "NL", category: "standard"}
        }]
    },
    routing: {eIdentifiers: [{scheme: "NL:KVK", id: "90000741"}]}
});
```

**Sample response:**

```json
{
  "guid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getInvoiceSubmissionEvidence</summary>

<div>

**DEPRECATED.** Retrieves delivery evidence for an invoice submission. Use `getDocumentSubmissionEvidence` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | InvoiceSubmission GUID |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `InvoiceSubmissionEvidence|error`

**Sample code:**

```ballerina
storecove:InvoiceSubmissionEvidence evidence = check storecoveClient->getInvoiceSubmissionEvidence(
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
);
```

**Sample response:**

```json
{
  "guid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "ok",
  "actions": [
    {
      "network": "peppol",
      "status": "ok"
    }
  ]
}
```

</div>
</details>

<details>
<summary>preflightInvoiceRecipient</summary>

<div>

**DEPRECATED.** Checks whether an invoice recipient can be reached before submitting. Use `discoverExists` or `discoverReceives` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InvoiceRecipientPreflight</code> | Yes | The invoice recipient to preflight |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `PreflightInvoiceRecipientResult|error`

**Sample code:**

```ballerina
storecove:PreflightInvoiceRecipientResult result = check storecoveClient->preflightInvoiceRecipient({
    publicIdentifiers: [{scheme: "NL:KVK", id: "90000741"}]
});
```

**Sample response:**

```json
{
  "code": "ok"
}
```

</div>
</details>

<details>
<summary>getPurchaseInvoice</summary>

<div>

**DEPRECATED.** Retrieves a received purchase invoice as a JSON object by its GUID. Use `getReceivedDocument` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | The guid of the purchase invoice, from the webhook |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |
| `pmv` | <code>string</code> | <code>"1.0"</code> | Deprecated. The payment means version |
| `version` | <code>string</code> | <code>"1970-01-01"</code> | The JSON content version date |

**Returns:** `PurchaseInvoice|error`

**Sample code:**

```ballerina
storecove:PurchaseInvoice invoice = check storecoveClient->getPurchaseInvoice("inv-guid-abc123");
```

**Sample response:**

```json
{
  "guid": "inv-guid-abc123",
  "legal_entity_id": 42,
  "source": "peppol",
  "invoice_number": "SINV-001",
  "issue_date": "2024-01-10",
  "amount_including_tax": 1210.00
}
```

</div>
</details>

<details>
<summary>getPurchaseInvoicePackaged</summary>

<div>

**DEPRECATED.** Retrieves a received purchase invoice in a selectable format (JSON, UBL, or original). Use `getReceivedDocument` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | purchase invoice guid |
| `packaging` | <code>"json"&#124;"ubl"&#124;"original"</code> | Yes | How to package the purchase invoice; note that "ubl" is deprecated |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |
| `pmv` | <code>string</code> | <code>"1.0"</code> | Deprecated. The payment means version |
| `version` | <code>string</code> | <code>"1970-01-01"</code> | The JSON content version date, used only for `"json"` packaging |

**Returns:** `PurchaseInvoiceUbl|error`

**Sample code:**

```ballerina
storecove:PurchaseInvoiceUbl packaged = check storecoveClient->getPurchaseInvoicePackaged(
    "inv-guid-abc123",
    "ubl"
);
```

**Sample response:**

```json
{
  "guid": "inv-guid-abc123",
  "legal_entity_id": 42,
  "ubl": "PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPz4...",
  "tax_system": "tax_line_percentages"
}
```

</div>
</details>

<details>
<summary>getPurchaseInvoiceVersioned</summary>

<div>

**DEPRECATED.** Retrieves a received purchase invoice as a Base64-encoded UBL string in a specified version. Use `getReceivedDocument` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guid` | <code>string</code> | Yes | purchase invoice guid |
| `packaging` | <code>"ubl"</code> | Yes | How to package the purchase invoice |
| `packageVersion` | <code>"si11"&#124;"si12"&#124;"si20"&#124;"aunz"&#124;"sg"&#124;"jp"&#124;"en16931"&#124;"original"</code> | Yes | The version of the package |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `PurchaseInvoiceUbl|error`

**Sample code:**

```ballerina
storecove:PurchaseInvoiceUbl versioned = check storecoveClient->getPurchaseInvoiceVersioned(
    "inv-guid-abc123",
    "ubl",
    "si20"
);
```

**Sample response:**

```json
{
  "guid": "inv-guid-abc123",
  "legal_entity_id": 42,
  "ubl": "PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPz4...",
  "tax_system": "tax_line_percentages"
}
```

</div>
</details>

<details>
<summary>createC5Activation</summary>

<div>

**DEPRECATED.** Initiates a C5 activation via the legacy redirect flow. Use `activateC5Redirect` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5ActivationRequest |
| `payload` | <code>C5ActivationRequest</code> | Yes | The C5ActivationRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `C5ActivationResponse|error`

**Sample code:**

```ballerina
storecove:C5ActivationResponse response = check storecoveClient->createC5Activation(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    flowType: "flow_redirect",
    clientRedirectSuccessUrl: "https://example.com/success",
    clientRedirectFailUrl: "https://example.com/fail",
    simulate: false
});
```

**Sample response:**

```json
{
  "redirect_url": "https://dex.iras.gov.sg/authorize?client_id=storecove&redirect_uri=https%3A%2F%2Fexample.com%2Fsuccess"
}
```

</div>
</details>

<details>
<summary>createC5Deactivation</summary>

<div>

**DEPRECATED.** Initiates a C5 deactivation via the legacy redirect flow. Use `deactivateC5Redirect` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `legalEntityId` | <code>int</code> | Yes | The id of the LegalEntity for which to create the C5DeactivationRequest |
| `payload` | <code>C5DeactivationRequest</code> | Yes | The C5DeactivationRequest to initiate |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request |

**Returns:** `C5DeactivationResponse|error`

**Sample code:**

```ballerina
storecove:C5DeactivationResponse response = check storecoveClient->createC5Deactivation(42, {
    scheme: "SG:UEN",
    superscheme: "iso6523-actorid-upis",
    identifier: "200000001R",
    flowType: "flow_redirect",
    clientRedirectSuccessUrl: "https://example.com/success",
    clientRedirectFailUrl: "https://example.com/fail",
    simulate: false
});
```

**Sample response:**

```json
{
  "redirect_url": "https://dex.iras.gov.sg/deauthorize?client_id=storecove&redirect_uri=https%3A%2F%2Fexample.com%2Fsuccess"
}
```

</div>
</details>