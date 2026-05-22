# Downloading Protein and Ligand Structures

## Step 1 — Download Protein Structures

Go to the Protein Data Bank:

https://www.rcsb.org/

Search the target proteins.

Examples:
- 6EWG
- 1RJ4

Download the structures in `.pdb` format.

---

## Step 2 — Download Ligand Structure

Go to PubChem:

https://pubchem.ncbi.nlm.nih.gov/

Search:

```text
Rutin
```

Download the ligand in:
- SDF format
- MOL format

---

## Step 3 — Organize Files

Store all files inside:

```text
pdb_files/
```

Example:

```text
pdb_files/
├── protein.pdb
├── rutin.sdf
└── rutin.pdb
```

---

## Notes

Always verify:
- protein completeness
- ligand identity
- missing residues
- native ligand presence