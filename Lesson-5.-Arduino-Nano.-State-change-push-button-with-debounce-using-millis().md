## General
Turns on/off LED connected to digital pin 2 when pressing the push button attached to the digital input pin 7.

Constantly polls button pin state change. Ignores button pin state change happening withing very short periods to eliminate side effects of button bouncing or noises.

Uses funtion `millis()`. This function returns the number of milliseconds passed since the Arduino board began running the current program. 
This number will overflow (go back to zero) after approximately 50 days.

> Note. This method is not efficient in case significant delays are needed in program loop. 

## Circuit diagram
![circuit (3)](https://github.com/user-attachments/assets/956cfad7-d916-4215-a2b7-c19435ec3eda)

## Button bouncing
When we press a pushbutton or toggle switch or a micro switch, two metal parts come into contact to short the supply. But they don’t connect instantly. The metal parts connect and disconnect several times before the actual stable connection is made. The same thing happens while releasing the button. This results in the false triggering or multiple triggering like the button is pressed multiple times. Its like falling a bouncing ball from a height and it keeps bouncing on the surface, until it comes at rest.

![image](https://github.com/user-attachments/assets/f7825798-00dc-44fd-b688-9d8e8d071c1b)