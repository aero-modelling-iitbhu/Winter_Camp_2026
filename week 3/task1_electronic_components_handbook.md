# 🚁 AMC Winter Camp 2026 · Week 3: Electronic Components

## 🎯 Task 1: Beginner Learning Handbook

> **Understand the parts. Learn how they work together. Check your understanding.**

*This is a reader-friendly Markdown version of the handbook PDF. The explanations and quiz questions are the same as in the PDF, with the layout changed to be easier to scan.*

### 🧭 How to use this handbook

1. 📖 **Read** each topic in order. Focus on what the component does, what it connects to and the terms used to describe it.
2. ✍️ **Try** the five *Check Yourself* questions after each topic **without looking back**.
3. ✅ **Check** your answers in the answer key at the end.
4. 📝 **Fill in** the scoreboard so you can see which topics to read again.

![How a multirotor drone system works: Transmitter, Receiver, Flight controller, ESCs, Brushless motors, Propellers, Battery + power and GPS / compass, joined by arrows](images/t1_system_flow.png)

*Simplified signal-and-power flow. Some real drones combine several functions on one board; wiring varies by model.*

<a id="contents"></a>

## 🗂️ Contents

**Part 1: The parts of a drone**

| # | Topic | | # | Topic |
|---|---|---|---|---|
| 1 | [🚁 Drone anatomy: the big picture](#t1) | | 2 | [🧠 Flight controller (FC)](#t2) |
| 3 | [⚡ Electronic speed controller (ESC)](#t3) | | 4 | [🌀 Brushless motors and KV](#t4) |
| 5 | [💨 Propellers and thrust](#t5) | | 6 | [🏗️ Frame and frame size](#t6) |
| 7 | [🔋 LiPo batteries and cell count](#t7) | | 8 | [🔌 Power distribution and BEC](#t8) |
| 9 | [📡 RC transmitter and receiver](#t9) | | 10 | [🛰️ GPS and magnetometer](#t10) |
| 11 | [📹 Video transmitter (VTX) and FPV](#t11) | | 12 | [🦾 Servos](#t12) |
| 13 | [🔗 Connectors and wiring: XT60](#t13) | | 14 | [🎛️ PID control and stabilization](#t14) |
| 15 | [🗺️ ArduPilot and Mission Planner](#t15) | | 16 | [🛠️ System integration and troubleshooting](#t16) |

**Part 2: Types of drones and aircraft** · [🚁 Overview](#part2) · [4️⃣ Quadcopter](#d1) · [6️⃣ Hexacopter](#d2) · [🛫 Hybrid VTOL](#d3) · [🥽 FPV](#d4)

**At the end:** [✅ Answer key](#answers-topics) · [✅ Answer key (drone types)](#answers-drones) · [📚 Glossary](#glossary) · [📝 Scoreboard](#scoreboard)

---

<a id="t1"></a>
## 🚁 1. Drone anatomy: the big picture

### 📖 What you need to know

> **A multirotor drone flies by spinning propellers that accelerate air downward.**

- The air produces an upward force called thrust.
- The battery supplies electrical energy.
- The flight controller (FC) reads pilot commands and sensor measurements.
- Electronic speed controllers (ESCs) regulate motor operation.
- Motors spin the propellers, while the frame supports and protects the parts.
- A receiver passes radio commands from the pilot's transmitter to the FC.

🔑 **Key terms:** `multirotor` `thrust` `payload` `power distribution`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What is thrust?**

- **A.** A force produced by accelerating air
- **B.** Battery capacity
- **C.** A radio channel
- **D.** Frame material

**Q2. Which part provides the structure for mounting components?**

- **A.** Frame
- **B.** Receiver
- **C.** VTX
- **D.** GPS

**Q3. Which component is the system's main electrical energy source?**

- **A.** Battery
- **B.** Propeller
- **C.** Compass
- **D.** Servo horn

**Q4. Which pair is correctly matched?**

- **A.** ESC—controls motor power
- **B.** GPS—creates thrust
- **C.** Receiver—holds motors
- **D.** Propeller—stores energy

**Q5. Why must drone components be compatible?**

- **A.** They exchange power, signals and mechanical loads
- **B.** They must all be the same colour
- **C.** It only affects appearance
- **D.** It makes the drone lighter automatically

[⬆️ Back to contents](#contents)


---

<a id="t2"></a>
## 🧠 2. Flight controller (FC)

![Flight controller inputs and outputs: gyroscope/accelerometer, receiver/pilot commands and GPS/compass go in, ESC/motor outputs come out](images/t1_flight_controller.png)

### 📖 What you need to know

> **The flight controller is the onboard computer that coordinates the drone.**

- It receives commands from the receiver and measurements from sensors.
- It calculates corrections and sends motor commands to the ESCs.
- A gyroscope measures rotational rate; an accelerometer senses acceleration.
- Many controllers also connect to GPS, compass and barometer sensors.
- The FC is usually mounted securely near the centre, following the manufacturer's orientation instructions.
- It does not create thrust itself.

🔑 **Key terms:** `firmware` `IMU` `gyroscope` `accelerometer` `stabilization` `sensor fusion`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which unit combines sensor readings and pilot commands to control the aircraft?**

- **A.** Flight controller
- **B.** XT60
- **C.** Propeller
- **D.** Frame

**Q2. Why should the FC be mounted securely?**

- **A.** Vibration and movement can affect sensor readings
- **B.** It increases battery capacity
- **C.** It changes motor KV
- **D.** It improves video resolution

**Q3. What is firmware?**

- **A.** Software that runs on the controller
- **B.** A motor winding
- **C.** A battery cell
- **D.** A connector

**Q4. Which sensor measures rotational rate?**

- **A.** Gyroscope
- **B.** GPS
- **C.** BEC
- **D.** VTX

**Q5. Which statement is correct?**

- **A.** The FC coordinates; ESCs drive motors
- **B.** The FC stores thrust
- **C.** The FC is the frame
- **D.** The FC transmits FPV video

[⬆️ Back to contents](#contents)


---

<a id="t3"></a>
## ⚡ 3. Electronic speed controller (ESC)

### 📖 What you need to know

> **An ESC controls the speed of a brushless motor.**

- The FC sends it a control signal; the ESC switches battery power through the motor windings in a timed sequence.
- A quad may use one ESC per motor or a 4-in-1 board with four independent channels.
- The ESC's current rating must suit the motor, propeller and battery setup.
- Excess current or poor cooling can cause overheating and failure.
- Some ESCs include a BEC, but not all do.

🔑 **Key terms:** `ESC` `amperes (A)` `current rating` `4-in-1 ESC` `commutation`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What does an ESC control?**

- **A.** Electrical power delivered to a motor
- **B.** GPS coordinates
- **C.** Frame size
- **D.** Video display

**Q2. A 4-in-1 ESC usually contains:**

- **A.** Four independent ESC channels
- **B.** Four batteries
- **C.** Four GPS units
- **D.** Four cameras

**Q3. An ESC with an inadequate current rating may:**

- **A.** Overheat or fail
- **B.** Increase GPS accuracy
- **C.** Change frame size
- **D.** Act as a transmitter

**Q4. Who normally sends motor commands to the ESC?**

- **A.** Flight controller
- **B.** Propeller
- **C.** Compass
- **D.** Battery strap

**Q5. Why is ESC cooling important?**

- **A.** Electrical losses create heat
- **B.** It changes radio channels
- **C.** It calibrates GPS
- **D.** It changes propeller pitch

[⬆️ Back to contents](#contents)


---

<a id="t4"></a>
## 🌀 4. Brushless motors and KV

### 📖 What you need to know

> **Multirotor drones commonly use brushless DC (BLDC) motors.**

- The ESC energizes stationary coils in sequence, creating a rotating magnetic field that turns the rotor.
- The rotor carries magnets and is connected to the propeller.
- KV is approximately the motor's no-load revolutions per minute per volt (RPM/V).
- Actual speed depends on load, voltage, ESC limits and efficiency.
- Motor, propeller, battery and ESC must be selected as a compatible set.

🔑 **Key terms:** `BLDC` `stator` `rotor` `winding` `RPM` `KV` `torque`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which part of a typical brushless motor rotates?**

- **A.** Rotor
- **B.** Frame
- **C.** BEC
- **D.** Receiver

**Q2. KV is approximately:**

- **A.** No-load RPM per volt
- **B.** Battery capacity
- **C.** Current in amps
- **D.** Propeller diameter

**Q3. Why may actual RPM differ from KV multiplied by voltage?**

- **A.** Propeller load and electrical limits affect speed
- **B.** GPS blocks the motor
- **C.** Receiver changes the KV label
- **D.** Frame colour changes voltage

**Q4. Which unit performs electronic switching for a brushless motor?**

- **A.** ESC
- **B.** GPS
- **C.** Servo horn
- **D.** Frame

**Q5. Before selecting a motor, check:**

- **A.** Recommended propeller, voltage and ESC compatibility
- **B.** Only its colour
- **C.** Only its brand logo
- **D.** The number of stickers

[⬆️ Back to contents](#contents)


---

<a id="t5"></a>
## 💨 5. Propellers and thrust

### 📖 What you need to know

> **A propeller has shaped blades that accelerate air as they rotate, producing thrust.**

- Diameter, pitch, blade count and rotational speed affect thrust, efficiency, noise and current draw.
- Propellers are designed for particular rotation directions.
- On many quadcopters, two motors rotate clockwise and two counter-clockwise to balance reaction torque.
- The propeller must match its motor's direction and be installed as the design specifies.
- Damaged or unsuitable propellers can cause vibration and poor performance.

🔑 **Key terms:** `thrust` `diameter` `pitch` `CW` `CCW` `airfoil`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What does propeller pitch broadly describe?**

- **A.** The theoretical advance per revolution
- **B.** Battery voltage
- **C.** Frame diagonal
- **D.** Radio range

**Q2. Why must propeller direction match motor direction?**

- **A.** Blade shape is designed for a particular rotation
- **B.** It changes GPS position
- **C.** It sets cell count
- **D.** It controls video frequency

**Q3. What can an oversized propeller do to a motor system?**

- **A.** Increase load and current demand
- **B.** Improve compass calibration
- **C.** Reduce frame diagonal
- **D.** Change receiver protocol

**Q4. Thrust is:**

- **A.** A force produced by accelerating air
- **B.** Battery capacity
- **C.** Radio frequency
- **D.** A frame material

**Q5. Why replace a damaged propeller?**

- **A.** It may cause vibration and unreliable thrust
- **B.** It improves GPS
- **C.** It increases radio range
- **D.** It changes motor KV

[⬆️ Back to contents](#contents)


---

<a id="t6"></a>
## 🏗️ 6. Frame and frame size

![Quadcopter top view: four motors M1 to M4 on four arms around the flight controller](images/t1_quad_top_view.png)

### 📖 What you need to know

> **The frame is the structural skeleton.**

- It holds the FC, motors, ESC, battery and other equipment.
- It should be strong and stiff enough for expected loads without being unnecessarily heavy.
- Carbon-fibre composite, plastic and aluminium are common materials.
- A frame size may be described by the diagonal distance between opposite motor centres.
- A 450-size frame is commonly around 450 mm by this convention; it is not the length of one arm.

🔑 **Key terms:** `arm` `motor mount` `diagonal` `centre-to-centre` `payload`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. The frame mainly:**

- **A.** Supports and mounts components
- **B.** Calculates heading
- **C.** Transmits video
- **D.** Regulates voltage

**Q2. A diagonal motor-to-motor measurement is taken:**

- **A.** Between opposite motor centres
- **B.** Across one propeller blade
- **C.** Around the battery
- **D.** From GPS to connector

**Q3. Why does frame stiffness matter?**

- **A.** Flex can affect alignment and vibration
- **B.** It sets radio language
- **C.** It changes cell count
- **D.** It replaces ESCs

**Q4. Payload means:**

- **A.** An item carried by the drone
- **B.** Motor winding
- **C.** Compass setting
- **D.** Video frequency

**Q5. What should be checked when choosing a frame?**

- **A.** Motor spacing and propeller clearance
- **B.** Only colour
- **C.** Phone model
- **D.** Sticker count

[⬆️ Back to contents](#contents)


---

<a id="t7"></a>
## 🔋 7. LiPo batteries and cell count

### 📖 What you need to know

> **Lithium-polymer (LiPo) batteries can supply high current for their mass.**

- A typical cell has about 3.7 V nominal voltage and about 4.2 V when fully charged.
- In a 4S pack, four cells are connected in series, so their voltages add: about 14.8 V nominal.
- Capacity is measured in mAh or Ah.

> [!WARNING]
> **Safety first.** Use only the correct charger and follow manufacturer and supervisor safety rules. Never use or charge a visibly damaged pack.

🔑 **Key terms:** `LiPo` `cell` `series (S)` `capacity` `mAh` `nominal voltage` `balance charging`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. In a 3S pack, 3 means:**

- **A.** Three cells in series
- **B.** Three motors
- **C.** Three amp-hours
- **D.** Three propeller blades

**Q2. Approximate nominal voltage of a 4S LiPo?**

- **A.** 14.8 V
- **B.** 4.2 V
- **C.** 3.7 V
- **D.** 24 V

**Q3. Battery capacity is commonly measured in:**

- **A.** mAh or Ah
- **B.** RPM
- **C.** KV
- **D.** Degrees

**Q4. Balance charging helps:**

- **A.** Keep individual cell voltages balanced
- **B.** Increase frame size
- **C.** Calibrate GPS
- **D.** Set motor rotation

**Q5. What should you do with a visibly damaged LiPo?**

- **A.** Stop using it and follow approved safety procedures
- **B.** Charge it unattended
- **C.** Puncture it
- **D.** Short its terminals

[⬆️ Back to contents](#contents)


---

<a id="t8"></a>
## 🔌 8. Power distribution and BEC

### 📖 What you need to know

> **Battery energy must reach the ESCs and low-voltage electronics.**

- A power distribution board (PDB) routes electrical power to different parts.
- A power module may measure voltage and current for the FC.
- A BEC (battery eliminator circuit) is a regulator that converts battery voltage to a lower, stable voltage suitable for a receiver or servo.
- Its output voltage and current capability must match the devices.
- A BEC is not the battery.

🔑 **Key terms:** `PDB` `power module` `BEC` `regulator` `input/output voltage` `current`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. What is a BEC used for?**

- **A.** Supplying regulated lower voltage to electronics
- **B.** Generating GPS coordinates
- **C.** Spinning propellers directly
- **D.** Storing flight logs

**Q2. Which BEC specification is important?**

- **A.** Correct output voltage and sufficient current
- **B.** Frame diagonal only
- **C.** Motor KV only
- **D.** Propeller pitch only

**Q3. A PDB mainly:**

- **A.** Routes battery power
- **B.** Measures heading
- **C.** Receives pilot commands
- **D.** Creates thrust

**Q4. Why plan high-current wiring carefully?**

- **A.** Resistance can cause voltage drop and heat
- **B.** It changes FC colour
- **C.** It improves satellite visibility
- **D.** It changes motor poles

**Q5. Current is measured in:**

- **A.** Amperes
- **B.** Volts
- **C.** Ohms
- **D.** RPM

[⬆️ Back to contents](#contents)


---

<a id="t9"></a>
## 📡 9. RC transmitter and receiver

### 📖 What you need to know

> **The RC transmitter is the handheld unit used by the pilot.**

- Its sticks and switches create commands.
- The receiver is mounted on the aircraft and listens for the transmitter's radio signal.
- It passes decoded channel information to the FC.
- The FC interprets commands such as roll, pitch, yaw and throttle.
- The transmitter and receiver must use compatible radio systems and be paired (bound).
- A failsafe defines a response if the radio link is lost.

🔑 **Key terms:** `transmitter` `receiver` `channel` `bind` `radio link` `failsafe`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which device is held by the pilot?**

- **A.** Transmitter
- **B.** ESC
- **C.** Flight controller
- **D.** Power module

**Q2. The receiver mainly:**

- **A.** Receives radio commands and passes them onward
- **B.** Generates thrust
- **C.** Measures capacity
- **D.** Supports motor arms

**Q3. Binding usually means:**

- **A.** Pairing transmitter and receiver
- **B.** Attaching propellers
- **C.** Charging LiPo
- **D.** Calibrating compass

**Q4. A failsafe defines:**

- **A.** A safe response to loss of control link
- **B.** Motor KV
- **C.** Frame weight
- **D.** Battery chemistry

**Q5. Common multirotor control axes are:**

- **A.** Roll, pitch and yaw
- **B.** Voltage, current and capacity
- **C.** North, south and altitude
- **D.** CW, CCW and pitch

[⬆️ Back to contents](#contents)


---

<a id="t10"></a>
## 🛰️ 10. GPS and magnetometer

### 📖 What you need to know

> **A GPS/GNSS receiver estimates position and speed using navigation satellites.**

- With suitable autopilot setup it can support position hold, navigation and return-to-launch.
- GPS does not directly tell the drone its nose direction while stationary.
- A magnetometer measures the local magnetic field and helps estimate heading relative to Earth's magnetic field.
- Motors, current-carrying wires and metal can disturb compass readings.
- Correct placement and calibration matter.

🔑 **Key terms:** `GPS` `GNSS` `heading` `magnetometer` `compass calibration` `RTL`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Which sensor estimates satellite-based position?**

- **A.** GPS/GNSS
- **B.** Magnetometer
- **C.** ESC
- **D.** BEC

**Q2. A magnetometer helps determine:**

- **A.** Heading relative to Earth's magnetic field
- **B.** Battery capacity
- **C.** Motor current rating
- **D.** Propeller diameter

**Q3. What can disturb a compass?**

- **A.** Magnetic materials and electrical currents nearby
- **B.** Four frame arms
- **C.** Receiver channels
- **D.** Propeller lift

**Q4. RTL commonly means:**

- **A.** Return to Launch
- **B.** Rotate Thrust Left
- **C.** Radio Transmission Link
- **D.** Regulated Throttle Level

**Q5. GPS alone does not directly tell the drone:**

- **A.** Its nose direction while stationary
- **B.** Its position estimate
- **C.** Its speed estimate
- **D.** Satellite navigation data

[⬆️ Back to contents](#contents)


---

<a id="t11"></a>
## 📹 11. Video transmitter (VTX) and FPV

### 📖 What you need to know

> **A video transmitter sends the camera's video signal from the drone to compatible receiving equipment, such as a screen or FPV goggles.**

- FPV means first-person view.
- The camera captures the scene, the VTX transmits it, and the ground receiver displays it.
- VTX systems use specified bands and channels and must follow local radio rules.
- A VTX is different from an RC receiver: one carries video, the other receives pilot-control information.

🔑 **Key terms:** `VTX` `FPV` `camera` `video receiver` `channel` `antenna`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. VTX stands for:**

- **A.** Video transmitter
- **B.** Voltage transfer exchange
- **C.** Variable thrust axis
- **D.** Visual tracking X-sensor

**Q2. Pilot stick commands are primarily carried by:**

- **A.** RC control link
- **B.** VTX
- **C.** Camera lens
- **D.** GPS antenna

**Q3. FPV goggles display:**

- **A.** Live camera view
- **B.** Battery voltage regulation
- **C.** ESC current rating
- **D.** Motor KV

**Q4. Why use the correct VTX antenna?**

- **A.** The radio system is designed for a specified antenna
- **B.** It calibrates accelerometers
- **C.** It charges batteries
- **D.** It changes camera focus

**Q5. Which video path is correct?**

- **A.** Camera → VTX → video receiver/display
- **B.** GPS → propeller → transmitter
- **C.** ESC → compass → camera
- **D.** BEC → frame → satellite

[⬆️ Back to contents](#contents)


---

<a id="t12"></a>
## 🦾 12. Servos

### 📖 What you need to know

> **A servo is an actuator that moves to a commanded position.**

- A typical hobby servo contains a small motor, gears, a position sensor and control electronics.
- It is used to move a mechanism to an angle—for example, a fixed-wing aircraft control surface or a camera mechanism.
- A servo differs from a propulsion motor, which is generally controlled for continuous rotation and thrust.
- Check the servo's voltage and current requirements.

🔑 **Key terms:** `actuator` `servo horn` `position feedback` `torque`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. A positional servo is designed to:**

- **A.** Move to a commanded position
- **B.** Generate main drone thrust
- **C.** Receive satellites
- **D.** Transmit FPV video

**Q2. The servo horn is:**

- **A.** The arm attached to the servo output shaft
- **B.** GPS antenna
- **C.** ESC heat sink
- **D.** Battery terminal

**Q3. Why check servo supply requirements?**

- **A.** Voltage and current must suit the servo
- **B.** It sets frame diagonal
- **C.** It changes compass heading
- **D.** It determines radio protocol

**Q4. A servo may be used for:**

- **A.** Moving a fixed-wing control surface
- **B.** Spinning a multirotor propeller as its main motor
- **C.** Measuring cell voltage
- **D.** Receiving satellites

**Q5. A positional servo differs from a typical propulsion motor because it:**

- **A.** Uses feedback to move toward a target position
- **B.** Always creates more thrust
- **C.** Contains a LiPo pack
- **D.** Is part of the frame

[⬆️ Back to contents](#contents)


---

<a id="t13"></a>
## 🔗 13. Connectors and wiring: XT60

### 📖 What you need to know

> **An XT60 is a two-pole connector commonly used for DC power connections in hobby aircraft.**

- It has positive and negative contacts, so polarity must be correct.
- Wire length, wire thickness (gauge), connector quality and solder joints affect resistance and heating.
- Resistance can cause voltage drop and heat when current flows.
- Use suitable wire and sound connections.

> [!WARNING]
> **Safety first.** Never allow positive and negative conductors to touch; a battery short circuit is dangerous.

🔑 **Key terms:** `XT60` `polarity` `positive` `negative` `wire gauge` `resistance` `voltage drop`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. An XT60 is mainly used for:**

- **A.** A DC power connection
- **B.** GPS data only
- **C.** Video display
- **D.** Motor mounting

**Q2. What must be checked before connecting a battery?**

- **A.** Polarity and connector condition
- **B.** Propeller colour
- **C.** Map zoom
- **D.** Frame brand

**Q3. Why can long, thin high-current wires be undesirable?**

- **A.** More resistance can cause voltage drop and heating
- **B.** They always improve delivery
- **C.** They increase cell count
- **D.** They calibrate compass

**Q4. Resistance is measured in:**

- **A.** Ohms
- **B.** Amperes
- **C.** Volts
- **D.** Hertz

**Q5. A good solder joint should be:**

- **A.** Secure and electrically sound
- **B.** Loose
- **C.** Dirty
- **D.** Reverse polarity

[⬆️ Back to contents](#contents)


---

<a id="t14"></a>
## 🎛️ 14. PID control and stabilization

### 📖 What you need to know

> **PID stands for proportional, integral and derivative.**

- A flight controller compares a desired value (setpoint) with a measured value.
- The difference is called error.
- The P term responds to present error; I responds to accumulated error over time; D responds to how quickly error changes.
- Together, they help the drone follow commands and resist disturbances.
- Poor tuning can cause oscillation or sluggish response.

> [!WARNING]
> **Safety first.** Beginners should use approved defaults and supervised procedures rather than changing settings randomly.

🔑 **Key terms:** `feedback` `setpoint` `measured value` `error` `P` `I` `D` `oscillation`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Control error is generally:**

- **A.** Target minus measured value
- **B.** Voltage times current
- **C.** RPM divided by KV
- **D.** Frame size minus pitch

**Q2. Which term responds to present error?**

- **A.** Proportional
- **B.** Integral
- **C.** Derivative
- **D.** GPS

**Q3. Which term considers accumulated error?**

- **A.** Integral
- **B.** Proportional
- **C.** Derivative
- **D.** BEC

**Q4. Which term responds to rate of change of error?**

- **A.** Derivative
- **B.** Integral
- **C.** Proportional
- **D.** VTX

**Q5. Repeated back-and-forth wobbling is:**

- **A.** Oscillation
- **B.** Binding
- **C.** Balancing
- **D.** Telemetry

[⬆️ Back to contents](#contents)


---

<a id="t15"></a>
## 🗺️ 15. ArduPilot and Mission Planner

### 📖 What you need to know

> **ArduPilot is open-source autopilot software for vehicle types including multirotors, planes and rovers.**

- It runs on compatible autopilot hardware.
- Mission Planner is a ground-control application commonly used with ArduPilot to configure and monitor vehicles, inspect telemetry, plan missions and perform supported setup tasks.
- The ground-control station is software on a computer; it is not the flight controller itself.
- Correct hardware, vehicle type and documentation are important.

🔑 **Key terms:** `autopilot firmware` `GCS` `telemetry` `parameter` `mission`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Mission Planner is commonly used to:**

- **A.** Configure and monitor an ArduPilot vehicle
- **B.** Generate thrust
- **C.** Replace FC hardware
- **D.** Charge LiPo cells

**Q2. Telemetry is:**

- **A.** Data exchanged between vehicle and ground station
- **B.** A propeller type
- **C.** Frame material
- **D.** Battery connector

**Q3. Which statement is correct?**

- **A.** ArduPilot is autopilot software; Mission Planner is a GCS application
- **B.** Mission Planner is a motor
- **C.** ArduPilot is a battery
- **D.** Both are propellers

**Q4. Why select the correct vehicle type in setup?**

- **A.** The autopilot needs the correct vehicle configuration
- **B.** It changes battery chemistry
- **C.** It sets map colour
- **D.** It increases radio frequency

**Q5. A ground-control station is:**

- **A.** A computer application communicating with the vehicle
- **B.** A motor on an arm
- **C.** A sensor in a propeller
- **D.** A power plug

[⬆️ Back to contents](#contents)


---

<a id="t16"></a>
## 🛠️ 16. System integration and troubleshooting

### 📖 What you need to know

> **All components must work together.**

- The FC must know the motor layout; ESC outputs must correspond to the intended motors; motor rotation and propeller orientation must match the design; the battery and power system must support the load; and sensors need suitable placement.
- Troubleshoot systematically: identify the symptom, inspect safely, consult documentation and change one suspected cause at a time.
- Unexpected flight behaviour can have several possible causes, so never assume one cause without checks.

> [!WARNING]
> **Safety first.** Remove propellers for appropriate bench configuration work and follow supervised pre-flight procedures.

🔑 **Key terms:** `compatibility` `motor order` `rotation direction` `fault isolation` `pre-flight check`

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-topics).*

**Q1. Why does motor order matter to an FC?**

- **A.** It must map each output to the correct physical motor
- **B.** It determines battery brand
- **C.** It changes VTX channel
- **D.** It sets propeller colour

**Q2. An incorrectly matched propeller and motor direction may cause:**

- **A.** Incorrect or inefficient thrust
- **B.** Automatic GPS correction
- **C.** A 4S battery
- **D.** Receiver-to-transmitter conversion

**Q3. A good troubleshooting habit is to:**

- **A.** Change one suspected cause at a time and record results
- **B.** Change every setting at once
- **C.** Ignore wiring diagrams
- **D.** Test near people

**Q4. A conventional six-motor setup normally needs how many independently controlled ESC channels?**

- **A.** Six
- **B.** Two
- **C.** Four
- **D.** One

**Q5. Why remove propellers for many bench checks?**

- **A.** To reduce risk of accidental thrust
- **B.** To improve GPS reception
- **C.** To change motor KV
- **D.** To charge receiver

[⬆️ Back to contents](#contents)


---

<a id="part2"></a>

# 🌍 Part 2: Types of drones and aircraft

> **There is more than one way to classify a drone.** One classification describes its physical flying layout (multirotor, fixed-wing, helicopter or hybrid VTOL). Another describes how it is used or piloted (FPV racing, photography, mapping, inspection, and so on).

> [!NOTE]
> These labels can overlap: an FPV drone can also be a quadcopter, and a mapping drone can be a fixed-wing aircraft.

![Common drone / aircraft configurations (simplified): tricopter, quadcopter, hexacopter, octocopter, fixed-wing aircraft and hybrid VTOL](images/t1_drone_types.png)

*The diagrams are simplified top/side layout symbols, not construction drawings.*

### 3️⃣ Tricopter

A tricopter has three motor-and-propeller units, usually arranged around a three-arm frame.

- Many tricopter designs use a tilting mechanism at the rear motor to help control yaw.
- The layout can be mechanically more specialised than a basic quadcopter.
- Tricopters are less common in beginner drone kits than quadcopters, but they are useful for understanding that multirotors do not all have four motors.

### 8️⃣ Octocopter

An octocopter has eight motors and propellers.

- It is often selected for applications that need substantial lifting capacity or a platform designed with additional motor redundancy, such as some professional camera or industrial systems.
- It is usually larger, heavier and more complex than a quadcopter.
- The extra motors and ESC channels also increase cost and power-system requirements.

[⬆️ Back to contents](#contents)

---

<a id="d1"></a>
## 4️⃣ Quadcopter

### 📖 What you need to know

> **A quadcopter has four motors, commonly placed at the ends of four arms.**

- It is one of the most familiar multirotor layouts.
- The flight controller coordinates the four motor speeds to control movement and stability.
- Many educational, photography and FPV aircraft use this layout because it offers a practical balance of simplicity, control and parts availability.
- A quadcopter is a type of multirotor, not a separate category from multirotors.

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. How many motors does a quadcopter have?**

- **A.** Four
- **B.** Three
- **C.** Six
- **D.** Eight

**Q2. A quadcopter is best described as:**

- **A.** A type of multirotor
- **B.** A fixed-wing aircraft
- **C.** A single-rotor helicopter
- **D.** An airship

**Q3. What does the flight controller coordinate?**

- **A.** The four motor commands and sensor-based stabilization
- **B.** Only the camera zoom
- **C.** Only the battery charging
- **D.** The colour of the frame

**Q4. Which layout is common in beginner drone education?**

- **A.** Quadcopter
- **B.** Eight-wing glider
- **C.** Airship
- **D.** Hot-air balloon

**Q5. The word “quad” refers to:**

- **A.** Four
- **B.** Three
- **C.** Six
- **D.** Two

[⬆️ Back to contents](#contents)


---

<a id="d2"></a>
## 6️⃣ Hexacopter

### 📖 What you need to know

> **A hexacopter has six motors and six propellers, often arranged around a six-arm frame.**

- The extra motors can provide more total lifting capability and, in some designs, additional redundancy compared with a similar quadcopter.
- However, more motors also mean more components, wiring, weight and system complexity.
- A hexacopter's flight controller and ESC arrangement must support six independently controlled motors.
- Six motors do not automatically guarantee that it can keep flying after a failure; that depends on the design and control system.

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. How many motors does a hexacopter have?**

- **A.** Six
- **B.** Four
- **C.** Three
- **D.** Eight

**Q2. What is one possible advantage of a hexacopter design?**

- **A.** More available lift capacity in a suitably designed aircraft
- **B.** It needs no ESCs
- **C.** It never needs a battery
- **D.** It cannot experience motor failure

**Q3. What is a likely trade-off of adding more motors?**

- **A.** More weight, wiring and complexity
- **B.** No need for a flight controller
- **C.** Lower component count
- **D.** No power consumption

**Q4. A conventional hexacopter needs how many independently controlled motor outputs?**

- **A.** Six
- **B.** Four
- **C.** Two
- **D.** One

**Q5. Does having six motors guarantee safe continued flight after one motor fails?**

- **A.** No; it depends on design and control capability
- **B.** Yes, in every hexacopter
- **C.** Only if it has FPV goggles
- **D.** Yes, without a flight controller

[⬆️ Back to contents](#contents)


---

<a id="d3"></a>
## 🛫 Hybrid VTOL drones

### 📖 What you need to know

> **VTOL means vertical take-off and landing.**

- A hybrid VTOL aircraft combines vertical-lift capability with fixed-wing flight.
- Some designs use separate vertical lift motors and a forward-thrust motor; others tilt their motors or wings.
- They can take off and land vertically, then use wings for efficient forward flight.
- This combination can be useful where a runway is unavailable but a large survey area must be covered.
- The design and transition between flight modes are more complex than a basic multirotor.

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. VTOL stands for:**

- **A.** Vertical take-off and landing
- **B.** Variable thrust output level
- **C.** Visual tracking of location
- **D.** Vertical transmission operating link

**Q2. A hybrid VTOL combines:**

- **A.** Vertical lift with fixed-wing forward flight
- **B.** A balloon and a submarine
- **C.** Only a camera and a battery
- **D.** A glider with no control system

**Q3. Why can hybrid VTOL be useful?**

- **A.** It can take off vertically and then cruise using wings
- **B.** It never needs energy
- **C.** It can fly without control surfaces or motors
- **D.** It is always simpler than a quad

**Q4. What is one challenge of hybrid VTOL designs?**

- **A.** Managing the transition between vertical and forward flight
- **B.** Having no way to lift off
- **C.** Not being able to carry sensors
- **D.** Having no wings

**Q5. Which statement is correct?**

- **A.** Hybrid VTOL designs combine features of multirotors and fixed-wing aircraft
- **B.** Every quadcopter is a hybrid VTOL
- **C.** VTOL means video transmitter only
- **D.** Fixed-wing aircraft always hover

[⬆️ Back to contents](#contents)


---

<a id="d4"></a>
## 🥽 FPV drones: what FPV actually means

### 📖 What you need to know

> **FPV means first-person view.**

- A camera on the aircraft sends live video through a video transmitter (VTX) to a compatible receiver and screen or goggles.
- The pilot sees a view from the aircraft rather than looking only from the ground.
- FPV describes the viewing and piloting system, not the number of motors or the aircraft's basic shape.
- Many FPV drones are quadcopters, but FPV equipment can also be fitted to other aircraft.
- The RC control link and video link are separate systems, even when both are used during the same flight.

### ✍️ Check Yourself

*Try all five without looking back, then check the [answer key](#answers-drones).*

**Q1. FPV stands for:**

- **A.** First-person view
- **B.** Flight power voltage
- **C.** Fixed propeller vehicle
- **D.** Forward pitch variation

**Q2. FPV describes mainly:**

- **A.** The pilot's live camera-view system
- **B.** The number of motors
- **C.** The battery cell count
- **D.** The frame material

**Q3. Which component sends the aircraft camera feed?**

- **A.** VTX
- **B.** ESC
- **C.** BEC
- **D.** Compass

**Q4. Can an FPV drone also be a quadcopter?**

- **A.** Yes; the terms describe different aspects
- **B.** No, FPV drones cannot have four motors
- **C.** Only if it has eight motors
- **D.** Only if it has fixed wings

**Q5. Which statement distinguishes RC and video links?**

- **A.** RC carries control commands; the video link carries camera images
- **B.** Both always carry only battery power
- **C.** VTX controls motor current directly
- **D.** The receiver creates the camera image

[⬆️ Back to contents](#contents)


---

<a id="answers-topics"></a>

## ✅ Answer key

> *Check your answers only after attempting all five questions in a topic.*

| Topic | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Drone anatomy: the big picture | A | A | A | A | A |
| 2. Flight controller (FC) | A | A | A | A | A |
| 3. Electronic speed controller (ESC) | A | A | A | A | A |
| 4. Brushless motors and KV | A | A | A | A | A |
| 5. Propellers and thrust | A | A | A | A | A |
| 6. Frame and frame size | A | A | A | A | A |
| 7. LiPo batteries and cell count | A | A | A | A | A |
| 8. Power distribution and BEC | A | A | A | A | A |
| 9. RC transmitter and receiver | A | A | A | A | A |
| 10. GPS and magnetometer | A | A | A | A | A |
| 11. Video transmitter (VTX) and FPV | A | A | A | A | A |
| 12. Servos | A | A | A | A | A |
| 13. Connectors and wiring: XT60 | A | A | A | A | A |
| 14. PID control and stabilization | A | A | A | A | A |
| 15. ArduPilot and Mission Planner | A | A | A | A | A |
| 16. System integration and troubleshooting | A | A | A | A | A |

<a id="answers-drones"></a>

## ✅ Answer key: Drone types

> *Answers for the additional drone-types practice section.*

| Topic | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Quadcopter | A | A | A | A | A |
| 2. Hexacopter | A | A | A | A | A |
| 3. Hybrid VTOL drones | A | A | A | A | A |
| 4. FPV drones: what FPV actually means | A | A | A | A | A |

[⬆️ Back to contents](#contents)

---

<a id="glossary"></a>

## 📚 Quick glossary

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

[⬆️ Back to contents](#contents)

---

<a id="scoreboard"></a>

## 📝 Your scoreboard

> *Just for you: copy this table, fill in your score for each topic (0 to 5) and read again the topics where you scored low. This is not the official score.*

| Topic | Score (0 to 5) |
|---|:-:|
| 🚁 1. Drone anatomy: the big picture | __ / 5 |
| 🧠 2. Flight controller (FC) | __ / 5 |
| ⚡ 3. Electronic speed controller (ESC) | __ / 5 |
| 🌀 4. Brushless motors and KV | __ / 5 |
| 💨 5. Propellers and thrust | __ / 5 |
| 🏗️ 6. Frame and frame size | __ / 5 |
| 🔋 7. LiPo batteries and cell count | __ / 5 |
| 🔌 8. Power distribution and BEC | __ / 5 |
| 📡 9. RC transmitter and receiver | __ / 5 |
| 🛰️ 10. GPS and magnetometer | __ / 5 |
| 📹 11. Video transmitter (VTX) and FPV | __ / 5 |
| 🦾 12. Servos | __ / 5 |
| 🔗 13. Connectors and wiring: XT60 | __ / 5 |
| 🎛️ 14. PID control and stabilization | __ / 5 |
| 🗺️ 15. ArduPilot and Mission Planner | __ / 5 |
| 🛠️ 16. System integration and troubleshooting | __ / 5 |
| 4️⃣ Drone types: Quadcopter | __ / 5 |
| 6️⃣ Drone types: Hexacopter | __ / 5 |
| 🛫 Drone types: Hybrid VTOL drones | __ / 5 |
| 🥽 Drone types: FPV drones: what FPV actually means | __ / 5 |
| **Total** | **__ / 100** |

[⬆️ Back to contents](#contents)
