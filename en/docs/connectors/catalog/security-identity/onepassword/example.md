---
connector: true
connector_name: "onepassword"
title: "Example"
---

# Example

## What you'll build

You'll build an integration that lists the vaults that a 1Password Connect server exposes to its access token. The integration calls the 1Password connector, stores the returned vaults, and logs how many it found.

**Operations used:**
- **List Vaults** : Returns all vaults visible to the access token used to authenticate.

## Architecture

```mermaid
flowchart LR
    A((User)) --> B[List Vaults]
    B --> C[1Password Connector]
    C --> D((1Password Connect Server))
```

## Prerequisites

- A 1Password account with a Connect server deployed and reachable from the integration
- An access token for the Connect server with read access to at least one vault
- The URL of the Connect server, for example `https://connect.example.com/v1`

## Setting up the 1Password integration

> **New to WSO2 Integrator?** Follow the [Create a New Integration](../../../../develop/create-integrations/create-a-new-integration.md) guide to set up your integration first, then return here to add the connector.

## Adding the 1Password connector

### Step 1: Open the connector palette

Select **Add Connection** in the **Connections** section.

![1Password connector palette open before selection](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_01_palette.png)

### Step 2: Select the 1Password connector

1. Enter `onepassword` in the search field.
2. Select the **1Password** connector card.

## Configuring the 1Password connection

### Step 3: Bind the connection parameters to configurable variables

Bind every required connection field to a configurable variable.

- **Config** : The configurations used to initialize the connector. Bind the `token` field of the `auth` record to a configurable variable.
- **Service Url** : The base URL of the Connect server API. Bind it to a configurable variable.
- **Connection Name** : The name of the connection variable. This example uses `onepasswordClient`.

![1Password connection form with all parameters bound before saving](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_02_connection_form.png)

### Step 4: Save the connection

Select **Save Connection** and verify that the connection appears in the **Connections** section.

![1Password connection visible after saving](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_03_connections_list.png)

### Step 5: Set actual values for your configurables

1. Select **Configurations** at the bottom of the project tree under **Data Mappers**.
2. Enter a value for each configurable listed below before you run the integration.

- **connectServerUrl** (`string`) : The base URL of the 1Password Connect server API, for example `https://connect.example.com/v1`.
- **connectToken** (`string`) : The access token for the Connect server.

## Configuring the 1Password List Vaults operation

### Step 6: Add an automation entry point

1. Select **Add Artifact** on the integration overview.
2. Select **Automation**.
3. Select **Create** to accept the settings.

### Step 7: Configure the List Vaults operation

1. Select the **+** icon below **Start** in the automation flow.
2. Expand **onepasswordClient** to display its operations.

![1Password connection expanded to display operations before selection](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_04_operations_panel.png)

3. Select **List Vaults**. Then configure the parameters:
   - **Result** : The name of the variable that stores the returned vaults. This example uses `vaults`.

![1Password List Vaults operation with the result variable entered before saving](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_05_operation_form.png)

4. Select **Save**.

### Step 8: Log the number of vaults returned

Add a log step after the operation that reports how many vaults the server returned. Use the **Log Info** function with a message expression that reads the `vaults` variable.

![Completed 1Password flow with the List Vaults operation and the log step](/img/connectors/catalog/security-identity/onepassword/onepassword_screenshot_06_completed_flow.png)

## Try it yourself

Try this sample in WSO2 Integration Platform.

[![Deploy to Devant](https://openindevant.choreoapps.dev/images/DeployDevant-White.svg)](https://console.devant.dev/new?gh=wso2/integration-samples/tree/main/integrator-default-profile/connectors/onepassword_connector_sample)

[View source on GitHub](https://github.com/wso2/integration-samples/tree/main/integrator-default-profile/connectors/onepassword_connector_sample)

## More code examples

The 1Password connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-onepassword/tree/main/examples/), covering the following use cases:

1. [Vault item lifecycle](https://github.com/ballerina-platform/module-ballerinax-onepassword/tree/main/examples/vault_item_lifecycle) - Find a vault by name, create a login item with a generated password, rename it with a patch operation and optionally delete it.

2. [Server health audit](https://github.com/ballerina-platform/module-ballerinax-onepassword/tree/main/examples/server_health_audit) - Check a Connect server's liveness and dependency health, and summarise its recent API activity.
