---
title: RabbitMQ
description: Consume messages from RabbitMQ queues with typed message handling, manual acknowledgment, and configurable listener settings.
slug: /develop-and-test/integration-artifacts/event-driven-integration/rabbitmq
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# RabbitMQ

RabbitMQ event integrations consume messages from a RabbitMQ queue and trigger event handlers as each message arrives. Use them for asynchronous task processing, event-driven workflows, and integrations where producers publish messages that must be reliably consumed and processed.

## Creating a RabbitMQ service

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

1. Click **+ Add Artifact** in the canvas or click **+** next to **Entry Points** in the sidebar.
2. In the **Artifacts** panel, select **RabbitMQ** under **Event Integration**.

   <ThemedImage
       alt="Artifacts page with RabbitMQ highlighted under Event Integration"
       sources={{
           light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/select-rabbitmq.png'),
           dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/select-rabbitmq.png'),
       }}
   />

3. In the creation form, fill in the following fields:

   <ThemedImage
       alt="RabbitMQ Event Integration creation form"
       sources={{
           light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-creation-form.png'),
           dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-creation-form.png'),
       }}
   />

   | Field | Description | Default |
   |---|---|---|
   | **Listener Name** | Identifier for the listener created with this service. | `rabbitmqListener` |
   | **Host** | Hostname or IP address of the RabbitMQ broker. | `localhost` |
   | **Port** | Port used to connect to the broker. | `5672` |
   | **Queue Name** | Name of the RabbitMQ queue to listen to. | `myQueue` |

4. Click **Create**.

5. Choreo Integrator opens the service in the **Service Designer**. The header shows the attached listener pill and the queue name pill.

   <ThemedImage
       alt="Service Designer showing the RabbitMQ service canvas"
       sources={{
           light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-service-designer.png'),
           dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-service-designer.png'),
       }}
   />

6. Click **+ Add Handler** to define how incoming messages are processed.

</TabItem>
<TabItem value="code" label="Ballerina Code">

```ballerina
import ballerinax/rabbitmq;
import ballerina/log;

configurable string host = "localhost";
configurable int port = 5672;

listener rabbitmq:Listener rabbitmqListener = new (host, port);

@rabbitmq:ServiceConfig {
    queueName: "myQueue"
}
service on rabbitmqListener {

    remote function onMessage(rabbitmq:AnydataMessage message) returns error? {
        log:printInfo("Message received", content = message.content.toString());
    }
}
```

</TabItem>
</Tabs>

## Service configuration

Service configuration sets the queue the service subscribes to and applies advanced queue-level settings.

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

In the **Service Designer**, click the **Configure** icon in the header to open the **RabbitMQ Event Integration Configuration** panel. Select **RabbitMQ Event Integration** in the left panel.

<ThemedImage
    alt="RabbitMQ Event Integration Configuration panel"
    sources={{
        light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-service-config.png'),
        dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-service-config.png'),
    }}
/>

| Field | Description |
|---|---|
| **Queue Name** | Name of the queue this service listens to. |
| **Service Configuration** | Advanced queue-level settings as a `@rabbitmq:ServiceConfig` record expression (e.g., `{ autoAck: false }`). |

</TabItem>
<TabItem value="code" label="Ballerina Code">

The `@rabbitmq:ServiceConfig` annotation placed before the `service` declaration sets the queue and message acknowledgment mode:

```ballerina
@rabbitmq:ServiceConfig {
    queueName: "myQueue",
    autoAck: false
}
service on rabbitmqListener {
    remote function onMessage(rabbitmq:AnydataMessage message, rabbitmq:Caller caller) returns error? {
        check caller->basicAck();
    }
}
```

`@rabbitmq:ServiceConfig` fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `queueName` | `string` | Required | Name of the queue to consume from |
| `config` | `QueueConfig?` | `()` | Optional queue configuration; the queue is declared if it does not exist. Defaults to `durable: true`, `exclusive: false`, `autoDelete: false`. |
| `autoAck` | `boolean` | `true` | When `false`, messages must be manually acknowledged using `rabbitmq:Caller` |

</TabItem>
</Tabs>

## Listener configuration

The listener connects to the RabbitMQ broker and manages the consumer lifecycle.

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

In the **RabbitMQ Event Integration Configuration** panel, select **rabbitmqListener** under **Attached Listeners** to configure the listener.

<ThemedImage
    alt="Listener configuration — connection and authentication fields"
    sources={{
        light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-listener-config-1.png'),
        dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-listener-config-1.png'),
    }}
/>

<!-- ![Listener configuration — timeout, security, and auth fields](/img/develop/integration-artifacts/event/rabbitmq/step-listener-config-2.png) -->

| Field | Description | Default |
|---|---|---|
| **Name** | Identifier for the listener. | `rabbitmqListener` |
| **Host** | Hostname or IP address of the RabbitMQ broker. | `localhost` |
| **Port** | Port used to connect to the broker. | `5672` |
| **Qos Settings** | Consumer prefetch settings. Controls how many unacknowledged messages can be in flight. | `()` |
| **Username** | Username for broker authentication. | — |
| **Password** | Password for broker authentication. | — |
| **Virtual Host** | Virtual host to use when connecting to the broker. | — |
| **Connection Timeout** | TCP connection establishment timeout in seconds. Set to `0` for infinite. | — |
| **Handshake Timeout** | AMQP 0-9-1 protocol handshake timeout in seconds. | — |
| **Shutdown Timeout** | Shutdown timeout in seconds. Set to `0` for infinite. If consumers exceed this timeout, any remaining queued deliveries will be lost. | `10` |
| **Heartbeat** | Initially-requested heartbeat timeout in seconds. Set to `0` for none. | — |
| **Validation** | Enable constraint validation on incoming message content. | `true` |
| **Secure Socket** | SSL/TLS configuration for secure connections (certificate path and password). | — |
| **Auth** | Authentication record with `username` and `password` fields. | — |

Click **Save Changes** to apply updates.

</TabItem>
<TabItem value="code" label="Ballerina Code">

```ballerina
listener rabbitmq:Listener rabbitmqListener = new (
    host = "localhost",
    port = 5672,
    auth = {
        username: "guest",
        password: "guest"
    }
);
```

`host` and `port` are required constructor arguments. The other arguments are `rabbitmq:ConnectionConfiguration` fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `username` | `string` | — | Broker username |
| `password` | `string` | — | Broker password |
| `virtualHost` | `string` | — | Virtual host |
| `connectionTimeout` | `decimal` | — | TCP connection timeout in seconds |
| `handshakeTimeout` | `decimal` | — | AMQP handshake timeout in seconds |
| `shutdownTimeout` | `decimal` | — | Shutdown timeout in seconds |
| `heartbeat` | `decimal` | — | Heartbeat interval in seconds |
| `secureSocket` | `rabbitmq:SecureSocket?` | — | TLS/SSL configuration |
| `validation` | `boolean` | `true` | Enable constraint validation |

</TabItem>
</Tabs>

## Event handlers

An event handler is a `remote function` that Choreo Integrator calls for each event received from the queue.

### Adding an event handler

<Tabs>
<TabItem value="ui" label="Visual Designer" default>

In the **Service Designer**, click **+ Add Handler**. A **Select Handler to Add** panel opens on the right listing the available event types.

**onMessage** — opens a configuration panel before saving:

<ThemedImage
    alt="onMessage handler configuration panel"
    sources={{
        light: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-add-handler.png'),
        dark: useBaseUrl('/img/develop/integration-artifacts/event/rabbitmq/step-add-handler.png'),
    }}
/>

| Field | Description |
|---|---|
| **Format** | The handler format to add, for example **On Message**. |
| **+ Define Message Configuration** | Define the expected content type of the incoming message (e.g., a typed record). |
| **Advanced Configurations > Caller** | When selected, includes `rabbitmq:Caller` as a parameter in the handler, enabling manual acknowledgment (`basicAck`) or rejection (`basicNack`) of messages. |

Click **Save** to add the handler.

**onRequest** and **onError** — added directly without additional configuration.

</TabItem>
<TabItem value="code" label="Ballerina Code">

**onMessage handler** — called for each message received from the queue:

```ballerina
type OrderEvent record {|
    string orderId;
    string customerId;
    decimal amount;
|};

@rabbitmq:ServiceConfig {
    queueName: "orders",
    autoAck: false
}
service on rabbitmqListener {

    remote function onMessage(rabbitmq:AnydataMessage message,
                              rabbitmq:Caller caller) returns error? {
        OrderEvent orderEvent = check message.content.ensureType();
        check processOrder(orderEvent);
        check caller->basicAck();
    }
}
```

**onRequest handler** — called for RPC-style request/reply messages:

```ballerina
@rabbitmq:ServiceConfig {
    queueName: "order-requests"
}
service on rabbitmqListener {

    remote function onRequest(rabbitmq:AnydataMessage message) returns string|error {
        OrderEvent orderEvent = check message.content.ensureType();
        string result = check processOrder(orderEvent);
        return result;
    }
}
```

**onError handler** — called when a message cannot be dispatched to `onMessage` or `onRequest`:

```ballerina
@rabbitmq:ServiceConfig {
    queueName: "orders"
}
service on rabbitmqListener {

    remote function onMessage(OrderEvent orderEvent) returns error? {
        check processOrder(orderEvent);
    }

    remote function onError(rabbitmq:AnydataMessage message,
                            rabbitmq:Error err) returns error? {
        log:printError("Message processing failed",
                       'error = err,
                       content = message.content.toString());
    }
}
```

</TabItem>
</Tabs>

### Handler types

| Handler | Triggered when | Use when |
|---|---|---|
| `onMessage` | A new message arrives on the queue | Standard one-way message consumption |
| `onRequest` | An RPC request message arrives (has a `replyTo` property) | Request/reply messaging patterns |
| `onError` | A message cannot be dispatched to `onMessage` or `onRequest` (for example, payload binding fails) | Logging failures and routing to dead-letter queues |

### Message type

Each handler receives a `rabbitmq:AnydataMessage` parameter with the message content and metadata.

| Field | Type | Description |
|---|---|---|
| `content` | `anydata` | Message payload. Use `message.content.ensureType()` to cast to a typed record. |
| `routingKey` | `string` | Routing key used when the message was published. |
| `exchange` | `string` | Exchange the message was published to. Empty string for the default exchange. |
| `deliveryTag` | `int` | Unique delivery identifier. `caller->basicAck()` acknowledges the current delivery. |
| `properties` | `rabbitmq:BasicProperties?` | AMQP message properties including `replyTo`, `correlationId`, `contentType`, and `headers`. |

## What's next

- [Kafka](kafka.md) — consume messages from Apache Kafka topics
- [Connections](../supportive-artifacts/connections.md) — reuse RabbitMQ connection credentials across services
- [RabbitMQ connector reference](product://connectors/catalog/messaging/rabbitmq/connector-overview) — full connector API reference and trigger reference
