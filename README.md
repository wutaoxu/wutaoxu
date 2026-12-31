# Wilson Xu (Wutao Xu)

**Python automation for Linux NIC testing & structured evidence collection**

I help network QA and validation teams turn manual NIC troubleshooting and testing commands into repeatable Python collectors and handoff-ready evidence packages.

## Focus Areas

- **NIC evidence collection**: one-command capture of `lspci`, `ethtool -i/-k/-S`, `ip -s link`, `/proc/interrupts`, queue counts, and filtered `dmesg`
- **Structured reporting**: JSON + HTML summaries with environment metadata and missing-field hints
- **Remote test automation**: SSH-based batch execution, connection pooling, and structured JSON logs for lab/server fleets
- **Test scaffolding**: `pytest` + Linux `netns/veth` smoke and regression scripts
- **Failure log bundles**: reproducible log packaging for handoff to driver/dev teams
- **Packet tooling**: Python / Scapy utilities for packet-level validation

## What I Do Not Do

- Root-cause diagnosis guarantees or performance SLA commitments
- On-site hardware burn-in or long-term lab residency
- Front-end / general web development

My goal is simple: make testing and evidence collection **complete, repeatable, and version-aware**, so your own engineers can focus on diagnosis.

## Featured Projects

- **[rprobe](https://github.com/wutaoxu/rprobe)** — Lightweight SSH probe and remote automation framework for network testing. Supports batch background task execution, connection pooling, health checks, and structured JSON logging. Built with strong test coverage (~812 unit tests, ~70% coverage).
- **[PktGen](https://github.com/wutaoxu/PktGen)** — Python GUI packet construction tool built with Scapy for network testing and packet-level validation.

Together, these cover the two ends of automated network validation: **generating test traffic** and **executing remote tests / collecting structured evidence**.

## Tech Stack

`Python` · `Linux` · `SSH` · `ethtool` · `iproute2` · `sysfs` · `pytest` · `Scapy` · `subprocess` · `Bash` · `JSON` · `Jinja2`

## Working Style

- Remote-first, async-friendly
- Clear scope, small deliverables, reproducible test setup
- Comfortable with Linux `netns/veth` labs before touching customer hardware
- Happy to start with a small paid pilot or evidence-collector sample

## Contact

Open a GitHub issue on the relevant repo, or reach me through Freelancer / Upwork.
