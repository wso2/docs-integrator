---
connector: true
connector_name: "cloudmersive.barcode"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Cloudmersive Barcode connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides barcode scanning, advanced AI recognition, EAN product lookup, barcode image generation, and batch job management via the Cloudmersive Barcode API. |

---

## Client

Provides barcode scanning, EAN product lookup, barcode image generation, and asynchronous batch processing operations via the Cloudmersive Barcode API.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apikey` | <code>string</code> | Required | API Key Authentication |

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; when enabled, `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/cloudmersive.barcode;

barcode:ApiKeysConfig config = {
    apikey: "<API_KEY>"
};
barcode:Client barcodeClient = check new (config);
```

### Operations

#### EAN Product Lookup

<details>
<summary>lookupEanBarcode</summary>

<div>

Looks up product data for a given EAN barcode value, returning matching product records with the product title and EAN code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Barcode value to look up |

**Returns:** `BarcodeLookupResponse|error`

**Sample code:**

```ballerina
barcode:BarcodeLookupResponse result = check barcodeClient->lookupEanBarcode("0012345678905");
```

**Sample response:**

```json
{
  "Successful": true,
  "Matches": [
    {
      "EAN": "0012345678905",
      "Title": "Example Product Name"
    }
  ]
}
```

</div>
</details>

#### Barcode Scanning

<details>
<summary>scanBarcodeImage</summary>

<div>

Scans an image file and recognizes the value and type of a barcode present in the image, supporting over 20 formats including AZTEC, CODABAR, CODE_39, CODE_93, CODE_128, DATA_MATRIX, EAN_8, EAN_13, ITF, MAXICODE, PDF_417, QR_CODE, RSS_14, RSS_EXPANDED, UPC_A, UPC_E, and others.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanBarcodeImageRequest</code> | Yes | Image file to scan; `imageFile.fileContent` holds the raw image bytes and `imageFile.fileName` the file name |

**Returns:** `BarcodeScanResult|error`

**Sample code:**

```ballerina
barcode:BarcodeScanResult result = check barcodeClient->scanBarcodeImage({
    imageFile: {fileContent: imageBytes, fileName: "barcode.png"}
});
```

**Sample response:**

```json
{
  "RawText": "012345678905",
  "Successful": true,
  "BarcodeType": "EAN_13"
}
```

</div>
</details>

<details>
<summary>scanBarcodeImageAdvanced</summary>

<div>

Performs advanced AI-powered scanning of an image to detect and recognize one or more barcodes of any supported type in a single pass, returning the count and details of all barcodes found.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanBarcodeImageRequest</code> | Yes | Image file to scan; `imageFile.fileContent` holds the raw image bytes and `imageFile.fileName` the file name |

**Returns:** `BarcodeAdvancedScanResult|error`

**Sample code:**

```ballerina
barcode:BarcodeAdvancedScanResult result = check barcodeClient->scanBarcodeImageAdvanced({
    imageFile: {fileContent: imageBytes, fileName: "barcodes.png"}
});
```

**Sample response:**

```json
{
  "BarcodeCount": 2,
  "ResultBarcodes": [
    {
      "RawText": "012345678905",
      "BarcodeType": "EAN_13"
    },
    {
      "RawText": "https://example.com",
      "BarcodeType": "QR_CODE"
    }
  ],
  "Successful": true
}
```

</div>
</details>

<details>
<summary>scanQrBarcodeImageAdvanced</summary>

<div>

Performs advanced AI-powered scanning specifically targeting QR codes in an image, with optional preprocessing and recognition mode controls to tune accuracy and unrotation behaviour.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanBarcodeImageRequest</code> | Yes | Image file to scan; `imageFile.fileContent` holds the raw image bytes and `imageFile.fileName` the file name |
| `headers.preprocessing` | <code>string</code> | No | Preprocessing mode; possible values are `None`, `SmoothEdges`, `SmoothEdgesPlus`, and `Auto` (default, includes automatic image enhancement and unrotation) |
| `headers.recognitionMode` | <code>string</code> | No | Recognition mode; possible values are `Advanced` (default) and `Advanced2`, which provides the most advanced available barcode recognition |

**Returns:** `BarcodeScanQRAdvancedResult|error`

**Sample code:**

```ballerina
barcode:BarcodeScanQRAdvancedResult result = check barcodeClient->scanQrBarcodeImageAdvanced(
    {imageFile: {fileContent: imageBytes, fileName: "qr.png"}},
    {preprocessing: "Auto", recognitionMode: "Advanced"}
);
```

**Sample response:**

```json
{
  "BarcodeCount": 1,
  "ResultBarcodes": [
    {
      "RawText": "https://example.com"
    }
  ],
  "Successful": true
}
```

</div>
</details>

#### Batch Job Management

<details>
<summary>createQrScanBatchJob</summary>

<div>

Submits a QR code recognition request as an asynchronous batch job and returns a job ID that can be used with `getBatchJobStatus` to poll for the completed result.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanBarcodeImageRequest</code> | Yes | Image file to scan; `imageFile.fileContent` holds the raw image bytes and `imageFile.fileName` the file name |
| `headers.preprocessing` | <code>string</code> | No | Preprocessing mode; possible values are `None`, `SmoothEdges`, `SmoothEdgesPlus`, and `Auto` (default, includes automatic image enhancement and unrotation) |
| `headers.recognitionMode` | <code>string</code> | No | Recognition mode; possible values are `Advanced` (default) and `Advanced2`, which provides the most advanced available barcode recognition |

**Returns:** `BarcodeBatchJobResult|error`

**Sample code:**

```ballerina
barcode:BarcodeBatchJobResult result = check barcodeClient->createQrScanBatchJob(
    {imageFile: {fileContent: imageBytes, fileName: "qr.png"}},
    {preprocessing: "Auto", recognitionMode: "Advanced"}
);
```

**Sample response:**

```json
{
  "AsyncJobID": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>getBatchJobStatus</summary>

<div>

Retrieves the current status and, once completed, the full QR scan result of a previously submitted batch job identified by its async job ID. The `AsyncJobStatus` field returns `STARTED` while processing and `COMPLETED` when done.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.asyncJobID` | <code>string</code> | Yes | Job ID for the batch job to get the status of |

**Returns:** `BarcodeBatchJobStatusResult|error`

**Sample code:**

```ballerina
barcode:BarcodeBatchJobStatusResult result = check barcodeClient->getBatchJobStatus(
    asyncJobID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
);
```

**Sample response:**

```json
{
  "AsyncJobID": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "AsyncJobStatus": "COMPLETED",
  "Successful": true,
  "QRScanResult": {
    "BarcodeCount": 1,
    "ResultBarcodes": [
      {
        "RawText": "https://example.com"
      }
    ],
    "Successful": true
  }
}
```

</div>
</details>

#### Barcode Generation

<details>
<summary>generateQrCode</summary>

<div>

Generates a QR code barcode image as a PNG file from the given text value, with optional width and height dimensions in pixels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | QR code text to convert into the QR code barcode |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateQrCode("https://example.com", {width: 300, height: 300});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>

<details>
<summary>generateUpcABarcode</summary>

<div>

Generates a UPC-A barcode image as a PNG file from the given barcode value, with optional image dimensions and label display control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | UPC-A barcode value to generate from |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |
| `headers.includeLabel` | <code>boolean</code> | No | Show text label on the image of the barcode value; default is true |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateUpcABarcode("012345678905", {width: 300, height: 150, includeLabel: true});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>

<details>
<summary>generateUpcEBarcode</summary>

<div>

Generates a UPC-E barcode image as a PNG file from the given barcode value, with optional image dimensions and label display control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | UPC-E barcode value to generate from |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |
| `headers.includeLabel` | <code>boolean</code> | No | Show text label on the image of the barcode value; default is true |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateUpcEBarcode("01234565", {width: 300, height: 150, includeLabel: true});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>

<details>
<summary>generateEan13Barcode</summary>

<div>

Generates an EAN-13 barcode image as a PNG file from the given barcode value, with optional image dimensions and label display control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Barcode value to generate from |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |
| `headers.includeLabel` | <code>boolean</code> | No | Show text label on the image of the barcode value; default is true |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateEan13Barcode("0012345678905", {width: 300, height: 150, includeLabel: true});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>

<details>
<summary>generateEan8Barcode</summary>

<div>

Generates an EAN-8 barcode image as a PNG file from the given barcode value, with optional image dimensions and label display control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Barcode value to generate from |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |
| `headers.includeLabel` | <code>boolean</code> | No | Show text label on the image of the barcode value; default is true |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateEan8Barcode("01234565", {width: 200, height: 100, includeLabel: true});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>

<details>
<summary>generateCode128Barcode</summary>

<div>

Generates a Code 128 barcode image as a PNG file from the given barcode value, with optional image dimensions and label display control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Barcode value to generate from |
| `headers.width` | <code>int</code> | No | Width of the barcode in pixels; minimum value of 10 |
| `headers.height` | <code>int</code> | No | Height of the barcode in pixels; minimum value of 10 |
| `headers.includeLabel` | <code>boolean</code> | No | Show text label on the image of the barcode value; default is true |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check barcodeClient->generateCode128Barcode("ABC-12345", {width: 300, height: 150, includeLabel: true});
```

**Sample response:**

```
PNG binary image data (byte array)
```

</div>
</details>