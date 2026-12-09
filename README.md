# 🍺 homebrew-tap

<div align="center">

**Homebrew casks for 4q4r's Go tools**

One tap, one cask, and `anicli` — an anime browser and downloader TUI — lands on your `PATH`, built for macOS and Linux on both Intel and ARM.

[![Homebrew](https://img.shields.io/badge/Homebrew-Tap-FBB040?style=for-the-badge&logo=homebrew&logoColor=black)](https://brew.sh/)
[![Cask](https://img.shields.io/badge/Artifact-Cask-FBB040?style=for-the-badge&logo=homebrew&logoColor=black)](https://docs.brew.sh/Cask-Cookbook)
[![GoReleaser](https://img.shields.io/badge/Generated-GoReleaser-00A3E0?style=for-the-badge&logo=go&logoColor=white)](https://goreleaser.com/)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux-333333?style=for-the-badge&logo=linux&logoColor=white)](#-requirements)
[![Casks](https://img.shields.io/badge/Casks-1-2ea44f?style=for-the-badge)](#-available-casks)
[![License](https://img.shields.io/badge/License-none%20declared-red?style=for-the-badge)](#-license)

[Available casks](#-available-casks) · [Installation](#-installation) · [Usage](#-usage) · [How it works](#-how-it-works) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [Available casks](#-available-casks)
- [How it works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Usage](#-usage)
- [Limitations](#-limitations)
- [License](#-license)

---

## 📦 Available casks

This tap ships exactly one cask. There are no formulae, no other casks, and no
helper scripts in the repository.

| Cask | Installs | Command | Version | Platforms |
| :-- | :-- | :-- | :-- | :-- |
| `anicli-go` | the `anicli` binary — an anime browser and downloader TUI for anilibria | `brew install --cask anicli-go` | `1.0.3` | macOS Intel, macOS ARM, Linux Intel, Linux ARM |

The cask description recorded in `Casks/anicli-go.rb` is *"Anime browser &
downloader TUI (anilibria)"*, and its homepage points at
[`4q4r/anicli-go`](https://github.com/4q4r/anicli-go).

### Artifacts per platform

Each platform block downloads one prebuilt release asset and renames it to
`anicli` on installation, so the command you type is always `anicli` — never
the long release filename.

| Platform | Release asset | Installed command |
| :-- | :-- | :-- |
| macOS Intel | `anicli-go_1.0.3_darwin_amd64` | `anicli` |
| macOS ARM | `anicli-go_1.0.3_darwin_arm64` | `anicli` |
| Linux Intel | `anicli-go_1.0.3_linux_amd64` | `anicli` |
| Linux ARM | `anicli-go_1.0.3_linux_arm64` | `anicli` |

Every asset is pinned to a SHA-256 checksum inside the cask, so an unexpected
upstream artifact change fails the install instead of silently shipping.

---

## ⚙️ How it works

The cask is not hand-written. GoReleaser renders it on each upstream release,
which is why the file carries a `DO NOT EDIT` banner and a `livecheck` stanza
that is skipped on purpose.

```mermaid
flowchart LR
    A["anicli-go release<br/>tag v1.0.3"] -->|GoReleaser renders| B["Casks/anicli-go.rb<br/>version + 4 assets + SHA-256"]
    B -->|committed and pushed| C["github.com/4q4r/homebrew-tap"]
    C -->|brew tap 4q4r/tap| D["local tap clone"]
    D -->|brew install --cask anicli-go| E["anicli on PATH"]
```

1. An `anicli-go` release publishes four platform binaries.
2. GoReleaser writes `Casks/anicli-go.rb` with the new `version`, the four
   download URLs, their checksums, and the `target: "anicli"` rename.
3. The rendered cask is committed to this repository.
4. `brew tap 4q4r/tap` clones this repository into Homebrew's tap directory,
   where `Casks/` is discovered automatically.
5. `brew install --cask anicli-go` selects the block matching your OS and CPU,
   verifies the checksum, and links the binary as `anicli`.

Because the cask resolves its URLs from `#{version}`, a version bump is the
only edit a release needs — the download URLs follow automatically.

---

## 📂 Project Structure

```text
homebrew-tap/
└── Casks/
    └── anicli-go.rb   # generated cask: version pin, 4 platform artifacts,
                       # SHA-256 checksums, `target: "anicli"` rename
```

That is the entire repository. There is no `Formula/` directory, no CI
workflow, no test suite, and no `LICENSE` file.

---

## ✅ Requirements

- **Homebrew** — installed and on your `PATH` (`brew --version` should answer).
- **No compiler or Go toolchain** — every artifact is a prebuilt release
  binary, so installation is a download plus a checksum check.
- **A supported platform block** — the cask declares macOS and Linux on Intel
  and ARM only. Other architectures have no artifact here.

Nothing else is required. The cask installs a single executable and needs no
services, configuration files, or dependencies.

---

## 🚀 Installation

### 1. Tap the repository

```bash
brew tap 4q4r/tap
```

`4q4r/tap` resolves to `github.com/4q4r/homebrew-tap`; Homebrew strips the
`homebrew-` prefix and clones the repository into its tap directory.

### 2. Install the cask

```bash
brew install --cask anicli-go
```

You can skip the separate tap step and let Homebrew do both at once:

```bash
brew install --cask 4q4r/tap/anicli-go
```

### 3. Verify

```bash
brew list --cask | grep anicli-go
anicli --help
```

If `anicli` is not found, the binary was installed outside your `PATH`; check
`brew --prefix` and the cask's binary link target.

### Upgrading and removing

```bash
brew upgrade --cask anicli-go   # move to the version currently pinned in the cask
brew uninstall --cask anicli-go # remove the binary
brew untap 4q4r/tap             # stop tracking this tap
```

---

## 🛠️ Usage

After installation the entry point is a single command:

```bash
anicli
```

That launches the TUI described by the cask. Flags, key bindings, provider
behaviour, and configuration belong to the upstream program, not to this tap —
read [`4q4r/anicli-go`](https://github.com/4q4r/anicli-go) for those. This
repository documents packaging only, and the cask declares no options, no
`zap` stanza, and no post-install steps.

---

## ⚠️ Limitations

- **Generated, not authored.** `Casks/anicli-go.rb` carries
  `# This file was generated by GoReleaser. DO NOT EDIT.` Direct edits are lost
  on the next release; packaging fixes belong in the upstream release pipeline.
- **`livecheck` is disabled by design.** The cask skips live version discovery
  because the version is rendered at release time. `brew livecheck` will not
  find newer versions here — `brew upgrade` follows whatever version the cask
  currently pins.
- **Casks are a macOS-first artifact type.** The Linux blocks are declared and
  checksum-pinned, but whether `brew install --cask` is available on your Linux
  Homebrew build depends on that build. If it is not, download the matching
  asset from the upstream releases page directly.
- **No version history beyond git.** The tap keeps one cask version at a time;
  older versions are not retained as separate files.
- **No secrets or credentials are involved** — the cask contains only public
  release URLs and their checksums.

---

## 📄 License

**This repository has no license file.** There is no `LICENSE`, `LICENSE.md`,
`COPYING`, or any other grant of terms anywhere in the tree.

The only content is a generated cask definition that points at upstream
`anicli-go` release artifacts. Nothing here grants rights to redistribute,
modify, or reuse those artifacts — the terms that apply are the ones set by the
upstream project in [`4q4r/anicli-go`](https://github.com/4q4r/anicli-go).
Review them before redistributing anything from this tap.
