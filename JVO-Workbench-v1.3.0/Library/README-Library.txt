JVO v1.3.0 — PCB and SPICE learning edition for KiCad 10

NEW FEATURES
- All six original Cell_*_Generic references are unchanged. Each includes
  a built-in ideal DC voltage source, illustrative default 3.2 V, positive
  pin 1, negative pin 2. This is not a rating for the generic cell size.
  Edit Symbol Properties > Simulation Model > Parameters > DC voltage.
  The symbol's displayed Value remains the cell family; do not assume that
  editing the displayed family name changes the DC source parameter.
- The cell model has ZERO internal resistance. For simulation add
  SIM_Cell_Internal_Resistance in series; default 0.015 ohm is only illustrative.
  Change the resistor Value field to your measured/assumed value.
- SIM_Load_Resistance (6.4 ohm default), SIM_Current_Meter_0V (ideal 0 V
  source; positive current flows into pin 1), SIM_Voltage_Meter_HighZ
  (1 teraohm ideal resistance; read the voltage difference between both pins),
  and SIM_DC_Voltage_Source are excluded from board/BOM. They are not real
  devices. Simulation current can be negative depending on pin orientation.
- Nine resistor symbols with automatic official footprints: R_THT_DIN0207_P7.62mm,
  R_THT_DIN0309_P12.70mm, R_THT_DIN0411_P12.70mm and R_SMD_0402, R_SMD_0603,
  R_SMD_0805, R_SMD_1206, R_SMD_2010, R_SMD_2512. Edit the Value (default 1k).
  Standard KiCad Resistor_THT and Resistor_SMD footprint and 3D model libraries
  must be installed/enabled. These nine 3D models are official library
  references, not additional bundled files. Verify the actual component and
  its power/current ratings before using the selected physical package.
- Other original BMS, balancers, chargers and connectors keep their original
  PCB planning behavior; no functional SPICE models for those modules.

EXISTING SCHEMATIC UPGRADE
Install the new library, restart editors, back up the project. Select the
existing JVO battery symbols and use Tools > Update Symbols from Library.
Update missing/new fields and reset relevant Sim.* field text if available.
Review individual settings under E > Simulation Model; ensure Device V,
DC, voltage 3.2 (or your desired study value), pin 1 positive / 2 negative.
Retain any intentional custom values/footprints; if the model is not updated,
replace only the affected cell with a fresh symbol or assign the model manually.
R1/R2 representing internal resistance: replace with SIM_Cell_Internal_Resistance.
V3 current sensor: replace with SIM_Current_Meter_0V. Do not confuse a 1 V source
with a current probe. For a nonphysical load use SIM_Load_Resistance.
Use separate simulation and hardware schematics: a virtual series element's
exclusion from the board does NOT short its two nets together on a PCB.

DEMO (standalone ZIP or manual package examples folder)
Open JVO_2S_DC_Demo.kicad_pro, then the schematic. Select Simulator > OP
(Operating Point) and Run. See /PACK_POS = 6.370140 V, /MID = 3.185070 V,
I(V1) = 0.995334 A, with a 6.4 ohm ideal load and two 15 milliohm series
resistances. This load dissipates roughly 6.34 W; the demo load is virtual,
NOT a 1/4 W resistor. A voltage measurement in ngspice is relative to node 0.
The OP result appears as numbers (not a waveform).
Do not build hardware from the demo; it lacks protection, charging, fuse,
real cell behavior, thermal limits and verified hardware footprints.
The supplied SPICE deck is generated from this exact KiCad demo.
No full battery charge/discharge, capacity, SOC, temperature, or BMS behavior
is simulated. Use vendor-specific validated models for engineering design.

VALIDATION
KiCad 10 CLI exported all 93 symbol SVGs; original 154 footprint files and
85 colored STEP models are byte-identical to v1.2.0. All nine official resistor
footprints loaded with correct pin numbers and 3D references. The KiCad export
of the 2S schematic ran in ngspice 44.2 and matched calculated DC results.
No Windows interactive PCM installation, GUI F8 or GUI simulator execution
was performed in this environment.

JVO KiCad Battery and BMS Library v1.3.0 — FOR LAYOUT PLANNING ONLY

PCM install: use the separately delivered PCM ZIP (not this manual ZIP).
Back up projects. Uninstall the old JVO library package if an in-place update
is refused. Install v1.3.0 using Plugin and Content Manager > Install from File.
The PCM identifier and nickname PCM_JVO_Battery are retained. Use one
installation method only; do not register duplicate libraries.

For the EXTRACTED MANUAL ZIP, if PCM installation fails:
1. Extract to a permanent folder, e.g. D:/KiCadFile/JVO_Battery_v1.3.0.
2. KiCad Project Manager > Preferences > Configure Paths: set
   JVO_BATTERY_LIB to the extracted folder that contains symbols,
   footprints, and 3dmodels.
3. Schematic Editor > Preferences > Manage Symbol Libraries > Global
   Libraries: add existing library ${JVO_BATTERY_LIB}/symbols/JVO_Battery.kicad_sym
   with the EXACT nickname PCM_JVO_Battery. Remove only stale JVO registration
   if necessary. Do not remove unrelated libraries.
4. PCB Editor > Preferences > Manage Footprint Libraries > Global Libraries:
   add existing library ${JVO_BATTERY_LIB}/footprints/JVO_Battery.pretty
   with the EXACT nickname PCM_JVO_Battery, type KiCad.
5. Restart the editors.

EXISTING SCHEMATICS (important!)
KiCad embeds symbol copies; updating the library alone does not update existing
symbols' fields. In Schematic Editor select the JVO symbols and use Tools >
Update Symbols from Library. Enable resetting/updating Footprint field text
and symbol attributes, including Exclude from BOM for planning parts. Review
the changes and save. If required, press E on the individual symbol and set
its footprint manually. Existing custom verified assignments may be lost
if reset indiscriminately; only update the intended JVO parts.

For existing 32140, 1S BMS and two-pin header, the default assignments are:
BT1: PCM_JVO_Battery:Cell_32140_Horizontal_NOMINAL_PLANNING_ONLY
U1: PCM_JVO_Battery:BMS_1S_CommonPort_GENERIC_PLANNING_ONLY
J1: PCM_JVO_Battery:BalanceHeader_1x02_P2.54mm_THT_VERIFY

Press F8 (Tools > Update PCB from Schematic) and review the update list.
Click Update PCB and place the imported group. In PCB Editor press Alt+3.
Press Esc twice before opening the 3D viewer to avoid green selection tint.
If an existing PCB footprint needs replacing, allow footprint replacement in
the F8 update dialog after reviewing the changes. Previously inserted manual
board-only copies may remain separate; avoid placing duplicates.

CONTENTS
88 physical/planning symbols with default footprint links (63 planning + 16 existing headers + 9 official resistor packages). Five simulation-only symbols have no footprint.
154 footprint files: 69 original padless mechanical references, 69 new
PLANNING_ONLY variants, 16 original unverified signal headers.
85 original colored STEP models unchanged and shared by the new variants.
Six battery symbols default to the horizontal variant; select the vertical
PLANNING_ONLY variant manually if preferred.
mapping.csv lists every assigned and alternate footprint and logical pin IDs.

IMPORTANT: NOT A MANUFACTURING LIBRARY
Planning-only pads have arbitrary projected positions, identifiers matching
schematic pins, and top copper only. No paste or mask apertures are defined.
The copper is intended solely to allow KiCad schematic net assignment and
ratlines; it is NOT a valid land pattern. Do not generate or send fabrication
outputs, route load current, determine a wiring sequence, or energize actual
cells based on this library. The 69 added planning variants are excluded from
BOM and placement output, visibly flagged DO NOT FABRICATE. Actual modules
vary in pinouts, dimensions, mechanical holes, port topology and ratings.
Vertical cell pads are schematic projections, not physical cell contacts.
Signal headers are unverified generic examples, not high-current connectors.
Verify exact vendor documentation, manufacturer land patterns, actual polarity
and ratings before creating a separate validated component for hardware.
Battery chemistry and polarity cannot be inferred from example shapes/colors.
