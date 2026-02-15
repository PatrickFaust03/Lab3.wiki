# Lab 3 - For Good Measure: Basic Circuits
* By: Emily Culver and Pat Faust
* Date: February 9, 2026

# Introduction
In this lab, we aimed to further develop our circuit analysis skills through building both a series and parallel circuit and verifying Kirchoff's Voltage Law (KVL), Kirchoff's Current Law (KCL) and Ohm's Law. We also learned basic soldering techniques. 
Using measured Voltages and Currents across our circuits, we were able to visualize and verify these important laws in basic circuits. 

# Methods

## Test Equipment and materials

* **Digital Multimeter (DMM)**: Fluke 87V, used to measure resistance, capacitance, and DC/AC voltage.
* **Soldering station**
* **Small piece of solder**
* **Solder protoboard**
* **Resistors:** 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ
* **DC Power Supply:** Korad KD3005D, used to provide precise DC voltages.

## Test Procedures

### **Objective 1: Learn soldering techniques by building a simple circuit on a solder protoboard.**

### **1. Resistors**
TO begin the lab, we first verified that all eight of the given resistors matched their color code and are were within their tolerance. The DMM was set to measure resistance (Ω). Each resistance value was then measured and entered into the an excel spreadsheet. The spreadsheet included the tolerance, maximum and minimum resistance. All eight of our resistors were within their tolerance and so we continued the lab with them. 

### **2. Building and Soldering the Circuit**
Our next goal was to build a circuit on the soldering board. Both lab partners had never used a soldering station, so we were very cautious to follow given directions and go slow. 

image of the soldered circuit!

Once we soldered the resistors into place, we just directly clipped the power supply and ground wires to the terminals of the 1k and 5.1k resistors. 

### **Objective 2: Verify the validity of KCL and KVL laws. Confirm the validity of Thevenin’s and superposition theorems.**

### **1. Series Circuit**
Use circuit we made, we turned the DC power supply to 10V. Then, using the DMM, we measured the voltage drop over each resistor. We started by measuring the voltage across the entire circuit. Then, we measured the voltage across each resistor to ensure they added up to measured voltage acorss the entire circuit, verifying the KVL law. Next, we changed the DMM to measure the current in the circuit. We followed the same steps and measured the current across each resistor as well to verify the KCL law. 

### **2. Parallel Circuit**
Next, on a separate prototyping breadboard, we built a new parallel circuit.

image of circuit

We used the DMM on a Voltage setting, we verified the DC power supply was within 0.1V of its stated voltage.

### **2.1 KCL**
We measured the current through each resistor using the DMM mA setting. We started by measuring the current through the entire resistor, then at each node. For I4, we changed the DMM to the microamps setting for a more accurate reading. 

### **2.2 KVL**
We once again changed the DMM to voltage. We measued the voltage acorss the entire circuit and then the voltage drop across each resistor. We then calculated the expected voltage drop using ohms law and compared the results.

### **2.3 Thevenin and Norton**
To test Thevenin's theorem, we began by removing the load resistor (R5). We then measured the voltage across R4, this is the same voltage that would be applied to the "load". Then, using the DMM in DC current mode and connecting it to the terminals of R4, we measured IN. Finally, we measured the equivalent resistance across R4 to verify the theorem. 


# Results
### Table 1: Resistor Measurements

Expected Resistance (ohms) | Measured Resistance | Tolerance (+/-) | Max Expected Resistance | Min Expected Resistance | Within Tolerance?
-- | -- | -- | -- | -- | --
4700 | 4753 | 0.05 | 4937.65 | 4462.35 | Yes
1000 | 987 | 0.05 | 1049.35 | 950.65 | Yes
5100 | 4993 | 0.05 | 5349.65 | 4850.35 | Yes
15000 | 15220 | 0.05 | 15761 | 14239 | Yes
2200 | 2173 | 0.05 | 2308.65 | 2091.35 | Yes
2200 | 2168 | 0.05 | 2308.4 | 2091.6 | Yes
6800 | 7180 | 0.1 | 7518 | 6082 | Yes
220000 | 229900 | 0.1 | 242990 | 197010 | Yes

Each resistor was within tolerance of its expected resistance. This means the resistor will behave how we expect it to, and we can contiune to use them in our lab. 

### Table 2: Series Circuit Measurements

Measured Across | Voltage Measured (V) | Current Measured (mA)
--| -- | --
Entire Circuit | 9.9 | 1.24 
1K resistor | 1.209 |-
2.2K resistor | 2.663 | -
5.1K resistor | 6.115 | -



### Table 3: Parallel Circuit Current Measurements 
Current Label | Measured Value
-- | -- 
I total| 1.8 mA
I2/3 | 0.17 mA
I4 | 15.3 μA
I5 | 1.62 mA



### Table 4: Parallel Circuit Voltage Measurements
Voltage | Measured Magnitude | Calculated Voltages
-- | -- | --
V total | 11.98 V | -
V1 | 8.48 V | -
V2 | 1.122 V | -
V3 | 2.377 V | - 
V4 | 3.5 V | -
V5 | 3.5 V | -



### Table 5: Thevenin- Norton Equivalents
Variable | Measured | Calculated 
-- | -- | --
VR4 / VTH | 9.71V | -
IN | 2.54 mA | -
RTH | 3.854 kΩ | -
 


# Discussion 

Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?

Yes, the current measured across each element is equivalent to the current measured across the entire circuit. 

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law?



Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power
dissipated?

Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with
the measured values. Are the calculated values in agreement with the measured values?


# Conclusion
