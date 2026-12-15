---
description: Use the background transfer API to copy files reliably over the network.
title: Background transfers
ms.date: 12/15/2026
author: GrantMeStrength
ms.author: jken
ms.topic: how-to
keywords: windows app sdk, winui, networking
---
# Background transfers

Use the [Windows.Networking.BackgroundTransfer](/uwp/api/windows.networking.backgroundtransfer) APIs for large file uploads and downloads that Windows manages separately from your app process. The system monitors connectivity and network cost and can pause and resume transfers as conditions change. HTTP and HTTPS support uploads and downloads; FTP supports downloads only. Use HTTPS when transferring sensitive data.

For small requests that are likely to complete quickly, use [HttpClient](httpclient.md) instead.

> [!NOTE]
> These Windows Runtime (WinRT) APIs require an AppContainer app with package identity, such as a UWP app. Package identity alone isn't sufficient: a normal full-trust WinUI 3 (Windows App SDK) desktop app can't use them, even when packaged as MSIX. For system-managed transfers in a full-trust desktop app, see [Background Intelligent Transfer Service (BITS)](/windows/win32/bits/about-bits). BITS has its own server and protocol requirements.

Background Transfer manages the network operation; it doesn't keep your app's progress callbacks or other code running after the process exits. Desktop apps have a different lifecycle and aren't suspended when the user switches to another app. For desktop guidance, see [Background execution in Windows App SDK desktop apps](../launch/background-execution.md).

## Prerequisites

The C# examples in this article assume an AppContainer app with package identity and access to the Windows SDK APIs. They don't depend on a particular XAML framework.

- Declare the required network capabilities in the package manifest, such as `internetClient` for public internet access. See [Networking basics](networking-basics.md).
- Pass an absolute server URI and a `StorageFile` your app can access. The upload endpoint must accept the request method and body format you use.

The examples accept files supplied by the caller, so they don't require a picker or access to the user's pictures library. For a download destination, you can create a file in `ApplicationData.Current.LocalFolder` with `CreateFileAsync` and `CreationCollisionOption.GenerateUniqueName`. Keep that `StorageFile` so you can inspect or delete it if the transfer fails or is canceled.

## How background transfers work

Configure a [BackgroundDownloader](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader) or [BackgroundUploader](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader), create an operation, and call its `StartAsync` method. Keep track of progress and await completion. For an operation started in a previous app session, call `AttachAsync` instead of starting another transfer for the same file.

> [!IMPORTANT]
> Enumerate and attach to existing downloads and uploads when your app starts. Leaving completed operations unobserved retains resources. Don't create more than 200 combined download and upload operations at a time; exceeding this limit can leave the transfer queue unusable.

Background Transfer doesn't support concurrent downloads of the same URI, even to different destination files; doing so can truncate files. Before calling the download helper, reject or serialize duplicate source URIs across both new requests and reattached operations. Coordinate this check across app instances, include paused transfers, and retain each URI until its operation finishes or is canceled. Unique destination names don't prevent duplicate-source transfers. See [BackgroundDownloader.CreateDownload remarks](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.createdownload#remarks).

Don't assume every operation continues after app termination. In particular, uploads use POST by default, and POST uploads are terminated when the app exits. PUT uploads can persist for a later app session. Choose the HTTP method your server supports, and enumerate persisted operations on the next launch. See [BackgroundUploader remarks](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader#remarks).

### Network cost and authentication

Set [BackgroundDownloader.CostPolicy](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.costpolicy) or [BackgroundUploader.CostPolicy](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.costpolicy) before creating an operation. For example, `BackgroundTransferCostPolicy.UnrestrictedOnly` lets the system wait for an unrestricted network rather than use a metered connection.

Use [Windows.Networking.Connectivity](/uwp/api/windows.networking.connectivity) to inspect connection state and cost. A cost policy isn't a guarantee of immediate execution: network availability and system policy can still delay a transfer.

For authenticated requests, Background Transfer supports server and proxy credentials, cookies, and custom HTTP headers. Configure authentication before creating the operation. See [BackgroundDownloader.ServerCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.servercredential), [BackgroundUploader.ServerCredential](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.servercredential), and [BackgroundUploader.SetRequestHeader](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.setrequestheader). Don't embed credentials in source code.

## Uploading and downloading files with C#

Add the following helper class to your project. It includes a single-file upload, a multipart upload, a download to a caller-owned file, and reattachment to existing operations. Await upload and download tasks. The reattachment methods return each operation with its own completion task, so you can handle results independently without waiting for every transfer to finish.

The upload examples use the default POST method. The single-file example sends the file as the request body; the multipart example sends named file parts. Replace the server URI at the call site with an endpoint that accepts that format. Don't switch to PUT unless your endpoint supports it.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Windows.Networking.BackgroundTransfer;
using Windows.Storage;

public static class FileTransfers
{
    public static async Task UploadFileAsync(
        Uri destination,
        StorageFile file,
        CancellationToken cancellationToken,
        IProgress<UploadOperation> progress)
    {
        cancellationToken.ThrowIfCancellationRequested();
        var uploader = new BackgroundUploader
        {
            CostPolicy = BackgroundTransferCostPolicy.Default
        };

        UploadOperation upload = uploader.CreateUpload(destination, file);
        await upload.StartAsync().AsTask(cancellationToken, progress);
        EnsureSuccessfulResponse(upload.GetResponseInformation());
    }

    public static async Task UploadFilesAsync(
        Uri destination,
        IReadOnlyList<StorageFile> files,
        CancellationToken cancellationToken,
        IProgress<UploadOperation> progress)
    {
        cancellationToken.ThrowIfCancellationRequested();
        if (files.Count == 0)
        {
            throw new ArgumentException("Select at least one file.", nameof(files));
        }

        var parts = new List<BackgroundTransferContentPart>();
        for (int i = 0; i < files.Count; i++)
        {
            var part = new BackgroundTransferContentPart($"file{i}", files[i].Name);
            part.SetFile(files[i]);
            parts.Add(part);
        }

        var uploader = new BackgroundUploader
        {
            CostPolicy = BackgroundTransferCostPolicy.Default
        };
        UploadOperation upload = await uploader.CreateUploadAsync(destination, parts);
        await upload.StartAsync().AsTask(cancellationToken, progress);
        EnsureSuccessfulResponse(upload.GetResponseInformation());
    }

    public static async Task DownloadFileAsync(
        Uri source,
        StorageFile destination,
        CancellationToken cancellationToken,
        IProgress<DownloadOperation> progress)
    {
        cancellationToken.ThrowIfCancellationRequested();
        var downloader = new BackgroundDownloader
        {
            CostPolicy = BackgroundTransferCostPolicy.Default
        };

        DownloadOperation download = downloader.CreateDownload(source, destination);
        await download.StartAsync().AsTask(cancellationToken, progress);
        EnsureSuccessfulResponse(download.GetResponseInformation());
    }

    public static async Task<IReadOnlyList<(DownloadOperation Operation, Task Completion)>>
        AttachExistingDownloadsAsync(
        CancellationToken cancellationToken,
        IProgress<DownloadOperation> progress)
    {
        var downloads = await BackgroundDownloader.GetCurrentDownloadsAsync();
        var observations = new List<(DownloadOperation Operation, Task Completion)>();

        foreach (DownloadOperation download in downloads)
        {
            observations.Add((download,
                ObserveDownloadAsync(download, cancellationToken, progress)));
        }

        return observations;
    }

    public static async Task<IReadOnlyList<(UploadOperation Operation, Task Completion)>>
        AttachExistingUploadsAsync(
        CancellationToken cancellationToken,
        IProgress<UploadOperation> progress)
    {
        var uploads = await BackgroundUploader.GetCurrentUploadsAsync();
        var observations = new List<(UploadOperation Operation, Task Completion)>();

        foreach (UploadOperation upload in uploads)
        {
            observations.Add((upload,
                ObserveUploadAsync(upload, cancellationToken, progress)));
        }

        return observations;
    }

    private static async Task ObserveDownloadAsync(
        DownloadOperation download,
        CancellationToken cancellationToken,
        IProgress<DownloadOperation> progress)
    {
        var operation = download.Progress.Status == BackgroundTransferStatus.Idle
            ? download.StartAsync()
            : download.AttachAsync();
        await operation.AsTask(cancellationToken, progress);
        EnsureSuccessfulResponse(download.GetResponseInformation());
    }

    private static async Task ObserveUploadAsync(
        UploadOperation upload,
        CancellationToken cancellationToken,
        IProgress<UploadOperation> progress)
    {
        var operation = upload.Progress.Status == BackgroundTransferStatus.Idle
            ? upload.StartAsync()
            : upload.AttachAsync();
        await operation.AsTask(cancellationToken, progress);
        EnsureSuccessfulResponse(upload.GetResponseInformation());
    }

    private static void EnsureSuccessfulResponse(ResponseInformation response)
    {
        if (response.StatusCode < 200 || response.StatusCode >= 300)
        {
            throw new InvalidOperationException(
                $"The server returned status code {response.StatusCode}.");
        }
    }
}
```

These examples use HTTP(S) endpoints and treat a 2xx response as success. A completed network operation doesn't by itself mean that the server accepted the request. Adapt response handling to your server's protocol, and validate downloaded content before using it. The download helper doesn't create a destination or delete it on failure: the caller retains its `StorageFile` and decides whether to inspect, retain, or delete partial or unsuccessful content.

### Report progress and handle errors

Create `Progress<T>` on the UI thread if you want its callback to use the current synchronization context. Otherwise, marshal UI updates through the dispatcher provided by your app's UI framework.

The following method can be called from your UI code with a destination file you've already created and retained. It accepts a cancellation token so the caller can offer a Cancel command.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;
using Windows.Networking.BackgroundTransfer;
using Windows.Storage;
using Windows.Web;

public static async Task DownloadExampleAsync(
    Uri source, StorageFile destination, CancellationToken cancellationToken)
{
    var progress = new Progress<DownloadOperation>(download =>
    {
        var current = download.Progress;
        Debug.WriteLine(
            $"{current.BytesReceived} / {current.TotalBytesToReceive} bytes; " +
            current.Status);
    });

    try
    {
        await FileTransfers.DownloadFileAsync(
            source, destination, cancellationToken, progress);
        Debug.WriteLine($"Downloaded to {destination.Path}");
    }
    catch (OperationCanceledException)
    {
        Debug.WriteLine("Download canceled.");
    }
    catch (Exception ex)
    {
        WebErrorStatus status = BackgroundTransferError.GetStatus(ex.HResult);
        Debug.WriteLine($"Download failed: {status}; {ex.Message}");
        throw;
    }
}
```

`TotalBytesToReceive` can be zero when the server hasn't supplied the content length. Don't calculate a percentage unless the total is known.

### Pause, resume, and cancel

Keep the `DownloadOperation` if you need to call [Pause](/uwp/api/windows.networking.backgroundtransfer.downloadoperation.pause) or [Resume](/uwp/api/windows.networking.backgroundtransfer.downloadoperation.resume). Check its `Progress.Status` before changing state. An upload doesn't expose these app-controlled pause and resume methods.

To cancel a transfer, cancel the `CancellationTokenSource` whose token you passed to `AsTask`. Cancellation cancels the underlying transfer, not only your wait for it. Don't use a token that's automatically canceled when your window closes if you intend to preserve the operation for a later session.

### Reattach on app startup

Call `AttachExistingDownloadsAsync` and `AttachExistingUploadsAsync` once during startup, before creating replacement operations for previously requested files. Supply progress handlers as in the preceding example. Await each enumeration method and keep the returned operation/completion-task pairs in your app state; enumeration attaches the operations but doesn't wait for their transfers to finish.

For each pair, start an asynchronous handler that awaits its `Completion` task inside its own `try`/`catch`. Handle success, cancellation, and failure independently; after a successful download, use `Operation.ResultFile` to access its destination. Don't wait for `Task.WhenAll` before reporting individual failures or showing your UI: another operation can remain paused or offline indefinitely. Observe every completion task, including ones that are already faulted, and marshal UI updates through your app's dispatcher.

The helper uses `StartAsync` only for an operation in the `Idle` state that hasn't started. For other states, it uses `AttachAsync`. Attaching doesn't resume an operation you explicitly paused; call `Resume` on an app-paused download when the user requests it.

The parameterless enumeration methods return transfers that aren't associated with a transfer group. If your app uses [BackgroundTransferGroup](/uwp/api/windows.networking.backgroundtransfer.backgroundtransfergroup), enumerate each group with [GetCurrentDownloadsForTransferGroupAsync](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader.getcurrentdownloadsfortransfergroupasync) and [GetCurrentUploadsForTransferGroupAsync](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.getcurrentuploadsfortransfergroupasync) instead.

> [!NOTE]
> Don't attach to the same operation repeatedly from different parts of your app. In particular, don't attach the primary app instance's callbacks from a background task. See [DownloadOperation.AttachAsync](/uwp/api/windows.networking.backgroundtransfer.downloadoperation.attachasync#remarks).

## Post-processing

To run code when transfers finish while your app isn't running, use a [BackgroundTransferCompletionGroup](/uwp/api/windows.networking.backgroundtransfer.backgroundtransfercompletiongroup) with a registered background task. This is separate from the progress and completion callbacks in your running app.

Create the completion group and register a task with its `Trigger`. Create the downloader or uploader with that group, create the transfers, and call `Enable` after adding all operations. In the task, inspect [BackgroundTransferCompletionGroupTriggerDetails](/uwp/api/windows.networking.backgroundtransfer.backgroundtransfercompletiongrouptriggerdetails) for completed downloads and uploads, including failures.

This requires background-task registration and the corresponding manifest setup; adding the foreground helper class doesn't configure it. See [Working with background tasks in Windows apps](../launch/create-and-register-a-background-task.md) for the applicable app model and registration requirements.

Foreground completion handlers and the background task can both run, in an unspecified order. Make post-processing safe if both paths handle the same transfer.

## Request timeouts

There are two primary connection timeout scenarios to take into consideration:

- When establishing a new connection for a transfer, the connection request is aborted if it is not established within five minutes.
- After a connection has been established, an HTTP request message that has not received a response within two minutes is aborted.

> [!NOTE]
> In either scenario, assuming there is internet connectivity, Background Transfer retries a request up to three times automatically. If internet connectivity isn't detected, additional requests wait until it is.

## Debugging guidance

Stopping a debugging session in Microsoft Visual Studio is comparable to closing your app; PUT uploads are paused and POST uploads are terminated. Enumerate persisted operations on the next launch, even while debugging.

If you uninstall and redeploy the app, [GetCurrentUploadsAsync](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader.getcurrentuploadsasync) can't enumerate operations from the previous deployment. Don't treat uninstalling as a test of transfer recovery across an ordinary app restart.

During development, changing the project language, architecture, culture, or manifest capabilities can cause the internal transfer caches to become inconsistent. Symptoms include failures to start new transfers or interact with existing operations and transfer groups, particularly with parallel transfers. Regular app servicing doesn't cause this development-only issue. If it occurs, uninstall the affected development app and redeploy it. See [BackgroundUploader debugging guidance](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader#remarks).

## Exceptions in Windows.Networking.BackgroundTransfer

In C#, the WinRT `Windows.Foundation.Uri` type is projected as [System.Uri](/dotnet/api/system.uri). Validate user input with [Uri.TryCreate](/dotnet/api/system.uri.trycreate) and check the scheme before starting a transfer.

Use [BackgroundTransferError.GetStatus](/uwp/api/windows.networking.backgroundtransfer.backgroundtransfererror.getstatus) with an exception's `HResult` to obtain a [WebErrorStatus](/uwp/api/windows.web.weberrorstatus). Keep the original exception information as well: file access, invalid arguments, and other non-network failures need separate handling. HTTP error responses also require checking `GetResponseInformation`, as shown in the helper.

## Important APIs

* [Windows.Networking.BackgroundTransfer](/uwp/api/windows.networking.backgroundtransfer)
* [BackgroundDownloader](/uwp/api/windows.networking.backgroundtransfer.backgrounddownloader)
* [BackgroundUploader](/uwp/api/windows.networking.backgroundtransfer.backgrounduploader)

## Related topics

* [Networking basics](networking-basics.md)
* [Which networking technology?](which-networking-technology.md)
* [HttpClient](httpclient.md)
