# AMC Winter Camp 2026 · Week 3: Electronic Components

## Task 1: Beginner Learning Handbook

> **Understand the parts. Learn how they work together. Check your understanding.**

*This is a reader-friendly Markdown version of the handbook PDF. The explanations and quiz questions are the same as in the PDF, with the layout changed to be easier to scan.*

### How to use this handbook

1. **Read** each topic in order. Focus on what the component does, what it connects to and the terms used to describe it.
2. **Try** the five *Check Yourself* questions after each topic **without looking back**.
3. **Check** your answers in the answer key at the end.

![How a multirotor drone system works: Transmitter, Receiver, Flight controller, ESCs, Brushless motors, Propellers, Battery + power and GPS / compass, joined by arrows](images/t1_system_flow.png)

*Simplified signal-and-power flow. Some real drones combine several functions on one board; wiring varies by model.*

<a id="contents"></a>

## Contents

**Part 1: The parts of a drone**

| # | Topic | | # | Topic |
|---|---|---|---|---|
| 1 | [Drone anatomy: the big picture](#t1) | | 2 | [Flight controller (FC)](#t2) |
| 3 | [Electronic speed controller (ESC)](#t3) | | 4 | [Brushless motors and KV](#t4) |
| 5 | [Propellers and thrust](#t5) | | 6 | [Frame and frame size](#t6) |
| 7 | [LiPo batteries and cell count](#t7) | | 8 | [Power distribution and BEC](#t8) |
| 9 | [RC transmitter and receiver](#t9) | | 10 | [GPS and magnetometer](#t10) |
| 11 | [Video transmitter (VTX) and FPV](#t11) | | 12 | [Servos](#t12) |
| 13 | [Connectors and wiring: XT60](#t13) | | 14 | [PID control and stabilization](#t14) |
| 15 | [ArduPilot and Mission Planner](#t15) | | 16 | [System integration and troubleshooting](#t16) |

**Part 2: Types of drones and aircraft** · [Overview](#part2) · [Quadcopter](#d1) · [Hexacopter](#d2) · [Hybrid VTOL](#d3) · [FPV](#d4)

**At the end:** [Answer key](#answers-topics) · [Answer key (drone types)](#answers-drones) · [Glossary](#glossary)

---

<a id="t1"></a>
## 1. Drone anatomy: the big picture

### What you need to know

> **A multirotor drone flies by spinning propellers that accelerate air downward.**

- The air produces an upward force called thrust.
- The battery supplies electrical energy.
- The flight controller (FC) reads pilot commands and sensor measurements.
- Electronic speed controllers (ESCs) regulate motor operation.
- Motors spin the propellers, while the frame supports and protects the parts.
- A receiver passes radio commands from the pilot's transmitter to the FC.

**Key terms:** `multirotor` `thrust` `payload` `power distribution`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What is thrust?**

- **A.** Battery capacity
- **B.** A radio channel
- **C.** A force produced by accelerating air
- **D.** Frame material

**Q2. Which part provides the structure for mounting components?**

- **A.** GPS
- **B.** Frame
- **C.** Receiver
- **D.** VTX

**Q3. Which component is the system's main electrical energy source?**

- **A.** Propeller
- **B.** Battery
- **C.** Servo horn
- **D.** Compass

**Q4. Which pair is correctly matched?**

- **A.** GPS—creates thrust
- **B.** Propeller—stores energy
- **C.** ESC—controls motor power
- **D.** Receiver—holds motors

**Q5. Why must drone components be compatible?**

- **A.** It makes the drone lighter automatically
- **B.** They exchange power, signals and mechanical loads
- **C.** They must all be the same colour
- **D.** It only affects appearance

[Back to contents](#contents)


---

<a id="t2"></a>
## 2. Flight controller (FC)

![Flight controller inputs and outputs: gyroscope/accelerometer, receiver/pilot commands and GPS/compass go in, ESC/motor outputs come out](images/t1_flight_controller.png)

### What you need to know

> **The flight controller is the onboard computer that coordinates the drone.**

- It receives commands from the receiver and measurements from sensors.
- It calculates corrections and sends motor commands to the ESCs.
- A gyroscope measures rotational rate; an accelerometer senses acceleration.
- Many controllers also connect to GPS, compass and barometer sensors.
- The FC is usually mounted securely near the centre, following the manufacturer's orientation instructions.
- It does not create thrust itself.

**Key terms:** `firmware` `IMU` `gyroscope` `accelerometer` `stabilization` `sensor fusion`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which unit combines sensor readings and pilot commands to control the aircraft?**

- **A.** XT60
- **B.** Frame
- **C.** Flight controller
- **D.** Propeller

**Q2. Why should the FC be mounted securely?**

- **A.** Vibration and movement can affect sensor readings
- **B.** It improves video resolution
- **C.** It increases battery capacity
- **D.** It changes motor KV

**Q3. What is firmware?**

- **A.** A motor winding
- **B.** Software that runs on the controller
- **C.** A connector
- **D.** A battery cell

**Q4. Which sensor measures rotational rate?**

- **A.** Gyroscope
- **B.** VTX
- **C.** GPS
- **D.** BEC

**Q5. Which statement is correct?**

- **A.** The FC stores thrust
- **B.** The FC transmits FPV video
- **C.** The FC is the frame
- **D.** The FC coordinates; ESCs drive motors

[Back to contents](#contents)


---

<a id="t3"></a>
## 3. Electronic speed controller (ESC)

### What you need to know

> **An ESC controls the speed of a brushless motor.**

- The FC sends it a control signal; the ESC switches battery power through the motor windings in a timed sequence.
- A quad may use one ESC per motor or a 4-in-1 board with four independent channels.
- The ESC's current rating must suit the motor, propeller and battery setup.
- Excess current or poor cooling can cause overheating and failure.
- Some ESCs include a BEC, but not all do.

**Key terms:** `ESC` `amperes (A)` `current rating` `4-in-1 ESC` `commutation`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What does an ESC control?**

- **A.** Video display
- **B.** Electrical power delivered to a motor
- **C.** Frame size
- **D.** GPS coordinates

**Q2. A 4-in-1 ESC usually contains:**

- **A.** Four independent ESC channels
- **B.** Four batteries
- **C.** Four cameras
- **D.** Four GPS units

**Q3. An ESC with an inadequate current rating may:**

- **A.** Change frame size
- **B.** Act as a transmitter
- **C.** Overheat or fail
- **D.** Increase GPS accuracy

**Q4. Who normally sends motor commands to the ESC?**

- **A.** Flight controller
- **B.** Propeller
- **C.** Compass
- **D.** Battery strap

**Q5. Why is ESC cooling important?**

- **A.** It changes propeller pitch
- **B.** It calibrates GPS
- **C.** It changes radio channels
- **D.** Electrical losses create heat

[Back to contents](#contents)


---

<a id="t4"></a>
## 4. Brushless motors and KV

### What you need to know

> **Multirotor drones commonly use brushless DC (BLDC) motors.**

- The ESC energizes stationary coils in sequence, creating a rotating magnetic field that turns the rotor.
- The rotor carries magnets and is connected to the propeller.
- KV is approximately the motor's no-load revolutions per minute per volt (RPM/V).
- Actual speed depends on load, voltage, ESC limits and efficiency.
- Motor, propeller, battery and ESC must be selected as a compatible set.

**Key terms:** `BLDC` `stator` `rotor` `winding` `RPM` `KV` `torque`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which part of a typical brushless motor rotates?**

- **A.** BEC
- **B.** Rotor
- **C.** Receiver
- **D.** Frame

**Q2. KV is approximately:**

- **A.** Propeller diameter
- **B.** Current in amps
- **C.** Battery capacity
- **D.** No-load RPM per volt

**Q3. Why may actual RPM differ from KV multiplied by voltage?**

- **A.** Receiver changes the KV label
- **B.** GPS blocks the motor
- **C.** Frame colour changes voltage
- **D.** Propeller load and electrical limits affect speed

**Q4. Which unit performs electronic switching for a brushless motor?**

- **A.** Servo horn
- **B.** GPS
- **C.** ESC
- **D.** Frame

**Q5. Before selecting a motor, check:**

- **A.** Only its brand logo
- **B.** The number of stickers
- **C.** Only its colour
- **D.** Recommended propeller, voltage and ESC compatibility

[Back to contents](#contents)


---

<a id="t5"></a>
## 5. Propellers and thrust

### What you need to know

> **A propeller has shaped blades that accelerate air as they rotate, producing thrust.**

- Diameter, pitch, blade count and rotational speed affect thrust, efficiency, noise and current draw.
- Propellers are designed for particular rotation directions.
- On many quadcopters, two motors rotate clockwise and two counter-clockwise to balance reaction torque.
- The propeller must match its motor's direction and be installed as the design specifies.
- Damaged or unsuitable propellers can cause vibration and poor performance.

**Key terms:** `thrust` `diameter` `pitch` `CW` `CCW` `airfoil`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What does propeller pitch broadly describe?**

- **A.** Frame diagonal
- **B.** Battery voltage
- **C.** Radio range
- **D.** The theoretical advance per revolution

**Q2. Why must propeller direction match motor direction?**

- **A.** It changes GPS position
- **B.** It sets cell count
- **C.** Blade shape is designed for a particular rotation
- **D.** It controls video frequency

**Q3. What can an oversized propeller do to a motor system?**

- **A.** Improve compass calibration
- **B.** Reduce frame diagonal
- **C.** Increase load and current demand
- **D.** Change receiver protocol

**Q4. Thrust is:**

- **A.** A force produced by accelerating air
- **B.** Radio frequency
- **C.** A frame material
- **D.** Battery capacity

**Q5. Why replace a damaged propeller?**

- **A.** It may cause vibration and unreliable thrust
- **B.** It improves GPS
- **C.** It changes motor KV
- **D.** It increases radio range

[Back to contents](#contents)


---

<a id="t6"></a>
## 6. Frame and frame size

![Quadcopter top view: four motors M1 to M4 on four arms around the flight controller](images/t1_quad_top_view.png)

### What you need to know

> **The frame is the structural skeleton.**

- It holds the FC, motors, ESC, battery and other equipment.
- It should be strong and stiff enough for expected loads without being unnecessarily heavy.
- Carbon-fibre composite, plastic and aluminium are common materials.
- A frame size may be described by the diagonal distance between opposite motor centres.
- A 450-size frame is commonly around 450 mm by this convention; it is not the length of one arm.

**Key terms:** `arm` `motor mount` `diagonal` `centre-to-centre` `payload`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. The frame mainly:**

- **A.** Transmits video
- **B.** Calculates heading
- **C.** Regulates voltage
- **D.** Supports and mounts components

**Q2. A diagonal motor-to-motor measurement is taken:**

- **A.** Around the battery
- **B.** Across one propeller blade
- **C.** From GPS to connector
- **D.** Between opposite motor centres

**Q3. Why does frame stiffness matter?**

- **A.** It replaces ESCs
- **B.** Flex can affect alignment and vibration
- **C.** It sets radio language
- **D.** It changes cell count

**Q4. Payload means:**

- **A.** Motor winding
- **B.** Compass setting
- **C.** Video frequency
- **D.** An item carried by the drone

**Q5. What should be checked when choosing a frame?**

- **A.** Motor spacing and propeller clearance
- **B.** Sticker count
- **C.** Phone model
- **D.** Only colour

[Back to contents](#contents)


---

<a id="t7"></a>
## 7. LiPo batteries and cell count

### What you need to know

> **Lithium-polymer (LiPo) batteries can supply high current for their mass.**

- A typical cell has about 3.7 V nominal voltage and about 4.2 V when fully charged.
- In a 4S pack, four cells are connected in series, so their voltages add: about 14.8 V nominal.
- Capacity is measured in mAh or Ah.

> [!WARNING]
> **Safety first.** Use only the correct charger and follow manufacturer and supervisor safety rules. Never use or charge a visibly damaged pack.

**Key terms:** `LiPo` `cell` `series (S)` `capacity` `mAh` `nominal voltage` `balance charging`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. In a 3S pack, 3 means:**

- **A.** Three amp-hours
- **B.** Three cells in series
- **C.** Three motors
- **D.** Three propeller blades

**Q2. Approximate nominal voltage of a 4S LiPo?**

- **A.** 24 V
- **B.** 3.7 V
- **C.** 4.2 V
- **D.** 14.8 V

**Q3. Battery capacity is commonly measured in:**

- **A.** mAh or Ah
- **B.** RPM
- **C.** KV
- **D.** Degrees

**Q4. Balance charging helps:**

- **A.** Keep individual cell voltages balanced
- **B.** Set motor rotation
- **C.** Increase frame size
- **D.** Calibrate GPS

**Q5. What should you do with a visibly damaged LiPo?**

- **A.** Puncture it
- **B.** Charge it unattended
- **C.** Short its terminals
- **D.** Stop using it and follow approved safety procedures

[Back to contents](#contents)


---

<a id="t8"></a>
## 8. Power distribution and BEC

### What you need to know

> **Battery energy must reach the ESCs and low-voltage electronics.**

- A power distribution board (PDB) routes electrical power to different parts.
- A power module may measure voltage and current for the FC.
- A BEC (battery eliminator circuit) is a regulator that converts battery voltage to a lower, stable voltage suitable for a receiver or servo.
- Its output voltage and current capability must match the devices.
- A BEC is not the battery.

**Key terms:** `PDB` `power module` `BEC` `regulator` `input/output voltage` `current`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What is a BEC used for?**

- **A.** Storing flight logs
- **B.** Supplying regulated lower voltage to electronics
- **C.** Generating GPS coordinates
- **D.** Spinning propellers directly

**Q2. Which BEC specification is important?**

- **A.** Correct output voltage and sufficient current
- **B.** Propeller pitch only
- **C.** Motor KV only
- **D.** Frame diagonal only

**Q3. A PDB mainly:**

- **A.** Receives pilot commands
- **B.** Creates thrust
- **C.** Measures heading
- **D.** Routes battery power

**Q4. Why plan high-current wiring carefully?**

- **A.** It changes FC colour
- **B.** Resistance can cause voltage drop and heat
- **C.** It changes motor poles
- **D.** It improves satellite visibility

**Q5. Current is measured in:**

- **A.** Ohms
- **B.** RPM
- **C.** Volts
- **D.** Amperes

[Back to contents](#contents)


---

<a id="t9"></a>
## 9. RC transmitter and receiver

### What you need to know

> **The RC transmitter is the handheld unit used by the pilot.**

- Its sticks and switches create commands.
- The receiver is mounted on the aircraft and listens for the transmitter's radio signal.
- It passes decoded channel information to the FC.
- The FC interprets commands such as roll, pitch, yaw and throttle.
- The transmitter and receiver must use compatible radio systems and be paired (bound).
- A failsafe defines a response if the radio link is lost.

**Key terms:** `transmitter` `receiver` `channel` `bind` `radio link` `failsafe`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which device is held by the pilot?**

- **A.** ESC
- **B.** Flight controller
- **C.** Power module
- **D.** Transmitter

**Q2. The receiver mainly:**

- **A.** Generates thrust
- **B.** Supports motor arms
- **C.** Receives radio commands and passes them onward
- **D.** Measures capacity

**Q3. Binding usually means:**

- **A.** Attaching propellers
- **B.** Pairing transmitter and receiver
- **C.** Calibrating compass
- **D.** Charging LiPo

**Q4. A failsafe defines:**

- **A.** Battery chemistry
- **B.** A safe response to loss of control link
- **C.** Frame weight
- **D.** Motor KV

**Q5. Common multirotor control axes are:**

- **A.** CW, CCW and pitch
- **B.** Voltage, current and capacity
- **C.** Roll, pitch and yaw
- **D.** North, south and altitude

[Back to contents](#contents)


---

<a id="t10"></a>
## 10. GPS and magnetometer

### What you need to know

> **A GPS/GNSS receiver estimates position and speed using navigation satellites.**

- With suitable autopilot setup it can support position hold, navigation and return-to-launch.
- GPS does not directly tell the drone its nose direction while stationary.
- A magnetometer measures the local magnetic field and helps estimate heading relative to Earth's magnetic field.
- Motors, current-carrying wires and metal can disturb compass readings.
- Correct placement and calibration matter.

**Key terms:** `GPS` `GNSS` `heading` `magnetometer` `compass calibration` `RTL`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which sensor estimates satellite-based position?**

- **A.** ESC
- **B.** BEC
- **C.** Magnetometer
- **D.** GPS/GNSS

**Q2. A magnetometer helps determine:**

- **A.** Battery capacity
- **B.** Propeller diameter
- **C.** Heading relative to Earth's magnetic field
- **D.** Motor current rating

**Q3. What can disturb a compass?**

- **A.** Propeller lift
- **B.** Four frame arms
- **C.** Receiver channels
- **D.** Magnetic materials and electrical currents nearby

**Q4. RTL commonly means:**

- **A.** Radio Transmission Link
- **B.** Rotate Thrust Left
- **C.** Regulated Throttle Level
- **D.** Return to Launch

**Q5. GPS alone does not directly tell the drone:**

- **A.** Its position estimate
- **B.** Its nose direction while stationary
- **C.** Its speed estimate
- **D.** Satellite navigation data

[Back to contents](#contents)


---

<a id="t11"></a>
## 11. Video transmitter (VTX) and FPV

### What you need to know

> **A video transmitter sends the camera's video signal from the drone to compatible receiving equipment, such as a screen or FPV goggles.**

- FPV means first-person view.
- The camera captures the scene, the VTX transmits it, and the ground receiver displays it.
- VTX systems use specified bands and channels and must follow local radio rules.
- A VTX is different from an RC receiver: one carries video, the other receives pilot-control information.

**Key terms:** `VTX` `FPV` `camera` `video receiver` `channel` `antenna`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. VTX stands for:**

- **A.** Variable thrust axis
- **B.** Video transmitter
- **C.** Visual tracking X-sensor
- **D.** Voltage transfer exchange

**Q2. Pilot stick commands are primarily carried by:**

- **A.** Camera lens
- **B.** VTX
- **C.** GPS antenna
- **D.** RC control link

**Q3. FPV goggles display:**

- **A.** ESC current rating
- **B.** Live camera view
- **C.** Motor KV
- **D.** Battery voltage regulation

**Q4. Why use the correct VTX antenna?**

- **A.** It changes camera focus
- **B.** It calibrates accelerometers
- **C.** The radio system is designed for a specified antenna
- **D.** It charges batteries

**Q5. Which video path is correct?**

- **A.** Camera  VTX  video receiver/display
- **B.** BEC  frame  satellite
- **C.** GPS  propeller  transmitter
- **D.** ESC  compass  camera

[Back to contents](#contents)


---

<a id="t12"></a>
## 12. Servos

### What you need to know

> **A servo is an actuator that moves to a commanded position.**

- A typical hobby servo contains a small motor, gears, a position sensor and control electronics.
- It is used to move a mechanism to an angle—for example, a fixed-wing aircraft control surface or a camera mechanism.
- A servo differs from a propulsion motor, which is generally controlled for continuous rotation and thrust.
- Check the servo's voltage and current requirements.

**Key terms:** `actuator` `servo horn` `position feedback` `torque`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. A positional servo is designed to:**

- **A.** Receive satellites
- **B.** Move to a commanded position
- **C.** Transmit FPV video
- **D.** Generate main drone thrust

**Q2. The servo horn is:**

- **A.** The arm attached to the servo output shaft
- **B.** ESC heat sink
- **C.** GPS antenna
- **D.** Battery terminal

**Q3. Why check servo supply requirements?**

- **A.** It changes compass heading
- **B.** It determines radio protocol
- **C.** Voltage and current must suit the servo
- **D.** It sets frame diagonal

**Q4. A servo may be used for:**

- **A.** Spinning a multirotor propeller as its main motor
- **B.** Receiving satellites
- **C.** Moving a fixed-wing control surface
- **D.** Measuring cell voltage

**Q5. A positional servo differs from a typical propulsion motor because it:**

- **A.** Uses feedback to move toward a target position
- **B.** Always creates more thrust
- **C.** Is part of the frame
- **D.** Contains a LiPo pack

[Back to contents](#contents)


---

<a id="t13"></a>
## 13. Connectors and wiring: XT60

### What you need to know

> **An XT60 is a two-pole connector commonly used for DC power connections in hobby aircraft.**

- It has positive and negative contacts, so polarity must be correct.
- Wire length, wire thickness (gauge), connector quality and solder joints affect resistance and heating.
- Resistance can cause voltage drop and heat when current flows.
- Use suitable wire and sound connections.

> [!WARNING]
> **Safety first.** Never allow positive and negative conductors to touch; a battery short circuit is dangerous.

**Key terms:** `XT60` `polarity` `positive` `negative` `wire gauge` `resistance` `voltage drop`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. An XT60 is mainly used for:**

- **A.** Motor mounting
- **B.** Video display
- **C.** A DC power connection
- **D.** GPS data only

**Q2. What must be checked before connecting a battery?**

- **A.** Frame brand
- **B.** Propeller colour
- **C.** Polarity and connector condition
- **D.** Map zoom

**Q3. Why can long, thin high-current wires be undesirable?**

- **A.** They calibrate compass
- **B.** They always improve delivery
- **C.** They increase cell count
- **D.** More resistance can cause voltage drop and heating

**Q4. Resistance is measured in:**

- **A.** Amperes
- **B.** Hertz
- **C.** Volts
- **D.** Ohms

**Q5. A good solder joint should be:**

- **A.** Loose
- **B.** Reverse polarity
- **C.** Secure and electrically sound
- **D.** Dirty

[Back to contents](#contents)


---

<a id="t14"></a>
## 14. PID control and stabilization

### What you need to know

> **PID stands for proportional, integral and derivative.**

- A flight controller compares a desired value (setpoint) with a measured value.
- The difference is called error.
- The P term responds to present error; I responds to accumulated error over time; D responds to how quickly error changes.
- Together, they help the drone follow commands and resist disturbances.
- Poor tuning can cause oscillation or sluggish response.

> [!WARNING]
> **Safety first.** Beginners should use approved defaults and supervised procedures rather than changing settings randomly.

**Key terms:** `feedback` `setpoint` `measured value` `error` `P` `I` `D` `oscillation`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Control error is generally:**

- **A.** Voltage times current
- **B.** Target minus measured value
- **C.** Frame size minus pitch
- **D.** RPM divided by KV

**Q2. Which term responds to present error?**

- **A.** Proportional
- **B.** GPS
- **C.** Derivative
- **D.** Integral

**Q3. Which term considers accumulated error?**

- **A.** Integral
- **B.** Proportional
- **C.** Derivative
- **D.** BEC

**Q4. Which term responds to rate of change of error?**

- **A.** VTX
- **B.** Derivative
- **C.** Integral
- **D.** Proportional

**Q5. Repeated back-and-forth wobbling is:**

- **A.** Oscillation
- **B.** Binding
- **C.** Balancing
- **D.** Telemetry

[Back to contents](#contents)


---

<a id="t15"></a>
## 15. ArduPilot and Mission Planner

### What you need to know

> **ArduPilot is open-source autopilot software for vehicle types including multirotors, planes and rovers.**

- It runs on compatible autopilot hardware.
- Mission Planner is a ground-control application commonly used with ArduPilot to configure and monitor vehicles, inspect telemetry, plan missions and perform supported setup tasks.
- The ground-control station is software on a computer; it is not the flight controller itself.
- Correct hardware, vehicle type and documentation are important.

**Key terms:** `autopilot firmware` `GCS` `telemetry` `parameter` `mission`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Mission Planner is commonly used to:**

- **A.** Configure and monitor an ArduPilot vehicle
- **B.** Replace FC hardware
- **C.** Charge LiPo cells
- **D.** Generate thrust

**Q2. Telemetry is:**

- **A.** Frame material
- **B.** Battery connector
- **C.** Data exchanged between vehicle and ground station
- **D.** A propeller type

**Q3. Which statement is correct?**

- **A.** Both are propellers
- **B.** ArduPilot is a battery
- **C.** ArduPilot is autopilot software; Mission Planner is a GCS application
- **D.** Mission Planner is a motor

**Q4. Why select the correct vehicle type in setup?**

- **A.** It changes battery chemistry
- **B.** The autopilot needs the correct vehicle configuration
- **C.** It sets map colour
- **D.** It increases radio frequency

**Q5. A ground-control station is:**

- **A.** A power plug
- **B.** A motor on an arm
- **C.** A computer application communicating with the vehicle
- **D.** A sensor in a propeller

[Back to contents](#contents)


---

<a id="t16"></a>
## 16. System integration and troubleshooting

### What you need to know

> **All components must work together.**

- The FC must know the motor layout; ESC outputs must correspond to the intended motors; motor rotation and propeller orientation must match the design; the battery and power system must support the load; and sensors need suitable placement.
- Troubleshoot systematically: identify the symptom, inspect safely, consult documentation and change one suspected cause at a time.
- Unexpected flight behaviour can have several possible causes, so never assume one cause without checks.

> [!WARNING]
> **Safety first.** Remove propellers for appropriate bench configuration work and follow supervised pre-flight procedures.

**Key terms:** `compatibility` `motor order` `rotation direction` `fault isolation` `pre-flight check`

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Why does motor order matter to an FC?**

- **A.** It sets propeller colour
- **B.** It must map each output to the correct physical motor
- **C.** It changes VTX channel
- **D.** It determines battery brand

**Q2. An incorrectly matched propeller and motor direction may cause:**

- **A.** Receiver-to-transmitter conversion
- **B.** A 4S battery
- **C.** Incorrect or inefficient thrust
- **D.** Automatic GPS correction

**Q3. A good troubleshooting habit is to:**

- **A.** Change one suspected cause at a time and record results
- **B.** Ignore wiring diagrams
- **C.** Change every setting at once
- **D.** Test near people

**Q4. A conventional six-motor setup normally needs how many independently controlled ESC channels?**

- **A.** Six
- **B.** One
- **C.** Four
- **D.** Two

**Q5. Why remove propellers for many bench checks?**

- **A.** To change motor KV
- **B.** To improve GPS reception
- **C.** To reduce risk of accidental thrust
- **D.** To charge receiver

[Back to contents](#contents)


---

<a id="part2"></a>

# Part 2: Types of drones and aircraft

> **There is more than one way to classify a drone.** One classification describes its physical flying layout (multirotor, fixed-wing, helicopter or hybrid VTOL). Another describes how it is used or piloted (FPV racing, photography, mapping, inspection, and so on).

> [!NOTE]
> These labels can overlap: an FPV drone can also be a quadcopter, and a mapping drone can be a fixed-wing aircraft.

![Common drone / aircraft configurations (simplified): tricopter, quadcopter, hexacopter, octocopter, fixed-wing aircraft and hybrid VTOL](images/t1_drone_types.png)

*The diagrams are simplified top/side layout symbols, not construction drawings.*

### Tricopter

A tricopter has three motor-and-propeller units, usually arranged around a three-arm frame.

- Many tricopter designs use a tilting mechanism at the rear motor to help control yaw.
- The layout can be mechanically more specialised than a basic quadcopter.
- Tricopters are less common in beginner drone kits than quadcopters, but they are useful for understanding that multirotors do not all have four motors.

### Octocopter

An octocopter has eight motors and propellers.

- It is often selected for applications that need substantial lifting capacity or a platform designed with additional motor redundancy, such as some professional camera or industrial systems.
- It is usually larger, heavier and more complex than a quadcopter.
- The extra motors and ESC channels also increase cost and power-system requirements.

[Back to contents](#contents)

---

<a id="d1"></a>
## Quadcopter

### What you need to know

> **A quadcopter has four motors, commonly placed at the ends of four arms.**

- It is one of the most familiar multirotor layouts.
- The flight controller coordinates the four motor speeds to control movement and stability.
- Many educational, photography and FPV aircraft use this layout because it offers a practical balance of simplicity, control and parts availability.
- A quadcopter is a type of multirotor, not a separate category from multirotors.

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. How many motors does a quadcopter have?**

- **A.** Three
- **B.** Six
- **C.** Four
- **D.** Eight

**Q2. A quadcopter is best described as:**

- **A.** A fixed-wing aircraft
- **B.** A type of multirotor
- **C.** A single-rotor helicopter
- **D.** An airship

**Q3. What does the flight controller coordinate?**

- **A.** The four motor commands and sensor-based stabilization
- **B.** Only the battery charging
- **C.** Only the camera zoom
- **D.** The colour of the frame

**Q4. Which layout is common in beginner drone education?**

- **A.** Hot-air balloon
- **B.** Airship
- **C.** Eight-wing glider
- **D.** Quadcopter

**Q5. The word “quad” refers to:**

- **A.** Four
- **B.** Two
- **C.** Six
- **D.** Three

[Back to contents](#contents)


---

<a id="d2"></a>
## Hexacopter

### What you need to know

> **A hexacopter has six motors and six propellers, often arranged around a six-arm frame.**

- The extra motors can provide more total lifting capability and, in some designs, additional redundancy compared with a similar quadcopter.
- However, more motors also mean more components, wiring, weight and system complexity.
- A hexacopter's flight controller and ESC arrangement must support six independently controlled motors.
- Six motors do not automatically guarantee that it can keep flying after a failure; that depends on the design and control system.

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. How many motors does a hexacopter have?**

- **A.** Three
- **B.** Eight
- **C.** Four
- **D.** Six

**Q2. What is one possible advantage of a hexacopter design?**

- **A.** It never needs a battery
- **B.** It needs no ESCs
- **C.** More available lift capacity in a suitably designed aircraft
- **D.** It cannot experience motor failure

**Q3. What is a likely trade-off of adding more motors?**

- **A.** No power consumption
- **B.** No need for a flight controller
- **C.** More weight, wiring and complexity
- **D.** Lower component count

**Q4. A conventional hexacopter needs how many independently controlled motor outputs?**

- **A.** Two
- **B.** Six
- **C.** Four
- **D.** One

**Q5. Does having six motors guarantee safe continued flight after one motor fails?**

- **A.** Yes, in every hexacopter
- **B.** No; it depends on design and control capability
- **C.** Only if it has FPV goggles
- **D.** Yes, without a flight controller

[Back to contents](#contents)


---

<a id="d3"></a>
## Hybrid VTOL drones

### What you need to know

> **VTOL means vertical take-off and landing.**

- A hybrid VTOL aircraft combines vertical-lift capability with fixed-wing flight.
- Some designs use separate vertical lift motors and a forward-thrust motor; others tilt their motors or wings.
- They can take off and land vertically, then use wings for efficient forward flight.
- This combination can be useful where a runway is unavailable but a large survey area must be covered.
- The design and transition between flight modes are more complex than a basic multirotor.

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. VTOL stands for:**

- **A.** Vertical transmission operating link
- **B.** Variable thrust output level
- **C.** Visual tracking of location
- **D.** Vertical take-off and landing

**Q2. A hybrid VTOL combines:**

- **A.** A balloon and a submarine
- **B.** A glider with no control system
- **C.** Only a camera and a battery
- **D.** Vertical lift with fixed-wing forward flight

**Q3. Why can hybrid VTOL be useful?**

- **A.** It can take off vertically and then cruise using wings
- **B.** It is always simpler than a quad
- **C.** It can fly without control surfaces or motors
- **D.** It never needs energy

**Q4. What is one challenge of hybrid VTOL designs?**

- **A.** Managing the transition between vertical and forward flight
- **B.** Having no wings
- **C.** Having no way to lift off
- **D.** Not being able to carry sensors

**Q5. Which statement is correct?**

- **A.** Fixed-wing aircraft always hover
- **B.** Hybrid VTOL designs combine features of multirotors and fixed-wing aircraft
- **C.** VTOL means video transmitter only
- **D.** Every quadcopter is a hybrid VTOL

[Back to contents](#contents)


---

<a id="d4"></a>
## FPV drones: what FPV actually means

### What you need to know

> **FPV means first-person view.**

- A camera on the aircraft sends live video through a video transmitter (VTX) to a compatible receiver and screen or goggles.
- The pilot sees a view from the aircraft rather than looking only from the ground.
- FPV describes the viewing and piloting system, not the number of motors or the aircraft's basic shape.
- Many FPV drones are quadcopters, but FPV equipment can also be fitted to other aircraft.
- The RC control link and video link are separate systems, even when both are used during the same flight.

### Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. FPV stands for:**

- **A.** Flight power voltage
- **B.** Forward pitch variation
- **C.** First-person view
- **D.** Fixed propeller vehicle

**Q2. FPV describes mainly:**

- **A.** The battery cell count
- **B.** The pilot's live camera-view system
- **C.** The frame material
- **D.** The number of motors

**Q3. Which component sends the aircraft camera feed?**

- **A.** VTX
- **B.** BEC
- **C.** Compass
- **D.** ESC

**Q4. Can an FPV drone also be a quadcopter?**

- **A.** Yes; the terms describe different aspects
- **B.** Only if it has fixed wings
- **C.** Only if it has eight motors
- **D.** No, FPV drones cannot have four motors

**Q5. Which statement distinguishes RC and video links?**

- **A.** VTX controls motor current directly
- **B.** The receiver creates the camera image
- **C.** Both always carry only battery power
- **D.** RC carries control commands; the video link carries camera images

[Back to contents](#contents)


---

<a id="answers-topics"></a>

## Answer key

> *Check your answers only after attempting all five questions in a topic.*

| Topic | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Drone anatomy: the big picture | C | B | B | C | B |
| 2. Flight controller (FC) | C | A | B | A | D |
| 3. Electronic speed controller (ESC) | B | A | C | A | D |
| 4. Brushless motors and KV | B | D | D | C | D |
| 5. Propellers and thrust | D | C | C | A | A |
| 6. Frame and frame size | D | D | B | D | A |
| 7. LiPo batteries and cell count | B | D | A | A | D |
| 8. Power distribution and BEC | B | A | D | B | D |
| 9. RC transmitter and receiver | D | C | B | B | C |
| 10. GPS and magnetometer | D | C | D | D | B |
| 11. Video transmitter (VTX) and FPV | B | D | B | C | A |
| 12. Servos | B | A | C | C | A |
| 13. Connectors and wiring: XT60 | C | C | D | D | C |
| 14. PID control and stabilization | B | A | A | B | A |
| 15. ArduPilot and Mission Planner | A | C | C | B | C |
| 16. System integration and troubleshooting | B | C | A | A | C |

<a id="answers-drones"></a>

## Answer key: Drone types

> *Answers for the additional drone-types practice section.*

| Topic | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Quadcopter | C | B | A | D | A |
| 2. Hexacopter | D | C | C | B | B |
| 3. Hybrid VTOL drones | D | D | A | A | B |
| 4. FPV drones: what FPV actually means | C | B | A | A | D |

[Back to contents](#contents)

---

<a id="glossary"></a>

## Quick glossary

| Term | Meaning |
|---|---|
| **BEC** | Battery eliminator circuit; regulated lower-voltage supply. |
| **BLDC** | Brushless DC motor. |
| **CW / CCW** | Clockwise / counter-clockwise. |
| **ESC** | Electronic speed controller. |
| **FC** | Flight controller. |
| **FPV** | First-person view. |
| **GNSS** | Global Navigation Satellite System. |
| **GPS** | Global Positioning System. |
| **IMU** | Inertial measurement unit; commonly includes gyroscope and accelerometer. |
| **KV** | Approximate no-load motor RPM per volt. |
| **LiPo** | Lithium-polymer battery. |
| **Magnetometer** | Sensor measuring magnetic field; helps estimate heading. |
| **PDB** | Power distribution board. |
| **PID** | Proportional–integral–derivative feedback control. |
| **RPM** | Revolutions per minute. |
| **RTL** | Return to Launch. |
| **VTX** | Video transmitter. |

[Back to contents](#contents)

---
