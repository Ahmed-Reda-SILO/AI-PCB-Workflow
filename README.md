# From Schematic to Gerber: A Reusable AI-Assisted PCB Workflow

![Reusable AI-assisted PCB workflow](docs/assets/workflow-banner.png)

Start with the [generic PCB design master prompt](prompts/Generic_AI_PCB_Design_Master_Prompt_V01.md), then follow a **16-port data acquisition (DAQ)** example from schematic review to manufacturing export.

[▶ Watch the 94-second demonstration](https://www.youtube.com/watch?v=vrmiRPVxdkQ) · [Research platform](https://research-platform-eta-two.vercel.app/) · [Usage guide](docs/using-the-master-prompt.md) · [DAQ configuration](examples/16-port-daq.md)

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

## 3. Worked example — 16 sensor input ports

The demonstration follows a **75 × 60 mm, two-layer carrier**. A CD74HC4067 module selects one of sixteen analog input ports (S1–S16) at a time. The selected signal goes to the ADC on a Seeed Studio XIAO nRF52840 Sense Plus. The ports share one measurement path.

[Use the example configuration](examples/16-port-daq.md) to adapt the master prompt. The video shows how to align the connectors, group the passives, preserve USB and antenna clearance, and route both copper layers.

| Video chapter | What to inspect |
|---|---|
| [00:00 · Applications](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=0s) | Identify the sensor interface each application needs. |
| [00:10 · Schematic](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=10s) | Trace each port through the multiplexer to the ADC. |
| [00:24 · Placement](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=24s) | Check connector access and module orientation. |
| [00:50 · Routing](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=50s) | Inspect trace widths, clearances and the antenna keepout. |
| [01:09 · Verification](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=69s) | Compare the schematic and PCB connections and review the design rules. |
| [01:20 · Fabrication](https://www.youtube.com/watch?v=vrmiRPVxdkQ&t=80s) | Review Gerber layers and drill alignment before ordering. |

The video reports zero DRC violations and zero unconnected pads for the illustrated layout. These checks cover layout rules and connectivity. Sensor performance and electrical safety require separate validation.

## 4. Adapting the workflow

| Application | What changes in the design brief |
|---|---|
| ECG and EEG | Specify the biopotential front end, patient protection, isolation and channel timing. |
| PPG and spectroscopy | Define the light source, detector readout, gain and acquisition timing. |
| Prosthetic arms and legs, gait analysis and smart insoles | Define sensor excitation, calibration, connector placement and scan rate. |
| Air and water quality | Specify the probe interface, signal range, calibration and environmental protection. |

These are potential uses of the workflow. Each requires a suitable interface. The example carrier has not been validated for direct patient connection.

This repository provides the prompt, documentation and example brief. Native KiCad projects, test reports and production files are outside this release.

## Author and attribution

**Dr. Ahmed Reda Mohamed** · [GitHub](https://github.com/Ahmed-Reda-SILO) · [Engineering Nexus](https://engineeringnexus.org/) · [YouTube channel](https://www.youtube.com/channel/UCA4NoIk7sj-UVAVBF2z9xQw)

See [NOTICE.md](NOTICE.md) for authorship, asset provenance, and the current licensing status. Citation metadata is provided in [CITATION.cff](CITATION.cff).
