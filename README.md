# AI Voice-Controlled Embedded Automation (ESP32 + MCP)

## Overview
This project demonstrates the integration of a cloud-based AI voice assistant with an ESP32 microcontroller to control electrical loads using relay circuits. Voice commands are processed by the Xiaozhi AI platform, which converts natural language input into structured control instructions using an MCP-compatible interface.

The ESP32 executes these commands at the hardware level by driving relays through transistor-based driver circuits with flyback diode protection, ensuring safe and reliable operation.

This project focuses on embedded hardware integration, firmware configuration, and protocol-level interfacing rather than AI model development.

---

## System Architecture

User Voice
→ Xiaozhi AI Voice Assistant (Cloud)
→ MCP-Compatible Command Interface
→ ESP32 Firmware Layer
→ Relay Driver Circuit (Transistor + Diode)
→ Electrical Load (Light / Fan)


---

## Hardware Components
- ESP32-WROOM
- Electromechanical relays
- NPN transistor (relay driver)
- Flyback diode
- Current-limiting resistors
- External power supply for relays

---

## Firmware & Software
- Pre-built ESP32 firmware configured for relay control
- GPIO mapping for multiple relays
- MCP-formatted command handling
- AI-assisted development tools used for rapid prototyping and debugging

---

## Safety Considerations
- Transistor-based relay driving to protect ESP32 GPIO
- Flyback diodes to suppress inductive back-EMF
- Power domain separation between logic and load
- Common ground between control and relay supply

---

## Attribution & Citations
- **AI Backend & Voice Processing:** Xiaozhi AI platform  
- **MCP Infrastructure:** Provided by Xiaozhi AI  
- **Hardware Integration & System Design:** Author  

AI-assisted development tools were used during development, consistent with modern engineering workflows.

---

## Future Improvements
- Bidirectional status feedback
- Manual fallback control
- Offline voice control support
- Expansion to additional devices
