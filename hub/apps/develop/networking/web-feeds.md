---
description: Retrieve or create the most current and popular Web content using syndicated feeds generated according to the RSS and Atom standards using features in the Windows.Web.Syndication namespace.
title: RSS/Atom feeds
ms.date: 12/15/2026
author: GrantMeStrength
ms.author: jken
ms.topic: article
keywords: windows app sdk, winui, networking
---
# RSS/Atom feeds

Use [Windows.Web.Syndication](/uwp/api/windows.web.syndication) to retrieve and parse RSS and Atom feeds in a Windows app. A feed contains entries with information such as a title, links, a summary, and publication dates. Use [Windows.Web.AtomPub](/uwp/api/windows.web.atompub) when you need the Atom Publication Protocol to create or update content on a compatible service.

These are Windows Runtime (WinRT) APIs, not XAML controls. You can use them from WinUI 3 (Windows App SDK) desktop apps as well as UWP apps. The C# example below uses asynchronous methods and returns data for your app to display; it doesn't depend on WinJS, a browser DOM, or a particular UI framework.

## Supported feed formats

Windows supports RSS 0.91 through RSS 2.0 and Atom 0.3 and 1.0. [SyndicationFeed](/uwp/api/windows.web.syndication.syndicationfeed) and [SyndicationItem](/uwp/api/windows.web.syndication.syndicationitem) expose the properties supported by each format.

Feed publishers can include extension elements and attributes. Use [SyndicationItem.ElementExtensions](/uwp/api/windows.web.syndication.syndicationitem.elementextensions) to inspect elements that don't map to a built-in syndication property.

## Prerequisites

For a C# desktop app, configure your project to [call Windows Runtime APIs](../../desktop/modernize/winrt-apis-desktop-apps.md). For an AppContainer app, such as a UWP app, declare the required network capabilities in the package manifest. A full-trust desktop app doesn't acquire AppContainer network restrictions merely because it's packaged. See [Networking basics](networking-basics.md) for the distinction.

Use an absolute HTTPS feed URI. If the service requires authentication, configure [SyndicationClient.ServerCredential](/uwp/api/windows.web.syndication.syndicationclient.servercredential), [ProxyCredential](/uwp/api/windows.web.syndication.syndicationclient.proxycredential), or the service's required headers before retrieving the feed. Don't store passwords or access tokens in source code.

## Retrieve feed entries with C#

Add these types to your project, then await `FeedReader.ReadAsync` with the feed address and a cancellation token. The method validates the URI, retrieves the feed, and returns entries with optional fields handled explicitly.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;
using Windows.Web.Syndication;

public sealed class FeedEntry
{
    public string Title { get; set; } = "";
    public Uri Link { get; set; }
    public string Content { get; set; } = "";
    public IReadOnlyList<string> Extensions { get; set; } = Array.Empty<string>();
}

public static class FeedReader
{
    public static async Task<IReadOnlyList<FeedEntry>> ReadAsync(
        string feedAddress, CancellationToken cancellationToken)
    {
        if (!Uri.TryCreate(feedAddress, UriKind.Absolute, out Uri uri) ||
            uri.Scheme != Uri.UriSchemeHttps)
        {
            throw new ArgumentException(
                "Enter an absolute HTTPS feed URI.", nameof(feedAddress));
        }

        var client = new SyndicationClient
        {
            MaxResponseBufferSize = 1024 * 1024
        };
        client.SetRequestHeader("User-Agent", "ContosoFeedReader/1.0");

        try
        {
            SyndicationFeed feed = await client.RetrieveFeedAsync(uri)
                .AsTask(cancellationToken);
            var entries = new List<FeedEntry>();

            foreach (SyndicationItem item in feed.Items)
            {
                Uri link = null;
                foreach (SyndicationLink candidate in item.Links)
                {
                    if ((string.IsNullOrEmpty(candidate.Relationship) ||
                         candidate.Relationship == "alternate") &&
                        candidate.Uri is Uri target && target.IsAbsoluteUri &&
                        (target.Scheme == Uri.UriSchemeHttps ||
                         target.Scheme == Uri.UriSchemeHttp))
                    {
                        link = target;
                        break;
                    }
                }

                var extensions = new List<string>();
                foreach (ISyndicationNode node in item.ElementExtensions)
                {
                    extensions.Add(
                        $"{node.NodeNamespace}:{node.NodeName} = {node.NodeValue}");
                }

                entries.Add(new FeedEntry
                {
                    Title = item.Title?.Text ?? "(untitled)",
                    Link = link,
                    Content = item.Content?.Text ?? item.Summary?.Text ?? "",
                    Extensions = extensions
                });
            }

            return entries;
        }
        catch (OperationCanceledException)
        {
            throw;
        }
        catch (Exception ex)
        {
            SyndicationErrorStatus status = SyndicationError.GetStatus(ex.HResult);
            Debug.WriteLine($"Feed retrieval failed: {status}; {ex.Message}");
            throw;
        }
    }
}
```

Replace the example `User-Agent` value with your app's identifier if the feed service requires one. The example accepts links with an `alternate` relationship or no relationship, as used by RSS links. Some feeds don't provide a matching link; in that case, the returned `Link` is `null`. Don't assume that a feed provides a title, summary, full content, or any particular extension.

The example limits the buffered response to 1 MiB with [MaxResponseBufferSize](/uwp/api/windows.web.syndication.syndicationclient.maxresponsebuffersize). Choose a limit appropriate for your app; responses exceeding it fail rather than being buffered without a practical bound.

## Display feed content

Bind the returned entries to your UI or copy their values into your view models. In WinUI 3, update UI-bound collections on the UI thread; use your window's `DispatcherQueue` when the caller runs on another thread.

> [!IMPORTANT]
> Feed content is untrusted remote input. The example returns content as a string and doesn't render it as HTML. Display it as text, or apply an appropriate HTML sanitization and navigation policy before showing rich content in a web view. Don't execute feed markup or open links automatically.

The sample accepts only HTTP(S) links. Validate any other URI fields you use, and obtain user consent before opening an external destination.

## Handle retrieval errors

Await the returned task and handle cancellation separately from failures. [SyndicationError.GetStatus](/uwp/api/windows.web.syndication.syndicationerror.getstatus) converts an exception's `HResult` into a [SyndicationErrorStatus](/uwp/api/windows.web.syndication.syndicationerrorstatus), such as an XML parsing failure. Keep the original exception information when reporting or diagnosing a failure.

Network failures, authentication failures, and invalid feed XML need different recovery actions. Don't retry invalid input indefinitely or assume that every HTTP page is an RSS or Atom feed.

## Related topics

* [Networking basics](networking-basics.md)
* [HttpClient](httpclient.md)
* [SyndicationClient](/uwp/api/windows.web.syndication.syndicationclient)
* [AtomPubClient](/uwp/api/windows.web.atompub.atompubclient)
