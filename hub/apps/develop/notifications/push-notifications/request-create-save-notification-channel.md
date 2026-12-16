---
title: How to request, create, and save a notification channel 
description: How to request, create, and save a notification channel
ms.topic: how-to
ms:assetid: 6C35026D-B162-45a6-8CCB-C2D999E95CEE
ms:mtpsurl: https://msdn.microsoft.com/library/Hh868221(v=Win.10)
ms:contentKeyID: 45725025
ms.date: 12/15/2026
mtps_version: v=Win.10
dev_langs:
- csharp
---

# How to request, create, and save a notification channel 

> [!IMPORTANT]
> The channel-creation API in this article is for UWP apps. For a WinUI 3, WPF, or WinForms app using the Windows App SDK, use `Microsoft.Windows.PushNotifications.PushNotificationManager.CreateChannelAsync` and the registration and activation steps in [Push notifications quickstart](push-quickstart.md). MSIX packaging doesn't make the UWP channel and background-task model the desktop model.
>
> The HTTPS channel-upload pattern below can be used with a channel URI from either client API. It registers that URI with your own backend; it doesn't register your app for Windows push activation.

You can open a channel Uniform Resource Identifier (URI) over which your app can receive push notifications. You can then send the channel to your server which uses it to send push notifications, and close it when you no longer need it. A channel is a unique address that represents a single user on a single device, for a specific app or secondary tile.

You should request a new channel each time that your app is launched, and update the cloud server when the URI changes. For more details, see Remarks.

> [!IMPORTANT]
> Notification channels automatically expire after 30 days.

## What you need to know

### Technologies

- Windows Runtime channel creation for UWP apps.
- .NET `HttpClient` for uploading the channel URI to your backend.

### Prerequisites

- Familiarity with push notification and Windows Push Notification Services (WNS) concepts, requirements, and operation. These are discussed in the [Windows Push Notification Services (WNS) overview](wns-overview.md).

## Instructions

### Step 1: Add namespace declarations

For the UWP channel example and the HTTP upload method, add these namespaces. `Windows.Networking.PushNotifications` is only for the UWP channel code; omit it when using a Windows App SDK channel.

``` csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Windows.Networking.PushNotifications;
```

### Step 2: Request a channel URI

Inside an asynchronous method in a UWP app, request a channel as follows. When the request completes, the returned [PushNotificationChannel](/uwp/api/Windows.Networking.PushNotifications.PushNotificationChannel) contains the URI. Let failures reach your error-handling and bounded retry logic, described in [Handling errors in channel requests](#handling-errors-in-channel-requests).

``` csharp
PushNotificationChannel channel =
    await PushNotificationChannelManager.CreatePushNotificationChannelForApplicationAsync();
```

### Step 3: Send the channel URI to your server

Send the channel URI in an HTTP POST to your own backend. This example uses a form field named `ChannelUri`; your server must implement that contract. `FormUrlEncodedContent` preserves URI query characters that would be corrupted by concatenating an unescaped URI into a form body.

> [!IMPORTANT]
> Authenticate the app's user or installation with your backend and use HTTPS. Pass a long-lived `HttpClient` configured for that backend's authentication, with automatic redirects disabled on its handler. Don't use a WNS service secret or WNS access token as the client's backend-registration credential.

Your backend must validate the submitted channel URI before accepting registration and again before sending a WNS bearer token to it. Require an absolute HTTPS URI whose hostname is exactly `notify.windows.com` or ends with `.notify.windows.com`, using a case-insensitive hostname comparison. Authentication and substring matching don't establish that a destination belongs to WNS; for example, reject `notify.windows.com.attacker.invalid`. See [WNS channel validation](wns-overview.md#requesting-a-notification-channel).

Add this method to your class. It uses C# 7.3-compatible syntax and explicit null checks for UWP .NET Native projects as well as modern .NET desktop apps. For new desktop projects, use a currently supported .NET release.

Pass `channel.Uri` for UWP, where the property is a string. Windows App SDK's [PushNotificationChannel.Uri](/windows/windows-app-sdk/api/winrt/microsoft.windows.pushnotifications.pushnotificationchannel.uri) is a `System.Uri`; pass `channel.Uri.AbsoluteUri` instead.

```csharp
public static async Task UploadChannelUriAsync(
    HttpClient client,
    Uri registrationEndpoint,
    string channelUri,
    CancellationToken cancellationToken = default)
{
    if (client == null)
    {
        throw new ArgumentNullException(nameof(client));
    }

    if (registrationEndpoint == null)
    {
        throw new ArgumentNullException(nameof(registrationEndpoint));
    }

    if (string.IsNullOrWhiteSpace(channelUri))
    {
        throw new ArgumentException("A channel URI is required.", nameof(channelUri));
    }

    if (!registrationEndpoint.IsAbsoluteUri ||
        registrationEndpoint.Scheme != Uri.UriSchemeHttps)
    {
        throw new ArgumentException("The backend endpoint must use HTTPS.",
            nameof(registrationEndpoint));
    }

    using (var request = new HttpRequestMessage(HttpMethod.Post, registrationEndpoint))
    {
        request.Content = new FormUrlEncodedContent(new[]
        {
            new KeyValuePair<string, string>("ChannelUri", channelUri)
        });

        using (HttpResponseMessage response = await client.SendAsync(
            request, HttpCompletionOption.ResponseHeadersRead, cancellationToken))
        {
            response.EnsureSuccessStatusCode();
        }
    }
}
```

The HTTP upload method is independent of the UWP channel API.

Persist the last successfully uploaded URI only after the backend acknowledges registration. On a network failure, cancellation, or unsuccessful HTTP status, keep registration pending so a later attempt can retry. Don't log the full channel URI.

## Remarks

### Requesting channels

You should request a new channel each time your app is invoked, by using the following logic:

1. Request a channel.
2. Compare the new channel with your previous channel. If the channel is the same, you don't need to take any further action. Note that this requires your app to store the channel locally each time the app successfully sends it to your service, so that you have the channel to compare against later.
3. If the channel has changed, send the new channel to your web service. Include error handling logic that always sends a new channel in the following cases:
      - Your app has never sent a channel to the web service before.
      - Your app's last attempt to send the channel to the web service was not successful.

Different calls to the [**CreatePushNotificationChannelForApplicationAsync**](/uwp/api/Windows.Networking.PushNotifications.PushNotificationChannelManager#Windows_Networking_PushNotifications_PushNotificationChannelManager_CreatePushNotificationChannelForApplicationAsync_System_String_) method do not always return a different channel. If the channel has not changed since the last call, your app should conserve effort and Internet traffic by not resending that same channel to your service. An app can have multiple valid channel URIs at the same time. Because each unique channel remains valid until it expires, there is no harm in requesting a new channel because it does not affect the expiration time of any previous channels.

By requesting a new channel each time your app is invoked, you maximize your chances of having access to a valid channel. UWP apps can use their supported background-task model to renew a channel when appropriate. Windows App SDK apps must follow the desktop registration and activation guidance in the [push quickstart](push-quickstart.md), not copy UWP background-task registration.

### Handling errors in channel requests

The call to the [**CreatePushNotificationChannelForApplicationAsync**](/uwp/api/Windows.Networking.PushNotifications.PushNotificationChannelManager#Windows_Networking_PushNotifications_PushNotificationChannelManager_CreatePushNotificationChannelForApplicationAsync_System_String_) method can fail if the Internet is not available. To handle this, add retry logic to the code shown in step 2. We recommend three attempts with a 10-second delay between each unsuccessful attempt. If all three attempts fail, your app should wait until the next time the user launches it to try again.

### Closing channels

Your app can immediately stop the delivery of notifications on all channels by calling the [**PushNotificationChannel.Close**](/uwp/api/Windows.Networking.PushNotifications.PushNotificationChannel#Windows_Networking_PushNotifications_PushNotificationChannel_Close) method. While it will not be common for your app to do so, there might be certain scenarios in which you want to stop all notification delivery to your app. For instance, if your app has the concept of user accounts and a user logs out of that app, it is reasonable to expect that the tile no longer shows that user's personal information. To successfully clear the tile of content and stop the delivery of notifications, you should do the following:

1. Stop all tile updates by calling the [**PushNotificationChannel.Close**](/uwp/api/Windows.Networking.PushNotifications.PushNotificationChannel#Windows_Networking_PushNotifications_PushNotificationChannel_Close) method on any of your notification channels that are delivering tile, toast, badge or raw notifications to a user. Calling the **Close** method ensures that no further notifications for that user can be delivered to the client.
2. Clear the contents of the tile by calling the [**TileUpdater.Clear**](/uwp/api/Windows.UI.Notifications.TileUpdater#Windows_UI_Notifications_TileUpdater_Clear) method to remove the previous user's data from the tile.
