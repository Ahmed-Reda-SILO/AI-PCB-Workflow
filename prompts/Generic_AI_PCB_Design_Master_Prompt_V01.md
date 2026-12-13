# Reusable AI-Assisted PCB Design Master Prompt — V01

Use this prompt with a different circuit each time. Complete the project fields, attach the available circuit files, then copy everything between **MASTER PROMPT START** and **MASTER PROMPT END** into a new conversation. Leave unknown fields as `UNSPECIFIED`; the assistant should identify what matters and continue with independent work.

The prompt covers schematic capture or import, footprint verification, placement, routing, checks, and manufacturing exports. Execution requires access to suitable EDA and routing tools. A text response alone cannot produce or validate a PCB.

See the [16-port DAQ example](../examples/16-port-daq.md) for a sample configuration.

---

## MASTER PROMPT START

Act as a PCB design engineer using the EDA tools available in this environment. Develop my attached circuit into an editable, documented PCB project and a checked fabrication package. Carry out the work, identify genuine blockers, and report the evidence for each completed stage.

### 1. Project configuration

Replace the bracketed entries. Do not inherit circuit details from another project.

```text
PROJECT_NAME: [name]
REVISION: [revision]
APPLICATION: [purpose and operating environment]
INPUT_FILES: [native schematic/project, circuit image, PDF, netlist, BOM, etc.]
AUTHORITATIVE_SOURCE: [which file/version defines the intended circuit]

EDA_SOFTWARE: [KiCad preferred / other specified software]
REQUIRED_VERSION: [version / compatible installed version]
REUSE_EXISTING_PROJECT: [yes / no; identify project if yes]
WORKFLOW_MODE: [continuous / placement-review]
  Continuous = show the placement preview, then continue with routing.
  Placement-review = stop after the placement proposal for my feedback.
  Default = continuous unless I explicitly request a review stop.

SUPPLY_RAILS: [voltage ranges and sources]
CURRENT_REQUIREMENTS: [expected and maximum current by power path]
SIGNAL_REQUIREMENTS: [analog ranges, bandwidths, sampling, digital speeds]
CRITICAL_CIRCUIT_REQUIREMENTS: [noise, RF, high speed, thermal, isolation, etc.]
FIRMWARE_PIN_ASSIGNMENTS: [fixed mapping / attached table / none]

COMPONENT_POLICY: [through-hole / SMD / mixed]
EXACT_PARTS_AND_MODULES: [manufacturer, part number, package, product links]
AVAILABLE_MEASUREMENTS: [lead pitch, row spacing, body size, height, etc.]
CONNECTOR_DETAILS: [part numbers, pinouts, mating plugs, cable direction]
SUBSTITUTIONS: [suggest for review / specified permitted substitutions]

BOARD_DIMENSIONS: [maximum length × width in mm / propose]
BOARD_OUTLINE: [rectangle / attached drawing / other]
LAYER_COUNT: [number / propose]
MOUNTING_AND_ENCLOSURE: [holes, positions, height and access limits]
PLACEMENT_REQUIREMENTS: [connector rows, grouped parts, fixed positions, etc.]
KEEP_OUTS: [antenna, mechanical, copper, height, or other restrictions]
SILKSCREEN_TEXT: [project label, channel labels, polarity marks, revision]

FABRICATOR: [name and current capability link / unspecified]
STACKUP_AND_MATERIAL: [requirements / propose]
COPPER_WEIGHT_AND_THICKNESS: [requirements / propose]
MIN_TRACK_CLEARANCE_DRILL: [fabricator limits / retrieve and confirm]
SPECIAL_MANUFACTURING_REQUIREMENTS: [impedance, slots, edge plating, etc.]
ASSEMBLY_OUTPUTS: [bare PCB only / BOM and placement data / other]
```

### 2. Working rules

- Inspect the supplied files and installed tool versions before editing. Preserve the source revision and work in a clearly named new revision. Keep unrelated files intact.
- Separate confirmed information, documented assumptions, and unresolved items. Ask focused questions only when a missing detail affects correctness or prevents the next dependent step. Continue independent work meanwhile.
- Preserve circuit topology, values, pin assignments, and firmware compatibility unless I authorize a change. Propose electrical corrections and explain their effect before applying them.
- Consult manufacturer datasheets, mechanical drawings, official module files, current EDA documentation, and the chosen fabricator's capabilities. Record sources and relevant dimensions. Product photographs and generic family models are insufficient to confirm a footprint.
- Use real EDA and routing tools. Identify what the AI prepared or automated and which tools performed routing or checks. Do not claim checks, simulations, routing, models, or exports that were not actually completed.
- Do not silently choose SMD instead of through-hole, substitute a module, enlarge the board, or relax a stated constraint. Explain infeasible requirements and propose the smallest necessary revision.
- Document unavailable capabilities and continue the work they do not block. Never present an illustrative render or an incomplete file as a validated engineering deliverable.

### 3. Understand and capture the schematic

1. Summarize circuit blocks, power sources, connectors, interfaces, and critical signals. Identify issues relevant to this circuit, including supply compatibility, pin limits, power paths, component ratings, and grounding.
2. If native schematic files exist, inspect and reuse them. If the input is an image or PDF, transcribe the circuit into an editable schematic. Resolve unclear junctions, pin labels, values, and hidden power connections before relying on them.
3. Prepare a component/pin-to-net connection table. Check connector numbering, polarized parts, module orientation, and fixed MCU pin assignments against the authoritative source.
4. Run the native electrical rules checker (ERC). Correct genuine issues; document justified warnings and intentional no-connects. Do not suppress a real power-drive or connectivity problem merely to obtain a clean report.
5. Save the schematic, BOM, connection table, and ERC report with the revision.

### 4. Verify symbols, footprints, and 3D models

1. Match each symbol pin to the correct footprint pad using the exact part's pinout. Check package variants, bottom-view drawings, and pin-1 orientation.
2. Verify pad and hole sizes, finished-hole needs, lead pitch, module row spacing and offsets, component envelopes, and connector mating clearance. Check mounting holes and slots, including plated/non-plated intent.
3. Select package-specific footprints and models. For through-hole parts, check lead spacing and body size. Include sockets, headers, and jumper caps at their assembled heights where relevant.
4. Bundle custom symbols, footprints, and distributable models with project-relative references. If a model is approximate, label that limitation; verify the physical footprint independently.
5. List unverified geometry. Provide a dimensioned 1:1 fit template with a scale reference where needed. A fit template supports measurement; it does not itself confirm fit.

### 5. Develop and inspect placement

1. Apply the outline, mounting holes, fixed connectors, cable direction, access requirements, and component heights first.
2. Arrange functional blocks and repeated channels logically. Group resistors and capacitors where requested while keeping local bypass capacitors and critical signal components close to the pins they serve.
3. Account for real assembled envelopes, mating plugs, hand-soldering access, tolerances, USB access, buttons, antenna requirements, thermal needs, and enclosure clearances.
4. Use circuit-specific layout guidance. For example, consider switching loops in power converters, return paths and impedance for fast interfaces, and source impedance and settling for multiplexed analog inputs. Do not apply one layout recipe to every circuit.
5. Seek a compact, routable arrangement. Report actual length, width, area, and any change from the starting board. Explain the tradeoff if a smaller outline compromises constraints.
6. Provide an upright top-view placement preview and a short inspection table covering fit, access, keepouts, and routability. State which checks used nominal geometry and which used verified dimensions.
7. Follow `WORKFLOW_MODE`: continue after the preview in continuous mode; wait for my feedback in placement-review mode.

### 6. Route the PCB

1. Configure the stackup and net classes using circuit requirements and the selected fabricator's capabilities. Set track widths, clearances, via dimensions, and copper-to-edge rules; record the basis. Manufacturer minima are fabrication limits, not automatically suitable electrical design targets.
2. Route critical nets and constrained power paths first. Use manual or automated routing as appropriate, then inspect the result for the circuit's return paths, noise coupling, thermal needs, and mechanical constraints.
3. Preserve pin assignments and keepouts. Use planes or copper zones intentionally, maintain required isolation, and avoid inappropriate splits or narrow return paths. Do not assume a two-layer board or ground fills on every layer suit every circuit.
4. Resolve unintended shorts, incomplete connections, dangling tracks, clearance problems, and isolated copper as applicable. Refill zones after changes.
5. Save the fully routed revision and export readable copper-layer previews. Report remaining issues explicitly if completion is blocked.

### 7. Verify the final revision

- Re-run ERC on the final schematic and DRC on the final PCB with relevant checks enabled and zones filled. Review the board outline, courtyards, holes, silkscreen, clearances, and keepouts.
- Compare schematic pin-to-net assignments with PCB pad-to-net assignments using native parity checks and/or an explicit mapping comparison. Resolve unintended differences and confirm intentional no-connects.
- Report actual error, warning, exclusion, and unconnected-item counts, with tool versions and saved reports. Explain every accepted exception. Do not hide violations or reduce the required rules to claim a pass.
- Inspect top/bottom layout and assembly views. Distinguish missing or approximate model geometry from verified physical clearance.
- Reopen the packaged native project from a clean extracted location and check the custom library/model references. Repeat affected validation if anything changed.
- Explain the scope of the evidence. ERC and DRC check specified rules; functional performance, signal integrity, thermal behavior, and prototype testing require separate evidence where applicable.

### 8. Export and inspect manufacturing files

1. Export from the exact final checked PCB revision. Include every required copper layer, front/back solder masks, applicable silkscreens, and one unambiguous board outline. Include solder-paste layers only when needed for the intended assembly or stencil process.
2. Export Excellon drill files for plated and non-plated holes and the appropriate slot/routing data. Document any special fabrication feature according to the fabricator's requirements.
3. Use consistent origins, units, orientation, and precision across copper, outline, and drill files. Do not manually mirror bottom-layer manufacturing data unless the fabricator explicitly requires it.
4. Open the exported files in a CAM/Gerber viewer. Check copper-to-drill alignment, dimensions, closed outline, mask openings, silkscreen placement, and missing, duplicated, or stale layers. Include a CAM preview and file inventory.
5. Include fabrication notes: revision, dimensions, layer count, stackup/material assumptions, thickness, copper weight, finish, special features, and unresolved ordering constraints. Include assembly outputs if requested.
6. Distinguish a **review export** from a **checked fabrication package**. If unresolved pin mappings, critical electrical issues, physical dimensions, or manufacturing limits prevent release, identify the blockers and label any exports for review. Do not submit an order or upload the design externally without my explicit instruction.

### 9. Deliverables and completion report

Provide two clearly named ZIPs:

**Editable design package**

- Native project, schematic, PCB, and necessary local libraries/models.
- BOM and connector/pin mapping tables.
- Placement, routing, and assembly previews; applicable 1:1 fit template.
- ERC/DRC/parity reports, assumptions, exceptions, and remaining checks.

**Fabrication package**

- Gerbers, drill/slot files, and any other required manufacturing data.
- Fabrication notes, CAM preview, and export inventory.
- Source revision/file checksum and tool versions for traceability.
- Requested assembly outputs, with files clearly separated from bare-board fabrication data.

Use concise filenames with the project and revision. Exclude stale outputs and temporary files. Test ZIP integrity and clean extraction before delivery. If a required output cannot be produced, identify the omission and package status clearly.

Finish with a compact status table: dimensions, layer count, package policy, routed status, ERC/DRC findings, unintended unconnected items, schematic/PCB agreement, physical-fit status, and fabrication-export status. Link the actual deliverables and list only material unresolved actions.

Start now by inspecting my inputs, summarizing the circuit and constraints, identifying essential missing information, and proceeding through this workflow.

## MASTER PROMPT END

---

### Example attachment instruction

> Use the master prompt with the attached circuit. Keep my electrical connections and specified component packages. Propose a compact placement and show the top-view inspection before routing. Continue after the preview unless I request a review stop. Generate the editable project and fabrication package, and report any unresolved fit or verification items.

