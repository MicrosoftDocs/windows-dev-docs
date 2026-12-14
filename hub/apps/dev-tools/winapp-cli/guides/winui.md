---
title: Using WinApp CLI with WinUI
description: Create, run, debug, automate, and package WinUI 3 apps from the command line with WinApp CLI, from a new template to a signed MSIX.
ms.date: 12/14/2026
ms.topic: how-to
---

# Using WinApp CLI with WinUI

This guide shows how to use WinApp CLI across the full inner loop of a WinUI 3 app: create a project from an official template, build and launch it with package identity, debug crashes, find controls and APIs, automate the UI, and produce a signed MSIX package. Every step runs from the command line, so it works in any editor, in CI, and with AI coding agents.

WinUI project templates already include a `Package.appxmanifest`, so you don't need to run `winapp init` for a WinUI app. If you're adding package identity to an existing .NET app that doesn't use WinUI, see [Using WinApp CLI with .NET](dotnet.md) instead.

## Prerequisites

- Windows 10 version 1809 or later, or Windows 11.
- The [.NET SDK](https://dotnet.microsoft.com/download), version 8.0.100 or later, plus an SDK that supports the target framework of your app. For example, a template that targets `net10.0-windows...` requires the .NET 10 SDK, including when you choose a XAML template rather than an experimental Reactor template. WinApp CLI doesn't install toolchains, so installing the CLI doesn't satisfy your app's SDK requirement.
- WinApp CLI:

  ```powershell
  winget install Microsoft.winappcli --source winget
  ```

- [Developer Mode](/windows/advanced-settings/developer-mode), which Windows requires to register the app from your build output. Turn it on in **Settings > System > For developers**. For what this changes on your machine, see [Security](../security.md#developer-mode).

## Create a WinUI app

`winapp new` scaffolds a WinUI app from the official `Microsoft.WindowsAppSDK.WinUI.CSharp.Templates` pack. It installs or updates the template pack on demand and then calls `dotnet new` for you.

```powershell
# Pick a template and a name interactively
winapp new

# Or create a NavigationView app without prompts
winapp new --name MyApp --template winui-navview --use-defaults
```

Run `winapp new --list` to see the templates in the installed pack. The pack includes these templates:

| Template | Description |
|----------|-------------|
| `winui` | Minimal blank XAML app (default). [See screenshot](/windows/apps/dev-tools/visual-studio#winui-blank-app-packaged) |
| `winui-navview` | XAML app with a NavigationView shell. [See screenshot](/windows/apps/dev-tools/visual-studio#winui-navigation-app) |
| `winui-tabview` | XAML app with a TabView shell. [See screenshot](/windows/apps/dev-tools/visual-studio#winui-tabview-app) |
| `winui-mvvm` | XAML app that uses the MVVM pattern with CommunityToolkit.Mvvm. [See screenshot](/windows/apps/dev-tools/visual-studio#winui-mvvm-app) |
| `winui-lib` | WinUI class library |
| `winui-unittest` | Packaged MSTest project for WinUI unit tests |
| `reactor`, `reactor-mvu`, `reactor-navview`, `reactor-tabview` | Experimental. WinUI apps written in C# only, with no XAML |

> [!NOTE]
> The Reactor templates reference prerelease `Microsoft.UI.Reactor` packages. Their APIs can change or be removed in a future release.

For every option, see the [`new` command reference](../usage.md#new).

## Plan the design and accessibility checks

A project template gives you a starting UI, not a finished design. Before you add features, define the main user tasks, choose the app's visual hierarchy, and decide how you will verify the experience. Start with the [Windows design guidelines](../../../design/guidelines-overview.md), then use the following guidance:

| Design decision | Guidance |
|---|---|
| App structure and primary actions | [App silhouette](../../../design/basics/app-silhouette.md) and [Command basics](../../../design/basics/commanding-basics.md) |
| Grouping, spacing, and readable hierarchy | [Content layout and spacing](../../../design/basics/content-basics.md) and [Typography](../../../design/signature-experiences/typography.md) |
| Resizing and larger text | [Responsive design](../../../design/layout/responsive-design.md) and [Text scaling](../../../develop/input/text-scaling.md) |
| Names, keyboard navigation, contrast, and screen readers | [Accessibility checklist](../../../design/accessibility/accessibility-checklist.md) |

Record the window sizes, text and display scaling settings, themes, and UI states that you need to check. Include empty, populated, loading, and error states that apply to your app. Use control samples to implement the design, rather than treating a sample as proof that the completed app is accessible.

After you create the app, check `<TargetFramework>` in its `.csproj` file and compare it with your installed SDKs:

```powershell
dotnet --list-sdks
```

Install an SDK that supports that target framework before building. The template pack can change its target framework independently of the minimum SDK version that WinApp CLI itself supports.

## Build and run with identity

From the project folder, `winapp run` builds the project, installs the Windows App SDK runtime that matches your architecture if it's missing, registers the app with package identity, and launches it.

```powershell
cd MyApp
winapp run
```

`winapp run` accepts a project file, a solution file, a folder that contains one of them, or a folder of build output:

```powershell
# A specific project and configuration
winapp run .\MyApp.csproj -c Release --arch arm64

# A solution: WinApp CLI finds the single app project and skips libraries and tests
winapp run .\MySolution.sln

# A solution with more than one app project
winapp run .\MySolution.sln --project MyApp

# Build output that you produced yourself
winapp run .\bin\x64\Debug\net10.0-windows10.0.26100.0\win-x64
```

WinApp CLI reads the project's `WindowsPackageType` property to decide how to launch it. A packaged project runs with package identity. A project that sets `WindowsPackageType` to `None` runs as an unpackaged app without identity. To run a packaged project as unpackaged, pass the property on the command line:

```powershell
winapp run -p WindowsPackageType=None
```

Other useful options include `--clean` to remove the previous registration and the app's saved data (LocalState and settings) for a fresh first run, `--no-launch` to register without starting the app, and `--detach --json` to return the process ID and exit so that scripts and agents can keep working while the app runs. For the full list, see [Project mode (.NET SDK projects)](../usage.md#project-mode-net-sdk-projects).

### Use dotnet run instead

If you prefer `dotnet run`, use the `Microsoft.Windows.SDK.BuildTools.WinApp` NuGet package. The package hooks `dotnet run` so that it calls `winapp run` and launches the app with identity. Projects that you create with `winapp new` already reference the package, so `dotnet run` works without extra setup. For other projects, add the package first:

```powershell
dotnet add package Microsoft.Windows.SDK.BuildTools.WinApp --prerelease
dotnet run
```

You can pass `winapp run` options as `WinAppRun*` MSBuild properties, for example `dotnet run -p:WinAppRunDebugOutput=true`. To turn off the integration, set `EnableWinAppRunSupport` to `false` in the project file. For details, see [dotnet run support](https://github.com/microsoft/WinAppCli/blob/main/docs/dotnet-run-support.md).

## Debug crashes

Add `--debug-output` to capture `OutputDebugString` messages and first-chance exceptions while the app runs. When a WinUI app fails with a stowed exception, WinApp CLI analyzes the crash dump and prints the original error and call stack instead of a generic failure code.

```powershell
winapp run --debug-output
```

Add `--symbols` to download symbols for full native function names. Because `--debug-output` attaches WinApp CLI as the debugger, you can't attach Visual Studio or another debugger to the same process. To debug with your IDE instead, see [Debugging with WinApp CLI](../debugging.md). For details about the stowed-exception analysis, see [WinUI stowed-exception triage](../debugging.md#winui-stowed-exception-triage).

## Inspect XAML with WinUI DevTools

WinApp CLI 0.8 adds WinUI DevTools in **experimental preview**. Use it to inspect a running app's visual tree, properties, bindings, and layout. The DevTools window requires Windows App SDK 1.7 or later.

For supported C# and C++ WinUI projects, `winapp run .` starts the DevTools toolbar by default. Select **Select element** on the toolbar, then select a control in your app to inspect it. **Just my XAML** filters out framework and control-template elements. Source file and line information appears when DevTools can confirm a match in your project.

To inspect from another terminal, launch the app with `winapp run . --detach`, then run:

```powershell
winapp devtools inspect
winapp devtools search Save
```

Copy a selector from the results before using commands such as `get-property`, `get-source`, or `set-property`. Add `-a <pid>` when more than one app has DevTools. Add `--json` for structured output.

> [!IMPORTANT]
> Live property overrides don't edit your source files and reset when the app restarts. Setting a bound property can replace its binding for that run and can also change the app's data model; restoring the binding doesn't undo model changes. If the app persists the changed data, its effects can survive a restart. Edit your XAML and rebuild to keep a UI change in source.

To leave a request for a coding agent, select **Comments** on the toolbar, select an element, and save a comment. From the project directory, run `winapp devtools comments list` to read saved comments, even after the app closes. The agent should confirm the source location, edit the source, and verify the result before resolving the comment.

DevTools doesn't start automatically in CI, in Windows Sandbox, when profiling, or when you run a build-output folder rather than a project. To disable it for a local project run, use `winapp run . --devtools off`. For other launch conditions and inspection commands, see the [DevTools guide](https://github.com/microsoft/WinAppCli/blob/main/docs/guides/devtools.md).

DevTools inspects the WinUI XAML tree. It complements, rather than replaces, the UI Automation commands in [Automate and verify the UI](#automate-and-verify-the-ui).

## Measure WinUI performance

WinApp CLI 0.8 can record local WinUI 3 activity through Event Tracing for Windows (ETW). Start a recording in an empty output directory:

> [!IMPORTANT]
> Raw traces and metadata can contain names, source paths, URIs, resource keys, and messages. Keep captures out of source control; for the example below, add `traces/` to your project's `.gitignore` or choose an output directory outside the repository. Review the raw files before sharing them; a filtered report doesn't sanitize the capture.

```powershell
winapp run . --profile .\traces\navigation --detach
```

Exercise the navigation or scrolling scenario you want to measure. Replace `CAPTURE_ID` with the capture ID returned by `run`, then stop and analyze the recording:

```powershell
winapp perf stop CAPTURE_ID
winapp perf analyze .\traces\navigation
winapp perf analyze .\traces\navigation --view parsing
winapp perf analyze .\traces\navigation --view hotspots --min-frame-ms 16.67
```

The default recording stops after 30 seconds or when it reaches its size limit. Stop it before closing the app to preserve the final events. Profiling is local-only; don't combine `--profile` with `--on sandbox`.

By default, recording starts after launch and can miss early initialization and XAML parsing. To capture startup, close existing instances of the app, use a new empty directory, and add `--profile-mode elevated`. Approve the recorder's administrator prompt; the app itself still runs unelevated.

Check the reported startup coverage before interpreting the recording as a startup measurement. If it says `attached-to-existing; startup not recorded`, activation reused an existing process. Close that instance and record again.

> [!NOTE]
> Reports describe observed UI-thread activity, not GPU execution or displayed frame rate. Missing or lost events can produce partial results; a lack of recorded events doesn't prove that the app is fast.

For capture limits, startup coverage, and interpreting partial results, see the [WinUI performance guide](https://github.com/microsoft/WinAppCli/blob/main/docs/guides/winui-performance.md). For the broader measurement workflow, see [Improve your WinUI 3 app's performance](../../../develop/performance/index.md#improve-your-winui-3-apps-performance).

## Find controls and APIs

`winapp find-ui` searches XAML and C# samples from WinUI Gallery and the Windows Community Toolkit by intent, and returns the code for a scenario that you pick. `winapp find-api` searches the Windows and WinRT API surface that your project references, such as Windows App SDK and Windows SDK types, members, and enums.

Before selecting controls, use the [Windows LOB XAML skill's design workflow](../../../get-started/line-of-business/windows-lob-xaml-skill.md#choose-shared-guidance-and-lob-patterns) to state your app's tasks, shared design checks, and any appropriate LOB patterns. The skill is a separate project file, not a feature installed by WinApp CLI. Record which guidance the agent applies and verify the resulting UI; finding a sample or an API isn't a design review.

```powershell
# Find a control by what you want to build
winapp find-ui "tabbed layout"

# Get the XAML and C# for one of the returned scenarios
winapp find-ui --id gallery-tabview-1

# Look up an API
winapp find-api NavigationView
```

Both commands support `--json`, so AI coding agents can use them to choose controls and verify API names. For more information, see the [`find-ui`](../usage.md#find-ui) and [`find-api`](../usage.md#find-api) references.

## Automate and verify the UI

`winapp ui` drives a running app through Microsoft UI Automation. Use it to inspect the element tree, invoke controls, wait for state changes, and take screenshots. Agents can use the same commands to check their own changes.

```powershell
winapp run --detach
winapp ui inspect -a MyApp
winapp ui search Button -a MyApp
winapp ui invoke PART_PaneToggleButton -a MyApp
winapp ui screenshot -a MyApp
```

The `PART_PaneToggleButton` selector targets the menu button in the `winui-navview` template. For your own controls, copy a selector from the output of `winapp ui inspect` or `winapp ui search`.

To run the app in Windows Sandbox instead of on your desktop, add `--on sandbox` to `winapp run` and `winapp ui`. For more information, see [UI automation](../ui-automation.md) and [Sandbox execution](../sandbox-execution.md).

A passing automation sequence doesn't establish visual quality or accessibility. Review screenshots against your design decisions across the planned sizes, scaling settings, themes, and states. Pair programmatic checks with keyboard-only and Narrator testing by following [Accessibility testing](../../../design/accessibility/accessibility-testing.md). Record checks that you couldn't perform instead of treating them as passed.

## Package and sign

When you're ready to test a package locally, generate a development certificate whose publisher matches your manifest, and then build and package the project in one step:

```powershell
winapp cert generate --manifest .\Package.appxmanifest
winapp pack .\MyApp.csproj -c Release --arch x64 --cert .\devcert.pfx
```

`winapp pack` builds the project and produces a signed `.msix`. To combine builds for several architectures into one `.msixbundle`, see [Multi-architecture bundles](../usage.md#multi-architecture-bundles). The project must be packaged, so a project that sets `WindowsPackageType` to `None` can't be packed. For WinUI projects, the Windows App SDK build owns the manifest, the entry point, and resource generation, so `--manifest`, `--executable`, and `--skip-pri` aren't accepted.

The development certificate is for local testing only, and it uses a default password. Before you distribute your app, sign it with a trusted certificate, for example with [`winapp az-sign`](../usage.md#az-sign) and Azure Trusted Signing. For more information, see [Packaging a project directly](../usage.md#packaging-a-project-directly) and [Security](../security.md#the-default-password).

## Existing WinUI projects

WinApp CLI works with WinUI projects that you created in Visual Studio. Point `winapp run` at the project file, the solution file, or the folder that contains one. For `winapp pack`, pass the `.csproj`. You can keep building and debugging in Visual Studio and use WinApp CLI for scripts, CI, and agent workflows.

## WinUI with C++

`winapp run` also builds and launches C++/WinRT WinUI projects (`.vcxproj`) that you created from the Visual Studio **WinUI Blank App (Packaged)** template. It builds the project with Visual Studio's MSBuild, registers the app with package identity, and launches it:

```powershell
winapp run .\MyApp.vcxproj

# Or from the folder that contains the project
winapp run .
```

C++ projects need Visual Studio or Build Tools for Visual Studio with the **Desktop development with C++** workload and **C++ WinUI app development tools**. You can also build, package, and sign a `.vcxproj` with `winapp pack`:

```powershell
winapp pack .\MyApp.vcxproj -c Release --arch x64 --cert .\devcert.pfx
```

For packaging options, see [Packaging a project directly](../usage.md#packaging-a-project-directly). For build prerequisites and options, see [C++ projects (.vcxproj)](../usage.md#c-projects-vcxproj). For C++ apps that don't use WinUI, see [Using WinApp CLI with C++](cpp.md).

## Samples

- [`winui-app`](https://github.com/microsoft/WinAppCli/tree/main/samples/winui-app): a packaged WinUI app with controls set up for `winapp ui` automation
- [`winui-unpackaged-app`](https://github.com/microsoft/WinAppCli/tree/main/samples/winui-unpackaged-app): a WinUI app that runs without package identity
- [`winui-solution`](https://github.com/microsoft/WinAppCli/tree/main/samples/winui-solution): a multi-project solution that shows how `winapp run` picks the app project
- [`cpp-winui-app`](https://github.com/microsoft/WinAppCli/tree/main/samples/cpp-winui-app): a packaged C++/WinRT WinUI app (Visual Studio `.vcxproj` with XAML) that runs with `winapp run`

## Next steps

- [Get started with WinUI](/windows/apps/get-started/start-here)
- [WinApp CLI command reference](../usage.md)
- [Debugging with WinApp CLI](../debugging.md)
- [UI automation](../ui-automation.md)
