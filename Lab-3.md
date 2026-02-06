# Lab 3 - For Good Measure: Basic Circuits
* By: Emily Culver and Pat Faust
* Date: February 9, 2026

# Introduction


# Materials

* Four resistors, varying in resistance.

* A computer with access to the internet.



# Methods

## Test Equipment

* **Digital Multimeter (DMM)**: Fluke 87V, used to measure resistance, capacitance, and DC/AC voltage.


* **DC Power Supply:** Korad KD3005D, used to provide precise DC voltages.


## Test Procedures

### **Part One: Classifying and Learning the Components:**

### **1. Resistors:** 
The color code for each of the four resistors was read to determine the expected value and tolerance. The DMM was set to measure resistance (Ω). Each resistance value was then measured using the DMM.

### **2. Capacitors:** 
The printed code on each capacitor was read to determine the expected capacitance. The DMM was set to measure capacitance (F). Each capacitor was measured using the DMM. When measuring the one electrolytic capacitor, the positive was made sure to connect to the positive and the negative to the negative. 

### **3. DC Power Supply:** 
The output of the DC power supply was set to +1.5 V, +7.0 V, and +12.0 V. The DMM, set to read voltage (V), was connected to the output terminals to measure. The fixed 3.3V/5.0V and 12V auxiliary outputs were also measured with the DMM. 

### **4. Function Generator & Oscilloscope:** 
A 10 kΩ resistor was connected to the function generator's output and ground. The function generator was set to a 2 kHz sine wave, and the amplitude setting was set to maximum output. The function generator was hooked to the oscilloscope, and the displayed signal was read. The amplitude  and frequency were measured using four different methods: 
         
* Counting Squares: We counted the squares between the peaks of the sine wave. We made sure to only count the full dashes; no spaces between dashes were counted. ex. If the peak was two full squares and two and a half dashes away (2.5 squares), we would've only counted it as 2.4 squares. 

* Cursors: We moved the oscilloscope's vertical and horizontal cursors to two peaks of the sine wave. The oscilloscope displayed the value between the peaks. 

* "Measure" Feature: The oscilloscope's "Measure" menu was used to calculate and display frequency and amplitude automatically.

* DMM: The DMM, first set to measure frequency (Hz) and then voltage (V), was connected across the 10 kΩ resistor.
  
   
## **Part Two: GitHub Setup**

1. Both lab partners completed the "Hello World" GitHub tutorial (https://docs.github.com/en/get-started/quickstart/hello-world) to create their GitHub accounts. 

2. One lab partner made a new public repository named BAE305-SP25-Lab1 and initialized it with a README file. The other lab partner was then invited as a collaborator to allow all members of the team to edit the report. 

3. The lab report was written on the main Wiki page, following the provided structure.


# Results
### Table 1: Resistor Measurements

Resistor | Color Code | Expected Resistance (Ω) | Tolerance (±) | Max Expected (Ω) | Min Expected (Ω) | Measured Resistance | Within Tolerance?
-- | -- | -- | -- | -- | -- | -- | --
Resistor 1 | blue, grey, red, silver | 6800 | 10% | 7480 | 6120 | 7.3 kΩ | Yes
Resistor 2 | brown, black, orange, gold | 10000 | 5% | 10500 | 9500 | 10.3 kΩ | Yes
Resistor 3 | red, red, gold, gold | 2.2 | 5% | 2.31 | 2.09 | 2.3 Ω | Yes
Resistor 4 | yellow, purple, green, gold | 4,700,000 | 5% | 4,935,000 | 4,465,000 | 4.88 MΩ | Yes


### Table 2: Capacitor Measurements 

Capacitor | Expected Capacitance | Tolerance (±) | Max Expected | Min Expected | Measured Capacitance | Within Tolerance?
-- | -- | -- | -- | -- | -- | --
Capacitor 1 | 1 µF | 20% (K)* | 1.2 µF | 0.8 µF | 1.059 µF | Yes
Capacitor 2 | 10 nF | 5% (J)* | 10.5 nF | 9.5 nF | 10.2 nF | Yes
Capacitor 3 | 22 pF | 5% (J) | 23.1 pF | 20.9 pF | 0.31 nF (310 pF) | No
Capacitor 4 | 100 µF | 20% (M)* | 120 µF | 80 µF | 102.1 µF | Yes

* For these capacitors, we could not read a tolerance code so we just used the most common large range level of tolerance for that type of capacitor. 


### Table 3: DC Power Supply Verification


Expected Voltage Output (V) | Voltage Read (V)
-- | --
1.5 | 1.48
7 | 6.99
12 | 11.99
12 V Aux Output | 11.99
5 V Aux Output | 5.165
3.3 V Aux Output | 3.393

### Table 4: Function Generator Signal Analysis 


Measurement Method | Measured Frequency | Measured Amplitude 
-- | -- | -- 
Function Generator Dial Setting | 2.00 kHz | Max Setting 
Oscilloscope (Counting Squares) | 1.80 kHz | 20.40 V 
Oscilloscope (Cursors) | 1.851 kHz | 20.40 V  
Oscilloscope (Auto-Measure) | 1.804 kHz | 20.40 V  
Fluke DMM (AC Voltage) | 1.912 kHz | 7.13 V (RMS)



# Discussion 

**Do the instruments agree with the expected value?**
After measuring all four of the resistors with the DMM, each one of the resistors were within the allowed tolerance. Three of the capacitors expected values agreed with the instrument readings. Capacitor 3, which was the small yellow bead shaped capacitor, did not agree with the DMM reading. Since the value we read was so far off from the expected value, we are assuming that we read the printed code wrong. This is most likely what happened because we had a lot of trouble reading the tiny print. 


**Does polarity affect the measurement of the electrolytic capacitor?**
It is very important to consider the polarity of the electrolytic capacitor. Connecting the nodes incorrectly could result damaging the equipment and incorrect measurements. 




**Discussion Question One:** Do the DMM and Power Supply agree with each other? Why?

Using the DC power supply and the DMM, we were able to determine that the expected output voltage and the measured voltage were almost identical. The 12V auxiliary output expected voltage was the most accurate out of the auxiliary outputs. The 5V and 3.3V auxiliary outputs had a larger margin of error in their measured output voltage, but the error was still within an acceptable tolerance. Both of these are high quality instruments so it is no surprise that they are very accurate. 

**Discussion Question Two:** Do Function Generator and Oscilloscope agree? Why? 

Yes, all of the way to measure the FG's output were consistent. The DMM was also consistent with these methods. The DMM measured the voltage as 7.13, which is an RMS reading. Converting this RMS value to peak-to-peak with the formula ( V= RMS* 2 sqrt(2) ) we get 20.17 V, which is consistent with our other readings. 

# Conclusion
During this lab we learned how to operate important a DMM, oscilloscope, function generator, and a DC power supply. Knowing how to use these instruments will help us with our future as engineering students and practicing engineers. Learning how to use, and writing a lab report in, GitHub allowed us to practice and refine our technical writing and collaboration skills, which will also be very important for our future as engineers. 