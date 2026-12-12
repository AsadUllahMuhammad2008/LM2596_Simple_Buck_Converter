# LM2596 Simple Buck Converter
A KiCad-based PCB design project for a DC-DC step-down converter built around the LM2596 switching-regulator family. The project repository is organized into design, documentation, and manufacturing folders.

### Important design note: 
The LM2596 IC family includes fixed-output and adjustable variants. The IC's datasheet ratings are not automatically the ratings of this particular PCB. Confirm the exact IC suffix, input range, output setting, component values, thermal limits, and current capability from the project schematic, BOM, and measurements before connecting a load or publishing board specifications.

## Project overview
A buck converter converts a higher DC input voltage into a lower regulated DC output. The LM2596 uses a switching power stage, an external inductor, a catch diode, and input/output capacitors to perform this conversion more efficiently than a simple linear regulator in many applications.

## Repository structure
```
LM2596_Simple_Buck_Converter/
├── Documentation/   # Project report and supporting design documentation
|  ├── Simple_Buck_Converter_3DView.png
|  ├── Simple_Buck_Converter_3D_FrontView.png
|  ├── Simple_Buck_Converter_Gerber_View.png
|  ├── Simple_Buck_Converter_PCB_Editor_Diagram.png
|  ├── Simple_Buck_Converter_Schematic.pdf
|  └── Simple_Buck_Converter_Schematic_Diagram.png
├── KiCad/           # Native KiCad design files (schematic, PCB, project)
|  ├── simple buck converter.kicad_pcb
|  ├── simple buck converter.kicad_prl
|  ├── simple buck converter.kicad_pro
|  └── simple buck converter.kicad_sch
├── Manufacturing/   # Fabrication outputs and manufacturing-related files
|  ├── Drill
|  |  ├── simple buck converter-NPTH.drl
|  |  ├── simple buck converter-PTH.drl
|  |  └── simple buck converter-job.gbrjob
|  └── Gerber
|  |  ├── simple buck converter-B_Cu.gbr
|  |  ├── simple buck converter-B_Mask.gbr
|  |  ├── simple buck converter-B_Paste.gbr
|  |  ├── simple buck converter-B_Silkscreen.gbr
|  |  ├── simple buck converter-Edge_Cuts.gbr
|  |  ├── simple buck converter-F_Cu.gbr
|  |  ├── simple buck converter-F_Mask.gbr
|  |  ├── simple buck converter-F_Paste.gbr
|  |  └── simple buck converter-F_Silkscreen.gbr
|  ├── simple buck converter-all.pos
|  └── simple buck converter.rpt
└── README.md        # Project overview and usage notes
```

## How the converter works

**1. Input stage:** The DC source feeds the converter. The input capacitor helps supply the pulsed current drawn by the switching stage and reduces input-voltage ripple.

**2. Switching stage:** The LM2596's internal power switch periodically connects the input to the switching node. The device operates at a nominal fixed switching frequency of 150 kHz.

**3. Freewheeling path:** When the internal switch turns off, the inductor current continues through the external catch diode.

**4. Output filter:** The inductor and output capacitor smooth the switched waveform to produce a lower DC output.

**5. Feedback regulation:** The feedback pin monitors the output. The controller adjusts its switching duty cycle to regulate the output voltage. The feedback arrangement depends on whether the fitted device is a fixed-output or adjustable variant.

For an ideal buck converter operating in continuous conduction mode, the first-order relationship is:

**Vout / Vin approximately equals D**

where D is the switch duty cycle. Real performance also depends on losses, load current, inductor ripple, diode drop, switching behavior, component tolerances, and thermal conditions.

## LM2596 reference characteristics

The Texas Instruments LM2596 datasheet describes the device family as a 150-kHz, 3-A step-down switching regulator. The datasheet lists fixed 3.3-V, 5-V, and 12-V versions as well as an adjustable version; it also lists an input range up to 40 V and an adjustable output range of approximately 1.2 V to 37 V.

These are **IC-family datasheet characteristics,** not a guarantee that this PCB can operate at every listed voltage or deliver 3 A. Board-level performance is constrained by the exact part fitted, diode and inductor ratings, capacitor ratings, PCB copper, thermal design, layout, connectors, and operating conditions.

**Reference:** https://www.ti.com/lit/ds/symlink/lm2596.pdf

## Design files and tools

**- EDA tool:** KiCad.

**- Schematic:** Open the .kicad_sch file in the KiCad/ folder.

**- PCB layout:** Open the .kicad_pcb file in the KiCad/ folder.

**- Project settings:** Open the .kicad_pro file when provided.

**- Manufacturing outputs:** Review the files in Manufacturing/. Confirm that Gerber and drill files are present and correspond to the latest PCB revision before ordering boards.

Filenames may vary by revision. Open the project from its native KiCad project file where available so that the schematic, PCB, symbol libraries, and footprint libraries remain associated correctly.

## Component selection checklist

Before ordering components or fabricating the PCB, confirm the actual BOM and verify:

|Item  |  What to verify|
|------|----------------|
|LM2596  |  Exact suffix (fixed or adjustable), package, pinout, and genuine device source|
|Input capacitor  |  Capacitance, voltage rating, ripple-current rating, polarity, and footprint|
|Output capacitor  |  Capacitance, voltage rating, ESR, ripple-current rating, polarity, and footprint|
|Inductor  |  Inductance, saturation current, RMS current, DCR, and package/footprint|
|Catch diode  |  Schottky/fast-recovery suitability, reverse-voltage rating, average/peak current, and thermal rating|
|Feedback network  |  Correct values and connection for the exact regulator variant|
|PCB  |  Copper thickness, trace width, switching-current loop area, clearances, thermal path, and connector ratings|

Do not choose a component only because its nominal value matches a reference design. Verify it against the intended input, output, load, and thermal conditions.

## Recommended design verification
Perform and record the following checks before treating the board as a working power supply:
1. Run KiCad Electrical Rules Checker (ERC) on the schematic.
2. Run the PCB Design Rules Checker (DRC), inspect all warnings, and document any intentional exceptions.
3. Confirm schematic-to-PCB parity, footprints, pin numbering, polarity, and connector orientation.
4. Inspect the switching-current loops, ground return path, input bypass placement, and thermal copper.
5. Check Gerber and drill exports in an independent Gerber viewer.
6. Inspect the manufactured PCB for shorts, solder bridges, incorrect polarity, and assembly defects.
7. Power the board initially from a current-limited bench supply, using a conservative input voltage and no load.
8. Measure output voltage, input current, output ripple, and component temperature. Increase load gradually while monitoring the board.
9. Record the tested input range, output range, load current, ambient temperature, ripple, efficiency (if measured), and test equipment.
No measured performance, ERC/DRC result, or prototype test result is claimed in this README unless it is explicitly added with supporting evidence.
Safety notes
- This is a DC power-electronics project. Use a current-limited supply during first power-up.
- Observe capacitor polarity and voltage ratings.
- Never exceed the ratings of the regulator, diode, inductor, capacitors, connectors, or PCB traces.
- Allow for input transients and thermal derating; do not design right at an absolute maximum rating.
- Disconnect power before continuity checks, component changes, or soldering.
- Do not connect the board to safety-critical equipment or use it as a medical-device power supply without a separate, qualified design and verification process.
Report
The accompanying technical report explains the buck-converter operating principle, LM2596 reference characteristics, component roles, PCB considerations, and a practical verification plan:

[**LM2596 Simple Buck Converter - Technical Report (PDF)**](Documentation/LM2596_Simple_Buck_Converter_Report.pdf)
License
No license is specified here. Unless a license file is added to the repository, others should not assume that the design is licensed for reuse, modification, or commercial distribution. Consider selecting an appropriate hardware/software license and adding it to the repository.
Author
Muhammad Asad Ullah

Project repository: AsadUllahMuhammad2008/LM2596_Simple_Buck_Converter
