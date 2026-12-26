# VECTOR

**VECTOR — Closed-Loop BLDC Field-Oriented Control (FOC) Inverter** is a planned motor-control and power-electronics project. Its long-term objective is to design, implement, and verify a closed-loop three-phase BLDC/PMSM controller using Field-Oriented Control (FOC), progressing from simulation to low-voltage bench validation and, only if justified by design and safety evidence, a custom power-electronics implementation.

## Current status

This repository is at a **documentation-only foundation** stage. No firmware, schematic, PCB, simulation model, or verification result has been created. Hardware, tools, motor, electrical ratings, and control parameters remain candidates or open decisions; nothing is represented as selected or validated for VECTOR.

## Objectives

- Establish a technically defensible control architecture and requirements.
- Develop mathematical transformations, current and speed regulation, modulation, sensing, fault handling, and real-time execution.
- Verify behavior with reproducible analysis and simulation before carefully controlled hardware work.
- Preserve safety as a mandatory design constraint throughout development.

## Proposed architecture

The proposed control path measures phase currents and rotor position, performs Clarke and Park transformations, regulates d- and q-axis currents, applies the inverse Park transformation, and generates SVPWM duty commands for a timer and gate-driver interface. A slower speed loop may provide the q-axis current reference. Rotor position may be obtained by encoder, Hall sensors, or a sensorless estimator; these are alternatives requiring a decision. The control algorithm is distinct from the physical inverter, sensing circuits, gate driver, and motor.

See [Architecture](Documentation/ARCHITECTURE.md) for the block diagram and timing, sensing, and fault-handling considerations.

## Repository structure

- `Documentation/` — architecture, requirements, hardware, verification, toolchain, and change history.
- `Firmware/` — reserved for future firmware; no firmware source or build artifacts currently exist.
- `Hardware/` — reserved for future hardware design artifacts; no schematic or PCB files currently exist.
- `Simulation/` — reserved for future models and results; no simulation model or simulation results currently exist.
- `Verification/` — reserved for future test assets and reports; no testbenches or verification reports/results currently exist.
- `Scripts/` and `Tools/` — reserved for future engineering utilities; no project scripts or tool implementations currently exist.

## Development phases

1. **Define:** resolve requirements, motor and sensing choices, safety constraints, and acceptance evidence.
2. **Model:** establish independently checked control mathematics and suitable simulation models.
3. **Verify in simulation:** test transformations, regulation, modulation, fault responses, and timing assumptions.
4. **Validate at low voltage:** use a suitable commercial inverter or evaluation platform, current limitation, guarded setup, and reviewed procedures.
5. **Evaluate custom hardware:** consider a custom inverter only after documented design review, protection analysis, and safe validation planning.

Progress between phases is conditional on review and evidence; this list is not authorization to energize hardware.

## Verification strategy

Verification is planned from mathematical unit checks through simulation, timing analysis, and progressively controlled hardware tests. Every test starts as **Not Run** and identifies evidence required before execution. See [Testing](Documentation/TESTING.md) and [Requirements](Documentation/REQUIREMENTS.md) for test inventory and traceability.

## Documentation

- [Architecture](Documentation/ARCHITECTURE.md)
- [Requirements](Documentation/REQUIREMENTS.md)
- [Hardware and safety](Documentation/HARDWARE.md)
- [Testing and traceability](Documentation/TESTING.md)
- [Toolchain](Documentation/TOOLCHAIN.md)
- [Changelog](Documentation/CHANGELOG.md)
