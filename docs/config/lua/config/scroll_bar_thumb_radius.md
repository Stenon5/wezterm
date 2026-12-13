---
tags:
  - appearance
  - scroll_bar
---
# `scroll_bar_thumb_radius = 0`

{{since('nightly')}}

Controls the radius of the rounded corners of the scroll bar "thumb",
when [enable_scroll_bar](enable_scroll_bar.md) is `true`.
The default is `0`, which renders the thumb as a plain rectangle.

The value can be a number to specify the number of pixels, or a string with a unit suffix:

* `"1px"` - the `px` suffix indicates pixels, so this represents a `1` pixel value
* `"1pt"` - the `pt` suffix indicates points.  There are `72` points in `1 inch`.  The actual size this occupies on screen depends on the dpi of the display device.
* `"1cell"` - the `cell` suffix indicates the width of the terminal cell, which in turn depends on the font size, font scaling and dpi.
* `"1%"` - the `%` suffix indicates a percentage of the width of the thumb.

The radius is limited to half of the width and of the height of the thumb,
so `"50%"` gives the thumb fully rounded ends:

```lua
config.enable_scroll_bar = true
config.scroll_bar_thumb_radius = '50%'
```

The width of the thumb is the right [window_padding](window_padding.md).
