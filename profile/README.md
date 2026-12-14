<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/obuntu-wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/obuntu-wordmark-light.svg">
  <img src="../assets/obuntu-wordmark-light.svg" alt="Obuntu" height="64">
</picture>

### Built for you. Approved for work.

Obuntu is a stripped-back, security-first workstation built on **genuine Ubuntu 26.04.1 LTS**.

We strip out legacy GNOME and XFCE bloat, block Canonical, browser and CLI telemetry by default, and replace the desktop with a fast **Hyprland + Quickshell** environment, bootable **Btrfs GRUB rollback**, zero-RAM CVE scanning, and optional local-first AI tools. Underneath, `/etc/os-release`, the Canonical kernel, and every official Ubuntu base package stay 100% untouched — so Qualys, Trivy, Nessus, and Cyber Essentials Plus scanners see standard Ubuntu with zero exceptions.

<img src="../assets/obuntu-desktop.png" alt="Obuntu desktop running Hyprland, Quickshell top bar, 36px obsidian dock, dark Thunar, Foot terminal and welcome notification" width="100%">

**[Website](https://obuntu-os.github.io/obuntu/)** · **[Download ISO](https://obuntu-os.github.io/obuntu/download/)** · **[Try in Browser](https://obuntu-os.github.io/obuntu/try/?boot=1)** · **[Security & Compliance](https://obuntu-os.github.io/obuntu/security/)** · **[Latest Release](https://github.com/obuntu-os/obuntu/releases/latest)**

---

## Repositories

| Repository | What lives here |
|---|---|
| **[obuntu-os/obuntu](https://github.com/obuntu-os/obuntu)** | Core workstation packages (`obuntu-core`, `obuntu-desktop`, `obuntu-security`, `obuntu-ai`, `obuntu-workstation`), compiled `quickshell` and `waypilot-core` Rust accelerator, single-file `<2 GiB` `amd64` + `arm64` ISO builder, GPG-signed multi-arch APT repo, native Try Obuntu apps (macOS / Windows / WSL2 / Linux), and website. |
| **[obuntu-os/homebrew-obuntu](https://github.com/obuntu-os/homebrew-obuntu)** | Official macOS Homebrew tap (`brew install --cask obuntu-os/obuntu/try-obuntu`) for Apple Silicon Macs with zero Gatekeeper warnings. |
| **[obuntu-os/.github](https://github.com/obuntu-os/.github)** | Organization profile, community health files, and shared branding assets. |

---

## What makes Obuntu different

- **Real Ubuntu underneath, real `obuntu-*` APT packages on top.** Official Ubuntu base and security packages are never forked or modified. Obuntu itself ships as **7 GPG-signed multi-arch APT packages** (`obuntu-core`, `obuntu-desktop`, `obuntu-security`, `obuntu-ai`, `obuntu-workstation`, `quickshell`, and `waypilot-core`), so `sudo apt update && sudo apt upgrade` updates everything cleanly.
- **Fast Wayland desktop, zero desktop bloat.** Hyprland, Quickshell, a 36px obsidian dock, 16 coordinated themes (`Obuntu Obsidian` default), standalone Thunar with SMB/SFTP/Tailscale browsing (`obuntu-connect`), and zero-RAM drop-in AppImage integration (`obuntu-appimage`). GNOME and XFCE sessions are purged and APT-pinned out while normal Ubuntu tools (`snapd`, CUPS, Flatpak, Brave, Foot, Ghostty, NVIDIA/AMD/Intel drivers) keep working.
- **Zero telemetry and locked-down defaults.** `obuntu-privacy` removes and pins out `apport`, `whoopsie`, `ubuntu-report`, `popularity-contest`, and `kerneloops`, hardens 6 browsers (keeping Safe Browsing on), and sets 17 CLI/SDK opt-outs. Ships with Canonical UEFI Secure Boot, LUKS2 encryption, `ufw`, AppArmor, `auditd`, `fail2ban`, `obuntu-trivy` (Trivy + live Canonical USN + CISA KEV), and `obuntu-diag` CE+ evidence exports.
- **Whole-OS GRUB rollback.** Encrypted Btrfs (`@` + `@home`) with automatic pre/post-`apt` Snapper snapshots. If a driver or update ever misbehaves, reboot straight into the previous snapshot from GRUB.
- **Local-first AI, hardware LLM tuning and Wayland computer control.** Optional and local-only by default: Universal AI Hub (`obuntu-ai`, 23 providers), `obuntu-llm` 4-tier VRAM/RAM/NVMe/RPC GGUF splitter with native C/C++ hardware profiling, `obuntu-computer` backed by zero-`unsafe` Rust `waypilot-core` with sub-1 ms `Esc Esc` kill switch and hard human safety gates, and local OpenWhisper live streaming dictation.

---

## Try or install Obuntu

| Platform | Command / Download |
|---|---|
| **macOS (Apple Silicon)** | `brew install --cask obuntu-os/obuntu/try-obuntu` |
| **Windows 10/11 (VM + WSL2)** | Download [Try-Obuntu-Windows-x64.exe](https://github.com/obuntu-os/obuntu/releases/latest/download/Try-Obuntu-Windows-x64.exe) or [Try-Obuntu-Windows-x64.msix](https://github.com/obuntu-os/obuntu/releases/latest/download/Try-Obuntu-Windows-x64.msix) — supports both full WHPX Desktop VM and native Ubuntu 26.04.1 WSL2 (`obuntu-core obuntu-security obuntu-ai`) |
| **Linux (KVM VM)** | `curl -fsSL https://raw.githubusercontent.com/obuntu-os/obuntu/master/scripts/try-obuntu.sh \| bash` |
| **Bare-metal ISO (`amd64` / `arm64`)** | Download single-file `<2 GiB` ISOs from [GitHub Releases](https://github.com/obuntu-os/obuntu/releases/latest) (flash to USB or drop onto Ventoy) |
| **Existing Ubuntu 26.04 LTS** | `curl -fsSL https://raw.githubusercontent.com/obuntu-os/obuntu/master/scripts/obuntu-customize.sh \| sudo bash` |

---

## Licensing & Transparency

- **Open Source:** MIT Licensed ([LICENSE](https://github.com/obuntu-os/obuntu/blob/master/LICENSE)).
- **Code Signing & Privacy:** See our [Code Signing Policy](https://github.com/obuntu-os/obuntu/blob/master/docs/CODE-SIGNING-POLICY.md). Every release binary and ISO ships with verifiable `SHA256SUMS` built exclusively on public GitHub-hosted runners.
