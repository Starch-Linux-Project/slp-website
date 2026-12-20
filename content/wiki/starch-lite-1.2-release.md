---
title: Starch Lite 1.2 Release
description: |-
  Release notes and information for Starch Lite 1.2
  (Edited by Tundra before publish)
category: content/wiki-categories/releases.yml
date: 2026-12-20
---
**Starch Lite 1.2 is released!**

As mentioned in the release notes for Starch Linux 1.4, Starch Lite is now its own distribution! While the technical changes in this release aren't nearly as extensive as those in Starch Linux 1.4, this is a fairly significant release for Starch Lite and its future development.

**Existing Starch Lite Systems:**

Since Starch Lite uses Artix Linux repositories, existing installations will continue to receive updates through their respective repositories. You do not need to reinstall simply to keep your system up to date.

You can manually configure older installations to replicate the 1.2 experience, but if you want the complete 1.2 experience out of the box, I recommend a fresh installation.

**Architecture and project decisions:**

I decided to separate Starch Linux and Starch Lite into two independently developed and distributed operating systems. Given the architectural differences between the two, I believe this makes considerably more sense than continuing to offer Starch Lite as an alternative configuration of Starch Linux.

Starch Lite will continue to utilize Artix Linux, OpenRC, and the Xfce desktop environment. Much like my decision to consolidate Starch Linux to COSMIC, I would rather provide one well-configured and distinctly customized desktop experience than maintain a variety of configurations.

I'd also like to clarify that Starch Lite isn't exclusively intended for older or less capable computers. While it is certainly a good option for such hardware, there is nothing wrong with wanting a lightweight and relatively traditional desktop experience on modern hardware. Just because you have the resources doesn't mean you need to use them.

Starch Lite 1.2 primarily focuses on improving the existing desktop experience and cleaning up leftovers from its time as a Starch Linux installation profile.

## Changelog:

- Starch Lite is now developed and distributed independently of Starch Linux rather than as an alternative installation profile.
- The installer now automatically enters fullscreen upon launch.
- The installer now correctly searches for the fastest available package mirror.
- Removed the touch device prompt and on-screen keyboard option from the installer.
- There are functional keyboard shortcuts and hotkeys in an intuitive fashion. (Super launches the whisker menu)

## Bug fixes and reliability improvements:

- Corrected Pacman database ownership issues, also seen in Starch Linux

**In Short;**

I'm quite happy to see Starch Lite become its own distribution, and I look forward to developing it alongside Starch Linux. They compliment each other nicely.

As always, do the necessary research to determine what best fits your needs. A lightweight operating system doesn't have to be a lesser operating system, nor does a more comprehensive desktop experience necessarily make for a better one.

I hope everyone enjoys Starch Lite 1.2.

Merry computations,

SethDoesTech