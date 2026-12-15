---
title: Build WinUI 3 apps with an evidence-based agent workflow
description: Guide coding agents through verified WinUI 3 development, from API and design choices to UI testing, packaging, and safe handoffs.
author: GrantMeStrength
ms.author: jken
ms.topic: how-to
ms.date: 12/15/2026
---

# Build WinUI 3 apps with an evidence-based agent workflow

Use this workflow when you ask a coding agent to build or extend a WinUI 3 app using Microsoft Learn as its source of truth. It helps you turn documentation, samples, and generated code into a working app with recorded evidence, rather than treating a successful build as completion.

Start with the [WinUI agent plugin](winui-agent-plugin.md) and its existing development, design, review, testing, and packaging skills. This article connects those stages; it doesn't replace their procedures or introduce another design system. For a first app, follow [Build and publish a Windows app with AI](quickstart.md).

## Define the task and its evidence

Before generating code, record the primary user tasks, supported environment, and observable acceptance criteria. Separate required behavior from optional integrations and checks you can't perform.

| Decision | Record before implementation |
|---|---|
| Project baseline | Target framework, .NET SDK, Windows App SDK package version and release channel, Windows minimum version, architecture, and packaged or unpackaged deployment |
| Feature prerequisites | Required hardware, installed models or languages, package identity, capabilities, public app-registration configuration, and permissions |
| Design | App shape, content hierarchy, initial dimensions, narrow layout, and empty, loading, error, disabled, and completed states |
| Real behavior | What proves the feature works: a file that reopens, a persisted database update, an authenticated response, or a notification observed after the process closes |
| Boundaries | Which actions need approval, including certificate trust, model downloads, microphone use, account access, and changes to Windows settings |
| Verification | Tests and artifacts for each requirement, with a way to mark a result passed, failed, blocked, or not tested |

Don't substitute a production mock for an unavailable integration. Test doubles can isolate unit tests, but label them and keep them separate from the app's production implementation. If credentials, hardware, or consent are unavailable, preserve the integration boundary and report the live behavior as unverified.

For design decisions, use the [Windows design guidelines](../../design/guidelines-overview.md) and the [shared guidance and optional LOB patterns](../../get-started/line-of-business/windows-lob-xaml-skill.md#choose-shared-guidance-and-lob-patterns). Choose the app shape for the task; a document editor, media utility, and inventory workbench don't all need the same navigation shell.

## Verify the API surface before coding

Restore the project before checking API availability. Use the referenced packages, not an unrelated machine SDK, a sample's package version, or an API name recalled from training data.

With WinApp CLI 0.8 or later, find a control sample and inspect the API in the specific restored app:

```powershell
winapp find-ui "TextBox"
winapp find-api members Microsoft.UI.Xaml.Controls.TextBox --filter undo --project-dir .\MyApp --json
```

Retrieve the sample scenario returned by `find-ui` before adapting it. Check constructors, methods, properties, and enums that the implementation needs; record the selected project and package version with the result. See [Find controls and APIs](../../dev-tools/winapp-cli/guides/winui.md#find-controls-and-apis).

Read the current feature guide as well as the reference. Metadata can confirm that a member exists, but it doesn't establish supported hardware, model availability, permission requirements, or release-channel restrictions. For an optional AI feature, check readiness and obtain any required download consent instead of assuming that restoring its NuGet package installs its model.

Keep framework distinctions precise. WinUI uses `Microsoft.UI.Xaml`, not `Windows.UI.Xaml`; that doesn't mean every `Windows.UI.*` API must be replaced. For example, [scheduled app notifications](../notifications/app-notifications/app-notifications-scheduled.md) use the documented combination of app-notification payload building and Windows notification scheduling.

## Complete one working scenario first

Implement a small vertical slice before expanding the app. For example, open one real document, edit it, save it, and reopen the saved file before adding multiwindow recovery or batch operations. This separates platform-integration failures from later layout and state-management failures.

Build and run with the project's intended identity using the [WinUI development workflow](../../dev-tools/winapp-cli/guides/winui.md#build-and-run-with-identity). Respect each API's threading and lifetime requirements: don't block the UI while waiting for asynchronous work, or move a UI-thread-only API to a worker thread indiscriminately.

For multiple windows, track each window and use the owning window's `WindowId` or `XamlRoot` for pickers and dialogs. A single global main-window reference isn't sufficient for window-specific operations. See [Show multiple windows](../ui/multiple-windows.md) and [Open files and folders with pickers](../files/using-file-folder-pickers.md).

Add focused tests for the behavior you introduce, including persistence, validation, cancellation, external changes, and partial failures where relevant. Don't interpret a fake HTTP response, simulated clock, or injected notification adapter as verification of its live counterpart.

## Verify behavior and design separately

Run the analyzer and code review, then use [AI-assisted testing](testing.md) for a bounded runtime check. Choose the execution target before launching the app and preserve that target with its process ID. On a shared desktop, obtain permission for focus-changing tests; don't change Windows features or settings just to make a test pass.

| Evidence | What it establishes | What it doesn't establish |
|---|---|---|
| Build and static analysis | The selected source compiles and checked diagnostics are resolved | Correct runtime behavior or usability |
| Focused unit tests | The tested logic handles the supplied cases | Native integration when the test uses an injected adapter |
| UI Automation inspection and invocation | The observed controls expose the inspected properties and respond to those actions | Physical keyboard operation or a screen reader experience |
| Keyboard test | The tested key sequence changes the observed state | Complete keyboard coverage |
| Captured and reviewed screenshots | The inspected layout and appearance in those states | Narrator, Contrast themes, other text scales, or human design approval |
| Native integration observation | The specific real operation completed in the tested environment | Support on every Windows version, device, account, or configuration |

Exercise narrow layouts, relevant app themes, and error states as well as the initial view. View screenshots rather than only checking that image files exist. Follow the [design-review evidence checklist](../../get-started/line-of-business/windows-lob-xaml-skill.md#record-design-review-evidence) and [accessibility testing guidance](../../design/accessibility/accessibility-testing.md); mark unavailable checks explicitly.

Record the configuration and artifact you tested. A Release JIT or ReadyToRun run isn't validation of a Native AOT publication. If publishing changes the deployment mode, verify the published result instead of relying on an earlier development run.

## Separate packaging from installation

Follow [Package and sign a WinUI app](../../dev-tools/winapp-cli/guides/winui.md#package-and-sign) using the explicit project file. Choose the runtime deployment model before distributing the artifact: [.NET and Windows App SDK self-contained deployment](../../package-and-deploy/self-contained-deploy/deploy-self-contained-apps.md) are separate settings.

Keep package creation, signing, certificate trust, installation, and Store submission as separate decisions. Producing an unsigned artifact for a signing pipeline doesn't require installing a certificate. A signed package isn't evidence that installation or execution succeeds on another machine.

Keep private signing keys, passwords, tokens, and user data out of source control and diagnostic artifacts. Confirm the production and Store restrictions of each feature; successful packaging doesn't make an experimental API production-supported. Use the [Store readiness checklist](../../publish/store-readiness-checklist.md) for submission requirements.

## Diagnose the failing layer

When a step fails, capture the smallest reproduction and inspect the relevant layer before changing the architecture.

| Symptom | Check first |
|---|---|
| A type, member, or enum value isn't found | Restored package version, release channel, namespace, and the project selected for API discovery |
| The app exits or an identity-dependent API fails | Packaged activation, manifest declarations, feature readiness, and the actual exception |
| A picker or dialog belongs to the wrong window | Current-window ownership and whether its XAML root is attached |
| Caption Close checks unsaved edits, but an app command doesn't | [AppWindow.Closing](/windows/windows-app-sdk/api/winrt/microsoft.ui.windowing.appwindow.closing) covers system-affordance closures. Route app Close commands and shortcuts through the same save-or-discard check before calling `Window.Close`, and test each entry point |
| A picked cloud-backed document is rejected as a symbolic link | A cloud placeholder can be a reparse point without being a symbolic link. Check [documented link semantics](/dotnet/api/system.io.filesysteminfo.linktarget) rather than equating every reparse point with a link |
| The UI compiles but doesn't update | Effective `x:Bind` mode, change notifications, and `TextBox.Text` update timing |
| A window is clipped or offscreen | Physical pixels versus DIPs, DPI, monitor bounds, and work-area coordinates |
| A development layout can't be registered | The reported deployment error and [layout-path guidance](../../dev-tools/winapp-cli/guides/winui.md#build-and-run-with-identity), not repeated unrelated package changes |
| Input injection fails although a UIA tree is readable | Target and interactive-desktop readiness; don't unlock the session or bypass the boundary |
| An incremental or no-build run uses unexpected output | Matching configuration, architecture, runtime identifier, deployment mode, and output path |

Distinguish a documentation defect from an agent mistake, an unsupported scenario, or an environment limitation. A missing all-in-one sample doesn't by itself prove a gap. For a documentation issue, record the affected URL and version, the relevant statement, the reproduction, and the authoritative correction.

## Hand off a reproducible result

Ask the agent to return the source location, reproducible commands, artifact paths, verification results, known limits, and any required configuration. Include a requirement-to-evidence table rather than a single statement that everything works.

You can add this instruction to an app-building request:

```text
Use current Microsoft Learn guidance and the existing WinUI skills.
Before coding, record the project versions, feature prerequisites, design
states, approval boundaries, and observable acceptance criteria.
Ground API choices in the restored project and complete one real scenario
before expanding it. Verify logic, native integration, design, and packaging
separately. For each requirement, report passed, failed, blocked, or not
tested, with its command or observation and artifact. Don't substitute a
production mock or treat a build, UIA invocation, or package signature as
proof of checks it didn't perform.
```

Keep the reusable process in this article and link to the canonical feature procedures. If you also maintain an agent skill, use it to apply these gates and record evidence rather than copying version-sensitive API instructions into another competing source.
