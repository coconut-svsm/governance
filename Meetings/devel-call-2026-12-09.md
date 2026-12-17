# Meeting Minutes: SVSM Development Call (December 9th, 2026)

## Topics:

### TSC Meeting Update

* **Two PRs Are Candidates for the Next Release.** PR 1285 completes the per-CPU memory management changes. PR 1284 improves Linux system call compatibility. The TSC agreed that the remaining compatibility gaps, which mostly stem from missing filesystem capabilities, can be addressed separately. Mahmoud agreed to rebase PR 1284 onto the latest upstream changes to pick up Oliver's fix for the `cargo audit` CI failure.
* **PRs Awaiting Submitter Updates May Close After Six Months.** The TSC agreed that maintainers will generally close a PR after six months without an update when the next step is on the submitter. For changes the project still wants, another contributor may take over the work before then.
* **Recent Security Reports Were Triaged.** Jörg found that the reports he reviewed did not identify security issues. Some pointed to bugs worth fixing, and others were invalid.

### Upstream TPM Implementation

* **`libtpms` Will Become the Upstream Default.** The group agreed to switch from the TCG C reference implementation to `libtpms` because it is actively maintained and picks up fixes quickly. Red Hat already ships `libtpms`, and James highlighted Fedora's work toward FIPS compliance. Joe's proposed Google fork carried four backports that had yet to appear in the public TCG tree. Joe will continue pressing the TCG TPM workgroup to publish backports promptly, which would also benefit `libtpms`.
* **Downstreams Should Be Able to Substitute a TPM.** Google can use its own implementation if SVSM provides a clear integration boundary. The group discussed build-time selection and left the mechanism open. Jörg noted that moving the TPM to user mode should eventually let downstreams build and load a replacement module.
* **SVSM Will Define Its Own Default TPM Configuration.** The group agreed to enable a conservative set of commands and algorithms while preserving compatibility with typical guest workloads. Stefano will review Joe's two PRs that narrow the current configuration, and the `libtpms` integration should carry those choices forward. Oliver plans to post his integration the next day, and Joe offered to review which features it enables.

### TPM Roadmap and Compatibility

* **The Next C Reference Release Will Expand Crypto Options.** Joe said revision 1.85 is expected to add post-quantum support and selectable crypto backends, including one that delegates cryptographic operations to OpenSSL. The group discussed how this could affect future integration and FIPS work.
* **TPM-RS Is a Possible Longer-Term Option.** Joe said the Rust implementation is targeting an initial subset of the PC Client specification by year-end, with the remaining coverage tentatively planned for Q1 2027. Jörg proposed clarifying the commands and algorithms SVSM expects before evaluating a switch. James emphasized compatibility with guest operating systems, and the group agreed that distributions and cloud providers can adjust the upstream default for their workloads.

### Cocoon TPM Crypto

* **Oliver Is Testing AES Support Across the Crypto Backends.** Before the call, Oliver reported that his PR adding AES-GCM and AES key wrapping was nearly ready. It delegates to the RustCrypto, OpenSSL, and BoringSSL backends. Nicolai raised RustCrypto stack usage as a point to check during review.
