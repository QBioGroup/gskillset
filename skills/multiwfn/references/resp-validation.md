# RESP and ESP-Fit Validation Reference

This reference summarizes the validation workflow and parameters from sections 3.9.10 (CHELPG), 3.9.11 (MK), and 3.9.16 (RESP) of the Multiwfn manual. Reconfirm the parameter defaults and menu prompts in the manual for the installed build before an automated run. [Manual and version lookup](manual-and-runtime.md)

## Standard RESP

- Stage 1: all atoms are free; hyperbolic restraint `a=0.0005` on non-hydrogen atoms, `b=0.1`.
- Stage 2: `a=0.001`, `b=0.1`; refit sp3 and methylene carbons and their hydrogens, with all other atoms fixed at stage-1 values; enforce equivalence among hydrogens in each CH3/CH2 group.
- The molecular charge sum is constrained to the specified net charge.
- The one-stage option is a different model and must not be substituted when the user requests standard two-stage RESP.
- Bond identification in the documented standard workflow uses distance below 1.15 times the sum of Cordero covalent radii.

## MK Grid

- Four spherical layers at 1.4, 1.6, 1.8, and 2.0 times the vdW radius.
- Default point density: 6 points per square angstrom.
- Drop points closer than 1.4 times the vdW radius to any atom.
- The standard MK radii match the Gaussian/Multiwfn table for H through Ne and P, S, Cl. The manual gives Na–Si as 1.57, 1.65, 1.65, and 1.80 Å. For elements without an explicit table entry, Multiwfn may request a radius or use its UFF/1.2 fallback.

## CHELPG Grid

- Box extends 2.8 Å beyond the molecule; default spacing is 0.3 Å.
- Drop points inside an atom's vdW radius and points farther than 2.8 Å from every nucleus.
- Dipole constraint is optional and off by default.

## Validation Separation

Multiwfn's ability to export ESP fitting points and potentials, read external point/potential data for fitting, or calculate errors for supplied charges is useful for validation. These paths do not by themselves implement the standard two-stage RESP protocol. Keep checks distinct:

1. **ESP kernel check:** compare potentials on the exact same external points and density; target a pointwise tolerance suitable for the requested precision.
2. **Fit implementation check:** compare solver behavior with the same points, atom ordering, total-charge constraint, restraint and equivalence constraints.
3. **End-to-end RESP check:** run the full documented two-stage procedure in both implementations using the same geometry, density, grid/radii, charge, and stage settings, then compare per-atom charges and fit diagnostics.

Do not compare charge lists if atom order differs. Confirm the charge sum and report ESP RMSE/RRMSE, point count, convergence, restraint settings, constraints, and version. If grid generation differs, first export/reuse one common point set; otherwise grid differences are confounded with solver differences.

For BDF Molden inputs, verify that the file came from the intended converged SCF state. Check the atom and basis metadata, including the spherical or Cartesian convention. For TrEsp validation, use signed AO transition-density data. Printed orbital transition percentages omit phase information.
