# dotfiles

my niri dotfiles. nothing crazy but it works (ish) :3

> Stolen from @orakless

## what's inside
- **niri**: window manager, config split in `config.d/`
- **waybar**: bar. that's it.
- **mako**: notifs
- **darkman**: light/dark theme (wallpaper, GTK, mako, waybar)
- **awww**: wallpaper

## install

### Arch / CachyOS

```sh
sudo pacman -S --needed niri xwayland-satellite xdg-desktop-portal-gnome \
    waybar mako darkman awww geoclue gammastep fuzzel hyprlock playerctl \
    kwallet-pam signal-desktop evolution discord

cp -r .config/{niri,waybar,mako,darkman} ~/.config/
mkdir -p ~/.local/share
mv ~/.config/darkman/{dark,light}-mode.d ~/.local/share/
cp ~/.config/mako/config-dark ~/.config/mako/config
cp ~/.config/waybar/style-dark.css ~/.config/waybar/style.css
```

### Others

Figure it out yourself loser :p

## Tips

- Wallpapers in `~/Wallpapers/dark.png` and `~/Wallpapers/light.png` : just soft link them, b lazy ^^
