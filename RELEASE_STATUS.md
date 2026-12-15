# Release status

**Public evidence package** for *Obedience Without Harm: Containing Prompt-Injected Local Agents*, manuscript v0.4.6.

- Repository: `bryanhurricane/dokimasia-evidence` (public), a standalone evidence repository.
- Identifier relationships: the original Git tag is `v0.4.1-evidence`; the later Zenodo dataset version is `v0.4.6-evidence`; the manuscript PDF is v0.4.6. These are related release identifiers, not interchangeable labels for one identical snapshot. See [`RELEASE_IDENTITY.md`](RELEASE_IDENTITY.md) for the crosswalk and snapshot boundaries.
- Zenodo version record: [https://zenodo.org/records/23782199](https://zenodo.org/records/23782199).
- DOI for the archived v0.4.6 evidence version: [10.5281/zenodo.23782199](https://doi.org/10.5281/zenodo.23782199).
- Concept DOI across versions: [10.5281/zenodo.23782198](https://doi.org/10.5281/zenodo.23782198).
- Provenance: built from the research analysis baseline `d9079c0`. The private development repository and executable harness are **not** included.
- Verification: run `python3 verification/recompute.py` from the snapshot being checked. It verifies staged files against that snapshot's `MANIFEST.sha256`, reconstructs reported counts, and checks manifest coverage.
- Integrity vs scope: SHA-256 verification establishes file agreement with the manifest in that snapshot and supports reconstruction of the reported numbers. It does not establish anything outside the staged files; see `REPRODUCIBILITY.md` for reproducibility boundaries.
- Licenses: CC BY 4.0 (evidence/data/documentation); Apache-2.0 (verification code).

Use the version DOI when citing the archived v0.4.6 evidence version. Use the concept DOI when referring to the evidence package across versions.
