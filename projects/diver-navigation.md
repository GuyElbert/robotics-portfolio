[← Back to portfolio](../README.md)

# Diver Navigation & Communications

**Organization:** Banergy | **Role:** Robotics Engineering Intern

**Platform:** Raspberry Pi 3B, external BMM150 magnetometer, dedicated screen, Python

## Overview

I developed a prototype intended to display navigation directions sent by a surface operator to a diver. It is a separate project from the borehole-rescue robot. The prototype combines a magnetic heading reference, a graphical navigation display, and direct wired communication with a topside computer.

<img src="../media/diver-navigation/navigation-prototype.jpg" alt="Bench prototype showing compass, target arrow and distance on dedicated screen beside Raspberry Pi" width="780">

*Bench prototype. The red arrow indicates magnetic north, the blue arrow indicates the operator-provided objective, and the center displays the supplied distance (36.8 m in this example).*

## My contributions

- Connected an external BMM150 magnetometer over I²C, gathered calibration readings, and corrected bias and scale differences between the horizontal magnetic axes.
- Used the measured heading to calculate the direction of magnetic north and the relative target bearing for the graphical display.
- Designed a Python graphical HUD with separate north and objective indicators and a distance readout.
- Implemented a TCP interface carrying bearing and distance commands from the topside application.
- Configured direct Ethernet using link-local addressing and mDNS service discovery so the topside computer could locate the Pi without manually entering an IP address.
- Implemented a topside control interface that sends direction and distance and displays a mirrored view of the Pi's actual screen.

**Architecture**

```mermaid
flowchart LR
    A[Topside control app] -->|Bearing and distance over TCP| B[Raspberry Pi]
    C[BMM150 magnetometer] -->|I2C heading| B
    B --> D[Navigation HUD]
    D -->|Screen mirror| A
```

## Demonstration

[<img src="../media/diver-navigation/heading-demo-preview.jpg" alt="Handheld bench prototype demonstrating heading changes" width="240">](https://www.youtube.com/watch?v=ojEziXrU8YA)

[Watch the magnetometer and navigation display demo on YouTube (40 seconds)](https://www.youtube.com/watch?v=ojEziXrU8YA)

*The portable prototype is turned while its graphical heading display responds. This demonstrates the prototype's heading behavior; it is not a formal accuracy test.*

## Results and current status

- Tested magnetic-heading response on the physical Raspberry Pi display.
- Demonstrated automatic Ethernet discovery, bearing/distance command transmission, and remote mirroring with a two-second refresh interval without using Wi-Fi.
- Verified the system as a working bench prototype.

The distance and target bearing are supplied by the operator; the Pi does not independently measure distance to an objective. It has not been integrated with an aquatic drone or qualified for underwater use. The intended next hardware iteration will use the Navigator's onboard magnetometer and accelerometer instead of the external BMM150.

**Tools and technologies:** Python, Pygame, Raspberry Pi, BMM150, I²C, TCP/JSON, Ethernet, mDNS/Avahi, Linux.

*Collaborative project at Banergy. Project description and selected media shared with permission.*

[← Back to portfolio](../README.md)
