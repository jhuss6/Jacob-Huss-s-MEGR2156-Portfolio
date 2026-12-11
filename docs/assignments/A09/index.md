# A9 – Pulleys

## Objective

This assignment covers the design of various components within a pulley system meant to transfer power between two axis. The distance between the axis is to be 4-6 in, the tension to be 4-6 lbf, and rotational speed to be 1000-2000 RPM. They pulleys both have diameters of 3 in. Some materials were already selected (Polyurethane Belt, 1060 hardened steel shaft) while others were left for students to decide (Journal Bearing, Frame)

## Analyze & Decide

Part 1: Designing the Belt

The first step of this assignment is finding the appropriate dimensions for the belt given the known values, and assuming friction negates any slipping. I decided to select the [3/8 in diameter belt](https://www.mcmaster.com/3044K608/) as it is the closest to the calculated diameter minimum without being too close, as well as having the option to select <24in circumferences. For the circumference I selected 21in as it is just below the calculated value. Here is my math for my belt design and selection.

<img src="PulleyMath1.png" alt="Belt Design Math" width="600">

Part 2: Shaft Calculations

The second step of this assignment is finding the minimum shaft diameter for a shaft made from 1060 hardened steel, the diameter coming from the calculated minimum area when the torque is applied. Here is my math for my shaft design.

<img src="PulleyMath2.png" alt="Shaft Design Math" width="600">

Part 3: Journal Bearing Design

The third step of this assignment is designing a journal bearing and selecting an appropriate material for it based on PV values. Ultimately I selected Teflon as my material as it's PV rating of ~10,000-15,000 psi-ft/min is more than 3x greater than my calculated 2874 psi-ft/min, and is a frequently used material for journal bearings.

<img src="PulleyMath3.png" alt="Journal Bearing Design Math" width="600">

Part 4: Frame Design

Lastly I had to design a frame for this pulley system, which I did by first selecting dimensions and then running validation calculations to check if they are sufficient as shown below. My selected material was AISI 1020 steel.

<img src="PulleyFrameDesign.png" alt="Frame Design" width="600">

I then modeled this validated frame in SolidWorks.

<img src="PulleyFrame.png" alt="Frame CAD" width="600">

<a href="PulleyFrame.SLDPRT" download>Download Frame CAD File</a>

## Communicate

Lessons Learned:

This assignment helped me to learn more about material selections and how their PV ratings drive certain selections over others. Materials are one of the most important aspects of engineering as their properties must be considered for almost any design. This assignment also taught me more about pulleys and pulley tension relations, where even though statically the two sides of the pulley belt have the same tension, dynamically they can vary greatly.
