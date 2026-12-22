---
sidebar_position: 3
title: Import an Integration to Choreo Cloud
description: Import an integration from a Git repository into Choreo Cloud and deploy it to the Development environment.
keywords: [choreo integrator, choreo cloud, import, git, github, gitlab, azure devops, deploy]
slug: /deploy-and-run/deploy-to-wso2-cloud/import-integration
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Import an Integration

If your integration is already in a Git repository, you can import it directly into Choreo Cloud without going through the Choreo Integrator. Choreo Cloud automatically builds and deploys the integration to the Development environment once the import is complete.

:::info Prerequisites
- An integration created with Choreo Integrator pushed to a remote Git repository (GitHub, GitLab, Bitbucket, or Azure DevOps).
- A Choreo Cloud account. Sign up at [Choreo Cloud](https://console.devant.dev) if you don't have one.
:::

## Connect your Git provider

1. Sign in to [Choreo Cloud](https://console.devant.dev).

   When you sign up for the first time, Choreo Cloud creates a default project for you. You land on the project home page.

2. On the project home page, click **Import an Integration** and select your Git provider. Alternatively, click your Git provider's icon directly on the home page to authorize it with Choreo Cloud.

    <ThemedImage
        alt="Project Home in Choreo Cloud"
        sources={{
            light: useBaseUrl('/img/deploy/cloud/import-integration/project-home.png'),
            dark: useBaseUrl('/img/deploy/cloud/import-integration/project-home.png'),
        }}
    />

    :::warning
    One-click OAuth2 authorization is only available for GitHub. To use Bitbucket, GitLab, or Azure DevOps, you must first add your credentials at the organization level. See [Connect a Git repository](connect-git-provider.md) for instructions.
    :::

3. Complete the authorization flow in the browser and return to Choreo Cloud.

## Import the integration

1. Select the organization that owns the repository.
2. Select the repository and the branch.
3. Set the path to the folder where your integration lives within the repository.
4. Optionally, add a description.
5. Select the integration type. Choreo Cloud detects the technology automatically.
6. Click **Create**.

    <ThemedImage
        alt="Import Integration"
        sources={{
            light: useBaseUrl('/img/deploy/cloud/import-integration/import-integration.png'),
            dark: useBaseUrl('/img/deploy/cloud/import-integration/import-integration.png'),
        }}
    />

Choreo Cloud starts the build immediately. Once the build completes, the integration is automatically deployed to the **Development** environment.

## What's next

- <CloudDocsLink to="/manage/integrations">View and manage integrations</CloudDocsLink> — Inspect build status, deployment status, and manage the lifecycle of your deployed integrations.
- <CloudDocsLink to="/manage/configurations/runtime-configurations">Runtime configurations</CloudDocsLink> — Set configurable values per environment and manage reusable configuration groups.
- <CloudDocsLink to="/manage/configurations/security-configurations">Security configurations</CloudDocsLink> — Secure your integration endpoints with API Key or OAuth2 authentication.
- <CloudDocsLink to="/manage/configurations/endpoint-configurations">Endpoint configurations</CloudDocsLink> — Control endpoint visibility levels for integrations deployed as Integration as APIs.