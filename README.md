# From Schematic to Gerber: A Reusable AI-Assisted PCB Workflow

![Reusable AI-assisted PCB workflow](docs/assets/workflow-banner.png)

**A practical guide to using the [Generic AI PCB Design Master Prompt](prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md), followed by a worked 16-FSR board example.**

Prepared by **Dr. Ahmed Reda Mohamed**.

[Start with the prompt](prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md) · [How to use it](docs/using-the-master-prompt.md) · [16-FSR example](#3-worked-example-16-fsr-sensor-board)

## 1. What the reusable master prompt does

The prompt turns a circuit brief into a structured sequence of engineering tasks:

**Schematic → Footprint verification → Placement → Routing → ERC/DRC → Gerber and drill files.**

It specifies the inputs, constraints, review points, checks, and deliverables for each stage. To use it with another circuit, change the project configuration and supply that circuit's source material. The workflow still requires access to suitable EDA tools, part information, and engineering review.

| Stage | What the prompt asks for | Reviewable output |
|---|---|---|
| Schematic | Capture or inspect the circuit and map pins to nets | Editable schematic, BOM, connection table, ERC report |
| Footprints | Compare pin numbering, packages, dimensions, and mating parts | Footprint assignments and documented fit assumptions |
| Placement | Arrange components around mechanical and electrical constraints | Upright placement preview and actual board dimensions |
| Routing | Apply net classes and route the required connections | Routed PCB and copper-layer views |
| Verification | Compare schematic/PCB connections and inspect ERC/DRC results | Saved reports, counts, and justified exceptions |
| Manufacturing export | Export and inspect the final layers and holes together | Gerbers, drill files, fabrication notes, and CAM preview |

AI assists requirements, design data, revisions, and tool automation. EDA and routing software perform the associated design operations and checks. The prompt requires those contributions and results to be reported accurately.

## 2. Use the prompt with your own circuit

1. Open [Generic_AI_PCB_Design_Master_Prompt_V01.md](prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md).
2. Fill in the **Project configuration**: circuit sources, exact parts, supply/current requirements, packages, dimensions, connector positions, keepouts, and fabrication constraints. Leave unknown fields as `UNSPECIFIED`.
3. Attach your schematic/project and the relevant part drawings or datasheets. Copy the text between **MASTER PROMPT START** and **MASTER PROMPT END** into your AI assistant.
4. Choose `continuous` to proceed through the workflow, or `placement-review` to inspect the proposed arrangement before routing.
5. Review the actual output files and saved checks. Resolve the remaining physical-fit or design issues before manufacturing.

Here is a short instruction to send with your completed prompt:

```text
Use the attached Generic AI PCB Design Master Prompt with my circuit files.
Preserve the stated circuit connections and component packages.
Follow the configuration and selected review mode.
Produce the editable project, verification reports, and fabrication exports.
Report assumptions, completed checks, and unresolved items accurately.
```

The [usage guide](docs/using-the-master-prompt.md) explains which inputs to prepare and what to review at each step.

## 3. Worked example: 16-FSR sensor board

The example applies this workflow to a carrier for 16 force-sensitive resistors, a Seeed Studio XIAO nRF52840 Sense Plus, and a CD74HC4067 multiplexer module.

The complete example package, including native KiCad files, reference 3D models, verification reports, and manufacturing exports, is prepared for a separate upload.

## Author and attribution

**Dr. Ahmed Reda Mohamed** · [GitHub](https://github.com/Ahmed-Reda-SILO) · [Engineering Nexus](https://engineeringnexus.org/) · [YouTube channel](https://www.youtube.com/channel/UCA4NoIk7sj-UVAVBF2z9xQw)

See [NOTICE.md](NOTICE.md) for authorship, asset provenance, and the current licensing status. Citation metadata is provided in [CITATION.cff](CITATION.cff).
