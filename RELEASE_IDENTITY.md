# Release identity and citation crosswalk

This document distinguishes the original Git evidence release, the later manuscript/Zenodo version, and the repository's subsequent documentation maintenance. These identifiers are related, but they do not all identify the same immutable snapshot.

## Identifier crosswalk

| Identifier | What it identifies | How to use it |
|---|---|---|
| Git tag `v0.4.1-evidence` | The original public Git evidence release, created 2026-10-26. Its annotated tag object is `6ddcd8352fe5c7467409ec8ee876196f8ac03c2e`, pointing to commit `a8cd345c30dac8743559fab0645538f42c68a32a`. | Use the tag when referring to the original Git release snapshot. The tag name is a repository release label, not the later manuscript or Zenodo version number. |
| Manuscript `v0.4.6` | The preprint PDF included in the later evidence-package state. The release notes record that the PDF was added on 2026-10-27 while the original Git tag remained unchanged. | Cite the manuscript as v0.4.6 when referring to the PDF and its text. |
| Zenodo version `v0.4.6-evidence` | The version-specific dataset record at [Zenodo record 23782199](https://zenodo.org/records/23782199), DOI [10.5281/zenodo.23782199](https://doi.org/10.5281/zenodo.23782199). | Use this version DOI when citing the archived v0.4.6 evidence-package version. It is the fixed citation target for that Zenodo record. |
| Zenodo concept DOI `10.5281/zenodo.23782198` | The Zenodo record family across versions. | Use it when referring to the evidence package as a continuing record across versions, not when a specific archived version is required. |
| Research analysis baseline `d9079c0` | The source analysis baseline identified in the release provenance. | Treat it as provenance for the research analysis, not as the public evidence-repository tag, a manuscript version, or a DOI. |
| `MANIFEST.sha256` | A file-by-file SHA-256 inventory for the repository snapshot in which that manifest appears. | Verify the files against the manifest in the same snapshot. The manifest is not a Git commit hash or DOI, and it does not make different snapshots identical. |

## Snapshot boundaries

The `v0.4.1-evidence` tag is immutable and predates the later documentation and citation updates. The manuscript PDF v0.4.6 was added after the tag; the release notes explicitly record that the PDF addition did not move or replace the tag.

The Zenodo version DOI identifies the archived `v0.4.6-evidence` record. The current GitHub `main` branch has since received documentation-only maintenance, including DOI metadata corrections, clarification of the evidence-package scope, and clarification of the proposed status of the four Behavioral Envelope dimensions. Those later GitHub changes do not rewrite the immutable Git tag or the archived Zenodo record.

Accordingly:

- To inspect the original Git release, check out `v0.4.1-evidence` and run its included verifier.
- To inspect the archived Zenodo version, download the exact version record at DOI `10.5281/zenodo.23782199` and verify the files using the manifest included in that archive.
- To inspect the maintained repository documentation, use the current `main` branch and its current `MANIFEST.sha256`.

Do not use the current `main` manifest as if it were the manifest from the original tag or the archived Zenodo deposit. Each snapshot must be verified against its own manifest.

## Citation guidance

For the fixed archived evidence version, cite the version DOI `10.5281/zenodo.23782199`. For the manuscript, cite *Obedience Without Harm: Containing Prompt-Injected Local Agents*, version 0.4.6. The concept DOI is appropriate for references to the evidence package across versions.

The repository's `CITATION.cff` describes the `v0.4.6-evidence` dataset version and includes both the version DOI and concept DOI. `RELEASE_STATUS.md` summarizes current release status; this crosswalk explains how its identifiers relate.
