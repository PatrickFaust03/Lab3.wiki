# Lab 3 - For Good Measure: Basic Circuits
* By: Emily Culver and Pat Faust
* Date: February 9, 2026

# Introduction
In this lab, we aimed to further develop our circuit analysis skills through building both a series and parallel circuit and verifying Kirchoff's Voltage Law (KVL), Kirchoff's Current Law (KCL) and Ohm's Law. We also learned basic soldering techniques and applied Thevenin's and Norton's theorems to analyze circuits. 
Using measured Voltages and Currents across our circuits, we were able to visualize and verify these important laws in basic circuits. 

# Methods

## Test Equipment and Materials

* **Digital Multimeter (DMM)**: Fluke 87V, used to measure resistance, capacitance, and DC/AC voltage.
* **Soldering station**
* **Small piece of solder**
* **Solder protoboard**
* **Resistors:** 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ
* **DC Power Supply:** Korad KD3005D, used to provide precise DC voltages.
* **Prototyping Breadboard**

## Test Procedures

### **Objective 1: Learn soldering techniques by building a simple circuit on a solder protoboard.**

### **1. Resistor Verification**
To begin the lab, we first verified that all eight of the given resistors matched their color code and were within their tolerance. The DMM was set to measure resistance (Ω). Each resistance value was then measured and entered into an Excel spreadsheet. The spreadsheet included the tolerance, maximum, and minimum resistance. All eight of our resistors were within their tolerance, and so we continued the lab with them. 

### **2. Building and Soldering the Circuit**
Our next goal was to build a circuit on the soldering board. Both lab partners had never used a soldering station, so we were very cautious to follow the given directions and go slowly. We soldered the 1K, 2.2K, and 5.1K resistors in a series configuration. 

![IMG_4238](https://github.com/user-attachments/assets/41e36b1f-74e7-4133-a501-43c9fac77b25)
Figure 1: Series circuit Soldering, connected to DC power supply.

Once we soldered the resistors into place, we just directly clipped the power supply and ground wires to the terminals of the 1k and 5.1k resistors. 

### **Objective 2: Verify the validity of KCL and KVL laws. Confirm the validity of Thevenin’s and superposition theorems.**

### **1. Series Circuit Analysis**
We turned the DC power supply to 10V. Then, using the DMM, we measured the voltage drop over each resistor in the circuit we made. We started by measuring the voltage across the entire circuit. Then, we measured the voltage across each resistor to ensure they added up to the measured voltage across the entire circuit, verifying the KVL law. Next, we changed the DMM to measure the current in the circuit. We followed the same steps and measured the current across each resistor as well to verify the KCL law. The results were recorded in Table 2. 

### **2. Parallel Circuit Analysis**
Next, on a separate prototyping breadboard, we built a new parallel circuit, shown in Figure 2. 

![IMG_0154](https://github.com/user-attachments/assets/52aab5d4-2dcf-462c-b601-b340ee4a32e0)
Figure 2: Parallel Circuit Diagram and locations of current measurements.

We used the DMM on a Voltage setting, and we verified that the DC power supply was within 0.1V of its stated voltage.

### **2.1 KCL**
We measured the current through each resistor using the DMM mA setting. We started by measuring the current through the entire resistor, then at each node. For I4, we changed the DMM to the microamps setting for a more accurate reading. The results were recorded in Table 3.

### **2.2 KVL**
We once again changed the DMM to voltage. We measured the voltage across the entire circuit and then the voltage drop across each resistor. We then calculated the expected voltage drop using ohms law and compared the results.

### **2.3 Thevenin and Norton**
To test Thevenin's theorem, we began by removing the load resistor (R5). We then measured the voltage across R4, which is the same voltage that would be applied to the "load". Then, using the DMM in DC mode and connecting it to the terminals of R4, we created a short circuit and measured IN (Norton Current). Finally, we removed the DC power supply leads from the circuit and replaced them with a wire joining the disconnected end of R1 with the disconnected ends of R3/R4. Using the DMM to measure ohms, we measured the equivalent resistance looking into the circuit (RTH/RN). We recorded these values in Table 5.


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

Each resistor was within tolerance of its expected resistance. This means the resistor will behave how we expect it to, and we can continue to use them in our lab. 

### Table 2: Series Circuit Measurements

Measured Across | Voltage Measured (V) | Current Measured (mA)
--| -- | --
Entire Circuit | 9.9 | 1.24 
1K resistor | 1.209 |1.24
2.2K resistor | 2.663 | 1.24
5.1K resistor | 6.115 | 1.24

The voltage across each resistor adds to the voltage across the entire resistor, verifying KVL. In a series circuit, current is the same throughout at all points.

### Table 3: Parallel Circuit Current Measurements 
Current Label | Measured Value
-- | -- 
I total| 1.8 mA
I2/3 | 0.17 mA
I4 | 15.3 μA
I5 | 1.62 mA

The total current is equal to the individual currents measured at the nodes added together, verifying KCL.

### Table 4: Parallel Circuit Voltage Measurements
Voltage | Measured Magnitude | Calculated Voltages
-- | -- | --
V total | 11.98 V | -
V1 | 8.48 V | 8.46 V
V2 | 1.122 V | 1.156 V
V3 | 2.377 V | 2.55 V
V4 | 3.5 V | 3.355 V
V5 | 3.5 V | 3.546 V

We calculated voltages using Ohm's Law ( V = I * R ). Each voltage was within 5% tolerance of its calculated voltage, which confirms the law.

### Table 5: Thevenin- Norton Equivalents
Variable | Measured | Calculated 
-- | -- | --
VR4 / VTH | 9.71 V |  9.70 V
IN | 2.54 mA | 2.55 mA
RTH | 3.854 kΩ |  3.80 kΩ

First R23 was found by adding R2 and R3 together. R23 = 21.8 kΩ. R234 = (R23 * R4)/(R23 + R4) which is 19.83 kΩ. VTH was found using the voltage divider rule where VTH = Vin * (R234/(R1 + R234)). VTH = 9.70 V. RTH is found by calculating the sum between R1 and R23 while in parallel. R123 = 3.87kΩ. Then RTH is found by summing R123 and R4 in parallel. RTH = 3.80 kΩ. Finally IN = VTH/RTH. IN = 2.55 mA. 

# Discussion 

**Discussion Question 1:** 
Are the measured currents in agreement with Kirchhoff’s Current Law?

Yes, the current measured across each element is equivalent to the current measured across the entire circuit. 

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law? 

Calculating the sum of currents, we get (0.17 mA + 0.0153 mA + 1.62 mA =) 1.8053 mA, which is within approximately 0.3% of the actual total current of 1.8 mA. This slight error can be due to resistance in the DMM, rounding in measurements, the tolerance of the resistors, etc. 


**Discussion Question 3:** Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated?

P = V * I so,
Ptotal = Vtotal × Itotal = 11.98 V * 1.8 mA = 21.56 mW
Power dissipated by each resistor:

P1 = V1 * Itotal = 8.48 V * 1.8 mA = 15.26 mW
P2 = V₂ * I2/3 = 1.122 V * 0.17 mA = 0.191 mW
P3 = V3 * I2/3 = 2.377 V * 0.17 mA = 0.404 mW
P4 = V4 * I4 = 3.5 V * 0.0153 mA = 0.0536 mW
P5 = V5 * I5 = 3.5 V * 1.62 mA = 5.67 mW


Total power dissipated= 15.26 + 0.191 + 0.404 + 0.0536 + 5.67 = 21.58 mW

The power delivered by the power supply is nearly equal to the total power dissipated. This follows the same principles as the KCL and KVL laws, energy is not created or destroyed. 

**Discussion Question 4:**
Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?

After calculating RTH, IN, and VTH and comparing the values with the measured values, it can be seen that the values agree with each other. 

# Conclusion
In this lab, we learned simple soldering techniques and built a series circuit on a solder protoboard. Soldering can become a valuable skill if we end up doing electrical engineering or any type of building electrical components. 

We learned how to verify Kirchhoff's Voltage Law, Kirchhoff's Current Law, and conservation laws. We measured and cross-referenced voltages, currents, and resistances. We also applied Thevenin's and Norton's theorems to simplify circuit analysis.

This lab reinforced our understanding of fundamental circuit laws and theorems while developing simple skills in soldering and electrical measurement. These practical techniques, as well as analysis, will help to further our critical thinking skills and engineering background.

