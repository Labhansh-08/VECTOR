# Requirements

## Status definitions

- **Planned** — accepted as intended scope but not implemented.
- **Open** — an unresolved specification, approach, or acceptance detail requires a decision.
- **Implemented** — work exists but has not necessarily been verified. No requirement is currently in this state.
- **Verified** — objective evidence demonstrates satisfaction. No requirement is currently in this state.
- **Deferred** — explicitly postponed from the active scope.

All requirements below are **Planned** or **Open**. No requirement is Implemented or Verified. Verification methods describe future evidence, not completed work.

## Functional requirements

| ID | Description | Rationale | Status | Planned verification method |
|---|---|---|---|---|
| FR-001 | The control algorithm shall implement documented Clarke and Park transformations with explicit phase order, angle direction, units, and scaling conventions. | Prevent sign, scaling, and coordinate-frame errors. | Planned | Compare independent vector cases and randomized inputs against a separately derived mathematical reference; retain equations, inputs, and results. |
| FR-002 | The measurement path shall convert acquired phase-current signals to calibrated current values using documented offset, gain, polarity, and validity handling. | Current feedback is required for closed-loop control and protection. | Open | Review calibration procedure and compare injected/reference currents with recorded ADC codes and converted values across the approved range. |
| FR-003 | The control algorithm shall regulate d- and q-axis currents against bounded references and report saturation or invalid feedback conditions. | Current regulation is the inner FOC control function. | Planned | Run model-based and hardware-in-the-loop or bench response tests after plant and controller specifications are approved; retain reference, response, and timing data. |
| FR-004 | The system shall provide a speed-control function that produces a bounded current reference when the selected operating mode requires speed regulation. | Enables closed-loop speed operation while respecting current constraints. | Open | Compare measured speed response and current-reference limiting against approved operating cases and acceptance criteria. |
| FR-005 | The modulation path shall convert valid voltage commands to constrained three-phase PWM duty requests using the selected SVPWM conventions. | Connects the controller voltage command to inverter actuation. | Planned | Check sector selection, duty calculations, boundary cases, and timer output against an independent reference and approved limits. |
| FR-006 | The system shall obtain rotor electrical position and speed from a selected encoder, Hall-based, or sensorless approach and detect invalid or stale feedback. | FOC requires a usable rotor reference; alternatives have different limitations. | Open | Verify angle/speed against an independent reference over defined motion cases and exercise invalid-feedback detection. |
| FR-007 | The system shall define and implement controlled startup, enable, stop, and disable behavior for the selected sensing and power-stage arrangement. | Startup and stopping can involve distinct observability and safety conditions. | Open | Execute reviewed state-transition tests with recorded commands, states, PWM inhibit status, and measured response. |
| FR-008 | The system shall detect configured electrical, sensing, gate-driver, and execution faults and command the documented safe shutdown path. | Prevent or limit hazardous operation after fault detection. | Open | Inject approved simulated and hardware fault conditions; retain trigger, detection, shutdown, and recovery evidence. |
| FR-009 | The system shall validate configured parameters and reject or safely constrain values outside documented bounds. | Prevent invalid settings from producing unsafe or undefined behavior. | Planned | Exercise boundary, out-of-range, malformed, and cross-parameter cases; retain configuration and resulting state evidence. |
| FR-010 | The system shall expose selected control, measurement, timing, and fault telemetry with configuration and software identity context. | Supports debugging and reproducible analysis. | Planned | Capture representative telemetry and confirm signal meaning, units, timestamps, identity, and non-interference with control execution. |
| FR-011 | The PWM/timer interface shall provide the documented output polarity, update behavior, and safe disabled state required by the selected gate driver. | Incorrect output timing or polarity can damage hardware or create unsafe switching. | Open | Verify timer configuration and measure outputs with suitable isolated instrumentation before connecting a power stage. |
| FR-012 | The acquisition and control path shall synchronize current sampling and PWM updates according to a documented timing design. | Sampling phase and latency affect measurement quality and control behavior. | Open | Capture PWM, ADC trigger/conversion, and update timing; compare against approved timing requirements. |

## Non-functional requirements

| ID | Description | Rationale | Status | Planned verification method |
|---|---|---|---|---|
| NFR-001 | Time-critical control execution shall meet its documented deadline with measured worst-case execution time, interrupt latency, and jitter on the selected target. | Real-time timing is necessary for predictable regulation. | Open | Perform target-based timing analysis under representative worst-case load and preserve traces and build identity. |
| NFR-002 | Control and power-stage behavior shall be designed to fail to a documented safe state on critical faults, reset, invalid configuration, or loss of required feedback. | Safety must not depend on nominal operation alone. | Planned | Review hazard and fault analyses, then verify safe-state behavior through approved fault-injection procedures. |
| NFR-003 | Verification evidence shall be reproducible from identified requirements, test procedures, input data, configuration, tool versions, and firmware/model revisions. | Enables review and repeatable engineering conclusions. | Planned | Audit a completed verification package for traceability and repeatability by an independent reviewer. |
| NFR-004 | Engineering claims shall be supported by traceable calculations, measurements, or simulation evidence; candidate selections and unknowns shall remain clearly identified. | Avoids unsupported specifications and conclusions. | Planned | Review documentation and artifacts for provenance, assumptions, and evidence links. |
| NFR-005 | Firmware and hardware interfaces shall document units, ranges, sign conventions, timing, ownership, and invalid-data behavior. | Reduces integration ambiguity and interface defects. | Planned | Conduct interface review and verify representative boundary and invalid-data cases. |
| NFR-006 | Hardware validation shall begin with a low-voltage, current-limited setup incorporating motor securing, gate-driver interlocks, hardware overcurrent protection, and reliable emergency shutdown. | Reduces foreseeable hazards during initial energization. | Planned | Approve a written setup and safety checklist; inspect and function-check protections before controlled energization. |
| NFR-007 | Electrical ratings and operating limits shall be derived from selected component datasheets, design analysis, and review rather than assumed. | Avoids overstress and unsupported operating conditions. | Planned | Review the released design basis and component-limit calculations before hardware testing. |
| NFR-008 | Control parameters and configuration changes shall be identifiable, bounded, and recoverable to an approved known configuration. | Supports safe operation and repeatable tests. | Planned | Review configuration records and exercise approved load, validation, and recovery procedures. |
| NFR-009 | Measurement and instrumentation procedures shall account for isolation, grounding, probe ratings, common-mode limits, and stored energy. | Prevents unsafe measurements and misleading observations. | Planned | Review instrument/setup plan and checklist before each applicable bench test. |
| NFR-010 | Diagnostic and communication activity shall not violate real-time deadlines or weaken fault shutdown behavior. | Observability must not compromise control or safety. | Planned | Compare timing and shutdown evidence with and without representative diagnostic load. |

## Traceability

| Requirement ID | Planned test coverage |
|---|---|
| FR-001 | TC-001, TC-002 |
| FR-002 | TC-004 |
| FR-003 | TC-005 |
| FR-004 | TC-006 |
| FR-005 | TC-003, TC-009 |
| FR-006 | TC-007 |
| FR-007 | TC-008 |
| FR-008 | TC-010 |
| FR-009 | TC-011 |
| FR-010 | TC-015 |
| FR-011 | TC-009, TC-010 |
| FR-012 | TC-009 |
| NFR-001 | TC-014 |
| NFR-002 | TC-010 |
| NFR-003 | TC-016 |
| NFR-004 | TC-016 |
| NFR-005 | TC-001, TC-004, TC-007, TC-011 |
| NFR-006 | TC-008, TC-010, TC-013 |
| NFR-007 | TC-010, TC-013 |
| NFR-008 | TC-011 |
| NFR-009 | TC-004, TC-009, TC-013 |
| NFR-010 | TC-014, TC-015 |

Coverage identifies planned evidence paths, not completed verification. A test may cover only part of a requirement; any residual coverage must be recorded when detailed procedures are developed. The test inventory and procedures are maintained in [Testing](TESTING.md). Requirement status shall be updated only when evidence and review support the change; the current foundation makes no implementation or verification claim.
