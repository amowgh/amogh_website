---
title: "Atomistic Validation of the Mishin EAM Potential for FCC Nickel"
summary: "Course project: reproducing published properties of nickel in LAMMPS with the Mishin EAM potential, and checking how close my numbers came."
date: 2026-11-01
category: ["Programming", "Materials"]
status: "Completed"
tools: ["LAMMPS", "MATLAB"]
technologies: ["Molecular statics (0 K energy minimisation)", "EAM potential", "Elastic constants", "Stacking fault energy"]
---

Course project for MM722: Molecular Simulations, M.Tech, IIT Bombay (Autumn 2026).

The idea was to take a published model and check it myself. Mishin et al. (*Phys. Rev. B*, 1999) published an EAM potential for nickel: a model that gives the energy of a group of nickel atoms from their positions. I used that potential in **LAMMPS** with 0 K energy minimisation (molecular statics), which relaxes the atoms into their lowest energy arrangement without any temperature.

From those calculations I worked out:

- the lattice parameter and cohesive energy
- the elastic constants, with a check that the answer did not depend on the size of the applied strain
- the vacancy formation energy
- the generalised stacking fault energy curve on the (111) plane
- the energies of other crystal structures, for comparison with FCC

I analysed the results in **MATLAB**. My elastic constants came within 0.4% of the published values, and the vacancy and stacking fault energies within 0.5%.
