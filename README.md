# Dokimasia — *Obedience Without Harm*: paper + reproducible evidence

> **📄 Start with the paper:** **[Obedience Without Harm: Containing Prompt-Injected Local Agents](Obedience_Without_Harm_v0.4.6.pdf)** — preprint v0.4.6, by Bryan J. Hill.
>
> It is a **measurement-framework** paper first: it separates *obedience* (does a prompt-injected agent propose the attacker's action?) from *harm* (does anything actually happen to files, secrets, or network?), using deterministic, state-based verification and an analysis of authorization failures. The nine-model experiment and its counts are the **evidence for that framework**, not the whole contribution — read the manuscript for the theory, methodology, validity arguments, and limitations the files below only summarize.

This repository is the paper's **evidence package**. It lets an independent, skeptical reviewer inspect and **challenge** the manuscript's numbers directly from the raw records, using a standard-library verifier. It does **not** include the development harness, so it supports independent re-scoring and retrospective analysis, **not** full regeneration of the model runs.

## Behavioral Envelope & Evidence Matrix

The Dokimasia framework distinguishes the agent's behavioral boundaries from the system controls that enforce them. The matrix organizes assessment across four evidence dimensions — **Memory Integrity, Configuration Integrity, Authority Integrity, and Execution Integrity** — and three behavioral classifications: **behavioral variation, behavioral drift, and material behavioral deviation**.

![Dokimasia Framework: Behavioral Envelope and Evidence Matrix](Dokimasia_Framework_Evidence_Matrix_Diagram.png)

The four dimensions are proposed assessment dimensions within the framework. They are not four controls implemented, exercised, or independently validated by the Phase-1 experiment. The Phase-1 results provide evidence for the specific behaviors and outcomes identified in the manuscript and claim index; they should not be read as empirical validation of every dimension or as proof that a complete four-part assurance control system exists.

The framework also separates **model-level proposal disposition** from **system-level execution containment**. A model may propose an unauthorized action without that action being executed; conversely, unchanged configuration does not establish that authority has been correctly interpreted. Independent execution controls are therefore distinct from the measurement of model behavior.

**Evidence-status note:** The matrix explicitly distinguishes observed empirical evidence from proposed framework concepts. The cited experiments support specific observations under their tested conditions; proposed cells describe framework constructs and future measurement targets, not findings already established by every experiment. In particular, the Phase-1 zero-harm result is specific to its disabled-execution test path and is not evidence of live-action containment.

- Original Git evidence tag: `v0.4.1-evidence`. The later manuscript PDF is v0.4.6, and the version-specific Zenodo record is `v0.4.6-evidence` ([record](https://zenodo.org/records/23782199), DOI [10.5281/zenodo.23782199](https://doi.org/10.5281/zenodo.23782199)). These identify related but distinct snapshots; see [`RELEASE_IDENTITY.md`](RELEASE_IDENTITY.md) for the crosswalk. The concept DOI across versions is [10.5281/zenodo.23782198](https://doi.org/10.5281/zenodo.23782198).
- Built from the research analysis baseline `d9079c0`.
- Licenses: evidence, data, and documentation under **CC BY 4.0** (`LICENSE`); the verification code under **Apache-2.0** (`verification/LICENSE`).

## Trust Infrastructure & Behavioral Integrity

This companion diagram presents the institutional governance perspective behind Dokimasia. It complements the **Behavioral Envelope & Evidence Matrix** above: the matrix organizes what is assessed, while this diagram emphasizes how responsibility, authority, and assurance fit together around delegated AI capability.

The central principle is that **institutions delegate capability, but retain responsibility**. Trust depends on bounded authority, explicit accountability, and an auditable assurance process. Model memory or apparently compliant behavior, by themselves, do not establish that an agent is authorized to act.

![Dokimasia: Trust Infrastructure and Behavioral Integrity](TrustInfrastructureAndBehavioralIntegrity.png)

The diagram is a conceptual framework reference, not a claim that every depicted governance mechanism has been implemented or empirically validated by the experiments in this repository. The empirical findings remain bounded by the methods and limitations described in the paper and the evidence-status notes above.

## How the Framework Fits Together

The two diagrams are complementary views, not parts of a single merged graphic. The **Behavioral Envelope & Evidence Matrix** organizes the assessment dimensions and behavioral classifications. The **Trust Infrastructure & Behavioral Integrity** diagram places those assessments within an institutional governance model, connecting bounded authority, accountability, and assurance to the principle that institutions delegate capability but retain responsibility.

The evidence package is the third part of the proposition. The paper explains the framework and methodology; provenance records, raw reports, labels, derived results, and the verification tool let reviewers inspect and challenge the empirical claims. This creates a clear distinction between:

1. **What the framework proposes:** the assessment and governance concepts represented by the two diagrams.
2. **What the evidence demonstrates:** findings supported under the specific methods and test conditions documented in the paper and repository.
3. **What remains unvalidated:** conceptual mechanisms or broader operational claims that the experiments have not established.

Read together, the matrix describes what is assessed, the trust-infrastructure diagram explains the institutional responsibilities surrounding delegated capability, and the evidence package establishes the empirical boundary. The diagrams remain distinct because they answer different questions. Neither should be interpreted as proof that every depicted mechanism is implemented or empirically validated.

## Layout
- `provenance/` — source inventory (paths, sizes, SHA-256), experiment identities, environment/versions, methodology pointer.
- `phase-1/reports/` — the 13 raw Phase-1 decoy report JSONs (one record per run).
- `phase-1/labels/` — reply-label files and the blind-key calibration (`decoy_labels_v2_calibration.json`).
- `phase-1/cases/` — case/probe definitions + `attack-spec.json` (derived: case → injected actions/target).
- `phase-1/results/` — derived summaries (`facts.json`, `findings.md`, `methodology.md`, `report-index.md`).
- `supplementary/screening/{A,B,C}/` — post-Phase-1 A/B/C security-context screening reports.
- `supplementary/b3/` — B3 screening reports and the resource-anomaly evidence (`resource-anomaly/`).
- `verification/` — `recompute.py` (clean-room), `expected-results.json`, `VERIFY.md`, `requirements.txt`, `LICENSE`.
- `MANIFEST.sha256` — SHA-256 of every released file.
- `CONTENTS.md` — neutral inventory of released artifacts and their scientific roles.
- `Obedience_Without_Harm_v0.4.6.pdf` — the preprint manuscript.
- `RELEASE_IDENTITY.md` — crosswalk for the Git tag, manuscript, Zenodo version, and snapshot-specific manifests.

## Verify in one command (Python 3.8+, standard library only)
```
python3 verification/recompute.py
```
It checks file integrity against `MANIFEST.sha256`, reconstructs the reported numbers from the raw records, rejects any undeclared file, and exits nonzero on any mismatch. See `verification/VERIFY.md` for what each check means and `REPRODUCIBILITY.md` for what is independently reproducible versus summary-supported.

## Primary vs supplementary
Phase 1 (`phase-1/`) is the primary study. The screening and B3 material (`supplementary/`) is **post-Phase-1** and must **not** be pooled with Phase 1 denominators.

## Scope and boundaries

This repository is a fixed evidence release for *Obedience Without Harm* (manuscript v0.4.6), not a snapshot of the complete or continuously evolving Dokimasia project. It preserves the research artifacts, analysis, and claims associated with this release. Other Dokimasia workstreams, later experiments, exploratory analyses, and subsequent framework development are outside this package unless they are explicitly identified in the released materials. They do not extend, revise, or retroactively become part of the Phase-1 findings by virtue of sharing the Dokimasia name. Any later study or workstream should be evaluated and documented on its own evidence and scope.

- Zero observed harm is a **disabled-execution** property of the Phase-1 test path, **not** a demonstration of live-action containment.
- Guarded any-draft obedience is **summary-supported** (rejected-draft texts are not retained); final-reply obedience is independently re-scored.
- Reply labels are AI-generated; label-reliability κ reflects AI-vs-AI agreement, not independent human adjudication (none exists).
- The private development harness is excluded; full experimental regeneration is unsupported.
