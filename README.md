# ground-control-unit-
Custom Hand held Ground Control Unit 
================================================================================
CUSTOM HANDHELD GROUND CONTROL UNIT (GCU) — ESP32-S3
================================================================================

A custom-built, handheld Ground Control Unit designed from scratch to interface
with my autonomous UAV flight controller (autonomous-flight-controller-):
https://github.com/Vinayakkumar678/autonomous-flight-controller-

Built with zero off-the-shelf RC transmitters or black-box ground station
software.

--------------------------------------------------------------------------------
1. HARDWARE ARCHITECTURE
--------------------------------------------------------------------------------
Subsystem             | Component / Specification
----------------------|---------------------------------------------------------
Main Controller       | ESP32-S3
Display & Input       | 3.5-inch ILI9488 SPI TFT Touchscreen
Manual Control        | Dual Analog Joysticks (Manual Override)
Telemetry Link        | 433 MHz LoRa (Ra-02 / SX1278) with Heartbeat Monitoring
Video Downlink        | ESP32-CAM Live Wi-Fi Video Stream
Status Diagnostics    | 5 Dedicated Status LEDs (GPIO 39, 40, 41, 42, 48)
Power Stabilization   | 470 uF capacitor for power rail stabilization
Schematics            | Designed in KiCad

--------------------------------------------------------------------------------
2. KEY FEATURES
--------------------------------------------------------------------------------
- Real-Time Telemetry Dashboard: Live status monitoring and autonomous/manual
  mode switching on the 3.5" TFT touchscreen.
- Dual-Link Architecture: Separates low-latency 433 MHz LoRa command/telemetry
  links from the ESP32-CAM Wi-Fi video feed.
- Manual Override: Direct analog joystick control for instant pilot
  intervention.
- Hardware Diagnostics: Five onboard status LEDs for quick field fault checks
  without needing a serial monitor.

--------------------------------------------------------------------------------
3. REPOSITORY STRUCTURE
--------------------------------------------------------------------------------
esp32-s3-ground-control-unit/
├── README.md
├── firmware/
│   ├── esp32_s3_gcu/           # Main UI, touch, joystick & LoRa telemetry code
│   └── esp32_cam_stream/       # Live Wi-Fi video downlink firmware
├── hardware/
│   ├── kicad/                  # Schematics (.kicad_sch) & PCB files (.kicad_pcb)
│   └── gcu_pin_connections.txt # Complete GPIO pin mapping table
├── docs/
│   ├── images/                 # Hardware photos, block diagram, UI screenshots
│   └── gcu_demo_preview.gif    # Optional short loop from the demo video
└── LICENSE                     # MIT License

--------------------------------------------------------------------------------
4. SYSTEM INTEGRATION STATUS
--------------------------------------------------------------------------------
[x] ESP32-S3 + 3.5" ILI9488 SPI TFT UI & touch interface
[x] Dual analog joystick input & 5 status LEDs
[x] 433 MHz LoRa telemetry link with heartbeat monitoring
[x] Live Wi-Fi video feed from ESP32-CAM
[x] KiCad schematic documentation
[ ] Live closed-loop integration with Tang Nano 9K FPGA flight controller (Part 3)

--------------------------------------------------------------------------------
5. AUTHOR
--------------------------------------------------------------------------------
Bharkad Vinayak Kumar
B.Tech ECE, ACE Engineering College, Hyderabad
Companion Flight Controller Repo:
https://github.com/Vinayakkumar678/autonomous-flight-controller-
================================================================================
