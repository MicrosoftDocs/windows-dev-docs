---
title: MarkdownContent Class
description: Learn how to use the MarkdownContent class and its Body property to display Markdown text in PowerToys Command Palette items.
ms.date: 2/25/2025
ms.topic: reference
no-loc: [PowerToys, Windows, Insider]
---

# MarkdownContent Class

## Definition

Namespace: [Microsoft.CommandPalette.Extensions.Toolkit](microsoft-commandpalette-extensions-toolkit.md)

Inherits [BaseObservable](baseobservable.md)

Implements [IMarkdownContent](../microsoft-commandpalette-extensions/imarkdowncontent.md)

Use the **Body** property of **MarkdownContent** to specify the Markdown text to display in a Command Palette item.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| Body | **String** | The body of the markdown content. This property is required and cannot be null or empty. |
