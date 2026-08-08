# SELENO LED Guide

The board LED is reserved for debugging only. The status manager and app logic should use these LEDs instead:

- Red: error / unsafe condition
- Yellow: movement and slewing
- Green: main tracking state
- Blue: system alive / UI comms / busy command activity
- White: short events and acknowledgements

## Priority Order

When more than one state applies, the higher priority state wins:

1. Red
2. Yellow
3. Green
4. Blue
5. White

## What Each LED Means

### Red
Use red for faults that need attention.

- Solid red: fault is present
- Fast blink red: critical fault or emergency condition

Examples:

- TMC2209 driver fault
- UART failure
- Emergency stop
- Invalid telescope state that should stop motion

### Yellow
Use yellow while the telescope is moving.

- Solid yellow: homing or calibration
- Slow blink yellow: slewing to a target

Examples:

- Resetting position / home routine
- Moving to a target
- Refining a slew

### Green
Use green for normal tracking.

- Solid green: tracking locked and running normally
- Gentle pulse green: optional tracking heartbeat or keep-alive effect

Examples:

- Sidereal tracking
- Locked onto a target
- Tracking is healthy and stable

### Blue
Use blue for system and communication state.

- Solid blue: idle and ready, or UI connection is active
- Blink blue: active command in progress

Examples:

- ESP32 is running and ready
- UI connection is alive
- Capture or move command is currently executing

### White
Use white only for short event flashes.

- Short flash: normal event
- Double flash: major event

Examples:

- Target acquired
- Capture started
- Homing complete
- Parking complete
- Other acknowledgements you want to notice briefly

## Python API

Use the LED manager from Python:

- `from utils.LEDmanager import get_led_manager`
- `leds = get_led_manager()`
- `leds.set_ui_connected(True)`
- `leds.set_movement("slewing")`
- `leds.set_movement("homing")`
- `leds.set_tracking(True)`
- `leds.set_error(True, critical=True)`
- `leds.flash_target_acquired()`
- `leds.flash_capture_started()`
- `leds.flash_homing_complete()`
- `leds.flash_parking_complete()`