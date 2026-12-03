---
title: Help and guidance for Windows developers
author: GrantMeStrength
ms.author: jken
description: Find Windows app development support, troubleshooting guidance, community resources, and links to current tools and SDK documentation.
ms.topic: overview
ms.date: 12/02/2026
ms.localizationpriority: medium
---

# Help and guidance for Windows developers

Whether you're just getting started or you're a professional developer troubleshooting a tricky issue, you're not alone. Connect with the Windows developer community, access expert resources, and find solutions to help you build great apps.

:::image type="content" source="images/developer-at-work.png" alt-text="Developer drinking coffee while reviewing code on dual monitors.":::

## Quick guide

Use this table to find the right resource for your scenario:

| If you need to... | Go here |
|---|---|
| Start building a WinUI 3 app | [Getting started with WinUI](../get-started/index.yml) |
| See controls, patterns, and code samples | [WinUI 3 Gallery](https://apps.microsoft.com/detail/winui-3-gallery/9P3JFPWWDZRC) |
| Browse working code samples | [Windows App SDK samples on GitHub](https://github.com/microsoft/WindowsAppSDK-Samples) |
| Check what's new or changed | [Windows App SDK stable channel release notes](/windows/apps/windows-app-sdk/stable-channel) |
| Package, sign, or distribute your app | [Windows App Development CLI (winapp CLI)](https://github.com/microsoft/WinAppCli) |
| Report a bug in the Windows App SDK | [Windows App SDK issues on GitHub](https://github.com/microsoft/windowsappsdk/issues) |
| Report a bug in WinUI | [WinUI issues on GitHub](https://github.com/microsoft/microsoft-ui-xaml/issues) |
| Ask a technical question | [Microsoft Q&A](/answers/questions/) or [Stack Overflow](https://stackoverflow.com/questions/tagged/windows-app-sdk) |
| Publish an app to the Microsoft Store | [Create a developer account](https://storedeveloper.microsoft.com/) |
| Report app certification failures | [Report app certification issues](mailto:reportapp@microsoft.com) |

## Getting started

New to Windows app development? These resources help you go from zero to a running app:

- **[Create your first WinUI app](../get-started/start-here.md)** - Set up your development environment and create your first app
- **[WinUI 3 Gallery](https://apps.microsoft.com/detail/winui-3-gallery/9P3JFPWWDZRC)** - Explore WinUI 3 controls, design patterns, and code samples in an interactive app
- **[Windows App SDK samples](https://github.com/microsoft/WindowsAppSDK-Samples)** - Browse working code examples covering common scenarios
- **[Create a WinUI project from the command line](https://devblogs.microsoft.com/ifdef-windows/introducing-dotnet-new-templates-for-winui/)** - Use `dotnet new` templates to scaffold a WinUI app without Visual Studio

## Developer tools

These tools help you build, package, and ship Windows apps from any editor or framework:

- **[Windows App Development CLI (winapp CLI)](https://github.com/microsoft/WinAppCli)** *(open-source, preview)* - Package, sign, and manage Windows apps from the command line. Works with WinUI, WPF, Electron, Rust, Flutter, and more. Read the [announcement blog post](https://blogs.windows.com/windowsdeveloper/2026/01/22/announcing-winapp-the-windows-app-development-cli/).
- **[WinApp VS Code extension](https://devblogs.microsoft.com/ifdef-windows/announcing-the-winapp-vs-code-extension-run-debug-and-package-windows-apps-in-vs-code/)** *(preview)* - Run, debug, and package Windows apps directly in VS Code.
- **[WinUI agent plugin for GitHub Copilot and Claude Code](https://devblogs.microsoft.com/ifdef-windows/build-native-windows-apps-with-ai-agents-for-winui-and-windows-app-sdk/)** *(open-source, preview)* - AI-assisted scaffolding, building, and iteration for WinUI apps.
- **[AI Dev Gallery](https://github.com/microsoft/ai-dev-gallery)** *(open-source)* - Interactive samples for on-device AI on Windows, including Windows AI APIs.

## Debugging with GitHub Copilot

GitHub Copilot can help you diagnose and fix bugs in your Windows apps. Whether you're hitting a XAML binding failure, an unexpected crash, or confusing API behavior, try asking Copilot directly in Visual Studio or VS Code. Here are some sample prompts to get you started:

| Scenario | Sample prompt |
|---|---|
| XAML data binding not updating | *"My `x:Bind` property isn't updating the UI when the value changes. The property is in my ViewModel. What am I missing?"* |
| App crashes on launch | *"My WinUI 3 app throws an unhandled exception during startup. Here's the stack trace — what's the likely cause?"* |
| Async/await deadlock | *"My UI freezes when I call an async method. How do I avoid blocking the dispatcher thread in a WinUI app?"* |
| Packaging or deployment error | *"I'm getting error 0x80073CFD when deploying my MSIX package. What does this mean and how do I fix it?"* |
| API returning unexpected results | *"The `StorageFolder.GetFilesAsync` call returns an empty list even though the folder has files. What permissions or capabilities might I be missing?"* |
| Memory leak investigation | *"My app's memory usage keeps growing. How do I find which objects aren't being garbage collected in a WinUI 3 app?"* |

> [!TIP]
> For best results, paste relevant code snippets or error messages along with your prompt. Copilot works best when it has specific context about your problem.

To learn more about using AI-assisted development tools with Windows apps, see [Build native Windows apps with AI agents](https://devblogs.microsoft.com/ifdef-windows/build-native-windows-apps-with-ai-agents-for-winui-and-windows-app-sdk/).

## Documentation and reference

Official documentation, API references, and release notes for experienced developers:

- **[Windows App SDK documentation](/windows/apps/windows-app-sdk/)** - Comprehensive SDK docs covering APIs, deployment, and packaging
- **[Windows App SDK API reference](/windows/windows-app-sdk/api/winrt/)** - WinRT API reference for the Windows App SDK
- **[Windows App SDK stable channel release notes](/windows/apps/windows-app-sdk/stable-channel)** - What's new, fixed, and changed in each release
- **[WinUI 3 controls and patterns](/windows/apps/design/)** - Design guidance and XAML control reference
- **[Package identity overview](/windows/apps/desktop/modernize/package-identity-overview)** - Understand packaged, packaged with external location, and unpackaged deployment options

## Community support

Connect with other Windows developers to ask questions, share knowledge, and get help:

- **[Windows App Development Discord](https://discord.gg/QNr3956t)** - Real-time chat with other Windows developers
- **[Microsoft Q&A](/answers/questions/)** - Ask technical questions and get answers from Microsoft experts and the community
- **[Windows App SDK repository](https://github.com/microsoft/windowsappsdk)** - Connect with other developers and the Windows App SDK team
- **[WinUI 3 GitHub repository](https://github.com/microsoft/microsoft-ui-xaml)** - Get help and share feedback about WinUI
- **[Stack Overflow](https://stackoverflow.com/questions/tagged/windows-app-sdk)** - Browse thousands of answered questions tagged with Windows App SDK

## Stay connected

Follow the latest news, updates, and tips from the Windows developer team.

### Social media

| Platform | Accounts |
|----------|----------|
| **Bluesky** | [Windows Developer Docs](https://bsky.app/profile/microsoftdevdocs.bsky.social) · [Microsoft Developer](https://bsky.app/profile/developer.microsoft.com) · [.NET](https://bsky.app/profile/dot.net) · [Windows Insider](https://bsky.app/profile/windowsinsider.bsky.social) |
| **LinkedIn** | [Windows Developers](https://www.linkedin.com/showcase/windows-developers) · [Microsoft Developers](https://www.linkedin.com/showcase/microsoft-developers/posts/?feedView=all) |
| **Instagram** | [@windowsdeveloper](https://www.instagram.com/windowsdeveloper/) · [@microsoftdeveloper](https://www.instagram.com/microsoftdeveloper/) · [@dotnet.developers](https://www.instagram.com/dotnet.developers/) |

### Blogs and videos

- [Windows Developer Blog](https://blogs.windows.com/windowsdeveloper/) - Official announcements and deep dives
- [#ifdef Windows Blog](https://devblogs.microsoft.com/ifdef-windows/) - Hands-on tutorials and tool announcements
- [Windows Developer YouTube](https://www.youtube.com/@WindowsDevelopers) - Video tutorials and conference sessions
- [Microsoft Developer YouTube](https://www.youtube.com/@MicrosoftDeveloper/featured) - Broader Microsoft developer content
- [.NET YouTube](https://www.youtube.com/c/dotNET/videos) - .NET tutorials and updates

## Partner Center and Store support

The Windows Program lets enrolled partners sign and publish apps and games to the Microsoft Store. Follow this guidance to get Microsoft support for issues in the Partner Center dashboard, including app management, account settings, enrollment, insights, and earnings or payouts.

### Store publishers

For app certification failures, contact the certification team. For other issues, choose the support route that matches your account and issue:

| Account and issue | Support option |
|---|---|
| App certification failures | [Report app certification issues](mailto:reportapp@microsoft.com) - Contact the certification team about specific app failures. |
| Microsoft Entra ID account with a Windows account settings, enrollment, or earnings question | [Option 1: Open a case in Partner Center](#option-1-open-a-case-in-partner-center-microsoft-entra-id-users) (recommended) |
| Microsoft account (MSA) with an app management, account settings, enrollment, insights, or earnings question | [Option 2: Open a case in Microsoft Engage Center](#option-2-open-a-case-in-microsoft-engage-center) |
| Microsoft Entra ID account with an app management or insights question | [Option 2: Open a case in Microsoft Engage Center](#option-2-open-a-case-in-microsoft-engage-center) |

#### Option 1: Open a case in Partner Center (Microsoft Entra ID users)

Partner Center routes Windows account settings, enrollment, and earnings support topics directly to the Windows Program support team.

> [!NOTE]
> For app management and insights, use [Microsoft Engage Center](#option-2-open-a-case-in-microsoft-engage-center) instead.

1. Go to [Partner Center](https://partner.microsoft.com/dashboard) and sign in with your Partner Center account that's enrolled in the Windows Program.
1. Select **AI Assistant and Support** in the upper-right corner. Under **How can I help?**, select the **Account Settings** topic, and enter **Windows enrollment** or **Windows profile**.
1. Select **Contact Support**. In **Workspace**, keep **Account Settings** for account settings questions, or change it to **Enrollment** or **Earnings** for those questions.
1. In **Problem Type**, enter **Windows** to display the available Windows topics for the selected workspace. Select the most appropriate topic:

   | Question | Topic |
   |---|---|
   | Windows developer enrollment | **Enrollment** > **Developer Enrollment** > **Enroll as a Developer for Windows (Apps and Games)** |
   | Windows users and roles | **Account Settings** > **User and role management**, then search for Windows topics |
   | Windows profile | **Account Settings** > **Windows profile** |
   | Developer earnings or payouts | **Earnings** > **Earnings (Developer)**, then search for Windows topics |
   | Vetting | **Account Settings** > **Account verification** or **Identity verification**. These topics route directly to the vetting support team. |

1. Select **Review Solutions** to check the available self-service guidance, which is updated with common scenarios. If the solutions don't resolve your issue, select **Create support request**.
1. In **Problem Details**, describe the issue in as much detail as possible. Use **Upload files** to add screenshots or other files that help support understand the issue, then complete **Contact Info**.
1. Review the request and select **Submit request**.

> [!NOTE]
> Work is in progress to expand Partner Center AI assistant to include Windows Microsoft Learn documentation. The estimated timeframe is by the end of January 2027.

#### Option 2: Open a case in Microsoft Engage Center

Microsoft Engage Center is the fastest path to the Windows Program support team for Windows app management. Use this option if you sign in with a Microsoft account (MSA). Microsoft Entra ID users must also use this option for app management and insights.

> [!IMPORTANT]
> You must sign in with an account that's enrolled in the Windows Program to submit a support request. If you use a different account, you can't select the correct routing choices when creating the case. There is no public option to submit a support request without signing in.

1. Open the Windows Program support creation form for your account type: [Microsoft account (MSA)](https://aka.ms/DevCenterSupportMSA) or [Microsoft Entra ID](https://aka.ms/DevCenterSupport).
1. Sign in with your Partner Center account that's enrolled in the Windows Program.
1. Select the following values:

   | Field | Value |
   |---|---|
   | **Product** | **Windows Apps & Games** |
   | **Problem Type** | Select the appropriate topic: **App management**, **Account Settings**, **Enrollment**, **Insights**, or **Earnings**. |
   | **Problem Subtype** | Select the appropriate subtopic. |

1. Complete the form and submit the case. The contacts you specify receive a confirmation email with a support request number.

### Enterprise support

For organizations with support contracts:

- **[Create a support incident](https://support.microsoft.com/supportforbusiness/productselection)** - *(requires Microsoft support contract)*

### Application compatibility

If your app isn't working correctly on Windows or you need help modernizing an existing application:

- **[App Assure](https://aka.ms/desktopappassure)** - Free Microsoft engineering support to help your apps work on Windows 10, Windows 11, and Microsoft Edge
