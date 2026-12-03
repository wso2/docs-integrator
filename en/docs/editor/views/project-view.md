---
sidebar_position: 1
title: Project View
description: Manage projects with multiple agentic integrations and libraries in Choreo Agent Builder.
keywords: [choreo agent builder, editor, project view, agentic integrations, libraries]
slug: /editor/views/project-view
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Project View

The Project view is the top-level view in Choreo Agent Builder. It appears when you open a project that contains multiple agentic integrations or libraries, giving you an overview of everything in the project and project-level deployment actions in one place.

<ThemedImage
    alt="Project view overview"
    sources={{
        light: useBaseUrl('/img/editor/views/project-view/overview-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/project-view/overview-v1.0.png'),
    }}
/>

## Project overview canvas

The project overview canvas is the central area of the Project view. It displays the project name as a heading and lists every agentic integration and library in the project.

<ThemedImage
    alt="Project overview canvas"
    sources={{
        light: useBaseUrl('/img/editor/views/project-view/project-overview-canvas-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/project-view/project-overview-canvas-v1.0.png'),
    }}
/>

### Agentic integrations and libraries

The **Agentic Integrations & Libraries** section displays a card grid showing each agentic integration and library in the project. Each card shows:

- The name (for example, `Common Utils` or `Support Assistant`).
- For a library, a `Library` badge. For an agentic integration, the agents it contains, or `No agents yet` if it has none.

Click any card to navigate to the [Integration view](integration-view.md) or [Library view](library-view.md), where you can build and manage its artifacts.

### Add agentic integration or library

Click the **+ Add** button at the top of the canvas to add a new agentic integration or library to the project. Select the type, provide a name and configuration, and the new entry appears in the card grid and project explorer.

## Deploy panel

Select **Deploy** at the top right of the Project view to open the deploy panel on the right side of the view. The panel lists where you can deploy or package every agentic integration in the project. Select **Deploy** again to close it.

<ThemedImage
    alt="Deploy panel in the Project view, with Choreo Cloud expanded showing 0 of 3 Deployed and a Deploy 3 Integrations button, and Docker Image, Virtual Machine, and Integration Control Plane under Management"
    sources={{
        light: useBaseUrl('/img/editor/views/project-view/deployment-options-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/project-view/deployment-options-v1.0.png'),
    }}
/>

| Option | Target |
|---|---|
| [**Choreo Cloud**](../../deploy-and-run/deploy-to-choreo-cloud/deploy-to-choreo-cloud.md) | Fully managed cloud platform for hosting and running agentic integrations. Shows how many of the project's integrations are already deployed (for example, `0 of 3 Deployed`) and a **Deploy `<n>` Integrations** button. Sign in with your Choreo Cloud account to deploy. |
| [**Docker Image**](product://integrator/deploy-and-run/self-hosted/containerized-deployment) | Build Docker images to deploy on Docker, Kubernetes, or OpenShift. |
| [**Virtual Machine**](product://integrator/deploy-and-run/self-hosted/vm-deployment) | Build standalone JAR files to run on virtual machines. |

The panel also includes a **Management** section for monitoring and managing your deployments, with the [Integration Control Plane (ICP)](../integration-control-plane.md).

## What's next

- [Integration view](integration-view.md) — The primary development interface for individual agentic integrations.
- [Library view](library-view.md) — Build and manage reusable libraries.
