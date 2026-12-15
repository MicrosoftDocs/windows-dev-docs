---
title: Communication features for Windows apps
description: Discover communication features and APIs for Windows apps, including networking, data sharing, and interprocess communication. Learn how to implement these capabilities.
ms.topic: concept-article
ms.date: 12/15/2026
# Customer intent: As a Windows app developer, I want to learn about communication features and APIs that I can use in my Windows apps.
---

# Communication

Windows App SDK desktop apps, including WinUI 3 apps, use Windows and .NET APIs for general-purpose networking and interprocess communication (IPC). For C# apps, start with .NET APIs such as `System.Net.Http.HttpClient`, `System.Net.Sockets`, and `System.IO.Pipes`. For C++ apps, or when you need a Windows-specific feature, use APIs provided by the [Windows SDK](../../windows-sdk/index.md), such as WinHTTP, Winsock, named pipes, COM, and RPC.

Ordinary Windows App SDK desktop apps run as full-trust Win32 processes, whether they're unpackaged, packaged with MSIX, or [packaged with external location](../../desktop/modernize/grant-identity-to-nonpackaged-apps-overview.md). Full trust doesn't mean administrator privileges: access still depends on the process token, access control lists (ACLs), integrity levels, and applicable network policy.

> [!IMPORTANT]
> Package identity and AppContainer isolation are different requirements. Packaging a desktop app doesn't make it an AppContainer app. Don't apply UWP capability or loopback-exemption requirements to communication between two full-trust desktop processes merely because either app is packaged. Identify the execution context of **both processes** before choosing an IPC mechanism. See [Interprocess communication](interprocess-communication.md).

Many Windows Runtime (WinRT) networking APIs, including `Windows.Networking.Sockets` and `Windows.Web.Http`, are available to desktop apps, but support is API-specific. In particular, `Windows.Networking.BackgroundTransfer` requires an AppContainer app with package identity. A normal full-trust WinUI 3 app can't use it, even when packaged as MSIX. For alternatives, see [Background transfers](../networking/background-transfers.md). Check [WinRT API support in desktop apps](../../desktop/modernize/winrt-api-desktop-app-support.md) and each API's requirements instead of assuming that all `Windows.*` APIs have the same prerequisites.

## Choose a communication feature

| Scenario | Start here | Key requirement |
|---------|------------|-----------------|
| Send HTTP requests from a C# desktop app | [.NET HttpClient](/dotnet/fundamentals/networking/http/httpclient) | Requests run in your process; asynchronous calls don't continue after the process exits. For a WinRT alternative, see [Windows.Web.Http.HttpClient](../networking/httpclient.md). |
| Exchange data between desktop processes | [Interprocess communication](interprocess-communication.md) | Choose a mechanism and access policy for both endpoints. Named pipes are one option for local request/response communication. |
| Use TCP, UDP, or another network protocol | [Networking and web services](../networking/index.md) | Choose .NET sockets, Winsock, or a supported WinRT API for your language and scenario. |
| Let users share content with another app | [Windows Share Sheet](../windows-integration/integrate-sharesheet-overview.md) | A desktop app can send without package identity by using `IDataTransferManagerInterop`. Registering as a Share Target to receive content requires package identity. |
| Copy content through the clipboard | [Copy and paste](copy-and-paste.md) | Use the desktop-compatible API pattern described for your framework. |

## Windows OS features

The Windows SDK provides Win32, COM, and WinRT APIs. The following articles cover those APIs, sometimes in combination; they aren't all WinRT-only features.

| Article | Description |
|---------|-------------|
| [Copy and paste](copy-and-paste.md) | Learn how to implement copy and paste functionality in your WinUI, UWP, or other desktop app using the clipboard. |
| [App-to-app communication (UWP)](/windows/uwp/app-to-app/) | UWP guidance for sharing, drag and drop, and app services. Its activation and background-task examples aren't directly interchangeable with WinUI 3 code. |
| [Interprocess communication](interprocess-communication.md) | Choose between named pipes, COM, shared memory, RPC, and other mechanisms for desktop apps, with separate guidance for AppContainer endpoints. |
| [Networking and web services](../networking/index.md) | Learn about networking and web services technologies that are available to apps. |
| [Sharing named objects](sharing-named-objects.md) | Learn about named-object permissions and sharing with AppContainer apps. Package identity alone doesn't impose AppContainer named-object isolation. |
| [Networking and Internet](/windows/win32/networking) | Learn about APIs, components, and services that support your app's use of networking and the Internet. |
| [Remote Procedure Call](/windows/win32/rpc/rpc-start-page) | Learn about using Remote Procedure Call (RPC) to create distributed client/server programs. |
| [Windows Sockets 2 (Winsock)](/windows/win32/winsock/windows-sockets-start-page-2) | Learn how to use Windows Sockets 2 (Winsock) to create advanced Internet, intranet, and other network-capable apps. |

## .NET features

Managed communication APIs are available to C# WinUI 3, WPF, Windows Forms, and console apps. They don't require the Windows App SDK or package identity for ordinary full-trust desktop networking and IPC.

| Article | Description |
|---------|-------------|
| [Network programming in .NET](/dotnet/fundamentals/networking/overview) | Use modern .NET networking APIs for HTTP and other network protocols. |
| [System.Net.Sockets](/dotnet/api/system.net.sockets) | Use managed TCP and UDP sockets. |
| [System.IO.Pipes](/dotnet/api/system.io.pipes) | Use managed named and anonymous pipes for IPC. |
| [System.IO.MemoryMappedFiles](/dotnet/api/system.io.memorymappedfiles) | Use memory-mapped files, with appropriate synchronization and access control. |

If you're maintaining an app that targets .NET Framework, see [Network programming in the .NET Framework](/dotnet/framework/network-programming/). That guidance isn't the starting point for a new C# WinUI 3 app.

## Related content

[Interprocess communication](interprocess-communication.md)

[Develop Windows desktop apps](../index.yml)

[Integrate Share options in your Windows app](../windows-integration/integrate-sharesheet-overview.md)
