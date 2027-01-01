# DieHard4

A dark navy and burnt-orange theme for Linux desktops: flat, borderless
controls, and window frames with an orange stripe down the left edge, cut at
45 degrees at its foot. By Nebulung.

![DieHard4 on Cinnamon](screenshot.png)

## What's in it

| Part | Folder | Written for |
|---|---|---|
| Cinnamon | `cinnamon` | 6.0 to 6.8 |
| GTK 4 apps | `gtk-4.0` | 4.14 and later |
| libadwaita apps | `gtk-4.0/libadwaita.css`, `libadwaita-*`, `libadapta-1.5` | 1.5 and later |
| GTK 3 apps, Cinnamon's window frames | `gtk-3.20` | 3.20 to 3.24 |
| Xfce window frames | `xfwm4` | 4.20 |
| Openbox | `openbox-3` | 3.6 |

Kept for older setups, with fewer updates:

| Part | Folder | Notes |
|---|---|---|
| GTK 2 apps | `gtk-2.0` | Needs the Murrine engine |
| MATE window frames | `metacity-1` | Marco and Metacity |
| PekWM | `pekwm` | |
| GTK 3.0 to 3.18 | `gtk-3.0` | Also holds the thumbnail theme pickers show |

## Install

### 1. Install git, and Murrine if you use GTK 2 apps

Linux Mint and Ubuntu:

```sh
sudo apt install git gtk2-engines-murrine
```

Fedora:

```sh
sudo dnf install git gtk-murrine-engine
```

### 2. Get the theme

```sh
git clone https://github.com/nebulung/Diehard4 ~/.local/share/themes/DieHard4
```

The folder must be called `DieHard4`, with that spelling: Linux treats
`Diehard4` as a different theme. If you have the old one, remove it from
`~/.themes` first.

GTK 2 apps look only in `~/.themes`. If you use any, link the theme there too:

```sh
mkdir -p ~/.themes
ln -s ~/.local/share/themes/DieHard4 ~/.themes/DieHard4
```

To install for every user, clone to `/usr/share/themes/DieHard4` with `sudo`
instead. That covers GTK 2 as well.

### 3. Turn it on

**Cinnamon** (Mint, or Cinnamon on Ubuntu or Fedora)

In System Settings, Themes, set Applications and Desktop to DieHard4. Or:

```sh
gsettings set org.cinnamon.desktop.interface gtk-theme DieHard4
gsettings set org.cinnamon.theme name DieHard4
```

Then restart Cinnamon with Ctrl+Alt+Esc, so the window frames update. They
follow the Applications theme.

**Xfce**

Pick DieHard4 in Settings, Appearance and again in Settings, Window Manager.
Or:

```sh
xfconf-query -c xsettings -p /Net/ThemeName -s DieHard4
xfconf-query -c xfwm4 -p /general/theme -s DieHard4
```

**MATE**

```sh
gsettings set org.mate.interface gtk-theme DieHard4
gsettings set org.mate.Marco.general theme DieHard4
```

**Openbox**: pick DieHard4 in `obconf`, or set `<name>DieHard4</name>` in the
`<theme>` section of `~/.config/openbox/rc.xml`. labwc reads the same theme,
with its own hover effect.

**PekWM**: link the `pekwm` folder into PekWM's themes, then choose it from the
root menu:

```sh
mkdir -p ~/.pekwm/themes
ln -s ~/.local/share/themes/DieHard4/pekwm ~/.pekwm/themes/DieHard4
```

## libadwaita apps

These ignore system themes by design.

**On Linux Mint**, they follow DieHard4 by themselves: Mint's build of
libadwaita loads the theme's own folders.

**On Ubuntu, Fedora and others**, link the colours in by hand. If
`~/.config/gtk-4.0/gtk.css` already exists, move it aside first.

```sh
mkdir -p ~/.config/gtk-4.0
ln -s ~/.local/share/themes/DieHard4/gtk-4.0/libadwaita.css ~/.config/gtk-4.0/gtk.css
```

This changes colours and window buttons only, and it stays on whichever theme
you pick. To undo it:

```sh
rm ~/.config/gtk-4.0/gtk.css
```

DieHard4 is always dark. Set your desktop to prefer dark as well, so apps that
choose their own colours match. In Cinnamon that is the Dark mode setting in
System Settings, Themes.

## Flatpak apps

Let them read the theme:

```sh
flatpak override --user --filesystem=xdg-data/themes:ro --filesystem=xdg-config/gtk-4.0:ro
```

Flatpak apps bring their own libadwaita, so on Mint those need the link from
the section above too.

## Known limits

- The Xfwm4, Openbox and PekWM buttons are small fixed-size images, so they
  look tiny on HiDPI screens.
- High contrast mode uses the desktop's own high contrast style.

## Update or remove

```sh
git -C ~/.local/share/themes/DieHard4 pull
```

To remove it, switch to another theme, then:

```sh
rm -rf ~/.local/share/themes/DieHard4
```

Delete any links you made in `~/.themes`, `~/.pekwm/themes` and
`~/.config/gtk-4.0` as well.

## Goes well with

Mint-Y icons and a dark panel. The original look used the Artwiz "cure" bitmap
font, which many current apps can no longer display.

## Changes

**Unreleased**

- Merged with DieHard4-Cinnamon, and named DieHard4 everywhere
- New GTK 2, GTK 3, GTK 4, Cinnamon and Metacity themes
- GTK 4 apps keep the theme when the desktop prefers dark
- libadwaita colours, loaded automatically on Linux Mint
- Cinnamon 6.8: screensaver, hover click, autorun and processes dialogs
- Brighter orange for links, readable on navy
- Xfwm4, Openbox and PekWM recoloured to match
- Removed the Unity images and the tint2 panel setup

**1.5** (17 March 2016): Cinnamon theme rewrite, smaller GTK 3 tab padding,
fixes to tab close buttons and terminal tabs.

**1.4**: smaller GTK 3 toolbar and menu bar padding, menu bar text colour,
seek bar tweaks, Metacity text colour.

**1.3**: fixed a resize bug in some applications.

**1.2**: GTK 2 menu arrows, input padding and progress bar height; a style for
the Reddit Reader desklet.

## Licence

GPL-3.0; see [LICENSE](LICENSE). Copyright 2026 Nebulung. The Cinnamon theme is
derived from Linux Mint's Mint-Y theme. Xfwm4 theme by obscurant; PekWM theme by
cthu1hu.
