# Packmol / Packmol-Memgen validation

- Identify the actual Packmol and Packmol-Memgen executable, version, source/fork and `--help`; flags differ between releases. Do not infer current flags from a different fork's README.
- Read generated Packmol input and terminal log, not only wrapper scripts or filenames. Record box/PBC directive, number of molecules, tolerance, nloop, constraints, seed, exit status, and output paths.
- A message indicating packing was not perfect means the requested optimization criteria were not met; the best-effort output may still exist. Mark PACKING=FAIL/INCOMPLETE and evaluate GEOMETRY independently before any possible experimental use. Do not equate `STOP 173` with a universally documented root cause across versions.
- A `_FORCED` output is not necessarily equivalent to the primary output. Trace actual lineage by hashes and atom/coordinate mapping.
- A tool may output water and ions itself; inspect the resulting composition before any later LEaP solvation or ion addition. Adding only lipids must not silently delete or recount original solvent/ions.
- `--preoriented` is appropriate only when orientation has been verified and the installed version supports its intended semantics. A PBC flag in one fork does not establish support in another.

## Evidence sources to verify at execution
- Packmol upstream source and documentation: https://github.com/m3g/packmol
- A third-party Packmol-Memgen fork (version-specific, not canonical for all installations): https://github.com/xiaoxuan-yu/packmol_memgen_minimal
