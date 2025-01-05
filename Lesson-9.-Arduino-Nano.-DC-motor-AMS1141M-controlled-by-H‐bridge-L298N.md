## General
Controls DC motor AMS1141M 5V by using H-bride L298N

## H-bridge L298N
- Controls spinning direction of a DC motor by changing the polarity of its input voltage.
- The L298N chip contains two standard H-bridges capable of driving a pair of DC motors.
- The L298N motor driver has a supply range of 5V to 35V and is capable of 2A continuous current per channel.

![image](https://github.com/user-attachments/assets/48fa69c4-1878-462c-8579-662fb549666d)


- VS pin powers the IC’s internal H-Bridge, which drives the motors. This pin accepts input voltages ranging from 5 to 12V
- VSS is used to power the logic circuitry within the L298N IC, and can range between 5V and 7V.
- The module includes a 78M05 5V regulator that can be enabled or disabled via a jumper.
- When this jumper is in place, the 5V regulator is enabled, and the logic power supply (VSS) is derived from the motor power supply (VS).
- If the motor power supply is less than 12V, you can keep the jumper in place. If it is greater than 12V, the jumper must be removed to prevent damage to the onboard 5V regulator.
- The L298N has a voltage drop of approximately 2V. If you connect 12V to the motor power supply terminal, the motors will receive approximately 10V. This means that a 12V DC motor will never spin at full speed.