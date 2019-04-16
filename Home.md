# Door Control Code Package
## arduino/arduino.ino
Arduino sketch file for door control. Built for Arduino Mega 2560, not tested with other models. Load the sketch onto Arduino and then run the Python interface.

## arduino.py
Python serial interface for Arduino. Will automatically detect what serial port Arduino is connected to as long as Arduino is already connected. This interface isn't directly accessed for door control.

## server.py
Python door control interface. Servo control functions can be used to initialize and control servos. Door control function abstracts servo initialization and servo control to a single servo pin(9). Run the code as is to test connection with Arduino (will blink an LED connected to pin 2).
### demoInitialize()
Servo initialization for single servo at pin 9, setting it up for door control. It will run the code to detect serial port Arduino is connected to, and set up servo to be controlled. Depending on how many serial devices are connected, it may take up to 30 seconds to detect the Arduino. This function needs to be called before controlling door, but door control function will call this function if it has not been called. However as it may take relatively long time to finish initialization, make sure to run initialization when starting so there is no delay in door actuation.
### doorLock(state)
Door control code. Takes in string value to check what state it needs to change to.

* "lock down" - Lock the door (0 degree)
* "let cats in only" - Let in only (60 degree)
* "let cats out only" - Let out only (120 degree)
* "unlock" - Unlock the door (180 degree)

Degree values can be edited to match locking mechanism. Function checks for spaces, but is not case-sensitive.
## Connecting Arduino
When setting up, make sure Arduino is connected before running codes. When the code runs, it will print connection status, and Arduino will light up built-in LED (yellow LED next to USB port labeled "L") when connection is established. Once connection is established and Arduino remains connected, program can be terminated and restarted without having to reset Arduino.