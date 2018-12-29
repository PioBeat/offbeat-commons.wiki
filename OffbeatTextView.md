# OffbeatTextView

`OffbeatTextView` is a text view component that includes the following additional features compared to a default `android.widget.TextView`:

- Typewriter animation for the text where a callback handler can be defined
- Font can be set as attribute

## Layout

```xml
<net.offbeatpioneer.android.components.OffbeatTextView
    android:id="@+id/tv_hello"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_margin="4dp"
    android:text="Hello, World!"
    android:textSize="24sp"
    app:ofpCharacterDelay="200"
    app:ofpFont="fonts/OpenSans-Bold.ttf"
    app:ofpLoopTypewriter="true" />
```

## Usage

```java
OffbeatTextView offbeatTextView = findViewById(R.id.tv_hello);
offbeatTextView.setCharacterDelay(200); // set the character delay when typewriter animation is on
offbeatTextView.setLoopTyperwriter(true); // should the typewriter animation restart when finished?
offbeatTextView.animateText(); // starts the typewriter animation
offbeatTextView.setFont("fonts/OpenSans-Bold.ttf"); // change the font
```

The font must be located in the *assets* directory of an Android project.