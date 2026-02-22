# CrunchLabs Laser Synthesizer — VS Code + Arduino CLI

Local workflow to build, upload, and monitor the CrunchLabs Laser Synthesizer using VS Code and Arduino CLI.

## Prerequisites
- Linux with serial permissions (user in `dialout`)
- Arduino CLI (snap)
- Required libraries (TBD)
- Reliable serial monitor (picocom)

### 1) Serial permissions (one-time)
```bash
# Check membership
groups | grep dialout || sudo usermod -aG dialout "$USER"
# Log out/in or run: exec bash -l
```

### 2) Install Arduino CLI (snap)
```bash
sudo snap install arduino-cli
arduino-cli config init
arduino-cli core update-index
arduino-cli core install arduino:avr
# Add libraries as needed:
# arduino-cli lib install "LibraryName"
# Allow USB access for snap
sudo snap connect arduino-cli:raw-usb
```

### 3) Install picocom (recommended monitor)
```bash
sudo apt update && sudo apt install -y picocom
```

## Repository Layout
```
Crunch-Labs-Laser-Synthesizer/
  README.md
  sketches/
    Laser_Synthesizer_Custom/
      Laser_Synthesizer_Custom.ino
```
- Arduino expects the folder and `.ino` file names to match.

## Build and Upload
From the repo root:

```bash
# Compile (Arduino Nano, new bootloader)
arduino-cli compile --fqbn arduino:avr:nano sketches/Laser_Synthesizer_Custom

# Upload (adjust port if not /dev/ttyUSB0)
arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:nano sketches/Laser_Synthesizer_Custom
```

If you see sync errors, try the old bootloader variant:
```bash
arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:nano:cpu=atmega328old sketches/Laser_Synthesizer_Custom
```

### Quick Serial Port Check
Before uploading, confirm the right port and that it's free.

```bash
# 1) Find the device (common Arduino ports)
ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null

# 2) Check if it's free (no output means free)
fuser -v /dev/ttyUSB0

# Optional: alternate checker
lsof /dev/ttyUSB0

# Handy one‑liner (auto-detect first matching port)
dev=$(ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null | head -n1); echo "Checking $dev"; fuser -v "$dev"
```

### Makefile shortcuts
```bash
# Default port/fqbn
make build
make upload

# Old bootloader
make upload-old

# Monitor (uses CrunchLabs-Monitor if available, else picocom)
make monitor
make monitor-raw

# Serial helpers
make port-list     # list available /dev/ttyACM* and /dev/ttyUSB*
make port-check    # verify $(PORT) exists and is free (returns non-zero if BUSY)
make port-status   # print FREE/BUSY without failing (for manual checks)

# Override port/fqbn on the fly
make upload PORT=/dev/ttyUSB1 FQBN=arduino:avr:nano:cpu=atmega328old
```

## Serial Monitoring
Preferred: use the CrunchLabs wrapper around `picocom`.

## Project Status
🚧 Initial setup — sketch skeleton ready for implementation.
