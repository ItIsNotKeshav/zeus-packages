# zeus-packages

The signed apt and dnf package repository for [Zeus](https://github.com/ItIsNotKeshav/Zeus), a lightweight desktop WhatsApp client. It is served with GitHub Pages at https://itisnotkeshav.github.io/zeus-packages/, and the landing page (`index.html`) shows the current version and the install steps.

This repository is generated, not edited by hand. Each Zeus release runs `packaging/linux/make-repository.sh` in the Zeus repository's release workflow, which signs the packages and builds this site, then force-pushes it here as a single commit. Only the latest release is kept.

## Install

Ubuntu 24.04, Debian 13 and newer:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://itisnotkeshav.github.io/zeus-packages/zeus.asc | sudo tee /etc/apt/keyrings/zeus.asc > /dev/null
curl -fsSL https://itisnotkeshav.github.io/zeus-packages/zeus.sources | sudo tee /etc/apt/sources.list.d/zeus.sources > /dev/null
sudo apt update
sudo apt install zeus
```

Fedora 41 and newer:

```sh
sudo curl -fsSLo /etc/yum.repos.d/zeus.repo https://itisnotkeshav.github.io/zeus-packages/zeus.repo
sudo dnf install zeus
```

openSUSE:

```sh
sudo zypper addrepo https://itisnotkeshav.github.io/zeus-packages/zeus.repo
sudo zypper install zeus
```

The first install asks you to trust the signing key, `zeus.asc`. After that, new Zeus releases arrive with your normal system updates. Builds are published for x86_64 (amd64) and arm64 (aarch64).

Windows, macOS and AppImage builds are on the [Zeus releases page](https://github.com/ItIsNotKeshav/Zeus/releases/latest).

## Contents

| Path | What it is |
| --- | --- |
| `zeus.asc` | Public key that signs the repositories and every RPM |
| `zeus.sources` | apt source file (deb822 format) |
| `zeus.repo` | dnf and zypper repository file |
| `apt/` | Flat apt repository: `.deb` files, `Packages`, and `Release` signed as `InRelease` and `Release.gpg` |
| `rpm/` | rpm-md repository: `.rpm` files and `repodata/`, with `repomd.xml` signed as `repomd.xml.asc` |
| `index.html` | Landing page with the install steps |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
