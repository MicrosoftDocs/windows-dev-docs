---
title: WinUI 3
description: Provides info for WinUI and Windows app development with the Windows App SDK. 
ms.topic: article
ms.date: 12/14/2026
---

# WinUI 3

:::image type="icon" source="images/winui-hero.png":::

WinUI 3 is the recommended native UI framework for building new Windows desktop applications. It brings the Fluent Design System, high-performance rendering, and a powerful XAML-based programming model to both C# and C++ developers.

Delivered as part of the [Windows App SDK](../../windows-app-sdk/index.md), WinUI enables you to create modern, polished, and responsive desktop experiences that run on Windows 10, version 1809 (build 17763) and later, including Windows 11.

WinUI is built in the open, and contributions or discussions are welcome. Visit the repository for details:

<div class="buttons margin-top-xs">
	<a href="https://github.com/microsoft/microsoft-ui-xaml" class="button button-sm"><span class="icon docon docon-brand-github" role="img"></span><span>View on GitHub</span></a>
</div>

To stay up to date with what's new with WinUI, check out the [latest Windows App SDK release notes](../../windows-app-sdk/release-notes/windows-app-sdk-1-8.md).

:::image type="content" source="images/hero-controlset.png" alt-text="Diagram of the Windows App SDK architecture" border="false":::

### Key benefits of WinUI

WinUI combines the flexibility of the Win32 app model with the richness of modern Windows UX. It's designed for developers who want to build production-grade desktop apps using the same design language and system features as built-in Windows experiences.

:::row:::
    :::column:::
        ![A floating app window with UI controls](images/hero-fluentdesign.png)
    :::column-end:::
    :::column span="2":::
        **Modern UI**<br>
         WinUI includes a comprehensive set of modern UI controls and styles, designed for usability, adaptability, and a polished, Fluent look and feel.
        <br>
         [Explore Fluent Design](../../design/index.yml)
    :::column-end:::    
:::row-end:::

:::row:::
    :::column:::
        ![C# and C++ logos](images/hero-control.png)
    :::column-end:::
    :::column span="2":::
        **Code in your preferred language**<br>
         Use .NET (C#) or C++ with XAML markup to build apps that run seamlessly across x86, x64, and ARM devices.
    :::column-end:::    
:::row-end:::

:::row:::
    :::column:::
        ![A speed indicator](images/hero-performance.png)
    :::column-end:::
    :::column span="2":::
        **Optimized for modern experiences and hardware**<br>
         Create rich, high-performance apps with advanced pixel rendering, high-DPI visuals, and smooth animations, optimized for modern hardware and input methods such as touch, pen, keyboard, and mouse.
    :::column-end:::    
:::row-end:::

:::row:::
    :::column:::
        ![The WinUI and Windows App SDK logos](images/hero-wasdk.png)
    :::column-end:::
    :::column span="2":::
        **Built on the Windows App SDK**<br>
         WinUI is part of the Windows App SDK, giving you access to modern Windows APIs, consistent app behaviors, and tools that simplify development and deployment.
         <br>
         [Learn more about the Windows App SDK](../../windows-app-sdk/index.md)
    :::column-end:::    
:::row-end:::

:::row:::
    :::column:::
        ![Multiple app windows icons](images/hero-os.png)
    :::column-end:::
    :::column span="2":::
        **Powers key experiences in Windows**<br>
        Parts of the Windows shell and its built-in apps are built with WinUI. Open-source projects like [PowerToys](../../../powertoys/index.md) are also built with WinUI.
    :::column-end:::    
:::row-end:::

---

## Get started with WinUI

To get started with WinUI, try out these resources:

:::row:::
    :::column:::
        [![Hello WinUI](images/hero-hello-winui.png)](../../get-started/start-here.md)<br>
        **[Create and run a WinUI 3 project](../../get-started/start-here.md)**<br>
        Setup your development environment and build your first WinUI app.
    :::column-end:::
    :::column:::
        [![WinUI 3 Gallery](images/winui-gallery.png)](../../dev-tools/samples.md#winui-3-gallery)<br>
        **[WinUI 3 Gallery](../../dev-tools/samples.md#winui-3-gallery)**<br>
        Explore interactive examples of WinUI controls, features, and functionality.
    :::column-end:::
    :::column:::
        [![Samples icon](../../images/tile-samples.png)](../../dev-tools/samples.md)<br>
        **[Tools and samples](../../dev-tools/samples.md)**<br>
        Tools, samples, and AI-powered resources to help you apps faster.
    :::column-end:::
:::row-end:::

## Design with an AI agent

Use the [Windows design guidelines](../../design/guidelines-overview.md) and the [WinUI agent plugin](../../develop/ai-assisted/winui-agent-plugin.md) for the general design workflow. For reusable design checks and optional data-heavy interface patterns, use the [Windows LOB XAML skill](../../get-started/line-of-business/windows-lob-xaml-skill.md#choose-shared-guidance-and-lob-patterns). Apply the shared checks, select only patterns that fit your app's tasks, and record observed design-review evidence rather than treating generated XAML as a finished design.
