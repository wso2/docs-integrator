---
connector: true
connector_name: "reckon.one"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that retrieves a book from the Reckon One API by its book ID and logs the book details. The integration runs as an automation, so it starts when you run it and doesn't need an incoming request.

**Operations used:**
- **Get Book** : Retrieves the details of a book by its ID.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Book]
    B --> C[Reckon One Connector]
    C --> D((Reckon One API))
```

## Prerequisites

- A Reckon One account with API access, a user access token, and the ID of a book to retrieve. See the [Reckon One setup guide](../setup-guide.md).

## Setting up the Reckon One integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Reckon One connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![Reckon One connector palette open before selection](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_01_palette.png)

### Step 2: Select the Reckon One connector

1. Enter `reckon.one` in the search field.
2. Select the **Reckon One** connector card.

## Configuring the Reckon One connection

### Step 3: Bind the connection parameters to configurable variables

Bind every connection field to a configurable variable so that no secret is stored in the flow.

- **Config** : The connector configuration. Create an access token configurable first, then select **Expression** and enter a record that passes that configurable as the bearer token in `auth`.
- **Service Url** : The Reckon One service URL. Bind it to a service URL configurable.
- **Connection Name** : The name of the connection. The operation steps use it to find the connection.

![Reckon One connection form with all parameters bound before saving](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![Reckon One connection visible after saving](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The Reckon One service URL for your environment.
- **accessToken** (`string`) : Your Reckon One user access token.
- **bookId** (`string`) : The ID of the book to retrieve.

## Configuring the Reckon One Get Book operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** in the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Book operation

1. Select the **+** below **Start** in the automation flow.
2. Expand **oneClient** to display its operations.

![Reckon One connection expanded to display operations before selection](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_04_operations_panel.png)

3. Select **Get Book** and enter its required values.

- **Book Id** : The ID of the book to retrieve. Bind it to the bookId configurable.
- **Result** : The name of the variable that holds the book. Keep the default name.

![Reckon One Get Book operation with all values entered before saving](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the book details

Add a log action for the returned value, then return to the visual flow.

1. Select the **+** between **Get Book** and **Error Handler** in the flow.
2. Select **Logging**, then **Log Info**.
3. Select **Expression** for **Msg**, then enter `"Book: " + oneBook.toJsonString()`.
4. Select **Save**.

![Completed Reckon One flow with the Get Book operation and the log step](/img/connectors/catalog/finance-accounting/reckon.one/reckon_one_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/reckon.one_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/reckon.one_connector_sample)

## More code examples

The `Reckon One` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-reckon.one/tree/main/examples/), covering the following use cases:

1. [Customer invoice creation](https://github.com/ballerina-platform/module-ballerinax-reckon.one/blob/main/examples/customer_invoice_creation/customer_invoice_creation.md) - Create a customer, raise an invoice for it and read the invoice back.
2. [Supplier bill summary](https://github.com/ballerina-platform/module-ballerinax-reckon.one/blob/main/examples/supplier_bill_summary/supplier_bill_summary.md) - Page through all bills and suppliers in a book and total the outstanding balance per supplier.
