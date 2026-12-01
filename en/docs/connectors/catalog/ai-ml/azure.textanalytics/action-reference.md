---
connector: true
connector_name: "azure.textanalytics"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Azure Text Analytics connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Detect languages, analyze sentiment, extract key phrases and recognize entities, personal information and linked entities in text, and run long-running analysis and healthcare jobs through the Text Analytics REST API 3.1. |

---

## Client

The `Client` connects to the Text Analytics REST API 3.1 (`https://westus.api.cognitive.microsoft.com/text/analytics/v3.1` by default). It exposes 11 operations.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `ocpApimSubscriptionKey` | <code>string</code> | Required | Azure Cognitive Services subscription key supplied in the Ocp-Apim-Subscription-Key header |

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
import ballerinax/azure.textanalytics;

configurable string subscriptionKey = ?;
configurable string serviceUrl = ?;

final textanalytics:Client textAnalyticsClient = check new ({ocpApimSubscriptionKey: subscriptionKey}, serviceUrl = serviceUrl);
```

### Operations

#### Analyze

<details>
<summary>submitAnalysisJob</summary>

<div>

Submit analysis job.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AnalyzeBatchInput</code> | Yes | Collection of documents to analyze and tasks to execute. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check textAnalyticsClient->submitAnalysisJob({analysisInput: {documents: [{id: "1", language: "en", text: "The new support portal is fast and easy to use."}]}, tasks: {keyPhraseExtractionTasks: [{}]}, displayName: "Feedback analysis"});
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>getAnalysisJob</summary>

<div>

Get analysis status and results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | Job ID for Analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | (Optional) Set the number of elements to offset in the response. When both $top and $skip are specified, $skip is applied first. Defaults to `0`. |
| `top` | <code>int</code> | No | (Optional) Set the maximum number of results per task. When both $top and $skip are specified, $skip is applied first. Defaults to `20`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |

**Returns:** `AnalyzeJobState|error`

**Sample code:**

```ballerina
textanalytics:AnalyzeJobState result = check textAnalyticsClient->getAnalysisJob("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "jobId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastUpdateDateTime": "2026-01-15T00:00:00",
  "createdDateTime": "2026-01-15T00:00:00",
  "status": "notStarted",
  "tasks": {
    "total": 1,
    "inProgress": 1,
    "completed": 1,
    "failed": 1
  },
  "expirationDateTime": "2026-01-15T00:00:00"
}
```

</div>
</details>

#### Entities

<details>
<summary>getHealthcareJob</summary>

<div>

Get healthcare analysis job status and results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | Job ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | (Optional) Set the number of elements to offset in the response. When both $top and $skip are specified, $skip is applied first. Defaults to `0`. |
| `top` | <code>int</code> | No | (Optional) Set the maximum number of results per task. When both $top and $skip are specified, $skip is applied first. Defaults to `20`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |

**Returns:** `HealthcareJobState|error`

**Sample code:**

```ballerina
textanalytics:HealthcareJobState result = check textAnalyticsClient->getHealthcareJob("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "jobId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastUpdateDateTime": "2026-01-15T00:00:00",
  "createdDateTime": "2026-01-15T00:00:00",
  "status": "notStarted",
  "expirationDateTime": "2026-01-15T00:00:00",
  "results": {
    "documents": [
      {
        "entities": [
          {
            "confidenceScore": 100.00,
            "offset": 1,
            "length": 1,
            "text": "string",
            "category": "string"
          }
        ],
        "warnings": [
          {
            "code": "200",
            "message": "string"
          }
        ],
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "relations": [
          {
            "relationType": "string",
            "entities": [
              {
                "ref": "string",
                "role": "string"
              }
            ]
          }
        ]
      }
    ],
    "modelVersion": "string",
    "errors": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "error": {
          "code": "200",
          "message": "string"
        }
      }
    ]
  }
}
```

</div>
</details>

<details>
<summary>cancelHealthcareJob</summary>

<div>

Cancel healthcare prediction job.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | Job ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check textAnalyticsClient->cancelHealthcareJob("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>submitHealthcareJob</summary>

<div>

Submit healthcare analysis job.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |
| `stringIndexType` | <code>"TextElement_v8"&#124;"UnicodeCodePoint"&#124;"Utf16CodeUnit"</code> | No | (Optional) Specifies the method used to interpret string offsets. Defaults to Text Elements (Graphemes) according to Unicode v8.0.0. For additional information see https://aka.ms/text-analytics-offsets. Defaults to `"TextElement_v8"`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check textAnalyticsClient->submitHealthcareJob({documents: [{id: "1", language: "en", text: "Patient was prescribed 100mg of aspirin daily."}]});
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>recognizeEntities</summary>

<div>

Named Entity Recognition.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |
| `stringIndexType` | <code>"TextElement_v8"&#124;"UnicodeCodePoint"&#124;"Utf16CodeUnit"</code> | No | (Optional) Specifies the method used to interpret string offsets. Defaults to Text Elements (Graphemes) according to Unicode v8.0.0. For additional information see https://aka.ms/text-analytics-offsets. Defaults to `"TextElement_v8"`. |

**Returns:** `EntitiesResult|error`

**Sample code:**

```ballerina
textanalytics:EntitiesResult result = check textAnalyticsClient->recognizeEntities({documents: [{id: "1", language: "en", text: "The new support portal is fast and easy to use."}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "entities": [
        {
          "confidenceScore": 100.00,
          "offset": 1,
          "length": 1,
          "text": "string",
          "category": "string"
        }
      ],
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>

<details>
<summary>recognizePiiEntities</summary>

<div>

Entities containing personal information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `domain` | <code>string</code> | No | (Optional) if specified, will set the PII domain to include only a subset of the entity categories. Possible values include: 'PHI', 'none'. |
| `piiCategories` | <code>("ABARoutingNumber"&#124;"ARNationalIdentityNumber"&#124;"AUBankAccountNumber"&#124;"AUDriversLicenseNumber"&#124;"AUMedicalAccountNumber"&#124;"AUPassportNumber"&#124;"AUTaxFileNumber"&#124;"AUBusinessNumber"&#124;"AUCompanyNumber"&#124;"ATIdentityCard"&#124;"ATTaxIdentificationNumber"&#124;"ATValueAddedTaxNumber"&#124;"AzureDocumentDBAuthKey"&#124;"AzureIAASDatabaseConnectionAndSQLString"&#124;"AzureIoTConnectionString"&#124;"AzurePublishSettingPassword"&#124;"AzureRedisCacheString"&#124;"AzureSAS"&#124;"AzureServiceBusString"&#124;"AzureStorageAccountKey"&#124;"AzureStorageAccountGeneric"&#124;"BENationalNumber"&#124;"BENationalNumberV2"&#124;"BEValueAddedTaxNumber"&#124;"BRCPFNumber"&#124;"BRLegalEntityNumber"&#124;"BRNationalIDRG"&#124;"BGUniformCivilNumber"&#124;"CABankAccountNumber"&#124;"CADriversLicenseNumber"&#124;"CAHealthServiceNumber"&#124;"CAPassportNumber"&#124;"CAPersonalHealthIdentification"&#124;"CASocialInsuranceNumber"&#124;"CLIdentityCardNumber"&#124;"CNResidentIdentityCardNumber"&#124;"CreditCardNumber"&#124;"HRIdentityCardNumber"&#124;"HRNationalIDNumber"&#124;"HRPersonalIdentificationNumber"&#124;"HRPersonalIdentificationOIBNumberV2"&#124;"CYIdentityCard"&#124;"CYTaxIdentificationNumber"&#124;"CZPersonalIdentityNumber"&#124;"CZPersonalIdentityV2"&#124;"DKPersonalIdentificationNumber"&#124;"DKPersonalIdentificationV2"&#124;"DrugEnforcementAgencyNumber"&#124;"EEPersonalIdentificationCode"&#124;"EUDebitCardNumber"&#124;"EUDriversLicenseNumber"&#124;"EUGPSCoordinates"&#124;"EUNationalIdentificationNumber"&#124;"EUPassportNumber"&#124;"EUSocialSecurityNumber"&#124;"EUTaxIdentificationNumber"&#124;"FIEuropeanHealthNumber"&#124;"FINationalID"&#124;"FINationalIDV2"&#124;"FIPassportNumber"&#124;"FRDriversLicenseNumber"&#124;"FRHealthInsuranceNumber"&#124;"FRNationalID"&#124;"FRPassportNumber"&#124;"FRSocialSecurityNumber"&#124;"FRTaxIdentificationNumber"&#124;"FRValueAddedTaxNumber"&#124;"DEDriversLicenseNumber"&#124;"DEPassportNumber"&#124;"DEIdentityCardNumber"&#124;"DETaxIdentificationNumber"&#124;"DEValueAddedNumber"&#124;"GRNationalIDCard"&#124;"GRNationalIDV2"&#124;"GRTaxIdentificationNumber"&#124;"HKIdentityCardNumber"&#124;"HUValueAddedNumber"&#124;"HUPersonalIdentificationNumber"&#124;"HUTaxIdentificationNumber"&#124;"INPermanentAccount"&#124;"INUniqueIdentificationNumber"&#124;"IDIdentityCardNumber"&#124;"InternationalBankingAccountNumber"&#124;"IEPersonalPublicServiceNumber"&#124;"IEPersonalPublicServiceNumberV2"&#124;"ILBankAccountNumber"&#124;"ILNationalID"&#124;"ITDriversLicenseNumber"&#124;"ITFiscalCode"&#124;"ITValueAddedTaxNumber"&#124;"JPBankAccountNumber"&#124;"JPDriversLicenseNumber"&#124;"JPPassportNumber"&#124;"JPResidentRegistrationNumber"&#124;"JPSocialInsuranceNumber"&#124;"JPMyNumberCorporate"&#124;"JPMyNumberPersonal"&#124;"JPResidenceCardNumber"&#124;"LVPersonalCode"&#124;"LTPersonalCode"&#124;"LUNationalIdentificationNumberNatural"&#124;"LUNationalIdentificationNumberNonNatural"&#124;"MYIdentityCardNumber"&#124;"MTIdentityCardNumber"&#124;"MTTaxIDNumber"&#124;"NLCitizensServiceNumber"&#124;"NLCitizensServiceNumberV2"&#124;"NLTaxIdentificationNumber"&#124;"NLValueAddedTaxNumber"&#124;"NZBankAccountNumber"&#124;"NZDriversLicenseNumber"&#124;"NZInlandRevenueNumber"&#124;"NZMinistryOfHealthNumber"&#124;"NZSocialWelfareNumber"&#124;"NOIdentityNumber"&#124;"PHUnifiedMultiPurposeIDNumber"&#124;"PLIdentityCard"&#124;"PLNationalID"&#124;"PLNationalIDV2"&#124;"PLPassportNumber"&#124;"PLTaxIdentificationNumber"&#124;"PLREGONNumber"&#124;"PTCitizenCardNumber"&#124;"PTCitizenCardNumberV2"&#124;"PTTaxIdentificationNumber"&#124;"ROPersonalNumericalCode"&#124;"RUPassportNumberDomestic"&#124;"RUPassportNumberInternational"&#124;"SANationalID"&#124;"SGNationalRegistrationIdentityCardNumber"&#124;"SKPersonalNumber"&#124;"SITaxIdentificationNumber"&#124;"SIUniqueMasterCitizenNumber"&#124;"ZAIdentificationNumber"&#124;"KRResidentRegistrationNumber"&#124;"ESDNI"&#124;"ESSocialSecurityNumber"&#124;"ESTaxIdentificationNumber"&#124;"SQLServerConnectionString"&#124;"SENationalID"&#124;"SENationalIDV2"&#124;"SEPassportNumber"&#124;"SETaxIdentificationNumber"&#124;"SWIFTCode"&#124;"CHSocialSecurityNumber"&#124;"TWNationalID"&#124;"TWPassportNumber"&#124;"TWResidentCertificate"&#124;"THPopulationIdentificationCode"&#124;"TRNationalIdentificationNumber"&#124;"UKDriversLicenseNumber"&#124;"UKElectoralRollNumber"&#124;"UKNationalHealthNumber"&#124;"UKNationalInsuranceNumber"&#124;"UKUniqueTaxpayerNumber"&#124;"USUKPassportNumber"&#124;"USBankAccountNumber"&#124;"USDriversLicenseNumber"&#124;"USIndividualTaxpayerIdentification"&#124;"USSocialSecurityNumber"&#124;"UAPassportNumberDomestic"&#124;"UAPassportNumberInternational"&#124;"Organization"&#124;"Email"&#124;"URL"&#124;"Age"&#124;"PhoneNumber"&#124;"IPAddress"&#124;"Date"&#124;"Person"&#124;"Address"&#124;"All"&#124;"Default")[]</code> | No | (Optional) describes the PII categories to return. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |
| `stringIndexType` | <code>"TextElement_v8"&#124;"UnicodeCodePoint"&#124;"Utf16CodeUnit"</code> | No | (Optional) Specifies the method used to interpret string offsets. Defaults to Text Elements (Graphemes) according to Unicode v8.0.0. For additional information see https://aka.ms/text-analytics-offsets. Defaults to `"TextElement_v8"`. |

**Returns:** `PiiResult|error`

**Sample code:**

```ballerina
textanalytics:PiiResult result = check textAnalyticsClient->recognizePiiEntities({documents: [{id: "1", language: "en", text: "Contact Alex Smith at alex.smith@example.com."}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "redactedText": "string",
      "entities": [
        {
          "confidenceScore": 100.00,
          "offset": 1,
          "length": 1,
          "text": "string",
          "category": "string"
        }
      ],
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>

<details>
<summary>linkEntities</summary>

<div>

Linked entities from a well known knowledge base.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |
| `stringIndexType` | <code>"TextElement_v8"&#124;"UnicodeCodePoint"&#124;"Utf16CodeUnit"</code> | No | (Optional) Specifies the method used to interpret string offsets. Defaults to Text Elements (Graphemes) according to Unicode v8.0.0. For additional information see https://aka.ms/text-analytics-offsets. Defaults to `"TextElement_v8"`. |

**Returns:** `EntityLinkingResult|error`

**Sample code:**

```ballerina
textanalytics:EntityLinkingResult result = check textAnalyticsClient->linkEntities({documents: [{id: "1", language: "en", text: "The new support portal is fast and easy to use."}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "entities": [
        {
          "name": "Sample name",
          "language": "string",
          "matches": [
            {
              "confidenceScore": 100.00,
              "offset": 1,
              "length": 1,
              "text": "string"
            }
          ],
          "dataSource": "string",
          "url": "https://example.com/resource"
        }
      ],
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>

#### Key Phrases

<details>
<summary>extractKeyPhrases</summary>

<div>

Key Phrases.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |

**Returns:** `KeyPhraseResult|error`

**Sample code:**

```ballerina
textanalytics:KeyPhraseResult result = check textAnalyticsClient->extractKeyPhrases({documents: [{id: "1", language: "en", text: "The new support portal is fast and easy to use."}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "keyPhrases": [
        "string"
      ],
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>

#### Languages

<details>
<summary>detectLanguage</summary>

<div>

Detect Language.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LanguageBatchInput</code> | Yes | Collection of documents to analyze for language endpoint. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |

**Returns:** `LanguageResult|error`

**Sample code:**

```ballerina
textanalytics:LanguageResult result = check textAnalyticsClient->detectLanguage({documents: [{id: "1", text: "Hello world"}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "detectedLanguage": {
        "confidenceScore": 100.00,
        "iso6391Name": "Sample name",
        "name": "Sample name"
      },
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>

#### Sentiment

<details>
<summary>analyzeSentiment</summary>

<div>

Sentiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MultiLanguageBatchInput</code> | Yes | Collection of documents to analyze. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `showStats` | <code>boolean</code> | No | (Optional) if set to true, response will contain request and document level statistics. |
| `opinionMining` | <code>boolean</code> | No | (Optional) if set to true, response will contain not only sentiment prediction but also opinion mining (aspect-based sentiment analysis) results. |
| `loggingOptOut` | <code>boolean</code> | No | (Optional) If set to true, you opt-out of having your text input logged for troubleshooting. By default, Text Analytics logs your input text for 48 hours, solely to allow for troubleshooting issues in providing you with the Text Analytics natural language processing functions. Setting this parameter to true, disables input logging and may limit our ability to remediate issues that occur. Please see Cognitive Services Compliance and Privacy notes at https://aka.ms/cs-compliance for additional details, and Microsoft Responsible AI principles at https://www.microsoft.com/en-us/ai/responsible-ai. |
| `modelVersion` | <code>string</code> | No | (Optional) This value indicates which model will be used for scoring. If a model-version is not specified, the API should default to the latest, non-preview version. |
| `stringIndexType` | <code>"TextElement_v8"&#124;"UnicodeCodePoint"&#124;"Utf16CodeUnit"</code> | No | (Optional) Specifies the method used to interpret string offsets. Defaults to Text Elements (Graphemes) according to Unicode v8.0.0. For additional information see https://aka.ms/text-analytics-offsets. Defaults to `"TextElement_v8"`. |

**Returns:** `SentimentResponse|error`

**Sample code:**

```ballerina
textanalytics:SentimentResponse result = check textAnalyticsClient->analyzeSentiment({documents: [{id: "1", language: "en", text: "The new support portal is fast and easy to use."}]});
```

**Sample response:**

```json
{
  "documents": [
    {
      "sentiment": "positive",
      "sentences": [
        {
          "sentiment": "positive",
          "offset": 1,
          "length": 1,
          "text": "string",
          "confidenceScores": {
            "negative": 100.00,
            "neutral": 100.00,
            "positive": 100.00
          }
        }
      ],
      "warnings": [
        {
          "code": "200",
          "message": "string"
        }
      ],
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "confidenceScores": {
        "negative": 100.00,
        "neutral": 100.00,
        "positive": 100.00
      }
    }
  ],
  "modelVersion": "string",
  "errors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "error": {
        "code": "200",
        "message": "string"
      }
    }
  ],
  "statistics": {
    "documentsCount": 1,
    "erroneousDocumentsCount": 1,
    "validDocumentsCount": 1,
    "transactionsCount": 1
  }
}
```

</div>
</details>
