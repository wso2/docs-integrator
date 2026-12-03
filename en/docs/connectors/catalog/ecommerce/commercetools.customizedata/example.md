---
connector: true
connector_name: "commercetools.customizedata"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the product types of a commercetools project. The integration calls the commercetools Customize Data connector and returns a page of the product types defined for the project, including their keys, names, and attribute definitions.

**Operations used:**
- **List Product Types** : Returns a paged list of the product types in a commercetools project.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Product Types]
    B --> C[commercetools Customize Data Connector]
    C --> D((commercetools API))
```

## Prerequisites

- A commercetools project and an API client with the **View product types** scope (`view_product_types`)
- The client ID and client secret of the API client
- The API URL of your commercetools region, for example `https://api.us-central1.gcp.commercetools.com`

## Setting up the Commercetools Customize Data integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Commercetools Customize Data connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![commercetools Customize Data connector palette open before selection](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_01_palette.png)

### Step 2: Select the Commercetools Customize Data connector

1. Enter `commercetools.customizedata` in the search field.
2. Select the **commercetools Customize Data** connector card.

## Configuring the Commercetools Customize Data connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector. Bind the `clientId` and `clientSecret` fields of the `auth` record to configurable variables.
- **Service Url** : The base URL of the commercetools API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `customizedataClient`.

![commercetools Customize Data connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![commercetools Customize Data connection visible after saving](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_03_connection_saved.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the commercetools API for your region, for example `https://api.us-central1.gcp.commercetools.com`.
- **clientId** (`string`) : The client ID of the commercetools API client.
- **clientSecret** (`string`) : The client secret of the commercetools API client.

## Configuring the Commercetools Customize Data List Product Types operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Configure the List Product Types operation

1. Select the **+** icon below **Start** in the automation flow.
2. Expand **customizedataClient** to display its operations.

![commercetools Customize Data connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_04_connection_operations.png)

3. Select **List Product Types**. Then configure the parameters:
   - **Project Key** : The key of the commercetools project whose product types to list. This example uses the placeholder `my-project`.
   - **Result** : The name of the variable that stores the returned page of product types. The default name is `customizedataProducttypepagedqueryresponse`.

![commercetools Customize Data List Product Types operation with the project key and result variable entered before saving](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_05_list_product_types_form.png)

4. Select **Save**.

The automation flow now calls the connector to list the product types of the project.

![Completed commercetools Customize Data flow with the configured operation](/img/connectors/catalog/ecommerce/commercetools.customizedata/commercetools_customizedata_screenshot_06_automation_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.customizedata_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.customizedata_connector_sample)

## More code examples

The commercetools Customize Data connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-commercetools.customizedata/tree/main/examples/), covering the following use cases:

1. [Product type setup](https://github.com/ballerina-platform/module-ballerinax-commercetools.customizedata/tree/main/examples/product_type_setup) - Create a product type with a text attribute, add a numeric attribute with a versioned update action, verify both attributes by key and optionally delete the product type.

2. [Custom object settings](https://github.com/ballerina-platform/module-ballerinax-commercetools.customizedata/tree/main/examples/custom_object_settings) - Store a custom object in a container, read it back, list the objects of the container page by page and optionally delete the object.
