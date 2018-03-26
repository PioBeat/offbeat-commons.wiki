# DiscreteValueBar

``DiscreteValueBar`` is a component that can be used for displaying progress,
comparing properties among alternatives in a visual way, or just for any
 other thing.

**Features**
- specify the number of elements of the discrete value bar
- set custom colors
- It supports an entrance animation to display the elements of the value
bar.
- set active elements or fill everything



## Demo

![](assets/demo-discretevaluebar.gif)

Download the demo in the Play Store.

## Usage

There are plenty of settings available to define the style of this
component.

The number of elements to be displayed can be adjusted (default is 5).

If the ``layout_width`` or ``layout_height`` attributes are set to ``wrap_content``
a fixed value of 42dp for each element will be used. Use ``match_parent`` so that
the component will occupy the space given by the parent.

### Horizontal/Vertical Layout

This is the default setting for this component. The elements will be _horizontally
aligned_.

The minimal configuration is displayed below:
```xml
<net.offbeatpioneer.android.components.discretevalue.DiscreteValueBar
    android:id="@+id/skillbar_1"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

To align the bar _vertically_:

```xml
    <net.offbeatpioneer.android.components.discretevalue.DiscreteValueBar
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:orientation="vertical" />
```

#### Layout Examples

Adjust the width and height to get the desired effect. The
layout examples depending on the parent layout used, which is here a
``LinearLayout``.

**Vertical, full-width**

```
<net.offbeatpioneer.android.components.discretevalue.DiscreteValueBar
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical" />
```

![](assets/vertical_layout_example.jpg)

**Vertical, centered, custom-width**

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <net.offbeatpioneer.android.components.discretevalue.DiscreteValueBar
        android:layout_width="120dp"
        android:layout_gravity="center"
        android:layout_height="wrap_content"
        android:orientation="vertical" />

</LinearLayout>
```

![](assets/vertical_layout_centered_fixed_width_example.jpg)

**Horizontal, centered, fixed-size**

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <net.offbeatpioneer.android.components.discretevalue.DiscreteValueBar
        android:id="@+id/skillbar_1"
        android:layout_gravity="center"
        android:layout_width="200dp"
        android:layout_height="250dp"/>

</LinearLayout>
```

![](assets/horizontal_centered_fixed_size.jpg)

### Colors

To change the colors for the elements you have to pass an ``int`` array
with ``Color`` values to the component like this:

```
DiscreteValueBar bar = findViewById(R.id.skillbar_1);
int[] colors = new int[] {
        Color.parseColor("#C42B47"),
        Color.parseColor("#DE719C"),
        Color.parseColor("#8A59CA"),
        Color.parseColor("#39E5B7"),
        Color.parseColor("#F1F2F1")
};
bar.setColors(colors);
```

If less colors than elements are provided, the colors will be reused starting
with the first value of the color array.

### Attributes

Some of the attributes can also be defined programmatically with the
corresponding setter methods.

|Attribute          |Unit   |Description        |
|-------------------|-------|-------------------|
|ofpMaxLevels       |integer|number of elements |
|ofpSelectedIndex   |integer|index of activated elements. Elements after this are in deactivated state. If -1 (default) then all elements are active|
|ofpColors          |string |color array. Should be specified programmatically using ``DiscreteValueBar#setColors(int[])``|
|ofpElementMargin   |dimension|margin for each element in dp|
|ofpWithAnimation   |boolean|display elements with an animation?|
|ofpAnimationDuration|integer|duration of the animation in milliseconds|
|ofpAutoStartAnimation|boolean|play animation automatically when component is created|
|ofpBorderWidth     |dimension|the width of the border. Set to 0dp if no border should be drawn|
|ofpBorderRadius     |dimension|the border radius|
|ofpBorderColor     |color|the color of the border|




## Details

This component extends the ``LinearLayout``.
The individual elements of this component are ``android.view.View`` instances.

### Implement custom behaviour

The animation, the active and deactivated state of each element can be customized.
The elements itself are created and provided by the ``DiscreteValueBar`` component.

To customize the behaviour extend the abstract class ``AbstractElementAppearanceStrategy``
and implement all methods.

The ``OpaqueAppearanceStrategy`` is the default implementation of the mentioned class.
The elements are slightly transparent first. If the animation starts, the elements will get opaque one by one.