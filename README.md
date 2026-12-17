# Trypsin–Benzamidine MD Simulation (GROMACS)

Production-ready setup for a protein–ligand molecular dynamics simulation.
The system has already been solvated, neutralised, energy-minimised and
equilibrated (NVT + NPT).Production MD with 10ns has not been done yet .

## System

| Item | Value |
|---|---|
| Protein force field | AMBER99SB-ILDN |
| Water model | TIP3P |
| Ligand | Benzamidine (`MOL`), GAFF-type parameters in `prepared/` |
| Counter-ions | 7 Cl⁻ |
| Waters | 7,648 |
| Total atoms | 26,189 |
| Box | Triclinic (dodecahedron-like), 7.19 × 7.19 × 5.09 nm |
| GROMACS version used for setup | 2025.4 |

## Files

| File | Description |
|---|---|
| `npt.gro`, `npt.cpt` | Final equilibrated structure and checkpoint |
| `topol.top` | System topology |
| `index.ndx` | Index groups (`Protein`, `MOL`, `Water_and_ions`, ...) |
| `posre.itp` | Protein position restraints (used during equilibration) |
| `prepared/` | Ligand topology and atom types |
| `amber99sb-ildn.ff/` | Local copy of the force field |
| `production.mdp` | Production run parameters (300 K, 1 bar, 2 fs, 10 ns) |

## Run production MD

```bash
# 1. Build the run input
gmx grompp -f production.mdp -c npt.gro -t npt.cpt -p topol.top -n index.ndx -o production.tpr

# 2. Run (add -nb gpu on a GPU, e.g. Google Colab)
gmx mdrun -deffnm production -v

# 3. Resume if interrupted
gmx mdrun -deffnm production -cpi production.cpt -v
```

To change the length, edit `nsteps` in `production.mdp`
(`nsteps × dt`: 5,000,000 × 2 fs = 10 ns).

## Basic analysis

```bash
# Fix periodicity and centre the protein
gmx trjconv -s production.tpr -f production.xtc -o prod_noPBC.xtc -pbc mol -center -ur compact
# RMSD, RMSF, H-bonds
gmx rms   -s production.tpr -f prod_noPBC.xtc -o rmsd.xvg
gmx rmsf  -s production.tpr -f prod_noPBC.xtc -o rmsf.xvg -res
gmx hbond -s production.tpr -f prod_noPBC.xtc -num hbnum.xvg
```

## Notes

- Large trajectory outputs (`.xtc`, `.trr`, `.tpr`, `.edr`) are excluded via
  `.gitignore`; share them through Zenodo / Google Drive if needed.
- Force-field files are included so the project runs without a matching
  GROMACS share directory.
