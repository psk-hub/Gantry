# Gantry Safety & Motion Control System

**A two-axis industrial gantry built with PLC-based motion control and a SIL-rated safety architecture, implemented on both Rockwell Automation and Siemens platforms.**

---

## Project Overview

This project is a graduate lab coursework assignment developed over a three-week design cycle in the *5345 PLC Motion Control* lab. The objective was to design, program, and commission a complete industrial-grade gantry control system that coordinates two linear servo axes under a PackML-compliant state model while enforcing functional safety through certified safety I/O, a monitored E-Stop circuit, a safety light curtain, and Safe Torque Off (STO) on the servo drives.

The project was executed in two parallel platform environments — Rockwell Automation's Studio 5000 Logix Designer with a GuardLogix safety controller in Weeks 1 and 2, and Siemens TIA Portal with STEP 7 Safety Advanced in Week 3 — to demonstrate cross-platform proficiency in modern industrial controls and to compare the two vendors' approaches to motion and safety integration.

## Learning Objectives

The lab was designed to build practical competence in several areas that map directly to entry-level controls-engineering work. Over the three weeks, the project was intended to develop working knowledge of multi-axis servo motion programming on a real (non-simulated) hardware cell, hands-on application of the ISA-TR88.00.02 PackML state model, implementation of IEC 61508 / ISA 84 functional safety concepts with SIL-rated hardware, and proficiency moving the same logical design across two vendor ecosystems (Allen-Bradley / Rockwell and Siemens).

## System Architecture

The gantry cell is organized around a single safety-rated controller that coordinates two Kinetix servo drives and a distributed safety I/O rack communicating over Ethernet/IP. A third "virtual" axis is configured in software to support kinematic testing, cam profile development, and offline validation without consuming physical hardware.

Logically, the application is partitioned into three layers that mirror the ANSI/ISA-TR88 equipment hierarchy. The **Unit Procedure (UP01_PackML)** implements the top-level mode and state machine. Three **Equipment Modules (EM01_Axis_X1, EM02_Axis_X2, EM03_Axis_XVirt)** each own one axis and call their own procedural routines. Each EM in turn references shared **Control Modules (CM00_Procedure, CM02_ServoAxisObject, CM03_ServoAxisJog)** that encapsulate low-level motion primitives and jog logic. This structure makes the program easy to scale — adding another axis is essentially a matter of instantiating another EM and adding a few transition conditions to the unit procedure.

### Hardware Stack

The Rockwell implementation uses a **1769-L30ERMS Compact GuardLogix 5370** safety controller as the central processor. Motion is driven by two **2097-V31PR0-LM Kinetix 350** single-axis Ethernet servo drives, each coupled to one gantry axis with a 2.0 ms motion connection update period. Safety I/O is provided by a **1734-AENTR/B POINT I/O Ethernet adapter** populated with a **1734-IB8S** 8-point 24 VDC safety input module and a **1734-OB8S** 8-point 24 VDC safety output module, giving dual-channel, diagnostic-capable signal paths for the E-Stop, light curtain, and STO outputs. Standard discrete and analog I/O are handled by embedded and 1756 chassis modules, and HMI inputs/outputs are mapped through Logix controller tags.

### Software Stack

The Rockwell firmware is written in **Ladder Diagram (LD)** across the main task and in a separate **SafetyTask** that runs the certified safety routines. The Siemens port is implemented in **Ladder Diagram (LAD)** within TIA Portal V19, using the platform's standard Function Block (FB) model — `UN01_UP01_PackML [FB105]` carries the state machine, and `Main_Safety_RTG1 [FB1]` hosts the safety logic, built on the certified **ESTOP1** and **ACK_GL** safety function blocks from the STEP 7 Safety V19 library.

## Week-by-Week Progression

### Week 1 — Motion Foundation

Week 1 established the motion control foundation. Three axes were configured in the controller's Motion Group — two physical axes (`Axis_01_X1`, `Axis_02_X2`) bound to the Kinetix drives, and one virtual axis (`Axis_03_XVirt`) for offline testing. For each axis, a `CM00_Procedure` routine was authored that drives a ten-step state pattern: initialize motion tags on first scan, wait for the unit's `UP_Execute` bit, execute a `+1` unit absolute move at 50 units/s using a **Motion Axis Move (MAM)** instruction with an S-curve acceleration profile (500 units/s² accel and decel, 10% jerk), dwell for 2 seconds via a `Dwell_Tmr` timer, execute a `-1` unit return move under the same profile, and then latch the `EM_ExecuteDone` flag back to the unit procedure. The virtual axis was tuned more aggressively — ±20-unit moves at 5 units/s — to exercise longer trajectories without stressing the physical drives.

A manual `CM03_ServoAxisJog` control module was also wired in so the axis can be commanded directly from the HMI while the unit is in its *Idle* state. Motion error handling was centralized: every motion instruction's `.ER` bit flows through a one-shot into a global `EM_ProcedureError` flag that the unit procedure consumes.

### Week 2 — Safety Integration & State Machine

Week 2 added the full safety and supervisory layer. On the hardware side, the POINT I/O 3-slot chassis was commissioned over Ethernet/IP — a `1734-AENTR/B` adapter hosting `1734-IB8S` safety inputs (for the E-Stop contacts and light curtain) and `1734-OB8S` safety outputs (driving the STO inputs on the Kinetix drives). Safety network numbers and electronic keying were configured in the controller's I/O tree.

A certified **SafetyTask** was built alongside the main task. It uses the **ESTOP** instruction (automatic reset, dual-channel inputs `EStop_1` and `EStop_2`), the **LC** (Light Curtain) instruction with dual-channel inputs and no input filter, and a **TOF off-delay timer** with a 500 ms preset that sequences the Safe Torque Off outputs (`Drive_STO_1`, `Drive_STO_2`) on demand. The safety routine produces a single `SafetyBool` that gates the main task — any violation in safety causes the main task to fall through to the `ABORTING` state.

On the supervisory side, a simplified **PackML state model** was implemented in `UP01_PackML` with the six essential states — `Idle`, `Starting`, `Execute`, `Aborting`, `Aborted`, `Resetting` — plus a mode toggle between `Manual` and `Produce`. Transitions are driven by physical pushbuttons (`Start_PB`, `Stop_PB`, `Reset_PB`) mapped into `HMI_Ins`, and state indication lamps are driven via `HMI_Outs` with a 1 Hz flash timer for the two transient states. The unit waits on each equipment module's `EM_StartingDone`, `EM_ExecuteDone`, `EM_AbortingDone`, and `EM_ResettingDone` flags before advancing, which keeps the three axes synchronized even though each runs its own CM00 procedure independently.

### Week 3 — Siemens TIA Portal Port

Week 3 re-implemented the same application on the Siemens platform using TIA Portal V19 and STEP 7 Safety Advanced V19. The PackML state machine was rebuilt as **FB105 (`UN01_UP01_PackML`)** in Ladder, using Siemens memory addressing (`M` bits and `MD` data words) for state tracking and P_TRIG instructions for edge detection on mode-change and error transitions. The safety logic was recreated in **FB1 (`Main_Safety_RTG1`)**, an F-block that instances the certified **ESTOP1** library function (with a 0.5 s OFF delay and acknowledgment-required reintegration) and ties its `Q_DELAY` output to the drive STO outputs at `%Q35.0` and `%Q35.1`. Operator acknowledgment after a safety trip is handled by the **ACK_GL** block tied to `Safety_EStop_Reintegrate (%M1.0)`.

Porting the design revealed several practical differences worth noting: Rockwell's Motion Group and axis objects absorb a lot of kinematic configuration that Siemens handles through separate Technology Objects; Rockwell's PackML is idiomatic Ladder with latched state bits, while Siemens leans on F-block conventions and P_TRIG patterns for edge handling; and STEP 7 Safety's library blocks (ESTOP1, ACK_GL) require consistent safety signatures and database instances where GuardLogix's ESTOP and LC instructions are effectively drop-in AOIs.

## Key Technical Accomplishments

The finished system demonstrates a full, coordinated design from low-level motion primitives up through certified safety logic and operator-facing state management. Specific accomplishments include successful commissioning of two Kinetix 350 servo drives with coordinated MAM moves using S-curve profiling; a correctly ordered ten-step procedural routine per axis with centralized error propagation; a PackML-compliant six-state unit procedure with mode switching and HMI integration; a dual-platform safety implementation (GuardLogix and STEP 7 Safety V19) that deploys SIL-rated dual-channel E-Stop and light curtain monitoring into Safe Torque Off on the drives with a 500 ms controlled off-delay; and a clean, reusable program hierarchy (UP → EM → CM) that can be extended to additional axes without restructuring the existing code.

## Skills Demonstrated

The project exercised the core skill set of a practicing controls/automation engineer. On the programming side it covers ladder logic, structured program organization, Motion Axis Move (MAM) and jog instructions, S-curve profile configuration, and routine-level modularization. On the safety side it covers dual-channel E-Stop implementation, light curtain integration, Safe Torque Off, off-delay logic for controlled stopping, and use of certified safety function blocks. On the architecture side it covers the ISA-TR88 PackML equipment and state model, mode handling, HMI tag mapping, and error propagation. On the hardware side it covers Kinetix 350 Ethernet servo drive setup, POINT I/O safety module configuration, and Ethernet/IP network addressing. And on the platform side it demonstrates portability of the same design across Rockwell Studio 5000 / Logix Designer and Siemens TIA Portal V19 with STEP 7 Safety.

## Tools & Technologies

**Controllers & drives:** Allen-Bradley 1769-L30ERMS Compact GuardLogix 5370, 2097-V31PR0-LM Kinetix 350 servo drives, Siemens S7 with STEP 7 Safety V19.

**I/O:** 1734-AENTR/B POINT I/O Ethernet adapter, 1734-IB8S safety input, 1734-OB8S safety output, 1756 ControlLogix discrete I/O, embedded analog and discrete I/O on the L30ERMS.

**Software:** Rockwell Studio 5000 Logix Designer (Ladder Diagram and Safety Ladder), Siemens TIA Portal V19 with STEP 7 Safety Advanced V19 (LAD, Function Blocks).

**Standards & frameworks:** ISA-TR88.00.02 (PackML), IEC 61508 / ISA 84 functional safety concepts, EtherNet/IP and CIP Safety.

## Outcome

The final deliverable is a working, multi-platform gantry control application that correctly executes coordinated two-axis motion, transitions safely through all PackML states under operator command, and responds to an E-Stop or light-curtain event by placing both servo drives into Safe Torque Off within the configured off-delay window. The dual-platform implementation made the design language of each vendor concrete — the same logical state machine ends up looking quite different when expressed in GuardLogix Ladder versus a STEP 7 Safety F-block — and was the most valuable learning outcome of the three-week cycle.
