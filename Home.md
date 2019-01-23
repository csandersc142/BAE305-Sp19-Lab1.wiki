# Lab 1 - Well-Equipped

# By: Brad Ballard & Christopher Sanders
# Summary
This introductory lab to BAE 305 was designed to help us understand how to use the equipment provided for all future labs. The procedure for this lab consisted of measuring resistances in four resistors, capacitance of four capacitors, and measuring multiple outputs from the power supply. A function generator and oscilloscope were then used to analyze a 2kHz sine wave in order to become acquainted with how each device works. Also, we learned how to post assignments in Github with the "Hello World" assignment.
# Materials
The materials used in this lab were: 4 resistors of varying resistances, 4 capacitors of varying capacitances, connection wires, and a breadboard.
# Assembly Procedures
1. In the beginning of the lab, the four resistors and capacitors were plugged into separate sockets on the breadboard to provide an easy way to measure them individually. Initially, the values of each were read and recorded off of the component’s label.
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/DSC_0089.JPG)
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/DSC_0088.JPG)
2. The multimeter was then used to measure the 4 resistors and 4 capacitors. Their measured values were then compared to the ones off of their labels.
3. After the capacitors and resistors were measured, they were removed from the breadboard. The Power supply was then hooked up to the breadboard’s “Va” port.
4. The two ports (A and B) in the power supply were then set to 1.5 volts and measured with the multimeter. The measured value was then compared to the set value (shown on the screen of the power supply).
5. The function generator was then hooked up to the breadboard in place of the power supply. The oscilloscope was then connected to the wires attached to the function generator in order to monitor and graph the sine wave.
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/DSC_0090.JPG)
6. The function generator was then switched on and set to an output of a 2kHz sine wave.
7. The oscilloscope was also switched on and the resulting waves were observed on the oscilloscope screen.
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/DSC_0091.JPG)
8. The amplitude and frequency of the output was measured five different ways; counting blocks on the screen, using the measurement feature and cursor feature in the oscilloscope, then a generic multimeter and a fluke multimeter were all used to measure amplitude voltage and frequency. The values were then compared to one another. 
# Test Equipment
Station 6 Tektronix TDS 2012 Two Channel Digital Storage Oscilloscope
Station 6 Global Specialties Instruments 2000KHz Function Generator 2001A
Fluke 87 True RMS Multimeter
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/DSC_0092.JPG)
Velleman DVM890F
Global Specialties Instruments 1310 Power Supply
BK Precision 815 Capacitance Measuring Device
# Test Procedures
See “Assembly Procedures” above.
# Test Results
The results were as follows:
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/BAE%20305%20lab%201%20resistors.png)
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/BAE%20305%20lab%201%20capacitors.png)
Question 1 from the lab manual asks if the instruments agree with each other and the expected value.  As seen above, all resistance and capacitance values in fact agree with expectations.
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/BAE%20305%20lab%201%20power%20supply.png)
For question 2 from the lab manual, we are asked to see if the instruments agree with each other, and we in fact see that this is true above.
![](https://github.com/csandersc142/BAE305-Sp19-Lab1/blob/master/BAE%20305%20lab%201%20aplitude%20and%20frequency.png)
For question 3 from the manual, we are again asked if measured values agree with other measurement techniques, and they all do once again.
# Discussion
There were several cases where we were careful to make considerations on how we measured values.  For the capacitors, we were instructed that having parallel cords from the multimeter could have a small effect on the capacitance being measured.  Thus, we made sure the cords were spaced far apart to avoid this, even if the effect might have been very small.

While analyzing the wave from the function generator with the oscilloscope, we took advice from our instructor and utilized the configure button.  This allowed us to ensure the function was in proper focus for us to analyze.  This allowed us to make more accurate measurements while counting squares on the graph and while adjusting the cursors visually.

Lastly, we were at first unable to correctly measure the frequency nor voltages used to calculate amplitude from the function generator correctly with either of the multimeters.  We quickly realized that this was due to dialing in the multimeters for DC voltage rather than AC, since our current was alternating because it was traveling in a wave fashion.  After switching to AC voltage, we were able to get values that were comparable to the ones found by other methods.
