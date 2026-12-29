# Article 1 — computational reproducibility

**Manuscript:** Clinton Svancara and Mikhail Nemirovsky, *Internal Organization and Differential Translational Inertia in Localized Field Objects*, Draft 6.2 (28 December 2026).

**Deposit version:** v1.0.0 — computational materials accompanying Draft 6.2 (28 December 2026).

These materials are made available under the licenses described below. No journal acceptance, peer review or DOI is asserted.

## Scope

The structural results are the existence of exact localized configurations with equal frozen contributions and opposite signs of differential translational inertia (Theorem 5.1), and the existence of exact localized configurations with equal frozen contributions and equal negative momentum-sector eigenvalues but distinct negative inertias (Theorem 6.1). The certified minimum separation in the latter result is 0.114. These are existence results in the fixed model, not a classification of all states. Orbital stability remains conditional on the separate analytical hypotheses in the manuscript.

This deposit preserves the authors' frozen computational certificates and the separate AI-assisted audit repetition. It does not present the audit as a blind re-derivation, as specialist review or as peer review. The second audit used the earlier report and the original certificates. The authors' enclosures in Section 4 are not replaced by the audit's intervals.

## Files

| File | Purpose |
|---|---|
| `Inertia_Complete_Stability_Audit_v2.1_2026-12-10.zip` | Original immutable full certificate bundle; verification commands and archived logs |
| `Dynamical convergence verification data (2026-12-12).zip` | Separate direct dynamical corroboration data and programs for Section 7; not rerun in this validation |
| `Verification_Package_Draft_v5_2026-12-14.zip` | Uninterrupted December 14 reproduction log and supplementary checks |
| `Independent_Computational_Reproduction_Article1_2026-12-28.zip` | December 28 separately written reproduction programs, three original certificate components, inputs, logs, results, dependencies and comparison record |
| `Supplementary_Check_Full_Archive_v2.1_2026-12-28.txt` | December 28 full-archive checks, including the items not repeated in the standalone audit package |
| `Independent_Computational_Reproduction_Article1_2026-12-28.zip.sha256` | Supplied checksum of the new archive |
| `CLEAN_RUN.log` | Supplied December 28 clean-folder run log |
| `validation/` | Additional AI-assisted execution logs, results and validation record from the supplied package and full archive |
| `SHA256SUMS.txt` | SHA-256 manifest for every other file in this deposit |

The original component ZIPs and all input records are preserved byte-for-byte. File naming suffixes added by local downloads have been removed without changing archive bytes. The first audit archive dated December 12 could not be located; it is not represented as available. The new December 28 package is a separate reproduction, not a reconstruction or copy. Any historical reference inside an immutable input archive has been left intact for provenance. In particular, earlier article numbers and working manuscripts included in the original certificates are historical supporting records, not the current publication sequence or the current submitted manuscript. Any stability claims in those historical records must be read subject to the explicitly conditional status stated in Draft 6.2. The manuscript itself is not included in this deposit.

## Reproduction

From the extracted repository root on a system with SHA-256 utilities:

```bash
sha256sum -c SHA256SUMS.txt
sha256sum -c Independent_Computational_Reproduction_Article1_2026-12-28.zip.sha256
```

Extract the full stability archive into a fresh folder. Follow `START_HERE.md` and the bundled dependency instructions, then run the two manifests and the unmodified `verify_all.py` (do not use Python optimization, which disables assertions). For comparison with the archived log, append the closing line `EXIT 0` only if execution completes successfully.

```bash
sha256sum -c SHA256SUMS.txt
sha256sum -c HANDOFF_SHA256SUMS.txt
python verify_all.py > /tmp/article1_verify_all.log && printf 'EXIT 0\n' >> /tmp/article1_verify_all.log
cmp /tmp/article1_verify_all.log verify_all_full.log
python supplements/stability_lemmas_v2/check_constants_v2.py > /tmp/article1_constants.log
cmp /tmp/article1_constants.log supplements/stability_lemmas_v2/check_constants_v2.log
```

Extract the new standalone reproduction archive into a **different** fresh folder. Within its top-level directory, verify its manifest before executing any programs. See its own README and pinned `requirements.txt`. Use an isolated Python environment.

```bash
sha256sum -c SHA256SUMS.txt
python -m pip install -r requirements.txt
bash run_all.sh
```

The standalone script rewrites its extracted logs, results and comparison record. It does not alter the ZIP. Floating-point output can differ in the final digits on another software/hardware stack. The supplied December 28 rerun used the versions in the pinned requirements. The additional execution described in `validation/VALIDATION.md` used a different installed Python/NumPy/SciPy stack; its recorded output is separate.

## Licensing

Original computational code is licensed under the [MIT License](LICENSES/MIT.txt). Original data, documentation, verification records and logs are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSES/CC-BY-4.0.txt). See [LICENSE.md](LICENSE.md) for the scope of these licenses, including the unchanged nested archives and existing third-party rights.

## Citation

Svancara, C., and Nemirovsky, M. (2026). *Internal Organization and Differential Translational Inertia in Localized Field Objects*. Manuscript, Draft 6.2. Computational reproducibility materials, version v1.0.0, dated December 28, 2026. Cite the repository release URL for this version when available. See `CITATION.cff`.
