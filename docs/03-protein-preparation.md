# Protein Preparation

## Step 1 — Open Protein Structure

Load the downloaded protein into SwissDock.

---

## Step 2 — Remove Water Molecules

Use command:

```python
remove solvent
```

This removes unnecessary water molecules.

---

## Step 3 — Remove Native Ligand

Example:

```python
remove resn BTB
```

This removes the original ligand from the binding site.

---

## Step 4 — Remove Other Unwanted Molecules

Remove ions or unrelated compounds if necessary.

Example:

```python
remove resn SO4
```

---

## Step 5 — Add Hydrogen Atoms

Using AutoDock Tools:

```text
Edit → Hydrogens → Add
```

---

## Step 6 — Save Protein

Save the cleaned protein as:

```text
protein_clean.pdb
```

Then convert to:

```text
protein_clean.pdbqt
```

for AutoDock Vina.