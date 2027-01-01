# 15V DC Power Supply using LM7815
**Category:** Academic / project work  
**Status:** Documentation scaffold — implementation and test evidence not yet available

## Problem Statement
Document a low-voltage regulated supply design using an LM7815 only after the complete circuit and component ratings are verified.

## Objectives
- Document rectification, filtering, regulation, and output stages.
- Verify component values and current requirements.
- Describe safe testing and loading procedures.
- Avoid unverified electrical measurements or specifications.

## Working Principle
The LM7815 is a fixed positive-voltage regulator intended for a suitable input voltage range and thermal conditions. Exact input-source, filter, protection, and heat-sinking requirements must come from the verified schematic and regulator documentation.

## System Architecture
```mermaid
flowchart LR
  A[DC or Rectified AC Input] --> B[Input Protection / Polarity Stage]
  B --> C[Input Filter]
  C --> D[LM7815 Regulator]
  D --> E[Output Filter]
  E --> F[15 V Output]
```

## Hardware Requirements
Not yet verified. The following must be confirmed from the actual design:
- Source and input voltage
- Rectifier stage, if used
- Input and output capacitors
- Current limit and protection
- Heat sinking
- Load and output connector

## Circuit Diagram
Not yet available. The final schematic must show all stages and component values.

## Testing Procedure
1. Inspect all parts and polarity with power disconnected.
2. Verify the input stage against its documented voltage limit.
3. Energize briefly with no load and measure output only with appropriate test equipment.
4. Add load only if the regulator and heat dissipation are verified.
5. Observe temperature and shutdown behavior where safely possible.

**Test results:** None published.

## Applications
- Educational regulated DC supply demonstrations
- Low-voltage laboratory and sensor circuits
- Analog/electronic subsystem practice

## Safety
Do not assume direct mains operation. Use appropriately rated isolation, fusing, enclosure, and heat management. Disconnect power before changing wiring.

## Limitations
- No verified schematic, BOM, measured input/output data, or thermal observations are currently available.
- The LM7815 data sheet and actual heatsink/load conditions must be consulted for implementation.

## Troubleshooting
- Check input polarity and supply limit.
- Verify capacitor voltage ratings and orientation.
- Check regulator pinout against the selected package.
- Investigate thermal shutdown if temperature or load is excessive.

## Future Scope
- Add an accurate schematic and BOM.
- Add line/load testing observations.
- Add thermal measurements from a documented setup.

## Roadmap
- [ ] Verify complete circuit
- [ ] Publish component ratings and BOM
- [ ] Add schematic
- [ ] Record safe no-load and load tests

## Changelog
- **Initial:** Repository created with an evidence-safe project description.
