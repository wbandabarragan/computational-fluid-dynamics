# Computational Fluid Dynamics
## Special Topics in Computational Physics

## Yachay Tech University - 2026

## About this repository:
This is a collection of lecture notes and programming exercises carried out as part of the Special Topics in Computational Physics course at Yachay Tech University, which in this edition is devoted to computational fluid dynamics.

## Lecturer:
Wladimir E. Banda-Barragán

## Course description:
This course develops computational fluid dynamics as a current research topic in computational physics, using specialised computing, simulation and visualisation tools throughout. Starting from the fundamental properties of fluids, hydrostatics and control-volume analysis, it builds the differential formulation of fluid motion and the numerical methods used to solve it. Each unit combines the underlying theory with the design, implementation and validation of numerical solvers, and with the analysis and visualisation of the resulting simulation data.

## Programming languages and tools:
- We work in Linux environments throughout the course.
- Python is our main language.
- We will possibly also use C++ and Julia, where execution speed matters.
- Open-source flow solvers are used as benchmarks for verification and validation.

## Syllabus:

### UC.1 Fluid properties and fluid statics (Lectures 1 to 5)
- Fluid properties, continuum hypothesis, ideal gas law, viscosity, Reynolds number
- Compressibility, speed of sound, vapour pressure, cavitation, surface tension
- Fluid statics: pressure variation, measurement, standard atmosphere
- Manometry, hydrostatic forces on plane and curved surfaces
- Buoyancy, flotation and stability

### UC.2 Fluid dynamics and kinematics (Lectures 6 to 8)
- Bernoulli equation: derivation, restrictions, static and stagnation pressure
- Applications: free jets, Pitot tubes, Venturi and orifice meters
- Eulerian and Lagrangian descriptions, streamlines, pathlines and streaklines
- Material derivative and the Reynolds transport theorem

### UC.3 Governing equations and numerical foundations (Lectures 9 to 12)
- Equilibrium and marching problems, characteristics, the 3 PDE types, well-posedness
- Continuity, Euler and Navier-Stokes equations, equation of state
- Discretisation: finite differences, stencils, truncation error, explicit and implicit schemes
- Von Neumann stability analysis, CFL condition, consistency and convergence

### UC.4 Advection, dissipation and 2D finite differences (Lectures 13 to 16)
- Linear advection: FTCS, upwind and Lax schemes, CFL condition
- Modified equation, numerical dissipation and dispersion
- Burgers equation: steepening, shocks, conservation form, Rankine-Hugoniot
- Finite differences in 2D: heat and advection equations, stability, splitting

### UC.5 Finite volumes, Euler equations and Riemann solvers (Lectures 17 to 23)
- Cell averages and numerical fluxes, update in flux form, ghost cells
- Second-order reconstruction, slope limiters, TVD schemes, Godunov's theorem
- Multidimensional advection: split sweeps and corner transport upwind
- Euler equations: eigenvalues, Riemann problem, shocks, contacts and rarefactions
- Godunov's method, exact Riemann solver, Sod test
- Approximate solvers: Rusanov, HLL, HLLC and Roe
- Production codes: running simulations with PLUTO and analysing their output in python

### UC.6 Incompressible flow and projection methods (Lectures 24 to 26)
- Incompressible constraint, pressure as a Lagrange multiplier, low Mach number limit
- Laplace and Poisson equations, Jacobi iteration, the pressure Poisson equation
- Projection methods: Hodge decomposition, Chorin's fractional step, MAC staggered grid
- Lid-driven cavity and channel flow, validation against benchmark data
- OpenFOAM: case setup, icoFoam, meshing, and post-processing in python

## Full Course Syllabus and Programme:
The full course syllabus can be found here:
- For BSc in Physics: https://github.com/wbandabarragan/computational-fluid-dynamics/blob/main/Syllabus_IISEM2026_fisica.pdf

## References and bibliography:
1. Munson, Bruce; Okiishi, Theodore; Huebsch, Wade; Rothmayer, Alric, *Fundamentals of Fluid Mechanics*, 7th Edition, 2013.
2. Toro, Eleuterio F., *Riemann Solvers and Numerical Methods for Fluid Dynamics*, 3rd Edition, 2009.
3. Çengel, Yunus; Cimbala, John, *Fluid Mechanics: Fundamentals and Applications*, 3rd Edition, 2014.
4. White, Frank M., *Fluid Mechanics*, 7th Edition, 2011.


## Evaluation:
Evaluation has 4 components, each worth 25 %, distributed evenly over the two terms of the period (12.5% + 12.5% each):

**1. Quizzes:** 25%
**2. Homework defences:** 25%
**3. 1 Midterm Exam:** 25%
**4. 1 Final Exam:** 25%

**All defences are written and closed-book.**

## On deadlines:
The assignment deadlines and exam dates will be discussed and agreed upon in class. Once fixed, all deadlines are hard deadlines.

## Weekly class schedule:
- 17:00 - 19:00 Tuesday
- 17:00 - 19:00 Wednesday
- 13:00 - 15:00 Thursday

## Weekly tutoring schedule:
If you have questions on the material, you can find me in the office:
- 16:00 - 17:00 Tuesday
- 16:00 - 17:00 Wednesday

Location: 2nd floor, Senescyt Building, or on Zoom.

## Class attendance:
- As per regulations of the Vicerrector's office of Yachay Tech, you should attend 70% of the classes to pass the course.

## On academic integrity:
- Students are responsible for ensuring the academic integrity of their submitted assignments and exams.
- Cheating in exams, plagiarising, and copying code or solutions from other students, from previous years' solutions, and/or from Internet sources are all breaches of academic integrity.
- The above includes copying code from AI chatbots (which are neither designed nor optimised for physics and programming), e.g. copying and pasting code from chatGPT infringes academic integrity.
- Academic misconduct will be penalised according to our University's regulations.

## Late assignment policy:
Late assignments accompanied by appropriate justification (e.g. an official medical certificate, etc.) will receive no penalisation. Late assignments without appropriate justification will receive a penalisation of **-1% per late hour**.

## Useful repositories:
- Data repository: https://github.com/wbandabarragan/physics-teaching-data
- Computational Physics I: https://github.com/wbandabarragan/computational-physics-1
- Computational Physics II: https://github.com/wbandabarragan/computational-physics-2
- Archived versions of the CP1 course taught in previous semesters: https://github.com/wbandabarragan/computational-physics-1-arxiv
