---
connector: true
connector_name: "huggingface.tgi"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Hugging Face TGI connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with a Hugging Face Text Generation Inference server for text generation, streaming, chat and text completions, tokenization, and server inspection |

---

## Client

Runs text generation, chat completions, tokenization, and model inspection against a Hugging Face Text Generation Inference server.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/huggingface.tgi;

tgi:ConnectionConfig config = {
    auth: {token: "<BEARER_TOKEN>"}
};
tgi:Client client = check new (config, "http://localhost:8080");
```

### Operations

#### Text Generation

<details>
<summary>generateCompat</summary>

<div>

Generate tokens if `stream == false` or a stream of tokens if `stream == true`, using the compatibility endpoint.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CompatGenerateRequest</code> | Yes | Input text and parameters for token generation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GenerateResponse[]|error`

**Sample code:**

```ballerina
tgi:CompatGenerateRequest payload = {
    inputs: "What is deep learning?",
    parameters: {maxNewTokens: 64}
};
tgi:GenerateResponse[] result = check client->generateCompat(payload);
```

**Sample response:**

```json
[
  {
    "generated_text": "Deep learning is a subset of machine learning that uses multi-layered neural networks.",
    "details": {
      "finish_reason": "eos_token",
      "generated_tokens": 18,
      "prefill": [],
      "tokens": [
        {"id": 316, "text": " Deep", "logprob": -0.52, "special": false},
        {"id": 4673, "text": " learning", "logprob": -0.11, "special": false}
      ]
    }
  }
]
```

</div>
</details>

<details>
<summary>generateTokens</summary>

<div>

Generate tokens from an input text string and return the full completion in a single call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GenerateRequest</code> | Yes | Input text and parameters for token generation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GenerateResponse|error`

**Sample code:**

```ballerina
tgi:GenerateResponse response = check client->generateTokens({
    inputs: "What is deep learning?",
    parameters: {maxNewTokens: 64}
});
```

**Sample response:**

```json
{
  "generated_text": "Deep learning is a branch of machine learning that uses neural networks with many layers to learn representations of data.",
  "details": {
    "finish_reason": "eos_token",
    "generated_tokens": 25,
    "prefill": [
      {"id": 1, "text": "<s>", "logprob": null}
    ],
    "tokens": [
      {"id": 316, "text": " Deep", "logprob": -0.52, "special": false},
      {"id": 4673, "text": " learning", "logprob": -0.11, "special": false}
    ],
    "seed": null,
    "top_tokens": null,
    "best_of_sequences": null
  }
}
```

</div>
</details>

<details>
<summary>streamTokens</summary>

<div>

Generate a stream of tokens using Server-Sent Events, delivering each token as it is produced.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GenerateRequest</code> | Yes | Input text and parameters for streamed token generation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `stream<http:SseEvent, error?>|error`

**Sample code:**

```ballerina
stream<http:SseEvent, error?> eventStream = check client->streamTokens({
    inputs: "What is deep learning?",
    parameters: {maxNewTokens: 64}
});
check from http:SseEvent event in eventStream
    do {
        string? data = event.data;
        if data !is () {
            // process each SSE token event
        }
    };
```

**Sample response:**

```
data: {"token":{"id":316,"text":" Deep","logprob":-0.52,"special":false},"generated_text":null,"details":null}

data: {"token":{"id":4673,"text":" learning","logprob":-0.11,"special":false},"generated_text":null,"details":null}

data: {"token":{"id":2,"text":"</s>","logprob":-0.01,"special":true},"generated_text":"Deep learning is a subset of machine learning.","details":{"finish_reason":"eos_token","generated_tokens":9,"seed":null}}

data: [DONE]
```

</div>
</details>

#### Chat Completions

<details>
<summary>createChatCompletion</summary>

<div>

Create an OpenAI-compatible chat completion from a list of conversation messages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ChatRequest</code> | Yes | Chat messages and options for the chat completion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ChatCompletion|error`

**Sample code:**

```ballerina
tgi:Message[] messages = [{role: "user", content: "What is the capital of France?"}];
tgi:ChatCompletion completion = check client->createChatCompletion({
    messages,
    maxTokens: 128
});
```

**Sample response:**

```json
{
  "id": "chatcmpl-a1b2c3d4",
  "object": "chat.completion",
  "created": 1716000000,
  "model": "meta-llama/Meta-Llama-3.1-8B-Instruct",
  "system_fingerprint": "v1.0.0",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The capital of France is Paris."
      },
      "finish_reason": "eos_token",
      "logprobs": null
    }
  ],
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 8,
    "total_tokens": 23
  }
}
```

</div>
</details>

<details>
<summary>tokenizeChat</summary>

<div>

Apply the model's chat template to a list of messages and return the resulting text along with the token list, allowing callers to count prompt tokens before inference.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ChatRequest</code> | Yes | Chat messages and options to template and tokenize |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ChatTokenizeResponse|error`

**Sample code:**

```ballerina
tgi:Message[] messages = [{role: "user", content: "What is the capital of France?"}];
tgi:ChatTokenizeResponse tokenized = check client->tokenizeChat({messages});
```

**Sample response:**

```json
{
  "templated_text": "<|user|>\nWhat is the capital of France?</s>\n<|assistant|>\n",
  "tokenize_response": [
    {"id": 1, "text": "<|user|>", "start": 0, "stop": 7},
    {"id": 13, "text": "\n", "start": 7, "stop": 8},
    {"id": 2264, "text": "What", "start": 8, "stop": 12},
    {"id": 349, "text": " is", "start": 12, "stop": 15}
  ]
}
```

</div>
</details>

#### Text Completions

<details>
<summary>createCompletion</summary>

<div>

Create an OpenAI-compatible text completion from a plain prompt string or list of prompt strings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CompletionRequest</code> | Yes | Prompt and options for the text completion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `CompletionFinal|error`

**Sample code:**

```ballerina
tgi:CompletionFinal result = check client->createCompletion({
    prompt: ["Deep learning is"],
    maxTokens: 64
});
```

**Sample response:**

```json
{
  "id": "cmpl-x9y8z7w6",
  "object": "text_completion",
  "created": 1716000100,
  "model": "meta-llama/Meta-Llama-3.1-8B-Instruct",
  "system_fingerprint": "v1.0.0",
  "choices": [
    {
      "index": 0,
      "text": " a technique in artificial intelligence that trains models using large datasets and multiple neural network layers.",
      "finish_reason": "eos_token",
      "logprobs": null
    }
  ],
  "usage": {
    "prompt_tokens": 4,
    "completion_tokens": 20,
    "total_tokens": 24
  }
}
```

</div>
</details>

#### Tokenization

<details>
<summary>tokenizeText</summary>

<div>

Tokenize a plain text input and return the list of tokens with their positions, allowing callers to count tokens before sending a generation request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GenerateRequest</code> | Yes | Input text and parameters to tokenize |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TokenizeResponse|error`

**Sample code:**

```ballerina
tgi:TokenizeResponse tokens = check client->tokenizeText({
    inputs: "What is deep learning?"
});
```

**Sample response:**

```json
[
  {"id": 2264, "text": "What", "start": 0, "stop": 4},
  {"id": 349, "text": " is", "start": 4, "stop": 7},
  {"id": 3534, "text": " deep", "start": 7, "stop": 12},
  {"id": 5168, "text": " learning", "start": 12, "stop": 21},
  {"id": 29973, "text": "?", "start": 21, "stop": 22}
]
```

</div>
</details>

#### Server Inspection

<details>
<summary>checkHealth</summary>

<div>

Verify that the TGI server is running and ready to accept inference requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->checkHealth();
```

</div>
</details>

<details>
<summary>getInfo</summary>

<div>

Retrieve information about the running TGI server, including the loaded model, server version, and token limits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Info|error`

**Sample code:**

```ballerina
tgi:Info info = check client->getInfo();
```

**Sample response:**

```json
{
  "model_id": "meta-llama/Meta-Llama-3.1-8B-Instruct",
  "model_sha": "abc1234567890",
  "model_pipeline_tag": "text-generation",
  "model_dtype": "float16",
  "max_concurrent_requests": 128,
  "max_best_of": 2,
  "max_stop_sequences": 4,
  "max_input_tokens": 8192,
  "max_total_tokens": 8192,
  "max_client_batch_size": 4,
  "validation_workers": 2,
  "version": "3.3.6",
  "router": "...",
  "sha": "def7890",
  "docker_label": "sha-def7890",
  "max_batch_total_tokens": null
}
```

</div>
</details>

<details>
<summary>getMetrics</summary>

<div>

Retrieve Prometheus-formatted metrics from the TGI server for monitoring throughput, latency, and queue depth.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `string|error`

**Sample code:**

```ballerina
string metrics = check client->getMetrics();
```

**Sample response:**

```
# HELP tgi_request_count Total number of requests processed
# TYPE tgi_request_count counter
tgi_request_count{method="generate"} 142
# HELP tgi_request_success Total number of successful requests
# TYPE tgi_request_success counter
tgi_request_success{method="generate"} 139
# HELP tgi_queue_size Current number of requests waiting in queue
# TYPE tgi_queue_size gauge
tgi_queue_size 0
# HELP tgi_batch_inference_duration_seconds Duration of batch inference in seconds
# TYPE tgi_batch_inference_duration_seconds histogram
tgi_batch_inference_duration_seconds_sum 18.432
tgi_batch_inference_duration_seconds_count 142
```

</div>
</details>

<details>
<summary>listModels</summary>

<div>

Retrieve the list of models currently served by the TGI endpoint in the OpenAI-compatible models format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ModelsInfo|error`

**Sample code:**

```ballerina
tgi:ModelsInfo models = check client->listModels();
```

**Sample response:**

```json
{
  "object": "list",
  "data": [
    {
      "id": "meta-llama/Meta-Llama-3.1-8B-Instruct",
      "object": "model",
      "created": 1716000000,
      "owned_by": "huggingface"
    }
  ]
}
```

</div>
</details>

#### SageMaker Integration

<details>
<summary>invokeSagemaker</summary>

<div>

Generate tokens or completions using the Amazon SageMaker-compatible invocation endpoint, accepting a `CompatGenerateRequest`, `ChatRequest`, or `CompletionRequest` payload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SagemakerRequest</code> | Yes | SageMaker-style request for token generation (a `CompatGenerateRequest`, `ChatRequest`, or `CompletionRequest`) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SagemakerResponse|error`

**Sample code:**

```ballerina
tgi:SagemakerResponse result = check client->invokeSagemaker({
    inputs: "What is deep learning?",
    parameters: {maxNewTokens: 64}
});
```

**Sample response:**

```json
{
  "generated_text": "Deep learning is a machine learning technique that uses artificial neural networks with many layers.",
  "details": {
    "finish_reason": "eos_token",
    "generated_tokens": 17,
    "prefill": [],
    "tokens": [
      {"id": 316, "text": " Deep", "logprob": -0.52, "special": false}
    ],
    "seed": null,
    "top_tokens": null,
    "best_of_sequences": null
  }
}
```

</div>
</details>