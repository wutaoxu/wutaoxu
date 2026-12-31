# Wilson Xu (Wutao Xu)

**Python automation for Linux NIC testing & structured evidence collection**

I help network QA and validation teams turn manual NIC troubleshooting commands into repeatable Python collectors and handoff-ready evidence packages.

## Focus Areas

- **NIC evidence collection**: one-command capture of `lspci`, `ethtool -i/-k/-S`, `ip -s link`, `/proc/interrupts`, queue counts, and filtered `dmesg`
- **Structured reporting**: JSON + HTML summaries with environment metadata and missing-field hints
- **Test scaffolding**: `pytest` + Linux `netns/veth` smoke and regression scripts
- **Failure log bundles**: reproducible log packaging for handoff to driver/dev teams
- **Packet tooling**: Python / Scapy utilities for packet-level validation

## What I Do Not Do

- Root-cause diagnosis guarantees or performance SLA commitments
- On-site hardware burn-in or long-term lab residency
- Front-end / general web development

My goal is simple: make evidence collection **complete, repeatable, and version-aware**, so your own engineers can focus on diagnosis.

## Featured Project

- **[PktGen](https://github.com/wutaoxu/PktGen)** — Python GUI packet construction tool built with Scapy for network testing and packet-level validation.

## Tech Stack

`Python` · `Linux` · `ethtool` · `iproute2` · `sysfs` · `pytest` · `Scapy` · `subprocess` · `Bash` · `JSON` · `Jinja2`

## Working Style

- Remote-first, async-friendly
- Clear scope, small deliverables, reproducible test setup
- Comfortable with Linux `netns/veth` labs before touching customer hardware
- Happy to start with a small paid pilot or evidence-collector sample

## Contact

Open a GitHub issue on the relevant repo, or reach me through Freelancer / Upwork.
