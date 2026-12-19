# GTK3 message dialogs: title is unreadable with Mint-L-Darker, and themes can't style the header bar

**Package:** `libgtk-3-0t64` 3.24.52+mint3+mint27
**System:** Linux Mint 27, Cinnamon 6.8.7

## The problem

Since the "dialogs: Use invisible headerbar" change (3.24.52+mint1), `GtkMessageDialog` loads this CSS at application priority (600):

```css
headerbar { background: @theme_bg_color; background-image: none; border: none; box-shadow: none; min-height: 0; padding: 0; }
```

It changes the background of the header bar, but not the colour of the title. The title keeps the colour that the theme uses on its normal header bars. In a theme with dark header bars and light windows, that's light text on a light background.

**This affects Mint-L-Darker.** The title is `rgb(222,214,214)` on `rgb(240,240,240)`, a contrast of about 1.25:1.

Also, themes load at priority 200, so they can't correct or style this header bar, no matter how specific their selectors are.

## How to reproduce

Run this with `GTK_THEME=Mint-L-Darker python3 test.py`:

```python
import gi
gi.require_version("Gtk", "3.0")
from gi.repository import Gtk
d = Gtk.MessageDialog(message_type=Gtk.MessageType.QUESTION,
                      buttons=Gtk.ButtonsType.YES_NO,
                      title="Question", text="Delete this file?")
d.run()
```

**Expected:** the title is readable.
**Actual:** the title is almost invisible.

![Left: the current look. Right: with the fix below.](before-after.png)

Left: the current look. Right: with the fix below.

## Possible fix

Set the title colour in the same CSS:

```css
headerbar .title, headerbar .title:backdrop { color: @theme_fg_color; text-shadow: none; }
```

I tested an equivalent rule by loading it from the application at priority 601. With Mint-L-Darker the contrast goes from 1.25:1 to 11.6:1. Mint-Y, Mint-Y-Dark, Mint-X, Mint-L and Adwaita stay readable. I haven't built a patched GTK.

## Optional: let themes keep their own header bar

Some themes want dialogs with a normal title bar (mine are Windows XP themes). Lowering the priority of the CSS wouldn't work, because the `headerbar` rules in every theme would then make the bar visible again.

A style property could work, for example:

```css
messagedialog { -GtkMessageDialog-invisible-headerbar: false; }
```

With `true` as the default, nothing would change for existing themes. `GtkMessageDialog` already has style properties that themes can set this way, such as `message-border`.
