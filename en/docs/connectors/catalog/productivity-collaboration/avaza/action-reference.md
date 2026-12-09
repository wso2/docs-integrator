---
connector: true
connector_name: "avaza"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Avaza connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with all Avaza resources including companies, contacts, projects, tasks, timesheets, expenses, invoices, bills, schedules, users, webhooks, and account settings |

---

## Client

The `avaza:Client` provides access to all Avaza REST API v1 resources, including companies, contacts, projects, tasks, timesheets, expenses, invoices, bills, schedules, webhooks, and account lookups.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Authentication configuration: either a bearer token (personal access token) or OAuth 2.0 refresh token grant |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time (in seconds) to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the circuit breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional and absent fields handled as nilable types |

### Initializing the client

```ballerina
import ballerinax/avaza;

avaza:ConnectionConfig config = {
    auth: {token: "<AVAZA_PERSONAL_ACCESS_TOKEN>"}
};
avaza:Client avazaClient = check new (config);
```

Using OAuth 2.0:

```ballerina
import ballerinax/avaza;

avaza:ConnectionConfig config = {
    auth: {
        clientId: "<CLIENT_ID>",
        clientSecret: "<CLIENT_SECRET>",
        refreshToken: "<REFRESH_TOKEN>"
    }
};
avaza:Client avazaClient = check new (config);
```

### Operations

#### Account

<details>
<summary>getAccount</summary>

<div>

Retrieves configuration details for the authenticated Avaza account, including timesheet settings, currency, branding, and feature flags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AccountDetails|error`

**Sample code:**

```ballerina
avaza:AccountDetails account = check avazaClient->getAccount();
```

**Sample response:**

```json
{
  "AccountName": "Acme Corp",
  "DefaultCurrencyCode": "USD",
  "TimesheetApprovalEnabled": true,
  "TimesheetStartDayOfWeek": 1,
  "ExpenseApprovalEnabled": true,
  "AccountTimezone": "America/New_York"
}
```

</div>
</details>

#### Bills

<details>
<summary>listBills</summary>

<div>

Retrieves a paginated list of supplier bills with line items, status, and address details. Supports filtering by company, status, date ranges, and updated date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListBillsQueries</code> | No | Query parameters: pagination, company filter, status, date range, updated date filter |

**Returns:** `BillList|error`

**Sample code:**

```ballerina
avaza:BillList bills = check avazaClient->listBills();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "Bills": [
    {
      "TransactionID": 1001,
      "BillNumber": "BILL-001",
      "BillDate": "2026-01-15",
      "DueDate": "2026-02-15",
      "Status": "Draft",
      "TotalAmount": 500.00,
      "AmountDue": 500.00,
      "CurrencyCode": "USD"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBill</summary>

<div>

Creates a new draft supplier bill (purchase invoice). Optionally creates a new supplier company and contact if no matching company is found.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewBill</code> | Yes | The request body containing the new bill details including supplier, line items, and dates |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Bill|error`

**Sample code:**

```ballerina
avaza:NewBill newBill = {
    companyIDFK: 123,
    billDate: "2026-01-15",
    lineItems: [{description: "Consulting services", quantity: 1d, unitPrice: 500d, inventoryItemIDFK: 1}]
};
avaza:Bill bill = check avazaClient->createBill(newBill);
```

**Sample response:**

```json
{
  "TransactionID": 1002,
  "BillNumber": "BILL-002",
  "BillDate": "2026-01-15",
  "DueDate": "2026-02-15",
  "Status": "Draft",
  "TotalAmount": 500.00,
  "AmountDue": 500.00,
  "CurrencyCode": "USD"
}
```

</div>
</details>

<details>
<summary>getBill</summary>

<div>

Retrieves a single supplier bill by its Transaction ID, including line items, issuer/recipient address details, and web links.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Bill Transaction ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Bill|error`

**Sample code:**

```ballerina
avaza:Bill bill = check avazaClient->getBill(1001);
```

**Sample response:**

```json
{
  "TransactionID": 1001,
  "BillNumber": "BILL-001",
  "BillDate": "2026-01-15",
  "DueDate": "2026-02-15",
  "Status": "Draft",
  "TotalAmount": 500.00,
  "AmountDue": 500.00,
  "CurrencyCode": "USD",
  "LineItems": [
    {
      "TransactionLineItemID": 2001,
      "Description": "Consulting services",
      "Quantity": 1.0,
      "UnitPrice": 500.00,
      "Total": 500.00
    }
  ]
}
```

</div>
</details>

#### Bill Payments

<details>
<summary>listBillPayments</summary>

<div>

Retrieves a paginated list of supplier bill payments, including payment allocations to specific bills.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListBillPaymentsQueries</code> | No | Query parameters: pagination and date filters |

**Returns:** `BillPaymentList|error`

**Sample code:**

```ballerina
avaza:BillPaymentList billPayments = check avazaClient->listBillPayments();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "BillPayments": [
    {
      "TransactionID": 3001,
      "PaymentDate": "2026-01-20",
      "Amount": 500.00,
      "CurrencyCode": "USD",
      "PaymentMethod": "Bank Transfer"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createBillPayment</summary>

<div>

Records a new supplier bill payment. Optionally include allocations to apply the payment against specific bills.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewBillPayment</code> | Yes | The request body containing the new bill payment details including amount, supplier, and optional allocations |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BillPayment|error`

**Sample code:**

```ballerina
avaza:NewBillPayment newPayment = {
    companyIDFK: 123,
    paymentDate: "2026-01-20",
    amount: 500.00d
};
avaza:BillPayment payment = check avazaClient->createBillPayment(newPayment);
```

**Sample response:**

```json
{
  "TransactionID": 3002,
  "PaymentDate": "2026-01-20",
  "Amount": 500.00,
  "CurrencyCode": "USD",
  "Allocations": []
}
```

</div>
</details>

<details>
<summary>getBillPayment</summary>

<div>

Retrieves a single supplier bill payment by its Transaction ID, including allocations to bills.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The Bill Payment Transaction ID to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BillPayment|error`

**Sample code:**

```ballerina
avaza:BillPayment billPayment = check avazaClient->getBillPayment(3001);
```

**Sample response:**

```json
{
  "TransactionID": 3001,
  "PaymentDate": "2026-01-20",
  "Amount": 500.00,
  "CurrencyCode": "USD",
  "Allocations": [
    {
      "TransactionID": 1001,
      "BillNumber": "BILL-001",
      "AmountApplied": 500.00
    }
  ]
}
```

</div>
</details>

#### Companies

<details>
<summary>lookupCompanies</summary>

<div>

Retrieves a paginated dropdown list of companies. Admins see all companies; non-admins see only companies from projects they are a member of.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>LookupCompaniesQueries</code> | No | Query parameters: search term and pagination |

**Returns:** `CompanyDropdownList|error`

**Sample code:**

```ballerina
avaza:CompanyDropdownList companies = check avazaClient->lookupCompanies();
```

**Sample response:**

```json
{
  "TotalCount": 3,
  "PageSize": 20,
  "PageNumber": 1,
  "Companies": [
    {"CompanyID": 10, "CompanyName": "Acme Corp"},
    {"CompanyID": 11, "CompanyName": "Globex Inc"},
    {"CompanyID": 12, "CompanyName": "Initech"}
  ]
}
```

</div>
</details>

<details>
<summary>listCompanies</summary>

<div>

Retrieves a paginated list of customer companies with full details including contacts, billing address, and financial settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListCompaniesQueries</code> | No | Query parameters: pagination, search term, updated date filter |

**Returns:** `CompanyList|error`

**Sample code:**

```ballerina
avaza:CompanyList companies = check avazaClient->listCompanies();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Companies": [
    {
      "CompanyID": 10,
      "CompanyName": "Acme Corp",
      "CurrencyCode": "USD",
      "BillingAddress": {
        "Street": "123 Main St",
        "City": "Springfield",
        "Country": "US"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateCompany</summary>

<div>

Updates an existing company record. Only fields listed in the `FieldsToUpdate` array will be modified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateCompany</code> | Yes | The request body containing the CompanyID, the list of field names to update, and the new field values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Company|error`

**Sample code:**

```ballerina
avaza:UpdateCompany updatePayload = {
    companyID: 10,
    companyName: "Acme Corporation",
    fieldsToUpdate: ["CompanyName"]
};
avaza:Company company = check avazaClient->updateCompany(updatePayload);
```

**Sample response:**

```json
{
  "CompanyID": 10,
  "CompanyName": "Acme Corporation",
  "CurrencyCode": "USD",
  "DateUpdated": "2026-01-15T10:30:00Z"
}
```

</div>
</details>

<details>
<summary>createCompany</summary>

<div>

Creates a new customer company record in Avaza.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewCompany</code> | Yes | The request body containing the new company details. CompanyName is required |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Company|error`

**Sample code:**

```ballerina
avaza:NewCompany newCompany = {companyName: "Acme Corp"};
avaza:Company company = check avazaClient->createCompany(newCompany);
```

**Sample response:**

```json
{
  "CompanyID": 13,
  "CompanyName": "Acme Corp",
  "CurrencyCode": "USD",
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getCompany</summary>

<div>

Retrieves a single customer company by its Company ID, including contacts and billing address details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The Company ID to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Company|error`

**Sample code:**

```ballerina
avaza:Company company = check avazaClient->getCompany(10);
```

**Sample response:**

```json
{
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "CurrencyCode": "USD",
  "BillingAddress": {
    "Street": "123 Main St",
    "City": "Springfield",
    "Country": "US"
  },
  "Contacts": [
    {"ContactID": 50, "Firstname": "Jane", "Lastname": "Doe", "ContactEmail": "jane.doe@acme.com"}
  ]
}
```

</div>
</details>

#### Contacts

<details>
<summary>listContacts</summary>

<div>

Retrieves a paginated list of external contacts (customer contacts) with company association details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListContactsQueries</code> | No | Query parameters: pagination, company filter, search term, updated date filter |

**Returns:** `ContactList|error`

**Sample code:**

```ballerina
avaza:ContactList contacts = check avazaClient->listContacts();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Contacts": [
    {
      "ContactID": 50,
      "Firstname": "Jane",
      "Lastname": "Doe",
      "ContactEmail": "jane.doe@acme.com",
      "CompanyID": 10,
      "CompanyName": "Acme Corp"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createContact</summary>

<div>

Creates a new external contact, optionally linked to an existing company. If `CompanyName` is provided and not matched, a new company is created.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewCompanyContact</code> | Yes | The request body containing the new contact details. Firstname, Lastname, and ContactEmail are required |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CompanyContact|error`

**Sample code:**

```ballerina
avaza:NewCompanyContact newContact = {
    firstname: "Jane",
    lastname: "Doe",
    contactEmail: "jane.doe@acme.com",
    companyIDFK: 10
};
avaza:CompanyContact contact = check avazaClient->createContact(newContact);
```

**Sample response:**

```json
{
  "ContactID": 51,
  "Firstname": "Jane",
  "Lastname": "Doe",
  "ContactEmail": "jane.doe@acme.com",
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getContact</summary>

<div>

Retrieves a single external contact by their Contact ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The Contact ID to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CompanyContact|error`

**Sample code:**

```ballerina
avaza:CompanyContact contact = check avazaClient->getContact(50);
```

**Sample response:**

```json
{
  "ContactID": 50,
  "Firstname": "Jane",
  "Lastname": "Doe",
  "ContactEmail": "jane.doe@acme.com",
  "CompanyID": 10,
  "CompanyName": "Acme Corp"
}
```

</div>
</details>

#### Credit Notes

<details>
<summary>listCreditNotes</summary>

<div>

Retrieves a paginated list of customer credit notes, including line items and allocations against invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListCreditNotesQueries</code> | No | Query parameters: pagination, company filter, date range, updated date filter |

**Returns:** `CreditNoteList|error`

**Sample code:**

```ballerina
avaza:CreditNoteList creditNotes = check avazaClient->listCreditNotes();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "CreditNotes": [
    {
      "TransactionID": 4001,
      "CreditNoteNumber": "CN-001",
      "CreditNoteDate": "2026-01-10",
      "TotalAmount": 100.00,
      "RemainingAmount": 100.00,
      "CurrencyCode": "USD"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCreditNote</summary>

<div>

Retrieves a single credit note by its Transaction ID, including line items and invoice allocations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Credit Note Transaction ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CreditNote|error`

**Sample code:**

```ballerina
avaza:CreditNote creditNote = check avazaClient->getCreditNote(4001);
```

**Sample response:**

```json
{
  "TransactionID": 4001,
  "CreditNoteNumber": "CN-001",
  "CreditNoteDate": "2026-01-10",
  "TotalAmount": 100.00,
  "RemainingAmount": 100.00,
  "CurrencyCode": "USD",
  "LineItems": [
    {
      "TransactionLineItemID": 5001,
      "Description": "Discount adjustment",
      "Quantity": 1.0,
      "UnitPrice": 100.00,
      "Total": 100.00
    }
  ]
}
```

</div>
</details>

#### Currencies

<details>
<summary>listCurrencies</summary>

<div>

Retrieves the list of currencies configured in the Avaza account, including currency codes, names, symbols, and decimal places.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CurrencyList|error`

**Sample code:**

```ballerina
avaza:CurrencyList currencies = check avazaClient->listCurrencies();
```

**Sample response:**

```json
{
  "Currencies": [
    {
      "CurrencyCode": "USD",
      "CurrencyName": "US Dollar",
      "Symbol": "$",
      "DecimalPlaces": 2
    },
    {
      "CurrencyCode": "EUR",
      "CurrencyName": "Euro",
      "Symbol": "€",
      "DecimalPlaces": 2
    }
  ]
}
```

</div>
</details>

#### Custom Fields

<details>
<summary>listCustomFieldDefinitions</summary>

<div>

Retrieves the active custom field definitions mapped to an entity type, in display order. Includes data type, multi-select flag, required flag, visibility, and active options for Dropdown fields. Returns an empty list when the account's Custom Fields feature is disabled.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListCustomFieldDefinitionsQueries</code> | No | Query parameters: `EntityTypeCode` (e.g., Task, Project, Contact, Company, UserProfile) |

**Returns:** `CustomFieldDefinitionList|error`

**Sample code:**

```ballerina
avaza:CustomFieldDefinitionList definitions = check avazaClient->listCustomFieldDefinitions(entityTypeCode = "Task");
```

**Sample response:**

```json
{
  "CustomFieldDefinitions": [
    {
      "CustomFieldDefinitionID": 1,
      "Name": "Priority Level",
      "DataTypeCode": "Dropdown",
      "IsRequired": false,
      "IsMultiSelect": false,
      "DisplayOrder": 1,
      "Options": [
        {"OptionID": 1, "Name": "High"},
        {"OptionID": 2, "Name": "Medium"},
        {"OptionID": 3, "Name": "Low"}
      ]
    }
  ]
}
```

</div>
</details>

#### Estimates

<details>
<summary>listEstimates</summary>

<div>

Retrieves a paginated list of estimates (quotes).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListEstimatesQueries</code> | No | Query parameters: pagination, company filter, status, date range, updated date filter |

**Returns:** `EstimateList|error`

**Sample code:**

```ballerina
avaza:EstimateList estimates = check avazaClient->listEstimates();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Estimates": [
    {
      "EstimateID": 6001,
      "EstimateNumber": "EST-001",
      "EstimateDate": "2026-01-05",
      "Status": "Draft",
      "TotalAmount": 2000.00,
      "CurrencyCode": "USD"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateEstimate</summary>

<div>

Updates an existing estimate. Only fields listed in the `FieldsToUpdate` array will be modified. When `LineItems` is included in `FieldsToUpdate`, all existing line items not present in the array are deleted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdatedEstimate</code> | Yes | The request body containing the fields to update and their new values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EstimateDetails|error`

**Sample code:**

```ballerina
avaza:UpdatedEstimate updatePayload = {
    estimateID: 6001,
    subject: "Updated Estimate",
    fieldsToUpdate: ["Subject"]
};
avaza:EstimateDetails estimate = check avazaClient->updateEstimate(updatePayload);
```

**Sample response:**

```json
{
  "EstimateID": 6001,
  "EstimateNumber": "EST-001",
  "Subject": "Updated Estimate",
  "EstimateDate": "2026-01-05",
  "Status": "Draft",
  "TotalAmount": 2000.00,
  "CurrencyCode": "USD",
  "LineItems": []
}
```

</div>
</details>

<details>
<summary>createEstimate</summary>

<div>

Creates a new draft estimate (quote). Optionally creates a new customer company and contact if no matching company is found.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewEstimate</code> | Yes | The request body containing the new estimate details, line items, and optional company/contact information |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EstimateDetails|error`

**Sample code:**

```ballerina
avaza:NewEstimate newEstimate = {
    companyIDFK: 10,
    estimateDate: "2026-01-05",
    lineItems: [{description: "Design services", quantity: 10d, unitPrice: 200d, inventoryItemIDFK: 2}]
};
avaza:EstimateDetails estimate = check avazaClient->createEstimate(newEstimate);
```

**Sample response:**

```json
{
  "EstimateID": 6002,
  "EstimateNumber": "EST-002",
  "EstimateDate": "2026-01-05",
  "Status": "Draft",
  "TotalAmount": 2000.00,
  "CurrencyCode": "USD",
  "LineItems": [
    {
      "TransactionLineItemID": 7001,
      "Description": "Design services",
      "Quantity": 10.0,
      "UnitPrice": 200.00,
      "Total": 2000.00
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteEstimate</summary>

<div>

Deletes an estimate by its Estimate ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteEstimateQueries</code> | No | Query parameters: `estimateID` (the Estimate ID to delete) |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteEstimate(estimateID = 6001);
```

</div>
</details>

<details>
<summary>getEstimate</summary>

<div>

Retrieves a single estimate by its Estimate ID, including line items, issuer/recipient details, and web links.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Estimate ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EstimateDetails|error`

**Sample code:**

```ballerina
avaza:EstimateDetails estimate = check avazaClient->getEstimate(6002);
```

**Sample response:**

```json
{
  "EstimateID": 6002,
  "EstimateNumber": "EST-002",
  "EstimateDate": "2026-01-05",
  "Status": "Draft",
  "TotalAmount": 2000.00,
  "CurrencyCode": "USD",
  "WebUrl": "https://any.avaza.com/estimate/6002"
}
```

</div>
</details>

#### Expenses

<details>
<summary>uploadExpenseAttachment</summary>

<div>

Uploads a file attachment for an expense via multipart/form-data. Returns the uploaded file details including ID and URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExpenseAttachmentBody</code> | Yes | Multipart form with the expense attachment file to upload |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseAttachmentUploadResult|error`

**Sample code:**

```ballerina
avaza:ExpenseAttachmentBody body = {file: {fileContent: receiptBytes, fileName: "receipt.pdf"}};
avaza:ExpenseAttachmentUploadResult result = check avazaClient->uploadExpenseAttachment(body);
```

**Sample response:**

```json
{
  "FileAttachmentID": 8001,
  "FileName": "receipt.pdf",
  "FileUrl": "https://files.avaza.com/receipts/receipt.pdf",
  "FileSizeBytes": 45678
}
```

</div>
</details>

<details>
<summary>submitExpensesForApproval</summary>

<div>

Submits expense entries for approval. If no IDs are provided, all verified expenses are submitted for approval.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>int[]</code> | Yes | A collection of ExpenseIDs to submit for approval; pass an empty array to submit all verified expenses |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>SubmitExpensesForApprovalQueries</code> | No | Query parameters: optional user ID filter |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->submitExpensesForApproval([9001, 9002]);
```

</div>
</details>

<details>
<summary>deleteExpenseAttachment</summary>

<div>

Discards a receipt uploaded via `POST /Expense/Attachment` that has not been linked to an expense. Only the uploader can delete it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | File Attachment ID returned by the upload |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteExpenseAttachment(8001);
```

</div>
</details>

<details>
<summary>getExpenseHistory</summary>

<div>

Retrieves the history of an expense, newest first: who created, updated, submitted, approved, or rejected it, and AI receipt reads.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Expense ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseHistoryResult|error`

**Sample code:**

```ballerina
avaza:ExpenseHistoryResult history = check avazaClient->getExpenseHistory(9001);
```

**Sample response:**

```json
{
  "ExpenseID": 9001,
  "History": [
    {
      "EventType": "Created",
      "EventDate": "2026-01-10T09:00:00Z",
      "UserID": 101,
      "UserName": "John Smith"
    },
    {
      "EventType": "Submitted",
      "EventDate": "2026-01-11T10:00:00Z",
      "UserID": 101,
      "UserName": "John Smith"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listExpenses</summary>

<div>

Retrieves a paginated list of expense entries with rich filtering by date range, user, project, category, chargeable/invoiced status, approval status, and merchant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListExpensesQueries</code> | No | Query parameters: pagination, date range, user, project, category, approval status, merchant filters |

**Returns:** `ExpenseList|error`

**Sample code:**

```ballerina
avaza:ExpenseList expenses = check avazaClient->listExpenses(expenseDateFrom = "2026-01-01", expenseDateTo = "2026-01-31");
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "Expenses": [
    {
      "ExpenseID": 9001,
      "ExpenseDate": "2026-01-10",
      "Amount": 85.50,
      "CurrencyCode": "USD",
      "CategoryName": "Travel",
      "ApprovalStatus": "Submitted",
      "IsChargeable": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateExpense</summary>

<div>

Updates an existing expense entry. Only fields listed in the `FieldsToUpdate` array will be modified. Requires the `ExpenseID` and `FieldsToUpdate` properties.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateExpense</code> | Yes | The update request containing the ExpenseID, FieldsToUpdate list, and new field values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseDetails|error`

**Sample code:**

```ballerina
avaza:UpdateExpense updatePayload = {
    expenseID: 9001,
    amount: 90.00d,
    fieldsToUpdate: ["Amount"]
};
avaza:ExpenseDetails expense = check avazaClient->updateExpense(updatePayload);
```

**Sample response:**

```json
{
  "ExpenseID": 9001,
  "ExpenseDate": "2026-01-10",
  "Amount": 90.00,
  "CurrencyCode": "USD",
  "CategoryName": "Travel",
  "ApprovalStatus": "Draft"
}
```

</div>
</details>

<details>
<summary>createExpense</summary>

<div>

Creates a new expense entry. Requires at minimum an expense date, amount, and expense category (by ID or name).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewExpense</code> | Yes | The new expense details including date, amount, and category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseDetails|error`

**Sample code:**

```ballerina
avaza:NewExpense newExpense = {
    expenseDate: "2026-01-10",
    amount: 85.50d,
    expenseCategoryName: "Travel"
};
avaza:ExpenseDetails expense = check avazaClient->createExpense(newExpense);
```

**Sample response:**

```json
{
  "ExpenseID": 9003,
  "ExpenseDate": "2026-01-10",
  "Amount": 85.50,
  "CurrencyCode": "USD",
  "CategoryName": "Travel",
  "ApprovalStatus": "Draft",
  "DateCreated": "2026-01-10T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteExpense</summary>

<div>

Deletes one or more expense entries by their Expense IDs. Returns a result set indicating success or failure for each expense.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>int[]</code> | Yes | A collection of Expense IDs to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteExpenseQueries</code> | No | Optional query parameters |

**Returns:** `ExpenseDeleteResultSet|error`

**Sample code:**

```ballerina
avaza:ExpenseDeleteResultSet result = check avazaClient->deleteExpense([9001, 9002]);
```

**Sample response:**

```json
{
  "Results": [
    {"ExpenseID": 9001, "Success": true, "Message": "Deleted"},
    {"ExpenseID": 9002, "Success": true, "Message": "Deleted"}
  ]
}
```

</div>
</details>

<details>
<summary>getExpense</summary>

<div>

Retrieves a single expense entry by its Expense ID, including category, project, tax, attachment, and approval details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Expense ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpenseDetails|error`

**Sample code:**

```ballerina
avaza:ExpenseDetails expense = check avazaClient->getExpense(9001);
```

**Sample response:**

```json
{
  "ExpenseID": 9001,
  "ExpenseDate": "2026-01-10",
  "Amount": 85.50,
  "CurrencyCode": "USD",
  "CategoryName": "Travel",
  "ProjectIDFK": 200,
  "ProjectTitle": "Website Redesign",
  "ApprovalStatus": "Draft",
  "IsChargeable": true,
  "AttachmentURL": "https://files.avaza.com/receipts/receipt.pdf"
}
```

</div>
</details>

<details>
<summary>listExpenseCategories</summary>

<div>

Retrieves the list of expense categories configured in the account, including unit price settings for per-unit expense tracking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListExpenseCategoriesQueries</code> | No | Optional query parameters |

**Returns:** `ExpenseCategoryList|error`

**Sample code:**

```ballerina
avaza:ExpenseCategoryList categories = check avazaClient->listExpenseCategories();
```

**Sample response:**

```json
{
  "Categories": [
    {
      "ExpenseCategoryID": 1,
      "Name": "Travel",
      "Enabled": true,
      "hasUnitPrice": false
    },
    {
      "ExpenseCategoryID": 2,
      "Name": "Mileage",
      "Enabled": true,
      "hasUnitPrice": true,
      "UnitPrice": 0.65,
      "UnitName": "mile"
    }
  ]
}
```

</div>
</details>

<details>
<summary>lookupExpenseGroups</summary>

<div>

Retrieves a paginated list of expense group/trip names for categorising expenses, with optional search filtering.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>LookupExpenseGroupsQueries</code> | No | Query parameters: search term and pagination |

**Returns:** `ExpenseGroupDropdownList|error`

**Sample code:**

```ballerina
avaza:ExpenseGroupDropdownList groups = check avazaClient->lookupExpenseGroups();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "ExpenseGroups": [
    {"ExpenseGroupID": 1, "Name": "Q1 Business Trip"},
    {"ExpenseGroupID": 2, "Name": "Conference 2026"}
  ]
}
```

</div>
</details>

<details>
<summary>lookupExpenseMerchants</summary>

<div>

Retrieves a minimal dropdown list of expense merchant names for search/autocomplete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>LookupExpenseMerchantsQueries</code> | No | Query parameters: search term and pagination |

**Returns:** `ExpenseMerchantDropdownList|error`

**Sample code:**

```ballerina
avaza:ExpenseMerchantDropdownList merchants = check avazaClient->lookupExpenseMerchants(search = "Air");
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Merchants": [
    {"MerchantID": 1, "Name": "AirBnB"},
    {"MerchantID": 2, "Name": "Airlines"}
  ]
}
```

</div>
</details>

<details>
<summary>lookupExpensePaymentMethods</summary>

<div>

Retrieves the list of expense payment methods configured in the Avaza account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExpensePaymentMethodDropdownList|error`

**Sample code:**

```ballerina
avaza:ExpensePaymentMethodDropdownList methods = check avazaClient->lookupExpensePaymentMethods();
```

**Sample response:**

```json
{
  "PaymentMethods": [
    {"ExpensePaymentMethodID": 1, "Name": "Company Card"},
    {"ExpensePaymentMethodID": 2, "Name": "Personal Card"},
    {"ExpensePaymentMethodID": 3, "Name": "Cash"}
  ]
}
```

</div>
</details>

<details>
<summary>getExpenseSummary</summary>

<div>

Retrieves aggregated expense statistics for a date range, with optional grouping by up to three dimensions (e.g., Category, Project, User, Month). Requires `ExpenseDateFrom` and `ExpenseDateTo`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetExpenseSummaryQueries</code> | No | Query parameters: `ExpenseDateFrom`, `ExpenseDateTo`, `groupBy` dimensions, user ID filters |

**Returns:** `ExpenseSummaryResult|error`

**Sample code:**

```ballerina
avaza:ExpenseSummaryResult summary = check avazaClient->getExpenseSummary(
    expenseDateFrom = "2026-01-01",
    expenseDateTo = "2026-01-31"
);
```

**Sample response:**

```json
{
  "ExpenseDateFrom": "2026-01-01",
  "ExpenseDateTo": "2026-01-31",
  "TotalAmount": 1250.00,
  "GroupingLevels": ["Category"],
  "GroupData": [
    {"GroupValue": "Travel", "TotalAmount": 850.00, "Count": 3},
    {"GroupValue": "Meals", "TotalAmount": 400.00, "Count": 5}
  ]
}
```

</div>
</details>

#### File Attachments

<details>
<summary>uploadFileAttachment</summary>

<div>

Uploads a single file via multipart/form-data. Optional query parameters `linkToEntityType` and `linkToEntityId` can inline-link the upload to a Task, Expense, Estimate, or Invoice. When no link is supplied, the row is inserted as a Draft and reaped after 24 hours if never linked.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ApiFileAttachmentBody</code> | Yes | Multipart form with the file to upload |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>UploadFileAttachmentQueries</code> | No | Query parameters: `linkToEntityType` and `linkToEntityId` for immediate linking |

**Returns:** `FileAttachmentUploadResult|error`

**Sample code:**

```ballerina
avaza:ApiFileAttachmentBody body = {file: {fileContent: fileBytes, fileName: "document.pdf"}};
avaza:FileAttachmentUploadResult result = check avazaClient->uploadFileAttachment(body, linkToEntityType = "Task", linkToEntityId = 300);
```

**Sample response:**

```json
{
  "FileAttachmentID": 8010,
  "FileName": "document.pdf",
  "FileUrl": "https://files.avaza.com/attachments/document.pdf",
  "AttachmentType": "Task",
  "LinkedEntityID": 300,
  "FileSizeBytes": 102400,
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>uploadFileAttachmentBase64</summary>

<div>

Uploads a single file as a base64-encoded JSON body. Designed for MCP clients and other JSON-only callers that cannot build multipart/form-data requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FileAttachmentBase64Request</code> | Yes | Filename, Base64Data, optional ContentType, optional LinkTo |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FileAttachmentUploadResult|error`

**Sample code:**

```ballerina
avaza:FileAttachmentBase64Request body = {
    fileName: "report.pdf",
    base64Data: "<BASE64_ENCODED_CONTENT>",
    contentType: "application/pdf"
};
avaza:FileAttachmentUploadResult result = check avazaClient->uploadFileAttachmentBase64(body);
```

**Sample response:**

```json
{
  "FileAttachmentID": 8011,
  "FileName": "report.pdf",
  "FileUrl": "https://files.avaza.com/attachments/report.pdf",
  "AttachmentType": "Draft",
  "FileSizeBytes": 51200
}
```

</div>
</details>

<details>
<summary>uploadFileAttachmentFromUrl</summary>

<div>

Uploads a single file by providing the server a public HTTPS URL to fetch from. The server downloads the file (capped at 50 MB, SSRF-protected).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FileAttachmentSourceUrlRequest</code> | Yes | SourceUrl, optional Filename, optional ContentType, optional LinkTo |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FileAttachmentUploadResult|error`

**Sample code:**

```ballerina
avaza:FileAttachmentSourceUrlRequest body = {
    sourceUrl: "https://example.com/files/invoice.pdf",
    fileName: "invoice.pdf"
};
avaza:FileAttachmentUploadResult result = check avazaClient->uploadFileAttachmentFromUrl(body);
```

**Sample response:**

```json
{
  "FileAttachmentID": 8012,
  "FileName": "invoice.pdf",
  "FileUrl": "https://files.avaza.com/attachments/invoice.pdf",
  "AttachmentType": "Draft",
  "FileSizeBytes": 23456
}
```

</div>
</details>

<details>
<summary>authorizeFileAttachmentUpload</summary>

<div>

Step 1 of the signed-URL upload flow. Authorises one upload for the calling user and returns a single-use PUT URL that expires after a configured TTL (default 15 minutes). Send the file bytes as the raw request body of a PUT to that URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FileAttachmentUploadAuthorizeRequest</code> | Yes | Filename, optional ContentType, optional SizeBytes (upper bound for the PUT), optional LinkTo |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FileAttachmentUploadAuthorization|error`

**Sample code:**

```ballerina
avaza:FileAttachmentUploadAuthorizeRequest body = {
    fileName: "attachment.zip",
    sizeBytes: 1048576
};
avaza:FileAttachmentUploadAuthorization auth = check avazaClient->authorizeFileAttachmentUpload(body);
```

**Sample response:**

```json
{
  "UploadUrl": "https://files.avaza.com/upload?token=abc123&expires=1736935200",
  "ExpiresAt": "2026-01-15T11:00:00Z",
  "FileName": "attachment.zip",
  "ContentType": "application/zip",
  "SizeBytesLimit": 1048576
}
```

</div>
</details>

<details>
<summary>completeFileAttachmentUpload</summary>

<div>

Step 2 of the signed-URL upload flow: PUT the file bytes as the raw request body to the URL returned by `authorizeFileAttachmentUpload`. The signed token in the query string is the only credential required.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>byte[]</code> | Yes | The raw file bytes as the request body. Content-Length is required |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>CompleteFileAttachmentUploadQueries</code> | No | Query parameters: signed token from the authorization step |

**Returns:** `FileAttachmentUploadResult|error`

**Sample code:**

```ballerina
avaza:FileAttachmentUploadResult result = check avazaClient->completeFileAttachmentUpload(fileBytes, token = "abc123");
```

**Sample response:**

```json
{
  "FileAttachmentID": 8013,
  "FileName": "attachment.zip",
  "FileUrl": "https://files.avaza.com/attachments/attachment.zip",
  "AttachmentType": "Draft",
  "FileSizeBytes": 1048576
}
```

</div>
</details>

#### Fixed Amounts

<details>
<summary>listFixedAmounts</summary>

<div>

Retrieves a paginated list of fixed-amount billing entries used for fixed-price project invoicing. Can filter by project, task, invoiced status, and updated date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListFixedAmountsQueries</code> | No | Query parameters: project, task, invoiced status, updated date, pagination |

**Returns:** `FixedAmountList|error`

**Sample code:**

```ballerina
avaza:FixedAmountList fixedAmounts = check avazaClient->listFixedAmounts(projectIDFK = 200);
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "FixedAmounts": [
    {
      "FixedAmountID": 10001,
      "TaskIDFK": 300,
      "Amount": 1500.00,
      "IsInvoiced": false,
      "Notes": "Milestone 1 completion"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateFixedAmount</summary>

<div>

Updates an existing fixed-amount billing entry. Only fields listed in the `FieldsToUpdate` array will be modified. Valid field names: `Amount`, `InventoryItemIDFK`, `Notes`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateFixedAmount</code> | Yes | The request body containing the FixedAmountID, the field names to update and their new values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FixedAmountDetails|error`

**Sample code:**

```ballerina
avaza:UpdateFixedAmount updatePayload = {
    fixedAmountID: 10001,
    amount: 2000.00d,
    fieldsToUpdate: ["Amount"]
};
avaza:FixedAmountDetails fixedAmount = check avazaClient->updateFixedAmount(updatePayload);
```

**Sample response:**

```json
{
  "FixedAmountID": 10001,
  "TaskIDFK": 300,
  "Amount": 2000.00,
  "IsInvoiced": false,
  "Notes": "Milestone 1 completion"
}
```

</div>
</details>

<details>
<summary>createFixedAmount</summary>

<div>

Creates a new fixed-amount billing entry against a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewFixedAmount</code> | Yes | The request body containing the new fixed amount details including task ID and amount |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FixedAmountDetails|error`

**Sample code:**

```ballerina
avaza:NewFixedAmount newFixedAmount = {
    taskIDFK: 300,
    amount: 1500.00d,
    notes: "Milestone 1 completion"
};
avaza:FixedAmountDetails fixedAmount = check avazaClient->createFixedAmount(newFixedAmount);
```

**Sample response:**

```json
{
  "FixedAmountID": 10002,
  "TaskIDFK": 300,
  "Amount": 1500.00,
  "IsInvoiced": false,
  "Notes": "Milestone 1 completion",
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

#### Inventory

<details>
<summary>listInventoryItems</summary>

<div>

Retrieves a paginated list of inventory/product items configured in the account, used as line items on invoices, bills, and estimates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListInventoryItemsQueries</code> | No | Query parameters: pagination and search filters |

**Returns:** `InventoryList|error`

**Sample code:**

```ballerina
avaza:InventoryList items = check avazaClient->listInventoryItems();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "InventoryItems": [
    {
      "InventoryItemID": 1,
      "Name": "Software License",
      "UnitPrice": 299.00,
      "CurrencyCode": "USD",
      "IsActive": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>createInventoryItem</summary>

<div>

Creates a new inventory/product item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewInventoryItem</code> | Yes | The request body containing the new inventory item details |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InventoryItem|error`

**Sample code:**

```ballerina
avaza:NewInventoryItem newItem = {
    name: "Consulting Hour",
    unitPrice: 150.00d
};
avaza:InventoryItem item = check avazaClient->createInventoryItem(newItem);
```

**Sample response:**

```json
{
  "InventoryItemID": 3,
  "Name": "Consulting Hour",
  "UnitPrice": 150.00,
  "IsActive": true,
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getInventoryItem</summary>

<div>

Retrieves a single inventory/product item by its Inventory Item ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | InventoryItem ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InventoryItem|error`

**Sample code:**

```ballerina
avaza:InventoryItem item = check avazaClient->getInventoryItem(1);
```

**Sample response:**

```json
{
  "InventoryItemID": 1,
  "Name": "Software License",
  "UnitPrice": 299.00,
  "CurrencyCode": "USD",
  "IsActive": true,
  "Description": "Annual software license"
}
```

</div>
</details>

#### Invoices

<details>
<summary>listInvoices</summary>

<div>

Retrieves a paginated list of invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListInvoicesQueries</code> | No | Query parameters: pagination, company filter, status, date range, updated date filter |

**Returns:** `InvoiceList|error`

**Sample code:**

```ballerina
avaza:InvoiceList invoices = check avazaClient->listInvoices();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "Invoices": [
    {
      "TransactionID": 11001,
      "InvoiceNumber": "INV-001",
      "InvoiceDate": "2026-01-15",
      "DueDate": "2026-02-15",
      "Status": "Sent",
      "TotalAmount": 3000.00,
      "AmountDue": 3000.00,
      "CurrencyCode": "USD"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateInvoice</summary>

<div>

Updates an existing draft invoice. Only fields listed in the `FieldsToUpdate` array will be modified. When `LineItems` is included in `FieldsToUpdate`, all existing line items not present in the array are deleted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdatedInvoice</code> | Yes | The request body containing the fields to update and their new values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
avaza:UpdatedInvoice updatePayload = {
    transactionID: 11001,
    subject: "Updated Invoice Subject",
    fieldsToUpdate: ["Subject"]
};
avaza:Invoice invoice = check avazaClient->updateInvoice(updatePayload);
```

**Sample response:**

```json
{
  "TransactionID": 11001,
  "InvoiceNumber": "INV-001",
  "Subject": "Updated Invoice Subject",
  "InvoiceDate": "2026-01-15",
  "Status": "Draft",
  "TotalAmount": 3000.00,
  "CurrencyCode": "USD"
}
```

</div>
</details>

<details>
<summary>createInvoice</summary>

<div>

Creates a new draft invoice. Optionally creates a new customer company and contact if no matching company is found.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewInvoice</code> | Yes | The request body containing the new invoice details, line items, and optional company/contact information |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
avaza:NewInvoice newInvoice = {
    companyIDFK: 10,
    invoiceDate: "2026-01-15",
    lineItems: [{description: "Development services", quantity: 20d, unitPrice: 150d, inventoryItemIDFK: 3}]
};
avaza:Invoice invoice = check avazaClient->createInvoice(newInvoice);
```

**Sample response:**

```json
{
  "TransactionID": 11002,
  "InvoiceNumber": "INV-002",
  "InvoiceDate": "2026-01-15",
  "Status": "Draft",
  "TotalAmount": 3000.00,
  "AmountDue": 3000.00,
  "CurrencyCode": "USD"
}
```

</div>
</details>

<details>
<summary>getInvoice</summary>

<div>

Retrieves a single invoice by its Transaction ID, including line items, issuer/recipient address details, and web links.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Invoice Transaction ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Invoice|error`

**Sample code:**

```ballerina
avaza:Invoice invoice = check avazaClient->getInvoice(11001);
```

**Sample response:**

```json
{
  "TransactionID": 11001,
  "InvoiceNumber": "INV-001",
  "InvoiceDate": "2026-01-15",
  "DueDate": "2026-02-15",
  "Status": "Sent",
  "TotalAmount": 3000.00,
  "AmountDue": 3000.00,
  "CurrencyCode": "USD",
  "WebUrl": "https://any.avaza.com/invoice/11001",
  "LineItems": [
    {
      "TransactionLineItemID": 12001,
      "Description": "Development services",
      "Quantity": 20.0,
      "UnitPrice": 150.00,
      "Total": 3000.00
    }
  ]
}
```

</div>
</details>

<details>
<summary>markInvoiceAsSent</summary>

<div>

Flags an existing Draft invoice as Sent ("Mark as Sent"). This is a status change only; the invoice is not emailed to the customer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MarkInvoiceAsSentRequest</code> | Yes | The request body containing the InvoiceID, an optional DateSent, and an optional SendWebhooks flag |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `MarkInvoiceAsSentResponse|error`

**Sample code:**

```ballerina
avaza:MarkInvoiceAsSentRequest markPayload = {
    invoiceID: 11002,
    dateSent: "2026-01-16"
};
avaza:MarkInvoiceAsSentResponse response = check avazaClient->markInvoiceAsSent(markPayload);
```

**Sample response:**

```json
{
  "TransactionID": 11002,
  "InvoiceNumber": "INV-002",
  "Status": "Sent",
  "DateSent": "2026-01-16",
  "TotalAmount": 3000.00
}
```

</div>
</details>

<details>
<summary>addInvoiceLineItems</summary>

<div>

Appends line items to an existing invoice without modifying or deleting its other line items. Each line item may optionally link uninvoiced timesheets, expenses, or a fixed amount. The request is atomic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddInvoiceLineItemsRequest</code> | Yes | The invoice ID, the line items to append with optional source-record links, optional expense exchange-rate overrides, and the SendWebhooks flag |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InvoiceLineItemsResult|error`

**Sample code:**

```ballerina
avaza:AddInvoiceLineItemsRequest addPayload = {
    transactionID: 11001,
    lineItems: [{description: "Extra work", quantity: 5d, unitPrice: 200d, inventoryItemIDFK: 3}]
};
avaza:InvoiceLineItemsResult result = check avazaClient->addInvoiceLineItems(addPayload);
```

**Sample response:**

```json
{
  "Invoice": {
    "TransactionID": 11001,
    "TotalAmount": 4000.00,
    "Status": "Sent"
  },
  "NewLineItemIDs": [12002],
  "Warnings": []
}
```

</div>
</details>

<details>
<summary>removeInvoiceLineItems</summary>

<div>

Deletes specific line items from an invoice and releases any linked timesheets, expenses, or fixed amounts back to uninvoiced. The invoice must not be Void and must retain at least one line item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RemoveInvoiceLineItemsRequest</code> | Yes | The invoice ID, the TransactionLineItemIDs to delete, and the SendWebhooks flag |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RemoveInvoiceLineItemsResult|error`

**Sample code:**

```ballerina
avaza:RemoveInvoiceLineItemsRequest removePayload = {
    transactionID: 11001,
    transactionLineItemIDs: [12002]
};
avaza:RemoveInvoiceLineItemsResult result = check avazaClient->removeInvoiceLineItems(removePayload);
```

**Sample response:**

```json
{
  "Invoice": {
    "TransactionID": 11001,
    "TotalAmount": 3000.00,
    "Status": "Sent"
  },
  "ReleasedTimesheetIDs": [],
  "ReleasedExpenseIDs": [],
  "ReleasedFixedAmountIDs": []
}
```

</div>
</details>

<details>
<summary>previewUninvoicedItems</summary>

<div>

Dry-run preview: computes the line items that `addUninvoicedItemsToInvoice` would create for the given filters without saving anything or marking records as invoiced.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UninvoicedItemsRequest</code> | Yes | The invoice ID and the Time/Expenses/FixedAmounts filter sections (at least one required). SendWebhooks is ignored |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PreviewUninvoicedItemsResult|error`

**Sample code:**

```ballerina
avaza:UninvoicedItemsRequest previewPayload = {
    transactionID: 11001,
    time: {projectIDFKs: [200]}
};
avaza:PreviewUninvoicedItemsResult preview = check avazaClient->previewUninvoicedItems(previewPayload);
```

**Sample response:**

```json
{
  "LineItems": [
    {
      "Description": "Development - January 2026",
      "Quantity": 40.0,
      "UnitPrice": 150.00,
      "Total": 6000.00,
      "TimesheetEntryIDs": [13001, 13002]
    }
  ],
  "TotalAmount": 6000.00
}
```

</div>
</details>

<details>
<summary>addUninvoicedItemsToInvoice</summary>

<div>

Finds all currently-eligible uninvoiced records for the invoice's customer matching the filters, groups them per the requested grouping, appends the generated line items to the invoice, and marks the source records as invoiced in a single call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UninvoicedItemsRequest</code> | Yes | The invoice ID, the Time/Expenses/FixedAmounts filter sections (at least one required), optional expense exchange-rate overrides, and the SendWebhooks flag |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AddUninvoicedItemsResult|error`

**Sample code:**

```ballerina
avaza:UninvoicedItemsRequest addPayload = {
    transactionID: 11001,
    time: {projectIDFKs: [200]}
};
avaza:AddUninvoicedItemsResult result = check avazaClient->addUninvoicedItemsToInvoice(addPayload);
```

**Sample response:**

```json
{
  "Invoice": {
    "TransactionID": 11001,
    "TotalAmount": 9000.00,
    "Status": "Sent"
  },
  "NewLineItemIDs": [12003],
  "LinkedTimesheetCount": 10,
  "LinkedExpenseCount": 0,
  "LinkedFixedAmountCount": 0
}
```

</div>
</details>

<details>
<summary>getUninvoicedSummary</summary>

<div>

Aggregated "what is ready to bill?" view: uninvoiced billable hours, time value, expense value, and fixed amount totals, grouped per customer (default) or per project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetUninvoicedSummaryQueries</code> | No | Query parameters: `groupBy` (Customer or Project), date filters |

**Returns:** `UninvoicedSummaryResult|error`

**Sample code:**

```ballerina
avaza:UninvoicedSummaryResult summary = check avazaClient->getUninvoicedSummary();
```

**Sample response:**

```json
{
  "Rows": [
    {
      "CustomerName": "Acme Corp",
      "CompanyID": 10,
      "UninvoicedHours": 40.5,
      "UninvoicedTimeValue": 6075.00,
      "UninvoicedExpenseValue": 250.00,
      "UninvoicedFixedAmountValue": 1500.00,
      "CurrencyCode": "USD"
    }
  ]
}
```

</div>
</details>

#### Invoice Templates

<details>
<summary>listInvoiceTemplates</summary>

<div>

Retrieves the invoice templates in the account with their IDs, names, type, and configuration, ordered by Name. INV and EST templates are used interchangeably on invoices and estimates; BILL templates are for bills only.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListInvoiceTemplatesQueries</code> | No | Query parameters: pagination and type filter |

**Returns:** `InvoiceTemplateList|error`

**Sample code:**

```ballerina
avaza:InvoiceTemplateList templates = check avazaClient->listInvoiceTemplates();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "InvoiceTemplates": [
    {
      "InvoiceTemplateID": 1,
      "Name": "Standard Invoice",
      "TemplateType": "INV",
      "IsDefault": true
    },
    {
      "InvoiceTemplateID": 2,
      "Name": "Detailed Estimate",
      "TemplateType": "EST",
      "IsDefault": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>getInvoiceTemplate</summary>

<div>

Retrieves a single invoice template by its Invoice Template ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int:Signed32</code> | Yes | Invoice Template ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InvoiceTemplateDetails|error`

**Sample code:**

```ballerina
avaza:InvoiceTemplateDetails template = check avazaClient->getInvoiceTemplate(1);
```

**Sample response:**

```json
{
  "InvoiceTemplateID": 1,
  "Name": "Standard Invoice",
  "TemplateType": "INV",
  "IsDefault": true,
  "ShowLogo": true,
  "ShowProjectColumn": true
}
```

</div>
</details>

#### Payments

<details>
<summary>listPayments</summary>

<div>

Retrieves a paginated list of customer payments, including allocations to specific invoices. Can filter by invoice or updated date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListPaymentsQueries</code> | No | Query parameters: invoice filter, updated date, pagination |

**Returns:** `PaymentList|error`

**Sample code:**

```ballerina
avaza:PaymentList payments = check avazaClient->listPayments();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Payments": [
    {
      "TransactionID": 14001,
      "PaymentDate": "2026-01-20",
      "Amount": 3000.00,
      "CurrencyCode": "USD",
      "PaymentMethod": "Bank Transfer"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPayment</summary>

<div>

Records a new customer payment. Optionally include allocations to apply the payment against specific invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewPayment</code> | Yes | The request body containing the new payment details and optional invoice allocations |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Payment|error`

**Sample code:**

```ballerina
avaza:NewPayment newPayment = {
    companyIDFK: 10,
    paymentDate: "2026-01-20",
    amount: 3000.00d,
    allocations: [{transactionID: 11001, amountApplied: 3000.00d}]
};
avaza:Payment payment = check avazaClient->createPayment(newPayment);
```

**Sample response:**

```json
{
  "TransactionID": 14002,
  "PaymentDate": "2026-01-20",
  "Amount": 3000.00,
  "CurrencyCode": "USD",
  "Allocations": [
    {
      "TransactionID": 11001,
      "InvoiceNumber": "INV-001",
      "AmountApplied": 3000.00
    }
  ]
}
```

</div>
</details>

<details>
<summary>getPayment</summary>

<div>

Retrieves a single customer payment by its Transaction ID, including allocations to invoices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Invoice Transaction ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Payment|error`

**Sample code:**

```ballerina
avaza:Payment payment = check avazaClient->getPayment(14001);
```

**Sample response:**

```json
{
  "TransactionID": 14001,
  "PaymentDate": "2026-01-20",
  "Amount": 3000.00,
  "CurrencyCode": "USD",
  "Allocations": [
    {
      "TransactionID": 11001,
      "InvoiceNumber": "INV-001",
      "AmountApplied": 3000.00
    }
  ]
}
```

</div>
</details>

#### Projects

<details>
<summary>lookupProjects</summary>

<div>

Retrieves a minimal dropdown list of active projects grouped by customer company, for search/autocomplete. Supports filtering by user timesheet access, company, project code, and search term.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>LookupProjectsQueries</code> | No | Query parameters: search term, company filter, project code, user timesheet access filter, pagination |

**Returns:** `ProjectDropdownList|error`

**Sample code:**

```ballerina
avaza:ProjectDropdownList projects = check avazaClient->lookupProjects();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "Companies": [
    {
      "CompanyID": 10,
      "CompanyName": "Acme Corp",
      "Projects": [
        {"ProjectID": 200, "ProjectTitle": "Website Redesign"},
        {"ProjectID": 201, "ProjectTitle": "Mobile App"}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>listProjects</summary>

<div>

Retrieves a paginated list of projects with details including status, billing type, budget, category, and date range. Supports filtering by company, category, owner, status, billable type, budget type, and creation date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListProjectsQueries</code> | No | Query parameters: pagination, company, category, status, tags, billing type, budget type, date filters |

**Returns:** `ProjectList|error`

**Sample code:**

```ballerina
avaza:ProjectList projects = check avazaClient->listProjects(companyIDFK = 10);
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "Projects": [
    {
      "ProjectID": 200,
      "ProjectTitle": "Website Redesign",
      "CompanyID": 10,
      "CompanyName": "Acme Corp",
      "ProjectStatusCode": "InProgress",
      "ProjectBillableTypeCode": "Hourly",
      "StartDate": "2026-01-01",
      "EndDate": "2026-03-31"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateProject</summary>

<div>

Updates an existing project. Only fields listed in the `FieldsToUpdate` array will be modified. When `ProjectBillableTypeCode` is updated, use `ScheduleRateUpdateOption` and `TimesheetRateUpdateOption` to control whether rate changes cascade to existing schedule bookings and timesheet entries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateProjectModel</code> | Yes | The request body containing the fields to update and their new values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectDetails|error`

**Sample code:**

```ballerina
avaza:UpdateProjectModel updatePayload = {
    projectID: 200,
    projectTitle: "Website Redesign v2",
    fieldsToUpdate: ["ProjectTitle"]
};
avaza:ProjectDetails project = check avazaClient->updateProject(updatePayload);
```

**Sample response:**

```json
{
  "ProjectID": 200,
  "ProjectTitle": "Website Redesign v2",
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "ProjectStatusCode": "InProgress",
  "StartDate": "2026-01-01",
  "EndDate": "2026-03-31",
  "CurrencyCode": "USD"
}
```

</div>
</details>

<details>
<summary>createProject</summary>

<div>

Creates a new project in Avaza, linked to a customer company. Optionally creates a new company if `CompanyName` is provided and not matched.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewProjectModel</code> | Yes | The request body containing the data for the new project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectDetails|error`

**Sample code:**

```ballerina
avaza:NewProjectModel newProject = {
    projectTitle: "Mobile App",
    companyIDFK: 10,
    startDate: "2026-02-01",
    endDate: "2026-06-30"
};
avaza:ProjectDetails project = check avazaClient->createProject(newProject);
```

**Sample response:**

```json
{
  "ProjectID": 202,
  "ProjectTitle": "Mobile App",
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "ProjectStatusCode": "NotStarted",
  "StartDate": "2026-02-01",
  "EndDate": "2026-06-30",
  "CurrencyCode": "USD",
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getProject</summary>

<div>

Retrieves full project details by Project ID, including sections, team members with rates and permissions, and project tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Project ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectDetails|error`

**Sample code:**

```ballerina
avaza:ProjectDetails project = check avazaClient->getProject(200);
```

**Sample response:**

```json
{
  "ProjectID": 200,
  "ProjectTitle": "Website Redesign",
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "ProjectStatusCode": "InProgress",
  "StartDate": "2026-01-01",
  "EndDate": "2026-03-31",
  "CurrencyCode": "USD",
  "Members": [
    {
      "UserID": 101,
      "UserName": "John Smith",
      "BillableRate": 150.00,
      "CanSeeAllTasks": true
    }
  ],
  "Tags": ["web", "redesign"]
}
```

</div>
</details>

#### Project Members

<details>
<summary>listProjectMembers</summary>

<div>

Retrieves a list of project members with rates and permissions. Include at least one of `ProjectID` or `UserID` parameters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListProjectMembersQueries</code> | No | Query parameters: `ProjectID` and/or `UserID` (at least one required) |

**Returns:** `ProjectMemberList|error`

**Sample code:**

```ballerina
avaza:ProjectMemberList members = check avazaClient->listProjectMembers(projectID = 200);
```

**Sample response:**

```json
{
  "ProjectMembers": [
    {
      "ProjectMemberID": 15001,
      "ProjectID": 200,
      "UserID": 101,
      "UserName": "John Smith",
      "BillableRate": 150.00,
      "CostRate": 80.00,
      "CanSeeAllTasks": true,
      "CanManageProject": false
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateProjectMember</summary>

<div>

Updates a project member's rates, budget, or permissions. Only fields listed in the `FieldsToUpdate` array will be modified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateProjectMember</code> | Yes | The request body containing the fields to update and their new values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectMemberDetails|error`

**Sample code:**

```ballerina
avaza:UpdateProjectMember updatePayload = {
    projectMemberID: 15001,
    billableRate: 175.00d,
    fieldsToUpdate: ["BillableRate"]
};
avaza:ProjectMemberDetails member = check avazaClient->updateProjectMember(updatePayload);
```

**Sample response:**

```json
{
  "ProjectMemberID": 15001,
  "ProjectID": 200,
  "UserID": 101,
  "UserName": "John Smith",
  "BillableRate": 175.00,
  "CostRate": 80.00,
  "CanSeeAllTasks": true
}
```

</div>
</details>

<details>
<summary>createProjectMember</summary>

<div>

Adds a user as a member of a project, setting their rates, budget, and permissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewProjectMember</code> | Yes | The request body containing the project ID, user ID, and optional rates and permissions |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectMemberDetails|error`

**Sample code:**

```ballerina
avaza:NewProjectMember newMember = {
    projectIDFK: 200,
    userIDFK: 102,
    billableRate: 150.00d,
    canSeeAllTasks: true
};
avaza:ProjectMemberDetails member = check avazaClient->createProjectMember(newMember);
```

**Sample response:**

```json
{
  "ProjectMemberID": 15002,
  "ProjectID": 200,
  "UserID": 102,
  "UserName": "Alice Johnson",
  "BillableRate": 150.00,
  "CanSeeAllTasks": true,
  "CanManageProject": false
}
```

</div>
</details>

#### Project Tags

<details>
<summary>listProjectTags</summary>

<div>

Retrieves all project tags in the account, sorted alphabetically by name. Tags are returned independently of whether they are currently assigned to any project, to populate tag pickers and filters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectTagList|error`

**Sample code:**

```ballerina
avaza:ProjectTagList tags = check avazaClient->listProjectTags();
```

**Sample response:**

```json
{
  "Tags": [
    {"Name": "backend"},
    {"Name": "frontend"},
    {"Name": "mobile"},
    {"Name": "web"}
  ]
}
```

</div>
</details>

#### Timesheet Categories

<details>
<summary>listTimesheetCategories</summary>

<div>

Retrieves the list of timesheet/billing categories assigned to projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListTimesheetCategoriesQueries</code> | No | Query parameters: project filter and pagination |

**Returns:** `ProjectTimesheetCategoryList|error`

**Sample code:**

```ballerina
avaza:ProjectTimesheetCategoryList categories = check avazaClient->listTimesheetCategories(projectIDFK = 200);
```

**Sample response:**

```json
{
  "TimesheetCategories": [
    {
      "ProjectTimesheetCategoryID": 16001,
      "ProjectID": 200,
      "CategoryName": "Development",
      "IsBillable": true,
      "BillableRate": 150.00,
      "BudgetHours": 100.0
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTimesheetCategory</summary>

<div>

Updates an existing project timesheet category assignment, including billable status, rate, and budget hours. Optionally cascades rate changes to existing schedule bookings and timesheet entries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssignProjectTimesheetCategory</code> | Yes | The request body containing the project ID, category ID, and fields to update. Use `ScheduleRateUpdateOption` and `TimesheetRateUpdateOption` to control cascade behaviour |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectTimesheetCategoryDetails|error`

**Sample code:**

```ballerina
avaza:AssignProjectTimesheetCategory updatePayload = {
    projectIDFK: 200,
    timesheetCategoryIDFK: 1,
    billableRate: 175.00d,
    fieldsToUpdate: ["BillableRate"]
};
avaza:ProjectTimesheetCategoryDetails category = check avazaClient->updateTimesheetCategory(updatePayload);
```

**Sample response:**

```json
{
  "ProjectTimesheetCategoryID": 16001,
  "ProjectID": 200,
  "CategoryName": "Development",
  "IsBillable": true,
  "BillableRate": 175.00,
  "BudgetHours": 100.0
}
```

</div>
</details>

<details>
<summary>createTimesheetCategory</summary>

<div>

Assigns a timesheet/billing category to a project, specifying billable status, rate, and budget hours.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssignProjectTimesheetCategory</code> | Yes | The request body containing the project ID, category ID, and optional rate and budget settings |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ProjectTimesheetCategoryDetails|error`

**Sample code:**

```ballerina
avaza:AssignProjectTimesheetCategory newCategory = {
    projectIDFK: 200,
    timesheetCategoryIDFK: 2,
    isBillable: true,
    billableRate: 120.00d
};
avaza:ProjectTimesheetCategoryDetails category = check avazaClient->createTimesheetCategory(newCategory);
```

**Sample response:**

```json
{
  "ProjectTimesheetCategoryID": 16002,
  "ProjectID": 200,
  "CategoryName": "Design",
  "IsBillable": true,
  "BillableRate": 120.00,
  "BudgetHours": null
}
```

</div>
</details>

#### Recurring Invoices

<details>
<summary>listRecurringInvoices</summary>

<div>

Retrieves a paginated list of recurring invoice profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListRecurringInvoicesQueries</code> | No | Query parameters: pagination and company filter |

**Returns:** `RecurringInvoiceList|error`

**Sample code:**

```ballerina
avaza:RecurringInvoiceList recurringInvoices = check avazaClient->listRecurringInvoices();
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "RecurringInvoices": [
    {
      "RecurringInvoiceProfileID": 17001,
      "CompanyID": 10,
      "CompanyName": "Acme Corp",
      "FrequencyCode": "Monthly",
      "NextInvoiceDate": "2026-02-01",
      "TotalAmount": 1000.00,
      "IsActive": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>getRecurringInvoice</summary>

<div>

Retrieves a single recurring invoice profile by its ID, including line items, schedule configuration, and next invoice date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Recurring Invoice Profile ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RecurringInvoice|error`

**Sample code:**

```ballerina
avaza:RecurringInvoice recurringInvoice = check avazaClient->getRecurringInvoice(17001);
```

**Sample response:**

```json
{
  "RecurringInvoiceProfileID": 17001,
  "CompanyID": 10,
  "CompanyName": "Acme Corp",
  "FrequencyCode": "Monthly",
  "StartDate": "2026-01-01",
  "NextInvoiceDate": "2026-02-01",
  "TotalAmount": 1000.00,
  "IsActive": true,
  "LineItems": [
    {
      "Description": "Monthly retainer",
      "Quantity": 1.0,
      "UnitPrice": 1000.00
    }
  ]
}
```

</div>
</details>

#### Schedule

<details>
<summary>listScheduleAssignments</summary>

<div>

Retrieves a paginated list of schedule assignments (daily allocation records derived from schedule series).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListScheduleAssignmentsQueries</code> | No | Query parameters: date range, user, project, pagination |

**Returns:** `ScheduleAssignmentList|error`

**Sample code:**

```ballerina
avaza:ScheduleAssignmentList assignments = check avazaClient->listScheduleAssignments(dateFrom = "2026-01-01", dateTo = "2026-01-31");
```

**Sample response:**

```json
{
  "TotalCount": 5,
  "PageSize": 20,
  "PageNumber": 1,
  "ScheduleAssignments": [
    {
      "ScheduleAssignmentID": 18001,
      "UserID": 101,
      "ProjectID": 200,
      "AssignmentDate": "2026-01-06",
      "Hours": 8.0
    }
  ]
}
```

</div>
</details>

<details>
<summary>addScheduleBooking</summary>

<div>

Creates a new project work schedule booking for a user over a date range with specified hours per day or total duration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateBooking</code> | Yes | The booking details including user, project, category, date range, and hours |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduleSeriesDetails|error`

**Sample code:**

```ballerina
avaza:CreateBooking newBooking = {
    userIDFK: 101,
    projectIDFK: 200,
    startDate: "2026-02-03",
    endDate: "2026-02-07",
    hoursPerDay: 8.0d
};
avaza:ScheduleSeriesDetails booking = check avazaClient->addScheduleBooking(newBooking);
```

**Sample response:**

```json
{
  "ScheduleSeriesID": 19001,
  "UserID": 101,
  "UserName": "John Smith",
  "ProjectID": 200,
  "ProjectTitle": "Website Redesign",
  "StartDate": "2026-02-03",
  "EndDate": "2026-02-07",
  "HoursPerDay": 8.0,
  "SeriesType": "Booking"
}
```

</div>
</details>

<details>
<summary>addScheduleLeave</summary>

<div>

Creates a new leave/time-off schedule booking for a user over a date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLeave</code> | Yes | The leave details including user, leave type, date range, and hours per day |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduleSeriesDetails|error`

**Sample code:**

```ballerina
avaza:CreateLeave newLeave = {
    leaveUserIDFK: 101,
    leaveTypeIDFK: 1,
    leaveStartDate: "2026-02-10",
    leaveEndDate: "2026-02-14",
    leaveHoursPerDay: 8.0d
};
avaza:ScheduleSeriesDetails leave = check avazaClient->addScheduleLeave(newLeave);
```

**Sample response:**

```json
{
  "ScheduleSeriesID": 19002,
  "UserID": 101,
  "UserName": "John Smith",
  "LeaveTypeName": "Annual Leave",
  "StartDate": "2026-02-10",
  "EndDate": "2026-02-14",
  "HoursPerDay": 8.0,
  "SeriesType": "Leave"
}
```

</div>
</details>

<details>
<summary>updateScheduleBooking</summary>

<div>

Updates an existing project work schedule booking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EditBooking</code> | Yes | The updated booking details. ScheduleSeriesID is required |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduleSeriesDetails|error`

**Sample code:**

```ballerina
avaza:EditBooking editPayload = {
    scheduleSeriesID: 19001,
    hoursPerDay: 6.0d
};
avaza:ScheduleSeriesDetails booking = check avazaClient->updateScheduleBooking(editPayload);
```

**Sample response:**

```json
{
  "ScheduleSeriesID": 19001,
  "UserID": 101,
  "ProjectID": 200,
  "StartDate": "2026-02-03",
  "EndDate": "2026-02-07",
  "HoursPerDay": 6.0,
  "SeriesType": "Booking"
}
```

</div>
</details>

<details>
<summary>updateScheduleLeave</summary>

<div>

Updates an existing leave schedule booking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EditLeave</code> | Yes | The updated leave details. ScheduleSeriesID is required |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduleSeriesDetails|error`

**Sample code:**

```ballerina
avaza:EditLeave editLeave = {
    scheduleSeriesID: 19002,
    leaveEndDate: "2026-02-13"
};
avaza:ScheduleSeriesDetails leave = check avazaClient->updateScheduleLeave(editLeave);
```

**Sample response:**

```json
{
  "ScheduleSeriesID": 19002,
  "UserID": 101,
  "LeaveTypeName": "Annual Leave",
  "StartDate": "2026-02-10",
  "EndDate": "2026-02-13",
  "HoursPerDay": 8.0,
  "SeriesType": "Leave"
}
```

</div>
</details>

<details>
<summary>listScheduleSeries</summary>

<div>

Retrieves a paginated list of schedule series (bookings and leave).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListScheduleSeriesQueries</code> | No | Query parameters: date range, user, project, pagination |

**Returns:** `ScheduleSeriesList|error`

**Sample code:**

```ballerina
avaza:ScheduleSeriesList series = check avazaClient->listScheduleSeries();
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "ScheduleSeries": [
    {
      "ScheduleSeriesID": 19001,
      "SeriesType": "Booking",
      "UserID": 101,
      "ProjectID": 200,
      "StartDate": "2026-02-03",
      "EndDate": "2026-02-07",
      "HoursPerDay": 8.0
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchScheduleSeries</summary>

<div>

Retrieves a paginated list of schedule series matching the provided filter criteria, supplied via POST body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScheduleSeriesFilterRequest</code> | Yes | A filter object containing criteria for retrieving schedule series records, including date ranges, user, project, and category filters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScheduleSeriesList|error`

**Sample code:**

```ballerina
avaza:ScheduleSeriesFilterRequest filterRequest = {
    startDateFrom: "2026-01-01",
    startDateTo: "2026-03-31",
    userIDFKs: [101, 102]
};
avaza:ScheduleSeriesList series = check avazaClient->searchScheduleSeries(filterRequest);
```

**Sample response:**

```json
{
  "TotalCount": 3,
  "PageSize": 20,
  "PageNumber": 1,
  "ScheduleSeries": [
    {
      "ScheduleSeriesID": 19003,
      "SeriesType": "Booking",
      "UserID": 102,
      "ProjectID": 201,
      
```json
      "StartDate": "2026-02-01",
      "EndDate": "2026-02-28",
      "HoursPerDay": 6.0
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteScheduleSeries</summary>

<div>

Deletes a schedule series (booking or leave) by its Schedule Series ID. Also removes all associated daily schedule assignments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the Schedule Series to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteScheduleSeriesQueries</code> | No | Optional query parameters |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteScheduleSeries(19001);
```

</div>
</details>

#### Sections

<details>
<summary>listSections</summary>

<div>

Retrieves a list of sections (task groups) within a project. Requires a `ProjectID` query parameter.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListSectionsQueries</code> | No | Query parameters: `ProjectID` (required) |

**Returns:** `SectionList|error`

**Sample code:**

```ballerina
avaza:SectionList sections = check avazaClient->listSections(projectID = 200);
```

**Sample response:**

```json
{
  "Sections": [
    {
      "SectionID": 20001,
      "Title": "Kickoff",
      "ProjectID": 200,
      "DisplayOrder": 1
    },
    {
      "SectionID": 20002,
      "Title": "Development",
      "ProjectID": 200,
      "DisplayOrder": 2
    }
  ]
}
```

</div>
</details>

<details>
<summary>createSection</summary>

<div>

Creates a new section (task group) within a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewSection</code> | Yes | The request body containing the project ID and section title |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SectionDetails|error`

**Sample code:**

```ballerina
avaza:NewSection newSection = {
    projectIDFK: 200,
    title: "Testing"
};
avaza:SectionDetails section = check avazaClient->createSection(newSection);
```

**Sample response:**

```json
{
  "SectionID": 20003,
  "Title": "Testing",
  "ProjectID": 200,
  "DisplayOrder": 3
}
```

</div>
</details>

<details>
<summary>deleteSection</summary>

<div>

Deletes a section by its Section ID. Cannot delete a section that contains tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteSectionQueries</code> | No | Query parameters: `SectionID` (the section to delete) |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteSection(sectionID = 20003);
```

</div>
</details>

#### Tasks

<details>
<summary>lookupTasks</summary>

<div>

Retrieves tasks grouped by section within a project for dropdown/autocomplete use. Requires a `projectID` parameter.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>LookupTasksQueries</code> | No | Query parameters: `projectID` (required), search term |

**Returns:** `TaskDropdownList|error`

**Sample code:**

```ballerina
avaza:TaskDropdownList tasks = check avazaClient->lookupTasks(projectID = 200);
```

**Sample response:**

```json
{
  "Sections": [
    {
      "SectionID": 20001,
      "Title": "Kickoff",
      "Tasks": [
        {"TaskID": 300, "Title": "Kickoff Meeting"},
        {"TaskID": 301, "Title": "Requirement Gathering"}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTasks</summary>

<div>

Retrieves a paginated list of tasks with details including assignees, dates, status, priority, tags, and time tracking. Supports filtering by project, section, status, priority, due date range, assigned user, completion state, and parent task hierarchy.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListTasksQueries</code> | No | Query parameters: project, section, status, priority, due date range, assigned user IDs, completed state, parent task, pagination |

**Returns:** `TaskList|error`

**Sample code:**

```ballerina
avaza:TaskList tasks = check avazaClient->listTasks(projectID = 200);
```

**Sample response:**

```json
{
  "TotalCount": 2,
  "PageSize": 20,
  "PageNumber": 1,
  "Tasks": [
    {
      "TaskID": 300,
      "Title": "Kickoff Meeting",
      "ProjectID": 200,
      "SectionID": 20001,
      "StatusCode": "NotStarted",
      "PriorityCode": "Medium",
      "DateStart": "2026-01-15",
      "DateDue": "2026-01-15",
      "EstimatedEffort": 2.0,
      "AssignedTo": [{"UserID": 101, "UserName": "John Smith"}]
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTask</summary>

<div>

Updates a task. Only fields listed in the `FieldsToUpdate` array will be modified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateTask</code> | Yes | The request body containing the task ID, fields to update, and updated values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskDetails|error`

**Sample code:**

```ballerina
avaza:UpdateTask updatePayload = {
    taskID: 300,
    statusCode: "InProgress",
    fieldsToUpdate: ["StatusCode"]
};
avaza:TaskDetails task = check avazaClient->updateTask(updatePayload);
```

**Sample response:**

```json
{
  "TaskID": 300,
  "Title": "Kickoff Meeting",
  "ProjectID": 200,
  "SectionID": 20001,
  "StatusCode": "InProgress",
  "PriorityCode": "Medium",
  "DateDue": "2026-01-15"
}
```

</div>
</details>

<details>
<summary>createTask</summary>

<div>

Creates a new task in a project section. Requires `ProjectIDFK`, `SectionIDFK`, and `Title`. Optionally assign users, set dates, priority, estimated effort, and tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewTask</code> | Yes | The request body containing the data for the new task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskDetails|error`

**Sample code:**

```ballerina
avaza:NewTask newTask = {
    projectIDFK: 200,
    sectionIDFK: 20001,
    title: "Kickoff Meeting",
    dateStart: "2026-01-15",
    dateDue: "2026-01-15"
};
avaza:TaskDetails task = check avazaClient->createTask(newTask);
```

**Sample response:**

```json
{
  "TaskID": 302,
  "Title": "Kickoff Meeting",
  "ProjectID": 200,
  "ProjectTitle": "Website Redesign",
  "SectionID": 20001,
  "SectionTitle": "Kickoff",
  "StatusCode": "NotStarted",
  "DateStart": "2026-01-15",
  "DateDue": "2026-01-15",
  "DateCreated": "2026-01-10T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Retrieves full task details by Task ID, including project context, section, assignees, dates, status, priority, tags, and time tracking information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Task ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskDetails|error`

**Sample code:**

```ballerina
avaza:TaskDetails task = check avazaClient->getTask(300);
```

**Sample response:**

```json
{
  "TaskID": 300,
  "Title": "Kickoff Meeting",
  "ProjectID": 200,
  "ProjectTitle": "Website Redesign",
  "SectionID": 20001,
  "SectionTitle": "Kickoff",
  "StatusCode": "NotStarted",
  "PriorityCode": "Medium",
  "DateStart": "2026-01-15",
  "DateDue": "2026-01-15",
  "EstimatedEffort": 2.0,
  "LoggedHours": 0.0,
  "AssignedTo": [{"UserID": 101, "UserName": "John Smith"}],
  "Tags": ["kickoff"]
}
```

</div>
</details>

<details>
<summary>deleteTask</summary>

<div>

Deletes a task by its Task ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the task to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteTaskQueries</code> | No | Optional query parameters |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteTask(302);
```

</div>
</details>

#### Task Discussions

<details>
<summary>listTaskDiscussions</summary>

<div>

Retrieves discussion/comment messages for a specific task, including replies, attachments, and system messages. Supports pagination via `startItem`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListTaskDiscussionsQueries</code> | No | Query parameters: `TaskID` (required), `startItem` for pagination |

**Returns:** `TaskDiscussion|error`

**Sample code:**

```ballerina
avaza:TaskDiscussion discussion = check avazaClient->listTaskDiscussions(taskID = 300);
```

**Sample response:**

```json
{
  "TaskID": 300,
  "TotalCount": 2,
  "Responses": [
    {
      "TaskDiscussionID": 21001,
      "Message": "Kickoff meeting scheduled for Friday.",
      "DateCreated": "2026-01-10T09:00:00Z",
      "UserID": 101,
      "UserName": "John Smith",
      "IsInternalNote": false,
      "Attachments": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTaskDiscussion</summary>

<div>

Edits an existing task comment (body and attachments). Author-only. Edits are silent: no new comment notification re-fires; only newly-added @mentions trigger their mention notification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EditTaskDiscussion</code> | Yes | Edited task comment body and final set of attachment IDs |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskDiscussionResponse|error`

**Sample code:**

```ballerina
avaza:EditTaskDiscussion editPayload = {
    taskDiscussionID: 21001,
    message: "Kickoff meeting rescheduled to Monday."
};
avaza:TaskDiscussionResponse response = check avazaClient->updateTaskDiscussion(editPayload);
```

**Sample response:**

```json
{
  "TaskDiscussionID": 21001,
  "TaskID": 300,
  "Message": "Kickoff meeting rescheduled to Monday.",
  "DateCreated": "2026-01-10T09:00:00Z",
  "DateUpdated": "2026-01-11T10:00:00Z",
  "UserID": 101,
  "UserName": "John Smith"
}
```

</div>
</details>

<details>
<summary>createTaskDiscussion</summary>

<div>

Posts a new comment/discussion message to a task. Supports plain comments, internal notes, replies to existing messages, and file attachments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewTaskDiscussion</code> | Yes | Discussion message payload |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskDiscussionResponse|error`

**Sample code:**

```ballerina
avaza:NewTaskDiscussion newMessage = {
    taskIDFK: 300,
    message: "All requirements have been reviewed and approved."
};
avaza:TaskDiscussionResponse response = check avazaClient->createTaskDiscussion(newMessage);
```

**Sample response:**

```json
{
  "TaskDiscussionID": 21002,
  "TaskID": 300,
  "Message": "All requirements have been reviewed and approved.",
  "DateCreated": "2026-01-12T14:00:00Z",
  "UserID": 101,
  "UserName": "John Smith",
  "IsInternalNote": false,
  "Attachments": []
}
```

</div>
</details>

#### Task Metadata

<details>
<summary>listTaskPriorities</summary>

<div>

Retrieves all task priority definitions configured in the account. Includes priority code, display name, color, and sort order. Results are ordered by DisplayOrder ascending.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskPriorityList|error`

**Sample code:**

```ballerina
avaza:TaskPriorityList priorities = check avazaClient->listTaskPriorities();
```

**Sample response:**

```json
{
  "TaskPriorities": [
    {"PriorityCode": "None", "DisplayName": "None", "Color": "#CCCCCC", "DisplayOrder": 1},
    {"PriorityCode": "Low", "DisplayName": "Low", "Color": "#00AA00", "DisplayOrder": 2},
    {"PriorityCode": "Medium", "DisplayName": "Medium", "Color": "#FFAA00", "DisplayOrder": 3},
    {"PriorityCode": "High", "DisplayName": "High", "Color": "#FF5500", "DisplayOrder": 4},
    {"PriorityCode": "Urgent", "DisplayName": "Urgent", "Color": "#FF0000", "DisplayOrder": 5}
  ]
}
```

</div>
</details>

<details>
<summary>listTaskStatuses</summary>

<div>

Retrieves all task status definitions configured in the account, grouped by task type. Includes status codes, display names, colors, sort order, and whether the status represents a completed state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskStatusList|error`

**Sample code:**

```ballerina
avaza:TaskStatusList statuses = check avazaClient->listTaskStatuses();
```

**Sample response:**

```json
{
  "TaskTypes": [
    {
      "TaskTypeID": 1,
      "TaskTypeName": "Task",
      "Statuses": [
        {"StatusCode": "NotStarted", "DisplayName": "Not Started", "IsComplete": false, "DisplayOrder": 1},
        {"StatusCode": "InProgress", "DisplayName": "In Progress", "IsComplete": false, "DisplayOrder": 2},
        {"StatusCode": "Complete", "DisplayName": "Complete", "IsComplete": true, "DisplayOrder": 3}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTaskTypes</summary>

<div>

Retrieves all task type definitions (workflow types) configured in the account, including name, icon, and whether it is the default type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaskTypeList|error`

**Sample code:**

```ballerina
avaza:TaskTypeList taskTypes = check avazaClient->listTaskTypes();
```

**Sample response:**

```json
{
  "TaskTypes": [
    {"AccountTaskTypeID": 1, "Name": "Task", "IsDefault": true},
    {"AccountTaskTypeID": 2, "Name": "Bug", "IsDefault": false},
    {"AccountTaskTypeID": 3, "Name": "Feature", "IsDefault": false}
  ]
}
```

</div>
</details>

#### Taxes

<details>
<summary>listTaxes</summary>

<div>

Retrieves all tax rates configured in the Avaza account, including tax components for compound taxes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TaxList|error`

**Sample code:**

```ballerina
avaza:TaxList taxes = check avazaClient->listTaxes();
```

**Sample response:**

```json
{
  "Taxes": [
    {
      "TaxID": 1,
      "TaxCode": "GST",
      "Name": "GST 10%",
      "Percentage": 10.0,
      "Components": [
        {"TaxComponentID": 1, "ComponentTaxCode": "GST", "Name": "GST", "Percentage": 10.0, "isCompound": false}
      ]
    }
  ]
}
```

</div>
</details>

#### Timesheets

<details>
<summary>listDeletedTimesheets</summary>

<div>

Retrieves deleted (tombstone) timesheet entries for synchronisation purposes. Admin access only. Supports filtering by deletion date, entry date range, and user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListDeletedTimesheetsQueries</code> | No | Query parameters: deletion date range, entry date range, user ID, pagination |

**Returns:** `DeletedTimesheetList|error`

**Sample code:**

```ballerina
avaza:DeletedTimesheetList deleted = check avazaClient->listDeletedTimesheets(deletedAfter = "2026-01-01");
```

**Sample response:**

```json
{
  "TotalCount": 1,
  "PageSize": 20,
  "PageNumber": 1,
  "DeletedTimesheets": [
    {
      "TimesheetEntryID": 13005,
      "UserID": 101,
      "ProjectID": 200,
      "EntryDate": "2026-01-05",
      "Duration": 2.0,
      "DateDeleted": "2026-01-10T15:00:00Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listTimesheets</summary>

<div>

Retrieves a paginated list of timesheet entries with rich filtering by date range, user, project, task, category, billable/invoiced status, approval status, and running timer state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListTimesheetsQueries</code> | No | Query parameters: date range, user, project, task, category, billable, invoiced, approval status, timer running, pagination |

**Returns:** `TimesheetList|error`

**Sample code:**

```ballerina
avaza:TimesheetList timesheets = check avazaClient->listTimesheets(
    entryDateFrom = "2026-01-01",
    entryDateTo = "2026-01-31"
);
```

**Sample response:**

```json
{
  "TotalCount": 3,
  "PageSize": 100,
  "PageNumber": 1,
  "Timesheets": [
    {
      "TimesheetEntryID": 13001,
      "UserID": 101,
      "UserName": "John Smith",
      "ProjectIDFK": 200,
      "ProjectTitle": "Website Redesign",
      "EntryDate": "2026-01-06",
      "Duration": 8.0,
      "IsBillable": true,
      "ApprovalStatus": "Draft",
      "Notes": "Frontend development"
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateTimesheet</summary>

<div>

Updates an existing timesheet entry. Only fields listed in `FieldsToUpdate` will be modified. `ProjectIDFK` is always required.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateTimesheetModel</code> | Yes | The request body containing the updated timesheet fields. Must include TimeSheetEntryID, ProjectIDFK, and FieldsToUpdate |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TimesheetDetails|error`

**Sample code:**

```ballerina
avaza:UpdateTimesheetModel updatePayload = {
    timeSheetEntryID: 13001,
    projectIDFK: 200,
    duration: 7.5d,
    fieldsToUpdate: ["Duration"]
};
avaza:TimesheetDetails timesheet = check avazaClient->updateTimesheet(updatePayload);
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13001,
  "UserID": 101,
  "ProjectIDFK": 200,
  "ProjectTitle": "Website Redesign",
  "EntryDate": "2026-01-06",
  "Duration": 7.5,
  "IsBillable": true,
  "ApprovalStatus": "Draft"
}
```

</div>
</details>

<details>
<summary>createTimesheet</summary>

<div>

Creates a new timesheet entry. If `Duration` is null or 0, a timer will be started automatically. Requires `ProjectIDFK` and `TimesheetCategoryIDFK`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewTimesheet</code> | Yes | The request body containing the data for the new timesheet entry |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TimesheetDetails|error`

**Sample code:**

```ballerina
avaza:NewTimesheet newEntry = {
    projectIDFK: 200,
    timesheetCategoryIDFK: 1,
    entryDate: "2026-01-07",
    duration: 6.0d,
    notes: "API integration"
};
avaza:TimesheetDetails timesheet = check avazaClient->createTimesheet(newEntry);
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13006,
  "UserID": 101,
  "ProjectIDFK": 200,
  "ProjectTitle": "Website Redesign",
  "TimesheetCategoryIDFK": 1,
  "CategoryName": "Development",
  "EntryDate": "2026-01-07",
  "Duration": 6.0,
  "IsBillable": true,
  "ApprovalStatus": "Draft",
  "Notes": "API integration"
}
```

</div>
</details>

<details>
<summary>getTimesheet</summary>

<div>

Retrieves a single timesheet entry by its Timesheet Entry ID, including user, project, category, approval, and timer details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | Timesheet Entry ID number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TimesheetDetails|error`

**Sample code:**

```ballerina
avaza:TimesheetDetails timesheet = check avazaClient->getTimesheet(13001);
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13001,
  "UserID": 101,
  "UserName": "John Smith",
  "ProjectIDFK": 200,
  "ProjectTitle": "Website Redesign",
  "CategoryName": "Development",
  "EntryDate": "2026-01-06",
  "Duration": 8.0,
  "IsBillable": true,
  "IsInvoiced": false,
  "ApprovalStatus": "Draft",
  "TimerRunning": false,
  "Notes": "Frontend development"
}
```

</div>
</details>

<details>
<summary>deleteTimesheet</summary>

<div>

Deletes a timesheet entry by its Timesheet Entry ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The Timesheet Entry ID of the entry to be deleted |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteTimesheetQueries</code> | No | Optional query parameters |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteTimesheet(13006);
```

</div>
</details>

<details>
<summary>approveTimesheets</summary>

<div>

Approves a batch of pending timesheet entries by their `TimeSheetEntryIDs`. Caller must have the Timesheet Approver role and permission to approve each specific entry. Mixed-eligibility batches return per-entry results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TimesheetApprovalRequest</code> | Yes | The request body containing the list of TimeSheetEntryIDs to approve and an optional approval note |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TimesheetApprovalBatchResponse|error`

**Sample code:**

```ballerina
avaza:TimesheetApprovalRequest approvalRequest = {
    timeSheetEntryIDs: [13001, 13002],
    note: "Approved for January billing"
};
avaza:TimesheetApprovalBatchResponse response = check avazaClient->approveTimesheets(approvalRequest);
```

**Sample response:**

```json
{
  "Results": [
    {"TimesheetEntryID": 13001, "Success": true, "NewStatus": "Approved"},
    {"TimesheetEntryID": 13002, "Success": true, "NewStatus": "Approved"}
  ],
  "Summary": {
    "TotalRequested": 2,
    "TotalApproved": 2,
    "TotalFailed": 0
  }
}
```

</div>
</details>

<details>
<summary>rejectTimesheets</summary>

<div>

Rejects a batch of pending or approved timesheet entries by their `TimeSheetEntryIDs`. Invoiced or paid entries cannot be rejected. By default sends a rejection notification email per affected timesheet user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TimesheetRejectionRequest</code> | Yes | The request body containing the list of TimeSheetEntryIDs to reject, an optional rejection reason, and an optional SendNotifications flag (default true) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TimesheetApprovalBatchResponse|error`

**Sample code:**

```ballerina
avaza:TimesheetRejectionRequest rejectionRequest = {
    timeSheetEntryIDs: [13003],
    reason: "Missing project notes"
};
avaza:TimesheetApprovalBatchResponse response = check avazaClient->rejectTimesheets(rejectionRequest);
```

**Sample response:**

```json
{
  "Results": [
    {"TimesheetEntryID": 13003, "Success": true, "NewStatus": "Rejected"}
  ],
  "Summary": {
    "TotalRequested": 1,
    "TotalRejected": 1,
    "TotalFailed": 0
  }
}
```

</div>
</details>

<details>
<summary>submitTimesheets</summary>

<div>

Submits timesheet entries for approval. Either provide a specific day (`WholeDayOf`) or any day within a week (`WholeWeekOf`) to submit all draft timesheets in that day or week.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>SubmitTimesheetsQueries</code> | No | Query parameters: `WholeDayOf` or `WholeWeekOf` (at least one required) |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->submitTimesheets(wholeWeekOf = "2026-01-06");
```

</div>
</details>

<details>
<summary>getTimesheetSummary</summary>

<div>

Retrieves aggregated timesheet statistics for a date range, with optional grouping by up to three dimensions (e.g., Project, User, Category, Task, Month). Requires `EntryDateFrom` and `EntryDateTo`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetTimesheetSummaryQueries</code> | No | Query parameters: `EntryDateFrom`, `EntryDateTo` (required), `groupBy` dimensions, user IDs, approval status filters |

**Returns:** `TimesheetSummaryResult|error`

**Sample code:**

```ballerina
avaza:TimesheetSummaryResult summary = check avazaClient->getTimesheetSummary(
    entryDateFrom = "2026-01-01",
    entryDateTo = "2026-01-31"
);
```

**Sample response:**

```json
{
  "EntryDateFrom": "2026-01-01",
  "EntryDateTo": "2026-01-31",
  "TotalHours": 160.0,
  "BillableHours": 140.0,
  "GroupingLevels": [],
  "GroupData": []
}
```

</div>
</details>

#### Timers

<details>
<summary>getRunningTimer</summary>

<div>

Checks if there is a currently running timer for the authenticated user (or an impersonated user). Returns timer start time, timesheet entry ID, and server time for clock synchronisation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetRunningTimerQueries</code> | No | Query parameters: optional user ID for impersonation |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} timer = check avazaClient->getRunningTimer();
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13004,
  "TimerStartedAt": "2026-01-15T09:30:00Z",
  "ServerTime": "2026-01-15T11:45:00Z",
  "IsRunning": true
}
```

</div>
</details>

<details>
<summary>startTimer</summary>

<div>

Starts a timer on an existing timesheet entry. If the entry is not on the current day or start/end times are enabled, a new timesheet entry is created for the timer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | ID of the timesheet entry to use as the basis for running a timer |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>StartTimerQueries</code> | No | Optional query parameters |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->startTimer(13001);
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13001,
  "TimerStartedAt": "2026-01-15T09:30:00Z",
  "IsRunning": true
}
```

</div>
</details>

<details>
<summary>stopTimer</summary>

<div>

Stops the running timer on a timesheet entry. The elapsed time is added to the entry's duration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int</code> | Yes | The ID of the existing timesheet entry that needs its timer stopped |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>StopTimerQueries</code> | No | Optional query parameters |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->stopTimer(13001);
```

**Sample response:**

```json
{
  "TimesheetEntryID": 13001,
  "Duration": 2.25,
  "IsRunning": false
}
```

</div>
</details>

#### Users

<details>
<summary>listUserProfiles</summary>

<div>

Retrieves a collection of users who have roles in the current Avaza account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListUserProfilesQueries</code> | No | Query parameters: pagination, archived filter, search term |

**Returns:** `UserList|error`

**Sample code:**

```ballerina
avaza:UserList users = check avazaClient->listUserProfiles();
```

**Sample response:**

```json
{
  "Users": [
    {
      "UserID": 101,
      "Firstname": "John",
      "Lastname": "Smith",
      "Email": "john.smith@example.com",
      "RoleCode": "Administrator",
      "IsArchived": false,
      "DefaultCostRate": 80.00
    }
  ]
}
```

</div>
</details>

<details>
<summary>updateUserProfile</summary>

<div>

Updates one or more fields on an existing user. Only fields named in `FieldsToUpdate` are written; fields listed but null in the payload are ignored.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateUserProfile</code> | Yes | UserID, FieldsToUpdate allowlist, and the fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
avaza:UpdateUserProfile updatePayload = {
    userID: 101,
    phone: "+1-555-0100",
    fieldsToUpdate: ["Phone"]
};
avaza:UserDetails user = check avazaClient->updateUserProfile(updatePayload);
```

**Sample response:**

```json
{
  "UserID": 101,
  "Firstname": "John",
  "Lastname": "Smith",
  "Email": "john.smith@example.com",
  "Phone": "+1-555-0100",
  "RoleCode": "Administrator",
  "IsArchived": false
}
```

</div>
</details>

<details>
<summary>createUserProfile</summary>

<div>

Creates a new user (team member or customer contact) in the current Avaza account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewUserProfile</code> | Yes | The new user details including email, name, and role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
avaza:NewUserProfile newUser = {
    firstname: "Alice",
    lastname: "Johnson",
    email: "alice.johnson@example.com",
    roleCode: "TeamMember"
};
avaza:UserDetails user = check avazaClient->createUserProfile(newUser);
```

**Sample response:**

```json
{
  "UserID": 103,
  "Firstname": "Alice",
  "Lastname": "Johnson",
  "Email": "alice.johnson@example.com",
  "RoleCode": "TeamMember",
  "IsArchived": false,
  "DateCreated": "2026-01-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>archiveUserProfile</summary>

<div>

Archives an existing user. Sets `IsArchived=true`, deletes all role assignments, and disables all `ProjectMember` rows, freeing any consumed paid-role seats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserProfileIDRequest</code> | Yes | The request body containing `&#123; UserID &#125;` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
avaza:UserProfileIDRequest archivePayload = {userID: 103};
avaza:UserDetails user = check avazaClient->archiveUserProfile(archivePayload);
```

**Sample response:**

```json
{
  "UserID": 103,
  "Firstname": "Alice",
  "Lastname": "Johnson",
  "Email": "alice.johnson@example.com",
  "IsArchived": true
}
```

</div>
</details>

<details>
<summary>unarchiveUserProfile</summary>

<div>

Unarchives a previously archived user. Does NOT restore roles or `ProjectMember` records; those must be re-added explicitly.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserProfileIDRequest</code> | Yes | The request body containing `&#123; UserID &#125;` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
avaza:UserProfileIDRequest unarchivePayload = {userID: 103};
avaza:UserDetails user = check avazaClient->unarchiveUserProfile(unarchivePayload);
```

**Sample response:**

```json
{
  "UserID": 103,
  "Firstname": "Alice",
  "Lastname": "Johnson",
  "Email": "alice.johnson@example.com",
  "IsArchived": false
}
```

</div>
</details>

#### Webhooks

<details>
<summary>listWebhooks</summary>

<div>

Retrieves all active webhook subscriptions for the authenticated account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WebhookList|error`

**Sample code:**

```ballerina
avaza:WebhookList webhooks = check avazaClient->listWebhooks();
```

**Sample response:**

```json
{
  "Webhooks": [
    {
      "SubscriptionID": 22001,
      "CallbackUrl": "https://my-app.example.com/avaza-webhook",
      "Events": ["timesheet_created", "invoice_sent"],
      "IsActive": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWebhook</summary>

<div>

Creates a new webhook subscription. On success, returns the ID of the new webhook subscription.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateSubscription</code> | Yes | Webhook subscription details including target URL and events |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SubscribeResult|error`

**Sample code:**

```ballerina
avaza:CreateSubscription subscription = {
    callbackUrl: "https://my-app.example.com/avaza-webhook",
    events: ["timesheet_created", "invoice_sent"]
};
avaza:SubscribeResult result = check avazaClient->createWebhook(subscription);
```

**Sample response:**

```json
{
  "SubscriptionID": 22002,
  "CallbackUrl": "https://my-app.example.com/avaza-webhook",
  "Events": ["timesheet_created", "invoice_sent"]
}
```

</div>
</details>

<details>
<summary>getWebhook</summary>

<div>

Retrieves a single webhook subscription by its Subscription ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int:Signed32</code> | Yes | The numeric Subscription ID of the webhook to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WebhookList|error`

**Sample code:**

```ballerina
avaza:WebhookList webhook = check avazaClient->getWebhook(22001);
```

**Sample response:**

```json
{
  "Webhooks": [
    {
      "SubscriptionID": 22001,
      "CallbackUrl": "https://my-app.example.com/avaza-webhook",
      "Events": ["timesheet_created", "invoice_sent"],
      "IsActive": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteWebhookByUrl</summary>

<div>

Deletes a webhook subscription by its callback URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteWebhookByUrlQueries</code> | No | Query parameters: `callbackUrl` (the URL of the webhook subscription to delete) |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteWebhookByUrl(callbackUrl = "https://my-app.example.com/avaza-webhook");
```

</div>
</details>

<details>
<summary>deleteWebhook</summary>

<div>

Deletes a webhook subscription by its Subscription ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>int:Signed32</code> | Yes | The numeric Subscription ID of the webhook to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check avazaClient->deleteWebhook(22002);
```

</div>
</details>