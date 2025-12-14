# QNX SDP Environment Setup with Zsh Support

This repository provides an enhanced environment setup script for the QNX Software Development Platform (SDP) with support for both Bash and Zsh shells.

## Overview

The `qnxsdp-env.sh` script configures the necessary environment variables and PATH settings required to use QNX SDP from the command line. This version extends the original QNX SDP environment script to support Zsh in addition to the default Bash support.

## Features

- **Dual Shell Support**: Works with both Bash and Zsh shells
- **Automatic Detection**: Detects the current shell and adapts accordingly

## Requirements

- QNX Software Development Platform installed
- Bash or Zsh shell

## Installation

1. Clone or download this repository
2. Place the `qnxsdp-env.sh` script in your QNX SDP installation directory
3. Ensure the script has execute permissions:

   ```bash
   chmod +x qnxsdp-env.sh
   ```

## Usage

To set up the QNX SDP environment in your current shell session:

```bash
source qnxsdp-env.sh
```

Or using the dot command:

```bash
. qnxsdp-env.sh
```

The script will:

- Set up `QNX_HOST`, `QNX_TARGET`, and `QNX_CONFIGURATION` environment variables
- Update `PATH` to include QNX tools
- Configure `MAKEFLAGS` for proper include paths
- Set Python environment to prevent bytecode generation

## Environment Variables

After sourcing the script, the following variables will be available:

- `QNX_HOST`: Path to host tools
- `QNX_TARGET`: Path to target libraries and headers
- `QNX_CONFIGURATION`: User configuration directory
- `MAKEFLAGS`: Include paths for make
- `PATH`: Updated with QNX tool paths

## Shell Compatibility

- **Bash**: Full support (original functionality)
- **Zsh**: Enhanced support added in this version

The script automatically detects your shell and uses appropriate syntax for variable expansion and sourcing.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
