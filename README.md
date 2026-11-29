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

## Usage

```bash
# Initialize keyring
sigmaos-pacman-key init

# Populate from Arch Linux keys
sigmaos-pacman-key populate

# List keys
sigmaos-pacman-key list

# Add a key
sigmaos-pacman-key add <keyid>

# Remove a key
sigmaos-pacman-key remove <keyid>

# Refresh keys
sigmaos-pacman-key refresh

# Verify package
sigmaos-pacman-key verify /path/to/package.pkg.tar.zst
```

## Commands

| Command | Description |
|---------|-------------|
| `init` | Initialize pacman keyring |
| `populate` | Populate keyring from Arch Linux keys |
| `list` | List keys in keyring |
| `add` | Add a key to keyring |
| `remove` | Remove a key from keyring |
| `refresh` | Refresh keys from keyservers |
| `verify` | Verify package signatures |

## Security

This tool is critical for package signature verification. Proper key management ensures that only trusted packages are installed.

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) - System update manager
