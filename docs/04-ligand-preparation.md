# Ligand Preparation

## Step 1 — Obtain Ligand Structure

Download rutin structure from PubChem.

---

## Step 2 — Convert Ligand Format

Use Open Babel.

Example command:

```bash
obabel rutin.sdf -O rutin.pdb
```

---

## Step 3 — Open in SwissDock

Check:
- structure completeness
- bond integrity
- atom orientation

---

## Step 4 — Add Hydrogen Atoms

In AutoDock Tools:

```text
Edit → Hydrogens → Add Polar Only
```

---

## Step 5 — Define Rotatable Bonds

Use AutoDock Tools to assign:
- torsions
- rotatable bonds

---

## Step 6 — Save Ligand

Save as:

```text
rutin.pdbqt
```

This file will be used in docking simulation.