---
sidebar_position: 5
title: Copilot Architecture and Data Handling
description: Understand how Choreo Agent Builder Copilot handles prompts, responses, feedback, and authentication data, and the best practices to follow when using AI features.
keywords: [choreo agent builder, copilot, ai, data handling, privacy, byok, anthropic, aws bedrock, google vertex ai, choreo iam, architecture, data residency, eu region, mcp, web access]
slug: /editor/copilot/copilot-architecture
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Copilot Architecture and Data Handling

Choreo Agent Builder provides an AI-powered Copilot to help you build agents. This page explains how [Choreo Agent Builder Copilot](capabilities.md) works, how user data is handled, and what best practices organizations should follow when using AI features.

These guidelines are designed to ensure transparency, security, and compliance when using AI-powered assistance in enterprise environments.

## Macro architecture

Choreo Agent Builder Copilot is integrated into the Choreo Agent Builder developer experience. It works as follows:

<ThemedImage
    alt="Choreo Agent Builder Copilot macro architecture"
    sources={{
        light: useBaseUrl('/img/reference/ai-usage/choreo-copilot-macro-architecture-v1.0.png'),
        dark: useBaseUrl('/img/reference/ai-usage/choreo-copilot-macro-architecture-v1.0.png'),
    }}
/>

- **Choreo Agent Builder Copilot**: Builds, changes, runs, tests, and evaluates the agents in your project from the chat, and answers your questions about them.
- **Language Server**: Powers intelligent features inside the editor, including syntax awareness and integration with Copilot services.
- **Choreo Intelligence endpoint**: A lightweight intermediary service that connects the editor to Anthropic or Amazon Bedrock models. This service does not store your prompts or Copilot's answers.
- **Anthropic or Amazon Bedrock integration**: The endpoint forwards user prompts and context to the selected large language model (LLM) provider for processing.
- **Azure OpenAI**: Azure OpenAI from Microsoft serves the default model provider that your agents can use, and the documentation search behind the `/ask` command. Choreo Intelligence calls Anthropic and Azure OpenAI through the Choreo AI gateway.

## Authentication

To maintain security, all Choreo Agent Builder Copilot features require authentication:

- Users must [sign in](copilot.md) to enable Copilot functionality.
- Social sign-in options are supported for ease of use.
- Authentication and session management are handled by [Choreo IAM](https://wso2.com/asgardeo/), the Choreo Labs identity provider.

This ensures that only authorized users in your organization can access Copilot features.

:::note Fair usage policy
Access through the Choreo Cloud sign-in is subject to a fair usage policy.
:::

## Data flow

The movement of data through Copilot is designed so that the intermediary layer keeps no prompts or answers:

<ThemedImage
    alt="Choreo Agent Builder Copilot data flow"
    sources={{
        light: useBaseUrl('/img/reference/ai-usage/choreo-copilot-ai-data-flow-v1.0.png'),
        dark: useBaseUrl('/img/reference/ai-usage/choreo-copilot-ai-data-flow-v1.0.png'),
    }}
/>

- **Forwarding**: Choreo Intelligence forwards user data to Anthropic for processing.
- **No prompts or answers stored**: Choreo Intelligence does not store your prompts or Copilot's answers.
- **Usage records**: For each call to the AI model, Choreo Intelligence records a usage event with your user ID, the cost, the time, the type of usage, and metadata from your editor. When you [ask for more usage](usage-limits.md#ask-for-more-usage), it stores the request with your user ID, email address, and note. It also keeps a running count of your usage for your usage limit.

### Where your requests go

- **Choreo Cloud sign-in**: Requests go through Choreo Intelligence, which runs in the US and in the EU. Copilot uses the region of your Choreo Cloud account, so an account in the EU region is served from the EU. You don't need to set anything. Your account's region does not decide where the AI models run, including for an account in the EU region: Anthropic processes Copilot's requests globally, and Azure OpenAI can process a request in any Azure region where the model runs, while the data it stores stays in the US.
- **Your own AI provider**: Requests go directly from your machine to the provider you signed in with, and do not pass through Choreo Intelligence. The `/ask` command is the exception: it sends your question to Choreo Intelligence to look up the Ballerina documentation.

If you need your data processed in a specific region, use your own model credentials in the region you prefer: [Anthropic](#anthropic-deployment), [Amazon Bedrock](#amazon-bedrock), or [Google Vertex AI](#google-vertex-ai). Copilot's requests then go from your machine to that provider, not through Choreo Intelligence, except for the `/ask` command.

### How the AI providers handle your data

With the Choreo Cloud sign-in, Copilot's requests go to Anthropic. The default model provider and the documentation search behind the `/ask` command use Azure OpenAI.

- **No training**: Neither provider uses your prompts or answers to train models. No training or data-sharing option is enabled on the Anthropic account that Copilot uses. Microsoft does not use Azure OpenAI prompts, answers, or embeddings for training, and does not share them with OpenAI.
- **Retention**: Anthropic keeps inputs and outputs for up to 30 days, its default, and may review them for safety and security. Azure OpenAI does not store prompts or answers, except content that its abuse monitoring flags, which can be kept in the US for review by Microsoft staff. Zero data retention is not in place with either provider.

### What Copilot sends to the AI model

To work on your agents, Copilot sends the following to the AI model:

- Your prompts, and any files or images you attach.
- The contents of the project files that Copilot reads while it works, including your evalsets and the conversations saved in them.
- The results of the tools Copilot runs, such as diagnostics, test and evaluation results, logs from services it runs, and the responses to requests it sends to your services.

Copilot does not read your `Config.toml` file. When Copilot asks you for configuration values, it saves them to your project and does not send them to the AI model.

Copilot writes its changes directly into your project files.

### Web access and MCP servers

- **Web access**: Web searches and page fetches are carried out by your AI provider, so your search terms and the content of the fetched pages pass through that provider.
- **MCP servers**: Copilot connects to the MCP servers you add directly from your machine, and sends each server the inputs for the tools it calls. What the tools return is sent to the AI model. Each server handles the data it receives under its own terms.
- **Agent Manager**: If you add the **Agents & Deployments** or **Observability** server from Agent Manager, Copilot connects to it in the same way. What Copilot reads there, such as your agents, logs, metrics, and traces, is sent to the AI model. With **Agents & Deployments**, Copilot can also create, build, and deploy agents in Agent Manager for you.

### Data stored on your machine

Your chat sessions are saved on your machine. Choreo Labs does not store them, unless you send a conversation with thumbs-down feedback (see [Feedback data](#feedback-data)).

If you add an Agent Manager server, you sign in to Agent Manager in your browser. Copilot keeps that sign-in on your machine and removes it when you sign out of Agent Manager.

## Bring your own key (BYOK)

Organizations can configure Copilot to run using their own model provider accounts. This ensures enterprise-level control over data governance and billing. See [Choreo Agent Builder Copilot](copilot.md) for the available sign-in options.

### Anthropic deployment

- Copilot can connect directly to Anthropic's public deployments.
- Requires an Anthropic API key that you provide.
- This setup ensures that data flows directly between your environment and Anthropic without Choreo Labs retaining it.

### Amazon Bedrock

- Copilot can also run using Claude models deployed on Amazon Bedrock.
- Requires an active Claude deployment in your Amazon Bedrock environment.
- Users must provide their own access keys for connectivity.

### Google Vertex AI

- Copilot can also run using Claude models deployed on Google Vertex AI.
- Requires an active Anthropic Claude deployment in your Google Cloud project.
- Users must provide the GCP project ID, the location of the deployment, and the path to a service account JSON key file.

## Open source

Choreo Agent Builder Copilot is open source, enabling transparency and community contribution:

- The full source code is available for inspection, download, and modification.
- This allows organizations to validate the behavior of Copilot.
- Enterprises can also extend the code to adapt to custom compliance needs.

This openness ensures that security-conscious users can audit how prompts and data are handled.

## Feedback data

To improve the Copilot experience, user feedback may be collected.

**Retention period**

- Feedback data (such as thumbs-up or thumbs-down ratings) is retained for one week only.
- After one week, feedback records are permanently deleted.

**Collection scope**

- Feedback is collected only when a user explicitly provides it.
- Feedback includes your rating and any comment you add. A thumbs-down rating also includes the current conversation, as the feedback dialog states.
- No hidden or passive data collection is performed.

**Transparency**

- The feedback interface clearly explains what is being collected and why.
- Users always have control over whether to provide feedback.

## Guidelines

When using AI features, organizations must apply standard security and compliance practices.

### Data usage policies

- All operations are subject to the [Anthropic Data Usage Policy](https://privacy.anthropic.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) or the chosen model provider's terms.
- Choreo Labs ensures that Copilot does not bypass these policies.

### Organizational data storage

How long do we store your organization's data?

Choreo Intelligence does not store your prompts or Copilot's answers. It stores the usage records described in [Data flow](#data-flow).

### Best practices

Do not put personal data in your prompts.

To ensure maximum security and privacy, also avoid sending organization-specific details such as:

- Customer personal information
- Passwords or authentication credentials
- Proprietary business data
- Sensitive internal communications

General Copilot best practices:

- Review all AI-generated code before implementation.
- Be mindful of what information you include in prompts.
- Use generic examples rather than real data when possible.
- Follow your organization's data governance policies.

## Data retention summary

| Data type | Retention period | Notes |
|---|---|---|
| Code prompts and responses | Not stored by Choreo Intelligence | Forwarded to your AI provider: through Choreo Intelligence with the Choreo Cloud sign-in, or directly with your own provider. With the Choreo Cloud sign-in, the AI providers keep them as described in [How the AI providers handle your data](#how-the-ai-providers-handle-your-data). |
| Usage events and requests for more usage | Kept as described in the [privacy policy](https://choreolabs.com/privacy-policy) | Stored by Choreo Intelligence. A usage event holds your user ID, the cost, the time, the type of usage, and metadata from your editor. A request for more usage holds your user ID, email address, and note. |
| User feedback | One week | Retained only when explicitly provided by the user. A thumbs-down rating includes the current conversation. |
| Chat sessions | Not stored by Choreo Labs | Saved on your machine. A thumbs-down rating sends the current conversation with your feedback. |
| Authentication tokens | Session-based | Managed securely by Choreo IAM. |

## See also

- [Built-in Capabilities](capabilities.md) — What Copilot can do.
- [Choreo Agent Builder Copilot](copilot.md) — Sign in to Copilot.
