# LEaP / Amber topology verification

- Read the executed LEaP script and raw log. Distinguish `setBox`, `solvateBox`, `addIons`, `addIonsRand` and loading an already solvated PDB; they do different things. Verify exact semantics in the installed AmberTools version.
- Check force-field source order and custom parameters for all proteins, cofactors, modified residues and lipids. Record actual parameter files and warnings. A warning does not automatically imply broken topology, and an exit code of zero does not establish physical correctness.
- Compare PDB and prmtop/inpcrd atom counts and identities, bonded connectivity, periodic cell and net charge. PDB alone does not establish Amber atom types; inspect prmtop.
- Compute requested salt concentration using a declared volume convention. Full box volume, accessible solvent volume and salt-pair-to-water ratio give different estimates. Neutralizing ions and added salt pairs must be counted separately; do not assert exact molarity without assumptions.
- Solvation and reimaging must not violate project-defined coordinate invariants; document transformations and check periodic contacts again after LEaP.
- LEaP box generation and successful topology writing are bookkeeping gates, not evidence that membrane packing is physically acceptable.
