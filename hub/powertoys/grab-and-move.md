---
title: PowerToys Grab And Move utility for Windows
description: Learn how to use PowerToys Grab And Move to move and resize windows by holding a modifier key and dragging anywhere inside the window.
ms.date: 12/09/2026
ms.topic: concept-article
no-loc: [PowerToys, Windows, Grab And Move, Win, Alt]
# Customer intent: As a Windows power user, I want to learn about the Grab And Move utility in PowerToys so I can move and resize windows quickly without aiming for the title bar or window edges.
---

# Grab And Move utility

PowerToys Grab And Move lets you move and resize windows by holding a modifier key (<kbd>Alt</kbd> or <kbd>⊞ Win</kbd>) and dragging anywhere inside the window. Left-click drag moves the window, right-click drag resizes it from the nearest edge or corner—no need to aim for the title bar or thin window borders.

:::image type="content" source="images/grab-and-move/GrabAndMove.gif" alt-text="Animated GIF of the Grab And Move utility moving a window with a modifier key and mouse drag, then resizing from the nearest edge.":::

## Move a window

While Grab And Move is enabled, hold the activation modifier key (<kbd>Alt</kbd> by default) and drag with the **left** mouse button anywhere inside the window. The window follows the cursor until you release the mouse button.

## Resize a window

### Resize from the nearest edge or corner

Hold the activation modifier key and drag with the **right** mouse button. Grab And Move resizes the window from the edge or corner nearest where you started dragging, so you can resize from any side without having to aim for the window border.

### Resize from the opposite edge or corner

Hold the activation modifier key and the **opposite-edge resize modifier** (**Ctrl** by default), then drag with either mouse button. Grab And Move resizes the edge or corner opposite the one nearest where you started dragging, keeping the nearby side fixed.

For example, drag down and right near the upper-left corner to shrink the window from the bottom-right while keeping the upper-left corner in place. This helps you shrink oversized windows when the far side is off-screen. The resize mode stays fixed until the gesture ends, even if you release the additional modifier.

In Settings, choose **Ctrl**, **Shift**, or **Disabled** for **Opposite-edge resize modifier**. Disabling this gesture doesn't disable ordinary movement or resizing.

> [!NOTE]
> Choose modifiers that don't conflict with your input-language or application shortcuts. Alt+Shift can switch input languages, Ctrl+Shift can switch keyboard layouts, and Ctrl+Alt can be used by applications. Grab And Move doesn't disable these keyboard shortcuts when you aren't dragging.

> [!NOTE]
> Grab And Move may not work reliably with some touchpads.

## Settings

Grab And Move has the following settings:

| Setting | Description |
| :--- | :--- |
| **Activation modifier key** | Choose **Alt** or **Windows key** as the modifier you hold to activate move and resize gestures. |
| **Prevent Alt from activating the window menu after a drag or resize operation** | When **Alt** is the modifier key, suppresses the window menu that would normally appear when releasing the Alt key. |
| **Resize windows with the modifier key** | Enable nearest-edge resizing with the activation modifier and right-drag, and opposite-edge resizing with the additional modifier and either mouse button. Turning this off disables both resize modes. |
| **Opposite-edge resize modifier** | Choose **Ctrl** (default), **Shift**, or **Disabled**. Hold the selected key together with the activation modifier and drag with either mouse button to resize the opposite edge or corner. |
| **Do not activate when Game Mode is on** | Prevents the feature from being activated when actively playing a game on the system. |
| **Show window geometry** | Displays the window position and size on the overlay during drag and resize operations. |
| **Excluded apps** | Excludes an application from being moved or resized by Grab And Move. Add one application name per line. |
| **Excluded apps (for modifier)** | Prevents Grab And Move from processing the modifier key while an excluded application is in the foreground, so the app receives the key as usual. Add one application name per line (for example, `game.exe`). |

[!INCLUDE [install-powertoys.md](../includes/install-powertoys.md)]
