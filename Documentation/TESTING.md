# Verification Strategy and Test Inventory

## Strategy

Verification should progress from independent mathematical references to software/model tests, simulation, target timing evaluation, and controlled low-voltage hardware tests. Hardware work is conditional on a reviewed design and safety procedure. No test result or acceptance threshold is claimed here.

Before a test is run, define the procedure, configuration, input cases, equipment or model identity, safety controls, acceptance criteria, data capture, and required reviewer. Criteria must be derived from approved requirements and design analysis rather than invented in this inventory. Preserve raw evidence and enough version/configuration metadata to reproduce the result.

Every listed test initially has status **Not Run**. Evidence prerequisites are listed for every test; a prerequisite is not evidence that the test has run or passed.

## Initial test inventory

| Test ID | Scope | Planned method | Evidence required before execution | Status |
|---|---|---|---|---|
| TC-001 | Clarke and Park transforms | Compare documented conventions and representative plus randomized vector cases against independent mathematical references. | Approved transform equations, phase/angle conventions, independent reference, input vectors, and expected-value method. | Not Run |
| TC-002 | Inverse transforms | Check inverse Clarke/Park relationships and round-trip behavior against independent calculations over defined angle and vector cases. | Approved scaling and angle conventions, independent equations, and reproducible test vectors. | Not Run |
| TC-003 | SVPWM sectors and duties | Exercise sector selection, boundary cases, duty calculations, and legal output constraints against an independent reference. | Selected modulation convention, command/bus definitions, approved constraints, and reference calculations. | Not Run |
| TC-004 | Current-sensor scaling and calibration | Verify offset, polarity, gain, linearity/range handling, and calibration process using a traceable safe source or method. | Selected sensor/ADC chain, calibration procedure, equipment suitability, documented ranges, and approved setup. | Not Run |
| TC-005 | Current-loop response | Evaluate d/q tracking, stability-related behavior, saturation handling, and measured timing in an appropriate model and later controlled setup. | Motor/inverter model or documented plant, approved controller design and criteria, current limits, instrumentation, and safety review. | Not Run |
| TC-006 | Speed-loop response | Evaluate reference changes, disturbance response where applicable, current limiting, and stopping behavior. | Selected motor/feedback, approved operating envelope and criteria, control design, and reviewed test procedure. | Not Run |
| TC-007 | Rotor-position feedback | Compare reported angle/speed and validity detection to an independent reference over defined motion and fault cases. | Selected encoder/Hall/sensorless approach, calibration/alignment procedure, reference method, and operating cases. | Not Run |
| TC-008 | Startup and stopping | Exercise state transitions, enable/disable, startup conditions, stop behavior, and inhibit/recovery logic. | Approved state machine, selected feedback and power stage, reviewed safety procedure, and defined stop conditions. | Not Run |
| TC-009 | PWM timing and ADC synchronization | Capture PWM edges, ADC triggers/conversion timing, update behavior, and sample placement. | Selected timer/ADC configuration, timing design, target identification, suitable instrumentation, and safe output setup. | Not Run |
| TC-010 | Fault injection and shutdown | Inject approved software-simulated and hardware fault cases; verify detection, safe output, latching, and recovery policy. | Fault analysis, approved thresholds and procedures, verified shutdown path, current-limited setup, and emergency plan. | Not Run |
| TC-011 | Parameter boundaries | Check valid endpoints, invalid values, interactions, and behavior on load or update. | Parameter definitions, units, approved bounds, validation rules, and known-good configuration. | Not Run |
| TC-012 | Simulation-to-hardware correlation | Compare selected signals and response features between a validated simulation and controlled hardware observations. | Identified model and assumptions, hardware configuration, measurement plan, comparable operating cases, and correlation criteria. | Not Run |
| TC-013 | Thermal and electrical behavior | Observe temperatures, bus/current behavior, switching behavior, and protection under approved staged operating cases. | Selected component limits, reviewed thermal/electrical analysis, calibrated measurement setup, safety controls, and operating envelope. | Not Run |
| TC-014 | Real-time execution and timing | Measure worst-case execution, interrupt latency/jitter, and deadline behavior under representative diagnostic and control load. | Selected target/build, documented timing budget, instrumentation method, representative workload, and acceptance criteria. | Not Run |
| TC-015 | Telemetry and diagnostic validation | Verify selected control, measurement, timing, and fault telemetry for signal meaning and units, timestamp or sampling context, configuration and firmware identity, fault-code reporting, and behavior under representative diagnostic and communication load. | Approved telemetry dictionary and units, timestamp/sampling-context definition, configuration and firmware identity scheme, fault-code definitions, representative workload plan, and a reviewed method to capture telemetry and assess timing and shutdown behavior. | Not Run |
| TC-016 | Verification evidence reproducibility and provenance audit | Audit completed verification packages for requirement and test identifiers, firmware/model revision, tool versions and configurations, input data and test conditions, raw results and report locations, and traceability between engineering claims and supporting evidence. | A completed verification package, applicable requirement/test baseline, revision and tool/configuration records, input/test-condition records, raw-result and report index, and audit checklist linking claims to evidence. | Not Run |

## Requirement-to-test traceability

| Requirement ID | Planned verification tests |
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

Traceability identifies intended evidence paths, not completed verification. A test may cover only part of a requirement; any residual coverage must be recorded when detailed procedures are developed.
