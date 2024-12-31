## General
Controls unipolar stepper motor 28BYJ-48 using motor driver module ULN2003

## Stepper motor 28BYJ-48 structure.

- The 28BYJ-48 is a 5-wire unipolar stepper motor that runs on 5V or 12V
- The 28BYJ-48 has two coils, each of which has a center tap. These two center taps are connected internally and brought out as the 5th wire (red wire).
- Together, one end of the coil and the center tap form a Phase. Thus, 28BYJ-48 has a total of four phases.
- The stepper motor rotates only when the phases are energized in a logical sequence known as a step sequence.
- when the 28BYJ-48 motor is operated in full-step mode, each step corresponds to a rotation of 11.25°. This means there are 32 steps per revolution (360°/11.25° = 32).
- In addition, the gearbox inside the motor has a 64:1 gear reduction. This results in 2048 (32*64) steps per revolution.

<img width="301" alt="image" src="https://github.com/user-attachments/assets/41baabac-d07c-4542-81c0-60614402bdc3" />
<img width="296" alt="image" src="https://github.com/user-attachments/assets/ec6a803e-12d5-4b1b-9922-ff7855e8803c" />
<img width="503" alt="image" src="https://github.com/user-attachments/assets/d1313dac-8be2-42c7-b5bd-52d5dac8ed69" />

Motor specification

<img width="355" alt="image" src="https://github.com/user-attachments/assets/5fca6fd5-caef-45d3-b3e8-3423332b0d2f" />

## ULN2003 driver

- The ULN2003 consists of an array of seven Darlington transistor pairs, each of which can drive a load of up to 500mA and 50V
- There is an ON/OFF jumper on the board for disabling the stepper motor if needed.
- IN1 – IN4 are motor control input pins. Connect them to the Arduino’s digital output pins.

<img width="391" alt="image" src="https://github.com/user-attachments/assets/a4e24188-f169-4aa7-8e8f-58178b91134f" />
<img width="353" alt="image" src="https://github.com/user-attachments/assets/bd688898-81c7-4373-9bf2-55e71c62a561" />

## Circuit diagram
<img width="536" alt="image" src="https://github.com/user-attachments/assets/b43e43a1-0324-4263-a6be-8e5bbf45b55f" />

## Links
https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/

https://arduinogetstarted.com/tutorials/arduino-controls-28byj-48-stepper-motor-using-uln2003-driver

https://www.youtube.com/watch?v=0qwrnUeSpYQ



