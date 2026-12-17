# Meeting Minutes: SVSM Development Call (December 16th, 2026)

## Topics:

### TSC Meeting Update and December Release

* **The TSC Reviewed the December Release Candidates.** The TSC discussed PR 1285 for per-CPU memory management and a second candidate that was nearly ready and still needed review. Jörg will look at how to split a larger PR planned for a later release into smaller pieces for review.
* **The TSC Discussed the Order of the TPM Changes.** Jörg favored avoiding changes to the current TPM implementation solely to address the CVEs if the switch to `libtpms` is imminent. James confirmed that he had received the request to review which TPM features and algorithms the configuration PRs disable. That review can wait until January.

### Early 2027 Plans

* **Jörg Will Update the Development Roadmap.** Jörg plans to update the development plan and present his proposed next steps to the community early in 2027. Other contributors can add their own priorities. A project website is also in development, and Jörg expects to show it to the community before it goes public.
* **Security Reports Will Go to a Private Mailing List.** Jörg plans to route the reporting address to a private list so several people receive reports directly. The discussion also covered the triage burden of AI-generated reports. Jörg proposed a one- or two-week default embargo, with downstream users able to request more time. The embargo policy remains open.
* **Development Calls Will Resume in January.** This was the final call of 2026.

### KVM Planes Fixes and Linux Branch Rebase

* **Google Requested Review of Three Linux PRs.** Jackie posted five patches across three PRs against COCONUT's Linux 7.2-based `svsm` branch. The patches address lockups and crashes Google encountered while porting the planes patches to its older kernel. Adam can respond to review comments while Jackie is away.
* **The Fixes Should Also Go to the KVM List.** James asked Adam to share the fixes with KVM reviewers because the planes work has users beyond COCONUT. Adam agreed to compare the fixes with the patches already posted to the list to see which issues had been addressed. Jörg will review the PRs and check for overlap with David Woodhouse's fixes while preparing to rebase the `svsm` branch onto Linux 7.4 early in 2027.
* **A Shared Planes Tree Depends on a Stable Upstream Base.** The discussion identified Paolo's memory-attributes work and David's x86 planes patches as the expected starting point. Once that base is available, Jörg plans to propose consolidating the existing trees into a shared development tree for follow-on work, including SNP and VSM support.
