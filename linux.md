# Spanish (ISO Int) on Linux

The layout is XKB. It works on Ubuntu and on the other distributions that use XKB: Debian, Fedora, Arch, and the rest. It is not an Ubuntu-only file.

There are two ways to install it. The user install is enough for GNOME and for desktops that read `~/.config/xkb`. The system install is needed if you use X11 with `setxkbmap`, or if you want the layout on the login screen.

The name that appears is **Spanish (ISO Int)**. The bar indicator is **es** (same as other Spanish layouts).

AltGr is the right Alt key. The base `` ` `` key is a literal backtick. Dead accents are `´`, `¨`, AltGr tilde `~`, AltGr+Shift grave and circumflex `` ` `` / `^` (for Portuguese), the macron, the caron, and the two dead dots. Space after a dead accent types the accent alone.

ISO hardware: `<` `>` live on the key left of Z. `/` `\` live on the ISO key left of Enter (next to `'`).

## User install

From the root of this repository:

```bash
mkdir -p ~/.config/xkb/symbols ~/.config/xkb/rules
cp linux/xkb/symbols/esiso ~/.config/xkb/symbols/esiso
cp linux/xkb/rules/evdev.xml ~/.config/xkb/rules/evdev.xml
```

If `~/.config/xkb/rules/evdev.xml` already exists, do not replace it. Open that file and add, inside `<layoutList>`, the `<layout>` block from `linux/xkb/rules/evdev.xml`.

Log out and log back in. The desktop reads that folder at startup.

### GNOME

Settings → Keyboard → Input Sources → Add.

The first screen lists languages. Open **Spanish**, **Portuguese**, **English**, **Dutch**, or **French** and choose **Spanish (ISO Int)**.

You can also open a country from the list (Spain, Colombia, …): the layout is registered for those countries as well.

To switch keyboards: Super+Space, or the bar indicator.

### KDE Plasma

System Settings → Keyboard → Layouts → Add → Spanish (ISO Int).

Plasma on Wayland uses the same `~/.config/xkb` folder. If Spanish (ISO Int) does not appear in the list, use the system install.

## System install

Needed for `setxkbmap` and for the login screen. `setxkbmap` does not read `~/.config/xkb`.

```bash
sudo cp linux/xkb/symbols/esiso /usr/share/X11/xkb/symbols/esiso
setxkbmap esiso
```

To have it show up in the graphical picker as well, add the `<layout>` block from `linux/xkb/rules/evdev.xml` inside `<layoutList>` in `/usr/share/X11/xkb/rules/evdev.xml`. Do not replace that file: the one in the repository contains only Spanish (ISO Int), and the system file contains every layout.

In `/usr/share/X11/xkb/rules/evdev.lst`, in the `! layout` section, add:

```
  esiso           Spanish (ISO Int)
```

An update of the `xkb-data` package can rewrite the files in `/usr/share/X11/xkb`. The copy in `~/.config/xkb` stays.

## Check

With Spanish (ISO Int) active: `¿` sits unshifted to the right of `0`, and Shift on that key types `¡`. The next key is `?` / `!`. Shift+1 types `|`. AltGr+5 types `€`. AltGr+C types `ç`. The ISO key left of Z types `<` and `>`. The key next to `'` types `/` and `\`.
