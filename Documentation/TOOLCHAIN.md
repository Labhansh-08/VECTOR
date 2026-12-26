# Toolchain and Engineering Workflows

## Tool status

This repository does not establish that any tool is installed, selected, or validated specifically for VECTOR. Candidate and possible tools below require evaluation. No selected or installed-and-verified tool is currently recorded.

| Category | Candidates / possible tools | Status and evaluation need |
|---|---|---|
| Firmware development | STM32CubeIDE, STM32CubeMX; C toolchain | Candidates only. Evaluate target support, generated-project reviewability, compiler diagnostics, debug workflow, reproducible builds, and version control practices. |
| MCU peripherals | STM32 HRTIM or another suitable timer; STM32 CORDIC where appropriate | Candidate capabilities only. Verify against actual device documentation, control timing, numerical needs, and safety interface. |
| Control modeling | MATLAB/Simulink, if available and appropriate | Possible tools only. Evaluate licensing/access, model fidelity, repeatability, and ability to validate against independent references. |
| Circuit simulation | LTspice | Possible tool only. Evaluate suitability for selected power-stage questions and model availability; no VECTOR model exists. |
| PCB design | KiCad | Possible tool only. Evaluate library provenance, design-rule workflow, and manufacturing outputs; no VECTOR schematic or PCB exists. |
| Analysis and automation | Python for analysis, plotting, and test automation | Possible tool only. Select an environment and dependency/reproducibility approach if needed. |
| Measurement | Oscilloscope, current/voltage probes, appropriate isolated or differential instrumentation, and safe programmable supply | Requirements-driven category; no specific equipment is selected or verified. Check ratings and procedure for each test. |
| Collaboration and versioning | Git and GitHub | Potential project tools; repository status alone does not establish a configured or validated workflow for engineering artifacts. |

## Possible workflows

### Firmware

If a suitable MCU is selected, evaluate a C-based workflow with STM32CubeIDE and STM32CubeMX as candidates. Record device and tool versions, configuration inputs, generated versus authored artifacts, compiler flags, build identity, and test evidence. Review generated code and peripheral configuration rather than treating generation as verification.

### Modeling and simulation

Use MATLAB/Simulink only if available and appropriate, or another justified modeling approach. Keep assumptions, motor and inverter parameters, solver/settings, input data, and model revision with results. Independently validate the mathematical transform and modulation calculations. LTspice may be evaluated for circuit behavior after a circuit design exists; it does not replace hardware safety review or empirical verification.

### PCB

KiCad may be evaluated for a future schematic and board workflow. A released design would need reviewed libraries and footprints, design rules appropriate to actual electrical conditions, manufacturing outputs, and independent design review. No design artifacts currently exist.

### Analysis and test automation

Python may be used for independent references, plotting, data reduction, and test automation. Preserve environment details, input datasets, scripts, and output provenance so results can be reproduced. Do not treat generated outputs as proof without method review.

### Measurement and collaboration

Select measurement equipment and setup based on the actual voltage, current, bandwidth, isolation, and common-mode requirements. Record instrument configuration and calibration status where applicable. Git/GitHub may support review and artifact history; define a project workflow before relying on it for baselining or release evidence.

## Evaluation and selection record

Before a candidate becomes selected, record the decision owner/reviewer, requirements addressed, compatibility evidence, version/license/access considerations, risks, and a validation plan. Before calling a tool installed and verified for VECTOR, record the tested version, environment, exact smoke-test procedure, and result. There are currently no such records.
