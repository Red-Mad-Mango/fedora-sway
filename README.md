# Sway Default Fedora Config

```bash
sudo dnf swap sway-config-fedora sway-config-upstream --allowerasing
```
# Remove Waybar and rofi thunar

```bash
sudo dnf remove waybar rofi thunar
```
# Swap thunar for Nautilus file Manager

```bash
sudo dnf install nautilus noctalia papirus-icons
```
```bash
xdg-mime default org.gnome.Nautilus.desktop inode/directory
```

# Activate Noctalia Graphical Polkit Agent

Noctalia
  settings --> Privacy & security --> Authentication --> polkit agent **ON**

## Mask the default fedora services

```bash
systemctl --user mask lxqt-policykit.service mate-polkit.service gnome-authentication-agent.service
```
## Reload and test

```bash
pkexec dnf update
```

# GTK Visual Optimization

```bash
mkdir -p ~/.config/gtk-3.0 ~/.config/gtk-4.0
```
```bash
cat << 'EOF' > ~/.config/gtk-3.0/settings.ini
gtk-font-name = JetBrains Mono 12
gtk-icon-theme-name=Papirus
gtk-application-prefer-dark-theme=true
gtk-decoration-layout=:
EOF
```
```bash
cat << 'EOF' > ~/.config/gtk-4.0/settings.ini
gtk-font-name = JetBrains Mono 12
gtk-icon-theme-name=Papirus
gtk-application-prefer-dark-theme=true
gtk-decoration-layout=:
EOF
```

**For GTK.css**

```bash
cat << 'EOF' > ~/.config/gtk-3.0/gtk.css
@import url("noctalia.css");

* {
    font-family: "JetBrains Mono";
    font-size: 12pt;
}
EOF
```
```bash
cat << 'EOF' > ~/.config/gtk-4.0/gtk.css
@import url("noctalia.css");

* {
    font-family: "JetBrains Mono";
    font-size: 12pt;
}
EOF
```
# Apply Dark theme to flatpaks

flatseal --> all application --> filesystem -->
```bash
xdg-config/gtk-4.0:ro
xdg-config/gtk-3.0:ro
```
**for QT applications**

*in environments, paste this*

```bash
GTK_THEME=Adwaita:dark
QT_QPA_PLATFORMTHEME=gtk3
```

# xdg-portals

```bash
mkdir -p ~/.config/xdg-desktop-portal
printf '[preferred]\ndefault=gtk\n' > ~/.config/xdg-desktop-portal/sway-portals.conf
```

# Sway Config

```ini
# --->SYSTEM ENVIRONMENT VARIABLES & DEFAULT APPS<---
set $mod Mod4

set $left h
set $down j
set $up k
set $right l

set $term foot
set $file-manager nautilus
set $browser trivalent
set $store flatpak run io.github.kolunmi.Bazaar
set $inkscape flatpak run org.inkscape.Inkscape
set $flatseal flatpak run com.github.tchx84.Flatseal
# set $password-manager keepassxc

# Screenshot Actions
#set $scsh grim -g "$(slurp)" - | wl-copy
#set $fullscsh grim - | wl-copy

# --->APPLICATION SHORTCUTS & WINDOW MANAGEMENT<---
bindsym $mod+Return exec $term
bindsym $mod+shift+f exec $file-manager #--new-window
bindsym $mod+shift+b exec $browser
bindsym $mod+shift+s exec $store
bindsym $mod+shift+i exec $inkscape
bindsym $mod+shift+p exec $flatseal
bindsym $mod+shift+d exec $password-manager
bindsym $mod+q kill
floating_modifier $mod normal
bindsym $mod+Shift+r reload
bindsym $mod+Shift+e exit
# Window Navigation (Vim Keys)
bindsym $mod+$left focus left
bindsym $mod+$down focus down
bindsym $mod+$up focus up
bindsym $mod+$right focus right
# Move Windows (Vim Keys)
bindsym $mod+Shift+$left move left
bindsym $mod+Shift+$down move down
bindsym $mod+Shift+$up move up
bindsym $mod+Shift+$right move right
# --->WORKSPACE MANAGEMENT<---
bindsym $mod+1 workspace number 1
bindsym $mod+2 workspace number 2
bindsym $mod+3 workspace number 3
bindsym $mod+4 workspace number 4
bindsym $mod+5 workspace number 5
bindsym $mod+6 workspace number 6
bindsym $mod+7 workspace number 7
bindsym $mod+8 workspace number 8
bindsym $mod+9 workspace number 9
bindsym $mod+0 workspace number 10
bindsym $mod+n workspace number 11
bindsym $mod+m workspace number 12

bindsym Mod1+1 move container to workspace number 1
bindsym Mod1+2 move container to workspace number 2
bindsym Mod1+3 move container to workspace number 3
bindsym Mod1+4 move container to workspace number 4
bindsym Mod1+5 move container to workspace number 5
bindsym Mod1+6 move container to workspace number 6
bindsym Mod1+7 move container to workspace number 7
bindsym Mod1+8 move container to workspace number 8
bindsym Mod1+9 move container to workspace number 9
bindsym Mod1+0 move container to workspace number 10
bindsym Mod1+n move container to workspace number 11
bindsym Mod1+m move container to workspace number 12
# --->WINDOW LAYOUT MANAGER<---
bindsym $mod+b splith
bindsym $mod+v splitv
bindsym $mod+w layout tabbed
bindsym $mod+e layout toggle split
bindsym $mod+f fullscreen
bindsym $mod+bracketleft resize shrink width 10 px
bindsym $mod+bracketright resize grow width 10 px
# Reassigned floating window hotkey 
bindsym $mod+space floating toggle
# Jump back to the previously used workspace
bindsym $mod+Tab workspace back_and_forth


# --->Custom User Modular Includes<---
# Launch Noctalia Shell on startup
exec noctalia
include ~/.config/sway/user.d/*.conf
include ~/.config/sway/noctalia
exec systemctl --user start sway-session.target
# GTK Dark Mode
exec {
    gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita-dark'
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
}   
# Import environment variables into systemd and D-Bus
exec systemctl --user import-environment DISPLAY WAYLAND_DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP
exec hash dbus-update-activation-environment 2>/dev/null && \
  dbus-update-activation-environment --systemd DISPLAY WAYLAND_DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP
```
