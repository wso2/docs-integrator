---
connector: true
connector_name: "constantcontact"
title: "Example"
---

# Example

## What you'll build

This integration connects to Constant Contact and retrieves the details of the account that owns the access token. An automation entry point runs the operation once and logs the returned account summary.

**Operations used:**
- **Get Account Summary** : Retrieves a summary of the account details

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[Get Account Summary]
    B --> C[Constant Contact Connector]
    C --> D[(Constant Contact API)]
```

## Prerequisites

- A Constant Contact account and an application in the Constant Contact developer portal.
- An OAuth 2.0 access token for the account. Follow the [Setup Guide](setup-guide.md) to get one.

## Setting up the Constant Contact integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the Constant Contact connector

### Step 1: Open the connector palette

Hover over **Connections** in the project tree and select **Add Connection** (**+**).

![Constant Contact connector palette open before selection](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_01_palette.png)

### Step 2: Select the Constant Contact connector

1. Enter `constantcontact` in the search field.
2. Select the **Constant Contact** connector card.

## Configuring the Constant Contact connection

### Step 3: Bind the connection parameters to configurable variables

Bind each connection field to a configurable variable. Use the **Configurables** tab of the field's helper panel to create each configurable.

- **Config** : The authentication settings. Switch the field to **Expression** and enter `{auth: {token: constantContactAccessToken}}`.
- **Service Url** : Set it to the `constantContactServiceUrl` configurable.

![Constant Contact connection form with all parameters bound before saving](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that **constantContactClient** appears under **Connections** in the project tree and on the design canvas.

![Constant Contact connection visible after saving](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **constantContactServiceUrl** (`string`) : Constant Contact API base URL. Defaults to `https://api.cc.email/v3`.
- **constantContactAccessToken** (`string`) : The OAuth 2.0 access token for your Constant Contact account.

## Configuring the Constant Contact Get Account Summary operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the design canvas.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Expand the connection and configure the Get Account Summary operation

1. Select the **+** between **Start** and **Error Handler** in the automation flow.
2. Expand **constantContactClient** under **Connections** to display its operations.

![Constant Contact connection expanded to display operations before selection](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_04_operations_panel.png)

3. Select **Get Account Summary**. It has no required values, so only set the result variable.

- **Result** : Set it to `accountSummary`, the variable that stores the returned account details.

![Constant Contact Get Account Summary operation with all values entered before saving](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the Get Account Summary result

1. Select the **+** below the **Get Account Summary** node.
2. Under **Logging**, select **Log Info**.
3. Switch **Msg** to **Expression**, enter `accountSummary.toString()`, and select **Save**.

![Completed Constant Contact flow with the configured operation](/img/connectors/catalog/marketing-social/constantcontact/ballerinax_constantcontact_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/constantcontact_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/constantcontact_connector_sample)

## More code examples

The `Constant Contact` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-constantcontact/tree/main/examples/), covering the following use cases:

- [Contact list onboarding](https://github.com/ballerina-platform/module-ballerinax-constantcontact/blob/main/examples/contact_list_onboarding/contact_list_onboarding.md) - Find or create a contact list, add a contact to it, and read the contact back.
- [Email campaign drafting](https://github.com/ballerina-platform/module-ballerinax-constantcontact/blob/main/examples/email_campaign_drafting/email_campaign_drafting.md) - Draft an email campaign with one email activity and inspect the created campaign.
