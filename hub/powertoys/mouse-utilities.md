---
title: Mouse Utilities in PowerToys for Windows
description: Mouse utilities in PowerToys enhance cursor functionality with Find my mouse, Mouse Highlighter, Mouse jump, and Crosshairs features for Windows users.
ms.date: 08/20/2025
ms.topic: concept-article
ms.localizationpriority: medium
no-loc: [PowerToys, Windows, Mouse, jump]
# Customer intent: As a Windows power user, I want to learn how to configure and use the Mouse utilities in PowerToys.
---

# Mouse utilities

Mouse utilities in PowerToys is a collection of features that enhance mouse and cursor functionality on Windows. These utilities help you locate your cursor, highlight mouse clicks, jump across screens, and display crosshairs for improved precision and productivity.

## CursorBrake

CursorBrake stops the cursor at the edges between monitors until you push through, so targets near an edge, like a scrollbar, a close button, or the taskbar, are easier to hit. To cross, keep pushing past the edge, or hold <kbd>Ctrl</kbd> (or the key you choose in **Cross freely while**). Outer screen edges and single-monitor setups aren't affected. You can also give a single edge its own strength, turn it off, or make it a wall that you cross only by holding that key.

:::image type="content" source="images/mouse-utilities/cursor-brake.gif" alt-text="An animated gif of the PowerToys CursorBrake feature of its Mouse Utilities.":::

### Settings

From the settings page, you can configure the following options:

| Setting | Description |
| :--- | :--- |
| Enable CursorBrake | Toggle to enable or disable CursorBrake. |
| Strength | How far you push past an edge left at **Default** before the cursor crosses, in pixels at 100% scale. Quick flicks count for less. **0** turns the resistance off. (default: 300) |
| Free return | Lets you cross straight back over an edge you just crossed, without resistance. (default: on) |
| Apply to | Choose which edges left at **Default** resist the cursor: **All edges between monitors** (default), **Side-by-side only**, or **Stacked only**. |
| Disable resistance while dragging | Lets the cursor cross freely while you hold a mouse button. (default: off) |
| Cross freely while | Hold this key to cross any edge without resistance, walls included. Options: **Holding Ctrl** (default) or **Holding Shift**. |
| Full-screen apps and games | What a monitor's edges do while a full-screen app or game fills it: **Same as other apps** (default), **Wall: cross only by holding Ctrl**, or **No resistance**. The wall uses the key set in **Cross freely while**, and dragging doesn't cross it. A full-screen app covers its whole monitor and has no title bar. |
| Edges between monitors | A map of your monitors marks each edge between them with a letter, and the list below it has a row for each edge. Set an edge to **Default**, **Custom** with its own strength, **Off**, or **Wall**, which you cross only by holding the **Cross freely while** key. **Different each way** sets each direction separately. **Show on screens** shows each edge's setting on the monitors for a few seconds. Settings for monitors that aren't connected appear under **Disconnected monitors**, where **Forget** removes them. Otherwise, they're removed 180 days after the monitors were last next to each other. |
| Excluded apps | Turns off resistance and walls while one of these apps is in front. Add one application name per line (for example, `outlook.exe`). Names match the same way as in Find My Mouse. |

## CursorWrap
CursorWrap helps you move your mouse faster by allowing the cursor to seamlessly wrap around the edges of the screen. When enabled, moving past the top, bottom, left, or right edge instantly brings the cursor back on the opposite side, reducing long mouse travel and making navigation smoother on both single- and multi-monitor setups.

:::image type="content" source="images/mouse-utilities/cursorwrap.gif" alt-text="An animated gif of the PowerToys Cursor Wrap feature of its Mouse Utilities.":::

### Settings

From the settings page, you can configure the following options:

| Setting | Description |
| :--- | :--- |
| Enable CursorWrap | Toggle to enable or disable CursorWrap. |
| Activation shortcut | The customizable keyboard command to toggle CursorWrap on or off. |
| Automatically activate on utility startup | When enabled, CursorWrap activates automatically when the utility starts. |
| Disable wrapping while dragging | Prevents the cursor from wrapping while dragging items. |
| Wrap mode | Choose between **Vertical and horizontal**, **Vertical only**, or **Horizontal only**. |
| Wrapping activation | Control when cursor wrapping occurs as the pointer reaches the screen edge. Options: **Always**, **Holding Ctrl**, or **Holding Shift**. |
| Disable wrapping when using a single monitor | Prevents the cursor from wrapping when only one monitor is connected. |

## Find My Mouse

Activate a spotlight that focuses on the cursor's position by pressing the <kbd>Ctrl</kbd> key twice, using a custom shortcut, or by shaking the mouse. Click the mouse or press any keyboard key to dismiss it. If you move the mouse while the spotlight is active, the spotlight dismisses on its own shortly after the mouse stops moving. It has an option to use a transparent spotlight with independent backdrop and spotlight opacities, boosting focus and accessibility.

:::image type="content" source="images/mouse-utilities/find-my-mouse.gif" alt-text="An animated gif of the PowerToys Find my mouse feature of its Mouse Utilities.":::

### Settings

From the settings page, you can configure the following options:

| Setting | Description |
| :--- | :--- |
| Activation method | Choose between **Press Left Ctrl twice**, **Press Right Ctrl twice**, **Shake mouse**, or **Custom shortcut**. |
| Only activate while holding the Windows key | When using the Press Left Ctrl twice or Press Right Ctrl twice activation method, requires also holding the Windows key. |
| Minimum distance to shake | Adjust sensitivity. |
| Shake detection interval (ms) | Time window used to monitor mouse movement for shake detection. Shorter intervals may detect quicker shakes. (default: 1000ms) |
| Shake sensitivity factor (percent) | Determines how far the pointer must move, relative to the screen diagonal, to count as a shake. Lower values make it more sensitive. (default: 2000) |
| Activation shortcut | The custom shortcut used to activate the spotlight. |
| Do not activate when Game Mode is on | Prevents the spotlight from being used when actively playing a game on the system. |
| Background color | The color of the spotlight backdrop. (default: #000000) Support for transparency is available, with the alpha channel controlling the backdrop opacity. |
| Spotlight color | The color of the circle that centers on the cursor. (default: #FFFFFF) Support for transparency is available. |
| Spotlight radius | The radius of the circle that centers on the cursor. (default: 100px) |
| Spotlight initial zoom | The spotlight animation's zoom factor. Higher values result in more pronounced zoom animation as the spotlight closes in on the cursor position. |
| Animation duration | Time for the spotlight animation. (default: 500ms) |
| Excluded apps | Add an application's name, or part of the name, one per line (for example, adding `Notepad` matches both `Notepad.exe` and `Notepad++.exe`; to match only `Notepad.exe` add the `.exe` extension). |

## Mouse Highlighter

Display visual indicators when the left or right mouse buttons are clicked. By default, you can turn mouse highlighting on and off with the <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> shortcut.

### Settings

![Screenshot of Mouse highlighter](images/mouse-utilities/mouse-highlighter.gif)

From the settings page, you can configure the following options:

| Setting | Description |
| :--- | :--- |
| Activation shortcut | The customizable keyboard command to turn mouse highlighting on or off. |
| Automatically activate on utility startup | When enabled, Mouse Highlighter activates automatically when the utility starts. |
| Primary button highlight color | The highlighter color for the primary mouse button. |
| Secondary button highlight color | The highlighter color for the secondary mouse button. |
| Always highlight color | The highlighter color for the mouse pointer. |
| Highlight mode | Determines how the cursor is highlighted. **Spotlight** dims the screen to spotlight the cursor. **Circle highlight** highlights the cursor with a circle, while keeping the rest of the screen unaffected. |
| Radius | The radius of the highlighter, measured in pixels. |
| Fade delay | How long it takes before a highlight starts to disappear, measured in milliseconds. |
| Fade duration | Duration of the disappear animation, measured in milliseconds. |

## Mouse jump

![Screenshot of Mouse jump](images/mouse-utilities/mouse-jump.gif)

Mouse jump allows moving the mouse pointer long distances on a single screen or across multiple screens.

| Setting | Description |
| :--- | :--- |
| Activation shortcut | The customizable keyboard command to activate the mouse jump. |
| Thumbnail Size | Constrains the thumbnail image to a maximum size. The default size is 1600x1200 pixels. |
| Appearance | Expand this section to adjust the popup appearance by customizing the colors, borders, spacing, and more. |

## Mouse pointer crosshairs

![Screenshot of Crosshairs](images/mouse-utilities/crosshairs.png)

Mouse Pointer Crosshairs draws crosshairs centered on the mouse pointer. This feature is particularly useful for users with visual impairments or those who need enhanced cursor visibility for precision tasks.

Gliding cursor is an accessibility feature that lets you position and click the mouse pointer using only a keyboard shortcut. Each press of <kbd>Win</kbd>+<kbd>Alt</kbd>+<kbd>.</kbd>, or your custom shortcut, advances the sequence:

1. Start moving the pointer horizontally.
1. Slow the horizontal movement for more precise positioning.
1. Set the horizontal position and start moving vertically.
1. Slow the vertical movement for more precise positioning.
1. Set the final position and click.

Press <kbd>Esc</kbd> at any time to cancel.

:::image type="content" source="images/mouse-utilities/gliding-cursor.png" lightbox="images/mouse-utilities/gliding-cursor.gif" alt-text="An animated gif of the PowerToys gliding cursor feature of its Mouse Utilities.":::

| Setting | Description |
| :--- | :--- |
| Activation shortcut | The customizable keyboard command to turn mouse crosshairs on or off. |
| Automatically activate on utility startup | When enabled, Mouse Pointer Crosshairs activates automatically when the utility starts. |
| Color | The color for the crosshairs. |
| Opacity | (default: 75%) |
| Center radius | (default: 20px) |
| Crosshairs thickness | (default: 5px) |
| Border color | The color for the crosshair borders. |
| Border size | Size of the border, in pixels. |
| Orientation | Choose between **Horizontal**, **Vertical**, or **Vertical and Horizontal** (default). |
| Automatically hide crosshairs when the mouse pointer is hidden | |
| Fix crosshairs length | |
| Crosshairs fixed length (px) | |
| Gliding cursor | The customizable keyboard shortcut used to start and advance the gliding cursor sequence. |
| Gliding cursor: Initial line speed | Adjusts the speed when horizontal or vertical movement begins. |
| Gliding cursor: Reduced line speed | Adjusts the speed after slowing movement with a second shortcut press. |

[!INCLUDE [install-powertoys.md](../includes/install-powertoys.md)]
