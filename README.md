Solar Tracker PLC: Astronomical Sun Tracking System

📖 About the Project
This project was developed as part of a Bachelor of Engineering thesis in Electrical Engineering (specialization: Industrial Electronics). The repository contains the source code for a solar tracking system controlled by an industrial PC.

Unlike simple photoresistor-based trackers that can fail or behave erratically during heavy cloud cover, this system utilizes an advanced astronomical algorithm. The controller calculates the Sun's azimuth and elevation in real-time based on geographical coordinates, date, and time (converting them to the Julian Day). This position is then translated into a motion trajectory, allowing for precise, open-loop control of the panel, regardless of weather conditions.



✨ Key Features
Sensorless Sun Tracking: A purely mathematical model immune to optical disturbances.

Global Universality: The algorithm works for any point on Earth (verified for Warsaw, Quito, Sydney, and Anchorage, among others).

Dynamic Time Management: Automatic handling of time zones and Daylight Saving Time (DST) transitions.

HMI Interface: A built-in operator panel with a manual mode, allowing simulation of the Sun's trajectory for any date in the past or future.

Advanced Motion Control: Smooth drive control using 64-fold microstepping.



🛠️ Tech Stack
Hardware
IPC (Main Controller): Beckhoff C6017-0010 (x86 architecture with a built-in FPU easily handles intensive trigonometric calculations on LREAL variables).

Communication Terminal: EK1100 + EL7041 drive module (connected via EtherCAT bus).

Actuator: AS1030-0000 stepper motor.

Software
Engineering Environment: TwinCAT 3 (XAE integrated with Visual Studio).

Programming Languages (IEC 61131-3): * ST (Structured Text): Used to implement mathematical logic and vector transformations between the ecliptic and horizontal coordinate systems.

CFC (Continuous Function Chart): Applied for the main logic structure, connecting and calling custom function blocks.

Key Libraries: Tc2_Standard, Tc2_Math, Tc2_MC2 (compliant with the PLCopen Motion Control standard).



🚀 How it Works
The PLC program operates on a standard 10 ms cycle. During this time, it fetches data from the system clock, normalizes it to UTC, and converts it to the Julian Day standard. After executing a series of spatial transformations, the resulting azimuth is passed as an absolute target position (in degrees) to the MC_MoveAbsolute function block. This block, via the fast EtherCAT network, drives the motor terminal, ensuring smooth tracking of the Sun.
