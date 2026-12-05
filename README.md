## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Vishnu S | **Reg. No.:** | 26019296 |
|---|---|---|---|
| **Date:** | 05/12/2026 | **Batch / Section:** | 26ODJ102 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 30Ω,50Ω,100Ω | 3 |
| 2 | DC Voltmeter | 0–100 V | 3 |
| 3 | DC Ammeter | 0–1 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–100 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1599" height="882" alt="1234" src="https://github.com/user-attachments/assets/6deb1dca-90a5-4c41-a321-c8c5993a3147" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="912" alt="b" src="https://github.com/user-attachments/assets/2ed938ae-5df8-48c2-acad-545b19dd75f4" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1080" alt="Screenshot 2026-12-05 191603" src="https://github.com/user-attachments/assets/64c7c050-408a-4270-82a9-de74946a9842" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="960" height="540" alt="Screenshot 2026-10-10 101911" src="https://github.com/user-attachments/assets/03f8c8d9-be28-4a83-8a77-1ea19525e2c0" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.67 | 27.78 | 55.56 | 100 |
| Practical | 100 | 16.6 | 27.7 | 55.5 | 100 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 1.579 | 0.526 | 1.053 | 0 | 1.579 | 
| Practical | 100 | 1.579 | 0.526 | 1.053 | 0 | 1.579 | 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1352" height="1600" alt="a" src="https://github.com/user-attachments/assets/71c85289-63e1-46ea-ba90-4b1747b3e2b1" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1080" height="1381" alt="1234567" src="https://github.com/user-attachments/assets/ff6eb1f3-6787-4b72-8cd2-ae3178b01dc4" />

<img width="1080" height="1415" alt="098765" src="https://github.com/user-attachments/assets/ef2059bf-a5f4-4e39-af15-7f228af51e4c" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
