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
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. This is step 1.
2. This is step 2.
3. This is step 3.
I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)
# Test Equipment
List multimeters and other equipment used for testing and creating results.
# Test Procedures
How did you test the system to get your results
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
