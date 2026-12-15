---
title: Devices and sensors
description: Learn how WinUI 3 and other Windows App SDK apps use Windows Runtime and Win32 APIs from the Windows SDK to work with devices and sensors.
ms.topic: article
ms.date: 12/15/2026
keywords: 
---

# Devices and sensors

This article explains how to use devices and sensors in WinUI 3 and other Windows App SDK apps, and links to guidance for each scenario.

The [Windows App SDK](../windows-app-sdk/index.md) doesn't include separate device or sensor APIs. Instead, your app calls the Windows Runtime APIs in the [Windows SDK](../windows-sdk/index.md) directly, such as the APIs in the `Windows.Devices.Sensors`, `Windows.Devices.Enumeration`, `Windows.Devices.Bluetooth`, and `Windows.Devices.Power` namespaces. These are the same APIs that UWP apps use, and they're the recommended starting point for WinUI 3 apps.

## Use device and sensor APIs in a WinUI 3 app

Before you use the articles in this section, check the following requirements. They differ from the UWP guidance that some older articles assume.

- **Project setup**: A C# project must target a Windows-specific target framework moniker (TFM), such as `net8.0-windows10.0.19041.0`, to call Windows Runtime APIs. Projects created from the WinUI 3 templates already do this. C++ projects use C++/WinRT. For details, see [Call Windows Runtime APIs in desktop apps](../desktop/modernize/winrt-apis-desktop-apps.md).
- **Capabilities and packaging**: Some devices, such as Bluetooth devices, cameras, and location sensors, require a device capability declaration in *Package.appxmanifest* when your app is packaged. Unpackaged apps don't use a package manifest. Some Windows Runtime APIs also require [package identity](../desktop/modernize/package-identity-overview.md). For details, see [Enable device capabilities](devices-sensors/enable-device-capabilities.md).
- **Threading**: Sensor and device events, such as `ReadingChanged`, are raised on a background thread. To update UI from an event handler, use `Microsoft.UI.Dispatching.DispatcherQueue`, not the UWP `CoreDispatcher`.
- **Window handles**: WinUI 3 apps don't have a `CoreWindow`. APIs that show system UI, such as `PrintManager` and `DevicePicker`, must be associated with your app's window handle (HWND). For details, see [Display WinRT UI objects that depend on CoreWindow](ui/display-ui-objects.md) and [Retrieve a window handle (HWND)](ui/retrieve-hwnd.md).

The following C# example shows the basic pattern for reading a sensor from a WinUI 3 page that contains a `TextBlock` named `xAxisText`. For a complete walkthrough, see [Use the accelerometer](devices-sensors/use-the-accelerometer.md).

```csharp
using Microsoft.UI.Dispatching;
using Windows.Devices.Sensors;

// Get the default sensor. GetDefault returns null when the device has no accelerometer.
Accelerometer? accelerometer = Accelerometer.GetDefault();

if (accelerometer != null)
{
    accelerometer.ReadingChanged += (sender, args) =>
    {
        // ReadingChanged is raised on a background thread, so update UI on the UI thread.
        DispatcherQueue.TryEnqueue(DispatcherQueuePriority.Normal, () =>
        {
            xAxisText.Text = $"{args.Reading.AccelerationX:0.00}";
        });
    };
}
```

## Windows Runtime APIs

The following articles describe device and sensor features that are available through Windows Runtime APIs in the Windows SDK.

| Article | Description |
|---------|-------------|
| [Enumerate devices](devices-sensors/enumerate-devices.md) | Learn how to find devices that are internally connected to the system, externally connected, or detectable over wireless or networking protocols. |
| [Sensors](devices-sensors/sensors.md) | Learn how to access sensors such as accelerometers, compasses, and gyrometers. |
| [Bluetooth](devices-sensors/bluetooth.md) | Learn how to integrate classic Bluetooth (RFCOMM) and Bluetooth Low Energy (LE) into your apps. |
| [Printing and scanning](devices-sensors/printing-and-scanning.md) | Learn how to print and scan from a WinUI 3 app, including the window handle interop that printing requires. |
| [Get battery information](devices-sensors/get-battery-info.md) | Learn how to get detailed battery information, including the charge, capacity, and status of a battery or aggregate of batteries. |
| [Enable device capabilities](devices-sensors/enable-device-capabilities.md) | Learn which device capabilities to declare in your app package manifest, and how capabilities apply to packaged and unpackaged apps. |
| [3D printing (UWP)](/windows/uwp/devices-sensors/3d-printing) | Learn how to add 3D printing functionality to your app. This article is written for UWP apps. In a WinUI 3 app, replace `CoreWindow`-based calls by following [Display WinRT UI objects that depend on CoreWindow](ui/display-ui-objects.md). |

## Win32 APIs

The following articles describe device and sensor features that are available through Win32 (C++ and COM) APIs in the Windows SDK. Use these APIs when your app needs functionality that the Windows Runtime APIs don't provide, or when you're adding device support to existing Win32 C++ code.

| Article | Description |
|---------|-------------|
| [Sensor API](/windows/win32/sensorsapi/portal) | Learn how to access sensor data using Win32 APIs. |
| [Printing](/windows/win32/printdocs/printdocs-printing) | Learn how to print documents using Win32 APIs. |
| [Power management](/windows/win32/power/power-management-portal) | Learn how to access power management features using Win32 APIs. |

## .NET features

The .NET SDK also provides APIs related to device scenarios for WPF and Windows Forms apps.

| Article | Description |
|---------|-------------|
| [Printing and print system management (WPF)](/dotnet/framework/wpf/advanced/printing-and-print-system-management)  | Learn how to print documents using .NET APIs for WPF apps. |
| [Print support (Windows Forms)](/dotnet/framework/winforms/advanced/windows-forms-print-support) | Learn how to print documents using .NET APIs for Windows Forms apps. |
| [Power management in Windows Forms](/dotnet/framework/winforms/advanced/power-management-in-windows-forms) | Learn how to access power management features using .NET APIs for Windows Forms apps. |

## See also

- [Improve power consumption and battery life](/windows/apps/develop/performance/power)
- [Optimize background activity](/windows/apps/develop/performance/optimize-background-activity)
- [Hyper-V technology overview](/windows-server/virtualization/hyper-v/hyper-v-technology-overview)
- [Windows Subsystem for Linux documentation](/windows/wsl/)
