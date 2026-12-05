# Voice-Controlled Scientific Calculator using ESP32

## 1. Project Overview

This project implements a voice-controlled scientific calculator using the ESP32 microcontroller and online speech recognition.

The system captures voice commands through an INMP441 MEMS microphone, converts speech into text using the Wit.ai speech recognition platform, processes the recognized mathematical expression, and displays the calculated result on an OLED display.

The project provides a natural-language interface for performing mathematical operations without manually entering expressions.

## 2. Key Features

- Voice-based mathematical expression input
- Online speech-to-text conversion using Wit.ai
- Natural-language mathematical expression processing
- Basic arithmetic operations:
  - Addition
  - Subtraction
  - Multiplication
  - Division
- Scientific operations:
  - Square and cube
  - Trigonometric functions (sin, cos, tan)
  - Simple Quadratic equation solving
- OLED display for showing recognized expressions and results

## 3. Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main controller |
| INMP441 MEMS Microphone | Voice input |
| 0.91-inch SSD1306 OLED | Display |
| Push Button | User input for  activation |
| Connecting Wires | Hardware connections |
| Power Supply | Powering the system |

## 4. Software Requirements

- Arduino IDE
- C/C++ programming
- Wit.ai speech recognition platform

### Libraries Used

- WiFi.h
- WiFiClientSecure.h
- driver/i2s.h
- esp_heap_caps.h
- Wire.h
- Adafruit_GFX.h
- Adafruit_SSD1306.h
- math.h
- stdlib.h

## 5. Circuit Connections

### INMP441 Microphone – ESP32

| INMP441 Pin | ESP32 Pin |
|---|---|
| WS | GPIO 25 |
| SCK  | GPIO 26 |
| SD | GPIO 33 |
| VDD | 3.3V |
| GND | GND |

### OLED Display – ESP32

| OLED Pin | ESP32 Pin |
|---|---|
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| VCC | 3.3V |
| GND | GND |

**Additional Input:** GPIO 4 is configured as the button input in the program.

*The circuit diagram is provided separately in this repository. The circuit reference source will be acknowledged here.*

## 6. Working Principle

1. The user activates the system and gives a mathematical voice command.
2. The INMP441 microphone captures the voice input.
3. ESP32 processes the microphone data and records audio at a sampling rate of 16 kHz.
4. The captured audio is transmitted to the Wit.ai platform through Wi-Fi using HTTPS.
5. Wit.ai converts the speech into text and sends the recognized text back to ESP32.
6. ESP32 processes the recognized mathematical expression using the programmed parsing and calculation functions.
7. The calculated result is displayed on the OLED screen.

## 7. System Architecture

```text
       Voice Input
            |
            v
    INMP441 Microphone
            |
            v
       ESP32 Board
            |
            v
      Wi-Fi Connection
            |
            v
     Wit.ai Platform
     (Speech-to-Text)
            |
            v
   Recognized Text Input
            |
            v
 Mathematical Expression
       Processing
            |
            v
    Calculation Result
            |
            v
       OLED Display
```

## 8. Mathematical Operations and Voice Commands

The system supports the following mathematical operations.

| Operation | Voice Command Pattern |
|---|---|
| Addition | "What is 25 plus 15" |
| Subtraction | "What is 30 minus 10" |
| Multiplication | "What is 5 multiplied by 6" |
| Division | "What is 20 divided by 4" |
| Square | "Square of 5" or "5 squared" |
| Cube | "Cube of 3" or "3 cubed" |
| Sine | "Sine 30 degrees" |
| Cosine | "Cosine 60 degrees" |
| Tangent | "Tangent 45 degrees" |
| Quadratic Equation | "Solve x squared plus 5x plus 6 equals zero" |

### Additional Processing Features

- Converts spoken number words into numerical values.
- Recognizes mathematical operators from natural-language expressions.
- Evaluates arithmetic expressions using operator precedence and parentheses.
- Calculates trigonometric values using angles in degrees.
- Solves quadratic equations and displays real or complex roots.

## 9. Hardware Implementation

The complete circuit was assembled and implemented inside an enclosure. The microphone is placed inside the enclosure, while the OLED display is accessible externally for displaying the recognized mathematical expression and calculated result.

## 10. Project Demonstration

A demonstration video of the working prototype will be added here.

**Demo Video:** [Add your video link here]

## 11. Source Code

The Arduino source code is available in this repository.


## 12. Future Improvements

- Offline speech recognition
- Improved voice command accuracy
- Support for additional mathematical functions
- Improved user interface
- More robust error handling



