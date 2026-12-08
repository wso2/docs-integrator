---
sidebar_position: 0
sidebar_label: Deploy to Choreo Cloud
title: Deploy to Choreo Cloud
description: Deploy an agentic integration, or a whole project, from Choreo Agent Builder to Choreo Cloud.
keywords: [choreo agent builder, choreo cloud, deploy, agentic integration, cloud deployment]
slug: /deploy-and-run/deploy-to-choreo-cloud
---

# Deploy to Choreo Cloud

You can deploy your agentic integrations to Choreo Cloud directly from Choreo Agent Builder. Choreo Cloud is a fully managed platform, so there's no infrastructure to set up. You can deploy a single agentic integration, or every agentic integration in a project at once.

:::info Prerequisites
- Your project must include at least one executable agentic integration, such as an [agent](../../develop-and-test/integration-artifacts/agents/create-an-agent.md) with a trigger or a [durable agent](../../develop-and-test/integration-artifacts/durable-agentic-workflow/durable-agentic-workflow.md). Without one, the **Deploy to Choreo Cloud** option is disabled and displays "No deployable integration found".
:::

## Deploy an agentic integration

1. Navigate to the [integration view](../../editor/views/integration-view.md) of the agentic integration you want to deploy.
2. Select **Deploy** from top toolbar to open **Deploy panel**.
3. In the Deploy panel, expand **Choreo Cloud** and select **Deploy to Choreo Cloud**.

    ![The Deploy panel on an agentic integration's overview, with Choreo Cloud expanded and the Deploy to Choreo Cloud button highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/01-deploy-panel-v1.0.png)

4. If you are not already signed in to Choreo Cloud, the **Choreo Cloud** section shows **[Sign In to Choreo Cloud](../../get-started/setup.md#step-4-sign-in-to-choreo-cloud)** instead. Select it and complete the authentication in the browser, then return to Choreo Agent Builder.

    ![The Deploy panel's Choreo Cloud section showing the Sign In to Choreo Cloud button](/img/deploy-and-run/deploy-to-choreo-cloud/25-sign-in-prompt-v1.0.png)

5. When prompted, select the organization on Choreo Cloud. Choreo Agent Builder opens a **Deploy to Choreo Cloud** dialog that walks you through four steps:

<Steps>

## Step 1: Prepare Project

Review what Choreo Agent Builder adds to the project and commits with it in the next step:

- **API Definition**: lets Agent Manager expose the agent's endpoints and offer Try It.
- **Git Ignore Rules**: keeps build output and local configuration values, such as secrets in `Config.toml`, out of the repository.
- **Enable Auto Instrumentation**: clear this if you don't want the agent's conversations and tool calls shown under Observability.

Select **Apply Changes and Continue**.

![The Prepare Project step of the Deploy to Choreo Cloud dialog, listing the API Definition and Git Ignore Rules changes and the Enable Auto Instrumentation option](/img/deploy-and-run/deploy-to-choreo-cloud/02-prepare-project-v1.0.png)

## Step 2: Push to GitHub

- If the project isn't on GitHub yet, the dialog shows **Not on GitHub yet**. Select **Publish to GitHub**.

  ![The Push to GitHub step showing the project isn't on GitHub yet, with the Publish to GitHub button highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/03-push-to-github-v1.0.png)

  If you aren't signed in to GitHub, Choreo Agent Builder asks you to authorize access. Complete the sign-in in the browser, then choose a repository.

  ![The GitHub repository picker, with the project's local name suggested and private/public repository options](/img/deploy-and-run/deploy-to-choreo-cloud/26-publish-to-github-name-picker-v1.0.png)

  The repository name defaults to the project's local name; change it if you'd rather use one of your own. If no repository with that name exists yet, Choreo Agent Builder creates it and pushes the project to it. Select **Publish to GitHub private repository** or **Publish to GitHub public repository** depending on the visibility you need.

- If the project is already on GitHub but has local changes that aren't pushed yet, the dialog shows:

  - How many files have changed.
  - A warning that changes outside the agent (such as `.wso2/context.yaml`) won't be deployed.
  - A commit message field, prefilled with a message such as **Prepare for deployment**.

  Select **Commit and Push** to commit and deploy the changes, or **Continue Without Committing** to deploy only what's already on GitHub. To commit and push the changes yourself instead, select **Source Control**, then **Check Again**.

  ![The Push to GitHub step for an agent with local changes not yet on GitHub, with the commit message field, Commit and Push, and Continue Without Committing buttons](/img/deploy-and-run/deploy-to-choreo-cloud/28-push-to-github-uncommitted-single-v1.0.png)

- Once everything is committed and pushed, the dialog shows the connected repository and branch. Select **Continue**.

  ![The Push to GitHub step showing the connected repository and branch, with Continue highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/04-push-to-github-connected-v1.0.png)

## Step 3: Configure

Enter an **Agent Name**. For **Project**, select an existing Choreo Cloud project, or select **Create New Project** and enter a **New Project Name**. Confirm the **Branch** to build from, then select **Deploy**.

![The Configure step with an existing project selected, showing the Agent Name, Project, Source, and Branch fields](/img/deploy-and-run/deploy-to-choreo-cloud/29-configure-existing-project-v1.0.png)

![The Configure step with Create New Project selected, showing the New Project Name field](/img/deploy-and-run/deploy-to-choreo-cloud/27-configure-create-project-v1.0.png)

## Step 4: Deploy

Choreo Cloud creates the integration, clones the source, builds the image, and deploys it to the Development environment. You can close the dialog (the **Deploy** panel keeps showing progress), or select **View Build Logs** to watch the build in Choreo Cloud.

![The Deploy step showing build progress, with View Build Logs highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/06-deploying-v1.0.png)

**View Build Logs** opens the Build page in Choreo Cloud, showing the build's progress (Initiated, Triggered, Build execution, Build workflow, and Workload update) and a live log of the build.

![Choreo Cloud's Build Details panel showing the build progress stepper and a live log](/img/deploy-and-run/deploy-to-choreo-cloud/30-build-logs-console-v1.0.png)

Once deployment finishes, select **View in Console** or **Done**.

![The Deploy step once deployment has finished, showing the endpoint and the Try It and View in Console buttons](/img/deploy-and-run/deploy-to-choreo-cloud/07-deployed-v1.0.png)

</Steps>

Once it's deployed, the **Choreo Cloud** section of the **Deploy** panel is marked **Deployed**. Select **Try It** to test the agent directly, or **View in Console** to see it in Choreo Cloud.

![The Choreo Cloud section of the Deploy panel showing the agent is deployed, with Try It and View in Console highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/09-deploy-panel-deployed-v1.0.png)

A browser opens showing the deployed agentic integration directly on Choreo Cloud.

![The deployed agentic integration's overview on Choreo Cloud, showing its source, environments, and API endpoint](/img/deploy-and-run/deploy-to-choreo-cloud/10-view-in-console-v1.0.png)

To deploy later changes, commit and push them, then select the refresh icon next to the agent's entry in the Deploy panel to update its status, or select **Deploy to Choreo Cloud** again to deploy manually.

## Deploy a whole project

1. Navigate to the [project view](../../editor/views/project-view.md).
2. Select **Deploy** from top toolbar to open **Deploy panel**.
3. In the **Deploy** panel, expand **Choreo Cloud** and select **Deploy `<n>` Agents** (for example, **Deploy 2 Agents**).

    ![The project overview's Deploy panel, with Choreo Cloud expanded and the Deploy N Agents button highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/11-project-deploy-panel-v1.0.png)

4. Choreo Agent Builder opens the **Deploy to Choreo Cloud** dialog. For a project, it has five steps:

<Steps>

## Step 1: Select Agents

Choose which agentic integrations to deploy. Each is deployed as its own integration in one Choreo Cloud project. All are selected by default; clear any you don't want to deploy yet. Select **Continue**.

![The Select Agents step listing the project's agentic integrations, all selected by default](/img/deploy-and-run/deploy-to-choreo-cloud/12-select-agents-v1.0.png)

## Step 2: Prepare Project

Choreo Agent Builder lists the same kinds of changes as for a single agentic integration, but only where they're still needed: for example, if an agent was prepared in an earlier deployment, only the other selected agents appear next to that change.

![The Prepare Project step for a project, listing the API Definition and Git Ignore Rules changes per agent](/img/deploy-and-run/deploy-to-choreo-cloud/13-prepare-project-all-agents-v1.0.png)

## Step 3: Push to GitHub

- If the project has local changes that aren't on GitHub yet, the dialog lists how many files have changed, warns that changes outside the selected agents (such as `Ballerina.toml` or `.wso2/context.yaml`) won't be deployed, and asks for a commit message before you select **Commit and Push**. To commit and push the changes yourself instead, select **Source Control**, then **Check Again**.

  ![The Push to GitHub step for a project with local changes not yet on GitHub, with the commit message field and Commit and Push button](/img/deploy-and-run/deploy-to-choreo-cloud/14-push-to-github-uncommitted-v1.0.png)

- If the project isn't on GitHub at all yet, the dialog shows **Not on GitHub yet**. Select **Publish to GitHub**.

  ![The Push to GitHub step for a project that isn't on GitHub yet, with the Publish to GitHub button highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/21-push-to-github-not-connected-v1.0.png)

  The repository name defaults to the project's local name; change it if you'd rather use one of your own. If no repository with that name exists yet, Choreo Agent Builder creates it and pushes the project to it. Select **Publish to GitHub private repository** or **Publish to GitHub public repository** depending on the visibility you need.

  ![The GitHub repository picker, offering to publish to a private or public repository under the signed-in account](/img/deploy-and-run/deploy-to-choreo-cloud/22-publish-to-github-picker-v1.0.png)

- If everything is already committed and pushed, the dialog shows the connected repository and branch. Select **Continue**.

  ![The Push to GitHub step showing the connected repository with everything already on GitHub](/img/deploy-and-run/deploy-to-choreo-cloud/20-push-to-github-connected-v1.0.png)

## Step 4: Configure

For **Project**, select an existing Choreo Cloud project to deploy into, or **Create New Project**. Confirm the **Branch** to build from. Choreo Agent Builder names each agent after its package; select **Edit Names** to change them.

![The Configure step's Project field expanded, listing existing Choreo Cloud projects and a Create New Project option](/img/deploy-and-run/deploy-to-choreo-cloud/15-configure-project-v1.0.png)

![The Configure step's Branch field, showing the commit it builds and the environment it deploys to](/img/deploy-and-run/deploy-to-choreo-cloud/16-configure-branch-v1.0.png)

Select **Deploy `<n>` Agents** (for example, **Deploy 2 Agents**).

## Step 5: Deploy

Choreo Cloud deploys each selected agent in turn. You can close the dialog; the **Deploy** panel keeps showing progress.

![The Deploy step showing one agent starting and another waiting, with 0 of 2 deployed](/img/deploy-and-run/deploy-to-choreo-cloud/17-deploying-agents-v1.0.png)

Once deployment finishes, each agent shows **Deployed** with its own **View in Console** link. Select **Close**.

![The Deploy step once both agents have finished deploying, each with a View in Console link](/img/deploy-and-run/deploy-to-choreo-cloud/18-deployed-agents-v1.0.png)

</Steps>

Once it's deployed, the **Choreo Cloud** section of the **Deploy** panel is marked `<n>` of `<n>` **Deployed**. Select **View in Console** to see the project in Choreo Cloud.

![The project overview's Deploy panel showing all agents deployed, with View in Console highlighted](/img/deploy-and-run/deploy-to-choreo-cloud/19-project-deployed-panel-v1.0.png)

A browser opens showing your project on Choreo Cloud.

Once deployed, each agentic integration appears as an **AI Agent** type integration alongside the project's other integrations on Choreo Cloud.

![Integration Labs' Default AI Services overview, listing the deployed AI Agent integrations alongside other integrations](/img/deploy-and-run/deploy-to-choreo-cloud/23-integration-platform-agents-v1.0.png)

You can also manage deployed agents from **Choreo AI & Agent Management**: select **Agents** to view and manage them there.

![Choreo AI & Agent Management's Agents page, listing the deployed agents](/img/deploy-and-run/deploy-to-choreo-cloud/24-agent-management-agents-v1.0.png)

Select an agent to open its own management page, with sections for **Configure**, **Build**, **Deploy**, **Try it**, and **Publish**. **Try it** lets you send requests to the agent's endpoint, such as `POST /chat`, and view its request, response, and error schemas.

![Choreo AI & Agent Management's Try it page, showing the POST /chat endpoint and its request, response, and error schemas](/img/deploy-and-run/deploy-to-choreo-cloud/31-agent-management-try-it-v1.0.png)

## Other ways to deploy

The **Deploy** panel also lets you deploy to Choreo Agent Manager, or package an agentic integration to run on your own infrastructure:

- **Choreo Agent Manager**: see [Deploy to Choreo Agent Manager](../deploy-to-agent-manager/deploy-to-agent-manager.md).
- **Docker Image**: **Build Image** builds a container image to run on Kubernetes or any container platform. See [Containerized Deployment](../self-hosted/containerized-deployment.md).
- **Virtual Machine**: **Build JAR** builds an executable JAR to run on any server with a Java runtime. See [VM Deployment](../self-hosted/vm-deployment.md).

On the project overview, the same build options are **Build Docker Image** and **Build Executable** in the **Deploy** menu.

## What's next

- <CloudDocsLink to="/manage/integrations">View and manage integrations</CloudDocsLink>: Check build and deployment status, and manage the lifecycle of what you deployed.
- <CloudDocsLink to="/manage/configurations/runtime-configurations">Runtime configurations</CloudDocsLink>: Set configurable values, such as API keys, for each environment.
- <CloudDocsLink to="/manage/configurations/security-configurations">Security configurations</CloudDocsLink>: Secure your agent's endpoints with API key or OAuth2 authentication.
- <CloudDocsLink to="/manage/configurations/endpoint-configurations">Endpoint configurations</CloudDocsLink>: Control endpoint visibility levels for agentic integrations deployed as APIs.
- [Concepts](../../get-started/concepts/concepts.mdx): Environments, promotion, and configurations.
