# Release status

**Public evidence release** for *Obedience Without Harm: Containing Prompt-Injected Local Agents*, manuscript v0.4.6.

- Repository: `bryanhurricane/dokimasia-evidence` (public) — a fresh-history evidence repository.
- Release identity: git tag `v0.4.1-evidence`, Zenodo dataset version `v0.4.6-evidence`, and `MANIFEST.sha256`. These identifiers refer to the same evidence package in their respective release systems; the manuscript version is v0.4.6.
- Zenodo record: [https://zenodo.org/records/23782199](https://zenodo.org/records/23782199).
- DOI for this exact version: [10.5281/zenodo.23782199](https://doi.org/10.5281/zenodo.23782199).
- Concept DOI across versions: [10.5281/zenodo.23782198](https://doi.org/10.5281/zenodo.23782198).
- Provenance: built from the research analysis baseline `d9079c0`. The private development repository and the executable harness are **not** included.
- Verification: `python3 verification/recompute.py` reproduces the reported counts and the clean-room scoring from the raw records; all files match `MANIFEST.sha256`, and the coverage check reports no undeclared files.
- Integrity vs scope: SHA-256 verification proves the released files equal the recorded source material and that the numbers reconstruct. It is not a claim about anything outside the files; see `REPRODUCIBILITY.md` for reproducibility boundaries.
- Licenses: CC BY 4.0 (evidence/data/documentation); Apache-2.0 (verification code).

The Git tag, Zenodo version, manuscript version, and manifest fingerprint are distinct identifiers. Use the version DOI when citing this fixed evidence release. Use the concept DOI when referring to the evidence package across versions.
