---
sidebar_position: 0
sidebar_label: Diagnose Issues
title: Diagnose Issues
description: Fix common editor issues.
slug: /editor/editor-troubleshooting
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Diagnose Issues

Use this page when something in the WSO2 Integrator editor isn't behaving the way you expect: a feature doesn't respond, a diagram doesn't load, or an action errors out. Before you file an issue, capture verbose editor output so the team can act on the report.

If the editor shows **WSO2 Integrator cannot start** or **Your project dependencies need to be updated** after you move to Ballerina 2201.14.0, see [Moving to Ballerina 2201.14](moving-to-ballerina-2201-14.md).

## Steps : Capture verbose editor output

### 1. Enable trace logs

1. Open an integration project in WSO2 Integrator. The command is available only when a project is open.
2. Press `Cmd+Shift+P` on macOS, or `Ctrl+Shift+P` on Windows and Linux.
3. Run **WSO2 Integrator: Toggle Trace Logs**. A notification confirms that trace logs are enabled.

    <ThemedImage
        alt="Toggle Trace Logs command in the Command Palette"
        sources={{
            light: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/toggle-trace-logs-command.png'),
            dark: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/toggle-trace-logs-command.png'),
        }}
    />

4. When the editor asks you to restart, select **Restart Now**. The new settings take effect after the restart.

The command turns on debug logs, trace logs, and verbose language server output in your user settings. If the notification says that trace logs are disabled, they were already on, so run the command once more to turn them back on. After you capture the output, run the command again to turn them off.

### 2. Open the output panel

1. Press `Cmd+Shift+P` on macOS, or `Ctrl+Shift+P` on Windows and Linux.
2. Run **Output: Focus on Output View**.
3. In the channel dropdown on the right of the Output panel, select **Ballerina**.

    <ThemedImage
        alt="Select the Ballerina output channel"
        sources={{
            light: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/ballerina-output-channel-v5.1.png'),
            dark: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/ballerina-output-channel-v5.1.png'),
        }}
    />

### 3. Reproduce the issue and read the output

1. Repeat the steps that caused the unexpected behavior.
2. Scroll through the Ballerina channel and look for errors or stack traces.
3. Copy any error text you find.

## Find the version information

Include the WSO2 Integrator version details in every issue report. Select **Help** > **Version Information**, or run **Help: Version Information** from the Command Palette. The dialog shows:

- The WSO2 Integrator version and the operating system.
- The version of each runtime: Ballerina, Ballerina JRE, and ICP. A runtime marked `not installed` is missing from the installation.
- The version of each built-in WSO2 extension. An extension marked `(not running)` is disabled or failed to start, which can explain the issue.

A version marked `(updated)` differs from the version that shipped with the installer. **WSO2 Integrator** > **About WSO2 Integrator** on macOS shows only the WSO2 Integrator version and the operating system.

<ThemedImage
    alt="Version Information in the Help menu"
    sources={{
        light: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/help-menu-version-information.png'),
        dark: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/help-menu-version-information.png'),
    }}
/>

To copy the details for an issue report, select **Copy** in the **Version Information** dialog.

<ThemedImage
    alt="Version Information dialog with the Copy button"
    sources={{
        light: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/version-information-dialog.png'),
        dark: useBaseUrl('/img/editor/troubleshooting/ide-troubleshooting/version-information-dialog.png'),
    }}
/>

## Report the issue

Open a new issue in the [wso2/product-integrator](https://github.com/wso2/product-integrator/issues) repository and include:

- A short title that describes the symptom.
- The details copied from **Help** > **Version Information**.
- The exact steps you followed to reproduce the issue.
- The error text copied from the Ballerina output channel, in a fenced code block.
- A screen recording of the reproduction, if you can capture one.

If the Ballerina channel doesn't show any error, still file the issue. Include the reproduction steps and the screen recording so the team can dig deeper from there.

## What's next

- [Moving to Ballerina 2201.14](moving-to-ballerina-2201-14.md) - resolve the Ballerina version and dependency screens that appear after you move to Ballerina 2201.14.0.
- [Errors and stack traces](../../develop-and-test/troubleshooting/errors-and-stack-traces.md) - interpret the error text you captured from the Ballerina output channel.
- [Logging](../../develop-and-test/troubleshooting/logging.md) - add log statements once the editor is working again to trace what the integration does at runtime.
- [Debug Your Integration](../../develop-and-test/debugging/debugging.md) - set breakpoints and step through the integration after the editor issue is resolved.
