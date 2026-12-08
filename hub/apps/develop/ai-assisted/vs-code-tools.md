---
title: "VS Code tools for Windows development"
description: Use WinApp XAML IntelliSense, project debugging, and the Microsoft Learn MCP Server to develop Windows apps in Visual Studio Code.
ms.topic: overview
ms.date: 12/08/2026
ms.author: jken
author: GrantMeStrength
---

# VS Code tools for Windows development

Two VS Code tools round out the AI-assisted Windows development workflow: the **WinApp extension** brings the Windows App Development CLI into the editor, and the **Microsoft Learn MCP Server** gives your AI agent live access to current Windows documentation.

## WinApp VS Code extension

The WinApp extension brings the [Windows App Development CLI](../../dev-tools/winapp-cli/index.md) into VS Code. Version 0.4 adds WinUI app creation, project-based build and run, and experimental XAML IntelliSense.

> [!NOTE]
> The extension is in public preview, and WinUI XAML IntelliSense is an experimental preview. Features and commands may change. [File feedback](https://github.com/microsoft/WinAppVSCE/issues).

### Install

```powershell
code --install-extension microsoft-winappcli.winapp
```

Or search **WinApp** in the Extensions panel (**Ctrl+Shift+X**). The extension bundles WinApp CLI, so you don't need a separate CLI installation.

Use Windows 10 or later and VS Code 1.109.0 or later. **Create WinUI App** requires the .NET SDK 8.0.100 or later; building the app also requires the SDK targeted by the chosen template. Full project-aware C# WinUI XAML IntelliSense requires the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and Windows x64 or ARM64.

Enable Developer Mode before running the default packaged app. See the [WinUI CLI prerequisites](../../dev-tools/winapp-cli/guides/winui.md#prerequisites) for setup and toolchain requirements. For debugging, install the debugger extension for your app's language, such as C# or C/C++.

### Edit WinUI XAML

Open the folder containing your C# WinUI 3 project, then open a `.xaml` file. In a trusted workspace, the language service starts automatically and loads SDK types, package types, and your own types in stages. Check the status bar for loading progress or missing prerequisites.

Project-aware features include control, property, event, and resource-key completion; hover information; and semantic diagnostics such as invalid `x:Bind` paths. Press **Ctrl+.** for available fixes. Use **F12** or **Ctrl+Click** to navigate to C# event handlers and `x:Bind` members, or to XAML names and resource declarations. For framework and NuGet types available only as compiled metadata, use hover instead of Go to Definition.

> [!NOTE]
> C++/WinRT projects have formatting, folding, outline, automatic closing tags, document links, and syntax diagnostics, but not full project-aware XAML IntelliSense in this release. Track full C++ support in [WinAppVSCE issue #222](https://github.com/microsoft/WinAppVSCE/issues/222).

Use `winapp.xaml.intelliSense.enable` to turn the language service on or off. Set `winapp.xaml.diagnostics.level` to `all`, `errorsOnly`, or `off` to filter diagnostics without disabling completion.

For IntelliSense in `.xaml.cs` code-behind, install [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) and open the folder containing your `.csproj`. Restore and build the project once for its target architecture so the WinUI XAML compiler generates the partial classes containing `InitializeComponent` and `x:Name` fields, then run **Developer: Reload Window**.

### Command Palette commands

All commands are available via **Ctrl+Shift+P → WinApp**:

| Command | What it does |
|---------|-------------|
| **WinApp: Create WinUI App** | Create an app from an official Windows App SDK template, even with no folder open |
| **WinApp: Initialize Project** | Set up a new project with the Windows SDK and/or Windows App SDK |
| **WinApp: Run Application** | Restore, build, and run a project or solution, or launch existing build output |
| **WinApp: Run Application With Options...** | Choose configuration, architecture, and run options |
| **WinApp: Create MSIX Package** | Package existing build output as MSIX |
| **WinApp: Create Debug Identity** | Add sparse package identity to an existing executable for debugging |
| **WinApp: Unregister Package** | Remove a sideloaded development package |
| **WinApp: Generate Manifest** | Generate an `AppxManifest.xml` from a template |
| **WinApp: Add Manifest Execution Alias** | Add an execution alias to the app manifest |
| **WinApp: Update Manifest Assets** | Generate all required app icon assets from a single source image |
| **WinApp: Generate Certificate** | Create a development signing certificate |
| **WinApp: Certificate Info** | View details about a certificate file |
| **WinApp: Install Certificate** | Install a `.pfx` or `.cer` certificate (requires Administrator) |
| **WinApp: Sign File** | Sign an MSIX package, executable, or library with a certificate |
| **WinApp: Restore Packages** | Restore project packages and dependencies |
| **WinApp: Update Packages** | Update packages to the latest versions |
| **WinApp: Get WinApp Path** | Show the path to the installed WinApp CLI executable |
| **WinApp: Run SDK Tool** | Run Windows SDK tools directly |

### Workflow

1. Run **WinApp: Create WinUI App** from the Command Palette, choose the C# blank XAML app (`winui`) template, and select the app's name and parent folder. The extension installs the template pack on first use. Don't choose a class library or Reactor template for this workflow.
2. Open the generated project folder and edit its XAML and C# files.
3. Run **WinApp: Run Application**. Select the app project or solution to restore, build, and launch it.
4. Verify the app, then use **WinApp: Create MSIX Package** and select its build-output folder when you're ready to package it.

**Run Application** discovers runnable .NET projects and solutions first, then falls back to build-output folders. Use **Browse...** for a target that isn't listed. An already-built output folder launches without rebuilding, so rebuild it yourself before running the command.

Automatic discovery doesn't include `.vcxproj` files or native-only solutions. For C++ apps, choose a build-output folder and use the F5 folder workflow described next.

### Debug a project

To restore and build before each **F5** launch, set the WinApp debug configuration's `input` property to your project or solution. For example, save this configuration in `.vscode\launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "winapp",
      "request": "launch",
      "name": "WinApp: Launch and Attach",
      "input": "${workspaceFolder}\\MyApp.csproj"
    }
  ]
}
```

Replace `MyApp.csproj` with your project file. For persistent build configuration, architecture, and other launch options, see the [WinApp extension documentation](https://github.com/microsoft/WinAppVSCE).

> [!NOTE]
> This F5 configuration launches the app before attaching the debugger, so breakpoints in early startup code can be missed. To debug from the first instruction, use [Startup debugging with Create Debug Identity](../../dev-tools/winapp-cli/debugging.md#startup-debugging-with-create-debug-identity).

For C++/WinRT, set `input` to your app's build-output folder and `debuggerType` to `cppvsdbg`. Install the C/C++ debugger extension and the [C++ project build tools](../../dev-tools/winapp-cli/guides/winui.md#winui-with-c).

If `input` points to a build-output folder, F5 also launches it without rebuilding. Define a build task in `.vscode\tasks.json` and reference its label with `preLaunchTask` in the debug configuration to build before each debug session. `preLaunchTask` doesn't run before the **Run Application** command.

---

## Microsoft Learn MCP Server

AI models are trained on a snapshot of the web. For Windows development, that means your agent may have learned from WPF and UWP samples written years before WinUI 3 existed — and it can't tell the difference. The Microsoft Learn MCP Server fixes this by giving your agent a tool it can call to retrieve **current, authoritative documentation** at the moment it needs it.

### What is MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) is an open standard that lets AI agents call external tools and data sources during a conversation. Instead of relying entirely on training data, an MCP-connected agent can search and read live content — including Microsoft Learn — before generating a response.

### Add the Microsoft Learn MCP Server

The server is hosted by Microsoft and requires no installation or sign-in.

#### VS Code (GitHub Copilot)

Add the following to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

VS Code will prompt you to enable the server the first time you open a Copilot chat session.

#### Claude Code

Add the server to your Claude Code configuration (`~/.claude/mcp_servers.json`):

```json
{
  "microsoft-learn": {
    "type": "http",
    "url": "https://learn.microsoft.com/api/mcp"
  }
}
```

#### Other MCP clients

Any client that supports the MCP HTTP transport can connect using:

```
https://learn.microsoft.com/api/mcp
```

No API key or authentication required.

### What the server can do

Once connected, your agent can search and retrieve pages from Microsoft Learn. For Windows development, this means it can look up:

- Current WinUI 3 control APIs and usage patterns
- Windows App SDK release notes and migration guides
- `winapp` CLI command reference
- Store submission requirements and certification criteria

### Example

Without the MCP server, asking Copilot to add a file picker may produce code using the deprecated UWP `FileOpenPicker` pattern:

```csharp
// ❌ UWP pattern — may be generated without MCP context
var picker = new FileOpenPicker();
picker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
```

With the MCP server connected, the agent retrieves the current WinUI 3 guidance and generates the correct pattern:

```csharp
// ✅ WinUI 3 pattern — retrieved from current docs
var picker = new FileOpenPicker();
var hwnd = WinRT.Interop.WindowNative.GetWindowHandle(this);
WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd);
picker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
var file = await picker.PickSingleFileAsync();
```

> [!TIP]
> For deeper WinUI-specific guidance, combine the MCP server with the [WinUI agent plugin](winui-agent-plugin.md). The plugin handles coding patterns; the MCP server handles documentation retrieval.

---

## Related content

- [Quickstart: Build and publish a Windows app with AI](quickstart.md)
- [WinUI agent plugin](winui-agent-plugin.md)
- [Model Context Protocol specification](https://modelcontextprotocol.io)
- [GitHub Copilot MCP documentation](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/extend-copilot-chat-with-mcp)
