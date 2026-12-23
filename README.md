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

## What's next

- Declared next milestone: Integration with sigmaos-update
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
