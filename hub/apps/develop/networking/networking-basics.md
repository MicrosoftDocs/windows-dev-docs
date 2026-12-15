---
description: Learn how to enable your app for networking by adding network capability elements, providing authentication, and providing a secured connection.
title: Networking basics
ms.date: 12/15/2026
author: GrantMeStrength
ms.author: jken
ms.topic: concept-article
keywords: windows app sdk, winui, networking
---
# Networking basics

Before adding networking to a Windows app, identify its app model, choose an API for the server's protocol, and plan for authentication and connection failures. Requirements for AppContainer apps, such as UWP apps, aren't the same as those for full-trust desktop apps.

For API choices, see [Which networking technology?](which-networking-technology.md). For HTTP(S) requests in C#, [System.Net.Http.HttpClient](/dotnet/api/system.net.http.httpclient) is available in .NET; [Windows.Web.Http.HttpClient](httpclient.md) is a separate Windows Runtime API.

## Capabilities

Network capability declarations apply to AppContainer apps. A WinUI 3 (Windows App SDK) desktop app normally runs at medium integrity (full trust), even when packaged as MSIX. Packaging alone doesn't place it in an AppContainer.

- **AppContainer apps:** Declare the capabilities required for public or private network access in the package manifest.
- **Full-trust desktop apps:** Ordinary network access doesn't require the AppContainer `internetClient` capability. User permissions, Windows Firewall, and organization policy still apply.
- **Package identity:** Some individual Windows APIs require package identity or additional declarations. Check the API's requirements separately from whether the process runs in an AppContainer.

See [App capability declarations](../../package-and-deploy/app-capability-declarations.md) for the distinction and manifest syntax.

The following are common network capabilities for AppContainer apps.

| Capability | Description |
|------------|-------------|
| **internetClient** | Allows outbound access to the internet and public networks. |
| **internetClientServer** | Allows inbound and outbound access on the internet and public networks. |
| **privateNetworkClientServer** | Allows inbound and outbound access on trusted private networks, such as home or work networks. |

Other capabilities apply to specific scenarios, rather than to every network client.

| Capability | Scenario |
|------------|----------|
| **enterpriseAuthentication** | Access to enterprise resources that require Windows domain credentials from an AppContainer app. |
| **proximity** | Proximity communication with nearby devices. |
| **sharedUserCertificates** | Access to shared user certificates, such as certificates on a smart card. |

Declare only what your app needs. A capability doesn't override a denied permission, an unavailable network, or a firewall rule.

## Communicating when your app is not in the foreground

Windows App SDK desktop apps continue running when the user switches to another app. You don't need a socket broker, `ControlChannelTrigger`, or a background task to keep an ordinary network operation running in a process that's still alive. This doesn't guarantee execution during sleep or after process exit.

UWP apps have a different lifecycle. If you maintain a UWP app that must receive socket traffic while suspended, review the socket-broker and control-channel scenarios in [Network communications in the background](network-communications-in-the-background.md).

For Windows-managed file transfers outside your process, see [Background transfers](background-transfers.md) for AppContainer apps or [Background Intelligent Transfer Service (BITS)](/windows/win32/bits/about-bits) for full-trust desktop apps. For desktop execution and power considerations, see [Background execution in Windows App SDK desktop apps](../launch/background-execution.md).

### Choosing a network trigger

Choose a trigger only if your scenario requires system activation, not merely because the app's window isn't visible. The supported trigger, registration, and manifest setup depend on the app model.

For UWP socket-broker scenarios, [SocketActivityTrigger](/uwp/api/windows.applicationmodel.background.socketactivitytrigger) works with the supported Windows Runtime socket types. [ControlChannelTrigger](/uwp/api/windows.networking.sockets.controlchanneltrigger) has additional transport-specific requirements; it isn't a prerequisite for using HttpClient or WebSockets in a desktop app.

## Secured connections

Use HTTPS for web requests and `wss://` for WebSockets. Transport Layer Security (TLS) protects traffic and authenticates the server. Don't use obsolete SSL protocols or disable certificate validation to make a connection succeed.

### Creating secure socket connections

Use a higher-level HTTP or WebSocket client for those protocols. If you need a Windows Runtime TCP socket, [StreamSocket](/uwp/api/windows.networking.sockets.streamsocket) supports client-side TLS through `ConnectAsync` and `UpgradeToSslAsync`. `StreamSocketListener` doesn't provide TLS for accepted TCP connections.

#### Use ConnectAsync

The following C# method connects to a server that expects TLS immediately. The caller supplies the host and service (port), awaits the method, and disposes the returned socket after completing the application protocol.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Windows.Networking;
using Windows.Networking.Sockets;

public static async Task<StreamSocket> ConnectTlsAsync(
    string host, string service, CancellationToken cancellationToken)
{
    var socket = new StreamSocket();
    try
    {
        await socket.ConnectAsync(
            new HostName(host), service, SocketProtectionLevel.Tls12)
            .AsTask(cancellationToken);
        return socket;
    }
    catch
    {
        socket.Dispose();
        throw;
    }
}
```

`Tls12` is a [SocketProtectionLevel](/uwp/api/windows.networking.sockets.socketprotectionlevel) option, not a guarantee of a TLS 1.2 minimum: its documented negotiation set includes older TLS versions. The negotiated connection also depends on the server and Windows TLS policy. If your application requires a particular protocol minimum, enforce that policy with an API and deployment configuration that support it. Don't use the deprecated `SocketProtectionLevel.Ssl` value.

#### Use UpgradeToSslAsync

Use [UpgradeToSslAsync](/uwp/api/windows.networking.sockets.streamsocket.upgradetosslasync) only when the application protocol explicitly defines an upgrade from plaintext to TLS, such as STARTTLS. First connect with `PlainSocket`, complete the protocol's upgrade negotiation, and then await `UpgradeToSslAsync` with the server's validation hostname before sending sensitive data.

Don't send arbitrary plaintext to an HTTPS endpoint and then attempt an upgrade. HTTPS expects the TLS handshake before any HTTP request. Dispose the socket if negotiation fails; don't continue on an unprotected connection.

### Creating secure WebSocket connections

Use a `wss://` URI with [ClientWebSocket](/dotnet/api/system.net.websockets.clientwebsocket), [MessageWebSocket](/uwp/api/windows.networking.sockets.messagewebsocket), or [StreamWebSocket](/uwp/api/windows.networking.sockets.streamwebsocket). Use `ws://` only when an unencrypted connection is appropriate for the scenario.

If the server requires a WebSocket subprotocol, configure the client's supported subprotocols before connecting. A subprotocol identifies the application-level message protocol; it isn't a TLS version. See [ClientWebSocketOptions.AddSubProtocol](/dotnet/api/system.net.websockets.clientwebsocketoptions.addsubprotocol) and [MessageWebSocketControl.SupportedProtocols](/uwp/api/windows.networking.sockets.messagewebsocketcontrol.supportedprotocols).

## Authentication

Use the authentication mechanism required by the service. Transport encryption doesn't replace authentication, and authentication credentials don't replace TLS.

### Providing a client certificate with the StreamSocket class

If the server uses TLS client-certificate authentication, set [StreamSocket.Control.ClientCertificate](/uwp/api/windows.networking.sockets.streamsocketcontrol.clientcertificate) before starting the TLS handshake. Obtain the certificate through your app's certificate-selection or provisioning flow; don't hard-code private keys or certificate passwords.

### Providing authentication credentials to a web service

Configure credentials before connecting or starting a request. The APIs in this table use Windows Runtime credential types; their properties aren't interchangeable with .NET HttpClient handlers.

| API | Credential properties |
|-----|-----------------------|
| WebSockets | [MessageWebSocketControl.ServerCredential](/uwp/api/windows.networking.sockets.messagewebsocketcontrol.servercredential), [ProxyCredential](/uwp/api/windows.networking.sockets.messagewebsocketcontrol.proxycredential), [StreamWebSocketControl.ServerCredential](/uwp/api/windows.networking.sockets.streamwebsocketcontrol.servercredential), [ProxyCredential](/uwp/api/windows.networking.sockets.streamwebsocketcontrol.proxycredential) |
| Background Transfer | [BackgroundDownloader.ServerCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.servercredential), [ProxyCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.proxycredential), [BackgroundUploader.ServerCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.servercredential), [ProxyCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.proxycredential) |
| Syndication | [SyndicationClient.ServerCredential](/uwp/api/windows.web.syndication.syndicationclient.servercredential), [ProxyCredential](/uwp/api/windows.web.syndication.syndicationclient.proxycredential) |
| AtomPub | [AtomPubClient.ServerCredential](/uwp/api/windows.web.atompub.atompubclient.servercredential), [ProxyCredential](/uwp/api/windows.web.atompub.atompubclient.proxycredential) |

For bearer-token authentication, use the service's supported token flow and authorization header. Don't log secrets or include them in example source code.

## Handling network exceptions

Connections can fail during name resolution, authentication, connection establishment, or data transfer. Await asynchronous operations, handle cancellation separately, and keep enough application state to decide whether retrying is safe.

Don't retry authentication failures or invalid input indefinitely. For transient failures, apply a bounded retry policy and avoid repeating a non-idempotent request unless the service supports it.

Windows Runtime networking APIs expose failure information through an exception's `HResult`. Use the helper for the API you're calling, such as [SocketError.GetStatus](/uwp/api/windows.networking.sockets.socketerror.getstatus), [BackgroundTransferError.GetStatus](/uwp/api/windows.networking.backgroundtransfer.backgroundtransfererror.getstatus), or [SyndicationError.GetStatus](/uwp/api/windows.web.syndication.syndicationerror.getstatus). Keep the original exception information for errors that don't map to a network status.

With HTTP clients, also inspect the response status: an HTTP error response isn't the same as a transport failure. See [HttpClient](httpclient.md) for Windows Runtime examples and [Make HTTP requests with HttpClient](/dotnet/fundamentals/networking/http/httpclient) for .NET.
