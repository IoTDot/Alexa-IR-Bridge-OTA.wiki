# Firmware Uploader Post-Build Script for PlatformIO

This Python script automates the process of uploading and flashing compiled firmware to ESP8266/ESP32 boards over SSH/SFTP after a successful build in PlatformIO. It can detect the client IP, transfer the binary, detect COM ports, identify the connected chip, and run esptool commands for erase & flash.

## Features

- Detects target board and chip (ESP8266/ESP32) via `BOARD_MAP`.
- Transfers firmware over SSH/SFTP to a remote Windows/Linux host.
- Lists COM ports on the remote host via Python `serial.tools.list_ports`.
- Detects chip type and verifies flash chip ID token.
- Runs `erase_flash` and `write_flash` operations with live output logging.
- Respects environment variables and skips upload in CI (GitHub Actions).
- Configurable timeouts, baud rates, and output directories.

## Prerequisites

- **Python 3.6+**
- PlatformIO installed and configured in your development environment.
- `paramiko` library (for SSH/SFTP).
- `pyserial` package (for serial port listing).
- `esptool` module available on remote host.

Install Python dependencies:

```bash
pip install paramiko pyserial
```

### Installing in the PlatformIO Virtual Environment

On Linux/macOS:
```bash
~/.platformio/penv/bin/python -m pip install paramiko pyserial
```

On Windows PowerShell:
```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\python.exe" -m pip install paramiko pyserial
```

## Installation

1. **Clone or download** this script into your PlatformIO project directory.
2. In `platformio.ini`, add the script as a post-build action:

```ini
[env:your_board]
platform = espressif32
board = esp32
framework = arduino
extra_scripts = post:./scripts/upload_script.py
```

3. Ensure the script is executable (Linux/macOS):

```bash
chmod +x post_build.py
```

## Configuration

The script uses environment variables with sensible defaults. You can override them in your shell or CI environment.

| Variable             | Default            | Description                              |
|----------------------|--------------------|------------------------------------------|
| `FIRMWARE_OUTPUT`    | `C:/Compiled/Firmware` | Local directory to copy firmware files. |
| `SSH_TIMEOUT`        | `5`                | SSH connect timeout in seconds.          |
| `BAUD_DETECT`        | `115200`           | Baud rate for chip detection.            |
| `BAUD_FLASH`         | `921600`           | Baud rate for erase/write flash.         |
| `CLIENT_IP`          | —                  | Override client IP if SSH vars missing.  |

### Board Map

The script maps PlatformIO environments (`PIOENV`) to chip types and optional flash tokens:

```python
BOARD_MAP = {
    "esp01":     ("esp8266", "esp01"),
    "nodemcuv2": ("esp8266", "esp8266"),
    "esp32":     ("esp32",   None),
}
```

Modify this as needed for your custom boards or tokens.

## Usage

1. Run PlatformIO build in VSCode:


2. After a successful build, the script will:
   - Detect your SSH client IP via `SSH_CONNECTION` or `CLIENT_IP`.
   - Connect to the remote host.
   - Copy `firmware.bin` to `FIRMWARE_OUTPUT`.
   - List COM ports, detect the right port and chip.
   - Run `erase_flash` and `write_flash` with live console output.

Logs are printed with timestamps, log levels, and human-readable symbols.

## GitHub Actions

The script automatically skips upload steps when running in GitHub Actions (detects `GITHUB_ACTIONS` variable):

```python
if os.environ.get("GITHUB_ACTIONS"):
    logger.info("CI detected – skip post-build.")
    return
```

Use this to build your firmware artifacts without flashing in CI.

## Logging

Uses Python's built-in `logging` module with the format:

```
YYYY-MM-DD HH:MM:SS LEVEL: message
```

Log levels:
- `INFO` for normal operations.
- `DEBUG` for internal details.
- `WARNING` / `ERROR` for problems.

## Contributing

Contributions, bug reports, and feature requests are welcome! Please open an issue or submit a pull request.

## License

This project is released under the MIT License. See the LICENSE file in the repository root for details.

---

*Last updated: 2025-04-20*