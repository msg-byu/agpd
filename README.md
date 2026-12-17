# Machine-learned interatomic potentials for Ag–Pd

This repository stores the data and machine-learned models for the Ag–Pd system published in C. W. Rosenbrock,
K. Gubaev, A. V. Shapeev, L. B. Pártay, N. Bernstein, G. Csányi and G. L. W. Hart, "Machine-learned interatomic
potentials for alloys and alloy phase diagrams", npj Comput. Mater. 7, 24 (2021),
https://doi.org/10.1038/s41524-020-00477-2.

Please read "Known problems" below before using the files.

## Potentials

- **gap**: the final GAP model (`mb.xml`) from the paper, the XYZ training file used to create it, and the bash job
  file with the GAP parameters, so the potential can be recreated independently. On the repository's own data this
  model reproduces the GAP entries of Table 7 (2.7 meV/atom on the training set, 5.7 on the fcc set).
- **mtp**: two trained MTPs (`final.mtp` and `clean.pot`), the CFG training file used by the `mlp` code, and the bash
  job file used to fit them. See "Known problems" for which file matches which number in the paper.

## Phonons

The frozen-phonon configurations used for the phonon plots are in the `phonons` folder. For each one there is the
XYZ file of DFT calculations, the resulting `FORCE_CONSTANTS` file, and the `disp.yaml` and `band.yaml` files from
`phonopy`.

## Data

The `data` folder has XYZ files for the additional data made during the project for validation or discovery.

- **fcc.xyz** has 775 enumerated fcc configurations selected i.i.d. in the cluster-expansion basis; 751 of them carry
  DFT energies. These are unrelaxed cells (2 to 10 atoms) at a range of volumes. This is the reference set of Table 7
  in the paper. (The paper says the Table 7 set is the one described in Nelson, Hart and Curtarolo 2012; it is not.
  It is this set, computed with the same DFT settings as the training data.)
- **bcc.xyz** has 775 enumerated bcc configurations selected the same way; only 101 carry energies, and the paper
  does not use this file.
- **pathway.xyz** has the 11 images of the transition pathway discussed in the paper.
- **unrelaxed.xyz** has 65 enumerated structures related to the phonon calculations, and **relaxed.xyz** has 65
  DFT-relaxed cells. The two files are not the same 65 structures, and the species labels in both are on the wrong
  positions in most cells. See "Known problems" and use `relaxed_corrected.xyz` and `unrelaxed_corrected.xyz`.
- **relaxed_corrected.xyz** and **unrelaxed_corrected.xyz** are those two files with the Ag and Pd labels put back
  on the right positions, added December 2026. See "Known problems" for how they were made.

The liquid configurations used for the liquid errors in Table 5 are not in this repository.

## Known problems (added December 2026)

We rechecked the released files against the paper in December 2026. The potentials and the paper's conclusions are
unaffected, but four things in the repository will mislead a user.

1. **Ag and Pd labels in the phonon seed files.** In `relaxed.xyz` the species labels are on the wrong positions in
   60 of the 65 cells. The DFT-relaxed cells should have near-zero forces, but both released potentials give force
   RMS of 0.06 to 0.40 eV/Å on them. Reassigning the same numbers of Ag and Pd atoms to the positions brings the
   forces down to 0.001 to 0.055 eV/Å. The labels are correct only in cells 6, 9, 11, 12 and 15 (counting from 0 in
   file order). `unrelaxed.xyz` has the same problem in 59 of its 65 cells. The two files do not hold the same
   structures: `relaxed.xyz` has one 2-atom, seven 4-atom, nine 5-atom and 48 6-atom cells, while `unrelaxed.xyz`
   has one 2-atom, one 3-atom, eight 4-atom, 13 5-atom and 42 6-atom cells, so `unrelaxed.xyz` is not the set of
   seeds that `relaxed.xyz` came from. In the `phonons` folders the displaced
   cells are mostly consistent with their DFT forces, but folders 0 to 5 and 7 give force errors of 67 to 287 meV/Å
   with the MTP and probably carry the same problem.

   Corrected files are provided as `data/relaxed_corrected.xyz` and `data/unrelaxed_corrected.xyz`. For each cell we
   tried every assignment of the stored numbers of Ag and Pd to the stored positions and kept the one that gives the
   released GAP the smallest forces, accepting the change only where it cuts the force by at least half from a
   starting value above 0.02 eV/Å. Every cell carries a `labels_corrected` flag saying whether its labels moved. The
   positions, lattices, DFT energies and DFT forces are untouched. Since the labels were recovered from the GAP
   rather than read from the original VASP runs, anyone who still has those runs should check them against these
   files.
2. **Which MTP is the one in the paper.** `final.mtp` declares three species, and on the released training set its
   energies are offset by a nearly constant −6 meV/atom (RMSE 6.1 meV/atom, 2.0 after removing a shift linear in
   composition, against 1.9 in Table 7). `clean.pot`, named in the fit command as the starting potential, is itself
   a trained two-species MTP with the 188 parameters of Table 3. It gives 3.4 meV/atom on the training set and 4.6 on
   the fcc set (4.2 after a linear shift, the MTP validation entry of Table 7). Neither file reproduces both MTP
   entries of Table 7. The differences are 1 to 2 meV/atom and change no conclusion.
3. **The Table 7 reference set** is `data/fcc.xyz`, not the 2012 cluster-expansion data the paper cites (see Data).
4. **Three bad entries in `bcc.xyz`.** Entries 672, 676 and 752 (counting from 0) are 370 to 710 meV/atom away from
   both potentials; entry 752 lies about 190 meV/atom below the line between pure Ag and pure Pd, which no Ag–Pd
   structure does. Treat these energies as wrong.
