<p align="center">
  <picture>
    <source srcset="branding/bowshock-wide.svg" media="(prefers-color-scheme: dark)">
    <img src="branding/bowshock-wide-light.svg" alt="Bowshock: a pale blue sphere with a bow-shaped arc in front of it, next to the word BOWSHOCK" width="640">
  </picture>
</p>

An atomic (image-based) Fedora KDE system for the Microsoft Surface Pro X,
built on the [Surface Pro X Fedora kit](https://github.com/Aurora-StFM/surface-pro-x-fedora).

> [!WARNING]
> - Work in progress
> - Made with heavy assistance from LLMs
> - Not affiliated with or endorsed by [linux-surface](https://github.com/linux-surface) or [other projects](#special-thanks) porting alternative operating systems on the Surface Pro X
> - Not an official Fedora product, and not affiliated with or endorsed by the Fedora Project. Fedora and the Fedora logo are trademarks of Red Hat, Inc. Issues are not to be reported to Fedora's bugzilla or forums.

> [!NOTE]
> This README is a rough draft. Parts marked *planned* describe how
> Bowshock is meant to work once images are built; nothing is published yet.

## About & Features

Bowshock is a custom [Fedora Atomic](https://fedoraproject.org/atomic-desktops/)
image for the Microsoft Surface Pro X (SQ1 and SQ2, Qualcomm SC8180X), built
with [bootc](https://containers.github.io/bootc/). It takes the hardware
support from the [Surface Pro X Fedora kit](https://github.com/Aurora-StFM/surface-pro-x-fedora)
and ships it as one image: instead of installing Fedora and then adding the
kit's packages, you install Bowshock and the Surface support is already
there, updated together with the rest of the system.

Bowshock adds the following to Fedora KDE Plasma:

- The linux-surface Surface Pro X kernel (`kernel-spx`), with the kit's
  patches for the display, audio, sensors, sleep and power.
- The Surface Pro X firmware: WiFi and modem DSP, GPU, Bluetooth, audio.
- `surface-pro-x-support`: boot entries with the Surface's device tree,
  initramfs settings, udev rules, power profiles tuned for the SC8180X
  (KDE's Power Save, Balanced and Performance), and audio that survives
  sleep.
- [Lambda Manager](https://github.com/Aurora-StFM/lambda-manager), a
  KDE replica of the Surface app: device and battery details, the Type
  Cover and pen, power modes, and buttons to start or restart audio,
  sensors and touch. It also shows the Adreno GPU in Plasma's System
  Monitor.
- Multitouch and the Surface Pen through [iptsd](https://github.com/linux-surface/iptsd),
  and screen rotation through the sensor stack, both built in instead of
  set up by hand. *(planned)*
- A fix for GTK 4 apps that draw corrupted on the Adreno 680. *(planned:
  as Lambda Manager's switch, on by default)*

What works on the hardware, and what doesn't yet, is in the kit's
[status table](https://github.com/Aurora-StFM/surface-pro-x-fedora#status).
Bowshock has the same hardware support as the kit version it's built from.

### Features from Fedora Atomic

- Updates are downloaded in the background and applied as a whole on the
  next boot; a broken update can't leave the system half-updated.
- The previous image stays installed, so you can boot back into it from the
  boot menu if an update causes problems.
- The system files are read-only, so they can't drift from what was tested.
  Apps come from Flathub, and command-line tools can live in
  [Toolbx](https://containertoolbx.org/) or Distrobox containers.
- Fedora packages can still be added to the image with `rpm-ostree install`
  and are kept across updates.
- SELinux enabled and configured out of the box.

## Why

The kit installs Fedora and then layers the Surface's
packages on top. That works, but every kernel or support update is
installed on the Surface itself, and a bad combination can leave it
unable to boot until you fix it by hand.

With an image, all of that is built and tested once, ahead of time. The
Surface just downloads the finished system, and if something goes wrong,
the last working version is one reboot away. That matters on a device
where the kernel, firmware and device tree all have to match.

## Installation

*(planned)*

<!-- TODO: decide between an installer ISO and rebasing an existing Fedora
     Atomic install; the kit's dual-boot installer may carry over. -->

Like the kit, Bowshock can be installed next to Windows (dual boot) or on
its own, using the whole drive. See the kit's
[Installation guide](https://github.com/Aurora-StFM/surface-pro-x-fedora/wiki/Installation)
for preparing the Surface (BitLocker recovery key, Secure Boot) until
Bowshock has its own.

To switch an existing Fedora Atomic install on a Surface Pro X to Bowshock:

```bash
sudo bootc switch ghcr.io/aurora-stfm/bowshock:latest
```

## Documentation

- [Surface Pro X Fedora kit wiki](https://github.com/Aurora-StFM/surface-pro-x-fedora/wiki):
  hardware status, troubleshooting, and how the Surface support works
- [Hardware findings](https://github.com/Aurora-StFM/surface-pro-x-fedora/wiki/Hardware-findings):
  what's known about the SC8180X and the Surface Pro X under Linux
- [Fedora Atomic Desktops documentation](https://docs.fedoraproject.org/en-US/fedora-kinoite/):
  updates, rollbacks and installing software on an atomic system

## Verification

*(planned)*

Images will be signed with sigstore's [cosign](https://docs.sigstore.dev/cosign/key_management/overview/).
To verify an image, download `cosign.pub` from this repository and run:

```bash
cosign verify --key cosign.pub ghcr.io/aurora-stfm/bowshock
```

## Reporting problems

Open an issue in this repository. If the problem is with the hardware
(something that also happens with the kit), it can go to the
[kit's issues](https://github.com/Aurora-StFM/surface-pro-x-fedora/issues)
instead. Please don't report Bowshock problems to Fedora, linux-surface or
Universal Blue.

## Special Thanks

Bowshock mostly packages other people's work:

- [linux-surface](https://github.com/linux-surface), and Maximilian Luz
  (qzed) in particular, for the Surface Pro X kernel, device tree, firmware
  tooling and documentation.
- [linux-msm](https://github.com/linux-msm) and the upstream Qualcomm
  kernel developers, for the SC8180X support the kernel is built on.
- [Googlebook OS for the Surface Pro X](https://github.com/lhf1a/googlebookos_surface_pro_x),
  for sleep, display, GPU and microphone fixes.
- [Universal Blue](https://universal-blue.org/), whose
  [Bazzite](https://github.com/ublue-os/bazzite) and
  [Aurora](https://github.com/ublue-os/aurora) showed how to build and ship
  a custom Fedora Atomic image.
- The [Fedora Project](https://fedoraproject.org/), for Fedora KDE Plasma
  and Fedora Atomic.

## Build Your Own

*(planned)*

Bowshock will be built entirely with GitHub Actions. To build your own,
fork this repository, add a cosign signing key as the `SIGNING_SECRET`
repository secret, replace `cosign.pub` with your public key, and run the
build workflow.

## License

<!-- TODO: pick a license (the kit uses MIT for its own files). -->

