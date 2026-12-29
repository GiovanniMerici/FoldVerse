<p align="center"><img src="assets/foldverse.png" width="160" alt="FoldVerse logo"></p>
<h1 align="center">FoldVerse</h1>
<p align="center"><em>Step inside a molecular structure.</em></p>

FoldVerse is a browser-based molecular viewer for desktop, virtual reality (VR), and augmented reality (AR). Explore a protein’s overall fold, follow a stretch of its sequence through 3D space, or enlarge a binding site to see how individual residues surround a ligand.

In a headset, you can hold a structure in your hands, turn it around, and scale it up to inspect contacts. On a desktop, you can explore the same structure with a mouse and keyboard.

**Tested on Meta Quest 3.** Immersive modes require a WebXR-capable browser. Availability of AR, passthrough, and hand tracking depends on your device and browser.

## Try it with ubiquitin

Open the published page, type each command in the command bar, and press **Enter** after each line.

```text
fetch 1ubq
color spectrum
select segment, chain A and resi 10-20
show sticks, segment
zoom segment
```

This loads [ubiquitin (1UBQ)](https://www.rcsb.org/structure/1UBQ) from the RCSB Protein Data Bank, colors it by residue number, and brings residues 10–20 into view. Choose **Around 5 Å** to see which residues lie nearby in space. Open **Sequence** to see how far apart they are along the chain.

Choose **Reset** to return to the whole structure. To explore your own data, use the file picker to open one or more PDB (`.pdb`, `.ent`) or mmCIF (`.cif`, `.mmcif`) files.

## Explore in a headset

Open the page in your headset’s browser. Choose **Enter VR** for a virtual room or **Enter AR** to view the molecule in your surroundings. In AR, **My room** toggles passthrough. You can load a structure before entering or use the virtual keyboard to fetch one while immersed.

| Action | Controllers | Hand tracking |
| --- | --- | --- |
| Select an atom or press a button | Point and pull the trigger | Point and briefly pinch |
| Move and rotate the structure | Hold one grip and move your wrist | Close one hand around the structure and move your wrist |
| Resize the structure | Hold both grips and move the controllers together or apart | Grab with both hands and change the distance between them |
| Move a panel | Hold the trigger and drag the bar below it | Pinch and drag the bar below it |

On desktop, **drag** to rotate, **scroll** to zoom, and **click** to select. Choose **Atom**, **Residue**, **Chain**, or **Object** to control how much a single pick selects.

## Inspect and compare structures

- **Trace a sequence.** Open **Sequence** and select the first and last residues of a range. The corresponding region lights up in the model.
- **Explore a binding site.** Select a bound ligand and choose **Pocket** to highlight nearby polymer residues. Show them as sticks alongside the cartoon or molecular surface.
- **Measure geometry.** Choose **Distance** and pick two atoms to measure in ångströms. Choose **Angle** and pick three atoms, with the vertex second. **Undo** reverses the last pick or measurement. **Done** returns to selection mode.
- **Compare structures.** Load two or more related structures. The first is the default reference. Choose **Make ref** to change it, then **Align to ref** on another structure. The viewer reports the RMSD in ångströms and the number of residues used in the fit.

## Interpreting the results

**Pocket** and **Interface** use a 5 Å proximity cutoff. These selections show geometric neighbors. They cannot establish binding or biological relevance on their own.

**Low pLDDT** highlights scores below 70. Use this option only for models that store pLDDT confidence scores in the B-factor field. Experimental B-factors have a different meaning.

**Alignment** uses the best sequence-matched chain pair and fits Cα or phosphorus atoms with outlier rejection. For a multichain complex, the reported RMSD describes the retained residue pairs in that fit.

## Hosting on GitHub Pages

Place the viewer in the publishing directory as `index.html` and serve it over HTTPS. No build step is required. The page loads [Three.js](https://threejs.org/) from jsDelivr. Local structure files are parsed in the browser. The `fetch` command requests a structure by ID from the [RCSB Protein Data Bank](https://www.rcsb.org/).

## Project status

FoldVerse is an independent project. It is not affiliated with or endorsed by Meta or Schrödinger. The headset name identifies the hardware used for testing.
