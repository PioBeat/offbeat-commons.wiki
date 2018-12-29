# LabeledTextView

`LabeledTextView` is a text view component to display a text with a title above. The font, text size and the color of each element (i.e., the title and the text) can be changed.

## Layout

```
<net.offbeatpioneer.android.components.LabeledTextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:ofpLabel="Title"
    app:ofpLabelFontSize="16sp"
    app:ofpText="Value"
    app:ofpTextFontSize="28sp" />
```

The label represents the title above the text. The font size of each element (i.e., text and title) can be adjusted.

![labeled text view component](./assets/labeltextview.png)

## Change the Color

```xml
app:ofpLabelColor="#FF424242"
app:ofpTextColor="#FF424242"
```

Setter/Getter methods exist as well for those adjustments.

## Change the Font

The title and text font can be changed within the layout using the following attributes:

```xml
app:ofpTextFont="fonts/OpenSans-Bold.ttf"
app:ofpTitleFont="fonts/OpenSans-Bold.ttf"
```

Therefore, the fonts must be placed under the *assets* directory of an Android project. Setter/Getter methods exist as well to set the font programmatically.