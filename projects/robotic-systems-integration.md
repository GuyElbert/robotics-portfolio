[← Back to portfolio](../README.md)

# Robotic Systems Integration

**Organization:** Banergy | **Role:** Robotics Engineering Intern

**Platforms:** Raspberry Pi 4, Navigator, BlueOS, Tunnel Rat and Track Rat

## Overview

Banergy's borehole-rescue robot and tracked variant are designed to give operators information from environments that may be difficult or unsafe to enter. My work focused on integrating environmental sensors and two-way audio with the robot-side computer and operator interfaces, rather than designing the complete robotic platforms.

<img src="../media/systems-integration/track-rat.jpg" alt="Track Rat tracked robotic platform" width="450">

*Track Rat, the tracked variant used in the collaborative integration work.*

## Sensor integration and monitoring

I worked on the hardware-to-software path for gas, range, and environmental measurements:

- Interfaced CO, H₂S, O₂ and CH₄ multi-gas sensing, a separate CO₂ sensor, serial LiDAR, and temperature, pressure and humidity sensors.
- Configured UART/USB serial and I²C device access, checked communication settings, and investigated missing or inconsistent readings.
- Adapted Python sensor drivers and channel configurations for the two robots and containerized the monitoring application for BlueOS.
- Updated browser-based dashboard cards for new channels, including BME280 temperature, pressure and humidity readings.
- Worked with a FastAPI application using WebSockets for live readings and CSV session logging. Integrated the sensor interface with the existing Cockpit operator environment.

**Data flow:** Sensors → UART / USB serial / I²C → Raspberry Pi / Navigator → Python acquisition → containerized service → live dashboard and session logs.

<img src="../media/systems-integration/multi-sensor-dashboard.jpg" alt="Multi-Sensor Logger dashboard displaying CO2, CO, H2S, oxygen, methane, temperature and pressure" width="780">

*Multi-Sensor Logger during testing. The readings are a development snapshot, not a certified measurement or an alarm validation.*

<img src="../media/systems-integration/cockpit-sensor-display.jpg" alt="BlueOS Cockpit with embedded gas monitoring display and environmental telemetry" width="780">

*Sensor display integrated into the Cockpit environment during testing. This snapshot shows gas readings and an operator interface while the camera stream was connecting.*

## Tunnel Rat — NDRF rescue trials

[![Tunnel Rat operator monitoring a rescue retrieval trial](../media/systems-integration/tunnel-rat-trials-preview.jpg)](../media/systems-integration/tunnel-rat-ndrf-trials.mp4)

[Watch the full Banergy rescue-trial video (MP4, 2:25)](../media/systems-integration/tunnel-rat-ndrf-trials.mp4)

*Banergy's Tunnel Rat during borewell search-and-rescue trials with India's National Disaster Response Force (NDRF). My contribution to the collaborative project was integrating and troubleshooting gas and environmental sensors and their associated monitoring software before these trials. The footage demonstrates the team's wider robotic retrieval capabilities; the two-way audio integration was developed later.*

*Video credit: Banergy.*

## Communications and audio

- Prototyped microphone and speaker connections on a local Raspberry Pi platform before working with the Banergy robot.
- Integrated and troubleshot Linux audio devices and network-based push-to-talk communication for robot-to-operator and operator-to-robot use.
- Tested audio hardware and investigated device selection, playback level, and network connectivity during remote collaboration.

## Standalone Raspberry Pi monitoring prototype

For a separate demonstration, I adapted the containerized monitoring application to run directly on a Raspberry Pi 4 without BlueOS or Cockpit. The system combined the multi-gas and CO₂ sensors with a BME280 temperature, pressure and humidity sensor.

One practical issue was USB serial device enumeration: the device numbers could change after reconnection. I configured sensor access using persistent USB serial identifiers instead of relying on device numbering. I also adapted the gas decoder from a working script supplied by my supervisor and verified that live readings appeared in the browser dashboard.

## Results and engineering lessons

- Demonstrated live sensor acquisition and visualization on the robot monitoring dashboard and standalone Raspberry Pi prototype.
- Integrated and tested audio components; continued troubleshooting communication and playback across hardware and network configurations.
- Developed practical experience tracing failures across physical interfaces, Linux device mappings, Python drivers, container configuration, and operator UI.

This work was prototype integration and functional testing, not certification of a gas or rescue safety system.

**Tools and technologies:** Linux, Python, Docker, FastAPI, WebSockets, CSV, UART, USB serial, I²C, BlueOS, Navigator, Raspberry Pi, ALSA.

*Collaborative project at Banergy. Project description and selected media shared with permission.*

[← Back to portfolio](../README.md)
