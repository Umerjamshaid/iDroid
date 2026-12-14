# Running iDroid from a Windows PC

A Windows computer can take two different roles with iDroid: it can be the
**display and input** for a guest system that runs on an arm64 Android phone
(any Windows PC), or it can be the **host** that runs the guest itself —
which today means an **arm64** Windows device running iDroid's Docker image
under WSL2. This page describes both roles and the limits on x86-64
machines.

## Windows as the display: macOS Desktop on a computer

Any Windows PC works here. macOS runs on the phone; the PC shows the desktop
in a window over USB, with the PC's keyboard and mouse mapped to the guest
(`app/src/dev/idroid/panel/MacDesktop.java`, `MacKeyMap.java`). The phone's
screen can instead go to an external monitor over USB-C; the phone then acts
as the trackpad (`MacExternalDisplay.java`, `ExternalTrackpad.java`).

1. Install the iDroid APK on an arm64 Android phone and follow the setup
   guide. At the welcome step (or in Settings), pick **Mac** as the device:
   the app downloads the macOS 27.2.1 (26B131) restore members for the
   MacBook Air M1 profile straight from Apple's servers — about 13.7 GB of
   the 25.6 GB IPSW via range requests — and needs roughly 65 GB of free
   storage (`app/src/dev/idroid/panel/Device.java`, `MAC`).
2. Enable USB debugging on the phone (Settings → Developer options).
3. Install scrcpy on the PC:
   ```powershell
   winget install Genymobile.scrcpy
   ```
4. Connect the phone by USB and open the app's **Desktop on a computer**
   mode, or run scrcpy yourself. Touch input on the phone stays available:
   macOS uses native touchscreen gestures by default, and
   **Settings → macOS touch input** switches to a trackpad-style mode
   without rebooting (`docs/architecture.md`).

## Windows as the host: arm64 Windows through WSL2

The guest user space of every supported system — iOS, iPadOS, macOS 27,
watchOS — is arm64, and `ikernel` runs it on the CPU directly, standing in
for XNU on top of Linux primitives (`seccomp`, `fork`, shared mmaps; see
`AGENTS.md`). WSL2 provides a real arm64 Linux kernel on arm64 Windows
devices, so the Docker path that works on arm64 Linux and Apple Silicon Macs
works there too. Current WSL2 kernels (5.15 or newer) satisfy iDroid's
Linux 5.13+ floor.

Requirements:

- An arm64 Windows 11 device (Snapdragon-based Windows on ARM PCs).
- At least 8 GB of RAM available to the WSL2/Docker VM, and ~40 GB of free
  disk for the iPhone profile — 65 GB if you plan to install the Mac
  profile (`README.md`, `Device.java`).
- Docker Desktop for ARM64, WSL2 backend.

Steps:

```powershell
wsl --install            # installs an arm64 Linux distro on ARM64 Windows
```

Then, inside WSL (or via Docker Desktop):

```sh
docker run --rm -it \
    -p 127.0.0.1:8080:8080 \
    -v idroid-data:/data \
    ghcr.io/tiann/idroid:latest
```

Open `http://127.0.0.1:8080` and follow the first-run guide. The Docker
host path is documented against the iPhone profile; the Mac profile is new
(v0.5-era code), so if the container's guide does not offer it yet, use the
APK on a phone for macOS and follow the project's issues for container
support. Expect CPU rendering on this path: hardware acceleration is built
around Android GPUs (`reims-vgpu` / `metal2vulkan`).

## x86-64 Windows PCs: why there is no host path

- The guests ship arm64 binaries only, and `ikernel` executes them on the
  CPU without emulation. On an x86-64 PC the same user space would need
  full instruction emulation (QEMU TCG class) — far too slow for a desktop
  and a different architecture from this project's design.
- The host substrate must be Linux (`seccomp`-trapped system calls, `fork`
  per guest process, shared-memory kernel state). Native Windows cannot
  provide it; WSL2 can, but only its arm64 kernel runs the guests at speed.
- Microsoft retired Windows Subsystem for Android in March 2025, and an
  Android app container would not have lifted the guest's process limits
  anyway.

For macOS on Intel/AMD hardware, the community options outside this project
remain a Hackintosh (OpenCore — capped at macOS Tahoe 26, the last Intel
release) or [OSX-KVM](https://github.com/kholia/OSX-KVM) on a Linux host.

## See also

- [README.md](../README.md) — requirements, the Docker quick start, and the
  supported host list.
- [KNOWN-ISSUES.md](../KNOWN-ISSUES.md) — device, kernel, and CPU floors.
- [architecture.md](architecture.md) — how `ikernel`, the app, and the
  display and input links work.
