---
sidebar_position: 0
title: Editor Window
description: The shared window that surrounds every view in the Choreo Integrator editor.
keywords: [choreo integrator, editor window, activity bar, editor toolbar, status bar]
slug: /editor/editor-window
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Editor Window

Every view you open in the Choreo Cloud editor renders inside the same window, with an activity bar on the far-left edge, an editor tab area with editor toolbar, and the side panels for the project explorer and deployment options. This page describes the parts of that window that stay the same across views, so the view-specific pages do not need to repeat them.

## Activity bar

The activity bar is the narrow vertical strip on the far-left edge of the editor. Each icon opens a different panel or tool, and the active icon is highlighted.

<ThemedImage
    alt="Activity bar"
    sources={{
        light: useBaseUrl('/img/editor/editor-window/activity-bar.png'),
        dark: useBaseUrl('/img/editor/editor-window/activity-bar.png'),
    }}
/>

| Name | Description |
|---|---|
| **Menu** (**≡**) | Opens the application menus: **File**, **Edit**, **Selection**, **View**, **Go**, **Run**, and **Help**. |
| **Source Control** | Opens the Git source control panel for staging, committing, and reviewing changes. |
| **Choreo Integrator** | Opens the project explorer for the current view. This is the main entry point back to your project. |
| **Explorer** | Opens the file explorer to browse the raw project files on disk, such as `.bal` source files and `.toml` configuration files. |
| **Accounts** | Shows the signed-in Choreo Integrator account and provides actions to manage extension account preferences and language model access. |
| **Manage** | Opens the editor management menu with access to the Command Palette, Profiles, Settings, Keyboard Shortcuts, Snippets, Tasks, and Themes. |

Select the **Choreo Integrator** icon at any time to return to the project explorer and the current view.

## Project explorer

The project explorer is the left sidebar that organizes the contents of your integration into a structured tree. The Choreo Cloud editor opens one integration at a time, so the tree starts with that integration's name (for example, `Quick_Start`).

<ThemedImage
    alt="Project explorer"
    sources={{
        light: useBaseUrl('/img/editor/editor-window/project-explorer.png'),
        dark: useBaseUrl('/img/editor/editor-window/project-explorer.png'),
    }}
/>

The project explorer groups the integration's artifacts into the following sections. Select an artifact name to open it in its dedicated view, or select the **+** icon next to a section to add a new one.

| Section | What it shows |
|---|---|
| **Entry Points** | HTTP services, GraphQL services, automations, and event listeners that trigger your integration. |
| **Listeners** | Protocol-specific configurations (host, port) that entry points bind to. |
| **Connections** | Configured links to external systems such as databases, HTTP APIs, and message brokers. |
| **Agents** | AI agents in your integration, with their model, tools, and memory. |
| **Types** | Custom records, enums, arrays, service classes, and unions used in your integration. |
| **Functions** | Reusable logic blocks callable from entry points or other functions. |
| **Data Mappers** | Visual transformations between source and target types. |
| **Workflows** | Durable workflows that coordinate long-running, multi-step processes. |
| **Workflow Activities** | The individual steps that workflows call, such as a call to an external system. |
| **Configurations** | Variables sourced from `Config.toml` at runtime. |

For details on each artifact type, see [Integration artifacts](../develop-and-test/integration-artifacts/integration-artifacts.md).

## Editor tab area

The editor tab area sits above the canvas and shows one tab per open editor. The active tab is highlighted, and you can close a tab with the **×** action on it.

<ThemedImage
    alt="Editor tab area"
    sources={{
        light: useBaseUrl('/img/editor/editor-window/editor-tab-bar.png'),
        dark: useBaseUrl('/img/editor/editor-window/editor-tab-bar.png'),
    }}
/>

The **Choreo Integrator** tab represents the visual designer for the current view. Other tabs, such as a Ballerina source file opened from the explorer, appear alongside it.

### Editor toolbar

The editor toolbar appears on the right side of the editor tab bar and provides quick actions for the active integration.

<ThemedImage
    alt="Editor toolbar with Save, Run, Debug, Show Source, Split editor, and More actions highlighted"
    sources={{
        light: useBaseUrl('/img/editor/editor-window/editor-toolbar.png'),
        dark: useBaseUrl('/img/editor/editor-window/editor-toolbar.png'),
    }}
/>

| Action | Description |
|---|---|
| **Save** | Saves the integration to Choreo Cloud. If the integration has more than one type of artifact, you first select the artifact type to deploy. The **Create Integration in Choreo Cloud** page then opens, where you select the Git repository for the integration. |
| **Run** | Builds and runs the integration locally, starting all services and streaming output to the terminal. |
| **Debug** | Launches the integration with the debugger attached so you can set breakpoints and inspect variables. |
| **Show Source** | Switches the editor from the visual designer to the Ballerina source for the current artifact. |
| **Split editor** | Opens the active editor in a second column so you can view two surfaces side by side. |
| **More** (**⋯**) | Reveals additional editor actions, such as reopening recently closed editors and pinning the tab. |

The toolbar is the same across every view, so the view-specific pages refer back to this section instead of repeating it.

## Status bar

The status bar runs across the bottom edge of the editor and shows the current state of your project, runtime, and tooling at a glance. Select an item to open the related panel or action.

<ThemedImage
    alt="Status bar"
    sources={{
        light: useBaseUrl('/img/editor/editor-window/status-bar.png'),
        dark: useBaseUrl('/img/editor/editor-window/status-bar.png'),
    }}
/>

| Item | Description |
|---|---|
| **Problems** (error and warning counts) | Shows the number of errors and warnings detected in the current project. Select it to open the Problems panel. |
| **Ballerina version** | Shows the Ballerina distribution version that the editor is using to build and run your integration (for example, `Ballerina 2201.14.1 (Swan Lake Update 14)`). |
| **Notifications** | Opens the notifications panel for messages from the editor and its extensions. |

## What's next

- [Integration view](views/integration-view.md) — Build and manage a single integration.
