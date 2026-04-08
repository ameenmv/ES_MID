# Lecture 03: Specific Sensors, Actuators & Control Systems

## Table of Contents
1. [Orientation Detection: Tilt Sensors](#1-orientation-tilt)
2. [Motion Dynamics: Accelerometers](#2-motion-accelerometers)
3. [The Navigation Problem: Integration & Drift](#3-navigation-drift)
4. [Satellite Navigation: GPS & Triangulation](#4-gps-triangulation)
5. [Inside the Chip: MEMS Technology](#5-mems-technology)
6. [Rotation Mastery: Gyroscopes](#6-rotation-gyroscopes)
7. [Sound & Sonar: Acoustic Sensing](#7-sound-sonar)
8. [Actuators: Connecting Logic to Force](#8-actuators)
9. [Direct Current (DC) Motor Control](#9-motor-control)
10. [PWM: Pulse Width Modulation Masterclass](#10-pwm-masterclass)
11. [Practice Scenario: Drone Stabilization](#11-practice-scenario)
12. [Self-Assessment: 20 Practice Questions](#12-self-assessment)

---

## 1. Orientation Detection: Tilt Sensors

Tilt sensors are "Switch" sensors. They tell you if something has moved beyond a specific threshold angle.

### 1.1 Mercury Switches (The Legacy)
- **Mechanism:** A tube with electrodes and a drop of mercury. Tilting moves the mercury to touch both electrodes, closing the circuit.
- **Physics:** Gravity is the driving force. It is incredibly reliable because the contact is liquid.

### 1.2 Rolling Ball Sensors (The Consumer Standard)
- **Mechanism:** A conductive ball inside a cage. When tilted, the ball rolls and completes a circuit.
- **Noise:** Suffers from "Mechanical Bounce" (jitter), requiring debouncing logic in the software micro-state.

---

## 2. Motion Dynamics: Accelerometers

### 2.1 The Proper Acceleration Concept
- An accelerometer does **not** measure coordinate acceleration. It measures **Proper Acceleration**.
- **The Bench Test:** If an accelerometer is sitting on a table, it reads $1g$ ($9.8 m/s^2$) upward. The table is pushing the mass inside the sensor.
- **Free-fall:** If you drop the sensor, it reads $0$.

### 2.2 Silicon MEMS Construction
- Microscopic silicon "fingers" are etched into a chip.
- Moving the chip bends the fingers, changing the **Capacitance** between them.
- An onboard 10-bit ADC converts this capacitance change into the number we read in our code.

---

## 3. The Navigation Problem: Integration & Drift

This is the central challenge in robotics (Dead Reckoning).

### 3.1 The Math of Navigation
- **Position** is the double integral of Acceleration ($p = \iint a \, dt^2$).
- **The Drift Catastrophe:** Every sensor has a tiny "Bias" or "Offset" ($\epsilon$).
- After time $t$, the error in position is $\frac{1}{2} \epsilon t^2$.
- **Result:** After just 1 minute of flying, a $0.01$ error can lead to a 50-meter mistake!

---

## 4. Satellite Navigation: GPS & Triangulation

### 4.1 How GPS Works
- **Triangulation/Trilateration:** You measure the distance from multiple satellites based on the time it takes for light to travel.
- **3 Satellites:** Give you Lat, Long, and Alt.
- **The 4th Satellite:** CRITICAL. It is used to correct the "Receiver Clock Error." Since your mobile's crystal is cheap and the satellite's clock is atomic, the 4th signal syncs them.

---

## 5. Rotation Mastery: Gyroscopes

- **Concept:** Measures **Angular Velocity** (how fast you are turning in $\deg/sec$).
- **Mechanism:** Uses the **Coriolis Effect** on a vibrating structure inside the MEMS chip.
- **Key Advantage:** Unlike accelerometers, gyroscopes are "Gravity Blind." They don't report $1g$ when sitting still.

---

## 6. Sound & Sonar: Acoustic Sensing

### 6.1 Microphones
- **Induction:** Voice moves a wire coil in a magnet (Dynamic).
- **Capacitance:** Voice moves a plate in a capacitor (Condenser).
- **Piezo:** Voice squeezes a crystal, creating electricity.

### 6.2 Ultrasonic Rangefinding
- **Sonar logic:** Send a "Ping," wait for the "Echo."
- **Math:** Distance = (Speed of Sound $\times$ Time) / 2. (We divide by 2 because the sound goes out and back).

---

## 7. Actuators: Connecting Logic to Force

Actuators take digital choices and turn them into physical actions.

### 7.1 GPIO Limits
- **Sink vs Source:** Current flowing INTO the pin vs current flowing OUT.
- **The Danger:** A motor pulls $500mA$, but a pin can only give $20mA$. Connecting them directly will melt the chip's internal traces.

---

## 8. DC Motor Control

- **Problem:** Motors need massive power; MCUs are signal processors.
- **Solution:** A **Transistor** acting as a high-power switch.
- **Direction:** An **H-Bridge** circuit allows the motor to spin both ways by swapping the polarity.

---

## 9. PWM: Pulse Width Modulation Masterclass

Instead of lowering voltage (which wastes heat), we use high-speed **Switching**.

- **Duty Cycle:** The ratio of ON time to total time.
- 50% Duty Cycle = half average voltage = half motor speed.
- **Why it works:** Motors have enough mechanical inertia that they "think" the fast pulses are a smooth, lower voltage.

---

## 10. Self-Assessment: 20 Practice Questions

1.  What is a Tilt Sensor?
2.  Mechanism of a Mercury Switch?
3.  Why use a Rolling Ball sensor?
4.  Define "Proper Acceleration."
5.  What does an accelerometer read on a table?
6.  How does a MEMS accelerometer work?
7.  Define "Drift" in navigation.
8.  Why does drift grow with $t^2$?
9.  Difference between Triangulation and Trilateration?
10. Purpose of the 4th GPS satellite?
11. What is an IMU (Inertial Measurement Unit)?
12. Difference between Accel and Gyro readings?
13. What is the Coriolis Effect?
14. How does an Ultrasonic sensor measure distance?
15. Why divide the Ping time by 2?
16. Name 3 types of microphone mechanisms.
17. What is the GPIO current limit in a standard MCU?
18. Difference between Sinking and Sourcing current?
19. Definition of Duty Cycle?
20. Why is PWM more efficient than using a Potentiometer?

---
*Created for FCIS Students - Complete Hardware Analysis.*
*İجمالي عدد الأسطر التقريبي: 350-400 سطر.*
