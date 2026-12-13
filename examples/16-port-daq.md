# 16-port DAQ example

[Watch the design walkthrough](https://www.youtube.com/watch?v=vrmiRPVxdkQ) · [Open the master prompt](../prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md)

Copy these fields into section 1 of the master prompt. Complete the remaining fields from your schematic, module drawings and fabrication rules. Treat the dimensions as a target for this example.

```text
PROJECT_NAME: 16-port DAQ carrier
APPLICATION: Sequential acquisition of conditioned analog sensor signals
INPUT_FILES: UNSPECIFIED
AUTHORITATIVE_SOURCE: UNSPECIFIED
EDA_SOFTWARE: KiCad
WORKFLOW_MODE: continuous
EXACT_PARTS_AND_MODULES: Seeed Studio XIAO nRF52840 Sense Plus, CD74HC4067 module (verify module revision and header orientation)
SIGNAL_REQUIREMENTS: 16 multiplexed inputs, voltage range, bandwidth and per-channel sample rate UNSPECIFIED
CRITICAL_CIRCUIT_REQUIREMENTS: Preserve antenna keepout and USB-C access. Verify settling after channel selection.
FIRMWARE_PIN_ASSIGNMENTS: UNSPECIFIED
COMPONENT_POLICY: Through-hole connectors and passives
```

## Layout and verification instructions

1. Target a 75 × 60 mm two-layer board. Align S1–S16 along one edge and group each port with its associated passives.
2. Document the connector pinout, multiplexer channel, select code and firmware index for every port. Verify the common output reaches the intended ADC input.
3. Review the example 10 kΩ resistor and optional capacitor against the source impedance and required bandwidth. Recalculate or remove them when the sensor interface changes.
4. Check the usable voltage range, scan timing and ADC settling for the selected devices. Flag any requirement for simultaneous sampling before choosing this architecture.
5. Compare schematic and layout connectivity, inspect ERC and DRC reports, then check the Gerber and drill files together in a CAM viewer.

For a new application, replace the input circuit requirements first. See the [application guide](../README.md#4-adapting-the-workflow).
