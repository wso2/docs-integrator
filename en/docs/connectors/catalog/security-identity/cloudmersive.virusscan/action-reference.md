---
connector: true
connector_name: "cloudmersive.virusscan"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Virus Scan connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Scan files, websites, and cloud storage objects for viruses, malware, and content threats |

---

## Client

The `Client` connects to the Cloudmersive Virus Scan API and provides operations to scan files, websites, and cloud storage objects for viruses, malware, and content policy violations.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apikey` | <code>string</code> | Required | API key for Cloudmersive authentication |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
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
configurable string apiKey = ?;

final virusscan:Client virusscanClient = check new ({apikey: apiKey});
```

### Operations

#### File Scanning

<details>
<summary>scanFile</summary>

<div>

Scans an uploaded file for viruses and malware using signature-based detection and returns whether the file is clean along with the names of any identified threats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inputFile.fileContent` | <code>byte[]</code> | Yes | File content as bytes |
| `inputFile.fileName` | <code>string</code> | Yes | Name of the file being scanned |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `VirusScanResult|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("document.pdf");
virusscan:VirusScanResult result = check virusscanClient->scanFile({
    inputFile: {fileContent: fileContent, fileName: "document.pdf"}
});
```

**Sample response:**

```json
{
  "CleanResult": true,
  "FoundViruses": []
}
```

</div>
</details>

<details>
<summary>scanFileAdvanced</summary>

<div>

Performs an advanced virus scan on an uploaded file, applying configurable content policy rules that can block executables, scripts, macros, HTML, unsafe archives, and other high-risk content types in addition to signature-based virus detection. Returns detailed threat findings and content analysis information including the verified file format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inputFile.fileContent` | <code>byte[]</code> | Yes | File content as bytes |
| `inputFile.fileName` | <code>string</code> | Yes | Name of the file being scanned |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files (program code); default is false (recommended) |
| `fileName` | <code>string</code> | No | Optional override for the original file name used in the scan |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents such as Word and Excel files; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities embedded in XML files; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files such as PHP, Python, BAT, and JS files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files such as a PDF that is not a valid PDF; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats, e.g. `.pdf,.docx,.png`; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `options` | <code>string</code> | No | Comma-separated configuration operations; for example, `permitJavascriptAndHtmlInPDFs`, `blockOfficeXmlOleEmbeddedFile`, `scanMultipartFile`; default is no options |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats in JSON and other serialization files; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects which can contain vulnerabilities; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted or undesired actions that execute or open content when the file is viewed; default is false (recommended) |

**Returns:** `VirusScanAdvancedResult|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("document.pdf");
virusscan:VirusScanAdvancedResult result = check virusscanClient->scanFileAdvanced(
    {inputFile: {fileContent: fileContent, fileName: "document.pdf"}},
    {allowExecutables: false, allowScripts: false, allowMacros: false, allowHtml: false}
);
```

**Sample response:**

```json
{
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsScript": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "ContainsUnwantedAction": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "VerifiedFileFormat": "PDF",
  "ContentInformation": {
    "Hash_SHA1": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "ContainsJSON": false,
    "ContainsXML": false,
    "ContainsImage": false,
    "IsAuthenticodeSigned": false,
    "RelevantSubfileName": null,
    "RelevantSubfileHash_SHA1": null
  }
}
```

</div>
</details>

#### Website Scanning

<details>
<summary>scanWebsite</summary>

<div>

Scans a website URL for malicious content including malware, phishing pages, and forced-download threats, and returns the threat type detected along with the HTTP response code from the target server.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `url` | <code>string</code> | No | URL of the website to scan; should begin with `http://` or `https://` |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `WebsiteScanResult|error`

**Sample code:**

```ballerina
virusscan:WebsiteScanResult result = check virusscanClient->scanWebsite({
    url: "https://example.com"
});
```

**Sample response:**

```json
{
  "CleanResult": true,
  "WebsiteThreatType": "None",
  "WebsiteHttpResponseCode": 200,
  "FoundViruses": []
}
```

</div>
</details>

#### Azure Blob Storage Scanning

<details>
<summary>scanAzureBlob</summary>

<div>

Scans a file stored in Azure Blob Storage for viruses and malware in-place without requiring it to be downloaded first, returning whether the blob is clean along with any identified threats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `connectionString` | <code>string</code> | Yes | Connection string for the Azure Blob Storage Account; available from the Access Keys tab of the Storage Account blade in the Azure Portal |
| `containerName` | <code>string</code> | Yes | Name of the Blob container within the Azure Blob Storage account |
| `blobPath` | <code>string</code> | Yes | Path to the blob within the container, such as `hello.pdf` or `/folder/subfolder/world.pdf`; use `base64:` prefix for paths with Unicode characters |

**Returns:** `CloudStorageVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageVirusScanResult result = check virusscanClient->scanAzureBlob({
    connectionString: "<AZURE_CONNECTION_STRING>",
    containerName: "my-container",
    blobPath: "uploads/document.pdf"
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "ContainsContentModerationRejection": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 102400,
  "ErrorDetailedDescription": null
}
```

</div>
</details>

<details>
<summary>scanAzureBlobAdvanced</summary>

<div>

Performs an advanced virus scan on a file stored in Azure Blob Storage, applying configurable content policy rules in addition to signature-based virus detection, and returns detailed threat findings and content analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `connectionString` | <code>string</code> | Yes | Connection string for the Azure Blob Storage Account |
| `containerName` | <code>string</code> | Yes | Name of the Blob container within the Azure Blob Storage account |
| `blobPath` | <code>string</code> | Yes | Path to the blob within the container; use `base64:` prefix for paths with Unicode characters |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files; default is false (recommended) |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `options` | <code>string</code> | No | Comma-separated configuration operations; for example, `permitJavascriptAndHtmlInPDFs`, `blockOfficeXmlOleEmbeddedFile`, `scanMultipartFile`; default is no options |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted actions that execute or open content; default is false (recommended) |

**Returns:** `CloudStorageAdvancedVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageAdvancedVirusScanResult result = check virusscanClient->scanAzureBlobAdvanced({
    connectionString: "<AZURE_CONNECTION_STRING>",
    containerName: "my-container",
    blobPath: "uploads/document.pdf",
    allowExecutables: false,
    allowScripts: false,
    allowMacros: false
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 102400,
  "ErrorDetailedDescription": null,
  "ContentInformation": {
    "Hash_SHA1": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "ContainsJSON": false,
    "ContainsXML": false,
    "ContainsImage": false,
    "IsAuthenticodeSigned": false
  }
}
```

</div>
</details>

<details>
<summary>scanAzureBlobAdvancedBatchJob</summary>

<div>

Initiates an asynchronous advanced virus scan of a file stored in Azure Blob Storage as a batch job and returns a job ID that can be used to poll for the scan result via `getAsyncJobStatus`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `connectionString` | <code>string</code> | Yes | Connection string for the Azure Blob Storage Account |
| `containerName` | <code>string</code> | Yes | Name of the Blob container within the Azure Blob Storage account |
| `blobPath` | <code>string</code> | Yes | Path to the blob within the container; use `base64:` prefix for paths with Unicode characters |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files; default is false (recommended) |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `options` | <code>string</code> | No | Comma-separated configuration operations; for example, `permitJavascriptAndHtmlInPDFs`, `blockOfficeXmlOleEmbeddedFile`, `scanMultipartFile`; default is no options |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted actions that execute or open content; default is false (recommended) |

**Returns:** `ScanCloudStorageBatchJobCreateResult|error`

**Sample code:**

```ballerina
virusscan:ScanCloudStorageBatchJobCreateResult result = check virusscanClient->scanAzureBlobAdvancedBatchJob({
    connectionString: "<AZURE_CONNECTION_STRING>",
    containerName: "my-container",
    blobPath: "uploads/document.pdf",
    allowExecutables: false
});
```

**Sample response:**

```json
{
  "Successful": true,
  "AsyncJobID": "7a4c0b3e-f1d2-4a56-89bc-1234567890ab"
}
```

</div>
</details>

#### AWS S3 Scanning

<details>
<summary>scanAwsS3File</summary>

<div>

Scans a file stored in an AWS S3 bucket for viruses and malware in-place without requiring it to be downloaded first, returning whether the file is clean along with any identified threats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bucketRegion` | <code>string</code> | Yes | Name of the region of the S3 bucket, such as `US-East-1` |
| `bucketName` | <code>string</code> | Yes | Name of the S3 bucket |
| `keyName` | <code>string</code> | Yes | Key name (file name) of the file in S3 to scan; use `base64:` prefix for key names with Unicode characters |
| `accessKey` | <code>string</code> | Yes | AWS S3 access key for the S3 bucket |
| `secretKey` | <code>string</code> | Yes | AWS S3 secret key for the S3 bucket |
| `roleArn` | <code>string</code> | No | Optional Role ARN for STS Credential-based access; use `base64:` prefix for role ARNs with Unicode characters |

**Returns:** `CloudStorageVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageVirusScanResult result = check virusscanClient->scanAwsS3File({
    bucketRegion: "us-east-1",
    bucketName: "my-bucket",
    keyName: "uploads/document.pdf",
    accessKey: "<AWS_ACCESS_KEY>",
    secretKey: "<AWS_SECRET_KEY>"
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "ContainsContentModerationRejection": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 204800,
  "ErrorDetailedDescription": null
}
```

</div>
</details>

<details>
<summary>scanAwsS3FileAdvanced</summary>

<div>

Performs an advanced virus scan on a file stored in an AWS S3 bucket, applying configurable content policy rules in addition to signature-based virus detection, and returns detailed threat findings and content analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bucketRegion` | <code>string</code> | Yes | Name of the region of the S3 bucket, such as `US-East-1` |
| `bucketName` | <code>string</code> | Yes | Name of the S3 bucket |
| `keyName` | <code>string</code> | Yes | Key name (file name) of the file in S3 to scan; use `base64:` prefix for key names with Unicode characters |
| `accessKey` | <code>string</code> | Yes | AWS S3 access key for the S3 bucket |
| `secretKey` | <code>string</code> | Yes | AWS S3 secret key for the S3 bucket |
| `roleArn` | <code>string</code> | No | Optional Role ARN for STS Credential-based access |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files; default is false (recommended) |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `options` | <code>string</code> | No | Comma-separated configuration operations; for example, `permitJavascriptAndHtmlInPDFs`, `blockOfficeXmlOleEmbeddedFile`; default is no options |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted actions that execute or open content; default is false (recommended) |

**Returns:** `CloudStorageAdvancedVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageAdvancedVirusScanResult result = check virusscanClient->scanAwsS3FileAdvanced({
    bucketRegion: "us-east-1",
    bucketName: "my-bucket",
    keyName: "uploads/document.pdf",
    accessKey: "<AWS_ACCESS_KEY>",
    secretKey: "<AWS_SECRET_KEY>",
    allowExecutables: false,
    allowScripts: false,
    allowMacros: false
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 204800,
  "ErrorDetailedDescription": null,
  "ContentInformation": {
    "Hash_SHA1": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "ContainsJSON": false,
    "ContainsXML": false,
    "ContainsImage": false,
    "IsAuthenticodeSigned": false
  }
}
```

</div>
</details>

<details>
<summary>scanAwsS3FileAdvancedBatchJob</summary>

<div>

Initiates an asynchronous advanced virus scan of a file stored in AWS S3 as a batch job and returns a job ID that can be used to poll for the scan result via `getAsyncJobStatus`. Pass AWS S3 credentials and scan options as entries in the generic headers map.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | HTTP headers containing AWS S3 credentials and scan configuration; pass keys such as `bucketRegion`, `bucketName`, `keyName`, `accessKey`, and `secretKey` |

**Returns:** `ScanCloudStorageBatchJobCreateResult|error`

**Sample code:**

```ballerina
virusscan:ScanCloudStorageBatchJobCreateResult result = check virusscanClient->scanAwsS3FileAdvancedBatchJob({
    "bucketRegion": "us-east-1",
    "bucketName": "my-bucket",
    "keyName": "uploads/document.pdf",
    "accessKey": "<AWS_ACCESS_KEY>",
    "secretKey": "<AWS_SECRET_KEY>"
});
```

**Sample response:**

```json
{
  "Successful": true,
  "AsyncJobID": "9b2d1f4a-c3e7-4b89-a012-98765432abcd"
}
```

</div>
</details>

#### Google Cloud Storage Scanning

<details>
<summary>scanGcpStorageFile</summary>

<div>

Scans a file stored in a Google Cloud Platform Storage bucket for viruses and malware in-place using a GCP service account credential, returning whether the file is clean along with any identified threats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bucketName` | <code>string</code> | Yes | Name of the bucket in Google Cloud Storage |
| `objectName` | <code>string</code> | Yes | Name of the object or file in GCP Storage; use `base64:` prefix for names with Unicode characters |
| `jsonCredentialFile.fileContent` | <code>byte[]</code> | Yes | GCP service account JSON credential file content as bytes |
| `jsonCredentialFile.fileName` | <code>string</code> | Yes | File name for the GCP service account JSON credential file |

**Returns:** `CloudStorageVirusScanResult|error`

**Sample code:**

```ballerina
byte[] credentialContent = check io:fileReadBytes("service-account.json");
virusscan:CloudStorageVirusScanResult result = check virusscanClient->scanGcpStorageFile(
    {bucketName: "my-bucket", objectName: "uploads/document.pdf"},
    {jsonCredentialFile: {fileContent: credentialContent, fileName: "service-account.json"}}
);
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "ContainsContentModerationRejection": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 51200,
  "ErrorDetailedDescription": null
}
```

</div>
</details>

<details>
<summary>scanGcpStorageFileAdvanced</summary>

<div>

Performs an advanced virus scan on a file stored in a Google Cloud Platform Storage bucket using a GCP service account credential, applying configurable content policy rules in addition to signature-based virus detection, and returns detailed threat findings and content analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bucketName` | <code>string</code> | Yes | Name of the bucket in Google Cloud Storage |
| `objectName` | <code>string</code> | Yes | Name of the object or file in GCP Storage; use `base64:` prefix for names with Unicode characters |
| `jsonCredentialFile.fileContent` | <code>byte[]</code> | Yes | GCP service account JSON credential file content as bytes |
| `jsonCredentialFile.fileName` | <code>string</code> | Yes | File name for the GCP service account JSON credential file |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files; default is false (recommended) |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `options` | <code>string</code> | No | Comma-separated configuration operations; for example, `permitJavascriptAndHtmlInPDFs`, `blockOfficeXmlOleEmbeddedFile`; default is no options |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted actions that execute or open content; default is false (recommended) |

**Returns:** `CloudStorageAdvancedVirusScanResult|error`

**Sample code:**

```ballerina
byte[] credentialContent = check io:fileReadBytes("service-account.json");
virusscan:CloudStorageAdvancedVirusScanResult result = check virusscanClient->scanGcpStorageFileAdvanced(
    {bucketName: "my-bucket", objectName: "uploads/document.pdf", allowExecutables: false, allowScripts: false},
    {jsonCredentialFile: {fileContent: credentialContent, fileName: "service-account.json"}}
);
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 51200,
  "ErrorDetailedDescription": null,
  "ContentInformation": {
    "Hash_SHA1": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "ContainsJSON": false,
    "ContainsXML": false,
    "ContainsImage": false,
    "IsAuthenticodeSigned": false
  }
}
```

</div>
</details>

<details>
<summary>scanGcpStorageFileAdvancedBatchJob</summary>

<div>

Initiates an asynchronous advanced virus scan of a file stored in Google Cloud Platform Storage as a batch job and returns a job ID that can be used to poll for the scan result via `getAsyncJobStatus`. Pass GCP bucket and object identifiers as entries in the generic headers map.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | HTTP headers containing GCP Storage configuration; pass keys such as `bucketName` and `objectName` |

**Returns:** `ScanCloudStorageBatchJobCreateResult|error`

**Sample code:**

```ballerina
virusscan:ScanCloudStorageBatchJobCreateResult result = check virusscanClient->scanGcpStorageFileAdvancedBatchJob({
    "bucketName": "my-bucket",
    "objectName": "uploads/document.pdf"
});
```

**Sample response:**

```json
{
  "Successful": true,
  "AsyncJobID": "3c8e5a12-d4f6-4c90-b123-abcdef123456"
}
```

</div>
</details>

#### SharePoint Online Scanning

<details>
<summary>scanSharePointOnlineFile</summary>

<div>

Scans a file stored in a SharePoint Online Site Drive for viruses and malware in-place using Azure Active Directory credentials, returning whether the file is clean along with any identified threats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sharepointDomainName` | <code>string</code> | Yes | SharePoint Online domain name, such as `mydomain.sharepoint.com` |
| `siteID` | <code>string</code> | Yes | Site ID (GUID) of the SharePoint site to retrieve the file from |
| `clientID` | <code>string</code> | Yes | Client ID access credentials from the Azure Active Directory portal |
| `clientSecret` | <code>string</code> | Yes | Client Secret access credentials from the Azure Active Directory portal |
| `filePath` | <code>string</code> | Yes | Path to the file within the drive, such as `hello.pdf` or `/folder/subfolder/world.pdf`; use `base64:` prefix for paths with Unicode characters |
| `itemID` | <code>string</code> | No | SharePoint itemID such as a DriveItem Id |
| `tenantID` | <code>string</code> | No | Optional Tenant ID of your Azure Active Directory |

**Returns:** `CloudStorageVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageVirusScanResult result = check virusscanClient->scanSharePointOnlineFile({
    sharepointDomainName: "mydomain.sharepoint.com",
    siteID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    clientID: "<CLIENT_ID>",
    clientSecret: "<CLIENT_SECRET>",
    filePath: "documents/report.pdf"
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "ContainsContentModerationRejection": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 76800,
  "ErrorDetailedDescription": null
}
```

</div>
</details>

<details>
<summary>scanSharePointOnlineFileAdvanced</summary>

<div>

Performs an advanced virus scan on a file stored in a SharePoint Online Site Drive using Azure Active Directory credentials, applying configurable content policy rules in addition to signature-based virus detection, and returns detailed threat findings and content analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sharepointDomainName` | <code>string</code> | Yes | SharePoint Online domain name, such as `mydomain.sharepoint.com` |
| `siteID` | <code>string</code> | Yes | Site ID (GUID) of the SharePoint site to retrieve the file from |
| `clientID` | <code>string</code> | Yes | Client ID access credentials from the Azure Active Directory portal |
| `clientSecret` | <code>string</code> | Yes | Client Secret access credentials from the Azure Active Directory portal |
| `filePath` | <code>string</code> | No | Path to the file within the drive; use `base64:` prefix for paths with Unicode characters |
| `itemID` | <code>string</code> | No | SharePoint itemID such as a DriveItem Id |
| `tenantID` | <code>string</code> | No | Optional Tenant ID of your Azure Active Directory |
| `allowExecutables` | <code>boolean</code> | No | Set to false to block executable files; default is false (recommended) |
| `allowPasswordProtectedFiles` | <code>boolean</code> | No | Set to false to block password-protected and encrypted files; default is false (recommended) |
| `allowMacros` | <code>boolean</code> | No | Set to false to block macros and threats embedded in documents; default is false (recommended) |
| `allowXmlExternalEntities` | <code>boolean</code> | No | Set to false to block XML External Entities; default is false (recommended) |
| `allowHtml` | <code>boolean</code> | No | Set to false to block HTML input in the top-level file; default is false (recommended) |
| `allowScripts` | <code>boolean</code> | No | Set to false to block script files; default is false (recommended) |
| `allowInvalidFiles` | <code>boolean</code> | No | Set to false to block invalid files; default is false (recommended) |
| `restrictFileTypes` | <code>string</code> | No | Comma-separated list of allowed file formats; disabled by default |
| `allowUnsafeArchives` | <code>boolean</code> | No | Set to false to block unsafe archives such as Zip Bombs; default is false (recommended) |
| `allowInsecureDeserialization` | <code>boolean</code> | No | Set to false to block Insecure Deserialization threats; default is false (recommended) |
| `allowOleEmbeddedObject` | <code>boolean</code> | No | Set to false to block OLE embedded objects; default is false (recommended) |
| `allowUnwantedAction` | <code>boolean</code> | No | Set to false to block unwanted actions that execute or open content; default is false (recommended) |

**Returns:** `CloudStorageAdvancedVirusScanResult|error`

**Sample code:**

```ballerina
virusscan:CloudStorageAdvancedVirusScanResult result = check virusscanClient->scanSharePointOnlineFileAdvanced({
    sharepointDomainName: "mydomain.sharepoint.com",
    siteID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    clientID: "<CLIENT_ID>",
    clientSecret: "<CLIENT_SECRET>",
    filePath: "documents/report.pdf",
    allowExecutables: false,
    allowScripts: false,
    allowMacros: false
});
```

**Sample response:**

```json
{
  "Successful": true,
  "CleanResult": true,
  "FoundViruses": [],
  "ContainsExecutable": false,
  "ContainsMacros": false,
  "ContainsHtml": false,
  "ContainsScript": false,
  "ContainsOleEmbeddedObject": false,
  "ContainsXmlExternalEntities": false,
  "ContainsInsecureDeserialization": false,
  "ContainsUnsafeArchive": false,
  "ContainsPasswordProtectedFile": false,
  "ContainsInvalidFile": false,
  "ContainsRestrictedFileFormat": false,
  "VerifiedFileFormat": "PDF",
  "FileSize": 76800,
  "ErrorDetailedDescription": null,
  "ContentInformation": {
    "Hash_SHA1": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "ContainsJSON": false,
    "ContainsXML": false,
    "ContainsImage": false,
    "IsAuthenticodeSigned": false
  }
}
```

</div>
</details>

#### Batch Job Management

<details>
<summary>getAsyncJobStatus</summary>

<div>

Retrieves the current status and, once completed, the full scan result of a previously created cloud storage batch scan job using its async job ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `asyncJobID` | <code>string</code> | Yes | The Async Job ID returned when the batch job was created |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Additional HTTP headers to include in the request |

**Returns:** `ScanCloudStorageJobStatusResult|error`

**Sample code:**

```ballerina
virusscan:ScanCloudStorageJobStatusResult result = check virusscanClient->getAsyncJobStatus(
    asyncJobID = "7a4c0b3e-f1d2-4a56-89bc-1234567890ab"
);
```

**Sample response:**

```json
{
  "Successful": true,
  "AsyncJobID": "7a4c0b3e-f1d2-4a56-89bc-1234567890ab",
  "AsyncJobStatus": "COMPLETED",
  "JobDuration": "PT3S",
  "ErrorMessage": null,
  "Result": {
    "Successful": true,
    "CleanResult": true,
    "FoundViruses": [],
    "ContainsExecutable": false,
    "ContainsMacros": false,
    "ContainsScript": false,
    "ContainsHtml": false,
    "ContainsInvalidFile": false,
    "ContainsRestrictedFileFormat": false,
    "ContainsUnsafeArchive": false,
    "ContainsPasswordProtectedFile": false,
    "VerifiedFileFormat": "PDF",
    "FileSize": 102400,
    "ErrorDetailedDescription": null
  }
}
```

</div>
</details>
