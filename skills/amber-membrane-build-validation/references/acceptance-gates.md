# Stage gates and report template

| Gate | Evidence required | Fail / unknown response |
| --- | --- | --- |
| Input provenance | canonical reference, file hashes, actual executed script/log | stop and resolve ambiguity |
| Packing | terminal Packmol status and constraints | do not call converged; inspect geometry |
| Composition | inventories before/after; solvent/ion retention intent | stop if unplanned changes |
| PBC geometry | box, mapped atom identities, topology-aware minimum-image contact audit | do not advance if severe unresolved overlaps |
| Topology | force-field coverage, warnings reviewed, prmtop/inpcrd checks, charges | resolve before production |
| Stage authorization | explicit permission, previous gate evidence | do not launch new stages |

Report `PASS`, `FAIL`, or `UNKNOWN` separately for each gate. Record evidence paths, timestamp, software versions, and what remains unverified. Distinguish observations from causal explanations. Never infer root cause solely from a crash signature.
