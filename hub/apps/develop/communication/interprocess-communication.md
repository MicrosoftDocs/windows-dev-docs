---
title: Interprocess communication (IPC)
description: Learn about ways to perform interprocess communication between Windows App SDK desktop apps and other Win32 applications.
author: GrantMeStrength
ms.author: jken
ms.topic: article
ms.date: 12/15/2026
---

# Interprocess communication (IPC)

Use interprocess communication (IPC) to exchange data between Windows App SDK desktop apps, including WinUI 3 apps, and other processes. Full-trust desktop processes can use Windows IPC mechanisms such as named pipes, out-of-process COM, shared memory, and RPC. Choose a mechanism based on the data, the lifetime of each process, and the access you intend to grant.

> [!IMPORTANT]
> Package identity isn't AppContainer isolation. A full-trust desktop process doesn't acquire UWP IPC restrictions when you package it with MSIX or grant it identity through a package with external location. Conversely, package identity alone doesn't remove restrictions from an AppContainer process. Check **both endpoints**, not just the UI framework or packaging format.

## Identify the execution context

| Process context | Package identity | IPC considerations |
|-----------------|------------------|--------------------|
| Unpackaged full-trust desktop process | No | Use ordinary desktop IPC, subject to ACLs, integrity levels, sessions, and network policy. |
| Full-trust desktop process packaged with MSIX | Yes | Ordinary desktop IPC remains available. Account for package registration and file or registry virtualization where applicable. |
| Full-trust desktop process packaged with external location | Yes | Identity doesn't impose AppContainer isolation. Check the registration requirements of identity-dependent features. |
| AppContainer process, such as a UWP app | Required for UWP; check separately for other AppContainer processes | Apply the mechanism's AppContainer-specific namespace, capability, and access restrictions. Don't infer support from the rules for a full-trust peer. |

For a packaged process, check its [activation attributes](/uwp/schemas/appxpackage/uapmanifestschema/element-f-application#combinations-of-activation-info-attributes), not just whether `uap10:TrustLevel` is present. When specified, that attribute distinguishes `mediumIL` (full trust) from `appContainer`. Older manifest forms can instead use `EntryPoint="Windows.FullTrustApplication"` to identify a full-trust desktop entry point without specifying `uap10:TrustLevel`.

A package can contain processes with different execution contexts. Also inspect any separately declared [`windows.fullTrustProcess` extension](/uwp/schemas/appxpackage/uapmanifestschema/element-desktop-extension) and its `Executable`: a full-trust helper can run alongside an AppContainer app in the same package. Don't infer the helper's context from the main app's declaration alone.

Full trust doesn't mean elevated or unrestricted access. The caller still needs permission to open the endpoint or shared resource. Don't grant broad access or run as administrator solely to work around an IPC failure.

## Choosing an IPC mechanism

| Mechanism | Best for | Requirements |
|-----------|----------|--------------|
| Named pipes | Local request/response or streaming between desktop processes | Agree on framing and grant access to the intended peers. Full-trust endpoints don't need package identity or a `LOCAL\` pipe name. |
| COM | Existing component contracts and automation | Use out-of-process COM for IPC; register the server through the appropriate package manifest or desktop registration mechanism. |
| Shared memory | Large amounts of data with low copying overhead | Grant access to the mapping and synchronize readers and writers. Namespace and session boundaries matter. |
| RPC | Structured client/server interfaces | Configure endpoint security and authentication. AppContainer callers have additional restrictions. |
| Loopback | Reusing a TCP, UDP, or HTTP protocol on the same device | Full-trust endpoints use ordinary sockets and network policy. AppContainer loopback restrictions are separate. |
| App services | Integration with an existing package-registered app service | Both provider and consumer require package identity. The provider also needs an app-service manifest declaration and a supported host; a WinUI 3 provider uses an out-of-process background task. |
| Filesystem | Exchanging files when immediate messaging isn't required | Both processes need access to the same underlying files; coordinate updates and account for virtualization. |
| Registry | Compatibility with existing code | Not recommended for new IPC protocols; permissions and virtualization affect visibility. |

For communication between two ordinary full-trust desktop apps, start with named pipes for a local request/response protocol, or reuse an existing COM or RPC contract. Don't add UWP network capabilities, `broadFileSystemAccess`, or a loopback exemption merely because one app is MSIX-packaged. The AppContainer-specific guidance below applies only when an endpoint actually runs in AppContainer.

## App services

App services exchange property bags of primitives through [ValueSet](/uwp/api/windows.foundation.collections.valueset). They're useful when you need to integrate with an existing app-service contract rather than define a new desktop IPC protocol.

Both the provider and consumer require package identity. An unpackaged desktop consumer must first [acquire package identity](../../desktop/modernize/grant-identity-to-nonpackaged-apps-overview.md), or use another IPC mechanism such as named pipes. See [Create and consume an app service in Windows App SDK](../launch/app-services.md) for the desktop provider and consumer requirements.

An app-service provider registers a `windows.appService` extension in its package manifest and implements the required hosting and activation model. UWP app services can run as an out-of-process background task or in the provider's foreground process. See [Create and consume an app service](/windows/uwp/launch-resume/how-to-create-and-consume-an-app-service) and [AppServiceConnection](/uwp/api/windows.applicationmodel.appservice.appserviceconnection).

> [!NOTE]
> A WinUI 3 (Windows App SDK) app can't host an app service in its own process. `Microsoft.UI.Xaml.Application` has no `OnBackgroundActivated` override, and Windows App SDK activation doesn't provide an app-service activation kind. Use a separate Windows Runtime component implementing `IBackgroundTask`, registered as an out-of-process background task, as described in [Create and consume an app service](../launch/app-services.md). See [In-process app services aren't supported in Windows App SDK](../launch/in-process-app-service.md).

## COM

[COM](/windows/win32/com/component-object-model--com--portal) is a distributed object-oriented system for creating binary software components that can interact and communicate. As a developer, you use COM to create reusable software components and automation layers for an application. COM components can be in process or out of process, and they can communicate via a [client and server](/windows/win32/com/com-clients-and-servers) model. Out-of-process COM servers have long been used as a means for [inter-object communication](/windows/win32/com/inter-object-communication).

When you use Packaged COM, declare the registration in the [package manifest](/uwp/schemas/appxpackage/uapmanifestschema/element-com-extension) and meet the extension's capability requirements, including `runFullTrust`. Package identity alone doesn't require you to use Packaged COM.

Unpackaged servers use traditional desktop COM registration. A server packaged with external location can also retain installer-managed COM registration, including machine-wide registration. See [Packaging choices for legacy installers](../../package-and-deploy/packaging/index.md#migrating-to-msix-from-legacy-installers).

A full-trust desktop client can use an accessible COM server without becoming an AppContainer app. In-process COM loads a component into the caller's process; use an out-of-process server when you need IPC.

## Filesystem

### BroadFileSystemAccess

Full-trust desktop apps can exchange files through Win32 file APIs or .NET `System.IO`, subject to ordinary filesystem permissions. You don't need `broadFileSystemAccess` merely because the desktop app is packaged.

Choose a location that both processes can access, keep shared data outside the read-only app package, and coordinate updates with a locking or synchronization protocol. Check [filesystem virtualization](/windows/msix/desktop/desktop-to-uwp-behind-the-scenes#file-system): the same apparent path doesn't always refer to the same underlying file for two differently packaged processes.

For AppContainer file access through supported [Windows.Storage](/uwp/api/windows.storage) APIs, `broadFileSystemAccess` is a restricted capability with user-consent and permission requirements. It isn't a general IPC capability and doesn't grant unrestricted access. See [File access permissions](/windows/uwp/files/file-access-permissions#accessing-additional-locations).

### PublisherCacheFolder

For apps with package identity, [PublisherCacheFolder](/uwp/api/windows.storage.applicationdata.getpublishercachefolder) provides manifest-declared folders that can be shared with other packages by the same publisher.

The shared storage folder has the following requirements and restrictions:

* Data in the shared storage folder is not backed up or roamed.
* The user can clear the contents of the shared storage folder.
* You can't use the shared storage folder to share data among applications from different publishers.
* You can't use the shared storage folder to share data among different users.
* The shared storage folder doesn't have version management.

If you publish multiple applications and you're looking for a simple mechanism to share data between them, then the PublisherCacheFolder is a simple filesystem-based option.

## Pipes

[Pipes](/windows/win32/ipc/pipes) enable simple communication between a pipe server and one or more pipe clients.

[Anonymous pipes](/windows/win32/ipc/anonymous-pipes) are useful between related processes that can inherit handles. [Named pipes](/windows/win32/ipc/named-pipes) let independent desktop processes connect to a named endpoint.

For two full-trust desktop processes, use an ordinary name such as `\\.\pipe\Contoso.DesktopIpc`. Package identity isn't required, and MSIX packaging doesn't require a `LOCAL\` segment. With .NET `NamedPipeServerStream` and `NamedPipeClientStream`, pass only `Contoso.DesktopIpc`; the APIs supply the pipe path prefix.

The [CreateNamedPipe AppContainer restrictions](/windows/win32/api/namedpipeapi/nf-namedpipeapi-createnamedpipew#remarks) describe UWP pipe support within the same app, using the `\\.\pipe\LOCAL\` syntax. Don't apply those restrictions to full-trust desktop-to-desktop IPC or assume that a general named-object ACL technique makes every cross-AppContainer pipe scenario supported.

### Named pipe example (C#)

This example exchanges one UTF-8 message between two full-trust desktop console processes. It doesn't require package identity, UWP capabilities, an elevation prompt, or a loopback exemption. Run both processes as the same user and at the same elevation level.

Create two console projects with a currently supported .NET SDK. The sample requires .NET 8 or later, with `ImplicitUsings` and nullable reference types enabled.

```console
dotnet new console -n PipeServer
dotnet new console -n PipeClient
```

Add the following `PipeMessages.cs` file to **both** projects. The protocol uses a four-byte little-endian byte count followed by at most 64 KiB of UTF-8 data. `ReadExactlyAsync` handles partial reads; the length check bounds allocation before reading a payload. A clean disconnect between messages returns `null`, whereas a truncated message raises an exception.

```csharp
using System.Buffers.Binary;
using System.Text;

internal static class PipeMessages
{
    private const int MaxMessageBytes = 64 * 1024;
    private static readonly Encoding Utf8 = new UTF8Encoding(false, true);

    public static async Task WriteAsync(
        Stream pipe, string message, CancellationToken cancellationToken)
    {
        int length = Utf8.GetByteCount(message);
        if (length > MaxMessageBytes)
        {
            throw new InvalidDataException("The message exceeds 64 KiB.");
        }

        byte[] header = new byte[4];
        BinaryPrimitives.WriteInt32LittleEndian(header, length);
        await pipe.WriteAsync(header, cancellationToken);
        await pipe.WriteAsync(Utf8.GetBytes(message), cancellationToken);
    }

    public static async Task<string?> ReadAsync(
        Stream pipe, CancellationToken cancellationToken)
    {
        byte[] header = new byte[4];
        int firstByte = await pipe.ReadAsync(
            header.AsMemory(0, 1), cancellationToken);
        if (firstByte == 0)
        {
            return null;
        }

        await pipe.ReadExactlyAsync(header.AsMemory(1), cancellationToken);
        int length = BinaryPrimitives.ReadInt32LittleEndian(header);
        if (length < 0 || length > MaxMessageBytes)
        {
            throw new InvalidDataException("Invalid message length.");
        }

        byte[] payload = new byte[length];
        await pipe.ReadExactlyAsync(payload, cancellationToken);
        return Utf8.GetString(payload);
    }
}
```

Replace the server's `Program.cs` with the following code:

```csharp
using System.IO.Pipes;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(30));
using var server = new NamedPipeServerStream(
    "Contoso.DesktopIpc",
    PipeDirection.InOut,
    maxNumberOfServerInstances: 1,
    PipeTransmissionMode.Byte,
    PipeOptions.Asynchronous | PipeOptions.CurrentUserOnly);

Console.WriteLine("Waiting for a client...");
await server.WaitForConnectionAsync(timeout.Token);

string request = await PipeMessages.ReadAsync(server, timeout.Token)
    ?? throw new EndOfStreamException("The client disconnected.");
Console.WriteLine($"Received: {request}");
await PipeMessages.WriteAsync(server, request, timeout.Token);
```

Replace the client's `Program.cs` with the following code:

```csharp
using System.IO.Pipes;

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(30));
using var client = new NamedPipeClientStream(
    ".",
    "Contoso.DesktopIpc",
    PipeDirection.InOut,
    PipeOptions.Asynchronous | PipeOptions.CurrentUserOnly);

await client.ConnectAsync(timeout.Token);
string message = args.Length == 0 ? "Hello from a desktop app." : args[0];
await PipeMessages.WriteAsync(client, message, timeout.Token);
string response = await PipeMessages.ReadAsync(client, timeout.Token)
    ?? throw new EndOfStreamException("The server disconnected.");
Console.WriteLine($"Reply: {response}");
```

Run `dotnet run --project PipeServer` first. Within 30 seconds, run `dotnet run --project PipeClient -- "Hello"` in another terminal. The client prints `Reply: Hello`, and both processes exit after the exchange.

[PipeOptions.CurrentUserOnly](/dotnet/api/system.io.pipes.pipeoptions) checks the user account and, on Windows, the elevation level. It doesn't authenticate a particular application: another process with the same user and elevation can connect. For a different trust boundary, design explicit peer authentication and authorization and an appropriate pipe ACL; don't remove access checks just to make a connection succeed.

This is a one-client demonstration, not a production server. Serialize writes on each connection so message frames don't interleave, and choose limits and timeouts for your protocol. In your app, handle disconnection, invalid frames or UTF-8 data, and cancellation; close the connection after an incomplete or invalid exchange rather than resuming halfway through a frame. Await IPC asynchronously in UI code rather than blocking with `.Wait()` or `.Result`.

## Registry

[Registry](/windows/win32/sysinfo/registry-functions) usage for IPC is generally discouraged, but it is supported for existing code. All callers need permission to access the relevant keys.

For packaged desktop apps, [registry virtualization](/windows/msix/desktop/desktop-to-uwp-behind-the-scenes#registry) can give processes different views of the registry. Don't assume that writing a key makes it visible to an unpackaged process or to a different package. Prefer an explicit messaging mechanism for new IPC designs.

## RPC

[RPC](/windows/win32/rpc/rpc-start-page) supports structured communication through defined client/server interfaces. For full-trust desktop apps, configure the endpoint's authentication, authorization, and ACLs for the intended callers; package identity isn't a general RPC prerequisite.

For an AppContainer caller, also follow the supported RPC and capability model. Custom capabilities enable OEMs and IHVs to [define capabilities](/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-driver-developers#reserving-a-custom-capability), [ACL their RPC endpoints](/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-driver-developers#allowing-access-to-an-rpc-endpoint-to-a-uwp-app-using-the-custom-capability), and [grant those capabilities to authorized apps](/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-driver-developers#preparing-the-signed-custom-capability-descriptor-sccd-file). See the [CustomCapability sample](https://github.com/Microsoft/Windows-universal-samples/tree/main/Samples/CustomCapability).

For supported AppContainer scenarios, you can instead grant access to an AppContainer SID derived from the package family name with [DeriveAppContainerSidFromAppContainerName](/windows/win32/api/userenv/nf-userenv-deriveappcontainersidfromappcontainername). This isn't a substitute for authenticating arbitrary full-trust desktop callers by package name.

## Shared memory

[File mapping](/windows/win32/memory/sharing-files-and-memory) lets multiple processes access shared memory. Full-trust desktop processes can share a mapping across package boundaries when its security descriptor and namespace allow access.

Choose the [kernel object namespace](/windows/win32/termserv/kernel-object-namespaces) deliberately. For example, `Local\` scopes a mapping to a session; creating a file mapping in the `Global\` namespace can require `SeCreateGlobalPrivilege`. Don't confuse these kernel-object prefixes with the AppContainer named-pipe syntax.

When an endpoint is an AppContainer process, also account for its isolated named-object namespace and the necessary ACL entries. See [Sharing named objects](sharing-named-objects.md).

Shared memory is useful for large amounts of data, but it doesn't provide a messaging or synchronization protocol. Coordinate concurrent access with suitable synchronization objects and validate lengths and offsets before using data written by another process.

## Loopback

Loopback is the process of communicating with a network server listening on localhost (the loopback address).

### Full-trust desktop endpoints

Two full-trust desktop processes can communicate over loopback using ordinary socket or HTTP APIs, whether they're unpackaged, MSIX-packaged, or packaged with external location. They don't need `privateNetworkClientServer`, `LoopbackAccessRules`, or a `CheckNetIsolation` exemption merely because they have package identity.

Bind a local-only server to a loopback address, such as `127.0.0.1` or `::1`, rather than to all interfaces. Loopback isn't authentication: other local processes can attempt to connect. Apply your protocol's authentication and authorization, and account for firewall or enterprise network policy. HTTP server frameworks can also have their own URL-reservation or configuration requirements.

### AppContainer endpoints

AppContainer network isolation restricts loopback by default. Declaring a network capability alone doesn't remove that restriction. For supported UWP-to-UWP scenarios, follow the capability and manifest requirements for [LoopbackAccessRules](/uwp/schemas/appxpackage/uapmanifestschema/element-uap4-loopbackaccessrules), including the matching inbound and outbound rules. These rules support TCP, not UDP.

For local development and debugging involving an AppContainer endpoint, [CheckNetIsolation.exe](/previous-versions/windows/apps/hh780593(v=win.10)) can configure test exemptions. An exemption is a machine-local diagnostic setting, not a production deployment strategy. Don't disable network isolation or add a broad exemption as a general fix for a packaged desktop app.

## Related content

* [Sharing named objects](./sharing-named-objects.md)
* [Windows App SDK overview](../../windows-app-sdk/index.md)
* [MSIX packaging overview](/windows/msix/overview)
