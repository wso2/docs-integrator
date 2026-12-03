---
sidebar_position: 6
title: "Build a Durable Workflow"
sidebar_label: "Build a Durable Workflow"
description: Build a crash-safe order processing workflow in WSO2 Integrator that reserves inventory, waits for a payment confirmation, and then confirms or cancels the order.
keywords: [wso2 integrator, durable workflow, order processing, activity, data event, wait, crash recovery]
slug: /get-started/quickstarts/build-durable-workflow
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Build a Durable Workflow

<QuickstartHeader
  time="20 minutes"
  build={<>A durable workflow that handles customer orders</>}
/>

The durable workflow reserves inventory for an order, suspends until a payment confirmation arrives, and then either emails the customer or cancels the order. Every activity result and data event is recorded, so a restart replays the record instead of reserving twice, and the wait for payment holds no thread and no connection while it lasts, whether that is seconds or days.

The finished flow has three steps:

1. **Reserve inventory** as a recorded activity.
2. **Wait for a payment data event** delivered from outside the workflow.
3. **Send the confirmation email** when payment succeeded, or **cancel the order** when it did not.

<ThemedImage
    alt="The completed orderWorkflow diagram: Start, the reserveInventory activity, a Wait for payment node fed from outside the flow, and an If that branches to sendEmail on the payment path and cancelOrder on the Else path"
    sources={{
        light: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/completed-workflow-light.png'),
        dark: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/completed-workflow-dark.png'),
    }}
/>

<Prerequisites>

## Prerequisites

A working WSO2 Integrator environment.

<PrereqCard icon="local" title="Local setup" href="/get-started/setup">
  Install and launch WSO2 Integrator on your machine.
</PrereqCard>
<PrereqCard icon="cloud" title="WSO2 Cloud Account" href="/get-started/setup" cloud>
  For AI assisted development and WSO2 Cloud deployments.
</PrereqCard>

</Prerequisites>

<Steps>

## Step 1: Create the integration

1. Open WSO2 Integrator.
2. Click **Create** in the **Create a Project** card.
3. Set **Project Name** to `OrderBlock`.
4. Set **Integration Name** to `OrderProcessor`.
5. Click **Create**.

<ThemedImage
    alt="WSO2 Integrator home page with the Create a Project card"
    sources={{
        light: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/wso2-integrator.png'),
        dark: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/wso2-integrator.png'),
    }}
/>

<ThemedImage
    alt="Create a new project with project and integration names set"
    sources={{
        light: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/create-project.png'),
        dark: useBaseUrl('/img/workflows/getting-started/build-an-order-processing-workflow/create-project.png'),
    }}
/>

## Step 2: Add the durable workflow artifact

Use the video controls in each step to pause, replay, or scrub through the walkthrough at your own pace.

1. In the design view, click **Add Artifact Manually**.
2. On the **Artifacts** page, under **Durable Workflow**, click **Durable Workflow**. The **Create New Durable Workflow** form opens.
3. Set **Name** to `orderWorkflow`.
4. Click the **Workflow Input Data Type** field, then create a new type for the order information that the workflow needs.
5. Click **+ Create New Type**.
6. The **Create New Type** dialog opens with the correct defaults: the **Create from scratch** tab and **Kind** set to **Record**.
7. Change **Name** from `MyType` to `OrderInfo`.
8. Add each field with the **+** next to **Fields**, then set its name and type:

   | Field | Type |
   |---|---|
   | `id` | `string` |
   | `customerId` | `string` |
   | `customerEmail` | `string` |
   | `total` | `int` |

9. Click **Save**. The record is added to your project and appears under **Types** in the sidebar.
10. Click **Create**. The workflow is generated and its diagram opens with a single **Start** node, ready for the first step. The workflow receives the order as its `input` parameter.

<video
    aria-label="Creating the orderWorkflow durable workflow and its OrderInfo input type"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/create-workflow.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/create-workflow.mp4')} type="video/mp4" />
</video>

:::tip Reuse an existing type
**+ Create New Type** is only one way to fill **Workflow Input Data Type**. Pick any type already in the project straight from the list, or click **Open Type Browser** to search the wider set. Either way the result is an ordinary record you can edit later from **Types** in the sidebar. See [Types](../../develop-and-test/integration-artifacts/supportive-artifacts/types.md).
:::

## Step 3: Reserve the inventory

Anything that touches the outside world belongs in an **activity** rather than in the workflow body. The runtime records each activity result, so a completed activity is never executed twice on replay.

The first step of the order process reserves stock. You create the activity and the call that uses it in one pass, straight from the workflow diagram.

1. On the workflow diagram, click **+**.
2. In the node panel, under **Workflow** > **Steps**, click **Call Activity**. The **Activities** panel opens, listing everything this workflow can call.
3. Under **Current Integration**, click **+ Create Activity**.
4. In the **Workflow Activity** form, set **Activity Name** to `reserveInventory`.
5. Under **Parameters**, click **+ Add Parameter**, set **Type** to `OrderInfo` and **Name** to `orderInfo`, then click **Add**.
6. Leave **Return Type** empty. This activity holds stock and returns nothing, so the designer declares it as `returns error?`. Click **Save**.
7. In the **Activities** panel, under **Current Integration**, click `reserveInventory` to add the activity call to the workflow diagram.
8. Fill in the call form:

   | Field | Value |
   |---|---|
   | **Order Info** | The order to reserve. Switch to **Expression** and set it to the workflow's input parameter. |
   | **Retry Policy** | Leave it on **No Retry**, the default, for now. |

9. Click **Save**. The `reserveInventory` node appears on the diagram.
10. Give the activity something to do. Click the open icon on the node to open its own diagram. To keep it simple, mock the implementation with a log line.
11. Click **+**, then **Log Info** under **Logging**. Set **Msg** to `Inventory reserved` and click **Save**.

<video
    aria-label="Creating the reserveInventory activity and calling it from the workflow"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/add-activity.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/add-activity.mp4')} type="video/mp4" />
</video>

:::tip Where activities come from
**+ Create Activity** writes a new activity function in your integration. **Create Activity from a Connection** wraps an action on a connector you already have, and **[Prebuilt Activities](../../develop-and-test/integration-artifacts/workflow/durable-workflow/prebuilt-activities/prebuilt-activities.md)** holds the ones that ship with the runtime, for REST calls, SOAP calls, and email. See [Activities](../../develop-and-test/integration-artifacts/workflow/durable-workflow/activities.md).
:::

## Step 4: Wait for the payment confirmation

Payment is confirmed by something outside the workflow, such as a payment gateway callback or an operator action. Model that as a **data event**: a named slot the workflow waits on, and that anyone holding the workflow ID can fill.

1. Go back to **orderWorkflow** under **Workflows** in the sidebar, then click the **+** below the `reserveInventory` step.
2. In the node panel, under **Workflow** > **Steps**, click **Await Data**. The **Await Data** form opens.
3. Under **Data Waits**, fill in the entry:

   | Field | Value | Description                                                                                                                                         |
   |---|---|-----------------------------------------------------------------------------------------------------------------------------------------------------|
   | **Data Receive Variable Name** | `payment` | The variable that receives the value once it arrives.                                                                                               |
   | **Data Type** | `boolean` | The type of the value the workflow expects. To keep this guide simple, use `boolean`. If the payment is received, the value is `true`. |
   | **Data Name** | `payment` | The name used when sending the data into this workflow.                                                                                             |

4. Click **Add** then click **Save**.

The diagram gains a **Wait for payment** node, drawn with an incoming arrow from outside the flow, because that is where the value comes from.
The workflow now suspends at this line, and only at this line. It holds no thread and no connection while it waits, and it survives a restart of the runtime.

<video
    aria-label="Adding the payment data event to the workflow"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/await-data-event.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/await-data-event.mp4')} type="video/mp4" />
</video>

:::tip Data event or human task?
Use a **data event** when a system or a person submits *content* the workflow processes, as here. Use a [human task](../../develop-and-test/integration-artifacts/workflow/durable-workflow/await-human-task.md) when a person makes a *decision* that the Integration Control Plane should render as a form in their inbox.
:::

## Step 5: Branch on the payment result

The value that arrived decides what happens next, so split the flow in two.

1. Click **+** below the wait.
2. In the node panel, under **Control**, click **If**.
3. **Condition** is prefilled with `true`. Replace it with the value the wait produced: click the field and pick `payment` under **Variables** in the value helper.
4. Click **Add Else Block**.
5. Click **Save**.

The diagram splits into a `payment` path and an **Else** path, each with its own **+**.

<video
    aria-label="Branching the workflow on the payment result"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/branch-on-payment.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/branch-on-payment.mp4')} type="video/mp4" />
</video>

:::tip More than two paths
**+ Add Else If Block** adds another condition to the same node, and **Remove Else Block** drops the else path when a branch is all you need.
:::

## Step 6: Send the confirmation email

The `payment` path tells the customer the order is confirmed. Create that activity and call it in one pass, the same way as `reserveInventory`.

1. Click **+** on the `payment` path, then under **Workflow** > **Steps**, click **Call Activity**.

2. The **Activities** panel already lists `reserveInventory`, so click the **+** on the **Current Integration** header to add another activity.

3. Set **Activity Name** to `sendEmail`. Click **+ Add Parameter**, set **Type** to `OrderInfo` and **Name** to `orderInfo`, click **Add**, then click **Save**.

4. Click `sendEmail` in the **Activities** panel under **Current Integration**.

5. In the **Order Info** field, switch from **Record** to **Expression**, then select the workflow's input, and click **Save**.

6. Click the open icon on the `sendEmail` node to open its diagram. To keep it simple, mock the implementation with a log line.

7. Click **+**, then click **Log Info** under **Logging**.

8. Leave **Msg** on **Text** and type `Email sent to `. Click on the text box to open the field's value helper, then click **Inputs** > `orderInfo` > `customerEmail`. It lands in the text as an expression.

9. Click **Save**.

<video
    aria-label="Creating the sendEmail activity, calling it, and logging the customer address"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/send-email.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/send-email.mp4')} type="video/mp4" />
</video>

:::tip Text or Expression?
Keep **Msg** on **Text** whenever the message is words with values dropped into it. Text takes what you type as the message and turns each inserted value into an interpolation, which is what produces the string template above. **Expression** treats the whole field as a single Ballerina expression, so bare words like `Email sent to` are a syntax error there. The same toggle appears on any field that accepts either, such as **Order Info** on a call.
:::

## Step 7: Cancel the order

The **Else** path releases the hold instead.

1. Go back to **orderWorkflow** under **Workflows** in the sidebar. Click **+** on the **Else** path, then under **Workflow** > **Steps**, click **Call Activity**.

2. Click the **+** on the **Current Integration** header.

3. Set **Activity Name** to `cancelOrder`. Click **+ Add Parameter**, set **Type** to `OrderInfo` and **Name** to `orderInfo`, click **Add**, then click **Save**.

4. Click `cancelOrder` in the **Activities** panel under **Current Integration**.

5. In the **Order Info** field, switch from **Record** to **Expression**, then select the workflow's input, and click **Save**.

Both branches now end in an activity, and the workflow is complete.

<video
    aria-label="Creating the cancelOrder activity and calling it on the else path"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/cancel-order.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/cancel-order.mp4')} type="video/mp4" />
</video>

## Step 8: Start the workflow from a service

A workflow does not start itself. It is launched from an entry point such as a service or an automation, so give the order process an HTTP resource that starts a run for each order that arrives.

1. At the top of the screen, click `OrderProcessor` to return to the project.
2. Click **+ Add Artifact**, then under **Integration as API**, click **HTTP Service**.
3. On the **Create HTTP Service** form, keep **Service Contract** on **Design From Scratch**, set **Service Base Path** to `/orderProcess`, and click **Create**.
4. The service opens with no resources. Click **+ Add Resource**, then click **POST** in the **Select HTTP Method to Add** list.
5. In **New Resource Configuration**, set **Resource Path** to `.`.
6. Click **+ Define Payload**, open the **Browse Existing Types** tab, click `OrderInfo` under the current integration, and click **Save**.
7. Click **Save** to create the resource. Its own diagram opens.
8. Click **+**, then under **Workflow**, click **Run Workflow**.
9. Select the `orderWorkflow` under **Current Integration**.
10. Under **Input**, switch from **Record** to **Expression** and set **Input** to the request payload. Leave **Workflow ID Variable Name** as `workflowId`, then click **Save**.
11. Click **+** below the **Run Workflow** node, then click **Return** under **Control**. In the **Expression** field, select **Variables**, then select `workflowId`, and click **Save**.

The resource now starts a run for every order it receives and answers with that run's workflow ID.

<video
    aria-label="Adding an HTTP service with a POST order resource that starts the workflow"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/step-8-start-workflow.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/step-8-start-workflow.mp4')} type="video/mp4" />
</video>

:::info Hold on to the workflow ID
**Run Workflow** starts an instance and returns immediately with its ID. It does not wait for the order to finish, which is the point: the run may sit on the payment event for days. Return the ID to the caller, because it is what ties a later payment confirmation to this instance.
:::

## Step 9: Deliver the payment confirmation

The run is now waiting on the `payment` data event, and it will wait forever until something fills it. Add a second resource that does.

1. Return to the service: click **HTTP Service - /orderProcess** under **Entry Points** in the sidebar.
2. Click **+ Resource**, then click **POST**.
3. The path needs a segment that carries the workflow ID, so click **+ Path Param** and fill in the **Path Parameter** form:

   | Field | Value | Description |
   |---|---|---|
   | **Name** | `orderId` | The variable the segment binds to, and the name you reference it by inside the resource. |
   | **Type** | `string` | Under **Advanced Configurations**. Defaults to `string`, which is what a workflow ID is. |

4. Click **Save**. The segment lands in **Resource Path** as `[string orderId]`. Complete the path so it reads `[string orderId]/payment`.
5. Click **Save** to create the resource. Its diagram opens.
6. Click **+**, then under **Workflow**, click **Send Data Event**.
7. Fill in the **Send Data** form:

   | Field | Value | Description                                                                    |
   |---|---|--------------------------------------------------------------------------------|
   | **Workflow Name** | `orderWorkflow` | The workflow to send the data to. The dropdown lists all the available workflows. |
   | **Target Workflow Id** | `orderId` | The instance to resume, taken from the request path.                           |
   | **Data Name** | `payment` | The event to fill. The dropdown lists the events the chosen workflow declares. |
   | **Data** | `true` | The value to deliver.                                                          |

8. Click **Save**.

The node reads **Send to payment** and is drawn with a dashed arrow across to `orderWorkflow`, because it hands a value to a run rather than calling something.

<video
    aria-label="Adding a payment resource that sends the data event into the running workflow"
    controls
    playsInline
    preload="none"
    poster={useBaseUrl('/video/workflows/build-durable-workflow/step-9-send-data-event.jpg')}
    style={{width: '100%'}}
>
    <source src={useBaseUrl('/video/workflows/build-durable-workflow/step-9-send-data-event.mp4')} type="video/mp4" />
</video>

:::tip Take the value from the request
Anyone holding the workflow ID can deliver the value, so in a real integration this resource is what the payment gateway's callback hits. This walkthrough leaves it unprotected to keep the steps short. A real callback needs authentication and authorization on this resource, because the workflow ID on its own is not an authorization check. See [Await data events](../../develop-and-test/integration-artifacts/workflow/durable-workflow/data-events.md).
:::

## Step 10: Run it

A durable workflow keeps its record in a workflow engine, and by default the runtime expects a local Temporal server (`mode` defaults to `LOCAL`). To keep this walkthrough self-contained, switch to the in-memory engine, which runs inside the integration and needs nothing external. See [Deployment modes](../../develop-and-test/integration-artifacts/workflow/durable-workflow/deployment-modes.md) for the four modes and the settings each one needs.

1. In the sidebar, hover over **Configurations** and click its **View Configuration** icon.
2. On the **Configurable Variables** page, under **Imported libraries**, click **ballerina/workflow**.
3. In the box under `mode`, enter `"IN_MEMORY"`.

   <video
       aria-label="Setting the workflow mode to IN_MEMORY in Configurable Variables"
       controls
       playsInline
       preload="none"
       poster={useBaseUrl('/video/workflows/build-durable-workflow/set-in-memory-mode.jpg')}
       style={{width: '100%'}}
   >
       <source src={useBaseUrl('/video/workflows/build-durable-workflow/set-in-memory-mode.mp4')} type="video/mp4" />
   </video>

   :::warning `IN_MEMORY` does not survive a restart
   The in-memory engine keeps the record in the integration's own memory, so stopping the integration loses every run that was in flight. It is meant for trying a workflow out, not for the crash safety this guide is about. To see a suspended order survive a restart, set `mode` back to `"LOCAL"` and start a Temporal server with `temporal server start-dev` before running.
   :::
4. Click **Run** at the top of the Integrator window to start the integration.
5. Post an order and keep the returned workflow ID, for example `019ffed4-c12e-7e24-a438-8bdaae2b5a29`:

   ```bash
   curl -X POST http://localhost:9090/orderProcess \
     -H 'Content-Type: application/json' \
     -d '{"id": "ORD-1", "customerId": "CUS-9", "customerEmail": "ann@example.com", "total": 4500}'
   ```

   The workflow reserves the inventory and then suspends on the `payment` event.

   ```bash
   Compiling source
   	myorg/orderprocessor:0.1.0
   WARNING [types.bal:(11:5,11:29)] undocumented field 'payment'

   Running executable

   time=2026-10-13T07:53:30.737Z level=INFO module=ballerina/workflow message="" logger="workflow-metrics" sample="workflow.started" workflow_type="workflow-orderWorkflow" task_kind="none" task_name="none" workflow_id="019ffed4-c12e-7e24-a438-8bdaae2b5a29" run_id="16f8ef66-ade6-4534-b709-4bc3259b4e3b"
   time=2026-10-13T13:23:30.814+05:30 level=INFO module=myorg/orderprocessor message="Inventory reserved"
   time=2026-10-13T07:53:30.830Z level=INFO module=ballerina/workflow message="" logger="workflow-metrics" sample="activity.executed" activity_type="reserveInventory" workflow_id="019ffed4-c12e-7e24-a438-8bdaae2b5a29" run_id="16f8ef66-ade6-4534-b709-4bc3259b4e3b" attempt=1 outcome="success" duration_seconds=0.022
   time=2026-10-13T07:53:30.832Z level=INFO module=ballerina/workflow message="Activity execution type=reserveInventory workflowId=019ffed4-c12e-7e24-a438-8bdaae2b5a29 runId=16f8ef66-ade6-4534-b709-4bc3259b4e3b activityId=5ea5fc48-6754-3de2-99dc-3c3bf7f4ea1a attempt=1 outcome=success durationMs=22 args={\"orderInfo\":{\"total\":4500,\"customerEmail\":\"ann@example.com\",\"customerId\":\"CUS-9\",\"id\":\"ORD-1\"}} result=null"
   ```

6. Confirm the payment with the workflow ID from the previous response:

   ```bash
   curl -X POST http://localhost:9090/orderProcess/019ffed4-c12e-7e24-a438-8bdaae2b5a29/payment \
     -H 'Content-Type: application/json' -d 'true'
   ```

   The workflow resumes and sends the confirmation email. Post `false` instead and it cancels the order.

   ```bash
   time=2026-10-13T07:53:33.279Z level=INFO module=ballerina/workflow message="" logger="workflow-metrics" sample="data.sent" data_name="payment" workflow_id="019ffed4-c12e-7e24-a438-8bdaae2b5a29" outcome="success"
   time=2026-10-13T13:23:33.300+05:30 level=INFO module=myorg/orderprocessor message="Email sent to ann@example.com"
   time=2026-10-13T07:53:33.304Z level=INFO module=ballerina/workflow message="" logger="workflow-metrics" sample="activity.executed" activity_type="sendEmail" workflow_id="019ffed4-c12e-7e24-a438-8bdaae2b5a29" run_id="16f8ef66-ade6-4534-b709-4bc3259b4e3b" attempt=1 outcome="success" duration_seconds=0.009
   time=2026-10-13T07:53:33.306Z level=INFO module=ballerina/workflow message="Activity execution type=sendEmail workflowId=019ffed4-c12e-7e24-a438-8bdaae2b5a29 runId=16f8ef66-ade6-4534-b709-4bc3259b4e3b activityId=855793ce-3be1-36bf-99bb-e247797db228 attempt=1 outcome=success durationMs=9 args={\"orderInfo\":{\"total\":4500,\"customerEmail\":\"ann@example.com\",\"customerId\":\"CUS-9\",\"id\":\"ORD-1\"}} result=null"
   time=2026-10-13T07:53:33.338Z level=INFO module=ballerina/workflow message="" logger="workflow-metrics" sample="workflow.closed" workflow_type="workflow-orderWorkflow" task_kind="none" task_name="none" workflow_id="019ffed4-c12e-7e24-a438-8bdaae2b5a29" run_id="16f8ef66-ade6-4534-b709-4bc3259b4e3b" outcome="success" duration_seconds=2.688
   ```

</Steps>

## Source code

<details>
<summary>View the generated Ballerina code</summary>

The steps above generate the following complete, runnable Ballerina program: the types, the workflow and its activities, and the HTTP service that starts and resumes it.

**Types** (`types.bal`)

```ballerina
type OrderInfo record {|
    string id;
    string customerId;
    string customerEmail;
    int total;
|};

# Data record for workflow function
type OrderWorkflowData record {|
    future<boolean> payment;
|};
```

**Workflow and activities**

```ballerina
import ballerina/log;
import ballerina/workflow;

@workflow:Workflow
function orderWorkflow(workflow:Context ctx, OrderInfo input, OrderWorkflowData data) returns json|error {
    () _ = check ctx->callActivity(reserveInventory, {orderInfo: input});
    boolean payment = check wait data.payment;
    if payment {
        () _ = check ctx->callActivity(sendEmail, {orderInfo: input});
    } else {
        () _ = check ctx->callActivity(cancelOrder, {orderInfo: input});
    }
}

@workflow:Activity
function reserveInventory(OrderInfo orderInfo) returns error? {
    log:printInfo("Inventory reserved");
}

@workflow:Activity
function sendEmail(OrderInfo orderInfo) returns error? {
    log:printInfo(string `Email sent to ${orderInfo.customerEmail}`);
}

@workflow:Activity
function cancelOrder(OrderInfo orderInfo) returns error? {
}
```

**HTTP service**

```ballerina
import ballerina/http;
import ballerina/workflow;

listener http:Listener httpDefaultListener = http:getDefaultListener();

service /orderProcess on httpDefaultListener {

    resource function post .(OrderInfo payload) returns json|error {
        string workflowId = check workflow:run(orderWorkflow, payload);
        return workflowId;
    }

    resource function post [string orderId]/payment() returns json|error {
        check workflow:sendData(orderWorkflow, orderId, "payment", true);
    }
}
```

</details>

## Watch it run

Once the integration is [connected to the Integration Control Plane](../../icp/manage-workflows/manage-workflows.md), every instance is visible there, running or completed. The [execution graph](../../icp/manage-workflows/workflow-executions.md) shows the reservation as a completed activity and the pending payment as a `DATA` node with status `WAITING`, so anyone can see exactly what an order is blocked on instead of guessing that it is stuck.

## Next steps

- [Activities](../../develop-and-test/integration-artifacts/workflow/durable-workflow/activities.md) — retry policies, activity inputs, and how results are recorded.
- [Await data events](../../develop-and-test/integration-artifacts/workflow/durable-workflow/data-events.md) — several events, timeouts, and delivering data from other systems.
- [Await human task](../../develop-and-test/integration-artifacts/workflow/durable-workflow/await-human-task.md) — pause the order for a person's decision instead of a system's data.
- [Durable timers](../../develop-and-test/integration-artifacts/workflow/durable-workflow/durable-timers.md) — add a payment deadline that survives restarts.
