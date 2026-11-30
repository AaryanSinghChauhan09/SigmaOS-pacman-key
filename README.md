# SigmaOS-pacman-key

GPG key management for pacman packages. Inspired by Arch Linux `pacman-key` from `pacman-contrib`.

## Overview

`sigmaos-pacman-key` manages GPG keys for pacman package verification. It provides commands to initialize the keyring, manage keys, and verify package signatures.

## Features

- **Keyring management**: Initialize and populate the pacman keyring
- **Key operations**: Add, remove, and refresh GPG keys
- **Package verification**: Verify package signatures
- **Key listing**: List keys in the keyring
- **Arch Linux integration**: Populate from official Arch Linux keys

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-pacman-key` — Pacman keyring manager.

- `populate/add/remove/refresh`
