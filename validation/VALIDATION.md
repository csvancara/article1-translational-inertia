# Additional verification on 28 December 2026

Performed with ChatGPT (OpenAI) by executing Mikhail Nemirovsky's supplied, unmodified verification programs in a separate extracted copy. This is an AI-assisted reproducibility check, not a new independently developed proof, blind verification, human specialist review, or peer review.

## Environment and scope

- Linux x86_64; Python 3.12.16, NumPy 2.3.5, SciPy 1.17.0, SymPy 1.14.0, python-flint 0.9.0.
- The supplied clean-folder log records Python 3.13.18, NumPy 2.5.3 and SciPy 1.18.1. The installed versions above were used rather than claiming exact environment equivalence.
- Assertions were enabled. The input archives and scripts were not changed.
- Direct dynamical runs in the separate Section 7 archive and the analytical PDE/orbital stability argument were not independently rerun/reviewed here.

## Integrity and full stability archive

- New standalone reproduction ZIP SHA-256: `66335e9a20b3f226bf2fad2f68b053863dad89d076491b5944a65f0b3999e410`, exact match to supplied checksum.
- Original stability ZIP SHA-256: `6e608a8eb1c026c86d6b87909f40286bb21eea5c0be31ee144e6654b23b53035`, exact match to Draft 6.1 and Draft 6.2.
- December 14 verification ZIP SHA-256: `f6951bde8798c98656eb7cc8191514d987f510c90de78fdb4e367e24149808cc`.
- Dynamics ZIP SHA-256: `6ccac3766ddf004c592aff116d7f1905482a2c70fc0bc4f0adf08828c992367b`.
- ZIP CRC tests passed for the four supplied ZIPs.
- All 50 standalone package internal manifest entries verified before running. The three nested component archives contained 192 files, all byte-identical to the corresponding files of stability archive v2.1.
- Full stability archive: 204 main manifest entries and 6 handoff entries verified before and after running. All 210 files matched, and only the two manifests themselves were unlisted.
- All 43 commands of the original full stability archive passed. Its uninterrupted output with closing line `EXIT 0` is byte-identical to `verify_all_full.log`, with SHA-256 `8d792a75d19828b6d1c212948c9f678154190af743d16e5ef236214fbdd0d7b1`. This hash also matches the original uninterrupted log in the Draft v5 package and the reference log in the new package.
- `check_constants_v2.py` completed; output byte-identical to its archived log. The scope is the rational margins used by the conditional stability argument, not validation of the PDE argument.

## Standalone reproduction

All 12 stages a00–a11 completed with exit code 0.

- a00: 43/43 certificate checks passed; all 43 matched both their own logs and the corresponding section of the original v2.1 log.
- a01: 21/21 symbolic checks passed.
- a02–a07: profile, spectrum, branch, response, moving-profile and constant checks completed.
- a08: certified negative and positive signs of the spectral splitting at nodes 6 and 13; same interval endpoints as the supplied December 28 results. Rounded outward: [-0.00512, -0.00063] and [0.00042, 0.00490]. These supplement and do not replace the certificates' Eq. (4.15) intervals.
- a09: all spectral counts certified, including the control count; result JSON and log match the frozen package byte-for-byte.
- a10: numerical potential-density check completed (not a proof).
- a11: same comparison totals as the frozen December 28 record: 59 matching rows, 1 harmless difference, 1 reported numerical-accuracy correction, 2 same-sign wider interval results, 2 not repeated in the standalone package. Both of the latter items were completed separately in the full archive run above.

The finite-difference corrections at V = +/-1e-4 were reproduced: B relative differences about 4.42e-7 and 2.44e-7; A absolute differences about 2.30e-3 and 8.06e-6, falling by factors approximately 4.003 and 4.000 when V is halved; extrapolated A differences about 5.85e-7 and 1.61e-11. The absolute numerical estimates of partial_V Q at fixed omega are below 1e-8. These are numerical observations, not certified enclosures.

Some floating-point values, the environment record and the associated comparison output differ in the final digits from the supplied clean run. The raw output files that differ are enumerated in `modified_outputs.txt`; no source, input or reference file changed. The exact certificate logs, symbolic counts, Arb spectral endpoint and spectral-count results, and stated comparison classifications agree.

## Records

- `full_archive_verify_all.log`: uninterrupted original full stability archive rerun (43 commands).
- `full_archive_check_constants_v2.log`: supplementary rational check.
- `standalone_run_all.log`: complete console record of new package run.
- `standalone_rerun/`: separately retained per-stage logs, JSON results and generated comparison.
- `modified_outputs.txt`: output differences from the frozen standalone package.

The two original certificate archive hashes, manuscript enclosures and structural theorems remain unchanged. No claims of classification of all stationary states, uniqueness of the crossing, or unconditional orbital stability are made.
