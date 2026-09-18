# Uninstalling

## AUR

```bash
yay -R wallpaper-engine-kde-plugin-new-fork
```

## COPR / RPM

```bash
# Standard Fedora
sudo dnf remove wallpaper-engine-kde-plugin-qt6
sudo dnf copr remove captsilver666/wallpaper-engine-kde-plugin
systemctl --user restart plasma-plasmashell.service

# rpm-ostree (Bazzite, Silverblue, Kinoite)
sudo rpm-ostree uninstall wallpaper-engine-kde-plugin-qt6
sudo dnf5 copr remove captsilver666/wallpaper-engine-kde-plugin
systemctl reboot
```

The `copr remove` lines delete the repo file so the package manager stops checking it. Skip them if you installed a self-built RPM and never enabled the COPR.

## From source

1. Remove the files listed in `build/install_manifest.txt` (cmake generates this when you ran `cmake --install`):

   ```bash
   cd wallpaper-engine-kde-plugin
   sudo xargs rm -v < build/install_manifest.txt
   ```

2. Unregister the Plasma wallpaper package:

   ```bash
   kpackagetool6 -t Plasma/Wallpaper -r com.github.captsilver.wallpaperEngineKde
   ```

3. Restart Plasma:

   ```bash
   systemctl --user restart plasma-plasmashell.service
   ```

## Cleaning per-user config

If you also want to clear per-wallpaper settings (the JSON files the plugin writes for each wallpaper's properties):

```bash
rm -rf ~/.local/share/plasma/wallpapers/com.github.captsilver.wallpaperEngineKde/
# and any plugin-specific config in:
ls ~/.config | grep -i wallpaper
```
