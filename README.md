# Smart Room Automation System Using Digital Logic

A microcontroller-free, hardware-based digital automation and security system designed to control room appliances and manage secure entry using combinational logic gates.

## Project Overview
This project demonstrates a **Smart Room Automation System** built purely using digital logic ICs, eliminating the need for a programmable microcontroller. It integrates a 3-digit binary password security lock with environmental control circuits to safely manage room access and improve energy efficiency.

## Features
* **3-Bit Digital Lock:** Compares a 3-digit binary code input against a pre-defined "Stored Value" using a digital comparator network.
* **Instant Feedback System:** Features visual and auditory indicators—a green LED illuminates for a correct code, while a buzzer sounds for an incorrect entry.
* **Automated Appliance Control:**
    * **Light Bulb:** Automatically turns on when access is granted AND motion is detected.
    * **Air Conditioner:** Activates only when access is granted, motion is detected, AND the room temperature is high.
* **Hardware-Level Security:** Uses robust combinational logic to eliminate analog noise and firmware vulnerabilities.

## System Logic & Components
The system functions through sequential validation steps:
1.  **Data Comparison:** Input bits are verified against stored bits via XOR gates inverted into XNOR functions (`SN74HC86N` and `SN74HC04N`).
2.  **Signal Validation:** A 3-input NAND gate (`SN74HC10N`) validates the array. 
3.  **Entry Enforcement:** Combined with an "Enter" switch, AND gates (`SN74HC08N`) route the signal to either the "Correct" indicator or the "Incorrect" buzzer.
4.  **Actuation:** Final AND gates act as drivers to trigger the high-power appliances based on inputs from the **Motion Detector** and **RoomTemp** sensors.

### Required Apparatus
* **ICs:** `SN74HC86N` (2-Input XOR), `SN74HC08N` (2-Input AND), `SN74HC04N` (Hex Inverter), `SN74HC10N` (3-Input NAND/AND variant configuration)
* **Indicators:** 3x LEDs (0~5V), 1x Buzzer (0~5V)
* **Power & Prototyping:** 3.7V Power Supply, 2x Breadboards, and Connecting Wires

## Future Improvements
* **Hysteresis Implementation:** Adding a Schmitt Trigger to prevent rapid appliance switching near sensor thresholds.
* **Variable Delay:** Re-integrating a 555 Timer circuit to keep the light bulb on for a designated duration after motion stops.
* **Attempt Counter:** Incorporating a JK Flip-Flop circuit to count incorrect password attempts and trigger a security lockout alarm.

---
*Developed as an Open-Ended Laboratory Project for **ECE 2104: Digital Electronics and Logic Circuits Laboratory**, Department of Electronics and Communication Engineering, Khulna University of Engineering & Technology (KUET).*
