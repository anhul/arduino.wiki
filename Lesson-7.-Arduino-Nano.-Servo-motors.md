## General
Controls servo motor programmatically or by using potentiometer.
## Servo motor structure 
![image](https://github.com/user-attachments/assets/dd69895a-e5ff-4dc4-952e-2886dba08ba0)


## Circuit diagrams
- Servo motors usually have 3 inputs:
    - VCC - red
    - GND - brown
    - Control (PWM signal) - orange

- Control input of servo motor can be connected to any digital pin of Arduino board, even non-PWM.

- Even for the mini servo it is recommended to use external power supply since Arduino can supply the limited amount of current from 5V pin.

- External power supply and Arduino power must have a common ground

- Capacitors are recommended for powering servo motors. They help stabilize the power supply, minimize voltage drops, and reduce electrical noise. The specific capacitor values may vary based on the servo motor's requirements, but including them is good practice for better performance and reliability.
When using a mini servo motor it is recommended using a 100 µF capacitor.

![image](https://github.com/user-attachments/assets/daa5bfcc-dcde-4dcc-8382-bdf95e94a651)


Controlled by potentiometer

![image](https://github.com/user-attachments/assets/60f6e6f8-f26b-4a7c-b123-56377d71e35f)


## SG90
SG90 Micro Servo technical specifications:

![image](https://github.com/user-attachments/assets/af667886-430c-40f0-8b78-d56e9bdbfdfc)

**stall current** - consumption under max load or when blocked
## Links
https://docs.arduino.cc/learn/electronics/servo-motors/

https://howtomechatronics.com/how-it-works/how-servo-motors-work-how-to-control-servos-using-arduino/