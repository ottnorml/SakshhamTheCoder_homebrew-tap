# Homebrew Tap for adbt

This tap provides [adbt](https://github.com/SakshhamTheCoder/adbt), a keyboard-driven terminal user interface for Android Debug Bridge (ADB).

## Requirements

- [Homebrew](https://brew.sh/) on macOS or Linux (Intel/AMD64 or ARM64).
- Android Debug Bridge (`adb`) available on your PATH.

## Installation

```sh
brew install --cask SakshhamTheCoder/tap/adbt
```

Alternatively, add the tap first:

```sh
brew tap SakshhamTheCoder/tap
brew install --cask adbt
```

If ADB is not already installed, follow the [installation documentation](https://adbt-tui.vercel.app/docs/installation).

## Usage

Connect your Android device and run:

```sh
adbt
```

Check the installed version with `adbt --version`.

## Upgrade

```sh
brew update
brew upgrade --cask SakshhamTheCoder/tap/adbt
```

## Uninstall

```sh
brew uninstall --cask SakshhamTheCoder/tap/adbt
brew untap SakshhamTheCoder/tap
```

Only untap the repository if you no longer need its packages.

## Maintenance

The cask is generated and published by [GoReleaser](https://goreleaser.com/) from the [upstream adbt repository](https://github.com/SakshhamTheCoder/adbt). Make lasting packaging changes in the upstream release configuration rather than editing the generated cask alone.

The tap's CI checks package definitions and independently verifies published downloads and their SHA-256 checksums. A checksum mismatch should be investigated before updating the cask.

## Links

- [Project and releases](https://github.com/SakshhamTheCoder/adbt)
- [Documentation](https://adbt-tui.vercel.app)
- [Troubleshooting](https://adbt-tui.vercel.app/docs/troubleshooting)
- [Homebrew documentation](https://docs.brew.sh/)
