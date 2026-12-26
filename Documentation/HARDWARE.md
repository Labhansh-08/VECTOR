# Hardware and Safety

## Status and safety boundary

All hardware listed here is a candidate or design consideration, not a finalized selection or construction-ready design. No component part numbers, ratings, circuit designs, motor specifications, or measured limits are established. **Safety is a mandatory design requirement.** Initial validation must prioritize a low-voltage, current-limited setup, suitable motor securing, gate-driver interlocks, hardware overcurrent protection, and a reliable emergency shutdown. Do not construct or energize a custom inverter based on this document.

## Candidate platform

- **MCU candidate:** STM32G474RE / NUCLEO-G474RE.
- **PWM candidate:** STM32 HRTIM or another suitable timer peripheral, after timing and interface evaluation.
- **Math acceleration candidate:** STM32 CORDIC where appropriate and after numerical behavior is verified.
- These are not selected, installed, or validated for VECTOR. ADC, timer, memory, interrupt, safety, and development-board capabilities must be checked against current authoritative documentation and the final design.

## Power stage and DC bus

The conceptual topology is a three-leg, six-switch inverter for a three-phase motor, with a DC source, gate-drive circuitry, switching network, sensing, protection, and controlled phase interconnect. The implementation and device technology remain open. No bus voltage, current rating, switching frequency, topology details, or design values are specified.

The DC source and bus design must account for source current limiting, stored energy, inrush, transient behavior, regenerative energy, bus capacitance and discharge, wiring, connectors, and accessible disconnects. Define operating limits from the selected motor, inverter, supply, and component datasheets and documented analysis. Do not use a high-voltage supply or assume a custom power stage is ready for construction.

## Gate driver and PWM interface

Evaluate gate-driver compatibility with the chosen switching devices and control interface, including logic levels, isolation needs, undervoltage behavior, dead-time requirements, cross-conduction prevention, fault reporting, enable/disable defaults, and propagation delays. Hardware interlocks and a direct shutdown path should prevent unsafe switching independently of normal control-loop execution where practicable.

PWM polarity, complementary behavior, dead time, update timing, reset state, and fault response must be documented and verified with a non-powered or suitably current-limited setup before connecting a motor power path. No timer mode or dead-time value is selected.

## Current, voltage, and temperature sensing

Current feedback may use internal analog peripherals together with external sensing circuitry, subject to range, bandwidth, offset, noise, common-mode, isolation, protection, and ADC requirements. The current-sensing topology (phase shunts, inline sensors, or another suitable arrangement), sensor count, placement, gain, and calibration method are open. Validate polarity, offset, gain, saturation behavior, and sample timing before closed-loop operation.

Determine whether DC-bus voltage, phase voltage, temperature, or additional diagnostic measurements are required. Define scaling, filtering, diagnostic range, fault response, and calibration from the chosen hardware; do not infer them from the candidate MCU.

## Rotor-position sensing options

The following approaches are alternatives requiring an explicit selection:

- **Encoder:** evaluate interface, resolution, electrical/mechanical alignment, latency, wiring, and startup behavior.
- **Hall sensors:** evaluate available edge information, angle interpolation needs, speed range, alignment, and transition validation.
- **Sensorless estimation:** evaluate required voltage/current signals, estimator validity and convergence, low-speed and startup limitations, and safe fallback behavior.

Compare approaches against motor requirements, intended operating range, implementation effort, and evidence available. Do not combine assumptions from one approach with another.

## Motor selection criteria

The motor is not selected. Record and verify, when choosing it, the manufacturer documentation, phase order, winding and connection information, pole-pair count, electrical and thermal limits, position-feedback interface, intended operating envelope, and compatibility with the selected inverter and sensing. Do not substitute assumed motor values in firmware, simulation, or test procedures.

## PCB and integration considerations

A future custom PCB would require reviewed schematics and layout, suitable spacing and isolation for the actual voltage category, switching-current loop control, gate-drive return paths, sensing layout, connector and cable strategy, thermal paths, protection coordination, test points, and manufacturability review. Grounding and isolation domains must be explicit. No schematic or PCB exists, and this section is not a layout prescription.

## Thermal management and electrical protection

Assess device losses, thermal impedance, cooling, enclosure, ambient conditions, sensor placement, and temperature fault behavior using selected parts and validated analysis. Protection planning should consider hardware overcurrent response, bus over/undervoltage, gate-driver faults, overtemperature, wiring faults, reverse or regenerative energy, fusing or equivalent source protection, and safe discharge. Applicable protection thresholds and coordination are unresolved.

## Grounding and measurement

Document power return, signal reference, isolation boundaries, chassis/earth relationships, and allowed current paths. Before measurements, select appropriately rated differential or isolated instrumentation as required; verify probe voltage, common-mode, bandwidth, and transient limits. Avoid connecting an earth-referenced instrument in a way that shorts a floating or energized node. Measurement setup review is required before energization.

## Safe bench-testing methodology

1. Approve a written hazard review, test procedure, wiring diagram, operating limits, and emergency response plan before power is applied.
2. Begin with a low-voltage, current-limited source and a suitable commercial inverter or evaluation platform; do not begin with a custom or high-voltage inverter.
3. Secure the motor against movement and unintended rotation; provide guarding and keep personnel clear of moving parts.
4. Verify hardware overcurrent protection, gate-driver interlocks, PWM-disabled defaults, and a reliable, accessible emergency shutdown before connecting the motor.
5. Inspect wiring, polarity, grounding, isolation, connectors, current limit, and instrument setup. Use staged tests, initially without enabling torque-producing operation.
6. Define stop conditions, discharge and lockout steps, observation roles, and recovery authorization. Never rely solely on software telemetry or a development-board reset as emergency protection.
7. Record configuration, instrument identity/setup, test conditions, anomalies, and evidence. Stop immediately for unexpected current, switching, temperature, noise, or mechanical behavior.

These are planning controls, not a substitute for institution-specific lab rules, qualified supervision, or a reviewed test-specific risk assessment.

## Hardware decision register

| Decision | Current state | Evidence or decision needed |
|---|---|---|
| MCU and development platform | Candidate: STM32G474RE / NUCLEO-G474RE | Confirm peripheral, timing, ADC, safety, availability, and tool support against requirements. |
| PWM peripheral | Open; HRTIM or another suitable timer is a candidate | Compare required waveform/update behavior, ADC trigger support, fault inputs, and gate-driver interface. |
| Inverter platform | Initial low-voltage commercial inverter/evaluation platform is the preferred validation direction; exact platform open | Select only after documented limits, interface, protection, and compatibility review. |
| Future custom inverter | Deferred pending design and safety justification | Complete design basis, schematic/layout review, protection analysis, and staged validation plan. |
| Motor | Not selected | Choose with documented electrical/mechanical data and feedback compatibility. |
| Rotor feedback | Open: encoder, Hall, or sensorless | Compare operating range, startup, accuracy needs, complexity, and fault behavior. |
| Current sensing | Open | Select topology and range after motor, inverter, bandwidth, ADC, and safety requirements are known. |
| DC source and bus limits | Open | Derive from selected hardware documentation and approved test envelope. |
| Gate driver and interlocks | Open | Establish compatible interface, safe defaults, fault handling, and independent shutdown. |
| Protection, grounding, and thermal design | Open | Complete reviewed electrical, thermal, and hazard analyses for actual components and setup. |
