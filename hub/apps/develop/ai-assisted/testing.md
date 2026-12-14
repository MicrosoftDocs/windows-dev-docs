---
title: "AI-assisted testing for Windows apps"
description: Use the winui-ui-testing skill and winapp ui commands to automate UI inspection and testing of your WinUI 3 app.
ms.topic: overview
ms.date: 12/14/2026
ms.author: jken
author: GrantMeStrength
---

# AI-assisted testing for Windows apps

The `winapp ui` commands and `winui-ui-testing` skill let your AI agent inspect, interact with, and validate your app's UI automatically — describing what it sees in natural language so you can iterate without writing test harness code first.

## UI inspection commands

The `winui-ui-testing` skill is included in the `winui@awesome-copilot` plugin. If you installed the plugin during [setup](quickstart.md#prerequisites), no additional install is required.

| Command | What it does |
|---------|-------------|
| `winapp ui inspect` | Dumps the accessibility tree of the running app |
| `winapp ui screenshot` | Captures a screenshot of the app window |
| `winapp ui click <selector>` | Clicks a button or selects an item |
| `winapp ui invoke <selector>` | Invokes the default action on a control |
| `winapp ui search <text>` | Searches the element tree by name or AutomationId |
| `winapp ui set-value <selector> <value>` | Sets the value of a TextBox or ComboBox |

## Ask your agent to test the app

1. Run the app:
   ```powershell
   dotnet run
   ```
2. Ask your agent a natural-language question, such as:
   > "Look at the running app and report whether the Save button is visible and enabled when the form is empty."
3. The agent uses `winapp ui inspect` and `winapp ui screenshot` to examine the app and respond.

This workflow helps you find disabled controls and visible layout problems before writing test code. Tree inspection and screenshots alone don't establish keyboard reachability or screen reader usability.

## Write automated tests

Once you've explored the app interactively, ask your agent to generate formal tests. Use this starter prompt:

```text
Write an xUnit UI test for my WinUI 3 app that:
1. Launches the app with dotnet run
2. Verifies the main window title is "My App"
3. Clicks the button with AutomationId "SaveButton"
4. Verifies a success message appears
Use the winapp ui commands for element interaction.
```

The generated tests use `winapp ui` commands as the interaction layer, so they run without a separate UI automation framework.

## Set AutomationIds in your XAML

For `winapp ui click` to target elements reliably, set `AutomationProperties.AutomationId` in your XAML:

```xml
<Button AutomationProperties.AutomationId="SaveButton"
        Content="Save" />
<TextBox AutomationProperties.AutomationId="TitleInput" />
```

Ask your agent: *"Add AutomationId attributes to all interactive controls in this XAML."*

An `AutomationId` is a test identifier, not an accessible name. Inspect the name exposed to assistive technologies as well. Standard controls can derive that name from visible text; controls without suitable text need a label or explicit accessible name. See [Expose basic accessibility information](../../design/accessibility/basic-accessibility-information.md).

## Run tests in CI

You can run `winapp ui` commands in a GitHub Actions workflow. The tests require a graphical session; use a Windows runner with `runs-on: windows-latest`.

```yaml
name: UI tests
on: [push, pull_request]
jobs:
  ui-test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '9.0.x'
      - name: Install winapp CLI
        run: winget install --id Microsoft.WinAppCli --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
      - name: Build
        run: dotnet build
      - name: Run UI tests
        run: dotnet test --filter Category=UITest
```

> [!NOTE]
> The `winapp ui` commands interact with the live accessibility tree of a running process. Tests must launch the app as part of the test setup (or in a `TestInitialize` step) and close it in teardown.

## Combine automated and manual accessibility checks

Use `winapp ui inspect` as a first pass to review exposed names, types, states, and AutomationIds. Inspecting the tree doesn't exercise Tab navigation, control-specific keyboard interaction, focus restoration, or screen reader announcements. Invoking a control through UI Automation also doesn't prove that a keyboard user can reach and activate it.

```text
Check the running app's main user task:
1. Inspect the UI Automation tree for interactive controls and meaningful
   images without suitable accessible names.
2. Complete the task using actual keyboard input, not UI Automation
   invocation. Use Tab, Shift+Tab, control-specific arrow keys, and
   activation keys as appropriate.
3. Record the observed focus sequence, visible focus indication, task
   outcome, and focus restoration after closing dialogs or flyouts.
4. Report expected versus actual behavior and prioritize the findings.
   Mark checks that weren't performed as not tested or blocked.
   Don't infer keyboard reachability from tree inspection.
```

Use the [Accessibility checklist](../../design/accessibility/accessibility-checklist.md) to define expectations and [Accessibility testing](../../design/accessibility/accessibility-testing.md) for the automated and manual verification workflow. Include tool-based checks with Accessibility Insights for Windows and direct Narrator testing of names, roles, states, and dynamic updates. If the agent can't observe the assistive technology output, record that limitation and have a tester perform the check rather than marking it passed.

## Review visual design separately

Functional tests don't establish visual quality. Start with the [Windows design guidelines](../../design/guidelines-overview.md), then review the app against the applicable guidance:

| Area | What to review |
|---|---|
| Hierarchy and grouping | Compare typography, alignment, spacing, and primary actions with [Content layout and spacing](../../design/basics/content-basics.md). Have a person review whether the design communicates the intended tasks clearly. |
| Layout and scaling | Exercise representative narrow, default, and wide windows with [Responsive design](../../design/layout/responsive-design.md). Check [Text scaling](../input/text-scaling.md) separately from display scaling, including long labels and filenames. |
| Themes and interaction states | Review Light, Dark, and [high-contrast themes](../../design/accessibility/high-contrast-themes.md), including focus, selection, disabled, and error states. Check custom graphics as well as standard controls. |
| Data and operation states | Review empty, populated, loading, error, and canceled states that apply to the app. Check that status and essential information remain understandable without color alone. |

For each check, record the app build, settings, steps, expected result, observed result, and supporting screenshot or assistive technology observation. Keep passed, failed, not tested, and blocked outcomes distinct. Screenshots, tree inspection, and automated checks complement human review; none alone establishes that the app follows every design guideline or is fully accessible.

## Related content

- [Quickstart: Build and publish a Windows app with AI](quickstart.md)
- [WinUI agent plugin](winui-agent-plugin.md)
- [Accessibility overview for Windows apps](../accessibility.md)
- [Windows design guidelines](../../design/guidelines-overview.md)
- [Accessibility checklist](../../design/accessibility/accessibility-checklist.md)
- [Accessibility testing](../../design/accessibility/accessibility-testing.md)
