# PBC and molecular geometry

1. Read the box from the actual coordinate/topology pair; verify lengths, angles, units, origin convention, and whether the cell is orthorhombic or triclinic.
2. Compare protein coordinates using an explicit, verified atom mapping. Report both absolute displacement and displacement after optimal rigid alignment when relevant. A whole-system translation is not intrinsically an internal-geometry error, but may violate project invariants.
3. For orthorhombic boxes, minimum-image displacement is `d = r_i-r_j; d -= L*round(d/L)` per axis. For triclinic boxes, use a validated periodic neighbor-search implementation rather than blindly applying this formula in Cartesian axes.
4. Avoid false alarms from bonded/1-3 and other topology-neighbor atom pairs. Inspect inter-molecular pairs separately from intra-molecular pairs; topology may represent a lipid using multiple residue names. Identify the intended molecule via bonds/segment mapping, not only PDB residue name.
5. Report minimum distances, counts under explicitly declared *screening* cutoffs, and the atom/molecule identities of extreme pairs. Screening cutoffs depend on atom types and force field; they are not universal physical validity thresholds.
6. Check intact molecular geometry across periodic faces and verify protein–lipid, lipid–lipid, solvent–solute, solvent–solvent, ion–solute interactions. For huge systems use a cell list or KD-tree with periodic support, and validate against a small brute-force reference.
7. Do not repair a bad structure by blindly wrapping individual atoms or changing box lengths. Document every transformation and revalidate afterward.
