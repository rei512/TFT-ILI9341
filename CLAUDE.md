# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an ESP32 Arduino project that demonstrates TFT display graphics using the TFT_eSPI library with an ILI9488 display. The project runs a continuous graphics demo showcasing various drawing functions including sine/cosine waves, shapes, colors, and animations.

## Hardware Configuration

- **Board**: ESP32 (upesy_wroom)
- **Display**: ILI9488 TFT (configured in `include/User_Setup.h`)
- **Library**: TFT_eSPI v2.5.43
- **Pin Configuration** (defined in `include/User_Setup.h`):
  - TFT_MISO: 7
  - TFT_MOSI: 4 
  - TFT_SCLK: 5
  - TFT_CS: 2
  - TFT_DC: 10
  - TFT_RST: 3
  - TFT_BL: 6 (backlight)
  - SPI_FREQUENCY: 27MHz

## Development Commands

### Build and Upload
```bash
pio run                    # Build the project
pio run -t upload         # Upload to connected device
pio run -t uploadfs       # Upload filesystem (if applicable)
```

### Device Management
```bash
pio device list           # List connected devices
pio device monitor        # Serial monitor
pio run -t monitor        # Build, upload, and monitor
```

### Project Management
```bash
pio run -t clean          # Clean build files
pio check                 # Static code analysis
pio test                  # Run unit tests (if configured)
```

## Code Architecture

### Main Components

- **`src/main.cpp`**: Contains the complete graphics demo with setup() and loop() functions
- **`include/User_Setup.h`**: TFT_eSPI library configuration defining display driver (ILI9488), pin mappings, SPI settings, and enabled fonts
- **`platformio.ini`**: PlatformIO project configuration with board settings and library dependencies

### Display Demo Structure

The main loop runs a sequence of graphics demonstrations:
1. Static trigonometric functions (sin, cos, tan)
2. Animated sine wave with fading trail
3. Filled rectangles with color progression
4. Filled rounded rectangles
5. Filled circles
6. Geometric line patterns
7. Random circles and shapes
8. Performance timing display

### TFT_eSPI Library Integration

The project uses the TFT_eSPI library with custom configuration in `User_Setup.h`. Key settings:
- Driver: ILI9488 (uncommented on line 54)
- Hardware SPI with custom pin assignments for ESP32
- Multiple font loading enabled (GLCD, Font2, Font4, Font6, Font7, Font8, GFXFF)
- Smooth font rendering support
- 27MHz SPI frequency for optimal performance

### Important Notes

- The display configuration must match the physical hardware connections
- Pin definitions in `User_Setup.h` override any defaults in the TFT_eSPI library
- The demo is designed for continuous operation with automatic restart after completion
- Performance timing is measured and displayed at the end of each cycle