## General
Fades LED connected to PWM output pin 3 basing on the position of the potentiometer.

 - Reads input value from analog pin A0 connected to center pin of a potentiometer by using function `analogRead()`.
 - `analogRead()` converts analog input value into digital level value in range `[0, 1023]`.
 - Outer pins of potentiometer are connected to 5V and GND pins accordingly.
 - Received input value is converted into corresponding value in the range `[0, 255]` which is
accepted by `analogWrite()` function by using `map()` function. 
- `analogWrite()` outputs the value to PWM pin 3 connected to LED.

## Circuit diagram
![circuit (5)](https://github.com/user-attachments/assets/5f8540aa-4c26-4a07-8e91-a245e9a16470)
