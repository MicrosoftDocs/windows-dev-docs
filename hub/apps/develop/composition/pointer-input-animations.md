---
title: Pointer-based animations
description: Learn how to use the position of a pointer in WinUI and Windows App SDK apps to create dynamic "stick to the cursor" experiences.
ms.date: 12/31/2026
ms.topic: article
ms.localizationpriority: medium
---
# Pointer-based animations

This article shows how to use the position of a pointer in WinUI and Windows App SDK apps to create dynamic "stick to the cursor" experiences.

## Prerequisites

Here, we assume that you're familiar with the concepts discussed in these articles:

- [Input-driven animations](input-driven-animations.md)
- [Relation based animations](relation-animations.md)

## Why Create Pointer Position-Driven Experiences?

In the [Fluent design language](/windows/apps/fluent-design-system), touch is not the only way to interact with UI. Because WinUI apps can span across multiple device form factors, end users interact with apps with other input modalities such as Mouse and Pen. Using position data from these other input modalities provides an opportunity to make end users feel even more connected with your app.

Pointer position-driven experiences let you leverage the on-screen position of a Pointer input modality to create additional motion and UI experiences for your app. These experiences often can provide additional context and feedback to end users about the behavior and structure of the UI. The experience is no longer a one-way stream, but rather starts to become a two-way stream where the end user provides input with their input modality and the app UI can respond back.

Some examples include:

- Animating the position of a [Spotlight](/windows/windows-app-sdk/api/winrt/microsoft.ui.composition.spotlight) to follow the cursor

    ![Pointer spotlight example](images/animation/spotlight-reveal.gif)

- Rotating an image based on the position of a pointer

    ![Pointer rotation example](images/animation/pointer-rotate.gif)

## Using PointerPositionPropertySet

You can create these experiences by using the PointerPositionPropertySet. This PropertySet gets created for a UIElement to maintain the position of the pointer while the UIElement is positively hit-tested. The position value is relative to the coordinate space of the UIElement (a position of <0,0> is the top left corner of the UIElement). You can then leverage this property set in an Animation to drive the motion of another property.

For each of the different Pointer Input Modalities, there are a number of input states the input could be in where the position changes: Hover, Pressed, Pressed & Moved. The PointerPositionPropertySet only maintains the position of the pointer in the Hover, Pressed and Pressed and Moved states for Mouse and Pen.

General steps to get started:

1. Identify the UIElement, you wish to have the position of the pointer tracked in.
1. Access the PointerPositionPropertySet via ElementCompositionPreview.
    - Pass UIElement into the [ElementCompositionPreview.GetPointerPositionPropertySet](/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.hosting.elementcompositionpreview.getpointerpositionpropertyset) method.
1. Create an ExpressionAnimation that references the Position property in the PropertySet.
    - Don't forget to set your reference parameter!
1. Target a CompositionObject's property with the ExpressionAnimation.

> [!NOTE]
> It is recommended that you assign the PropertySet returned from the GetPointerPositionPropertySet method to a class variable. This ensures that the property set does not get cleaned up by Garbage Collection and thus does not have any effect on the ExpressionAnimation it is referenced in. ExpressionAnimations do not maintain a strong reference to any of the objects used in the equation.

### Properties in the PointerPositionPropertySet

The [CompositionPropertySet](/windows/windows-app-sdk/api/winrt/microsoft.ui.composition.compositionpropertyset) that **GetPointerPositionPropertySet** returns exposes the pointer position as a `Vector3` property named `Position`.

| Property | Type | Description |
|----------|------|-------------|
| `Position` | `Vector3` | The pointer position relative to the target UIElement. A value of <0,0,0> corresponds to the element's top-left corner, and it's also the value before the pointer first enters the element. |

In an expression string, reference the property through the name that you pass to [SetReferenceParameter](/windows/windows-app-sdk/api/winrt/microsoft.ui.composition.compositionanimation.setreferenceparameter). For example, if you name the parameter `pointer`, use `pointer.Position`, `pointer.Position.X`, and `pointer.Position.Y`.

## Example

Let's take a look at an example where we leverage the Hover position of a Mouse and Pen input modality to dynamically rotate an image.

![Pointer rotation example](images/animation/pointer-rotate.gif)

The image is a UIElement, so let's first get a reference to the PointerPositionPropertySet

```csharp
_pointerPositionPropSet = ElementCompositionPreview.GetPointerPositionPropertySet(element);
```

In this sample, you have two Expressions at play:

- An Expression where the image rotates based on far the pointer is from the center of the image. The further away, the more rotation.
- An Expression where the rotation axis changes based on the position of the pointer. You want the rotation axis to be perpendicular to the vector of the position.

Here, you define the two Expressions, one that targets the RotationAngle property and the other the RotationAxis property. You reference the PointerPositionPropertySet like any other PropertySet.

In this example, you are building Expressions using the [ExpressionBuilder](/windows/communitytoolkit/animations/expressions) classes from the Windows Community Toolkit, which are available for C#.

```csharp
// using EF = ExpressionBuilder.ExpressionFunctions;
// || DEFINE THE EXPRESSION FOR THE ROTATION ANGLE ||
var hoverPosition = _pointerPositionPropSet.GetSpecializedReference
<PointerPositionPropertySetReferenceNode>().Position;
var angleExpressionNode =
EF.Conditional(
 hoverPosition == new Vector3(0, 0, 0),
 ExpressionValues.CurrentValue.CreateScalarCurrentValue(),
 35 * ((EF.Clamp(EF.Distance(center, hoverPosition), 0, distanceToCenter) % distanceToCenter) / distanceToCenter));
_tiltVisual.StartAnimation("RotationAngleInDegrees", angleExpressionNode);

// || DEFINE THE EXPRESSION FOR THE ROTATION AXIS ||
var axisAngleExpressionNode = EF.Vector3(
-(hoverPosition.Y - center.Y) * EF.Conditional(hoverPosition.Y == center.Y, 0, 1),
 (hoverPosition.X - center.X) * EF.Conditional(hoverPosition.X == center.X, 0, 1),
 0);
_tiltVisual.StartAnimation("RotationAxis", axisAngleExpressionNode);
```

### Build the same animations with expression strings

ExpressionBuilder isn't required. You can pass an expression string to [Compositor.CreateExpressionAnimation](/windows/windows-app-sdk/api/winrt/microsoft.ui.composition.compositor.createexpressionanimation) and reference the property set with **SetReferenceParameter**. This approach works from C++/WinRT as well as C#. For the operators, keywords, and functions that you can use, see [ExpressionAnimation](/windows/windows-app-sdk/api/winrt/microsoft.ui.composition.expressionanimation).

The following examples rotate the image's visual from 0 to 35 degrees as the pointer moves away from the image's center. The rotation axis stays perpendicular to the vector from the center to the pointer. The rotation angle keeps its current value while `Position` is still <0,0,0>, so the image stays flat until the pointer enters the hit-test element.

The examples assume the same layout as the Pointer Rotate sample. A transparent hit-test element covers the image exactly, and both have explicit sizes. `Position` is relative to the hit-test element, but `center` is calculated from the image's size. The two coordinate spaces must match, and `Width` and `Height` must have explicit values rather than the default `Auto` (NaN).

```xaml
<Grid>
    <Image x:Name="tiltImage" Source="ms-appx:///Assets/sample.jpg"
           Width="300" Height="200" Stretch="UniformToFill"
           HorizontalAlignment="Center" VerticalAlignment="Center" />
    <Rectangle x:Name="hitTestElement" Fill="Transparent"
               Width="300" Height="200"
               HorizontalAlignment="Center" VerticalAlignment="Center" />
</Grid>
```

```csharp
// using System.Numerics;
// using Microsoft.UI.Composition;
// using Microsoft.UI.Xaml.Hosting;

// Store these in class fields so they aren't garbage collected
// while the animations reference them.
_tiltVisual = ElementCompositionPreview.GetElementVisual(tiltImage);
_pointerPositionPropSet = ElementCompositionPreview.GetPointerPositionPropertySet(hitTestElement);

var center = new Vector3((float)tiltImage.Width / 2, (float)tiltImage.Height / 2, 0);
float distanceToCenter = center.Length();
_tiltVisual.CenterPoint = center;

Compositor compositor = _tiltVisual.Compositor;

ExpressionAnimation angleAnimation = compositor.CreateExpressionAnimation(
    "pointer.Position == Vector3(0, 0, 0) ? this.CurrentValue : " +
    "35 * Clamp(Distance(center, pointer.Position), 0, maxDistance) / maxDistance");
angleAnimation.SetReferenceParameter("pointer", _pointerPositionPropSet);
angleAnimation.SetVector3Parameter("center", center);
angleAnimation.SetScalarParameter("maxDistance", distanceToCenter);
_tiltVisual.StartAnimation("RotationAngleInDegrees", angleAnimation);

ExpressionAnimation axisAnimation = compositor.CreateExpressionAnimation(
    "Vector3(-(pointer.Position.Y - center.Y), pointer.Position.X - center.X, 0)");
axisAnimation.SetReferenceParameter("pointer", _pointerPositionPropSet);
axisAnimation.SetVector3Parameter("center", center);
_tiltVisual.StartAnimation("RotationAxis", axisAnimation);
```

```cppwinrt
// #include <winrt/Windows.Foundation.Numerics.h>
// #include <winrt/Microsoft.UI.Composition.h>
// #include <winrt/Microsoft.UI.Xaml.Hosting.h>
using namespace winrt::Microsoft::UI::Composition;
using namespace winrt::Microsoft::UI::Xaml::Hosting;
using winrt::Windows::Foundation::Numerics::float3;

// m_tiltVisual (Visual) and m_pointerPositionPropSet (CompositionPropertySet)
// are class members, so they stay alive while the animations reference them.
m_tiltVisual = ElementCompositionPreview::GetElementVisual(tiltImage());
m_pointerPositionPropSet = ElementCompositionPreview::GetPointerPositionPropertySet(hitTestElement());

float3 center{ static_cast<float>(tiltImage().Width()) / 2, static_cast<float>(tiltImage().Height()) / 2, 0.0f };
float distanceToCenter = winrt::Windows::Foundation::Numerics::length(center);
m_tiltVisual.CenterPoint(center);

Compositor compositor = m_tiltVisual.Compositor();

ExpressionAnimation angleAnimation = compositor.CreateExpressionAnimation(
    L"pointer.Position == Vector3(0, 0, 0) ? this.CurrentValue : "
    L"35 * Clamp(Distance(center, pointer.Position), 0, maxDistance) / maxDistance");
angleAnimation.SetReferenceParameter(L"pointer", m_pointerPositionPropSet);
angleAnimation.SetVector3Parameter(L"center", center);
angleAnimation.SetScalarParameter(L"maxDistance", distanceToCenter);
m_tiltVisual.StartAnimation(L"RotationAngleInDegrees", angleAnimation);

ExpressionAnimation axisAnimation = compositor.CreateExpressionAnimation(
    L"Vector3(-(pointer.Position.Y - center.Y), pointer.Position.X - center.X, 0)");
axisAnimation.SetReferenceParameter(L"pointer", m_pointerPositionPropSet);
axisAnimation.SetVector3Parameter(L"center", center);
m_tiltVisual.StartAnimation(L"RotationAxis", axisAnimation);
```

## See also

- [Pointer Rotate sample](https://github.com/microsoft/WindowsAppSDK-Samples/tree/main/Samples/SceneGraph/SampleGalleryApp/Samples/PointerRotate)
- [PointerPositionPropertySetReferenceNode class](/dotnet/api/communitytoolkit.winui.animations.expressions.pointerpositionpropertysetreferencenode)