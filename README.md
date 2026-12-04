### EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS
 
| **Name:** |PRIYADHARSHINI S  | **Reg. No.:** | 212225230218|
|---|---|---|---|
| **Date:** | | **Batch / Section:** |B.E AIDS |

## AIM
a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED
| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |
## THEORY
Kirchhoff's Voltage Law (KVL): The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

Kirchhoff's Current Law (KCL): The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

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
A. KVL circuit diagram

<img width="1353" height="1109" alt="WhatsApp Image 2026-12-04 at 5 52 36 PM" src="https://github.com/user-attachments/assets/6d05e153-b059-480d-bee7-52522b6a3ffa" />


B. KCL circuit diagram

<img width="1600" height="1600" alt="WhatsApp Image 2026-12-04 at 5 52 39 PM" src="https://github.com/user-attachments/assets/0ab3afa3-aab3-4226-95e1-5be186b657e6" />

## SIMULATION USING PROTEUS
Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

A. KVL simulation
<img width="1920" height="1080" alt="beee ex1 screenshot 2" src="https://github.com/user-attachments/assets/dec3de6e-66fc-456b-88d6-d487b7446d23" />


Figure 3: Proteus simulation of KVL circuit

B. KCL simulation
<img width="1920" height="1080" alt="beee ex1 screenshot" src="https://github.com/user-attachments/assets/9e01d021-c0a9-4433-a852-9166b0e0f24f" />


Figure 4: Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION
A. KVL – Voltage measurements
S. No.	Supply voltage Vs (V)	VR1 (V)	VR2 (V)	VR3 (V)	VR1 + VR2 + VR3 (V)
	<img width="1536" height="646" alt="WhatsApp Image 2026-12-04 at 5 52 38 PM" src="https://github.com/user-attachments/assets/46bd171a-4673-4eb0-ad91-ee56741f8521" />

B. KCL – Current measurements
S. No.	Supply voltage Vs (V)	Total current It (A)	Branch current I1 (A)	Branch current I2 (A)	Branch current I3 (A)	I1 + I2 + I3 (A)

<img width="1599" height="782" alt="WhatsApp Image 2026-12-04 at 5 52 40 PM" src="https://github.com/user-attachments/assets/d0355e8b-446a-47a3-b031-195f1457c5e4" />

				
## CALCULATIONS
A. KVL
According to KVL, Vs = VR1 + VR2 + VR3.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="1447" height="1047" alt="WhatsApp Image 2026-12-04 at 5 54 30 PM" src="https://github.com/user-attachments/assets/cdda21b7-fbfe-4266-82bd-e71e9d420c51" />

<img width="1600" height="1182" alt="WhatsApp Image 2026-12-04 at 5 54 29 PM" src="https://github.com/user-attachments/assets/3d9b62b4-96b7-49a1-986f-7c2563d6be73" />

B. KCL
According to KCL, It = I1 + I2 + I3.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1302" alt="WhatsApp Image 2026-12-04 at 5 54 30 PM (1)" src="https://github.com/user-attachments/assets/1781cd72-664b-4464-834c-527f107970ae" />

<img width="1536" height="1268" alt="WhatsApp Image 2026-12-04 at 5 54 29 PM (1)" src="https://github.com/user-attachments/assets/cdfd029f-8582-4a94-853a-537c35034abd" />



## RESULT
Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
