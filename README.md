# Low-Cost GPS-GSM Wearable Tracker with Emergency Alerting for Personal Safety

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

This work is associated with the conference paper:

**"Low-Cost GPS-GSM Wearable Tracker with Emergency Alerting for Personal Safety."**

Presented at IEEE NIGERCON 2026.

Authors: Jennifer Anyanebechi, Christopher Alabi, Franklin Njoku and Adetola Adelaja.

## Project Status

JenniferAnyanebechi
gps-gsm-wearable-tracker
Repository navigation
Code
Issues
Pull requests
Agents
Actions
Projects
Wiki
Security and quality
Insights
Settings
Files
Go to file
t
T
images
README.md
gps-gsm-wearable-tracker
/
README.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

2
Line wrap mode

Soft wrap
Editing README.md file contents
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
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

This work is associated with the conference paper:

**"Low-Cost GPS-GSM Wearable Tracker with Emergency Alerting for Personal Safety."**

Presented at IEEE NIGERCON 2026.

Authors: Jennifer Anyanebechi, Christopher Alabi, Franklin Njoku and Adetola Adelaja.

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


Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
Commit changes
There was an error committing your changes: File could not be edited
Commit message
Revise README to clarify project focus and contents
Copilot commit message generated: Revise README to clarify project focus and contents
Extended description
Updated project description to specify GPS-GSM wearable tracking device and included details on documentation.
Message and description suggested by Copilot.
Direct commit or PR

Commit directly to the main branch

Create a new branch for this commit and start a pull request Learn more about pull requests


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

