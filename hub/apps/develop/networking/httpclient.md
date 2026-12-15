---
description: Use HttpClient and the rest of the Windows.Web.Http namespace API to send and receive information using the HTTP 2.0 and HTTP 1.1 protocols.
title: HttpClient
ms.date: 12/15/2026
author: GrantMeStrength
ms.author: jken
ms.topic: article
keywords: windows app sdk, winui, networking
---

# HttpClient

**Important APIs**

-   [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient)
-   [**Windows.Web.Http**](/uwp/api/Windows.Web.Http)
-   [**Windows.Web.Http.HttpResponseMessage**](/uwp/api/Windows.Web.Http.HttpResponseMessage)

Use [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) and the rest of the [**Windows.Web.Http**](/uwp/api/Windows.Web.Http) namespace API to send and receive information using the HTTP 2.0 and HTTP 1.1 protocols.

> [!TIP]
> WinUI 3 apps targeting .NET 6 or later can also use `System.Net.Http.HttpClient` (the .NET HttpClient). It supports `IHttpClientFactory`, cancellation tokens, and modern async patterns. Use `Windows.Web.Http.HttpClient` when you need WinRT-specific features such as credential prompts, cookie management via the WinRT broker, or integration with Windows network isolation. For straightforward HTTP requests in a .NET WinUI 3 app, `System.Net.Http.HttpClient` is often simpler.

## Overview of HttpClient and the Windows.Web.Http namespace

The classes in the [**Windows.Web.Http**](/uwp/api/Windows.Web.Http) namespace and the related [**Windows.Web.Http.Headers**](/uwp/api/Windows.Web.Http.Headers) and [**Windows.Web.Http.Filters**](/uwp/api/Windows.Web.Http.Filters) namespaces provide a programming interface for Windows apps that act as an HTTP client to perform basic GET requests or implement more advanced HTTP functionality listed below.

-   Methods for common verbs (**DELETE**, **GET**, **PUT**, and **POST**). Each of these requests are sent as an asynchronous operation.

-   Support for common authentication settings and patterns.

-   Access to Secure Sockets Layer (SSL) details on the transport.

-   Ability to include customized filters in advanced apps.

-   Ability to get, set, and delete cookies.

-   HTTP Request progress info available on asynchronous methods.

The [**Windows.Web.Http.HttpRequestMessage**](/uwp/api/Windows.Web.Http.HttpRequestMessage) class represents an HTTP request message sent by [**Windows.Web.Http.HttpClient**](/uwp/api/Windows.Web.Http.HttpClient). The [**Windows.Web.Http.HttpResponseMessage**](/uwp/api/Windows.Web.Http.HttpResponseMessage) class represents an HTTP response message received from an HTTP request. HTTP messages are defined in [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616) by the IETF.

The [**Windows.Web.Http**](/uwp/api/Windows.Web.Http) namespace represents HTTP content as the HTTP entity body and headers including cookies. HTTP content can be associated with an HTTP request or an HTTP response. The **Windows.Web.Http** namespace provides a number of different classes to represent HTTP content.

-   [**HttpBufferContent**](/uwp/api/Windows.Web.Http.HttpBufferContent). Content as a buffer
-   [**HttpFormUrlEncodedContent**](/uwp/api/Windows.Web.Http.HttpFormUrlEncodedContent). Content as name and value tuples encoded with the **application/x-www-form-urlencoded** MIME type
-   [**HttpMultipartContent**](/uwp/api/Windows.Web.Http.HttpMultipartContent). Content in the form of the **multipart/\*** MIME type.
-   [**HttpMultipartFormDataContent**](/uwp/api/Windows.Web.Http.HttpMultipartFormDataContent). Content that is encoded as the **multipart/form-data** MIME type.
-   [**HttpStreamContent**](/uwp/api/Windows.Web.Http.HttpStreamContent). Content as a stream (the internal type is used by the HTTP GET method to receive data and the HTTP POST method to upload data)
-   [**HttpStringContent**](/uwp/api/Windows.Web.Http.HttpStringContent). Content as a string.
-   [**IHttpContent**](/uwp/api/Windows.Web.Http.IHttpContent) - A base interface for developers to create their own content objects

The code snippet in the "Send a simple GET request over HTTP" section uses the [**HttpStringContent**](/uwp/api/Windows.Web.Http.HttpStringContent) class to represent the HTTP response from an HTTP GET request as a string.

The [**Windows.Web.Http.Headers**](/uwp/api/Windows.Web.Http.Headers) namespace supports creation of HTTP headers and cookies, which are then associated as properties with [**HttpRequestMessage**](/uwp/api/Windows.Web.Http.HttpRequestMessage) and [**HttpResponseMessage**](/uwp/api/Windows.Web.Http.HttpResponseMessage) objects.

## Send a simple GET request over HTTP

As mentioned earlier in this article, the [**Windows.Web.Http**](/uwp/api/Windows.Web.Http) namespace allows Windows apps to send GET requests. The following code snippet demonstrates how to send a GET request to `http://www.contoso.com` using the [**Windows.Web.Http.HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) class and the [**Windows.Web.Http.HttpResponseMessage**](/uwp/api/Windows.Web.Http.HttpResponseMessage) class to read the response from the GET request.

```csharp
//Create an HTTP client object
Windows.Web.Http.HttpClient httpClient = new Windows.Web.Http.HttpClient();

//Add a user-agent header to the GET request.
var headers = httpClient.DefaultRequestHeaders;

//The safe way to add a header value is to use the TryParseAdd method and verify the return value is true,
//especially if the header value is coming from user input.
string header = "MyApp/1.0";
if (!headers.UserAgent.TryParseAdd(header))
{
    throw new Exception("Invalid header value: " + header);
}

Uri requestUri = new Uri("https://www.contoso.com");

//Send the GET request asynchronously and retrieve the response as a string.
Windows.Web.Http.HttpResponseMessage httpResponse = new Windows.Web.Http.HttpResponseMessage();
string httpResponseBody = "";

try
{
    //Send the GET request
    httpResponse = await httpClient.GetAsync(requestUri);
    httpResponse.EnsureSuccessStatusCode();
    httpResponseBody = await httpResponse.Content.ReadAsStringAsync();
}
catch (Exception ex)
{
    httpResponseBody = "Error: " + ex.HResult.ToString("X") + " Message: " + ex.Message;
}
```

```cppwinrt
// pch.h
#pragma once
#include <winrt/Windows.Foundation.h>
#include <winrt/Windows.Web.Http.Headers.h>

// main.cpp : Defines the entry point for the console application.
#include "pch.h"
#include <iostream>
using namespace winrt;
using namespace Windows::Foundation;

int main()
{
    init_apartment();

    // Create an HttpClient object.
    Windows::Web::Http::HttpClient httpClient;

    // Add a user-agent header to the GET request.
    auto headers{ httpClient.DefaultRequestHeaders() };

    // The safe way to add a header value is to use the TryParseAdd method, and verify the return value is true.
    // This is especially important if the header value is coming from user input.
    std::wstring header{ L"MyApp/1.0" };
    if (!headers.UserAgent().TryParseAdd(header))
    {
        throw L"Invalid header value: " + header;
    }

    Uri requestUri{ L"https://www.contoso.com" };

    // Send the GET request asynchronously, and retrieve the response as a string.
    Windows::Web::Http::HttpResponseMessage httpResponseMessage;
    std::wstring httpResponseBody;

    try
    {
        // Send the GET request.
        httpResponseMessage = httpClient.GetAsync(requestUri).get();
        httpResponseMessage.EnsureSuccessStatusCode();
        httpResponseBody = httpResponseMessage.Content().ReadAsStringAsync().get();
    }
    catch (winrt::hresult_error const& ex)
    {
        httpResponseBody = ex.message();
    }
    std::wcout << httpResponseBody;
}
```

## POST binary data over HTTP

The [C++/WinRT](../cpp-winrt/index.md) code example below illustrates using form data and a POST request to send a small amount of binary data as a file upload to a web server. The code uses the [**HttpBufferContent**](/uwp/api/windows.web.http.httpbuffercontent) class to represent the binary data, and the [**HttpMultipartFormDataContent**](/uwp/api/windows.web.http.httpmultipartformdatacontent) class to represent the multi-part form data.

> [!NOTE]
> Calling **get** (as seen in the code example below) isn't appropriate for a UI thread. For the correct technique to use in that case, see [Concurrency and asynchronous operations with C++/WinRT](../cpp-winrt/concurrency.md).

```cppwinrt
// pch.h
#pragma once
#include <winrt/Windows.Foundation.h>
#include <winrt/Windows.Security.Cryptography.h>
#include <winrt/Windows.Storage.Streams.h>
#include <winrt/Windows.Web.Http.Headers.h>

// main.cpp : Defines the entry point for the console application.
#include "pch.h"
#include <iostream>
#include <sstream>
using namespace winrt;
using namespace Windows::Foundation;
using namespace Windows::Storage::Streams;

int main()
{
    init_apartment();

    auto buffer{
        Windows::Security::Cryptography::CryptographicBuffer::ConvertStringToBinary(
            L"A sentence of text to encode into binary to serve as sample data.",
            Windows::Security::Cryptography::BinaryStringEncoding::Utf8
        )
    };
    Windows::Web::Http::HttpBufferContent binaryContent{ buffer };
    // You can use the 'image/jpeg' content type to represent any binary data;
    // it's not necessarily an image file.
    binaryContent.Headers().Append(L"Content-Type", L"image/jpeg");

    Windows::Web::Http::Headers::HttpContentDispositionHeaderValue disposition{ L"form-data" };
    binaryContent.Headers().ContentDisposition(disposition);
    // The 'name' directive contains the name of the form field representing the data.
    disposition.Name(L"fileForUpload");
    // Here, the 'filename' directive is used to indicate to the server a file name
    // to use to save the uploaded data.
    disposition.FileName(L"file.dat");

    Windows::Web::Http::HttpMultipartFormDataContent postContent;
    postContent.Add(binaryContent); // Add the binary data content as a part of the form data content.

    // Send the POST request asynchronously, and retrieve the response as a string.
    Windows::Web::Http::HttpResponseMessage httpResponseMessage;
    std::wstring httpResponseBody;

    try
    {
        // Send the POST request.
        Uri requestUri{ L"https://www.contoso.com/post" };
        Windows::Web::Http::HttpClient httpClient;
        httpResponseMessage = httpClient.PostAsync(requestUri, postContent).get();
        httpResponseMessage.EnsureSuccessStatusCode();
        httpResponseBody = httpResponseMessage.Content().ReadAsStringAsync().get();
    }
    catch (winrt::hresult_error const& ex)
    {
        httpResponseBody = ex.message();
    }
    std::wcout << httpResponseBody;
}
```

To POST the contents of an actual binary file (rather than the explicit binary data used above), you'll find it easier to use an [HttpStreamContent](/uwp/api/windows.web.http.httpstreamcontent) object. Construct one and, as the argument to its constructor, pass the value returned from a call to [StorageFile.OpenReadAsync](/uwp/api/windows.storage.storagefile.openreadasync). That method returns a stream for the data inside your binary file.

For large files that need system-managed transfer policies, consider [Background Transfer](background-transfers.md) for an AppContainer app or [Background Intelligent Transfer Service (BITS)](/windows/win32/bits/about-bits) for a full-trust desktop app. Background Transfer requires an AppContainer app with package identity; packaging alone isn't sufficient. HttpClient can stream large files, but it doesn't persist a request across process exit.

## POST JSON data over HTTP

The following example posts some JSON to an endpoint, then writes out the response body.

```cs
using System;
using System.Diagnostics;
using System.Threading.Tasks;
using Windows.Storage.Streams;
using Windows.Web.Http;

private async Task TryPostJsonAsync()
{
    try
    {
        // Construct the HttpClient and Uri. This endpoint is for test purposes only.
        HttpClient httpClient = new HttpClient();
        Uri uri = new Uri("https://www.contoso.com/post");

        // Construct the JSON to post.
        HttpStringContent content = new HttpStringContent(
            "{ \"firstName\": \"Eliot\" }",
            UnicodeEncoding.Utf8,
            "application/json");

        // Post the JSON and wait for a response.
        HttpResponseMessage httpResponseMessage = await httpClient.PostAsync(
            uri,
            content);

        // Make sure the post succeeded, and write out the response.
        httpResponseMessage.EnsureSuccessStatusCode();
        var httpResponseBody = await httpResponseMessage.Content.ReadAsStringAsync();
        Debug.WriteLine(httpResponseBody);
    }
    catch (Exception ex)
    {
        // Write out any exceptions.
        Debug.WriteLine(ex);
    }
}
```

```cppwinrt
// pch.h
#pragma once
#include <winrt/Windows.Foundation.h>
#include <winrt/Windows.Security.Cryptography.h>
#include <winrt/Windows.Storage.Streams.h>
#include <winrt/Windows.Web.Http.Headers.h>

// main.cpp : Defines the entry point for the console application.
#include "pch.h"
#include <iostream>
#include <sstream>
using namespace winrt;
using namespace Windows::Foundation;
using namespace Windows::Storage::Streams;

int main()
{
    init_apartment();

    Windows::Web::Http::HttpResponseMessage httpResponseMessage;
    std::wstring httpResponseBody;

    try
    {
        // Construct the HttpClient and Uri. This endpoint is for test purposes only.
        Windows::Web::Http::HttpClient httpClient;
        Uri requestUri{ L"https://www.contoso.com/post" };

        // Construct the JSON to post.
        Windows::Web::Http::HttpStringContent jsonContent(
            L"{ \"firstName\": \"Eliot\" }",
            UnicodeEncoding::Utf8,
            L"application/json");

        // Post the JSON, and wait for a response.
        httpResponseMessage = httpClient.PostAsync(
            requestUri,
            jsonContent).get();

        // Make sure the post succeeded, and write out the response.
        httpResponseMessage.EnsureSuccessStatusCode();
        httpResponseBody = httpResponseMessage.Content().ReadAsStringAsync().get();
        std::wcout << httpResponseBody.c_str();
    }
    catch (winrt::hresult_error const& ex)
    {
        std::wcout << ex.message().c_str();
    }
}
```

## Handle errors

A call made with [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) can fail in two distinct ways, and you handle each one differently.

- **The server responds with an error status code.** The request completes, but the server returns a 4xx or 5xx status code (for example, 404 Not Found or 503 Service Unavailable). This *doesn't* throw an exception. The `GetAsync` or `PostAsync` call returns normally with an [**HttpResponseMessage**](/uwp/api/Windows.Web.Http.HttpResponseMessage) whose [**IsSuccessStatusCode**](/uwp/api/windows.web.http.httpresponsemessage.issuccessstatuscode) property is `false`.
- **The request fails before a response is received.** The client can't complete the exchange at all (for example, there's no network connection, the host name doesn't resolve, the connection times out, or TLS negotiation fails). This throws an exception.

Because a returned error status code doesn't throw, checking only for exceptions isn't enough. Inspect the response *and* catch exceptions.

### Check the response status code

Read [**HttpResponseMessage.IsSuccessStatusCode**](/uwp/api/windows.web.http.httpresponsemessage.issuccessstatuscode) to test whether the server returned a success (2xx) code. To branch on the specific code, read [**HttpResponseMessage.StatusCode**](/uwp/api/windows.web.http.httpresponsemessage.statuscode) (an [**HttpStatusCode**](/uwp/api/windows.web.http.httpstatuscode) value) and [**ReasonPhrase**](/uwp/api/windows.web.http.httpresponsemessage.reasonphrase).

Calling [**EnsureSuccessStatusCode**](/uwp/api/windows.web.http.httpresponsemessage.ensuresuccessstatuscode), as the earlier examples do, is a shortcut that throws an exception when the status code isn't a success code, so you can handle both failure modes in a single `catch` block. Call it only when you want a non-success code to be treated as an error. If you want to read the response body of a 4xx or 5xx reply, check `IsSuccessStatusCode` instead.

```csharp
Windows.Web.Http.HttpClient httpClient = new Windows.Web.Http.HttpClient();
Uri requestUri = new Uri("https://www.contoso.com");

Windows.Web.Http.HttpResponseMessage response = await httpClient.GetAsync(requestUri);

if (response.IsSuccessStatusCode)
{
    string body = await response.Content.ReadAsStringAsync();
    // Process the successful response.
}
else
{
    // The server responded, but with an error status code.
    System.Diagnostics.Debug.WriteLine($"Request failed: {(int)response.StatusCode} {response.StatusCode} ({response.ReasonPhrase})");
}
```

### Classify a network exception

When a request throws before a response is received (for example, the name can't be resolved, or the connection fails or times out), the exception's `HResult` identifies the underlying network error. Pass it to [**Windows.Web.WebError.GetStatus**](/uwp/api/windows.web.weberror.getstatus) to get a [**WebErrorStatus**](/uwp/api/windows.web.weberrorstatus) value that describes the cause (for example, `HostNameNotResolved`, `CannotConnect`, `Timeout`, or `ConnectionReset`). Use it to decide whether to notify the user, fall back, or retry.

`WebError.GetStatus` doesn't apply to HTTP error responses (4xx or 5xx status codes), because the server did respond. Check [**HttpResponseMessage.IsSuccessStatusCode**](/uwp/api/windows.web.http.httpresponsemessage.issuccessstatuscode) or [**HttpResponseMessage.StatusCode**](/uwp/api/windows.web.http.httpresponsemessage.statuscode) to handle those instead of calling `EnsureSuccessStatusCode`.

```csharp
Windows.Web.Http.HttpClient httpClient = new Windows.Web.Http.HttpClient();
Uri requestUri = new Uri("https://www.contoso.com");

try
{
    Windows.Web.Http.HttpResponseMessage response = await httpClient.GetAsync(requestUri);
    if (!response.IsSuccessStatusCode)
    {
        // Handle the non-success HTTP status code (for example, 404 Not Found or 503 Service Unavailable).
        System.Diagnostics.Debug.WriteLine($"HTTP error: {(int)response.StatusCode} {response.StatusCode}");
        return;
    }
    string body = await response.Content.ReadAsStringAsync();
    // Process the successful response.
}
catch (Exception ex)
{
    Windows.Web.WebErrorStatus status = Windows.Web.WebError.GetStatus(ex.HResult);

    switch (status)
    {
        case Windows.Web.WebErrorStatus.HostNameNotResolved:
        case Windows.Web.WebErrorStatus.CannotConnect:
        case Windows.Web.WebErrorStatus.Timeout:
        case Windows.Web.WebErrorStatus.ConnectionReset:
            // A transient connectivity problem. Retrying with backoff may succeed.
            System.Diagnostics.Debug.WriteLine($"Network error: {status}.");
            break;
        case Windows.Web.WebErrorStatus.Unknown:
            // GetStatus couldn't map the HRESULT to a WebErrorStatus value.
            System.Diagnostics.Debug.WriteLine($"Unmapped error. HRESULT: 0x{ex.HResult:X8} {ex.Message}");
            break;
        default:
            System.Diagnostics.Debug.WriteLine($"Web error: {status}");
            break;
    }
}
```

The same pattern applies in C++/WinRT, using [**winrt::hresult_error::code**](/uwp/cpp-ref-for-winrt/error-handling/hresult-error#hresult_errorcode-function) as the input to `GetStatus`.

```cppwinrt
// #include <winrt/Windows.Web.h>
try
{
    auto response{ httpClient.GetAsync(requestUri).get() };
    if (!response.IsSuccessStatusCode())
    {
        // Handle the non-success HTTP status code (for example, 404 Not Found or 503 Service Unavailable).
    }
    else
    {
        auto body{ response.Content().ReadAsStringAsync().get() };
        // Process the successful response.
    }
}
catch (winrt::hresult_error const& ex)
{
    Windows::Web::WebErrorStatus status{ Windows::Web::WebError::GetStatus(ex.code()) };

    if (status == Windows::Web::WebErrorStatus::HostNameNotResolved ||
        status == Windows::Web::WebErrorStatus::CannotConnect ||
        status == Windows::Web::WebErrorStatus::Timeout ||
        status == Windows::Web::WebErrorStatus::ConnectionReset)
    {
        // A transient connectivity problem. Retrying with backoff may succeed.
    }
    else
    {
        // Inspect status, or fall back to ex.code() and ex.message().
    }
}
```

### Retry transient failures

[**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) doesn't retry failed requests for you. For transient failures (the connectivity errors shown above, or server codes such as 429 Too Many Requests, 503 Service Unavailable, and 504 Gateway Timeout), retry the request yourself using exponential backoff, and honor the `Retry-After` response header when the server sends one. Cap the number of attempts, and don't retry non-transient errors such as 400 Bad Request or 404 Not Found.

## Exceptions in Windows.Web.Http

An exception is thrown when an invalid string for a Uniform Resource Identifier (URI) is passed to the constructor for the [**Windows.Foundation.Uri**](/uwp/api/Windows.Foundation.Uri) object.

**.NET:**  The [**Windows.Foundation.Uri**](/uwp/api/Windows.Foundation.Uri) type appears as [**System.Uri**](/dotnet/api/system.uri) in C# and VB.

In C# and Visual Basic, use [System.Uri.TryCreate](/dotnet/api/system.uri.trycreate) to validate user input before creating a request. Require an absolute HTTP or HTTPS URI; successful URI parsing alone doesn't establish that the address is suitable for an HTTP request.

In C++, there is no method to try and parse a string to a URI. If an app gets input from the user for the [**Windows.Foundation.Uri**](/uwp/api/Windows.Foundation.Uri), the constructor should be in a try/catch block. If an exception is thrown, the app can notify the user and request a new hostname.

The [**Windows.Web.Http**](/uwp/api/Windows.Web.Http) lacks a convenience function. So an app using [**HttpClient**](/uwp/api/Windows.Web.Http.HttpClient) and other classes in this namespace needs to use the **HRESULT** value.

In apps using [C++/WinRT](../cpp-winrt/index.md), the [**winrt::hresult_error**](/uwp/cpp-ref-for-winrt/error-handling/hresult-error) struct represents an exception raised during app execution. The [winrt::hresult_error::code](/uwp/cpp-ref-for-winrt/error-handling/hresult-error#hresult_errorcode-function) function returns the **HRESULT** assigned to the specific exception. The [winrt::hresult_error::message](/uwp/cpp-ref-for-winrt/error-handling/hresult-error#hresult_errormessage-function) function returns the system-provided string that is associated with the **HRESULT** value. For more info, see [Error handling with C++/WinRT](../cpp-winrt/error-handling.md)

Possible **HRESULT** values are listed in the *Winerror.h* header file. Your app can filter on specific **HRESULT** values to modify app behavior depending on the cause of the exception.

In apps using the .NET Framework 4.5 in C#, VB.NET, the [System.Exception](/dotnet/api/system.exception) represents an error during app execution when an exception occurs. The [System.Exception.HResult](/dotnet/api/system.exception.hresult#System_Exception_HResult) property returns the **HRESULT** assigned to the specific exception. The [System.Exception.Message](/dotnet/api/system.exception.message#System_Exception_Message) property returns the message that describes the exception.

C++/CX has been superseded by [C++/WinRT](../cpp-winrt/index.md). But in apps using C++/CX, the [Platform::Exception](/cpp/cppcx/platform-exception-class) represents an error during app execution when an exception occurs. The [Platform::Exception::HResult](/cpp/cppcx/platform-exception-class#hresult) property returns the **HRESULT** assigned to the specific exception. The [Platform::Exception::Message](/cpp/cppcx/platform-exception-class#message) property returns the system-provided string that is associated with the **HRESULT** value.

For most parameter validation errors, the **HRESULT** returned is **E\_INVALIDARG**. For some illegal method calls, the **HRESULT** returned is **E\_ILLEGAL\_METHOD\_CALL**.

## Related topics

* [Networking basics](networking-basics.md)
* [Which networking technology?](which-networking-technology.md)
* [Background transfers](background-transfers.md)
* [WebSockets](websockets.md)
