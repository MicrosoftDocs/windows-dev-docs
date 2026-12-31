---
title: Remap Keys and Shortcuts with PowerToys Keyboard Manager
description: Learn how to use PowerToys Keyboard Manager to remap keys and shortcuts, insert text, open apps and URLs, or disable input.
author: GrantMeStrength
ms.author: jken
ms.date: 12/16/2026
ms.topic: concept-article
ms.localizationpriority: medium
no-loc: [PowerToys, Windows, File Explorer, Keyboard Manager, Spotify]
# Customer intent: As a Windows power user, I want to learn how to use the PowerToys Keyboard Manager utility to remap keys on my keyboard.
---

# Keyboard Manager utility

PowerToys Keyboard Manager enables you to reassign keys and shortcuts and map them to other keys, shortcuts, or text.

For example, you can exchange the letter <kbd>A</kbd> for the letter <kbd>B</kbd> on your keyboard. When you press the <kbd>A</kbd> key, a `B` appears.

![Keyboard Manager editor showing key, shortcut, text, and program remappings](images/keyboard-manager/keyboard-manager-editor.png)

You can exchange shortcut key combinations. For example: The shortcut key <kbd>Ctrl</kbd>+<kbd>C</kbd> will copy text in many applications. With PowerToys Keyboard Manager utility, you can swap that shortcut for <kbd>⊞ Win</kbd>+<kbd>C</kbd>. Now, <kbd>⊞ Win</kbd>+<kbd>C</kbd> will copy text. If you do not specify a targeted application in PowerToys Keyboard Manager, the shortcut exchange will be applied globally across Windows.

You can also exchange a key or shortcut for an arbitrary Unicode text sequence. For example, you can exchange the letter <kbd>H</kbd> for the text `Hello!`. When you press the <kbd>H</kbd> key, `Hello!` is inserted. Similarly, you can use the shortcut <kbd>Ctrl</kbd>+<kbd>G</kbd> to send text, such as `Hello from shortcut!`.

PowerToys Keyboard Manager must be enabled (with PowerToys running in the background) for remapped keys and shortcuts to be applied. If PowerToys is not running, key remapping will no longer be applied.

<a id="keys-that-cannot-be-remapped"></a>
> [!IMPORTANT]
> There are some shortcut keys that are reserved by the operating system or cannot be replaced. Keys that cannot be remapped include:
>
> - <kbd>⊞ Win</kbd>+<kbd>L</kbd> and <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Del</kbd> cannot be remapped as they are reserved by the Windows OS.
> - The <kbd>Fn</kbd> (function) key cannot be remapped (in most cases). The <kbd>F1</kbd> ~ <kbd>F12</kbd> (and <kbd>F13</kbd> ~ <kbd>F24</kbd>) keys can be mapped.
> - <kbd>Pause</kbd> will only send a single key-down event. So mapping it against the backspace key, for instance, and pressing and holding will only delete a single character.
> - <kbd>⊞ Win</kbd>+<kbd>G</kbd> often opens the Xbox Game Bar, even when reassigned. Game Bar can be disabled in [Windows Settings](ms-settings:gaming-gamebar).

## Open the Keyboard Manager editor

Starting in PowerToys 0.100, new installations use the redesigned Keyboard Manager editor by default. The editor provides one view for managing key, shortcut, text, app, and URL remappings.

To open the editor:

1. Open PowerToys Settings and select **Keyboard Manager**.
1. Make sure the **Keyboard Manager** toggle is on.
1. If the classic editor options appear, turn on **Try the new editor**.
1. Select **Open editor**.

The default shortcut for opening the editor is <kbd>⊞ Win</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd>. You can change this shortcut on the Keyboard Manager settings page. To use the classic editor instead, select **Switch back to the classic editor**.

## Create a remapping

To create a key or shortcut remapping:

1. In the Keyboard Manager editor, select **Add new remapping**.
1. Under **Trigger**, select the key control, and then press the key or shortcut that you want to remap.
1. Under **Action**, choose what the trigger sends or opens, and then configure the action.
1. Select **Save**.

After you record a key or shortcut, you can select any recorded key to replace it from a list. This option lets you choose a key that isn't present on your physical keyboard.

![Add or edit a Keyboard Manager remapping by configuring its trigger and action](images/keyboard-manager/keyboard-manager-edit-remapping.png)

The editor groups saved remappings by action. Use the switch next to a remapping to turn it off temporarily without deleting it. Select a remapping to edit it, or select its ellipsis (`...`) menu to delete it.

### Remapping keys

To remap a key, record the key under **Trigger**. Under **Action**, select **Remap to key or shortcut**, and then record the key that you want the trigger to send. Note that some keyboard keys send a shortcut rather than a single key.

For example, to press <kbd>A</kbd> and have `B` appear:

| Trigger | Action |
| :--- | :--- |
| `A` | `B` |

To swap key positions between the <kbd>A</kbd> and <kbd>B</kbd> keys, add another remapping with:

| Trigger | Action |
| :--- | :--- |
| `B` | `A` |

> [!NOTE]
> Some keys in the list might not be present on your keyboard. For example, <kbd>Start App 1</kbd> works only on keyboards that have a corresponding physical key, and <kbd>IME Mode Change</kbd> works only on keyboards that support Input Method Editors (IME).

### Remapping a key to a shortcut

To remap a key to a shortcut, record the key under **Trigger**. Under **Action**, select **Remap to key or shortcut**, and then record the shortcut.

For example, to press the <kbd>Ctrl</kbd> key and have it result in `⊞ Win` + `←` (left arrow):

| Trigger | Action |
| :--- | :--- |
| `Ctrl` | `⊞ Win` + `←` |

> [!IMPORTANT]
> Key remapping will be maintained even if the remapped key is used inside another shortcut. The order of key press matters in this scenario as the action is executed during key-down, not key-up. For example, pressing <kbd>Ctrl</kbd>+<kbd>C</kbd> would result as `⊞ Win` + `left arrow` + `C`. Pressing the <kbd>Ctrl</kbd> key will first execute `⊞ Win` + `left arrow`. Pressing the <kbd>C</kbd> key first will execute `C` + `⊞ Win` + `left arrow`.

### Remapping a key to text

To remap a key to arbitrary Unicode text, record the key under **Trigger**. Under **Action**, select **Insert text**, and then enter the text in **Text to type**.

For example, to press the <kbd>H</kbd> key and have it result in `Hello!`:

| Trigger | Action |
| :--- | :--- |
| `H` | `Hello!` |

### Remapping shortcuts

To remap a shortcut, record the shortcut under **Trigger**. Under **Action**, select **Remap to key or shortcut**, and then record the new shortcut.

For example, the shortcut <kbd>Ctrl</kbd>+<kbd>C</kbd> copies selected text. To remap that shortcut to use the <kbd>Alt</kbd> key, rather than the <kbd>Ctrl</kbd> key:

| Trigger | Action |
| :--- | :--- |
| `Alt` + `C` | `Ctrl` + `C` |

Shortcut triggers must follow these rules:

- Shortcuts must begin with a modifier key: <kbd>Ctrl</kbd>, <kbd>Shift</kbd>, <kbd>Alt</kbd>, or <kbd>⊞ Win</kbd>
- Shortcuts must end with an action key (all non-modifier keys): A, B, C, 1, 2, 3, etc.
- Shortcuts can't exceed five keys.

#### Shortcuts with chords

You can create a shortcut with one or more modifiers and two non-modifier keys. This type of shortcut is called a chord. In the remapping dialog, make sure **Allow chords** is selected, and then record the shortcut under **Trigger**. This option is selected by default.

For example, you can create shortcuts using a chord based on 'V' for **V**olume **U**p and **V**olume **D**own like this:

| Trigger | Action |
| :--- | :--- |
| `Shift` + `Ctrl` + `V` , `U` | `Volume Up` |
| `Shift` + `Ctrl` + `V` , `D` | `Volume Down` |

Chords are handy if you have a number of shortcuts that are similar, and it makes sense to have them all start with the same non-modifier key.

### Remap a shortcut to a single key

To remap a shortcut to a single key, record the shortcut under **Trigger**. Under **Action**, select **Remap to key or shortcut**, and then record the single key.

For example, to replace the shortcut <kbd>⊞ Win</kbd>+<kbd>←</kbd> (left arrow) with a single key press **Alt**:

| Trigger | Action |
| :--- | :--- |
| `⊞ Win` + `←` | `Alt` |

> [!IMPORTANT]
> Shortcut remapping will be maintained even if the remapped key is used inside another shortcut. The order of key press matters in this scenario as the action is executed during key-down, not key-up. For example: pressing <kbd>⊞ Win</kbd>+<kbd>←</kbd>+<kbd>Shift</kbd> would result in `Alt` + `Shift`.

### Remap a shortcut to text

To replace the shortcut <kbd>Ctrl</kbd>+<kbd>G</kbd> with `Hello!`, record the shortcut under **Trigger**. Under **Action**, select **Insert text**, and then enter the text in **Text to type**:

| Trigger | Action |
| :--- | :--- |
| `Ctrl` + `G` | `Hello!` |

### Remap a shortcut to start an app

To start an app with a shortcut, record the shortcut under **Trigger**, and then select **Open app** under **Action**.

| Option | Meaning  |
| :--- | :--- |
| Program path | The path to an executable. Environment variables are expanded. |
| Arguments (optional) | Arguments to send to the app. |
| Start in directory (optional) | The working directory in which to start the app. |
| Run as | The elevation level for the app: **Normal**, **Elevated**, or **Different user**. |
| If already running | The action to take if the app is already running: **Show window**, **Start another**, **Do nothing**, **Close**, or **End task**. |
| Window visibility | How the app window appears: **Normal**, **Hidden**, **Minimized**, or **Maximized**. |

The first time you use a shortcut that's set to run an app as **Elevated**, Keyboard Manager asks you to confirm before it starts the app. If it can't verify the program, the confirmation includes a warning. After you confirm, Windows requests elevation, even if PowerToys is already running as administrator. If you cancel either prompt, nothing starts, and the next time you press the shortcut, Keyboard Manager asks again.

Keyboard Manager remembers your confirmation until Keyboard Manager restarts. If you change the shortcut's mapping, it asks again the next time you use the shortcut. Whether Windows shows a User Account Control prompt on later launches depends on your Windows settings and whether PowerToys is running as administrator.

### Remap a shortcut to open a URI

To open a URI with a shortcut, record the shortcut under **Trigger**. Under **Action**, select **Open URL**, and then enter the URI in **URL to open**. See [Launch an app with a URI](/windows/uwp/launch-resume/launch-app-with-uri) for examples.

### Disable a key or shortcut

To prevent a key or shortcut from sending input, record it under **Trigger**, and then select **Disable key or shortcut** under **Action**.

This action differs from turning off a remapping. The **Disable key or shortcut** action suppresses the recorded input while the remapping is on. The switch in the editor turns the entire remapping on or off.

### App-specific shortcuts

Keyboard Manager enables you to limit a shortcut remapping to a specific app rather than applying it globally. In the remapping dialog, select **Only apply to a specific app**, and then enter the app's process name.

For example, in the Outlook email app, <kbd>Ctrl</kbd>+<kbd>E</kbd> searches for an email. To use <kbd>Ctrl</kbd>+<kbd>F</kbd> instead, remap the shortcut and enter `outlook.exe` in **App name**.

You can remap the same trigger both globally and for a specific app. In the app you specify, the app-specific remapping applies. Keyboard Manager reports a duplicate remapping only when two remappings of the same trigger target the same app, or when both are global. App names aren't case-sensitive.

Keyboard Manager uses process names, not application names, to target apps. For example, use `msedge.exe` for Microsoft Edge. To find an app's process name, open Command Prompt and enter `tasklist`. You can also enter `Get-Process` in PowerShell and add `.exe` to the reported process name. Below are process names for several popular apps.

| Application     | Process name from `tasklist` |
| :---            | :---                         |
| Microsoft Edge  | msedge.exe                   |
| OneNote         | onenote.exe                  |
| Outlook         | outlook.exe                  |
| Teams           | ms-teams.exe                 |
| Adobe Photoshop | Photoshop.exe                |
| File Explorer   | explorer.exe                 |
| Spotify Music   | spotify.exe                  |
| Google Chrome   | chrome.exe                   |
| Excel           | excel.exe                    |
| Word            | winword.exe                  |
| Powerpoint      | powerpnt.exe                 |

> [!NOTE]
> If you use `tasklist` from the Command Prompt to get the list of processes, the process name will be listed in the **Image Name** column. The process names in `Get-Process` will not include the `.exe` file extensions. These process names do not match the process names in Windows **Task Manager** window.

## Select a key for remapping

Select the key control under **Trigger** or **Action** to start recording, and then press the key or shortcut. Select the control again to stop recording.

After recording, select an individual key to replace it from the list.

## Orphaning keys and how to fix them

Orphaning a key means that you mapped it to another key and no longer have anything mapped to it. For example, if you remap `A` to `B`, no key produces `A`. To fix this issue, create another remapping that produces `A`.

## Frequently asked questions about keyboard remapping

### I remapped the wrong keys, how can I stop it quickly?

For key remapping to work, PowerToys must be running in the background and Keyboard Manager must be enabled. To stop remapped keys, close PowerToys or disable Keyboard Manager in the PowerToys settings.

### Can I use Keyboard Manager at my log-in screen?

No, Keyboard Manager is only available when PowerToys is running and doesn't work on any password screen, including while Run As Admin.

### Do I have to restart my computer or PowerToys for the remapping to take effect?

No. A remapping takes effect immediately after you select **Save**.

### Where are the Mac/Linux profiles?

Currently Mac and Linux profiles aren't included.

### Will this work on video games?

We suggest that you avoid using Keyboard Manager when playing games as it may affect the game's performance. It will also depend on how the game accesses your keys. Certain keyboard APIs do not work with Keyboard Manager.

### Will remapping work if I change my input language?

Yes it will. Right now, if you remap <kbd>A</kbd> to <kbd>B</kbd> on English (US) keyboard and then change the language setting to French, typing <kbd>A</kbd> on the French keyboard (<kbd>Q</kbd> on the English US physical keyboard) would result in `B`, this is consistent with how Windows handles multilingual input.

### Can I have different key mappings across multiple keyboards?

Currently, no. We aren't aware of an API where we can see the input and which device it came from. The typical use case here is a laptop with an external keyboard connected.

### I see keys listed in the drop down menus that don't work. Why is that?

Keyboard Manager lists mappings for all known physical keyboard keys. Some of these mappings may not be available on your keyboard as there may not be a physical key to which it corresponds. For instance, the <kbd>Start App 1</kbd> option shown below is only available on keyboards that physically have a <kbd>Start App 1</kbd> key. Trying to map to and from this key on a keyboard that does not support the <kbd>Start App 1</kbd> key will result in undefined behavior.

## Troubleshooting keyboard remapping issues

If you have tried to remap a key or shortcut and are having trouble, it could be one of the following issues:

- **Run As Admin:** Remapping won't work on an app or window if that window is running in administrator (elevated) mode and PowerToys is not running as administrator. Try [running PowerToys as an administrator](administrator.md).
- **Not intercepting keys:** Keyboard Manager intercepts keyboard hooks to remap your keys. Some apps that also do this can interfere with Keyboard Manager. To fix this, go to the settings, disable and re-enable Keyboard Manager.

## Known Issues

- Keyboard Manager shouldn't be used when playing video games. Keyboard Manager interception of key presses currently will impact the FPS.
- [Remapping keys like Win, Ctrl, Alt or Shift may break gestures and some special keys](https://github.com/microsoft/PowerToys/issues/3703)
- AltGr and Ctrl+Alt gives issues, since AltGr behaves as (L)Ctrl + (R)Alt and remapping one of these keys can break the function.
- Note that some keyboard keys actually send a shortcut. Common examples are the Office key (Win+Ctrl+Alt+Shift) and the Copilot key (Win + C or Left-Shift + Windows key + F23).

See the list of all [open keyboard manager issues](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3A%22Product-Keyboard+Shortcut+Manager%22).

## Application compatibility

| Application | Issue | Why / Possible workaround |
| :--- | :--- | :--- |
| Avid Pro Tools (2020) | [#7396](https://github.com/microsoft/PowerToys/issues/7396) | They use a lower level hook, possibly driver based |
| Microsoft Mouse and Keyboard Center | [#7328](https://github.com/microsoft/PowerToys/issues/7328) | See [comment](https://github.com/microsoft/PowerToys/issues/7328#issuecomment-730046147) |

[!INCLUDE [install-powertoys.md](../includes/install-powertoys.md)]
