## General
Turns on LED connected to digital pin 2, when pressing the push button attached to digital pin 7. External 10 kOm pull up resistor in used between VCC 5V pin and input pin 7.

Instead of using external pull up resistor, the input pin is configured in INPUT_PULLUP mode. That means this pin is pulled up
to VCC 5V using internal 20 KOm resistor.

- when the button is NOT pressed the input pin is pulled HIGH.
- when the button is pressed the input pin is pulled LOW.
## Circuit diagram
![circuit (3)](https://github.com/user-attachments/assets/956cfad7-d916-4215-a2b7-c19435ec3eda)
