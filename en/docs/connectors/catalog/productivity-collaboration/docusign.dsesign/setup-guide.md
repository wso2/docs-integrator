---
connector: true
connector_name: "docusign.dsesign"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/docusign.dsesign connector."
---

# Setup Guide

To use the Docusign eSignature connector, you need access to the DocuSign REST API through a DocuSign account and OAuth 2.0 credentials.

## Prerequisites

- A DocuSign developer (demo) account or a production account
- Access to the [DocuSign Apps and Keys](https://admindemo.docusign.com/apps-and-keys) page

## Step 1: Create a DocuSign account

1. Create a free account in the [DocuSign Developer Center](https://developers.docusign.com/).

![Create DocuSign account](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/create-account.png)

## Step 2: Create an integration key and secret key

1. Visit the [Apps and Keys](https://admindemo.docusign.com/apps-and-keys) page and select **Add App and Integration Key**.
2. Enter a name for the app and select **Create App**. DocuSign generates an `Integration Key`.

![Create integration key](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/app-and-integration-key.png)

3. Under the **Authentication** section, select **Add Secret Key**. DocuSign generates a `Secret Key`.
4. Copy and save both the `Integration Key` and the `Secret Key`.

![Add secret key](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/add-secret-key.png)

## Step 3: Generate a refresh token

1. Select **Add URI** and enter your redirect URI, for example `http://www.example.com/callback`.

![Add redirect URI](/img/connectors/catalog/productivity-collaboration/docusign.dsesign/add-redirect-uri.png)

2. Create the `Encoded Key`, a base64 encoding of `IntegrationKey:SecretKey`. In a browser console, run `btoa('IntegrationKey:SecretKey')`, or use any base64 encoder.
3. Open the following URL in a browser, replacing `{iKey}` with your Integration Key and `{redirectUri}` with your redirect URI:

```url
https://account-d.docusign.com/oauth/auth?response_type=code&scope=signature%20impersonation%20extended&client_id={iKey}&redirect_uri={redirectUri}
```

4. Copy the `code` query parameter from the redirect URL. This is your authorization code.
5. Run the following `curl` command, replacing `{encodedKey}` with your Encoded Key and `{codeFromUrl}` with your authorization code:

```bash
curl --location 'https://account-d.docusign.com/oauth/token' \
--header 'Authorization: Basic {encodedKey}' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'code={codeFromUrl}' \
--data-urlencode 'grant_type=authorization_code'
```

6. Copy the refresh token from the response. Use `https://account-d.docusign.com/oauth/token` as the refresh URL.

:::note
The steps above use the DocuSign developer (demo) environment, whose eSignature REST API is served at `https://demo.docusign.net/restapi`. The connector defaults to the production service URL, `https://www.docusign.net/restapi`, so pass the demo URL explicitly while you develop.
:::

## Next steps

When your app is ready for production, follow the [DocuSign go-live guidelines](https://developers.docusign.com/docs/esign-rest-api/go-live/). Use the production account server (`https://account.docusign.com/oauth/token`) and your account's base URI.
