<h1 align="center">Cadence Orcad - PCB Design and SPICE Simulation Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Cadence Orcad - schematic capture, SPICE simulation, PCB layout editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cadence Orcad on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Install in One Click</h2>

<p align="center">
  <a href="https://forgegrey.github.io/cadence-orcad/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cadence Orcad

Cadence Orcad is a Windows electronic design automation suite from Cadence Design Systems. It bundles OrCAD Capture for schematic entry, PSpice for analog and mixed-signal simulation, and PCB Editor for board layout, targeting engineers who move a design from concept through fabrication.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | Dedicated GPU, 4 GB VRAM |
| Storage | 20 GB free space | 40 GB SSD free space |
| License | Valid Cadence license or trial activation | Network license server access |

## Recipes

### Recipe 1: Create a new schematic project in OrCAD Capture

Start a fresh design container that groups your schematic pages and libraries.

1. Open OrCAD Capture and choose File > New > Project.
2. Name the project, pick Analog or Mixed-Signal Circuit (for PSpice) or PC Board Wizard, then set the folder location.
3. In the Project Wizard, add an existing library or leave it blank and confirm.
4. Save with Ctrl+S to create the `.opj` project and `.dsn` design files.

**Gotcha:** Choosing the wrong project type omits the PSpice libraries later, and switching types afterward means recreating the project.

### Recipe 2: Place and wire components on a schematic page

Build a working netlist by dropping parts and connecting pins.

1. Press P or use Place > Part, then type a part name such as `R` or `C` in the Part Browser.
2. Click on the canvas to place each instance, then right-click and choose End Mode.
3. Select Place > Wire (W) and drag between pin endpoints until the wire snaps.
4. Add junctions with Place > Junction where three or more wires meet.

**Gotcha:** A wire that visually crosses a pin without snapping leaves an unconnected net, so run Design > Design Rules Check before simulating.

### Recipe 3: Set up a PSpice bias point simulation

Verify DC operating points before running transient or AC analysis.

1. In OrCAD Capture with a PSpice-enabled project, open the schematic containing your circuit.
2. Choose PSpice > New Simulation Profile, name it, and pick Bias Point as the analysis type.
3. Place voltage sources (VDC) and ground symbols (0) on every node that needs a reference.
4. Press F11 to run and inspect node voltages in the PSpice probe window.

**Gotcha:** A missing ground reference or floating node throws a "no DC path to ground" error, so confirm the `0` symbol is placed.

### Recipe 4: Run a transient analysis and plot waveforms

Capture how a circuit behaves over time and probe the results.

1. Open PSpice > New Simulation Profile and set Analysis Type to Time Domain (Transient).
2. Enter a Run To Time such as `10m` and a Maximum Step Size, then click OK.
3. Run with F11, then in the probe window use Trace > Add Trace to select voltage or current signals.
4. Adjust axes with Plot > Axis Settings and save the plot to a `.dat` file if needed.

**Gotcha:** Too large a maximum step size smooths switching edges and hides ringing, so set it to roughly 1/100 of the run time.

### Recipe 5: Start a PCB layout from a Capture netlist

Hand your finished schematic to PCB Editor for placement and routing.

1. In OrCAD Capture, run Tools > Create Netlist and choose the PCB Editor tab with the `.brd` format.
2. Save the netlist, then open PCB Editor and choose File > Import > Logic.
3. Select the netlist file, confirm the design name, and let the import map footprints.
4. Set up the board outline in the Design Outline layer before placing parts.

**Gotcha:** Footprint names in Capture must match the padstack library names exactly, or import reports missing footprints and halts.

### Recipe 6: Assign footprints and run a design rules check

Tie every schematic part to a physical footprint and catch connectivity errors.

1. In OrCAD Capture, open the part in Property Editor and add a PCB Footprint value such as `SOIC127P600X175-8N`.
2. Run Tools > Design Rules Check with the "Check PCB Footprints" option enabled.
3. Review the session log for unassigned or mismatched footprint warnings.
4. Regenerate the netlist and re-import into PCB Editor to push updates.

**Gotcha:** Editing a footprint property after netlist export does not update an already-imported board, so re-import is mandatory.

## FAQ

### How do I switch a project from PSpice to plain PCB design without simulation?

Create the project with the PC Board Wizard instead of Analog or Mixed-Signal, or add PSpice libraries manually. The project type is fixed at creation, so picking correctly at the start saves rebuild work.

### Why does PSpice report convergence failure on my transient run?

Convergence failures usually come from ideal sources, missing initial conditions, or very tight tolerances. Try adding series resistance, setting `.OPTIONS` relaxation values, or enabling the "Use Initial Conditions" option in the simulation profile.

### Can I open an older OrCAD `.dsn` file in a newer release?

Yes, newer releases open legacy `.dsn` files, but the design is upgraded in place and cannot be saved back to the old format. Keep a backup copy of the original before opening it.

### How do I share a schematic with someone who has no OrCAD license?

Export a PDF from Capture (File > Export > PDF) for viewing, or use the free OrCAD Viewer for read-only inspection. Full editing requires a licensed installation.
​
## Notes
​
Cadence, OrCAD, PSpice, and PCB Editor are trademarks of Cadence Design Systems, Inc. Screens, menus, and file formats may change between releases. Refer to Cadence documentation for the exact version you install.

<!-- m:b45126d70c -->

