# Low-Cost GPS-GSM Wearable Tracker with Emergency Alerting for Personal Safety
![GPS-GSM Wearable Tracker Prototype](images/Prototype.jpg)

An engineering project focused on the design and construction of a low-cost wearable tracking device that uses GPS positioning and GSM communication to support personal safety through emergency notifications.

## Project Overview

This project presents the design and implementation of a GPS-GSM wearable tracking device with an emergency alert mechanism. The system enables a user to trigger an SOS alert, obtain geographical location information and transmit location details through GSM communication.

The project explores the practical integration of embedded systems, satellite-based positioning and wireless communication technologies for personal safety applications.

## Objectives

- Design and construct a low-cost wearable tracking device.
- Integrate GPS technology for geographical location acquisition.
- Implement GSM communication for emergency SMS notifications and calls.
- Provide an SOS mechanism for initiating emergency alerts.
- Evaluate the prototype's communication performance, positioning accuracy and battery endurance.

## Hardware Components

| Component | Function |
|---|---|
| Arduino Nano (ATmega328P) | Main microcontroller |
| NEO-6M GPS module | GPS positioning |
| SIM800L GSM module | SMS and call communication |
| 3.7V, 2000mAh Li-ion battery | Power supply |
| LM2596 voltage regulator | Voltage regulation |
| SOS push button | Emergency alert activation |
| LED | Visual status indication |

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- TinyGPS++ library
- GSM AT commands
- GPS and GSM technologies

## System Operation

1. The GPS module receives geographical location information.
2. The microcontroller processes the GPS data.
3. When the SOS button is activated, the system initiates the emergency alert procedure.
4. The GSM module transmits an SMS containing location coordinates and supports emergency calls.

## Experimental Evaluation and Results

The prototype was evaluated through 60 test calls, comprising 30 outdoor intra-network tests and 30 indoor inter-network tests.

Reported results included:

| Performance parameter | Result |
|---|---:|
| Outdoor position determination delay | 3.0 seconds |
| Indoor position determination delay | 7.1 seconds |
| Outdoor GPS deviation | 8 metres |
| Indoor GPS deviation | 10 metres |
| SMS delivery success rate | 90% |
| Standby battery endurance | 66.7 hours |
| Active battery endurance | 4 hours |

These results demonstrate the prototype's potential for low-cost GPS-based tracking and emergency communication.

## Research Contribution

This project provided practical experience in:

- Embedded hardware integration.
- GPS and GSM communication.
- Microcontroller-based system development.
- Electronic prototyping and testing.
- Wireless communication performance evaluation.

## Conference Research

This project is associated with the conference paper:

**"Low-Cost GPS-GSM Wearable Tracker with Emergency Alerting for Personal Safety."**

- **Conference:** IEEE NIGERCON 2026
- **Paper ID:** 279
- **eCF Number:** 806355
- **Publication Status:** Accepted for inclusion in the IEEE NIGERCON 2026 Conference Proceedings.

**Authors:** Jennifer Anyanebechi, Christopher Alabi, Franklin Njoku and Adetola Adelaja.

## Project Status

This repository documents the design, implementation, hardware integration and experimental evaluation of the GPS-GSM wearable tracking device. It includes the system block diagram, operational flowchart and prototype photograph. Source code, detailed circuit schematics and additional technical documentation may be added as they are prepared.

## Author

**Jennifer Ifunanya Anyanebechi**

B.Eng. Telecommunications Engineering  
Air Force Institute of Technology, Kaduna, Nigeria

Research interests: Wireless Communications, Embedded Systems, Internet of Things (IoT), Electronic Engineering and Engineering Research.

---

## Project Documentation

### 1. System Block Diagram

The block diagram illustrates the overall architecture of the GPS-GSM wearable tracking device and the interaction between its major hardware components.

![System Block Diagram](images/Block%20diagram.jpg)

### 2. System Flowchart

The flowchart presents the operational sequence of the device, from system initiation and GPS positioning to emergency alert transmission.

![System Flowchart](images/System_Flowchart.jpg)

### 3. Prototype Photograph

The photograph shows the physical prototype of the developed GPS-GSM wearable tracking device.

![GPS-GSM Wearable Tracker Prototype](images/Prototype.jpg)
