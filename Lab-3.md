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
Remove R5 from the circuit. Then measure the voltage across R4. This voltage is VTH. Then use the DMM to short circuit R4 and measure the current which is In. Then remove the DCPS leads from the circuit and replace them with one wire joining the
disconnected end of R1 with the disconnected end of R3. Then use the DMM as an Ohm meter to measure the equivalent resistance (RTH/RN) for the whole
passive circuit.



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
