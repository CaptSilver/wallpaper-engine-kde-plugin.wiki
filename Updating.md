# Updating

## AUR

```bash
yay -Syu wallpaper-engine-kde-plugin-new-fork
```

The `-new-fork` package rebuilds against the latest `main` each upgrade.

## COPR (Fedora / Bazzite / rpm-ostree)

```bash
# Standard Fedora
sudo dnf upgrade wallpaper-engine-kde-plugin-qt6
systemctl --user restart plasma-plasmashell.service

# rpm-ostree (Bazzite, Silverblue, Kinoite)
sudo rpm-ostree upgrade
systemctl reboot
```

On rpm-ostree systems only `rpm-ostree upgrade` re-resolves layered packages; `uupd` and `bootc upgrade` fetch the base image and leave the plugin at whatever build you layered. It also only works for a package layered **by name**, the way [Installation](Installation#fedora--bazzite--rpm-ostree-copr) does it. One layered from an `.rpm` file is pinned to that file.

To pick up new builds without doing it by hand, let rpm-ostree stage them for the next boot:

```bash
sudo sed -i 's/^#\?AutomaticUpdatePolicy=.*/AutomaticUpdatePolicy=stage/' /etc/rpm-ostreed.conf
sudo rpm-ostree reload
sudo systemctl enable --now rpm-ostreed-automatic.timer
```

## From source

```bash
cd wallpaper-engine-kde-plugin
git pull
git submodule update --init --force --recursive
cmake --build build
sudo cmake --install build
systemctl --user restart plasma-plasmashell.service
```

> The scene renderer is pulled in as a Git submodule — `git submodule update` is what picks up renderer updates. Skipping it leaves you with a stale renderer even after `git pull` succeeds.

## Self-built RPM

Rebuild as in [Installation → Building the RPM yourself](Installation#building-the-rpm-yourself), then install the new file. The paths below are for the one-command route; a by-hand build is under `~/rpmbuild/RPMS/x86_64/` instead.

```bash
# Standard Fedora
sudo dnf upgrade ~/wallpaper-engine-kde-plugin-qt6-*.rpm

# rpm-ostree (Bazzite, Silverblue, Kinoite) — swap the layered file for the new one
sudo rpm-ostree install --uninstall=wallpaper-engine-kde-plugin-qt6 ~/wallpaper-engine-kde-plugin-qt6-*.rpm
systemctl reboot
```
