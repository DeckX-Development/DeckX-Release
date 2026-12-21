# Flathub Packaging (`lk.com.deckx.ControlStudio`)

## 1. Local Build & Test (Fedora / Ubuntu)

```bash
sudo dnf install -y flatpak flatpak-builder
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install -y flathub org.freedesktop.Platform//24.08 org.freedesktop.Sdk//24.08

cd packaging/flatpak
flatpak-builder --user --install --force-clean build-dir lk.com.deckx.ControlStudio.yml
flatpak run lk.com.deckx.ControlStudio
```

## 2. Flathub Linter Check (Required before PR)

```bash
flatpak install -y flathub org.flatpak.Builder
flatpak run --command=flatpak-builder-lint org.flatpak.Builder manifest lk.com.deckx.ControlStudio.yml
```

## 3. Submit & Verify Domain (`deckx.com.lk`)

1. Ensure `v2.2.29` is **published** (not draft) on GitHub Releases so Flathub CI can download `deckx-control-studio-2.2.29-linux-x64.tar.gz`.
2. Add `<screenshots>` with public HTTPS PNG URLs inside `lk.com.deckx.ControlStudio.metainfo.xml` (Flathub requires at least 1 screenshot).
3. Fork `https://github.com/flathub/flathub`, create a branch from `new-pr`, copy the files from `packaging/flatpak/`, and open a Pull Request titled `Add lk.com.deckx.ControlStudio`.
4. Once accepted, go to Flathub Developer Portal -> Verification -> Website verification, and host the provided token at:
   `https://deckx.com.lk/.well-known/org.flathub.VerifiedApps.txt`
