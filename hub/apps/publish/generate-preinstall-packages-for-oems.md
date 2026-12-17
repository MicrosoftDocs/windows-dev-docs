---
description: If your developer account has been granted the appropriate permissions, you can generate and download preinstall packages so that an OEM can include your app in their OS image.
title: Generate preinstall packages for OEMs
ms.assetid: AC3A45E8-7BBD-44E9-B2D3-B74B7C9B2BC9
ms.date: 12/17/2026
ms.topic: how-to
keywords: windows 10, uwp
ms.localizationpriority: medium
---
# Generate preinstall packages for OEMs

If your developer account has been granted the appropriate permissions, you can generate and download preinstall packages so that an OEM can include your app in their OS image. Preinstall permissions are only enabled on developer accounts that are sponsored by OEMs.

## Important preinstall policy & limitations

Preinstall apps must be certified through [Partner Center](https://partner.microsoft.com/dashboard) to have the latest Store license so that they are able to connect to the Store and receive app updates.

Any app that is preinstalled must be and remain free in all markets.

## Generating preinstall packages

Once an account has been enabled with preinstall permissions, complete the following steps:

1. In Partner Center, navigate to the app that is to be preinstalled.
1. In the left navigation menu, expand **App management** and select **Current packages**.
1. In the **Request packages for OS preinstallation** section, select **Enable downloadable packages**.
1. In the confirmation dialog will, select **Enable**.
1. Find the package that you want to download and select the appropriate **Generate package** link.

    > [!NOTE]
    > Generation time for preinstall packages will vary depending on the size of the package you have selected. You can leave this page and come back later, or you can leave the page open while your package is being generated.

1. After the package has been generated, a link to **Download package** will appear. Select this link to download the .zip file.

You can then provide the .zip file to the OEM for inclusion in their OS image.

For the OEM steps to provision the app, its dependencies, and its license into a Windows image, see [Preinstall apps using DISM](/windows-hardware/manufacture/desktop/preinstall-apps-using-dism).

## Support

If you have further questions about generating preinstall packages, please email <storeops@microsoft.com>.
