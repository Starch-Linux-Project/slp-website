---
title: Starch Linux 1.4 Release
description: |-
  Release notes and information for Starch Linux 1.4
  (Edited by Tundra before publish)
category: content/wiki-categories/releases.yml
date: 2026-12-20
---
**Starch Linux 1.4 is released!**

I’d like to preface this by stating that this release is an absolutely massive shift, even more significant than 1.3 was. The release notes here are going to get more love than 1.3 did, as I plan on sitting on this release for a while. Thank you for your understanding. 

**Existing Starch Linux Systems:**

Since Starch Linux uses Arch Linux repositories, existing installations will continue to receive updates through their respective repositories. You do not need to reinstall simply to keep your system up to date.

You can manually configure older installations to replicate the 1.4 experience, but if you want the complete 1.4 experience out of the box, I recommend a fresh installation.

**Architecture and project decisions:** 

As seen in every release of Starch Linux so far, there are major changes to the operating system as a whole here. I decided to go closer to the original idea for Starch Linux by consolidating Starch Linux to only the COSMIC desktop. Instead of offering a variety of configurations which come feeling very stock with little to make them distinctly Starch Linux, I have decided to pick my favorite desktop and make it a genuinely unique but still reproducible experience. 

For those who like Starch Lite, do not worry. Starch Lite is now its own distribution separate from Starch Linux and will only ship Xfce. Starch Lite 1.2 will be released alongside this. Check the downloads page to see if it’s available and look for its release notes in the wiki.   

Starch Linux no longer comes in any “LTS” configurations, since even with an LTS kernel, Arch Linux is a strictly rolling release system. I also decided to ship the mainstream kernel rather than LTS. While the LTS kernel provides a longer maintenance lifecycle and a more conservative rate of change, I believe the newer hardware support and features of the mainstream kernel make it the better choice for Starch Linux.

Starch Linux is now easier to use than ever: you no longer need to use the terminal at all for everyday operation. The installed Linux system is configured for your computer, includes the Cosmic Store to get the apps you need, and Linux Update Utility is still available as Starch users have come to expect. 

## Changelog:

- Starch Linux and Starch Lite are now developed and distributed as separate distributions rather than installation profiles on a single ISO.
- Removed LTS branding and configuration options.
- Replaced KDE Plasma with COSMIC as the default and sole customized desktop environment.
- Migrated from the LTS Linux kernel to the mainstream Linux kernel.
- Added new Cosmic themes, Starch Meridian Dark replaces the old default dark theme
- Enabled automatic window tiling by default.
- Enabled media controls in the COSMIC panel by default.
- Replaced COSMIC System Monitor with Mission Center.
- Improved support for laptops with hybrid graphics.
- Added fingerprint reader support via Enroll.
- Improved touchscreen support throughout the installation process.
- Added brightnessctl and ddcutil for display brightness control
- Expanded hardware support with the inclusion of Marvell firmware and ModemManager in the installed system
- Updated Fastfetch to display both Pacman and Flatpak package counts.
- The installer now automatically enters fullscreen after the touch device prompt.
- Replaced strict COSMIC version requirements with compatibility checks.
- Configured COSMIC Greeter as the default display manager while leaving alternative display managers unmasked.
- Allowed unsigned local packages to be installed while retaining signature verification for repository packages.
- Improved compatibility with user-defined system configurations and modifications.

## Bug fixes and reliability improvements:

- Improved NVIDIA driver selection in the live environment.
- Added validation for Nouveau driver availability.
- Added validation for reserved usernames and group names before disk erasure.
- Improved handling of UEFI boot entry registration failures, allowing installation to continue when fallback EFI files are successfully validated.
- Improved preservation of user modifications to the fallback EFI loader.
- Corrected firewall rule reloading to prevent unrelated firewall tables from being flushed.
- Removed Starch's default firewall forwarding policy, allowing container and virtual machine managers to manage their own forwarding rules.
- Improved mkinitcpio configuration handling to respect user-defined HOOKS.
- Added EFI partition verification before kernel and Limine updates.
- Added post-installation validation of Limine source files to improve bootloader repair reliability.
- Clarified the text-console limitation of the installer's speech mode.
- Restricted package operation timeouts to downloads rather than entire transactions.
- Improved error reporting for interrupted package transactions.

**In Short;**

I hope everyone enjoys Starch Linux 1.4, I certainly enjoyed creating it and have enjoyed using it even more. As always, do the necessary research about any Linux distribution to see what fits your needs best or if it's worth modifying a distro to make it perfect for you. No distro is an end-all, be-all.

Merry computations,

SethDoesTech