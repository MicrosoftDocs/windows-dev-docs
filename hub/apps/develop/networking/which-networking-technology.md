---
description: An overview of the networking technologies available for a Windows developer, with suggestions on how to choose the technologies that are right for your app.
title: Which networking technology?
ms.date: 12/15/2026
author: GrantMeStrength
ms.author: jken
ms.topic: article
keywords: windows app sdk, winui, networking
---

# Which networking technology?

An overview of the networking technologies available for a Windows developer, with suggestions on how to choose the technologies that are right for your app.

Choose an API based on your protocol, app model, and whether work must continue outside your process. Windows App SDK desktop apps aren't suspended when they leave the foreground; UWP background-execution requirements don't automatically apply to them. See [Networking basics](networking-basics.md) for capability and app-model requirements.

## Sockets

Use [Sockets](sockets.md) when you are communicating with another device and want to use your own protocol.

For C# apps, [System.Net.Sockets](/dotnet/api/system.net.sockets) provides TCP and UDP APIs that also support cross-platform .NET code. [Windows.Networking.Sockets](/uwp/api/windows.networking.sockets) provides Windows Runtime socket APIs, and [Winsock](/windows/win32/winsock/windows-sockets-start-page-2) provides native Windows socket APIs. Choose the API that fits your language, platform requirements, and existing code.

### When to use sockets

-   Use TCP or UDP when you need a protocol not already provided by a higher-level client library.

-   Choose the sockets API that best meets your needs based on experience and any existing code you might be using.

### When not to use sockets

-   Don't implement your own HTTP(S) stack using sockets. Use [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) instead.
-   If WebSockets (the [**StreamWebSocket**](/uwp/api/Windows.Networking.Sockets.StreamWebSocket) and [**MessageWebSocket**](/uwp/api/Windows.Networking.Sockets.MessageWebSocket) classes) meet your communications needs (TCP to/from a web server), consider using them rather than spend your own time and development resources implementing similar functionality with sockets.

## WebSockets

The [WebSockets](websockets.md) protocol provides full-duplex communication between a client and server over a persistent connection. Use a secure `wss://` endpoint for TLS protection. C# apps can use [System.Net.WebSockets.ClientWebSocket](/dotnet/api/system.net.websockets.clientwebsocket); Windows Runtime alternatives include [StreamWebSocket](/uwp/api/windows.networking.sockets.streamwebsocket) and [MessageWebSocket](/uwp/api/windows.networking.sockets.messagewebsocket).

### When to use WebSockets

-   When you want to send and receive data on an ongoing basis between a device and a server.

### When not to use WebSockets

-   If you are sending or receiving data infrequently, you might find it simpler to make individual HTTP requests from the device to the server, rather than establish and maintain a WebSocket connection.
-   WebSockets may not be suitable for very high-volume situations. Consider modeling your data flows and simulating your traffic through WebSockets before committing to using them in your design.

## HttpClient

Use [System.Net.Http.HttpClient](/dotnet/api/system.net.http.httpclient) for HTTP(S) requests in .NET apps. [Windows.Web.Http.HttpClient](httpclient.md) is the Windows Runtime alternative. These are different API families; don't mix their request, response, or handler types.

### When to use HttpClient

-   When using HTTP(S) to communicate with web services.
-   When uploading or downloading a small number of smaller files.
-   If WebSockets (the [**StreamWebSocket**](/uwp/api/Windows.Networking.Sockets.StreamWebSocket) and [**MessageWebSocket**](/uwp/api/Windows.Networking.Sockets.MessageWebSocket) classes) meet your communications needs (TCP to/from a web server), and the web server in question supports WebSockets, consider using them rather than spend your own time and development resources implementing similar functionality with HttpClient.
-   When you are streaming content over the network.

### When not to use HttpClient

-   If you need Windows-managed file transfer and network-cost handling outside your app process, consider [background transfers](background-transfers.md) for an AppContainer app or [BITS](/windows/win32/bits/about-bits) for a full-trust desktop app. Large file size alone doesn't prevent you from streaming a response with HttpClient.
-   HttpClient doesn't persist a request across process exit. Your app must implement any retry, resumption, or network-cost policy it needs.
-   If the remote endpoint doesn't implement HTTP(S), choose a client for its protocol rather than HttpClient.

## Background transfers

Use the [background transfer API](background-transfers.md) for file transfers managed by Windows separately from your app process. The API monitors connectivity and network cost and can pause and resume transfers as conditions change. HTTP(S) supports uploads and downloads; FTP supports downloads only.

Background Transfer requires an AppContainer app with package identity, such as a UWP app. Packaging a normal full-trust desktop app doesn't make these APIs available. For full-trust desktop apps, see [Background Intelligent Transfer Service (BITS)](/windows/win32/bits/about-bits).

Background Transfer supports completion groups for post-processing through a registered background task. Transfer persistence depends on the operation and HTTP method; don't assume that every upload survives app termination. Your app must enumerate and attach to persisted transfers on startup.

### When to use background transfers

-   Use background transfers for large files that benefit from system-managed transfer policies. Don't exceed 200 combined upload and download operations at a time.
-   Use background transfers with background transfer completion groups when you want to post-process file transfers with a background task.
-   Use background transfers if you want to be able to resume a transfer in progress after a network interruption.
-   Use background transfers if you want to be able to change transfer behavior based on network conditions like being on a metered data plan.

### When not to use background transfers

-   If your app runs without package identity or outside an AppContainer, use another API such as HttpClient or, for system-managed desktop file transfers, BITS.
-   If you are transferring a small number of small files, and you don't need to do any post-processing when the transfer is complete, consider using [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) PUT or POST methods.
-   If you want to stream data and use it locally as it arrives, use [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient).

## Additional network-related technologies

### Connection quality

The APIs in the [**Windows.Networking.Connectivity**](/uwp/api/Windows.Networking.Connectivity) namespace enable you to access network connectivity, cost, and usage information. Use the [**ConnectionProfile**](/uwp/api/Windows.Networking.Connectivity.ConnectionProfile) class to determine current network state and cost.

### DNS Service Discovery

Use [Windows.Networking.ServiceDiscovery.Dnssd](/uwp/api/windows.networking.servicediscovery.dnssd) for DNS Service Discovery (DNS-SD) registration and [Windows.Devices.Enumeration](/uwp/api/windows.devices.enumeration) for Windows Runtime service discovery. [DnssdServiceWatcher](/uwp/api/windows.networking.servicediscovery.dnssd.dnssdservicewatcher) isn't supported. Native desktop apps can also use [DnsServiceRegister](/windows/win32/api/windns/nf-windns-dnsserviceregister) and [DnsServiceBrowse](/windows/win32/api/windns/nf-windns-dnsservicebrowse).

### Communicating over Bluetooth

Among other things, the [**Windows.Devices.Bluetooth**](/uwp/api/Windows.Devices.Bluetooth) API enables you to use Bluetooth to connect to other devices and transfer data. For more information, see [Send or receive files with RFCOMM](../devices-sensors/send-or-receive-files-with-rfcomm.md).

### Push notifications (WNS)

For desktop apps, see [Push notifications in the Windows App SDK](../notifications/push-notifications/index.md), including its registration and packaging requirements. UWP apps use [Windows.Networking.PushNotifications](/uwp/api/windows.networking.pushnotifications) with Windows Push Notification Services (WNS). Push delivery isn't the same as maintaining a live socket connection.

### Near field communications

The [**Windows.Networking.Proximity**](/uwp/api/Windows.Networking.Proximity) API enables you to use near-field communications for apps that use proximity or tap with devices to enable easy data transfer. For more information about using this API, see [Proximity and tapping](/previous-versions/windows/apps/hh465221(v=win.10)).

### RSS/Atom feeds

The [**Windows.Web.Syndication**](/uwp/api/Windows.Web.Syndication) API enables you to manage syndication feeds using RSS and Atom formats. For more information about using this API, see [RSS/Atom feeds](web-feeds.md).

### Wi-Fi enumeration and connection control

The [**Windows.Devices.WiFi**](/uwp/api/Windows.Devices.WiFi) API enables you to enumerate Wi-Fi adapters, scan for available Wi-Fi networks, and connect an adapter to a network.

### Radio control

The [**Windows.Devices.Radios**](/uwp/api/Windows.Devices.Radios) API allows you to find and control radios on the local device, including Wi-Fi and Bluetooth.

### Wi-Fi Direct

The [**Windows.Devices.WiFiDirect**](/uwp/api/Windows.Devices.WiFiDirect) API allows you to connect and communicate with other local devices using Wi-Fi Direct to create ad-hoc local wireless networks.

### Wi-Fi Direct services

The [**Windows.Devices.WiFiDirect.Services**](/uwp/api/Windows.Devices.WiFiDirect.Services) API enables you to provide Wi-Fi Direct services and connect to them. Wi-Fi Direct Services are the way that one device on a Wi-Fi direct ad-hoc network (a Service Advertiser) offers capabilities to another device (a Service Seeker) over a Wi-Fi Direct connection.

### Mobile operators

Mobile broadband management and app-directed SMS APIs serve specialized operator, device-manufacturer, and privileged-app scenarios. Their availability in API metadata doesn't mean that a general-purpose desktop app can use them. Check the API's device, capability, and Store approval requirements.

### Network operations

The [Windows.Networking.NetworkOperators](/uwp/api/windows.networking.networkoperators) APIs support mobile broadband account management and provisioning. These APIs require the privileged access and capabilities described in their reference documentation; they aren't general networking clients.

### SMS

The [Windows.Devices.Sms](/uwp/api/windows.devices.sms) APIs support SMS on compatible mobile broadband devices, primarily for mobile operator and other privileged apps. Review the capability and device restrictions for the specific API. Don't use these APIs as a general-purpose chat framework; an internet messaging app typically communicates with its service through HTTP(S) or WebSockets.