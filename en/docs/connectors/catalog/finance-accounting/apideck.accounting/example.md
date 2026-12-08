---
connector: true
connector_name: "apideck.accounting"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the invoices from a consumer's connected accounting system through Apideck, and logs the result. The integration runs as an automation, so it starts when you run it and does not need an incoming request.

**Operations used:**
- **List Invoices** : Returns a page of invoices for the consumer identified by the request headers.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Invoices]
    B --> C[Apideck Accounting Connector]
    C --> D[Apideck Unify API]
```

## Prerequisites

- An Apideck account, with a Unify application, an API key, an application ID, and a consumer ID that has an accounting integration activated. See the [Apideck Accounting setup guide](../setup-guide.md).

## Setting up the Apideck Accounting integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Apideck Accounting connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Apideck Accounting connector palette open before selection](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_01_palette.png)

### Step 2: Select the Apideck Accounting connector

1. Enter `apideck` in the search field.
2. Select the **Apideck Accounting** connector card.

## Configuring the Apideck Accounting connection

### Step 3: Bind the connection parameters to configurable variables

Bind the connection fields to configurable variables so that no secret is stored in the flow.

- **Config** : The client configuration. Set **Expression** to `{auth: {token: apideckApiKey}}`, where `apideckApiKey` is the secret API key.
- **Service Url** : The Apideck service URL. Set it to the `apideckServiceUrl` configurable.
- **Connection Name** : The name of the connection, `apideck`.

![Apideck Accounting connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save** and verify that the connection appears in the **Connections** section.

![Apideck Accounting connection visible after saving](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **apideckServiceUrl** (`string`) : The Apideck Unify service URL for your environment.
- **apideckApiKey** (`string`) : Your secret Apideck API key.
- **apideckAppId** (`string`) : The ID of your Unify application.
- **apideckConsumerId** (`string`) : The ID of the consumer whose accounting data you want to read.

## Configuring the Apideck Accounting List Invoices operation

### Step 6: Add an automation entry point

1. Select **Add Entry Point** next to **Entry Points**.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the List Invoices operation

1. Select **Add Step** in the automation flow.
2. Expand **apideck** to display its operations.

![Apideck Accounting connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_04_operations_panel.png)

3. Select **List Invoices** and enter its values.

- **Headers** : The request headers, set through **Expression** to `{x\-apideck\-consumer\-id: apideckConsumerId, x\-apideck\-app\-id: apideckAppId}`. These bind the consumer and the application to the request.
- **Limit** : The number of results to return, from 1 to 200. Leave it empty to use the default of 20.
- **Raw** : Include the raw response. Leave it as **False** unless you are debugging.
- **Result** : The name of the variable that holds the response, `invoices`.

![Apideck Accounting List Invoices operation with all values entered before saving](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the invoices

Add a log step after the operation so that the result is visible when the integration runs.

1. Hover over the connector in the flow, then select the **+** between **List Invoices** and **Error Handler**.
2. Select **Logging**, then **Log Info**.
3. Set **Msg** to the expression `"Retrieved invoices: " + invoices.toJsonString()`.
4. Select **Save**.

![Completed Apideck Accounting flow with the List Invoices operation and the log step](/img/connectors/catalog/finance-accounting/apideck.accounting/ballerinax_apideck_accounting_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.accounting_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/apideck.accounting_connector_sample)

## More code examples

The `Apideck Accounting` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-apideck.accounting/tree/main/examples/), covering the following use cases:

- [invoice_payment_reconciliation](https://github.com/ballerina-platform/module-ballerinax-apideck.accounting/tree/main/examples/invoice_payment_reconciliation) - Issue an invoice for an existing customer, record the payment against it and read the invoice back.
- [supplier_bill_summary](https://github.com/ballerina-platform/module-ballerinax-apideck.accounting/tree/main/examples/supplier_bill_summary) - Page through all bills and total the amounts per supplier.
