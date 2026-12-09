# Meeting Minutes: SVSM Development Call (December 2nd, 2026)

## Topics:

### TSC Meeting Update and Holiday Schedule

* **December 16th Is the Last Call of the Year:** Jörg will host the final development call on December 16th. Calls will resume in January. Jörg also plans to handle the December development release after his last regular working day on December 15th.

### Rust Toolchain and Dependency Management

* **The Compiler Update Policy Needs Downstream Input:** A security fix in a Rust dependency can raise its minimum compiler version beyond what a stable distribution provides. Carlos and Luigi will ask how SUSE and Red Hat handle such updates. Adam said Google Cloud can update its Rust toolchain readily because it builds in a Docker container for reproducibility. The project will continue gathering downstream requirements before settling on an update policy.
* **The Core SVSM Is the Priority for Reducing Dependencies:** James emphasized keeping the embedded SVSM's dependency tree small. Jörg pointed to the host-side attestation proxy's HTTP stack as another large dependency tree and said the project prefers to keep a single minimum Rust version across the workspace. The feasibility of reducing dependencies remains open.

### Pull Request Review Workflow

* **Draft Status Will Show When a PR Needs Work:** The TSC proposed using GitHub's draft state because changing labels requires triage permissions that some contributors lack. A draft PR needs more work from its submitter or is waiting on a dependency. Marking it ready for review signals that the submitter considers it ready to merge.
* **Maintainers and Submitters Will Update the Status as Work Progresses:** Maintainers will return a PR to draft when review feedback requires changes or more input. The submitter can mark it ready again after addressing the feedback. No objections were raised on the call. Jörg expects Jon Lange to submit a PR updating `CONTRIBUTING.md` before the project starts enforcing the workflow.

### TCG TPM Security Fixes and Fedora Packaging

* **The TSC Discussed How to Carry Fixes Pending Upstream:** Jörg reported that COCONUT had received requests to fix vulnerabilities in the TCG reference TPM it uses. The options discussed included maintaining a patched fork and applying patches to the submodule at build time, as proposed in an open PR. James also suggested asking distributions whether they could maintain a patched source tree together.
* **Fedora's Packaging Work Could Inform an Upstream Switch:** Luigi said Oliver Steffen is working on using Fedora's packaged `swtpm` stack. James reported that `libtpms` had backported one of the fixes under discussion to its stable branches and flagged likely integration work with SVSM's `libcrt`. Jörg proposed evaluating the same stack for upstream COCONUT. Luigi will follow up with Oliver and invite him to a future call. The upstream choice remains open.

### Verus Formal Verification in CI

* **The Formal Verification Check Is Failing:** Jörg reported that a C++ compiler update on the GitHub runner caused a build failure in a Verus dependency. Ziqiao Zhou has submitted a PR, and the CI failure remains unresolved.
