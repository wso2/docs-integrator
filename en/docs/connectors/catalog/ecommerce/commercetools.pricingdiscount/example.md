---
connector: true
connector_name: "commercetools.pricingdiscount"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the cart discounts of a commercetools project. The integration calls the commercetools Pricing Discount connector and returns a page of the cart discounts configured for the project, including their names, values, and validity.

**Operations used:**
- **List Cart Discounts** : Returns a paged list of the cart discounts in a commercetools project.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Cart Discounts]
    B --> C[commercetools Pricing Discount Connector]
    C --> D((commercetools API))
```

## Prerequisites

- A commercetools project and an API client with the **View cart discounts** scope (`view_cart_discounts`)
- The client ID and client secret of the API client
- The API URL of your commercetools region, for example `https://api.europe-west1.gcp.commercetools.com`

## Setting up the Commercetools Pricing Discount integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Commercetools Pricing Discount connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![commercetools Pricing Discount connector palette open before selection](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_01_palette.png)

### Step 2: Select the Commercetools Pricing Discount connector

1. Enter `commercetools.pricingdiscount` in the search field.
2. Select the **commercetools Pricing Discount** connector card.

## Configuring the Commercetools Pricing Discount connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector. Bind the `clientId` and `clientSecret` fields of the `auth` record to configurable variables.
- **Service Url** : The base URL of the commercetools API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `pricingdiscountClient`.

![commercetools Pricing Discount connection form with all parameters bound before saving](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![commercetools Pricing Discount connection visible after saving](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **serviceUrl** (`string`) : The base URL of the commercetools API for your region, for example `https://api.europe-west1.gcp.commercetools.com`.
- **clientId** (`string`) : The client ID of the commercetools API client.
- **clientSecret** (`string`) : The client secret of the commercetools API client.

## Configuring the Commercetools Pricing Discount List Cart Discounts operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Configure the List Cart Discounts operation

1. Select the **+** icon below **Start** in the automation flow.
2. Expand **pricingdiscountClient** to display its operations.

![commercetools Pricing Discount connection expanded to display operations before selection](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_04_operations_panel.png)

3. Select **List Cart Discounts**. Then configure the parameters:
   - **Project Key** : The key of the commercetools project whose cart discounts to list. This example uses the placeholder `my-project`.
   - **Result** : The name of the variable that stores the returned page of cart discounts. The default name is `pricingdiscountCartdiscountpagedqueryresponse`.

![commercetools Pricing Discount List Cart Discounts operation with the project key and result variable entered before saving](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_05_operation_form.png)

4. Select **Save**.

The automation flow now calls the connector to list the cart discounts of the project.

![Completed commercetools Pricing Discount flow with the configured operation](/img/connectors/catalog/ecommerce/commercetools.pricingdiscount/commercetools_pricingdiscount_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.pricingdiscount_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/commercetools.pricingdiscount_connector_sample)

## More code examples

The commercetools Pricing and Discount connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-commercetools.pricingdiscount/tree/main/examples/), covering the following use cases:

1. [Discount catalog review](https://github.com/ballerina-platform/module-ballerinax-commercetools.pricingdiscount/tree/main/examples/discount_catalog_review) - List the cart discounts, product discounts and discount codes of a Project, and fail when an active discount code refers to a cart discount that is missing or inactive.

2. [Tax category setup](https://github.com/ballerina-platform/module-ballerinax-commercetools.pricingdiscount/tree/main/examples/tax_category_setup) - Create a tax category with a German rate, add a French rate with a versioned update action, verify both rates and optionally delete the category.
