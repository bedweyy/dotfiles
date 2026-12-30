# dotfiles

My Void Linux (glibc) setup, so I can reinstall without doing everything again.

## Layout

```
dotfiles/
├── home/          # config files, same paths as in $HOME
├── packages.txt   # manually installed packages
├── services.txt   # enabled runit services
└── install.sh     # installs packages, links configs, enables services
```

## Fresh install

1. Install Void (glibc) and log in as your normal user.
2. Connect to the network.
3. Run:

```sh
sudo xbps-install -Su xbps
sudo xbps-install -S git
git clone https://github.com/USERNAME/dotfiles.git ~/dotfiles
sh ~/dotfiles/install.sh
sudo reboot
```

The HTTPS address works without an SSH key if the repo is public. For a private repo, set up GitHub login first.

If `stow` reports a conflict, rename the existing file (for example `mv ~/.bashrc ~/.bashrc.bak`) and run the script again.

## Updating this repo

After installing packages or enabling services:

```sh
cd ~/dotfiles
xbps-query -m | xargs -n1 xbps-uhelper getpkgname > packages.txt
ls /var/service > services.txt
git add -A
git status      # check that no secrets are listed
git commit -m "Update setup"
git push
```

## NVIDIA (real hardware only)

Skip this in a Hyper-V VM. On the PC with the RTX 3060 Ti:

```sh
sudo xbps-install -S void-repo-nonfree
sudo xbps-install -S nvidia
```

Keep `nvidia` packages out of `packages.txt`.

## Never commit

- SSH private keys (`~/.ssh/`)
- `~/.secrets`, `.env` files, tokens and passwords

## Not covered

Changes in `/etc`, Flatpak apps and personal files. Back these up separately.
