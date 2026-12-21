# DeckX Control Studio

**The companion desktop application for DeckX hardware controllers.**


DeckX Control Studio is the desktop companion for configuring and
managing DeckX hardware controllers. It brings device configuration,
custom touch layouts, plugins, soundboard audio routing, and firmware
updates together in one application.

-   **Website:** https://deckx.com.lk
-   **Application ID:** `lk.com.deckx.ControlStudio`
-   **Platform:** Linux (Flatpak) and Windows
-   **Linux distribution:** Flathub (publication pending)

## Features

-   **Custom touch layouts** --- Create and manage layouts for your
    DeckX controller.
-   **Plugin support** --- Extend the controller with additional
    functionality.
-   **Soundboard and audio routing** --- Configure soundboard actions
    and audio routing.
-   **Firmware updates** --- Manage supported DeckX device firmware
    updates.
-   **Desktop control studio** --- Configure and manage your DeckX
    hardware from your computer.

Feature availability may depend on the connected DeckX device and
application version.

## Linux

DeckX Control Studio is distributed for Linux as a Flatpak.

### Install from Flathub

The Flathub listing is not yet published. Once it becomes available,
install the application with:

``` bash
flatpak install flathub lk.com.deckx.ControlStudio
```

Do not use this command until the application has been published on
Flathub.

### Run

After installation:

``` bash
flatpak run lk.com.deckx.ControlStudio
```

## Repository contents

This repository contains the Linux Flatpak packaging and related release
resources for DeckX Control Studio.

-   `flatpak/` --- Flatpak manifest and packaging configuration.
-   `screenshots/` --- Application screenshots used for presentation and
    store metadata.
-   `README.md` --- Project and repository information.

## Releases and updates

Application releases are developed and published by DeckX. Linux
packaging updates are maintained through this repository and submitted
to Flathub when required.

A new application release does not become available to Flathub users
automatically just because it has been published elsewhere. The Flatpak
packaging must reference the appropriate release source and checksum,
pass the required build checks, and be published through Flathub.

For release information, visit the DeckX website:

https://deckx.com.lk

## Support

For product information, updates, and support, visit:

**https://deckx.com.lk**

## About DeckX

DeckX is a hardware and software project developed by DeckX Development.
