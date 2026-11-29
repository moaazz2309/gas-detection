An Arduino-based gas detection system that monitors gas concentration, provides visual and audible warnings, and activates a servo motor when gas levels reach a potentially dangerous threshold.

This project was designed to detect the presence of gas using an analog gas sensor connected to an Arduino Uno.
The system continuously reads sensor values and calculates a mapped gas-level indicator. Based on the readings, it activates different LEDs to indicate the detected level.
When the reading reaches the alarm threshold, the buzzer sounds, all LEDs blink, and the servo motor rotates to 90 degrees.

Components Used:
[bom.csv](https://github.com/user-attachments/files/35570292/bom.csv)
Name,Quantity,Component
"1",1," Breadboard Small"
"U1",1," Arduino Uno R3"
"PIEZO1",1," Piezo"
"GAS1",1," Gas Sensor"
"R1, R2, R3, R4, R5",5,"220 Ω Resistor"
"D1, D2",2,"Red LED"
"D3, D4",2,"Yellow LED"
"D5",1,"Green LED"
"SERVO1",1,"Positional Micro Servo"
"R6, R7",2,"1 kΩ Resistor"



a schematic of the project:
[project 2 remake.pdf](https://github.com/user-attachments/files/35570348/project.2.remake.pdf)

a detailed system picture of the project:
<img width="887" height="720" alt="gas detection system" src="https://github.com/user-attachments/assets/853728e8-0429-4daf-bff7-d62b229ef5e7" />






This is an educational prototype, not a certified gas safety device. The displayed percentage is a mapped sensor reading, not a calibrated gas concentration measurement in PPM. It should not be relied upon to detect dangerous gas leaks or protect people.

