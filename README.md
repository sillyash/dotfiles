# dotfiles

my niri dotfiles. nothing crazy but it works (probably) ¯\_(ツ)_/¯

## what's inside
- **niri**: the WM, everything's split up in `config.d/`
- **waybar**: the bar
- **mako**: notifs
- **darkman**: auto light/dark theme (wallpaper, GTK, mako, waybar). `Mod+T` to switch manually
- **awww**: wallpaper

## install (arch / cachyos)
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
then log out, pick **niri** at login, gg (｀・ω・´)

## good to know
- drop your wallpapers in `~/Wallpapers/dark.png` and `~/Wallpapers/light.png`
- the waybar mullvad module wants scripts in `~/Projects/waybar-mullvad/`, otherwise it sulks
- `./sync.sh` pulls your `~/.config` changes back into the repo
