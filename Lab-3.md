# Lab 3 - For Good Measure: Basic Circuits
* By: Emily Culver and Pat Faust
* Date: February 9, 2026

# Introduction


# Materials

* 8 resistors

* A computer with access to the internet.



# Methods

## Test Equipment

* **Digital Multimeter (DMM)**: Fluke 87V, used to measure resistance, capacitance, and DC/AC voltage.
* **Soldering station**
* **Small piece of solder**
* **Solder protoboard**
* **Resistors:** 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ
* **DC Power Supply:** Korad KD3005D, used to provide precise DC voltages.


## Test Procedures

### **Objective: Learn soldering techniques by building a simple circuit on a solder protoboard.**
### **1. Resistors**
Verify that all eight of the given resistors match their color code and are within their tolerance.
### **2. Building and Soldering the Circuit**
image of the soldered circuit!
### **Objective 2: Verify the validity of KCL and KVL laws. Confirm the validity of Thevenin’s and superposition theorems.**
### **1. Series Circuit**
Use the circuit that was soldered in the previous objective. Connect the DC power supply to the circuit at 10V. Measure the voltage drop over each resistor. Then measure the current for the total circuit.
### **2. Parallel Circuit**
Use the prototyping breadboard to build a new parallel circuit.
image of circuit
Verify the DC power supply is within 0.1V of its stated voltage.
### **2.1 KCL**
Measure the current through each resistor.
### **2.2 KVL**
Measure the voltage drop across each resistor. Then calculate the expected voltage drop using ohms law and compare the results.
### **2.3 Thevenin and Norton**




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

Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?
Discussion Question 2: Compare the measured values and the calculated values. Are these in
agreement with Kirchhoff’s Voltage Law?
Discussion Question 3: Calculate the power delivered by the power supply and the power
dissipated by every resistor. Is the power delivered by the power supply equal to the total power
dissipated?
Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with
the measured values. Are the calculated values in agreement with the measured values?


# Conclusion
