---
sidebar_position: 3
title: Library View
description: Build and manage reusable libraries in Choreo Agent Builder.
keywords: [choreo agent builder, editor, library view, reusable libraries, artifacts]
slug: /editor/views/library-view
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Library View

The Library view is a dedicated view in Choreo Agent Builder for creating utilities and shared resources that you can use across multiple agentic integrations. Rather than building executable agentic integrations, you use the Library view to bundle agent definitions, shared type definitions, utility functions, custom connections, and data mapper configurations into a centralized module that other agentic integrations can depend on.

<ThemedImage
    alt="Library view overview"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/overview-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/overview-v1.0.png'),
    }}
/>

## Library overview canvas

The library overview canvas is the central area of the Library view. It provides a dashboard for the library, showing the library name as a heading and an **Artifacts summary** with a card for each artifact category that has artifacts, such as **Types** and **Functions**. Each card shows the number of artifacts defined in that category.

<ThemedImage
    alt="Library overview canvas"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/library-overview-canvas-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/library-overview-canvas-v1.0.png'),
    }}
/>

A new library with no artifacts shows the Copilot composer instead. Describe what the library should provide, pick one of the **Examples** (**Reusable Agent**, **Shared Tools**, **Shared Types**, or **Shared Functions**), or select **Add Artifact** under **Or start from scratch**.

<ThemedImage
    alt="The Copilot composer on a new library, with Reusable Agent, Shared Tools, Shared Types, and Shared Functions examples, and an Add Artifact button to start from scratch"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/copilot-composer-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/copilot-composer-v1.0.png'),
    }}
/>

## Add supportive artifacts

Click the **+ Add Artifacts** button at the top right of the canvas to add a new component to your library. This opens the **Library Artifacts** view, which lists all available artifact types that can be created in a library:

- **Agent Definition**
- **Agent Tool**
- **Function**
- **Data Mapper**
- **Type**
- **Configuration**

<ThemedImage
    alt="Library Artifacts view"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/add-artifacts-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/add-artifacts-v1.0.png'),
    }}
/>

For detailed information on configuring each specific artifact type, see the [Integration artifacts](../../develop-and-test/develop-and-test.md) documentation.

## Artifact management

Clicking any of the artifact category cards on the main canvas (such as **Functions** or **Types**) navigates to a specific list view for those artifacts.

<ThemedImage
    alt="Artifact list view"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/artifact-list-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/artifact-list-v1.0.png'),
    }}
/>

From this view, you can:

- View all defined artifacts of that specific type.
- Search for a specific artifact using the search bar.
- Click the **+ Add [Artifact]** button (for example, **+ Add Function**) to create a new artifact of that type directly.

## Toolbar

The toolbar sits at the top of the Library view and provides quick access to actions for configuring and publishing your library.

<ThemedImage
    alt="Toolbar"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/toolbar-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/toolbar-v1.0.png'),
    }}
/>

| Action | Description |
|---|---|
| **Undo** / **Redo** | Reverses or reapplies recent changes to your library artifacts. |
| **Configure** | Opens the configuration panel, equivalent to adding a configuration from the project explorer. |
| **Publish** | Builds the library and pushes it to a central repository (such as Ballerina Central), making the module available for other agentic integrations to import. Libraries are not executable, so they are published rather than run. |

## README section

The README section at the bottom of the Library view displays the contents of your library's `README.md` file. Use it to document the library's purpose, setup instructions, and usage notes so other developers know how to consume it. Click **Edit** to modify the README directly.

<ThemedImage
    alt="README"
    sources={{
        light: useBaseUrl('/img/editor/views/library-view/readme-v1.0.png'),
        dark: useBaseUrl('/img/editor/views/library-view/readme-v1.0.png'),
    }}
/>

## What's next

- [Create a library](../../develop-and-test/create-workspace/create-a-project.md) — Set up a new library package for sharing common logic across agentic integrations.
- [Integration artifacts](../../develop-and-test/develop-and-test.md) — Learn about the artifact types you can define in a library.
- [Functions](product://integrator/develop-and-test/integration-artifacts/supportive-artifacts/functions) — Encapsulate reusable logic in function artifacts for validation and transformation.
