# XC=Basic3 Joystick Library Documentation

## Overview

The XC=Basic3 Joystick Library simplifies the integration and management of joystick inputs for Commodore 64 applications, especially games. It abstracts away the complexities of reading joystick inputs, providing an easy way for developers to implement dynamic and intuitive control schemes.

## Installation

To incorporate the library into your XC=Basic3 program, include it at the beginning with the following line:

```basic
INCLUDE "../libs/lib_joy.bas"
```

Make sure that the path to lib_joy.bas accurately reflects your project's directory structure.

## Constants

The library defines two constants for joystick identification:

 - JOY1: Represents the first joystick.
 - JOY2: Represents the second joystick.

These constants are essential for referencing the correct joystick in the library's functions.

## Subroutines

### JoyUpdate()
This function updates the joysticks' internal states and should be called at the start of each loop iteration to ensure the program is working with the most current input data.

### Directional and Button Press Checks

 - JoyUp(JoyNr): Returns TRUE if the UP direction is active.
 - JoyDown(JoyNr): Returns TRUE if the DOWN direction is active.
 - JoyLeft(JoyNr): Returns TRUE if the LEFT direction is active.
 - JoyRight(JoyNr): Returns TRUE if the RIGHT direction is active.
 - JoyFire(JoyNr): Returns TRUE if the FIRE button is active.

JoyNr is the joystick identifier (JOY1 or JOY2).

### State Change Detection

 - JoySame(JoyNr): Checks if the joystick's state has remained unchanged since the last update.
 - JoyFirePressed(JoyNr): Detects if the fire button was pressed since the last update.
 - JoyFireReleased(JoyNr): Detects if the fire button was released since the last update.

### Axis Movement Functions

 - JoyXAxis(JoyNr): Returns -1, 0, or 1 for left, no movement, or right movement.
 - JoyYAxis(JoyNr): Returns -1, 0, or 1 for up, no movement, or down movement.

### Wait Functions

 - JoyWaitIdle(JoyNr): Halts execution until the joystick is in a neutral position.
 - JoyWaitClick(JoyNr): Waits for a complete click (press and release) of the fire button.

## Example Program

This example demonstrates how to use the XC=Basic3 Joystick Library to move sprites based on joystick inputs.

```basic
INCLUDE "../libs/lib_joy.bas"

MEMSET 16320, 64, 255

DIM X(2) AS WORD
DIM Y(2) AS BYTE

X(0) = 100
Y(0) = 100
X(1) = 200
Y(1) = 100

PRINT "Press joy2 fire to start"
CALL JoyWaitClick(JOY2)

DO
    SPRITE 0 AT X(0),Y(0) SHAPE 255 ON
    SPRITE 1 AT X(1),Y(1) SHAPE 255 ON

    CALL JoyUpdate()

    IF JoyUp(JOY1) THEN Y(0) = Y(0) - 1
    IF JoyDown(JOY1) THEN Y(0) = Y(0) + 1
    IF JoyLeft(JOY1) THEN X(0) = X(0) - 1
    IF JoyRight(JOY1) THEN X(0) = X(0) + 1

    X(1) = X(1) + JoyXAxis(JOY2)
    Y(1) = Y(1) + JoyYAxis(JOY2)

    IF JoyFirePressed(JOY1) OR JoyFirePressed(JOY2) THEN
        EXIT DO
    END IF

    DO LOOP WHILE SCAN() < 256
    DO LOOP WHILE SCAN() > 255
LOOP
```

In this example, joystick inputs are used to control the movement of two sprites on the screen. It showcases initial setup, continuous input reading, directional movement, axis-based movement, and exit conditions based on button presses.