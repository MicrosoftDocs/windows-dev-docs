---
title: "Quickstart: Build and publish a Windows app with AI"
description: Build and publish a WinUI 3 app with Visual Studio Code, the WinUI Agent, .NET templates, and the Windows App Development CLI.
ms.topic: quickstart
ms.date: 12/15/2026
ms.author: jken
author: GrantMeStrength
---

# Quickstart: Build and publish a Windows app with AI

In this quickstart you go from an empty folder to a published Windows app using AI assistance throughout. No Visual Studio required.

> [!NOTE]
> Prefer working in **Visual Studio**? See [Set up GitHub Copilot for Windows development](../../how-tos/ai-setup.md). This quickstart uses VS Code and the winapp CLI.

> [!div class="checklist"]
> * Install the required tools (~5 minutes)
> * Scaffold a WinUI app from the command line
> * Use the `winui-dev` AI agent to add features
> * Package and publish to the Microsoft Store

**Time to complete:** approximately 30 minutes  
**Cost:** free (GitHub Copilot free tier is sufficient)

---

## Prerequisites

Install the following tools before you start. All are free.

**1. Visual Studio Code**

```powershell
winget install Microsoft.VisualStudioCode
```

**2. .NET SDK 10 or later**

```powershell
winget install Microsoft.DotNet.SDK.10
```

**3. Windows App Development CLI (winapp CLI)**

```powershell
winget install Microsoft.winappcli --source winget
```

**4. WinUI dotnet new templates**

```powershell
dotnet new install Microsoft.WindowsAppSDK.WinUI.CSharp.Templates
```

**5. GitHub CLI** (required for `gh copilot` commands — needs a [GitHub Copilot subscription](https://github.com/features/copilot), free tier available)

```powershell
winget install GitHub.cli
```

> [!IMPORTANT]
> Close and reopen your terminal after the install completes. The `gh` command won't be available until a new shell session picks up the updated PATH.

```powershell
gh auth login
```

**6. WinUI agent plugin for GitHub Copilot**

```powershell
gh copilot plugin install winui@awesome-copilot
```

**7. WinApp extension for VS Code**

```powershell
code --install-extension microsoft-winappcli.winapp
```

Or search **WinApp** in the Extensions panel (**Ctrl+Shift+X**). See [VS Code tools](vs-code-tools.md) for a full command reference.

**Verify your setup**

```powershell
winapp --version
```

---

## Step 1: Scaffold a new WinUI app

Create a new folder and scaffold a WinUI app with a NavigationView layout:

```powershell
mkdir MyFirstApp
cd MyFirstApp
dotnet new winui-navview
```

---

## Step 2: Run the app

Build and run the app to confirm everything is working before you start adding features:

```powershell
dotnet run
```

The app launches as a loose-layout package — no MSIX install required. You should see a WinUI 3 app with a NavigationView containing Home, About, and Settings pages:

:::image type="content" source="images/myfirstapp.png" alt-text="Screenshot of MyFirstApp running — a WinUI 3 window with a NavigationView showing Home, About, and Settings items, with the Home page selected displaying 'This is the Home page'.":::

Once it launches successfully, open the project in VS Code:

```powershell
code .
```

> [!NOTE]
> Don't press **F5** before the first successful `dotnet run`. VS Code's debugger looks for an `.exe` that doesn't exist yet. After `dotnet run` succeeds, F5 and the **Run** button in the WinApp extension panel both work normally.

---

## Step 3: Use the AI agent to add a feature

Before generating UI, define the primary tasks and design checks with the [Windows design guidelines](../../design/guidelines-overview.md). For reusable checks and optional data-heavy patterns, [add and explicitly request the Windows LOB XAML skill](../../get-started/line-of-business/windows-lob-xaml-skill.md#choose-shared-guidance-and-lob-patterns). It's a separate project skill, not bundled with the WinUI plugin; choose patterns for your tasks rather than assuming this sample's navigation shell fits every app.

In VS Code, open GitHub Copilot Chat (**Ctrl+Alt+I**), switch to **Agent mode**, and select the **winui-dev** agent. Type a request such as:

```
Add a settings page to my WinUI NavigationView app with a toggle for dark mode
```

The agent generates the code, creates any required files, and updates your navigation structure. Review the changes, then verify the result:

```powershell
dotnet run
```

Navigate to the Settings page in the running app to confirm the feature was added correctly.

For design validation beyond feature completion, [record design-review evidence](../../get-started/line-of-business/windows-lob-xaml-skill.md#record-design-review-evidence), including observed keyboard, screen reader, layout, and theme results. Mark checks you couldn't perform as not tested or blocked.

> [!TIP]
> Want to automate UI verification? See [Testing WinUI apps](testing.md) for `winapp ui` commands that inspect, search, and screenshot your app's UI tree — useful for CI pipelines.

---

## Step 4: Package the app

Build and package the app directly from its project file. The following command creates an unsigned Release x64 MSIX for Store submission or a separate signing pipeline:

```powershell
winapp package .\MyFirstApp.csproj -c Release --arch x64 --no-sign
```

Use the package path reported by the command in later steps. Creating this artifact doesn't require an elevated terminal, install the app, or add a certificate to your machine's trust stores. An unsigned package isn't ready for local installation.

For local sideload testing, follow [Package and sign a WinUI app](../../dev-tools/winapp-cli/guides/winui.md#package-and-sign). Treat development signing and certificate trust as separate decisions: signing a package doesn't require trusting its certificate, but installing a self-signed package requires trust on the intended test machine. Don't let an agent install a certificate without your approval.

Before distribution, choose and verify your [Windows App SDK and .NET runtime deployment](../../package-and-deploy/self-contained-deploy/deploy-self-contained-apps.md). Packaging alone doesn't verify runtime dependencies or successful installation on another device.

You don't need your own code-signing certificate to publish to the Microsoft Store, because the Store signs your package. Before you submit, make sure the package identity in your manifest matches your app's identity in Partner Center. Work through the [Store readiness checklist](../../publish/store-readiness-checklist.md) to catch common upload and certification problems.

---

## Step 5: Publish to the Microsoft Store

Publishing has two parts: a one-time setup in Partner Center, and then command-line submissions for updates.

1. **Set up your developer account.** Registration and verification can take several days, so [start early](../../publish/prepare-developer-account.md), ideally before you begin this quickstart.
1. **Make your first submission in Partner Center.** [Reserve your app's name](../../publish/publish-your-app/msix/reserve-your-apps-name.md), then complete the first submission of your app in [Partner Center](https://partner.microsoft.com/dashboard). See [Create an app submission](../../publish/publish-your-app/msix/create-app-submission.md). Packaged desktop apps, including WinUI 3 apps, need a privacy policy URL in the submission.
1. **Submit updates from the command line.** After your app is published, you can submit updated packages:

   ```powershell
   winapp store publish "<path-to-package.msix>" --appId <your-app-id>
   ```

> [!NOTE]
> Publishing requires a [Partner Center account](https://partner.microsoft.com/dashboard). App certification typically takes 1–3 business days.
>
> Before you use `winapp store` for updates:
>
> - `winapp store` runs the [Microsoft Store Developer CLI](../../publish/msstore-dev-cli/overview.md), which can't make your app's first submission. Complete the first submission in Partner Center.
> - Your Partner Center account must have an associated Microsoft Entra ID tenant, and you sign in to the CLI with your Microsoft Entra ID credentials, not a personal Microsoft account. See the [Microsoft Store Developer CLI prerequisites](../../publish/msstore-dev-cli/overview.md#prerequisites).
> - Updates through the CLI are currently supported for free products only.

---

## Next steps

You've built and published a Windows app using only free tools and AI assistance. Here's where to go next:

- **Go deeper on AI**: [WinUI agent plugin](winui-agent-plugin.md) — learn all 7 skills and when to use each
- **Use VS Code fully**: [VS Code tools](vs-code-tools.md) — run, debug, package, and sign without the terminal
- **Have an existing app?**: [Migrate from WPF](migrate/wpf-to-winui.md) or [migrate from UWP](migrate/uwp-to-winui.md) with AI assistance
- **Write better tests**: [AI-assisted testing](testing.md) — generate and automate UI tests
- **Understand the risks**: [Security and responsible AI](security-and-responsible-ai.md) — what to review before shipping AI-generated code
