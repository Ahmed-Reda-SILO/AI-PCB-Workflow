# How to use the Generic AI PCB Design Master Prompt

Start with [the master prompt](../prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md). Its configuration changes with the circuit; its stage structure stays reusable.

For a starting point, copy the [16-port DAQ configuration](../examples/16-port-daq.md) into the matching fields and supply your own circuit files.

## Prepare the circuit inputs

Supply the authoritative native schematic/project if available. A legible circuit image or PDF can also be used, but unclear junctions, hidden power pins, and labels must be resolved during transcription.

Gather the exact part and module identifiers, pinouts, mechanical drawings, package preferences, connector/mating-plug information, and board or enclosure constraints. Add supply/current requirements, important signal characteristics, fixed firmware pin assignments, and the selected fabricator's rules when known.

Keep unknown items visible as `UNSPECIFIED`. An AI assistant can organize the information and identify dependencies, but a photograph or approximate 3D model does not confirm a physical footprint.

## Fill in the configuration

| Prompt field | What to enter |
|---|---|
| `PROJECT_NAME`, `REVISION` | A new project name and traceable revision |
| `INPUT_FILES`, `AUTHORITATIVE_SOURCE` | The files that define the intended circuit |
| `SUPPLY_RAILS`, `CURRENT_REQUIREMENTS`, `SIGNAL_REQUIREMENTS` | Electrical requirements relevant to that circuit |
| `COMPONENT_POLICY`, `EXACT_PARTS_AND_MODULES` | Through-hole/SMD policy and exact package/module identities |
| `BOARD_DIMENSIONS`, `MOUNTING_AND_ENCLOSURE` | Size limits, fixed holes, access, and height restrictions |
| `PLACEMENT_REQUIREMENTS`, `KEEP_OUTS` | Required groups, connector positions, and restricted areas |
| `FABRICATOR`, `MIN_TRACK_CLEARANCE_DRILL` | Current manufacturing capabilities and required margins |
| `WORKFLOW_MODE` | `continuous` or `placement-review` |

The complete prompt contains additional fields for constraints and deliverables. Omit assumptions from other projects unless they apply to the new one.

## Run and review

1. Attach the circuit and reference files.
2. Submit the completed text between the prompt's start/end markers.
3. Check that the assistant has identified the circuit blocks and any genuinely missing information.
4. Inspect the placement preview at the selected checkpoint. Pay attention to connector housings, module spacing, cable direction, antenna restrictions, and soldering access.
5. Review the routed PCB, actual ERC/DRC findings, connection comparison, and any accepted exceptions.
6. Inspect the manufacturing exports as a set: copper, masks, outline, and drills should refer to the same checked revision.

An assistant without CAD access can prepare a brief or review information; that does not constitute a completed PCB export. The prompt explicitly requires actual tool use and honest reporting of incomplete steps.

## Expected deliverables

- An editable project with necessary symbols and footprints, BOM, and pin-to-net mapping.
- Placement/routing views and the actual board dimensions.
- Saved ERC/DRC and schematic/PCB connection evidence.
- Gerber and drill exports, fabrication notes, and a CAM review.
- A record of unresolved fit or engineering checks and the status of any review exports.

