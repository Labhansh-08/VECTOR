# Proposed Control Architecture

## Scope and design boundary

VECTOR is planned as a closed-loop three-phase BLDC/PMSM controller based on FOC. The control algorithm computes voltage-vector commands from measured or estimated motor state. It is not the physical power stage: the DC source, inverter switches, gate driver, current/voltage sensors, protection circuitry, interconnect, and motor are separate hardware elements with their own design and verification obligations.

No motor, pole-pair count, DC-bus voltage, current rating, PWM frequency, control-loop frequency, or sampling instant has been selected. Such values must be derived from requirements, selected hardware, device limits, and documented analysis before implementation or energization.

## System-level block diagram

```mermaid
flowchart LR
    DC[DC source / bus] --> INV[Three-phase inverter]
    INV --> MOTOR[BLDC / PMSM]
    MOTOR --> SENSE[Phase-current sensing]
    MOTOR --> POS[Position / speed feedback]
    DC --> BUSS[DC-bus voltage sensing]
    SENSE --> ADC[ADC acquisition and scaling]
    POS --> EST[Position decode or estimator]
    ADC --> FOC[Clarke and Park transforms]
    EST --> FOC
    FOC --> PI[ d/q current controllers ]
    SPEED[Speed reference and speed controller] --> PI
    PI --> IP[Inverse Park transform]
    IP --> SVPWM[SVPWM and duty constraints]
    SVPWM --> TIMER[PWM timer peripheral]
    TIMER --> GD[Gate-driver interface and interlocks]
    GD --> INV
    ADC --> FAULT[Fault monitor and shutdown]
    EST --> FAULT
    BUSS --> FAULT
    GD --> FAULT
    FAULT --> TIMER
    FAULT --> GD
    FOC --> TELE[Telemetry and debug]
    FAULT --> TELE
```

The diagram is conceptual. It does not specify a circuit, component rating, timing value, or implementation.

## Functional signal path

1. **Power conversion:** A DC source supplies a three-leg inverter, which switches the motor phases. The DC bus, switching devices, gate driver, and motor form the physical power stage and must be designed independently of the algorithm.
2. **Measurement:** Phase-current channels and relevant bus or temperature signals are acquired and converted to engineering units using documented offset, gain, polarity, and calibration data. The number and placement of current sensors remain open.
3. **Rotor state:** Electrical angle and speed are obtained from a selected position-feedback or estimation approach. Encoder, Hall-based, and sensorless approaches are alternatives; startup behavior, observability, bandwidth, and fault detection must be assessed before choosing.
4. **Coordinate transforms:** Clarke maps measured phase currents into a stationary two-axis representation. Park rotates that representation into rotor-aligned d/q axes using electrical angle. Transform conventions, scaling, phase order, and angle direction must be specified and independently verified.
5. **Current regulation:** Separate d- and q-axis controllers compare measured currents with references. Reference generation, limits, anti-windup, decoupling, and controller form are design decisions. The torque-producing q-axis reference may come from a speed loop; d-axis behavior depends on the motor and operating strategy.
6. **Voltage synthesis:** The inverse Park transform maps the commanded d/q voltage into stationary axes. SVPWM converts that command to phase duty requests subject to the selected bus, modulation constraints, and safe output limits.
7. **Actuation:** A suitable timer peripheral updates complementary or otherwise configured PWM outputs through a gate-driver interface. Interlocks, dead-time behavior, safe startup state, and fault override are hardware/software interface requirements, not assumptions of the transform algorithm.

## Loops and scheduling

The intended hierarchy is a faster current-control path and a slower speed-control path, but no rates, ratio, or switching frequency are assumed. These must be derived from plant dynamics, sensing and actuator limits, processor budget, and stability analysis.

- Acquire samples at a defined, repeatable relationship to PWM switching to control switching-noise exposure and measurement delay.
- Define whether current samples are simultaneous or reconstructed, and document aperture, conversion latency, filtering, and the effective sample timestamp.
- Keep time-critical acquisition, position update, transforms, control, modulation, and PWM update in a bounded execution path. Avoid blocking work and unbounded operations in timing-critical interrupt context.
- Separate lower-priority communications, logging, parameter management, and diagnostics from the control deadline. Establish priority, data ownership, and safe behavior for missed or stale data.
- Measure worst-case execution time, interrupt latency, jitter, and deadline margin on the eventual target. No timing performance is claimed at this stage.

## Fault handling and recovery

The architecture must combine independent hardware protection where practical with firmware detection and reporting. Candidate fault classes include overcurrent, bus over/undervoltage, overtemperature, invalid or stale rotor feedback, ADC plausibility failures, timing/deadline failures, and gate-driver faults. Applicable thresholds and response times are open until components and hazard analysis are established.

On a critical fault, the design must drive the power stage to a documented safe state using the most direct available shutdown path, inhibit unsafe PWM re-enable, latch or record fault context, and require a defined recovery condition. Hardware interlocks and a reliable emergency shutdown must not depend solely on normal control-loop execution. Reset, retry, and restart behavior require explicit review; automatic restart is not assumed.

## Telemetry and debugging

Planned diagnostic signals include references and measured d/q currents, rotor angle and speed, duty/modulation commands, bus measurements, controller saturation state, timing indicators, and fault codes. Signal selection, sampling/logging rate, buffer behavior, and communications must not compromise control deadlines or introduce unsafe behavior. Logs should retain configuration/version context to support reproducibility.

## Open architecture decisions

- Motor model, phase sequence, pole-pair count, and electrical angle convention.
- Rotor feedback approach: encoder, Hall sensors, or sensorless estimation.
- Current-sensing topology, ADC allocation, calibration, and sample placement.
- MCU/peripheral allocation and PWM/gate-driver interface.
- Control law details, loop rates, switching frequency, modulation limits, and parameter values.
- Fault thresholds, shutdown path, latching, and recovery policy.
- Telemetry interface and real-time scheduling budget.

Related records: [Requirements](REQUIREMENTS.md), [Hardware](HARDWARE.md), [Testing](TESTING.md).
