# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1420" height="829" alt="image" src="https://github.com/user-attachments/assets/791a8e6a-170a-4dcf-8310-d60194be4de4" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1480" height="1080" alt="image" src="https://github.com/user-attachments/assets/0b384c0d-9992-4594-9624-fbf19f11ace4" />


  **MODEL GRAPH:**
<img width="1600" height="1411" alt="image" src="https://github.com/user-attachments/assets/83adba85-256e-433c-84b0-bec77d403937" />


  **TABULATION:**
 
<img width="1600" height="456" alt="image" src="https://github.com/user-attachments/assets/9d446699-5d4e-4ce7-a777-d9d76d6e2367" />

**MODEL CALCULATION:**
<img width="1599" height="575" alt="image" src="https://github.com/user-attachments/assets/092d5ed0-bb2c-4eac-82dd-0e57979ffb1a" />
**GRAPH**
<img width="1481" height="1600" alt="image" src="https://github.com/user-attachments/assets/79c20bab-4f4d-41ec-b938-afd67f228bc7" />

**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1363" height="1080" alt="image" src="https://github.com/user-attachments/assets/7e387300-94c0-426f-ba82-350928329b8c" />


  **MODEL GRAPH:**

<img width="1399" height="865" alt="image" src="https://github.com/user-attachments/assets/1cd8d4bd-7216-4587-926a-797ff3313ef8" />

  **TABULATION:**
<img width="1490" height="404" alt="image" src="https://github.com/user-attachments/assets/716baf85-9296-4522-8521-2709f1ae9c58" />
**CALCULATION**
<img width="1600" height="336" alt="image" src="https://github.com/user-attachments/assets/1b5277e7-179d-4f9f-9df0-c90479a46c38" />
**GRAPH**
<img width="1600" height="1554" alt="image" src="https://github.com/user-attachments/assets/248d2848-52bb-4cff-ac75-5fbb60dbdf9f" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1383" height="1022" alt="image" src="https://github.com/user-attachments/assets/4bafc115-de16-4a30-b1cf-37fbe74496cd" />


  **MODEL GRAPH:**
<img width="1600" height="1359" alt="image" src="https://github.com/user-attachments/assets/58dd6b82-4cb2-4c1b-9a4c-4f334e85c44e" />


  **TABULATION:**
<img width="1414" height="637" alt="image" src="https://github.com/user-attachments/assets/cc539f2d-e7ff-45ef-b459-43e0e57874f8" />
<img width="1450" height="583" alt="image" src="https://github.com/user-attachments/assets/5c19f63b-bd63-4b5f-a6d9-f10489f01b1b" />
**GRAPH**
<img width="1311" height="1600" alt="image" src="https://github.com/user-attachments/assets/a1fedb2d-ac40-4639-b023-57620c962227" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  **Inverting amplifier**
  <img width="701" height="411" alt="image" src="https://github.com/user-attachments/assets/79f8b540-247e-4fdb-bec9-f7712e8c2e15" />
  <img width="1898" height="375" alt="image" src="https://github.com/user-attachments/assets/312af390-8e35-4e76-9acb-8d8a84752b76" />
  **Non inverting amplifier**
  <img width="430" height="388" alt="image" src="https://github.com/user-attachments/assets/78b7339c-9af9-4588-9fcc-5c57ba3c8e35" />
  <img width="1900" height="359" alt="image" src="https://github.com/user-attachments/assets/d6799f3d-54d6-4408-b49e-9c11ac29c42b" />
  **Differential amplifier**
  <img width="571" height="255" alt="image" src="https://github.com/user-attachments/assets/09226ba0-fc2c-4ea7-8758-f7ff2b232c2a" />
  <img width="1903" height="373" alt="image" src="https://github.com/user-attachments/assets/8e36ae79-ea90-42cc-88b3-a85bb1eae05e" />


**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






