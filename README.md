# Astrodynamics Simulator

A learning-oriented collection of Python implementations exploring the fundamentals of aerospace simulation.

This repository brings together implementations of numerical integration, gravitational models, orbital mechanics, rocket dynamics, atmospheric effects, and multi-body propagation. The aim is to understand how the physics and computational methods behind aerospace simulations can be developed and combined into larger systems.

## Project Structure

```text
Astrodynamics_Simulator/
│
├── Core/
│   ├── constants.py
│   ├── gravity.py
│   ├── integrators.py
│   └── telemetry.py
│
├── Environment_Module/
│   └── environment.py
│
├── Rocket_Module/
│   ├── guidance.py
│   ├── main.py
│   ├── plots.py
│   ├── rocket.py
│   └── system.py
│
├── Satellite_Module/
│   ├── controller.py
│   ├── main.py
│   ├── plots.py
│   ├── system.py
│   └── thruster.py
│
└── Solar_System_Module/
    ├── bodies.py
    ├── main.py
    ├── plots.py
    ├── solar_propagation.py
    └── system.py
```

## Modules

### Core

Contains shared components used across the simulations:

- **Numerical Integration:** Implementations of Forward Euler, fourth-order Runge–Kutta (RK4), and Leapfrog integration methods.
- **Gravitational Models:** Two-body gravitational acceleration calculations.
- **Physical Constants:** Gravitational parameters, planetary radii, and other simulation constants.
- **Telemetry:** Event logging and trajectory data export.

### Environment Module

Contains the atmospheric model used by the rocket simulation:

- Atmospheric density based on an exponential density model.
- Aerodynamic drag calculations using vehicle properties and atmospheric conditions.

### Satellite Module

Explores orbital propagation around Earth and the influence of the Moon.

- Earth-centred orbital propagation.
- Earth-only and Earth–Moon gravitational models.
- Direct velocity changes through a thruster burn implementation.
- Visualisation of orbital trajectories, orbital radius, specific mechanical energy, and angular momentum.

### Rocket Module

Implements a variable-mass rocket flight simulation, combining vehicle dynamics with environmental effects and a basic guidance and control approach.

- Variable-mass rocket dynamics.
- Thrust and propellant mass-flow modelling.
- Atmospheric drag and gravitational acceleration.
- Vertical ascent followed by a prescribed gravity-turn trajectory.
- PID-based pitch-angle control.
- Mission-phase handling, including ascent, coasting, and Earth Sphere of Influence (SOI) transition.
- Launch event logging, crash detection, and trajectory data export.

### Solar System Module

Explores gravitational propagation in a Sun-centred coordinate system.

- Sun, Earth, Mars, and Jupiter propagation.
- Gravitational interactions between the simulated bodies.
- Satellite state initialisation in the Sun-centred frame.
- Earth-to-Solar coordinate-state handoff for the rocket simulation.
- Orbital trajectory visualisation and animation utilities.

## Numerical Methods

The repository includes three numerical integration methods:

| Method | Implementation |
|---|---|
| Forward Euler | `euler_step()` |
| Fourth-order Runge–Kutta | `rk4_step()` |
| Leapfrog | `leapfrog_step()` |

These methods are used to propagate the equations of motion in the different simulation modules.

## Requirements

- Python 3
- NumPy
- Matplotlib
- Pandas

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## Running the Simulations

Run the individual simulation scripts from the repository root.

**Satellite simulation**

```bash
PYTHONPATH=. python Satellite_Module/main.py
```

**Rocket simulation**

```bash
PYTHONPATH=. python Rocket_Module/main.py
```

**Solar system simulation**

```bash
PYTHONPATH=. python Solar_System_Module/main.py
```

The simulation scripts provide terminal-based choices for selecting the numerical integration method. The satellite simulation also provides a choice between its Earth-only and Earth–Moon gravitational models.

## Outputs

Depending on the simulation, outputs include:

- Orbital and vehicle trajectory plots.
- Position, velocity, altitude, and mass histories.
- Orbital radius history.
- Specific mechanical energy and angular momentum histories.
- Solar system trajectory visualisations.
- Rocket mission event logs and trajectory data in CSV format.

---

The repository is intended as a study-oriented reference for exploring the implementation of aerospace simulation concepts, from individual equations of motion and numerical integrators to their use in larger simulation systems.
