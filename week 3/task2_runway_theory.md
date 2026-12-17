# AMC Week 3: Task 2 theory

> This is a Markdown copy of `AMC WEEK3_task2_theory.pdf`. The wording is the same as the PDF.

## BASIC INTRODUCTION

The system has four main stages:

1. **Approach detected:** A sensor detects that a model aircraft is near the runway.
2. **Runway status checked:** Sensors check whether the runway is occupied.
3. **Landing guidance:** LEDs indicate the runway centreline or landing direction.
4. **Alert:** If the runway is occupied or a problem is detected, a buzzer or warning LED alerts the control tower.

| Component | Purpose |
|---|---|
| Arduino Uno | Main controller |
| IR sensor | Detects an object on the runway |
| LEDs | Runway lighting |
| LDR | Detects ambient light |
| Buzzer | Gives an alert |
| Resistors | Protects LEDs and supports circuit operation |

---

## *Sample Runway* — How the System Works

![Project Runway sample model: P1 approach sensor, P2 runway entry, P3 runway occupancy and P4 runway exit (IR sensors), LDR (ambient light sensor), Arduino Uno (control unit), status indicators (green: clear, red: occupied), buzzer (alerts control tower) and white runway lights](images/t2_sample_runway.png)

### COMPONENTS:

**A. Main controller**

**1 × Arduino Uno**

This is the brain of the runway.

It receives information from the sensors, makes decisions and controls the LEDs and buzzer.

For example, if the runway sensor detects an aircraft, the Arduino can turn on the warning light.

**B. Sensors**

We will use **4 IR sensors + 1 LDR** in our basic design.

**2 × IR obstacle sensors**

Runway occupancy

These detect whether a model aircraft or object is present in a particular zone.

One sensor is placed near the runway entrance and the other farther along the runway.

**1 × IR obstacle sensor**

Approach detection

This is placed before the runway threshold. When the model aircraft passes this point, the system recognises that an approach is beginning.

**1 × IR obstacle sensor**

exit detection

**1 × LDR (Light Dependent Resistor)**

Ambient light detection

This detects whether the surrounding area is bright or dark.

It helps the Arduino decide when to switch the runway lights on.

**C. Output components**

**6 × LEDs**

Runway lighting and status

- 4 white LEDs for runway edge/lighting indication
- 1 green LEDs for runway-clear indication
- 1 red LEDs for warning indication

These are visual indicators in our miniature model.

**1 × Buzzer**

Audible alert

It makes a sound when the runway is occupied or a warning condition occurs.

**6 × Current-limiting resistors**

One resistor for each LED, to limit current and protect the LED.

**D. Supporting components**

| Component | Quantity | Purpose |
|---|---|---|
| Breadboard | 1 | Connect components without soldering |
| Jumper wires | As required | Make electrical connections |
| USB cable | 1 | Power/program the Arduino |
| Cardboard or foam board | 1 | Make the runway model |

---

## Runway operation

**Night detection**

The LDR detects low ambient light. Arduino turns on the white runway LEDs.

| Position | Component | Function |
|---|---|---|
| 1 | IR sensor | Detects the approaching model |
| 2 | IR sensor | Detects runway entry |
| 3 | IR sensor | Detects runway occupancy |
| 4 | IR sensor | Detects runway exit |

- Arduino Uno — processes sensor signals.
- LEDs — indicate runway status.
- Buzzer — alerts when the runway is occupied.
- LDR — detects ambient light and controls automatic lighting.
- Resistors — protect the LEDs.

the basic logic:

Approach detected → runway entry → runway occupied → exit detected → runway clear

![Flowchart: read IR sensors and LDR; is it dark? yes: runway lights ON, no: runway lights OFF; model detected at entry? yes: runway status OCCUPIED, red LED ON, buzzer ON; no: green clear LED ON; model detected at exit? yes: runway status CLEAR, red LED and buzzer OFF; no: back to reading sensors](images/t2_flowchart.png)

---

## Beyond the Model: How Real Runways Work

*(not mandatory, read only by interest)*

### 1. Real runway vs your AMC miniature runway

This comparison will be especially useful in your GitHub learning guide.

| Real airport | AMC miniature model |
|---|---|
| Surface movement radar | IR obstacle sensor |
| Multilateration receivers | Multiple IR detection points |
| ADS-B surveillance | Not included in the beginner model |
| Weather and visibility instruments | LDR for simple ambient-light detection |
| Airport surveillance processing system | Arduino Uno |
| Runway status lights | LEDs |
| Control tower alerts | Buzzer and status indicators |

These are educational analogies, not direct replacements. An IR sensor cannot provide the accuracy, range or safety functions of airport surveillance radar or multilateration.

### 2. What about runway lights?

Real runway lights are not simply LEDs controlled by an Arduino.

Some real systems include:

| Real system | Purpose |
|---|---|
| Runway Edge Lights | Show the edges of the runway |
| Approach Lighting System | Helps pilots identify and align visually with the runway |
| Runway Entrance Lights (REL) | Warn when entering or crossing a runway may be unsafe |
| Takeoff Hold Lights (THL) | Warn when beginning takeoff may be unsafe |
| Runway Intersection Lights (RIL) | Warn of unsafe runway-intersection conditions |

The FAA's Runway Status Lights system uses information from surveillance systems to automatically illuminate red in-pavement warning lights.

### 3. What sensors and detection technologies are used at real airports?

The major technologies are quite different from the IR modules in our model.

**Surface Movement Radar (SMR)**

Detects aircraft and vehicles on the ground

Radar detects objects moving around airport surfaces, including runways and taxiways. It helps air traffic controllers monitor ground traffic, especially when visibility is poor.

**Multilateration (MLAT)**

Determines aircraft position

Ground receivers detect signals transmitted by aircraft transponders. By comparing the arrival times of those signals at different receivers, the system can calculate the aircraft's position.

**ADS-B**

Aircraft position and identification

Aircraft equipped with ADS-B transmit information such as their position and movement. Ground systems can use this information for surveillance.

**Visibility and weather sensors**

Measures environmental conditions

Airports use instruments such as visibility sensors, transmissometers and weather stations to measure conditions relevant to runway operations.

The FAA's ASDE-X system combines surface surveillance radar, multilateration and aircraft surveillance information to track aircraft and vehicles on airport surfaces.
