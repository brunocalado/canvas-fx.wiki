# Canvas FX - Wiki

**Canvas FX** provides cinematic visual effects for Foundry VTT using a lightweight DOM-based system. All effects are synchronized between the Game Master and players via sockets.

## API Reference

The module exposes a global object `CanvasFX`. Use these commands inside any **Script Macro**.

### 1. RainEmote (Text/Emojis)
Spawns emojis or text raining from the top of the screen.

**Options:**
- `count` (Number): Total particles. Default: 20.
- `speed` (Number): Fall speed. Default: 300.
- `scale` (Number): Size multiplier. Default: 1.
- `audio` (String): Path to audio file.

```javascript
CanvasFX.RainEmote("🔥", { count: 50, speed: 300, scale: 2 });
```

### 2. ScreenShake (Impact)
Shakes the interface.

**Options:**
- `duration` (Number): Milliseconds. Default: 500.
- `intensity` (String): "mild", "heavy", "extreme".
- `direction` (String): "horizontal", "vertical", "diagonal", "random".

```javascript
CanvasFX.ScreenShake({ intensity: "extreme", duration: 2000, direction: "random" });
```

### 3. ScreenBorder (Visual Alert)
Toggles a pulsing colored border.

**Options:**
- `active` (Boolean): Turn on/off.
- `color` (String): Border color.

```javascript
CanvasFX.ScreenBorder({ color: "#ff0000", active: true });
```

### 4. Text (Giant Overlay)
Displays a massive text in the center of the screen.

**Options:**
- `content` (String): The text.
- `color` (String): Text color.
- `duration` (Number): Seconds.

```javascript
CanvasFX.Text("BOSS FIGHT", { color: "red", duration: 3 });
```

### 5. Spin (Rotate Screen)
Rotates the entire canvas.

**Options:**
- `angle` (Number): Degrees to rotate.
- `duration` (Number): Animation duration in ms.
- `direction` (String): "clockwise" or "counter-clockwise".

```javascript
CanvasFX.Spin({ angle: 360, duration: 2000 });
```

### 6. Pulsate (Heartbeat)
Makes the screen pulse in and out.

**Options:**
- `intensity` (Number): Zoom strength (1-5).
- `duration` (Number): Duration of one beat in ms.
- `iterations` (String/Number): "infinite" or number of beats.

```javascript
CanvasFX.Pulsate({ intensity: 3, duration: 800, iterations: "infinite" });
```

### 7. Filter: Colorfy (Tint)
Applies a color overlay to the screen.

**Options:**
- `color` (String): Hex color.
- `opacity` (Number): 0.0 to 1.0.
- `duration` (Number): Seconds (optional).

```javascript
CanvasFX.Colorfy({ color: "#00ff00", opacity: 0.3 });
```

### 8. Filter: Blur
Blurs the screen vision.

**Options:**
- `intensity` (Number): Blur radius in pixels.
- `duration` (Number): Seconds (optional).

```javascript
CanvasFX.Blur({ intensity: 5, duration: 5 });
```

### 9. Filter: Night Vision
Applies a green, high-contrast night vision effect.

```javascript
CanvasFX.NightVision({ duration: 10 });
```

### 10. Filter: Black & White
Removes color saturation.

```javascript
CanvasFX.BlackAndWhite({ duration: 5 });
```

### 11. Filter: Vignette
Darkens the edges of the screen.

```javascript
CanvasFX.Vignette({ intensity: 0.8 });
```

### 12. Letterbox (Cinematic Bars)
Adds black bars to top and bottom. Toggles if called without arguments.

**Options:**
- `active` (Boolean): Force on/off.
- `height` (String): Height of bars (e.g., "12vh").

```javascript
CanvasFX.Letterbox(); // Toggle
CanvasFX.Letterbox({ active: true, height: "10vh" });
```

### 13. Flash (Lightning)
A sudden bright flash of light.

**Options:**
- `duration` (Number): Fade out time in ms.
- `color` (String): Flash color (default white).

```javascript
CanvasFX.Flash({ duration: 500, color: "white" });
```

### 14. Demo Gallery
Opens a dialog to test existing macros.

```javascript
CanvasFX.Demo();
```

### Clear
Removes all effects.

```javascript
CanvasFX.Clear();
```