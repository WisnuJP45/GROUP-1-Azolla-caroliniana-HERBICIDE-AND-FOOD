# Molecular Docking

## Step 1 — Prepare Input Files

Required:
- protein.pdbqt
- ligand.pdbqt

---

## Step 2 — Determine Binding Site

Use:
- native ligand location
- literature references
- predicted active site

---

## Step 3 — Configure Grid Box

Example parameters:

```text
center_x = 10
center_y = 15
center_z = 20

size_x = 20
size_y = 20
size_z = 20
```

---

## Step 4 — Create Configuration File

Example:

```text
receptor = protein.pdbqt
ligand = rutin.pdbqt

center_x = 10
center_y = 15
center_z = 20

size_x = 20
size_y = 20
size_z = 20

out = output.pdbqt
```

---

## Step 5 — Run AutoDock Vina

Example command:

```bash
vina --config config.txt
```

---

## Step 6 — Record Binding Energy

Observe:
- binding affinity
- RMSD values
- docking pose

Lower binding energy indicates stronger interaction.