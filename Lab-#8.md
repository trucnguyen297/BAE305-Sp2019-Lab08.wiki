# Lab 8 - Transistors and Transistor Switches

# By: Kayla Danicki and Truc Nguyen
# Summary
The purpose of this lab is to learn about the use of transistors as switches and current control devices. The procedure consists of six main tasks. The first five tasks are building circuits by following given diagrams, and the final task is writing an Arduino program to control fan speed to the expected states: off in 10 seconds, ramp up in 30 seconds, full speed in 10 seconds, ramp down in 30 seconds, and repeat. To understand how to use transistors as switches and current control devices, transistor switch and current control devices are built one by one with LED and motor, and data (voltage/ current drop through devices) are collected to compare how transistor affect the voltage and current through the devices. Therefore, five different circuits are built: 1) regular switch & LED, 2) transistor switch & LED, 3) current control transistor & LED, 4) transistor switch & motor(a fan), and 5) current control transistor & motor(a fan). Circuit #1, #2, and #4 that have switches are tested when the switch is on/off. Circuit #3 is tested when the LED is dim/bright. Lastly, circuit #5 is tested when the fan rotates slow/fast. 
# Materials
* Power supply
* Breadboard
* Wires
* Resistors: 270 Ohms, 1K Ohms, and 2.2 Ohms
* 1K potentiometer
* LED
* Table fan
* Button switch
* TIP 31C transistor
* Diode
* Assembled robot with red board
* Computer to program Arduino
* USB cord
# Assembly Procedures
1. To start the lab, gather all of the equipment listed in materials. 
2. Create a table to record all of the measurements of the actual values of resistors and capacitors. You should set one column as the written value and one as the actual value. 
3. Measure the actual values of all of the resistors and capacitors to use in the theoretical calculations. 
4.Build Circuit 1 (schematic and actual build displayed below).

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit1schematic.png)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit1actual.jpg)

5. Measure the voltages at each test point. To do so, connect a wire to ground and set one lead of the digital multimeter to this wire. Then connect a wire to the test point and set the other lead to this wire. 
6. Record the voltages that you measure in the table given, table 2. Note that in this table, the switch on is when the voltage source is supplying voltage to the circuit and switch off is when the voltage source is off. 
7. Calculate the voltage drop across a component. Do this by subtracting the voltages of the two test points surrounding the component. 
8. Calculate the currents through the various components via ohm’s law. (I = V/R) Note that the voltages and resistances you will you in your calculations should be the voltages and resistances that you measured. 

9. Build Circuit 2 (schematic and actual build displayed below).
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit2schematic.png)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit2actual.jpg)

10. Measure the voltages at each test point. To do so, connect a wire to ground and set one lead of the digital multimeter to this wire. Then connect a wire to the test point and set the other lead to this wire. 
11. Record the voltages that you measure in the table given, table 2. Note that in this table, the switch on is when the voltage source is supplying voltage to the circuit and switch off is when the voltage source is off. 
12. Calculate the voltage drop across a component. Do this by subtracting the voltages of the two test points surrounding the component. 
13. Calculate the currents through the various components via ohm’s law. (I = V/R) Note that the voltages and resistances you will you in your calculations should be the voltages and resistances that you measured. 

14. Build Circuit 3 (schematic and actual build displayed below).
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit3schematic.png)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit3actual.jpg)

15. For this part of the lab, there are the test points and then there are the settings at each test point. You should record your data at six different settings which include 1 LED Dim, 1 LED Bright, and 4 midpoint settings. The LED Dim setting is when the LED shines the dimmest light you can see and the LED Bright setting is when the LED voltage at T2 is not changing. To determine when you reach the LED Bright setting, attach a digital multimeter to T2 and read the voltage when you change your settings. When the voltage is not changing, you have reached LED Bright. Also, when recording the data for this circuit, it is best to set your setting and record all of the data needed and then change the setting and repeat. 
16. Measure the voltages at each setting for each test point. To do so, connect a wire to ground and set one lead of the digital multimeter to this wire. Then connect a wire to the test point and set the other lead to this wire. 
17. Record the voltages that you measure in the table given, table 2. Note that in this table, the switch on is when the voltage source is supplying voltage to the circuit and switch off is when the voltage source is off. 
18. Calculate the voltage drop at each setting across a component. Do this by subtracting the voltages of the two test points surrounding the component. 
19. Calculate the currents through the various components at each setting via ohm’s law. (I = V/R) Note that the voltages and resistances you will you in your calculations should be the voltages and resistances that you measured. 
20. Calculate the gain at each setting. Do this by dividing the current of the LED1 by the current of R2. 

21. Build Circuit 4 (schematic and actual build displayed below).
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit4schematic.png)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit4actual.jpg)

22. Measure the voltages at each test point. To do so, connect a wire to ground and set one lead of the digital multimeter to this wire. Then connect a wire to the test point and set the other lead to this wire. 
23. Record the voltages that you measure in the table given, table 2. Note that in this table, the switch on is when the voltage source is supplying voltage to the circuit and switch off is when the voltage source is off. 
24. Calculate the voltage drop across a component. Do this by subtracting the voltages of the two test points surrounding the component. 
25. Calculate the currents through the various components via ohm’s law. (I = V/R) Note that the voltages and resistances you will you in your calculations should be the voltages and resistances that you measured. 

26. Build Circuit 5 (schematic and actual build displayed below).
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit5schematic.png)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/circuit5actual.jpg)

27. For this part of the lab, there are the test points and then there are the settings at each test point. You should record your data at six different settings which include 1 Fan Slow, 1 Fan Fast, and 4 midpoint settings. The Fan Slow setting is when the the fan just barely starts to move and the Fan Fast is when the voltage level is at the lowest where the Fan appears to reach full speed. One thing to note is that if the voltage at T2 is not changing, the speed is not changing. This information will allow you to determine the six setting points. 

28. Measure the voltages at each test point. To do so, connect a wire to ground and set one lead of the digital multimeter to this wire. Then connect a wire to the test point and set the other lead to this wire. 
29. Record the voltages that you measure in the table given, table 2. Note that in this table, the switch on is when the voltage source is supplying voltage to the circuit and switch off is when the voltage source is off. 
30. Calculate the voltage drop across a component. Do this by subtracting the voltages of the two test points surrounding the component. 
31. Calculate the currents through the various components via ohm’s law. (I = V/R) Note that the voltages and resistances you will you in your calculations should be the voltages and resistances that you measured. 

32. Write an arduino code that controls the fan speed. The fan should be off for 10 seconds, ramp up for 30 seconds, be at full speed for 10 seconds, ramp down for 30 seconds, and repeat. 
33. Change the potentiometer out in circuit 5 for the arduino. Attach the Arduino to the circuit by connecting a PWM cable to T6.
34. Run your code. It is successful when it meets the criteria in step 32. 
Note: The code could look like this: 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab08/blob/master/code.png)

# Test Equipment
* Digital Multimeter
* Stopwatch
# Test Procedures
For circuits 1-5, there were no test procedures. We just had to record data and change the settings to record a range of data points. However, for the modified circuit 5 with the fan. The code was tested via a digital multimeter to ensure that the code was set to the correct voltages and a stopwatch to make sure that the fan would do the correct actions for the correct amount of time. 
# Test Results
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%201.png)

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%202.png)

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%203.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%203%2C%20graph.png)

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%204.png)

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%205.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab08/master/circuit%205%2C%20graph.png)
# Discussion
* Circuit 2:
1. How does the current through the button compare between circuits 1 and 2?

On circuit 1, the current through circuit when it's on is 0.0072 A, and when circuit's off is 0.0052. On circuit 2, the current through circuit when it's on is 0.0064 A, and when circuit's off is 0.0046. The current through circuit 2, which using transistor switch is lower than current through circuit 1, which using regular switch.

2. What is the voltage drop (VCE) across the transistor (T1) when the LED is on? How does your measured VCE  compare to the ideal or the maximum listed in the datasheet?

The voltage drop across the transistor T1 when the LED is on is 0.024 V. The datasheet mentions a maximum voltage drop (VCE) of 1.2V. Our measured voltage across the transistor is much lower than the datasheet's value.

* Circuit 4:
1. What is the voltage drop (VCE) across the transistor (T1) when the motor is on? How does this compare with the circuit that switched the LED?

The voltage drop across the transistor T1 when the motor is on is 0.121 V. The voltage drop across the transistor T1 within the circuit that switched the LED (circuit 3) is 3.309 V. Since the LED does not take up much voltage like the motor, the voltage drop in circuit 3 is higher than circuit 4's.

2. How much current is going through the motor? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?

Current through the motor is 2.046 A. Current through the LED of circuit 3 is 0.0076 A. The current that the LED used is much lower than the current that the motor used. The transistor switch would be required to support the motor directly if the current requirements of the LED was used.

* How does the gain and saturation voltage vary between the circuit configurations?

Gain calculated from circuit 5 is much higher than gain calculated from circuit 3. The saturation voltage we collected were quite high when the LED is dim and the motor is low, but when the LED is bright and the motor is fast, the saturation voltage is low.
