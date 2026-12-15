---
connector: true
connector_name: "flatapi"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Flatapi connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides access to the Flat music notation platform to create, import, browse, update and export music scores, and manage education resources such as organizations, classes, rosters and assignments. |

---

## Client

Provides access to the Flat music notation platform for creating, managing, and exporting music scores, education resources, classes, assignments, and organization administration.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Authentication configuration: either a bearer token or OAuth2 refresh token grant |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Setting for `forwarded`/`x-forwarded` header |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/flatapi;

flatapi:ConnectionConfig config = {
    auth: {token: "<your-flat-access-token>"}
};
flatapi:Client flatClient = check new (config);
```

To use OAuth2 refresh token grant:

```ballerina
import ballerinax/flatapi;

flatapi:ConnectionConfig config = {
    auth: {
        clientId: "<oauth2-client-id>",
        clientSecret: "<oauth2-client-secret>",
        refreshToken: "<oauth2-refresh-token>"
    }
};
flatapi:Client flatClient = check new (config);
```

### Operations

#### Billing

<details>
<summary>listBillingCreditsHistory</summary>

<div>

Lists the credit transaction history for the authenticated user's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListBillingCreditsHistoryQueries</code> | No | Query parameters for the request |

**Returns:** `CreditTransactionList|error`

**Sample code:**

```ballerina
flatapi:CreditTransactionList history = check flatClient->listBillingCreditsHistory();
```

**Sample response:**

```json
{
  "transactions": [
    {
      "id": "trans-001",
      "type": "usage",
      "credits": 5,
      "date": "2024-03-20T10:00:00Z",
      "description": "OMR job processing"
    }
  ],
  "totalCredits": 95
}
```

</div>
</details>

#### Classes

<details>
<summary>listClasses</summary>

<div>

Lists the education classes available to the currently authenticated user, filtered optionally by state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListClassesQueries</code> | No | Query parameters; `state` filters by `"active"`, `"inactive"`, or `"archived"` (default `"active"`) |

**Returns:** `ClassDetails[]|error`

**Sample code:**

```ballerina
flatapi:ClassDetails[] classes = check flatClient->listClasses(state = "active");
```

**Sample response:**

```json
[
  {
    "id": "60a1b2c3d4e5f6a7b8c9d0e1",
    "name": "Music Theory 101",
    "state": "active",
    "section": "Period 2",
    "enrollmentCode": "MUSIC42",
    "owner": "teacher-user-id"
  }
]
```

</div>
</details>

<details>
<summary>createClass</summary>

<div>

Creates a new education class with the provided details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ClassCreation</code> | Yes | Details of the class to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails created = check flatClient->createClass({name: "Music Theory 101"});
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "active",
  "enrollmentCode": "MUSIC42",
  "owner": "teacher-user-id"
}
```

</div>
</details>

<details>
<summary>getClass</summary>

<div>

Retrieves the full details of a single class by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails classInfo = check flatClient->getClass("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "active",
  "section": "Period 2",
  "enrollmentCode": "MUSIC42"
}
```

</div>
</details>

<details>
<summary>updateClass</summary>

<div>

Updates the metadata of an existing class and returns the updated class details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `payload` | <code>ClassUpdate</code> | Yes | Fields of the class to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails updated = check flatClient->updateClass("60a1b2c3d4e5f6a7b8c9d0e1", {name: "Advanced Music Theory"});
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Advanced Music Theory",
  "state": "active",
  "enrollmentCode": "MUSIC42"
}
```

</div>
</details>

<details>
<summary>archiveClass</summary>

<div>

Archives a class, moving it to the archived state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails archived = check flatClient->archiveClass("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "archived"
}
```

</div>
</details>

<details>
<summary>unarchiveClass</summary>

<div>

Removes the archived status from a class, restoring it to active.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails restored = check flatClient->unarchiveClass("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "active"
}
```

</div>
</details>

<details>
<summary>activateClass</summary>

<div>

Activates a class that is in the inactive state, making it accessible to enrolled students.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails activated = check flatClient->activateClass("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "active"
}
```

</div>
</details>

<details>
<summary>addClassUser</summary>

<div>

Adds a user to a class by their unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `user` | <code>string</code> | Yes | Unique identifier of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->addClassUser("60a1b2c3d4e5f6a7b8c9d0e1", "student-user-id");
```

</div>
</details>

<details>
<summary>deleteClassUser</summary>

<div>

Removes a user from a class, revoking their membership.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `user` | <code>string</code> | Yes | Unique identifier of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteClassUser("60a1b2c3d4e5f6a7b8c9d0e1", "student-user-id");
```

</div>
</details>

<details>
<summary>listClassStudentSubmissions</summary>

<div>

Lists all assignment submissions made by a specific student in a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `user` | <code>string</code> | Yes | Unique identifier of the student |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission[]|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission[] submissions = check flatClient->listClassStudentSubmissions("60a1b2c3d4e5f6a7b8c9d0e1", "student-user-id");
```

**Sample response:**

```json
[
  {
    "id": "62c3d4e5f6a7b8c9d0e1f2a3",
    "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
    "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
    "creator": "student-user-id",
    "creationDate": "2024-03-15T09:00:00Z",
    "state": "turnedIn"
  }
]
```

</div>
</details>

<details>
<summary>createTestStudentAccount</summary>

<div>

Creates a test student account for a class so teachers can preview the student experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>CreateTestStudentAccountQueries</code> | No | Query parameters for the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
flatapi:UserDetails testStudent = check flatClient->createTestStudentAccount("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
{
  "id": "test-student-abc",
  "username": "test.student.music101",
  "name": "Test Student",
  "type": "student"
}
```

</div>
</details>

<details>
<summary>enrollClass</summary>

<div>

Enrolls the authenticated user into a class using an enrollment code provided by the teacher.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `enrollmentCode` | <code>string</code> | Yes | The enrollment code, available to the teacher in `ClassDetails` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassDetails|error`

**Sample code:**

```ballerina
flatapi:ClassDetails joined = check flatClient->enrollClass("MUSIC42");
```

**Sample response:**

```json
{
  "id": "60a1b2c3d4e5f6a7b8c9d0e1",
  "name": "Music Theory 101",
  "state": "active",
  "enrollmentCode": "MUSIC42"
}
```

</div>
</details>

#### Assignments

<details>
<summary>listAssignments</summary>

<div>

Lists all assignments for a given class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassAssignment[]|error`

**Sample code:**

```ballerina
flatapi:ClassAssignment[] assignments = check flatClient->listAssignments("60a1b2c3d4e5f6a7b8c9d0e1");
```

**Sample response:**

```json
[
  {
    "id": "61b2c3d4e5f6a7b8c9d0e1f2",
    "title": "Compose a Melody",
    "state": "active",
    "type": "newScore",
    "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
    "dueDate": "2024-04-01T23:59:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createClassAssignment</summary>

<div>

Creates a new assignment in a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `payload` | <code>ClassAssignmentUpdate</code> | Yes | Details of the assignment to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment assignment = check flatClient->createClassAssignment("60a1b2c3d4e5f6a7b8c9d0e1", {title: "Compose a Melody", type: "newScore"});
```

**Sample response:**

```json
{
  "id": "61b2c3d4e5f6a7b8c9d0e1f2",
  "title": "Compose a Melody",
  "state": "active",
  "type": "newScore",
  "dueDate": "2024-04-01T23:59:00Z"
}
```

</div>
</details>

<details>
<summary>getAssignment</summary>

<div>

Retrieves a single assignment by its unique identifier within a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment assignment = check flatClient->getAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```json
{
  "id": "61b2c3d4e5f6a7b8c9d0e1f2",
  "title": "Compose a Melody",
  "state": "active",
  "type": "newScore",
  "dueDate": "2024-04-01T23:59:00Z"
}
```

</div>
</details>

<details>
<summary>updateClassAssignment</summary>

<div>

Updates an existing assignment's properties and returns the updated assignment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `payload` | <code>ClassAssignmentUpdate</code> | Yes | Assignment properties to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment updated = check flatClient->updateClassAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", {title: "Compose a Theme"});
```

**Sample response:**

```json
{
  "id": "61b2c3d4e5f6a7b8c9d0e1f2",
  "title": "Compose a Theme",
  "state": "active",
  "type": "newScore"
}
```

</div>
</details>

<details>
<summary>deleteAssignment</summary>

<div>

Permanently deletes an assignment from a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

</div>
</details>

<details>
<summary>copyAssignment</summary>

<div>

Copies an assignment to another class or location, returning the newly created assignment copy.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the source class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment to copy |
| `payload` | <code>AssignmentCopy</code> | Yes | Destination of the assignment copy |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentCopyResponse|error`

**Sample code:**

```ballerina
flatapi:AssignmentCopyResponse copied = check flatClient->copyAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", {classroom: "target-class-id"});
```

**Sample response:**

```json
{
  "assignment": {
    "id": "new-assign-def456",
    "title": "Compose a Melody",
    "state": "draft",
    "classroom": "target-class-id",
    "type": "newScore"
  }
}
```

</div>
</details>

<details>
<summary>archiveAssignment</summary>

<div>

Archives an assignment, preventing further submissions while retaining existing ones.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment archived = check flatClient->archiveAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```json
{
  "id": "61b2c3d4e5f6a7b8c9d0e1f2",
  "title": "Compose a Melody",
  "state": "archived",
  "type": "newScore"
}
```

</div>
</details>

<details>
<summary>unarchiveAssignment</summary>

<div>

Restores an archived assignment to the active state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment restored = check flatClient->unarchiveAssignment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```json
{
  "id": "61b2c3d4e5f6a7b8c9d0e1f2",
  "title": "Compose a Melody",
  "state": "active",
  "type": "newScore"
}
```

</div>
</details>

#### Submissions

<details>
<summary>getSubmissions</summary>

<div>

Lists all student submissions for a specific assignment in a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission[]|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission[] submissions = check flatClient->getSubmissions("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```json
[
  {
    "id": "62c3d4e5f6a7b8c9d0e1f2a3",
    "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
    "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
    "creator": "student-user-id",
    "creationDate": "2024-03-15T09:00:00Z",
    "state": "turnedIn"
  }
]
```

</div>
</details>

<details>
<summary>createSubmission</summary>

<div>

Creates or edits a student's submission for an assignment, including the ability to submit it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `payload` | <code>AssignmentSubmissionUpdate</code> | Yes | Submission content to create, edit, or submit |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission submission = check flatClient->createSubmission("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", {attachments: [{score: "score-id-abc"}]});
```

**Sample response:**

```json
{
  "id": "62c3d4e5f6a7b8c9d0e1f2a3",
  "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
  "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
  "creator": "student-user-id",
  "creationDate": "2024-03-15T09:00:00Z",
  "state": "created"
}
```

</div>
</details>

<details>
<summary>exportSubmissionsReviewsAsCsv</summary>

<div>

Exports the grades and reviews for all submissions of an assignment as a CSV file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] csvData = check flatClient->exportSubmissionsReviewsAsCsv("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```
student_id,student_name,submission_state,grade
student-001,Alice Smith,graded,95
student-002,Bob Jones,turnedIn,
```

</div>
</details>

<details>
<summary>exportSubmissionsReviewsAsExcel</summary>

<div>

Exports the grades and reviews for all submissions of an assignment as an Excel (.xlsx) binary file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] excelData = check flatClient->exportSubmissionsReviewsAsExcel("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2");
```

**Sample response:**

```
<binary Excel (.xlsx) file content>
```

</div>
</details>

<details>
<summary>getSubmission</summary>

<div>

Retrieves a single student submission by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission submission = check flatClient->getSubmission("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3");
```

**Sample response:**

```json
{
  "id": "62c3d4e5f6a7b8c9d0e1f2a3",
  "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
  "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
  "creator": "student-user-id",
  "creationDate": "2024-03-15T09:00:00Z",
  "state": "turnedIn",
  "grade": 95
}
```

</div>
</details>

<details>
<summary>editSubmission</summary>

<div>

Edits an existing submission's properties, such as updating the grade or return status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `payload` | <code>AssignmentSubmissionUpdate</code> | Yes | Submission properties to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission updated = check flatClient->editSubmission("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3", {grade: 90, return: true});
```

**Sample response:**

```json
{
  "id": "62c3d4e5f6a7b8c9d0e1f2a3",
  "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
  "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
  "creator": "student-user-id",
  "state": "returned",
  "grade": 90
}
```

</div>
</details>

<details>
<summary>deleteSubmission</summary>

<div>

Resets a submission to the initial created state, clearing submitted content and grade.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission reset = check flatClient->deleteSubmission("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3");
```

**Sample response:**

```json
{
  "id": "62c3d4e5f6a7b8c9d0e1f2a3",
  "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
  "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
  "creator": "student-user-id",
  "state": "created"
}
```

</div>
</details>

<details>
<summary>getSubmissionHistory</summary>

<div>

Retrieves the full event history of a submission, showing state transitions over time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmissionHistory[]|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmissionHistory[] history = check flatClient->getSubmissionHistory("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3");
```

**Sample response:**

```json
[
  {
    "date": "2024-03-15T09:00:00Z",
    "event": "created"
  },
  {
    "date": "2024-03-18T14:30:00Z",
    "event": "turnedIn"
  }
]
```

</div>
</details>

<details>
<summary>getSubmissionComments</summary>

<div>

Lists all teacher feedback comments on a specific submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmissionComment[]|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmissionComment[] comments = check flatClient->getSubmissionComments("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3");
```

**Sample response:**

```json
[
  {
    "id": "sub-comment-abc",
    "user": "teacher-user-id",
    "comment": "Excellent work on the rhythm section!",
    "date": "2024-03-20T10:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>addSubmissionComment</summary>

<div>

Adds a teacher feedback comment to a student submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `payload` | <code>AssignmentSubmissionCommentCreation</code> | Yes | The feedback comment to add |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmissionComment|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmissionComment comment = check flatClient->addSubmissionComment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3", {comment: "Great dynamics in the final movement!"});
```

**Sample response:**

```json
{
  "id": "sub-comment-new",
  "user": "teacher-user-id",
  "comment": "Great dynamics in the final movement!",
  "date": "2024-03-21T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateSubmissionComment</summary>

<div>

Updates an existing feedback comment on a submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `comment` | <code>string</code> | Yes | Unique identifier of the comment |
| `payload` | <code>AssignmentSubmissionCommentCreation</code> | Yes | The updated feedback comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmissionComment|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmissionComment updated = check flatClient->updateSubmissionComment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3", "sub-comment-abc", {comment: "Excellent work overall!"});
```

**Sample response:**

```json
{
  "id": "sub-comment-abc",
  "user": "teacher-user-id",
  "comment": "Excellent work overall!",
  "date": "2024-03-21T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteSubmissionComment</summary>

<div>

Deletes a feedback comment from a submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'class` | <code>string</code> | Yes | Unique identifier of the class |
| `assignment` | <code>string</code> | Yes | Unique identifier of the assignment |
| `submission` | <code>string</code> | Yes | Unique identifier of the submission |
| `comment` | <code>string</code> | Yes | Unique identifier of the comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteSubmissionComment("60a1b2c3d4e5f6a7b8c9d0e1", "61b2c3d4e5f6a7b8c9d0e1f2", "62c3d4e5f6a7b8c9d0e1f2a3", "sub-comment-abc");
```

</div>
</details>

#### Collections

<details>
<summary>listCollections</summary>

<div>

Lists all collections owned by or accessible to the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListCollectionsQueries</code> | No | Query parameters for pagination and filtering |

**Returns:** `Collection[]|error`

**Sample code:**

```ballerina
flatapi:Collection[] collections = check flatClient->listCollections();
```

**Sample response:**

```json
[
  {
    "id": "63d4e5f6a7b8c9d0e1f2a3b4",
    "title": "My Compositions",
    "privacy": "private",
    "htmlUrl": "https://flat.io/collection/63d4e5f6a7b8c9d0e1f2a3b4"
  }
]
```

</div>
</details>

<details>
<summary>createCollection</summary>

<div>

Creates a new score collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CollectionCreation</code> | Yes | Details of the collection to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
flatapi:Collection collection = check flatClient->createCollection({title: "My Compositions", privacy: "private"});
```

**Sample response:**

```json
{
  "id": "63d4e5f6a7b8c9d0e1f2a3b4",
  "title": "My Compositions",
  "privacy": "private",
  "htmlUrl": "https://flat.io/collection/63d4e5f6a7b8c9d0e1f2a3b4"
}
```

</div>
</details>

<details>
<summary>getCollection</summary>

<div>

Retrieves metadata for a collection by its unique identifier or alias (`root`, `app`, `trash`, `allScores`, `collaborations`, `likes`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetCollectionQueries</code> | No | Query parameters for the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
flatapi:Collection collection = check flatClient->getCollection("allScores");
```

**Sample response:**

```json
{
  "id": "allScores",
  "title": "All Scores",
  "privacy": "private",
  "htmlUrl": "https://flat.io/collection/allScores"
}
```

</div>
</details>

<details>
<summary>editCollection</summary>

<div>

Updates the metadata of an existing collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `payload` | <code>CollectionModification</code> | Yes | Collection metadata to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
flatapi:Collection updated = check flatClient->editCollection("63d4e5f6a7b8c9d0e1f2a3b4", {title: "Best Compositions"});
```

**Sample response:**

```json
{
  "id": "63d4e5f6a7b8c9d0e1f2a3b4",
  "title": "Best Compositions",
  "privacy": "private",
  "htmlUrl": "https://flat.io/collection/63d4e5f6a7b8c9d0e1f2a3b4"
}
```

</div>
</details>

<details>
<summary>deleteCollection</summary>

<div>

Permanently deletes a collection. Scores within the collection are not deleted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteCollection("63d4e5f6a7b8c9d0e1f2a3b4");
```

</div>
</details>

<details>
<summary>untrashCollection</summary>

<div>

> **Deprecated.** This operation is no longer supported and always returns a bad request error.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier of the collection |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check flatClient->untrashCollection("63d4e5f6a7b8c9d0e1f2a3b4");
```

**Sample response:**

```json
{
  "message": "Bad request - Operation no longer supported"
}
```

</div>
</details>

<details>
<summary>listCollectionScores</summary>

<div>

Lists all scores contained in a collection, supporting virtual collections (`allScores`, `collaborations`, `likes`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListCollectionScoresQueries</code> | No | Query parameters for pagination and filtering |

**Returns:** `ScoreDetails[]|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails[] scores = check flatClient->listCollectionScores("allScores", 'limit = 5);
```

**Sample response:**

```json
[
  {
    "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "title": "My Symphony No. 1",
    "privacy": "public",
    "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d",
    "creationDate": "2024-01-15T10:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>addScoreToCollection</summary>

<div>

Adds an existing score to a collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>AddScoreToCollectionQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreDetails|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails score = check flatClient->addScoreToCollection("63d4e5f6a7b8c9d0e1f2a3b4", "5f3e4a2b1c0d9e8f7a6b5c4d");
```

**Sample response:**

```json
{
  "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "title": "My Symphony No. 1",
  "privacy": "public",
  "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d"
}
```

</div>
</details>

<details>
<summary>deleteScoreFromCollection</summary>

<div>

Removes a score from a collection without deleting the score itself.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | Unique identifier or alias of the collection |
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteScoreFromCollectionQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteScoreFromCollection("63d4e5f6a7b8c9d0e1f2a3b4", "5f3e4a2b1c0d9e8f7a6b5c4d");
```

</div>
</details>

#### Education Resources

<details>
<summary>listEduResources</summary>

<div>

Lists education resources in a resource library or folder with optional filtering by subject, assignment type, and grade level.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListEduResourcesQueries</code> | No | Query parameters including `parent`, `subjects`, `assignmentTypes`, and `grades` filters |

**Returns:** `EduResource[]|error`

**Sample code:**

```ballerina
flatapi:EduResource[] resources = check flatClient->listEduResources();
```

**Sample response:**

```json
[
  {
    "id": "64e5f6a7b8c9d0e1f2a3b4c5",
    "title": "Beethoven Study Guide",
    "type": "assignment",
    "privacy": "organizationPublic"
  }
]
```

</div>
</details>

<details>
<summary>createEduResource</summary>

<div>

Creates a new education resource such as an assignment template or folder within a resource library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EduResourceCreation</code> | Yes | Details of the education resource to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResource|error`

**Sample code:**

```ballerina
flatapi:EduResource resource = check flatClient->createEduResource({title: "Rhythm Exercise", type: "assignment"});
```

**Sample response:**

```json
{
  "id": "64e5f6a7b8c9d0e1f2a3b4c5",
  "title": "Rhythm Exercise",
  "type": "assignment",
  "privacy": "private"
}
```

</div>
</details>

<details>
<summary>listEduLibraries</summary>

<div>

Lists all education resource libraries accessible to the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduLibrary[]|error`

**Sample code:**

```ballerina
flatapi:EduLibrary[] libraries = check flatClient->listEduLibraries();
```

**Sample response:**

```json
[
  {
    "id": "lib-abc123",
    "name": "School Resource Library",
    "privacy": "organizationPublic"
  }
]
```

</div>
</details>

<details>
<summary>getEduResource</summary>

<div>

Retrieves the full metadata of a single education resource by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResource|error`

**Sample code:**

```ballerina
flatapi:EduResource resource = check flatClient->getEduResource("64e5f6a7b8c9d0e1f2a3b4c5");
```

**Sample response:**

```json
{
  "id": "64e5f6a7b8c9d0e1f2a3b4c5",
  "title": "Beethoven Study Guide",
  "type": "assignment",
  "privacy": "organizationPublic"
}
```

</div>
</details>

<details>
<summary>updateEduResource</summary>

<div>

Updates the metadata of an existing education resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>EduResourceUpdate</code> | Yes | Education resource metadata to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResource|error`

**Sample code:**

```ballerina
flatapi:EduResource updated = check flatClient->updateEduResource("64e5f6a7b8c9d0e1f2a3b4c5", {title: "Beethoven Symphony Guide"});
```

**Sample response:**

```json
{
  "id": "64e5f6a7b8c9d0e1f2a3b4c5",
  "title": "Beethoven Symphony Guide",
  "type": "assignment",
  "privacy": "organizationPublic"
}
```

</div>
</details>

<details>
<summary>deleteEduResource</summary>

<div>

Permanently deletes an education resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteEduResource("64e5f6a7b8c9d0e1f2a3b4c5");
```

</div>
</details>

<details>
<summary>moveEduResource</summary>

<div>

Moves an education resource to a different folder within the resource library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>EduResourceMove</code> | Yes | Destination folder for the education resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResource|error`

**Sample code:**

```ballerina
flatapi:EduResource moved = check flatClient->moveEduResource("64e5f6a7b8c9d0e1f2a3b4c5", {destination: "destination-folder-id"});
```

**Sample response:**

```json
{
  "id": "64e5f6a7b8c9d0e1f2a3b4c5",
  "title": "Beethoven Study Guide",
  "type": "assignment",
  "privacy": "organizationPublic",
  "parent": "destination-folder-id"
}
```

</div>
</details>

<details>
<summary>copyEduResource</summary>

<div>

Copies an education resource into a specified resource library or folder.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>EduResourceCopy</code> | Yes | Destination library or folder identifier (`root` for top-level) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResource|error`

**Sample code:**

```ballerina
flatapi:EduResource copied = check flatClient->copyEduResource("64e5f6a7b8c9d0e1f2a3b4c5", {destination: "root"});
```

**Sample response:**

```json
{
  "id": "new-resource-xyz789",
  "title": "Beethoven Study Guide",
  "type": "assignment",
  "privacy": "private"
}
```

</div>
</details>

<details>
<summary>copyEduResourceToDemoClass</summary>

<div>

Copies an education assignment resource to the teacher's demo class, allowing a preview of the student experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassAssignment|error`

**Sample code:**

```ballerina
flatapi:ClassAssignment demoAssignment = check flatClient->copyEduResourceToDemoClass("64e5f6a7b8c9d0e1f2a3b4c5");
```

**Sample response:**

```json
{
  "id": "demo-assign-abc123",
  "title": "Beethoven Study Guide",
  "state": "active",
  "type": "newScore",
  "classroom": "demo-class-id"
}
```

</div>
</details>

<details>
<summary>useEduResourceInClass</summary>

<div>

Copies an education resource assignment into a chosen class, creating a class assignment from the resource template.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>EduResourceUseInClass</code> | Yes | The destination class and options |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClassAssignment|error`

**Sample code:**

```ballerina
flatapi:ClassAssignment classAssignment = check flatClient->useEduResourceInClass("64e5f6a7b8c9d0e1f2a3b4c5", {classroom: "60a1b2c3d4e5f6a7b8c9d0e1"});
```

**Sample response:**

```json
{
  "id": "class-assign-new123",
  "title": "Beethoven Study Guide",
  "state": "active",
  "type": "newScore",
  "classroom": "60a1b2c3d4e5f6a7b8c9d0e1"
}
```

</div>
</details>

<details>
<summary>createEduResourceLtiLink</summary>

<div>

Creates an LTI deep-link URL for an education resource, enabling embedding in LMS platforms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EduResourceLtiLink|error`

**Sample code:**

```ballerina
flatapi:EduResourceLtiLink ltiLink = check flatClient->createEduResourceLtiLink("64e5f6a7b8c9d0e1f2a3b4c5");
```

**Sample response:**

```json
{
  "url": "https://flat.io/lti/resources/64e5f6a7b8c9d0e1f2a3b4c5",
  "resourceId": "64e5f6a7b8c9d0e1f2a3b4c5"
}
```

</div>
</details>

<details>
<summary>updateEduResourceAssignment</summary>

<div>

Updates the assignment properties of an education resource, such as instructions or score templates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'resource` | <code>string</code> | Yes | Unique identifier of the resource |
| `payload` | <code>AssignmentUpdate</code> | Yes | Assignment properties to update on the education resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Assignment|error`

**Sample code:**

```ballerina
flatapi:Assignment assignment = check flatClient->updateEduResourceAssignment("64e5f6a7b8c9d0e1f2a3b4c5", {title: "Updated Study Guide"});
```

**Sample response:**

```json
{
  "id": "64e5f6a7b8c9d0e1f2a3b4c5",
  "title": "Updated Study Guide",
  "state": "active",
  "type": "newScore"
}
```

</div>
</details>

#### Groups

<details>
<summary>listGroups</summary>

<div>

Lists all groups in the organization, optionally filtered by type or class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListGroupsQueries</code> | No | Query parameters for filtering groups |

**Returns:** `GroupDetails[]|error`

**Sample code:**

```ballerina
flatapi:GroupDetails[] groups = check flatClient->listGroups();
```

**Sample response:**

```json
[
  {
    "id": "65f6a7b8c9d0e1f2a3b4c5d6",
    "name": "Orchestra Students",
    "type": "classStudentsSubGroup",
    "usersCount": 15
  }
]
```

</div>
</details>

<details>
<summary>createGroup</summary>

<div>

Creates a new student group within a class.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GroupCreation</code> | Yes | Details of the group to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GroupDetails|error`

**Sample code:**

```ballerina
flatapi:GroupDetails group = check flatClient->createGroup({classroom: "60a1b2c3d4e5f6a7b8c9d0e1", 'type: "classStudentsSubGroup", name: "Orchestra Students"});
```

**Sample response:**

```json
{
  "id": "65f6a7b8c9d0e1f2a3b4c5d6",
  "name": "Orchestra Students",
  "type": "classStudentsSubGroup",
  "usersCount": 0
}
```

</div>
</details>

<details>
<summary>getGroupDetails</summary>

<div>

Retrieves the full details of a group by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GroupDetails|error`

**Sample code:**

```ballerina
flatapi:GroupDetails group = check flatClient->getGroupDetails("65f6a7b8c9d0e1f2a3b4c5d6");
```

**Sample response:**

```json
{
  "id": "65f6a7b8c9d0e1f2a3b4c5d6",
  "name": "Orchestra Students",
  "type": "classStudentsSubGroup",
  "usersCount": 15
}
```

</div>
</details>

<details>
<summary>renameGroup</summary>

<div>

Renames a group and returns the updated group details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `payload` | <code>RenameGroupRequest</code> | Yes | The new name of the group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GroupDetails|error`

**Sample code:**

```ballerina
flatapi:GroupDetails renamed = check flatClient->renameGroup("65f6a7b8c9d0e1f2a3b4c5d6", {name: "String Section"});
```

**Sample response:**

```json
{
  "id": "65f6a7b8c9d0e1f2a3b4c5d6",
  "name": "String Section",
  "type": "classStudentsSubGroup",
  "usersCount": 15
}
```

</div>
</details>

<details>
<summary>deleteGroup</summary>

<div>

Permanently deletes a group from the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteGroup("65f6a7b8c9d0e1f2a3b4c5d6");
```

</div>
</details>

<details>
<summary>listGroupUsers</summary>

<div>

Lists all users who are members of a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListGroupUsersQueries</code> | No | Query parameters for pagination |

**Returns:** `UserPublic[]|error`

**Sample code:**

```ballerina
flatapi:UserPublic[] users = check flatClient->listGroupUsers("65f6a7b8c9d0e1f2a3b4c5d6");
```

**Sample response:**

```json
[
  {
    "id": "student-001",
    "username": "alice.smith",
    "name": "Alice Smith"
  }
]
```

</div>
</details>

<details>
<summary>addGroupUser</summary>

<div>

Adds a student to a group, returning the new membership record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `payload` | <code>AddGroupUserRequest</code> | Yes | The student to add to the group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AddGroupUserResponse|error`

**Sample code:**

```ballerina
flatapi:AddGroupUserResponse membership = check flatClient->addGroupUser("65f6a7b8c9d0e1f2a3b4c5d6", {user: "student-001"});
```

**Sample response:**

```json
{
  "id": "student-001",
  "group": "65f6a7b8c9d0e1f2a3b4c5d6"
}
```

</div>
</details>

<details>
<summary>removeGroupUser</summary>

<div>

Removes a student from a class group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `user` | <code>string</code> | Yes | User ID to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->removeGroupUser("65f6a7b8c9d0e1f2a3b4c5d6", "student-001");
```

</div>
</details>

<details>
<summary>getGroupScores</summary>

<div>

Lists all scores that have been shared with or created by members of a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `group` | <code>string</code> | Yes | Unique identifier of a Flat group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetGroupScoresQueries</code> | No | Query parameters for filtering scores |

**Returns:** `ScoreDetails[]|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails[] scores = check flatClient->getGroupScores("65f6a7b8c9d0e1f2a3b4c5d6");
```

**Sample response:**

```json
[
  {
    "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "title": "Student Composition",
    "privacy": "private",
    "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d"
  }
]
```

</div>
</details>

#### Users

<details>
<summary>getAuthenticatedUser</summary>

<div>

Retrieves the full profile details of the currently authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetAuthenticatedUserQueries</code> | No | Query parameters for the request |

**Returns:** `UserDetails|error`

**Sample code:**

```ballerina
flatapi:UserDetails me = check flatClient->getAuthenticatedUser();
```

**Sample response:**

```json
{
  "id": "user-auth-123",
  "username": "jsmith",
  "name": "John Smith",
  "email": "jsmith@example.com",
  "type": "user"
}
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Retrieves the public profile of a user by their unique identifier or email. When authenticated, `me` can be used as the identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier, email, or `me` for the authenticated user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserPublic|error`

**Sample code:**

```ballerina
flatapi:UserPublic user = check flatClient->getUser("jsmith");
```

**Sample response:**

```json
{
  "id": "user-456",
  "username": "jsmith",
  "name": "John Smith"
}
```

</div>
</details>

<details>
<summary>getUserLikes</summary>

<div>

Lists all scores liked by a specific user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of a Flat user, or `me` for the authenticated user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetUserLikesQueries</code> | No | Query parameters for pagination |

**Returns:** `ScoreDetails[]|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails[] likedScores = check flatClient->getUserLikes("me");
```

**Sample response:**

```json
[
  {
    "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "title": "Moonlight Sonata Arrangement",
    "privacy": "public",
    "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d"
  }
]
```

</div>
</details>

<details>
<summary>getUserScores</summary>

<div>

Lists all scores belonging to a specific user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of a Flat user, or `me` for the authenticated user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetUserScoresQueries</code> | No | Query parameters for pagination and filtering |

**Returns:** `ScoreDetails[]|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails[] userScores = check flatClient->getUserScores("me");
```

**Sample response:**

```json
[
  {
    "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "title": "My Symphony No. 1",
    "privacy": "public",
    "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d",
    "creationDate": "2024-01-15T10:00:00Z"
  }
]
```

</div>
</details>

#### OMR Jobs

<details>
<summary>getOmrCapabilities</summary>

<div>

Retrieves the optical music recognition (OMR) capabilities and limits for the current API key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetOmrCapabilitiesHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrCapabilities|error`

**Sample code:**

```ballerina
flatapi:OmrCapabilities caps = check flatClient->getOmrCapabilities();
```

**Sample response:**

```json
{
  "maxFiles": 20,
  "maxFileSize": 10485760,
  "supportedFormats": ["pdf", "png", "jpg", "tiff"]
}
```

</div>
</details>

<details>
<summary>listOmrJobs</summary>

<div>

Lists all OMR jobs belonging to the authenticated account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListOmrJobsHeaders</code> | No | Headers to be sent with the request |
| `queries` | <code>ListOmrJobsQueries</code> | No | Query parameters for pagination and filtering |

**Returns:** `OmrJob[]|error`

**Sample code:**

```ballerina
flatapi:OmrJob[] jobs = check flatClient->listOmrJobs();
```

**Sample response:**

```json
[
  {
    "id": "omr-job-abc123",
    "state": "done",
    "creationDate": "2024-03-20T10:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createOmrJob</summary>

<div>

Creates a new OMR job draft in preparation for uploading scanned sheet music pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OmrJobCreation</code> | Yes | Details of the OMR job to create |
| `headers` | <code>CreateOmrJobHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob job = check flatClient->createOmrJob({});
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "created",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getOmrJob</summary>

<div>

Retrieves the current state and metadata of an OMR job, including processing progress.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `headers` | <code>GetOmrJobHeaders</code> | No | Headers to be sent with the request |
| `queries` | <code>GetOmrJobQueries</code> | No | Query parameters for the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob job = check flatClient->getOmrJob("omr-job-abc123");
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "processing",
  "creationDate": "2024-03-20T10:00:00Z",
  "filesCount": 2
}
```

</div>
</details>

<details>
<summary>deleteOmrJob</summary>

<div>

Deletes all uploaded input data and results associated with an OMR job.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `headers` | <code>DeleteOmrJobHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob erased = check flatClient->deleteOmrJob("omr-job-abc123");
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "erased",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>addOmrJobFile</summary>

<div>

Adds a page image file (PDF, PNG, JPG, or TIFF) to an OMR job draft before starting processing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `payload` | <code>OmrJobFileUpload</code> | Yes | The page image file to add to the OMR job |
| `headers` | <code>AddOmrJobFileHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJobFileUploadResult|error`

**Sample code:**

```ballerina
flatapi:OmrJobFileUploadResult result = check flatClient->addOmrJobFile("omr-job-abc123", {url: "https://example.com/sheet.pdf"});
```

**Sample response:**

```json
{
  "job": "omr-job-abc123",
  "index": 0,
  "numberOfPages": 2
}
```

</div>
</details>

<details>
<summary>getOmrJobFile</summary>

<div>

Retrieves a specific input page image that was uploaded to an OMR job, by its zero-based index.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `index` | <code>int</code> | Yes | Zero-based index of the input file (page) to fetch |
| `headers` | <code>GetOmrJobFileHeaders</code> | No | Headers to be sent with the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] pageImage = check flatClient->getOmrJobFile("omr-job-abc123", 0);
```

**Sample response:**

```
<binary PNG/JPEG/TIFF image content>
```

</div>
</details>

<details>
<summary>startOmrJob</summary>

<div>

Starts processing an OMR job that has been prepared with uploaded files.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `headers` | <code>StartOmrJobHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob started = check flatClient->startOmrJob("omr-job-abc123");
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "processing",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>submitOmrJobStep</summary>

<div>

Submits data for an interactive OMR step (such as a human-verification step) to resume processing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `step` | <code>OmrStepName</code> | Yes | The pending step being submitted |
| `payload` | <code>OmrStepSubmission</code> | Yes | The data submitted for the interactive OMR step |
| `headers` | <code>SubmitOmrJobStepHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob resumed = check flatClient->submitOmrJobStep("omr-job-abc123", "pageSelection", {selectedPages: [0, 1, 2]});
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "processing",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getOmrJobExport</summary>

<div>

Downloads the finalized result of a completed OMR job in the requested export format (MusicXML, compressed MusicXML, MIDI, or thumbnail PNG).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `format` | <code>"musicxml"&#124;"mxl"&#124;"midi"&#124;"thumbnail.png"</code> | Yes | Export format: `musicxml`, `mxl`, `midi`, or `thumbnail.png` |
| `headers` | <code>GetOmrJobExportHeaders</code> | No | Headers to be sent with the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] musicXml = check flatClient->getOmrJobExport("omr-job-abc123", "musicxml");
```

**Sample response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<score-partwise version="4.0">
  <part-list>
    <score-part id="P1"><part-name>Piano</part-name></score-part>
  </part-list>
  <part id="P1"><measure number="1">...</measure></part>
</score-partwise>
```

</div>
</details>

<details>
<summary>cancelOmrJob</summary>

<div>

Cancels an OMR job that is currently processing or waiting for an interactive step.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `job` | <code>string</code> | Yes | Unique identifier of the OMR job |
| `headers` | <code>CancelOmrJobHeaders</code> | No | Headers to be sent with the request |

**Returns:** `OmrJob|error`

**Sample code:**

```ballerina
flatapi:OmrJob canceled = check flatClient->cancelOmrJob("omr-job-abc123");
```

**Sample response:**

```json
{
  "id": "omr-job-abc123",
  "state": "canceled",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

#### Organization Users

<details>
<summary>listOrganizationUsers</summary>

<div>

Lists all user accounts in the organization with optional filters by role, group, or license expiration date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListOrganizationUsersQueries</code> | No | Query parameters including `role`, `group`, and `licenseExpirationDate` filters |

**Returns:** `UserDetailsAdmin[]|error`

**Sample code:**

```ballerina
flatapi:UserDetailsAdmin[] users = check flatClient->listOrganizationUsers();
```

**Sample response:**

```json
[
  {
    "id": "user-789",
    "username": "teacher1",
    "name": "Dr. Smith",
    "email": "teacher1@school.edu",
    "organizationRole": "teacher"
  }
]
```

</div>
</details>

<details>
<summary>createOrganizationUser</summary>

<div>

Creates a new user account within the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserCreation</code> | Yes | Details of the user account to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetailsAdmin|error`

**Sample code:**

```ballerina
flatapi:UserDetailsAdmin newUser = check flatClient->createOrganizationUser({username: "new.student", email: "student@school.edu", organizationRole: "student"});
```

**Sample response:**

```json
{
  "id": "new-user-abc",
  "username": "new.student",
  "name": "New Student",
  "email": "student@school.edu",
  "organizationRole": "student"
}
```

</div>
</details>

<details>
<summary>countOrganizationUsers</summary>

<div>

Returns the total count of organization users matching the provided filters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>CountOrganizationUsersQueries</code> | No | Query parameters including `role` and `group` filters |

**Returns:** `int|error`

**Sample code:**

```ballerina
int count = check flatClient->countOrganizationUsers();
```

**Sample response:**

```json
142
```

</div>
</details>

<details>
<summary>updateOrganizationUser</summary>

<div>

Updates account information for a user in the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of the Flat account |
| `payload` | <code>UserAdminUpdate</code> | Yes | Account properties to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserDetailsAdmin|error`

**Sample code:**

```ballerina
flatapi:UserDetailsAdmin updated = check flatClient->updateOrganizationUser("user-789", {organizationRole: "teacher"});
```

**Sample response:**

```json
{
  "id": "user-789",
  "username": "teacher1",
  "name": "Dr. Smith",
  "email": "teacher1@school.edu",
  "organizationRole": "teacher"
}
```

</div>
</details>

<details>
<summary>removeOrganizationUser</summary>

<div>

Removes a user account from the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of the Flat account |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>RemoveOrganizationUserQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->removeOrganizationUser("user-789");
```

</div>
</details>

<details>
<summary>createOrganizationUserSigninLink</summary>

<div>

Creates a one-time sign-in link for an organization user, allowing passwordless access.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of the Flat account |
| `payload` | <code>UserSigninLinkCreation</code> | Yes | Options for the sign-in link |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserSigninLink|error`

**Sample code:**

```ballerina
flatapi:UserSigninLink link = check flatClient->createOrganizationUserSigninLink("user-789", {});
```

**Sample response:**

```json
{
  "url": "https://flat.io/auth/signin?token=abc123xyz",
  "expiresAt": "2024-03-21T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>createOrganizationUserAccessToken</summary>

<div>

Creates a delegated API access token that lets an admin perform actions on behalf of an organization user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `user` | <code>string</code> | Yes | Unique identifier of the Flat account |
| `payload` | <code>OrganizationUserAccessTokenCreation</code> | Yes | Options for the delegated access token |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ApiAccessToken|error`

**Sample code:**

```ballerina
flatapi:ApiAccessToken token = check flatClient->createOrganizationUserAccessToken("user-789", {});
```

**Sample response:**

```json
{
  "token": "flat_api_token_abc123xyz",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

#### Organization Invitations

<details>
<summary>listOrganizationInvitations</summary>

<div>

Lists all pending invitations to join the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListOrganizationInvitationsQueries</code> | No | Query parameters for pagination |

**Returns:** `OrganizationInvitation[]|error`

**Sample code:**

```ballerina
flatapi:OrganizationInvitation[] invitations = check flatClient->listOrganizationInvitations();
```

**Sample response:**

```json
[
  {
    "id": "invite-abc123",
    "email": "newteacher@school.edu",
    "organizationRole": "teacher",
    "creationDate": "2024-03-20T09:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createOrganizationInvitation</summary>

<div>

Creates a new invitation for a user to join the organization by email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OrganizationInvitationCreation</code> | Yes | Details of the invitation to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `OrganizationInvitation|error`

**Sample code:**

```ballerina
flatapi:OrganizationInvitation invitation = check flatClient->createOrganizationInvitation({email: "newteacher@school.edu", organizationRole: "teacher"});
```

**Sample response:**

```json
{
  "id": "invite-abc123",
  "email": "newteacher@school.edu",
  "organizationRole": "teacher",
  "creationDate": "2024-03-20T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>removeOrganizationInvitation</summary>

<div>

Revokes a pending organization invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invitation` | <code>string</code> | Yes | Unique identifier of the invitation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->removeOrganizationInvitation("invite-abc123");
```

</div>
</details>

#### LTI

<details>
<summary>listLtiCredentials</summary>

<div>

> **Deprecated.** Use `listLtiConfigurations` instead.

Lists all LTI 1.x credential pairs for the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LtiCredentials[]|error`

**Sample code:**

```ballerina
flatapi:LtiCredentials[] creds = check flatClient->listLtiCredentials();
```

**Sample response:**

```json
[
  {
    "id": "lti-creds-abc",
    "name": "Canvas LMS",
    "consumerKey": "flat_lti_key_abc123",
    "creationDate": "2024-01-10T08:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createLtiCredentials</summary>

<div>

> **Deprecated.** Use `createLtiConfiguration` instead.

Creates a new pair of LTI 1.1 consumer key and secret for integration with an LMS.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LtiCredentialsCreation</code> | Yes | Details of the LTI 1.1 credentials to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LtiCredentials|error`

**Sample code:**

```ballerina
flatapi:LtiCredentials creds = check flatClient->createLtiCredentials({name: "Canvas LMS"});
```

**Sample response:**

```json
{
  "id": "lti-creds-new",
  "name": "Canvas LMS",
  "consumerKey": "flat_lti_key_xyz789",
  "consumerSecret": "flat_lti_secret_xyz789",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>revokeLtiCredentials</summary>

<div>

> **Deprecated.** Use `deleteLtiConfiguration` instead.

Revokes an existing LTI 1.x credential pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `credentials` | <code>string</code> | Yes | Credentials unique identifier |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->revokeLtiCredentials("lti-creds-abc");
```

</div>
</details>

<details>
<summary>listLtiConfigurations</summary>

<div>

Lists all LTI 1.1 and 1.3 configurations for the caller's organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LtiConfiguration[]|error`

**Sample code:**

```ballerina
flatapi:LtiConfiguration[] configs = check flatClient->listLtiConfigurations();
```

**Sample response:**

```json
[
  {
    "id": "lti-config-xyz",
    "name": "Canvas LTI 1.3",
    "ltiVersion": "lti13",
    "creationDate": "2024-02-15T11:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createLtiConfiguration</summary>

<div>

Creates a new LTI 1.1 or 1.3 configuration for integration with an LMS platform.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LtiConfigurationCreate</code> | Yes | Details of the LTI configuration to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LtiConfiguration|error`

**Sample code:**

```ballerina
flatapi:LtiConfiguration config = check flatClient->createLtiConfiguration({name: "Canvas LTI 1.3", ltiVersion: "lti13"});
```

**Sample response:**

```json
{
  "id": "lti-config-new",
  "name": "Canvas LTI 1.3",
  "ltiVersion": "lti13",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateLtiConfiguration</summary>

<div>

Updates an existing LTI configuration; only LTI 1.3 configurations are editable.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `configuration` | <code>string</code> | Yes | Configuration unique identifier |
| `payload` | <code>LtiConfigurationUpdate</code> | Yes | LTI configuration properties to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LtiConfiguration|error`

**Sample code:**

```ballerina
flatapi:LtiConfiguration updated = check flatClient->updateLtiConfiguration("lti-config-xyz", {name: "Canvas LTI 1.3 Updated"});
```

**Sample response:**

```json
{
  "id": "lti-config-xyz",
  "name": "Canvas LTI 1.3 Updated",
  "ltiVersion": "lti13",
  "creationDate": "2024-02-15T11:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteLtiConfiguration</summary>

<div>

Deletes an LTI configuration from the organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `configuration` | <code>string</code> | Yes | Configuration unique identifier |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteLtiConfiguration("lti-config-xyz");
```

</div>
</details>

#### Scores

<details>
<summary>createScore</summary>

<div>

Creates a new score from scratch, imports from a file (MusicXML, MIDI, ABC, Flat format), or imports from Google Drive. For large audio exports, the response may be a `Task` instead of immediate `ScoreDetails`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScoreCreation</code> | Yes | Details of the score to create or import |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScoreDetails|Task|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails|flatapi:Task result = check flatClient->createScore({title: "My New Score", privacy: "private"});
```

**Sample response:**

```json
{
  "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "title": "My New Score",
  "privacy": "private",
  "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d",
  "creationDate": "2024-03-20T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getScore</summary>

<div>

Retrieves the metadata of a score by its unique identifier or Google Drive file ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreDetails|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails score = check flatClient->getScore("5f3e4a2b1c0d9e8f7a6b5c4d");
```

**Sample response:**

```json
{
  "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "title": "My Symphony No. 1",
  "privacy": "public",
  "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d",
  "creationDate": "2024-01-15T10:00:00Z",
  "modificationDate": "2024-03-20T14:30:00Z"
}
```

</div>
</details>

<details>
<summary>editScore</summary>

<div>

Updates the metadata of an existing score, such as title or privacy setting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ScoreModification</code> | Yes | Score metadata to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScoreDetails|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails updated = check flatClient->editScore("5f3e4a2b1c0d9e8f7a6b5c4d", {title: "Symphony No. 1 (Revised)", privacy: "public"});
```

**Sample response:**

```json
{
  "id": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "title": "Symphony No. 1 (Revised)",
  "privacy": "public",
  "htmlUrl": "https://flat.io/score/5f3e4a2b1c0d9e8f7a6b5c4d"
}
```

</div>
</details>

<details>
<summary>deleteScore</summary>

<div>

Moves a score to the trash. It can be recovered via `untrashScore` before permanent deletion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteScoreQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteScore("5f3e4a2b1c0d9e8f7a6b5c4d");
```

</div>
</details>

<details>
<summary>untrashScore</summary>

<div>

Restores a score from the trash back to its original collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->untrashScore("5f3e4a2b1c0d9e8f7a6b5c4d");
```

</div>
</details>

<details>
<summary>getScoreSubmissions</summary>

<div>

Lists all assignment submissions that reference a specific score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AssignmentSubmission[]|error`

**Sample code:**

```ballerina
flatapi:AssignmentSubmission[] submissions = check flatClient->getScoreSubmissions("5f3e4a2b1c0d9e8f7a6b5c4d");
```

**Sample response:**

```json
[
  {
    "id": "62c3d4e5f6a7b8c9d0e1f2a3",
    "classroom": "60a1b2c3d4e5f6a7b8c9d0e1",
    "assignment": "61b2c3d4e5f6a7b8c9d0e1f2",
    "creator": "student-user-id",
    "state": "turnedIn"
  }
]
```

</div>
</details>

<details>
<summary>forkScore</summary>

<div>

Creates a copy (fork) of an existing score into the authenticated user's account or a specified collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ScoreFork</code> | Yes | Options for forking the score |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ForkScoreQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreDetails|error`

**Sample code:**

```ballerina
flatapi:ScoreDetails forked = check flatClient->forkScore("5f3e4a2b1c0d9e8f7a6b5c4d", {});
```

**Sample response:**

```json
{
  "id": "new-score-fork-abc",
  "title": "Copy of My Symphony No. 1",
  "privacy": "private",
  "htmlUrl": "https://flat.io/score/new-score-fork-abc",
  "creationDate": "2024-03-20T14:00:00Z"
}
```

</div>
</details>

#### Score Collaborators

<details>
<summary>getScoreCollaborators</summary>

<div>

Lists all collaborators and their access permissions for a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreCollaboratorsQueries</code> | No | Query parameters for the request |

**Returns:** `ResourceCollaborator[]|error`

**Sample code:**

```ballerina
flatapi:ResourceCollaborator[] collaborators = check flatClient->getScoreCollaborators("5f3e4a2b1c0d9e8f7a6b5c4d");
```

**Sample response:**

```json
[
  {
    "id": "collab-abc123",
    "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "user": {"id": "user-456", "username": "collab1"},
    "aclRead": true,
    "aclWrite": true,
    "aclAdmin": false
  }
]
```

</div>
</details>

<details>
<summary>addScoreCollaborator</summary>

<div>

Adds a new collaborator (user, group, or email) to a score with specified access rights.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ResourceCollaboratorCreation</code> | Yes | The user, group, or email to share the score with |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ResourceCollaborator|error`

**Sample code:**

```ballerina
flatapi:ResourceCollaborator collab = check flatClient->addScoreCollaborator("5f3e4a2b1c0d9e8f7a6b5c4d", {user: "user-456", aclWrite: true});
```

**Sample response:**

```json
{
  "id": "collab-new-xyz",
  "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "user": {"id": "user-456", "username": "collab1"},
  "aclRead": true,
  "aclWrite": true,
  "aclAdmin": false
}
```

</div>
</details>

<details>
<summary>getScoreCollaborator</summary>

<div>

Retrieves the permission details of a specific collaborator on a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `collaborator` | <code>string</code> | Yes | Collaborator permission ID, User ID, or Group ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreCollaboratorQueries</code> | No | Query parameters for the request |

**Returns:** `ResourceCollaborator|error`

**Sample code:**

```ballerina
flatapi:ResourceCollaborator collab = check flatClient->getScoreCollaborator("5f3e4a2b1c0d9e8f7a6b5c4d", "user-456");
```

**Sample response:**

```json
{
  "id": "collab-abc123",
  "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "user": {"id": "user-456", "username": "collab1"},
  "aclRead": true,
  "aclWrite": true,
  "aclAdmin": false
}
```

</div>
</details>

<details>
<summary>removeScoreCollaborator</summary>

<div>

Removes a collaborator's access from a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `collaborator` | <code>string</code> | Yes | Collaborator permission ID, User ID, or Group ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>RemoveScoreCollaboratorQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->removeScoreCollaborator("5f3e4a2b1c0d9e8f7a6b5c4d", "user-456");
```

</div>
</details>

#### Score Tracks

<details>
<summary>listScoreTracks</summary>

<div>

Lists all audio or video tracks linked to a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>ListScoreTracksQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreTrack[]|error`

**Sample code:**

```ballerina
flatapi:ScoreTrack[] tracks = check flatClient->listScoreTracks("5f3e4a2b1c0d9e8f7a6b5c4d");
```

**Sample response:**

```json
[
  {
    "id": "track-abc",
    "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
    "type": "soundcloud",
    "url": "https://soundcloud.com/example/track",
    "state": "active"
  }
]
```

</div>
</details>

<details>
<summary>addScoreTrack</summary>

<div>

Adds a new audio or video track (YouTube, SoundCloud, or Flat audio export) to a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ScoreTrackCreation</code> | Yes | Details of the track to add |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScoreTrackCreationResponse|error`

**Sample code:**

```ballerina
flatapi:ScoreTrackCreationResponse track = check flatClient->addScoreTrack("5f3e4a2b1c0d9e8f7a6b5c4d", {type: "soundcloud", url: "https://soundcloud.com/example/track"});
```

**Sample response:**

```json
{
  "id": "track-new-xyz",
  "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "type": "soundcloud",
  "url": "https://soundcloud.com/example/track",
  "state": "active"
}
```

</div>
</details>


<details>
<summary>getScoreTrack</summary>

<div>

Retrieves the details of a specific audio or video track linked to a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `track` | <code>string</code> | Yes | Unique identifier of a score audio track |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreTrackQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreTrack|error`

**Sample code:**

```ballerina
flatapi:ScoreTrack track = check flatClient->getScoreTrack("5f3e4a2b1c0d9e8f7a6b5c4d", "track-abc");
```

**Sample response:**

```json
{
  "id": "track-abc",
  "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "type": "soundcloud",
  "url": "https://soundcloud.com/example/track",
  "purpose": "common",
  "default": true,
  "state": "active"
}
```

</div>
</details>

<details>
<summary>updateScoreTrack</summary>

<div>

Update an audio or video track linked to a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `track` | <code>string</code> | Yes | Unique identifier of a score audio track |
| `payload` | <code>ScoreTrackUpdate</code> | Yes | Track properties to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScoreTrack|error`

**Sample code:**

```ballerina
flatapi:ScoreTrack updated = check flatClient->updateScoreTrack("5f3e4a2b1c0d9e8f7a6b5c4d", "track-abc", {default: true});
```

**Sample response:**

```json
{
  "id": "track-abc",
  "score": "5f3e4a2b1c0d9e8f7a6b5c4d",
  "type": "soundcloud",
  "url": "https://soundcloud.com/example/track",
  "purpose": "common",
  "default": true,
  "state": "active"
}
```

</div>
</details>

<details>
<summary>deleteScoreTrack</summary>

<div>

Remove an audio or video track linked to the score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `track` | <code>string</code> | Yes | Unique identifier of a score audio track |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteScoreTrack("5f3e4a2b1c0d9e8f7a6b5c4d", "track-abc");
```

</div>
</details>

#### Score Comments

<details>
<summary>getScoreComments</summary>

<div>

List comments on a score, with optional filtering and sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreCommentsQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreComment[]|error`

**Sample code:**

```ballerina
flatapi:ScoreComment[] comments = check flatClient->getScoreComments("5f8b5e3a1234567890abcdef", queries = {sort: "date", direction: "desc"});
```

**Sample response:**

```json
[
  {
    "id": "comment-uuid-001",
    "type": "document",
    "user": "user-uuid-456",
    "score": "5f8b5e3a1234567890abcdef",
    "revision": "last",
    "comment": "Great piece! Consider adding a ritardando at the end.",
    "rawComment": "Great piece! Consider adding a ritardando at the end.",
    "resolved": false,
    "date": "2024-05-10T14:30:00.000Z",
    "modificationDate": "2024-05-10T14:30:00.000Z",
    "mentions": []
  }
]
```

</div>
</details>

<details>
<summary>addScoreComment</summary>

<div>

Post a new comment on a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ScoreCommentCreation</code> | Yes | The comment to post |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>AddScoreCommentQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreComment|error`

**Sample code:**

```ballerina
flatapi:ScoreComment posted = check flatClient->addScoreComment("5f8b5e3a1234567890abcdef", {revision: "last", comment: "Wonderful dynamics here!"});
```

**Sample response:**

```json
{
  "id": "comment-uuid-002",
  "type": "document",
  "user": "user-uuid-789",
  "score": "5f8b5e3a1234567890abcdef",
  "revision": "last",
  "comment": "Wonderful dynamics here!",
  "rawComment": "Wonderful dynamics here!",
  "resolved": false,
  "date": "2024-05-15T09:00:00.000Z",
  "modificationDate": "2024-05-15T09:00:00.000Z",
  "mentions": []
}
```

</div>
</details>

<details>
<summary>updateScoreComment</summary>

<div>

Update an existing comment on a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `comment` | <code>string</code> | Yes | Unique identifier of a sheet music comment |
| `payload` | <code>ScoreCommentUpdate</code> | Yes | The updated comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>UpdateScoreCommentQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreComment|error`

**Sample code:**

```ballerina
flatapi:ScoreComment updated = check flatClient->updateScoreComment("5f8b5e3a1234567890abcdef", "comment-uuid-002", {comment: "Updated: Wonderful dynamics and phrasing here!"});
```

**Sample response:**

```json
{
  "id": "comment-uuid-002",
  "type": "document",
  "user": "user-uuid-789",
  "score": "5f8b5e3a1234567890abcdef",
  "revision": "last",
  "comment": "Updated: Wonderful dynamics and phrasing here!",
  "rawComment": "Updated: Wonderful dynamics and phrasing here!",
  "resolved": false,
  "date": "2024-05-15T09:00:00.000Z",
  "modificationDate": "2024-05-15T10:30:00.000Z",
  "mentions": []
}
```

</div>
</details>

<details>
<summary>deleteScoreComment</summary>

<div>

Delete a comment on a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `comment` | <code>string</code> | Yes | Unique identifier of a sheet music comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>DeleteScoreCommentQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->deleteScoreComment("5f8b5e3a1234567890abcdef", "comment-uuid-002");
```

</div>
</details>

<details>
<summary>markScoreCommentResolved</summary>

<div>

Mark the comment as resolved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `comment` | <code>string</code> | Yes | Unique identifier of a sheet music comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>MarkScoreCommentResolvedQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->markScoreCommentResolved("5f8b5e3a1234567890abcdef", "comment-uuid-001");
```

</div>
</details>

<details>
<summary>markScoreCommentUnresolved</summary>

<div>

Mark the comment as unresolved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `comment` | <code>string</code> | Yes | Unique identifier of a sheet music comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>MarkScoreCommentUnresolvedQueries</code> | No | Query parameters for the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check flatClient->markScoreCommentUnresolved("5f8b5e3a1234567890abcdef", "comment-uuid-001");
```

</div>
</details>

#### Score Revisions

<details>
<summary>getScoreRevisions</summary>

<div>

List the revisions of a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreRevisionsQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreRevision[]|error`

**Sample code:**

```ballerina
flatapi:ScoreRevision[] revisions = check flatClient->getScoreRevisions("5f8b5e3a1234567890abcdef");
```

**Sample response:**

```json
[
  {
    "id": "revision-uuid-001",
    "score": "5f8b5e3a1234567890abcdef",
    "user": "user-uuid-456",
    "collaborators": ["user-uuid-789"],
    "date": "2024-05-10T12:00:00.000Z",
    "event": "edit",
    "description": "Added coda section"
  }
]
```

</div>
</details>

<details>
<summary>createScoreRevision</summary>

<div>

Create a new revision of a score.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `payload` | <code>ScoreRevisionCreation</code> | Yes | Details of the revision to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ScoreRevision|error`

**Sample code:**

```ballerina
flatapi:ScoreRevision created = check flatClient->createScoreRevision("5f8b5e3a1234567890abcdef", {data: "<base64-encoded-musicxml>", dataEncoding: "base64", description: "Added coda section"});
```

**Sample response:**

```json
{
  "id": "revision-uuid-002",
  "score": "5f8b5e3a1234567890abcdef",
  "user": "user-uuid-456",
  "date": "2024-05-16T09:00:00.000Z",
  "description": "Added coda section"
}
```

</div>
</details>

<details>
<summary>getScoreRevision</summary>

<div>

Retrieve a score revision.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `revision` | <code>string</code> | Yes | Unique identifier of a score revision, or `last` for the latest |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreRevisionQueries</code> | No | Query parameters for the request |

**Returns:** `ScoreRevision|error`

**Sample code:**

```ballerina
flatapi:ScoreRevision revision = check flatClient->getScoreRevision("5f8b5e3a1234567890abcdef", "last");
```

**Sample response:**

```json
{
  "id": "revision-uuid-002",
  "score": "5f8b5e3a1234567890abcdef",
  "user": "user-uuid-456",
  "date": "2024-05-16T09:00:00.000Z",
  "description": "Added coda section"
}
```

</div>
</details>

<details>
<summary>getScoreRevisionData</summary>

<div>

Retrieve a score revision's file data in a specific format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `revision` | <code>string</code> | Yes | Unique identifier of a score revision, or `last` for the latest |
| `format` | <code>"json"&#124;"mxl"&#124;"xml"&#124;"abc"&#124;"mp3"&#124;"wav"&#124;"midi"&#124;"flat"&#124;"thumbnail.png"&#124;"synchronizationPoints"</code> | Yes | The format of the file to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>GetScoreRevisionDataQueries</code> | No | Query parameters for the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] data = check flatClient->getScoreRevisionData("5f8b5e3a1234567890abcdef", "last", "mxl");
```

</div>
</details>

#### Tasks

<details>
<summary>createExportTask</summary>

<div>

Create a new score export task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `score` | <code>string</code> | Yes | Flat score ID or `drive-` prefixed Google Drive file ID |
| `revision` | <code>string</code> | Yes | Unique identifier of a score revision, or `last` for the latest |
| `format` | <code>"mp3"&#124;"wav"&#124;"practicefirst"</code> | Yes | The format of the file that will be generated |
| `payload` | <code>TaskExportOptions</code> | Yes | Options of the export task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>CreateExportTaskQueries</code> | No | Query parameters for the request |

**Returns:** `Task|error`

**Sample code:**

```ballerina
flatapi:Task task = check flatClient->createExportTask("5f8b5e3a1234567890abcdef", "last", "mp3", {});
```

**Sample response:**

```json
{
  "type": "audio-export",
  "format": "mp3",
  "score": "5f8b5e3a1234567890abcdef",
  "revision": "last",
  "creationDate": "2024-05-16T09:30:00.000Z",
  "isCancellable": true
}
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Get the details of a task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `task` | <code>string</code> | Yes | Unique identifier for the task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Task|error`

**Sample code:**

```ballerina
flatapi:Task task = check flatClient->getTask("task-uuid-001");
```

**Sample response:**

```json
{
  "type": "audio-export",
  "format": "mp3",
  "score": "5f8b5e3a1234567890abcdef",
  "revision": "last",
  "creationDate": "2024-05-16T09:30:00.000Z",
  "modificationDate": "2024-05-16T09:31:00.000Z",
  "isCancellable": false
}
```

</div>
</details>
