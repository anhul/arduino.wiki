## General
Turns on/off LED connected to digital pin 2 when pressing the push button attached to the digital input pin 7.

Constantly polls button pin state change. Ignores button pin state change happening withing very short periods to eliminate side effects of button bouncing or noises.

Uses funtion `millis()`. This function returns the number of milliseconds passed since the Arduino board began running the current program. 
This number will overflow (go back to zero) after approximately 50 days.

> Note. This method is not efficient in case significant delays are needed in program loop. 

## Circuit diagram
![circuit (3)](https://github.com/user-attachments/assets/956cfad7-d916-4215-a2b7-c19435ec3eda)