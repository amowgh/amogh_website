---
title: "Numerical Simulation of 2D Solidification Using an Enthalpy-Based Finite Difference Method"
summary: "Course project: a MATLAB finite difference code for corner solidification of a steel casting, checked against published results."
date: 2026-11-01
category: ["Programming", "Materials"]
status: "Completed"
tools: ["MATLAB"]
technologies: ["Finite difference method", "Enthalpy method", "Grid convergence study"]
---

Course project for MM6103: Differential Equations for Modeling Transport Phenomena, M.Tech, IIT Bombay (Autumn 2026).

I wrote an explicit **finite difference** code in **MATLAB** for how a steel casting solidifies near a corner. It uses the **enthalpy method**, which tracks the heat content of each grid point instead of following the boundary between solid and liquid directly.

- Central differences in space
- A time step limited by the stability condition of the explicit scheme
- A mushy zone between the solidus and liquidus temperatures

I checked the code against published results from the reference paper and ran a grid convergence study, which showed first order convergence. I also presented an interim review of the work together with a project partner.
