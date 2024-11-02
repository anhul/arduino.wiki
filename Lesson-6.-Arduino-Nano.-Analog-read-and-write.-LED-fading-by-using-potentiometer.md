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

## analogWrite() and PWM
Writes an analog value ([PWM wave](http://arduino.cc/en/Tutorial/PWM)) to a pin. Can be used to light a LED at varying brightnesses or drive a motor at various speeds. After a call to `analogWrite()`, the pin will generate a steady square wave of the specified duty cycle. The frequency of the PWM signal on most pins is approximately 490 Hz. On the Uno and similar boards, pins 5 and 6 have a frequency of approximately 980 Hz. On most Arduino boards (those with the ATmega168 or ATmega328P), this function works on pins 3, 5, 6, 9, 10, and 11.

<img width="344" alt="image" src="https://github.com/user-attachments/assets/9460b7e3-9f50-40d6-8c68-b1ad344b160c">

