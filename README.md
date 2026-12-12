
# LM2596 Simple Buck Converter

A KiCad-based PCB design for a non-isolated DC-DC step-down (buck) converter built around the **LM2596 switching-regulator family.**

This repository brings together the converter design files, supporting documentation, and manufacturing exports. It is intended as an electronics and PCB-design project demonstrating schematic capture, component/footprint selection, PCB layout, design-rule review, and preparation of fabrication data.

**Important:** The exact input range, output-voltage setting, continuous output-current capability, and thermal limits of this particular board must be taken from its final schematic, bill of materials (BOM), component ratings, and hardware measurements. The LM2596 family headline ratings are not automatically the ratings of the completed PCB.

## Project report

The full project report is available here: [LM2596 Buck Converter Project Report (PDF)](Documentation/LM2596_Buck_Converter_Project_Report.pdf). It explains the converter operation, PCB workflow, verification scope, manufacturing checks, and recommended hardware validation.

## Project overview
A buck converter reduces a DC input voltage to a lower DC output voltage by rapidly switching the regulator's internal power switch. An inductor, catch diode, and capacitors transfer and smooth energy, while the feedback network controls the output voltage.
```mermaid
flowchart LR
    A[DC input] --> B[Input filtering]
    B --> C[LM2596 switching regulator]
    C --> D[Inductor and catch-diode stage]
    D --> E[Output filtering]
    E --> F[Regulated DC output]
    F -. feedback .-> C
```

## Main design information

|Item  |  Description|
|------|-------------|
|Project  |  LM2596 Simple Buck Converter|
|Converter topology  |  Non-isolated DC-DC step-down (buck)|
|Main regulator  |  LM2596 family|
|Design software  |  KiCad|
|PCB design  |  Schematic capture and PCB layout|
|Capacitor footprint note  |  1206 SMD capacitor footprints were used in the design; verify each part's value, voltage rating, dielectric, and effective capacitance under DC bias|
|Supporting outputs  |  Design/verification documentation and Gerber-related manufacturing files|

## LM2596 family reference data

The Texas Instruments LM2596 datasheet describes a 150 kHz fixed-frequency regulator family with a 3 A output-current rating and an input-voltage range up to 40 V. The family includes fixed-output and adjustable versions; the adjustable version is specified for 1.2 V to 37 V. These are **device-family specifications**, not a guarantee that this PCB can operate at every point in those ranges. The selected IC variant, diode, inductor, capacitors, copper, connector, cooling, and layout determine the usable board limits.

## How the converter works

**1. Switch ON:** The LM2596 internal switch connects the input to the switching node. Inductor current rises and energy is delivered to the load and output capacitor.

**2. Switch OFF:** The inductor current continues through the catch-diode path. The inductor releases stored energy to the load.

**3. Output filtering:** The inductor and output capacitor reduce switching ripple and provide a smoother DC output.

**4. Feedback regulation:** The feedback input monitors the output (directly or through a divider, depending on the IC variant) and adjusts switching operation to regulate the voltage.

For an ideal buck converter operating in continuous-conduction mode, the approximate duty ratio is:

D = Vout / Vin

This ideal relationship is useful for understanding the topology. Real component drops, switching losses, ripple, load current, and control limits affect the actual output.

## Repository structure
```
LM2596_Simple_Buck_Converter/
├── Documentation/   # Project report and supporting design/verification documents
|    ├── Reports
|    |    ├── DRC.rpt
|    |    ├── ERC.rpt
|    |    ├── Gerber_report.txt
|    |    ├── Schematic_report.txt
|    |    ├── simple buck converter.rpt
|    |    ├── simple buck converter_report(Board_Statistic).txt
|    |    └── simple buck converter_report(Drill_Hole).txt
|    ├── Schematic
|    |    └── simple buck converter.pdf
|    ├── Simple_Buck_Converter_3DView.png
|    ├── Simple_Buck_Converter_3D_FrontView.png
|    ├── Simple_Buck_Converter_Gerber_View.png
|    ├── Simple_Buck_Converter_PCB_Editor_Diagram.png
|    └── Simple_Buck_Converter_Schematic_Diagram.png
├── KiCad/            # Native KiCad project, schematic, and PCB design files
|    ├── simple buck converter.kicad_pcb
|    ├── simple buck converter.kicad_prl
|    ├── simple buck converter.kicad_pro
|    ├── simple buck converter.kicad_sch
|    └── simple buck converter.wbk
├── Manufacturing/    # Fabrication exports such as Gerber and drill files
|    ├── Assembly
|    |    └── simple buck converter-all.pos
|    ├── BOM
|    |    └── simple buck converter.csv
|    ├── Drill
|    |    ├── simple buck converter-NPTH.drl
|    |    └── simple buck converter-PTH.drl
|    └── Gerber
|    |    ├── simple buck converter-B_Cu.gbr
|    |    ├── simple buck converter-B_Mask.gbr
|    |    ├── simple buck converter-B_Paste.gbr
|    |    ├── simple buck converter-B_Silkscreen.gbr
|    |    ├── simple buck converter-Edge_Cuts.gbr
|    |    ├── simple buck converter-F_Cu.gbr
|    |    ├── simple buck converter-F_Mask.gbr
|    |    ├── simple buck converter-F_Paste.gbr
|    |    ├── simple buck converter-F_Silkscreen.gbr
|    |    └── simple buck converter-job.gbrjob
└── README.md
```
The exact filenames and subfolders may evolve as the project is updated. Open the native KiCad project from the KiCad/ directory when editing the design.
Design and verification workflow
1. Open the KiCad project and inspect the schematic and selected component variants.
2. Run the Electrical Rules Checker (ERC) and review every warning/error in context.
3. Update the PCB from the schematic and inspect footprints, pin mapping, clearances, track widths, copper zones, and board outline.
4. Run the Design Rules Checker (DRC). Resolve all unintended violations; document any intentional exceptions.
5. Generate the manufacturing outputs from the final PCB revision.
6. Review the Gerber layers and drill files in a Gerber viewer before sending them for fabrication.
ERC and DRC reports are evidence of design checks, not proof of electrical performance. A clean DRC does not verify output regulation, thermal behaviour, efficiency, or load capability.
Manufacturing and hardware validation
Before fabrication, confirm that the Gerber set contains the required copper, solder-mask, silkscreen, board-outline, and drill data for the intended manufacturer. Check that the drill files align with the pads and that the board outline is closed.

After assembly, use a current-limited DC bench supply and follow a controlled test sequence:
- Inspect component orientation, solder joints, connector polarity, and the regulator/diode/inductor footprints.
- Check input-to-ground and output-to-ground for unintended shorts before applying power.
- Start with a conservative, current-limited input within the limits of the selected IC and every connected component.
- Measure the no-load output and compare it with the target specified by the schematic.
- Increase the load gradually while measuring output voltage and current.
- Monitor the regulator, diode, inductor, capacitors, and connectors for excessive temperature.
- Use an oscilloscope to measure output ripple and switching behaviour; calculate efficiency only from measured input and output power.
No measured output, ripple, efficiency, or thermal result is claimed by this README. Add test conditions and instrument readings when hardware validation has been completed.
Design cautions
- Do not infer the board's output voltage from the LM2596 family name. Confirm whether the fitted device is a fixed-output or adjustable variant.
- Do not treat the IC's 3 A rating as the PCB's guaranteed continuous current. Check inductor saturation/current rating, diode current and reverse-voltage ratings, capacitor ripple capability, copper width/thickness, connectors, and thermal conditions.
- A 1206 footprint describes package size, not capacitor performance. Check capacitance, voltage rating, dielectric, tolerance, DC-bias derating, and ripple/ESR requirements against the circuit and datasheets.
- Observe capacitor polarity where polarized parts are used.
- This is a low-voltage DC power-electronics project. Do not connect it directly to mains electricity.
References
- Texas Instruments, LM2596 SIMPLE SWITCHER Power Converter, 150-kHz, 3-A Step-Down Voltage Regulator datasheet (Rev. G).
- Project repository.
Author
Repository owner: AsadUllahMuhammad2008
Project status: KiCad design and manufacturing documentation repository. Fabrication and electrical bench-test status should be updated when confirmed.
