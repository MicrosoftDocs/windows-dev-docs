---
title: 'Quickstart: Sending a push notification (XAML)'
description: how to send push notifications using WNS
ms:assetid: ADA6A0B8-9085-421f-B409-86806EA6BD75
ms:mtpsurl: https://msdn.microsoft.com/en-us/library/Hh868252(v=Win.10)
ms:contentKeyID: 45725055
ms.date: 12/15/2026
ms.topic: quickstart
mtps_version: v=Win.10
dev_langs:
- csharp
---

# Quickstart: Sending a push notification (XAML)

Send a raw push notification from your backend to a Windows app through Windows Push Notification Services (WNS). The C# example uses asynchronous .NET `HttpClient` APIs and doesn't depend on XAML, WinUI, or `System.Web`.

> [!IMPORTANT]
> This code runs on your **backend**, not inside your WinUI 3 client. Keep service credentials and WNS access tokens on the backend.
>
> A Windows App SDK desktop app must first configure its identity, channel, and activation as described in [Push notifications quickstart](push-quickstart.md). Sending an HTTP request doesn't register the desktop app to receive notifications.

## Prerequisites

- A client app that has registered for push and securely uploaded its current WNS channel URI to your backend.
- A backend that authenticates clients and associates each channel with the intended user or installation. Treat the URI as an opaque value; don't reconstruct it or log its query string.
- A valid WNS access token for the app identity that created the channel.
- A currently supported .NET release for your backend. The sample uses APIs available in .NET 6 and later.

### Choose the correct authentication flow

| Client app | Backend authentication setup |
|------------|------------------------------|
| Windows App SDK desktop app, including WinUI 3 | Use the Microsoft Entra ID app registration and access-token flow in the [Windows App SDK push quickstart](push-quickstart.md#configure-your-apps-identity-in-microsoft-entra-id). Don't use the Partner Center Package SID flow. |
| UWP app | Use the Package SID and service-secret flow described in [WNS overview](wns-overview.md#authenticating-your-cloud-service). |

The authenticated POST to a channel uses the same WNS wire protocol for both models. Their identity setup and token acquisition aren't interchangeable. See [Push notifications functionality migration](../../../windows-app-sdk/migrate-to-windows-app-sdk/guides/notifications.md).

## Send a raw notification with HttpClient

Use a long-lived `HttpClient` dedicated to WNS. Disable automatic redirects on its handler, so a redirect isn't followed to another endpoint. For example, add `using System;` and `using System.Net.Http;` to your file and keep this field in your backend's sender class:

```csharp
private static readonly HttpClient WnsClient = new(
    new SocketsHttpHandler
    {
        AllowAutoRedirect = false,
        PooledConnectionLifetime = TimeSpan.FromMinutes(2)
    });
```

The two-minute connection lifetime is illustrative. Choose an interval based on your backend's expected DNS changes, so pooled connections don't retain stale addresses indefinitely. See [HttpClient DNS behavior](/dotnet/fundamentals/networking/http/httpclient-guidelines#dns-behavior).

Add the following helper to your backend project. The caller owns the client and must dispose the returned response. The helper sends once; it doesn't refresh tokens, retry requests, or assume that WNS accepted the notification.

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading;
using System.Threading.Tasks;

public static class WnsRawSender
{
    public static async Task<HttpResponseMessage> SendAsync(
        HttpClient client,
        Uri channelUri,
        string accessToken,
        byte[] payload,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(client);
        ArgumentNullException.ThrowIfNull(channelUri);
        ArgumentNullException.ThrowIfNull(payload);

        if (string.IsNullOrWhiteSpace(accessToken))
        {
            throw new ArgumentException("An access token is required.", nameof(accessToken));
        }

        if (!channelUri.IsAbsoluteUri ||
            channelUri.Scheme != Uri.UriSchemeHttps ||
            !channelUri.IsDefaultPort ||
            channelUri.UserInfo.Length != 0 ||
            channelUri.Fragment.Length != 0 ||
            !(channelUri.IdnHost.Equals("notify.windows.com", StringComparison.OrdinalIgnoreCase) ||
              channelUri.IdnHost.EndsWith(".notify.windows.com", StringComparison.OrdinalIgnoreCase)))
        {
            throw new ArgumentException("Use an HTTPS WNS channel URI.", nameof(channelUri));
        }

        if (payload.Length == 0 || payload.Length > 5000)
        {
            throw new ArgumentException("A raw payload must contain 1 to 5000 bytes.",
                nameof(payload));
        }

        using var request = new HttpRequestMessage(HttpMethod.Post, channelUri);
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
        request.Headers.Add("X-WNS-Type", "wns/raw");
        request.Content = new ByteArrayContent(payload);
        request.Content.Headers.ContentType = new MediaTypeHeaderValue("application/octet-stream");

        return await client.SendAsync(
            request, HttpCompletionOption.ResponseHeadersRead, cancellationToken);
    }
}
```

Validate channel URIs when accepting registrations on the backend as well. The host check allows `notify.windows.com` and its subdomains, not a string that merely contains that name.

For example, after obtaining `channelUri` and `accessToken` from your backend's registration and token services, send a small UTF-8 payload. Put this code inside an asynchronous backend method and pass its cancellation token:

```csharp
byte[] payload = System.Text.Encoding.UTF8.GetBytes("{\"event\":\"sync\"}");

using HttpResponseMessage response = await WnsRawSender.SendAsync(
    WnsClient, channelUri, accessToken, payload, cancellationToken);

System.Net.HttpStatusCode status = response.StatusCode;
```

`ByteArrayContent` supplies the payload length, so the request doesn't use chunked transfer encoding. The 5,000-byte limit applies to the encoded bytes, not the number of characters. Keep sensitive data out of a push payload; use a notification as a signal to retrieve current data from your authenticated service.

## Handle the response without an unbounded retry loop

An HTTP response, including an error status, is returned to the caller. Network errors and cancellation raise exceptions; handle those in your backend's request processing or job system. This example doesn't swallow them or report a failed send as successful.

| Response | Backend action |
|----------|----------------|
| `200 OK` | WNS accepted the notification. This isn't confirmation that the app received or processed it. |
| `400 Bad Request` or `413 Request Entity Too Large` | Correct the headers, notification type, or payload before sending again. |
| `401 Unauthorized` | Acquire a valid token for the correct identity. If you retry, use a bounded policy; don't recursively call the sender on every `401`. |
| `403 Forbidden` | Check that the token belongs to the app identity that created the channel. Refreshing the same mismatched credentials won't resolve that mismatch. |
| `404 Not Found` | Stop sending to that channel. Remove or disable the invalid registration and accept a fresh channel URI from the client. |
| `410` with confirmed channel expiration | Stop sending to that channel. Remove or disable the expired registration and have the client request a fresh channel URI. |
| `410` caused by a domain block | Stop further sends and investigate the WNS domain block. Preserve otherwise valid registrations; requesting new channel URIs won't clear the block. |
| `410` with an unclear cause | Pause sending and investigate WNS diagnostics before deleting registrations. The status code alone doesn't distinguish expiration from a domain block. |
| `406 Not Acceptable` or `503 Service Unavailable` | Honor `Retry-After` when supplied and apply bounded backoff. Don't retry immediately in a tight loop. |
| Redirect or another unexpected status | Inspect the failure without logging tokens or full channel URIs. Don't follow redirects or assume delivery succeeded. |

The response remains available to inspect headers such as `Retry-After` until you dispose it. See [WNS request and response headers](push-request-response-headers.md#response-codes) for the full protocol.

WNS doesn't guarantee delivery. Make synchronization safe to repeat and retrieve current server state rather than relying on every notification arriving.

## App notifications and other payload types

The helper sends **raw** notifications: `X-WNS-Type: wns/raw`, `Content-Type: application/octet-stream`, and an app-defined payload. Raw notifications don't display UI.

To send a user-visible app notification from the cloud, use `X-WNS-Type: wns/toast`, `Content-Type: text/xml`, and a valid app-notification XML payload. Don't pass XML to the raw helper and expect Windows to display it. See [App notification content](../app-notifications/app-notifications-content.md) and the [Windows App SDK push sample](https://github.com/microsoft/WindowsAppSDK-Samples/tree/main/Samples/Notifications/Push).

Windows App SDK push supports raw and app notifications, not UWP tile or badge push notifications. For a locally generated WinUI 3 notification that doesn't need a backend, use [App notifications quickstart](../app-notifications/app-notifications-quickstart.md).

## Related topics

- [Push notifications overview](index.md)
- [Push notifications quickstart](push-quickstart.md)
- [WNS request and response headers](push-request-response-headers.md)
- [Push notifications functionality migration](../../../windows-app-sdk/migrate-to-windows-app-sdk/guides/notifications.md)
