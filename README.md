### **TASK 01: SENSOR AND ACTUATORS**



Project Title: Automatic Street Light System Using LDR Sensor



##### **1. Aim**



To design an automatic street light system using an LDR sensor and Arduino Uno that automatically switches the LED ON in darkness and OFF in bright light.



##### **2. Components Required**



1\. Arduino Uno R3

2\. LDR (Light Dependent Resistor)

3\. LED

4\. 10kΩ resistor

5\. 220Ω resistor

6\. Breadboard

7\. Jumper wires



##### **3. Working Principle**



The LDR sensor detects the surrounding light intensity and sends an analog signal to the Arduino Uno. Arduino processes the sensor reading and controls the LED according to the programmed threshold value.



\- When the LDR reading is below 500, the LED turns ON.

\- When the LDR reading is 500 or above, the LED turns OFF.



##### **4. Connections**



LDR Sensor:



\- One terminal connected to 5V.

\- Other terminal connected to Arduino A0.

\- 10kΩ resistor connected between A0 and GND.



LED:



\- Positive terminal connected to Arduino digital pin 9 through a 220Ω resistor.

\- Negative terminal connected to GND.



##### **5. Program Logic**



1\. Read the analog value from the LDR sensor.

2\. Compare the reading with the threshold value of 500.

3\. If the reading is below 500, turn ON the LED.

4\. Otherwise, turn OFF the LED.

5\. Repeat the process continuously.



##### **6. Simulation Results**



Light Condition| LDR Reading| LED Status

Dark condition| 200| ON

Low light| 379| ON

Normal light| 675| OFF

Bright condition| 900| OFF

##### 

##### **7. Actual Simulation Observation**



\- First observation: LDR reading = 675, LED OFF.

\- Second observation: LDR reading = 379, LED ON.

##### 

##### **8. Applications**



1\. Automatic street lighting.

2\. Smart home lighting systems.

3\. Garden and outdoor lighting.

4\. Energy-saving lighting systems.

5\. Automatic corridor lighting.



##### **9. Advantages**



1\. Saves electrical energy.

2\. Reduces manual operation.

3\. Simple and low-cost design.

4\. Provides automatic light control.

5\. Easy to implement using Arduino.



##### **10. Conclusion**



The Automatic Street Light System was successfully designed and simulated using Arduino Uno and an LDR sensor in Tinkercad. The system automatically switches the LED ON in darkness and OFF in bright conditions. This project demonstrates the practical use of sensors, controllers, and actuators in automation.

