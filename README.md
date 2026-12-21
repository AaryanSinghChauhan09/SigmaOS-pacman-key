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

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — declared dependency
