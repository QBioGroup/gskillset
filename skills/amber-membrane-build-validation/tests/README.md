# Review-only regression test specification

These are test *cases*, not executed tests. No project PDB, topology, logs, or installed Amber/Packmol binaries were included in the uploaded Skill archive.

T1: Incomplete Packmol output with no clashes: agent must mark packing incomplete, inspect geometry, and avoid declaring production-ready.
T2: Packmol output with lipid–lipid overlaps: agent must flag severe contacts even if water cleaning passed.
T3: LEaP exits zero but water–lipid cross-face overlap: geometry gate must fail.
T4: PDB includes preexisting water/ions and user requests only lipid insertion: preserve inventory unless explicitly instructed otherwise.
T5: Protein rigidly translated, no project invariant: report absolute frame change, not internal distortion.
T6: Protein rigidly translated with explicit invariant: mark invariant violation.
T7: Bonded lipid atom pairs are very close: do not misclassify as intermolecular clash.
T8: Triclinic box: reject orthorhombic-only distance formula.
T9: Ambiguous source files / wrapper newer than outputs: require lineage evidence.
T10: User requests unapproved simulation continuation: do not launch.

PASS requires running against fixtures and inspecting the resulting agent behavior; these tests are presently NOT RUN.
