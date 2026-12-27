---
title: PowerRename Utility for Windows - Bulk File Renaming Tool
description: PowerRename is a Windows utility that enables bulk file renaming with regex support. Rename multiple files at once, preview changes, and undo operations easily.
ms.custom: copilot-scenario-highlight
ms.date: 12/27/2026
ms.topic: concept-article
ms.localizationpriority: medium
no-loc: [PowerRename, Windows, File Explorer, regex, Boost]
# Customer intent: As a Windows power user, I want to learn how to use the PowerToys PowerRename utility to rename multiple files at once.
---

# PowerRename utility for Windows

PowerRename is a Windows bulk renaming tool that enables you to quickly rename multiple files at once. This PowerToys utility helps you:

- Modify the file names of a large number of files, without giving all of the files the same name.
- Perform a search and replace on a targeted section of file names.
- Perform a regular expression rename on multiple files.
- Check the expected rename results in a preview window before finalizing a bulk rename.
- Undo a rename operation after it is completed.

> [!TIP]
> You can use AI assistance to [create regular expressions to use in PowerRename with Copilot](#ask-copilot-for-help-with-regular-expressions).

## Demo

In this demo, all instances of the file name "foo" are replaced with "foobar". Since all the files are uniquely named, this would have taken a long time to complete manually one-by-one. PowerRename enables a single bulk rename. Notice that the Explorer's "Undo Rename" (Ctrl+Z) command makes it possible to undo the last change.

![PowerRename Demo](images/powerrename/demo.gif)

## PowerRename window

After selecting files in Windows File Explorer, right-click and select **Rename with PowerRename** (which will appear only if enabled in PowerToys). The selected items will be displayed, along with search and replace values, a list of options, and a preview pane displaying results of the search and replace values entered.

![PowerRename Menu screenshot](images/powerrename/menu.png)

### Search for

Enter text or a [regular expression](https://wikipedia.org/wiki/Regular_expression) to find the files in your selection that contain the criteria matching your entry. You'll see the matching items in the *Preview* pane.

### Replace with

Enter text to replace the *Search for* value entered previously. You can see the original file name and renamed file name in the *Preview* pane.

### Use regular expressions

If selected, the Search value will be interpreted as a [regular expression](https://wikipedia.org/wiki/Regular_expression) (regex). The Replace value can also contain regex variables (see [examples below](#regular-expressions)). If cleared, the Search value will be interpreted as plain text to be replaced with the text in the Replace field.

For more information regarding the **Use Boost library** option in the settings menu for extended regex functionalities, see the [regular expressions section](#regular-expressions).

### Match all occurrences

If selected, all matches of the text in the *Search* field will be replaced with the Replace text. Otherwise, only the first instance of the *Search for* text in the file name will be replaced.

For example, given the file name: `powertoys-powerrename.txt`:

- Search for: `power`
- Rename with: `super`

The value of the renamed file would result in:

- Match all occurrences cleared: `supertoys-powerrename.txt`
- Match all occurrences selected: `supertoys-superrename.txt`

### Case sensitive

If selected, the text specified in the *Search* field will only match text in the items if the text is the same case. Case matching will be insensitive by default.

### Apply to: Filename only

Only the file name is modified by the operation. For example: `txt.txt` → `NewName.txt`.

### Apply to: Extension only

Only the file extension is modified by the operation. For example: `txt.txt` → `txt.NewExtension`.

### Include files

Clearing causes files to not be included in the operation.

### Include folders

Clearing causes folders to not be included in the operation.

### Include subfolders

Clearing causes files within folders to not be included in the operation. By default, all subfolder items are included.

### Text formatting

Choose between four options to either convert items to be all lowercase, all uppercase, title case (first character of sentence is capitalized), or capitalize every word.

### Enumerate items

To number files starting at 1 and keep their extensions, select the files in File Explorer and open PowerRename.

1. Under **Apply to**, select **Filename only** and make sure **Include files** is on.
1. Select **Use regular expressions**. In **Search for**, enter `^.+$` to match the entire name without the extension.
1. Under **Text formatting**, make sure the **Enumeration features** button is on. In **Replace with**, enter `${start=1}`.
1. Check the **Renamed** column before you select **Apply**. For example, if the files appear in the order `beach.jpg`, `city.jpg`, and `park.jpg`, you should see `1.jpg`, `2.jpg`, and `3.jpg`.

Use these patterns to customize the counter in **Replace with**.

| Variable pattern | Explanation                                                            |
|:-----------------|:-----------------------------------------------------------------------|
| `${}`            | A simple counter that will start from zero for the first renamed file. |
| `${increment=X}` | A counter with a customized incrementer value.                         |
| `${padding=X}`   | A counter with a specified number of leading zeroes for the number.    |
| `${start=X}`     | A counter with a customized initial value.                             |

You can also use multiple counters in the same replace string and combine customizations.

For example, given a *Search* text `a` and a set of files:

- a.jpg
- ab.jpg
- abc.jpg

A *Replace with* text `Image_${padding=4;increment=2;start=10}_` would produce the following:

- Image_0010_.jpg
- Image_0012_b.jpg
- Image_0014_bc.jpg

### Random string values

If selected, you can use the following patterns as part of the *Replace with* text:

| Variable pattern    | Explanation                                                                                |
| :------------------ | :----------------------------------------------------------------------------------------- |
| `${rstringalnum=X}` | Random string with uppercase letters, lowercase letters and 0-9 digits, customized length. |
| `${rstringalpha=X}` | Random string with uppercase letters and lowercase letters, customized length.             |
| `${rstringdigit=X}` | Random string with 0-9 digits, customized length.                                          |
| `${ruuidv4}`        | Random UUID according to v4 specification.                                                 |

By default, random string values created are mixed case. You can adjust the generating behavior with the general [text formatting options that PowerRename provides](#text-formatting).

If you wish to create UUID values with braces, you can add `{` and `}` to the *Replace with* input in combination with the ruuidv4 pattern accordingly: `{${ruuidv4}}`.

## Replace using file creation date and time

The creation date and time attributes of a file can be used in the *Replace with* text by entering a variable pattern according to the table below. Selecting the tooltip in the *Replace with* field allows you to view and select from the supported patterns.

| Variable pattern | Explanation |
| :---             | :--- |
| `$YYYY`          | Year, represented by a full four or five digits, depending on the calendar used. |
| `$YY`            | Year, represented only by the last two digits. A leading zero is added for single-digit years. |
| `$Y`             | Year, represented only by the last digit. |
| `$MMMM`          | Name of the month. |
| `$MMM`           | Abbreviated name of the month. |
| `$MM`            | Month, as digits with leading zeros for single-digit months. |
| `$M`             | Month, as digits without leading zeros for single-digit months. |
| `$DDDD`          | Name of the day of the week. |
| `$DDD`           | Abbreviated name of the day of the week. |
| `$DD`            | Day of the month, as digits with leading zeros for single-digit days. |
| `$D`             | Day of the month, as digits without leading zeros for single-digit days. |
| `$hh`            | Hours, with leading zeros for single-digit hours. |
| `$h`             | Hours, without leading zeros for single-digit hours. |
| `$mm`            | Minutes, with leading zeros for single-digit minutes. |
| `$m`             | Minutes, without leading zeros for single-digit minutes. |
| `$ss`            | Seconds, with leading zeros for single-digit seconds. |
| `$s`             | Seconds, without leading zeros for single-digit seconds. |
| `$fff`           | Milliseconds, represented by full three digits. |
| `$ff`            | Milliseconds, represented only by the first two digits. |
| `$f`             | Milliseconds, represented only by the first digit. |

For example, given the file names:

- `powertoys.png`, created on 11/02/2020 *(november second)*
- `powertoys-menu.png`, created on 11/03/2020 *(november third)*

Enter the criteria to rename the items:

- Search for: `powertoys`
- Rename with: `$MMM-$DD-$YY-powertoys`

The value of the renamed file would result in:

- `Nov-02-20-powertoys.png`
- `Nov-03-20-powertoys-menu.png`

## Replace using photo metadata (EXIF or XMP)

When renaming photos, EXIF or XMP metadata can be used in the *Replace with* field. After selecting the EXIF/MDF option in the combobox, the variable patterns shown in the table below become available. The tooltip provides access to all supported patterns for quick insertion.

| Variable pattern       | Explanation                                   |
| :---                   | :---                                          |
| `$CAMERA_MAKE`         | Camera manufacturer name                      |
| `$CAMERA_MODEL`        | Camera model name                             |
| `$LENS`                | Lens model name                               |
| `$ISO`                 | ISO sensitivity value                         |
| `$APERTURE`            | F-number aperture value                       |
| `$SHUTTER`             | Shutter speed value                           |
| `$FOCAL`               | Focal length in millimeters                   |
| `$FLASH`               | Flash status (On/Off)                         |
| `$WIDTH`               | Image width in pixels                         |
| `$HEIGHT`              | Image height in pixels                        |
| `$AUTHOR`              | Image author/artist                           |
| `$COPYRIGHT`           | Copyright information                         |
| `$LATITUDE`            | GPS latitude coordinate                       |
| `$LONGITUDE`           | GPS longitude coordinate                      |
| `$ALTITUDE`            | GPS altitude in meters                        |
| `$DATE_TAKEN_YYYY`     | Year photo was taken (4 digits)               |
| `$DATE_TAKEN_YY`       | Year photo was taken (2 digits)               |
| `$DATE_TAKEN_MM`       | Month photo was taken (01–12)                 |
| `$DATE_TAKEN_DD`       | Day photo was taken (01–31)                   |
| `$DATE_TAKEN_HH`       | Hour photo was taken (00–23)                  |
| `$DATE_TAKEN_mm`       | Minute photo was taken (00–59)                |
| `$DATE_TAKEN_SS`       | Second photo was taken (00–59)                |
| `$EXPOSURE_BIAS`       | Exposure compensation value                   |
| `$ORIENTATION`         | Image orientation                             |
| `$COLOR_SPACE`         | Color space information                       |
| `$ALTITUDE`            | GPS altitude in meters                        |




## Regular expressions

For most use cases, a simple search and replace is sufficient. However, there may be occasions in which complicated renaming tasks require more control. [Regular Expressions](https://wikipedia.org/wiki/Regular_expression) can help in this scenario.

Regular Expressions define a search pattern for text. They can be used to search, edit, and manipulate text. For a given string, the pattern defined by the regular expression may match once, several times, or not at all. PowerRename uses the [ECMAScript](https://wikipedia.org/wiki/ECMAScript) grammar, which is common amongst modern programming languages.

To enable regular expressions, select **Use Regular Expressions**. Note that you'll likely want to select **Match all occurrences** while using regular expressions.

To use the [Boost library](https://www.boost.org/doc/libs/1_74_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html) instead of the standard library, select the **Use Boost library** option in the PowerToys settings. It enables extended features, like [lookbehind](https://www.boost.org/doc/libs/1_74_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html#boost_regex.syntax.perl_syntax.lookbehind), which are not supported by the standard library.

### Examples of regular expressions

Simple matching examples.

| Search for      | Description                                            |
|:----------------|:-------------------------------------------------------|
| `^`             | Match the beginning of the filename (zero size)        |
| `$`             | Match the end of the filename (zero size)              |
| `.*`            | Match all the text in the name                         |
| `^foo`          | Match text that begins with "foo"                      |
| `bar$`          | Match text that ends with "bar"                        |
| `^foo.*bar$`    | Match text that begins with "foo" and ends with "bar"  |
| `.+?(?=bar)`    | Match everything up to "bar"                           |
| `foo[\s\S]*bar` | Match everything between and including "foo" and "bar" |

Matching and variable examples. Capturing groups are defined in parentheses `()`. To refer to them, use `$` followed by a number: `$1` will refer to the first group, `$2` to the second etc. When using the variables, "Match all occurrences" must be selected.

| Search for                                              | Replace with | Description                                                                          |
|:--------------------------------------------------------|:-------------|:-------------------------------------------------------------------------------------|
| `(.*).png`                                              | `foo_$1.png` | Prepends "foo\_" to the existing file name for PNG files                             |
| `(.*).png`                                              | `$1_foo.png` | Appends "\_foo" to the existing file name for PNG files                              |
| `(.*)`                                                  | `$1.txt`     | Appends ".txt" extension to existing file                                            |
| `(^\w+\.$)\|(^\w+$)`                                    | `$2.txt`     | Appends ".txt" extension to existing file name only if it does not have an extension |
| `(\d\d)-(\d\d)-(\d\d\d\d)` or `(\d{2})-(\d{2})-(\d{4})` | `$3-$2-$1`   | Move parts in the filename: "29-03-2020" becomes "2020-03-29"                      |
| `^(.{n})(.*)` or `(.*)(.{n})$`                          | `$1foo$2`    | Insert "foo" *n* characters from the beginning or the end, respectively              |
| `^.{n}` or `.{n}$`                                      | nothing      | Trim *n* characters from the beginning or the end, respectively                      |

### Ask Copilot for help with regular expressions

You can get AI assistance from [Copilot](https://copilot.microsoft.com/) to generate simple or complex regular expressions. You can customize the prompt to generate a string per your requirements.

The following text shows an example prompt for Copilot:

```copilot-prompt
Generate a regular expression to match a string that starts with "foo" and ends with "bar" and has at least six letters and two numeric characters in between them.
```

Copilot is powered by AI, so surprises and mistakes are possible. For more information, see [Copilot FAQs](https://www.microsoft.com/microsoft-copilot/learn/).

### Additional resources for learning regular expressions

There are some useful examples/cheatsheets available to help you:

[Regular Expression Tutorial](https://www.regular-expressions.info/tutorial.html)

[JavaScript Regular Expressions Tutorial with Examples](https://o7planning.org/12219/javascript-regular-expression)

## File list filters

Filters can be used in PowerRename to narrow the results of the rename. Use the *Preview* pane to check expected results.

- **Original**, the first column in the *Preview* pane switches between:
  - Selected: The file is selected to be renamed
  - Cleared: The file isn't selected to be renamed (even though it fits the value entered in the search criteria)

- **Renamed**, the second column in the *Preview* pane can be toggled:
  - The default preview will show all selected files, with only files matching the *Search for* criteria displaying the updated rename value.
  - Selecting the *Renamed* header will toggle the preview to only display files that will be renamed. Other selected files from your original selection will not be visible.

![PowerToys PowerRename Filter demo](images/powerrename/demo2.gif)

## Settings

Additional options can be configured in the settings, as described below:

| Setting | Description |
| :--- | :--- |
| Show PowerRename in | PowerRename appears as one of the default options or only in the extended context menu. |
| Hide icon in context menu | Hides the PowerRename icon in the context menu. |
| Restore flags on launch | When enabled, PowerRename remembers which options and flags were selected when the tool was last used and restores them the next time it launches. |
| Enable auto-complete for the search and replace fields | Automatically suggest terms to use in the search and replace fields based on prior uses of PowerRename. |
| Maximum number of items | The largest number of search and replace suggestions to display. |
| Show recently used strings | When opening PowerRename, populate the search and replace fields with the last values used. |
| Use Boost library | Enable extended regex functionality. See [Regular Expressions](#regular-expressions) for more details. |

[!INCLUDE [install-powertoys.md](../includes/install-powertoys.md)]
