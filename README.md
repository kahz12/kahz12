
# Hey, I'm Ale

**Python & Go Developer** | **Local-First AI & MCP** | **Security Tooling** | **Bogotá, Colombia (UTC-5)**

**Open to part-time remote and freelance work.** [Details below](#work-with-me).

> I live with a C5 spinal cord injury, so I engineer and operate my entire stack from an Android phone: Termux on the phone, SSH over Tailscale into a headless Ubuntu server, and KDE Connect to my laptop.
> That constraint shapes everything I build: small binaries, offline-first AI, and tools that run on the hardware you already have.

---

## Flagship Projects

| Repo | What it does | Proof |
|------|--------------|-------|
| **[DroidMCP](https://github.com/kahz12/DroidMCP)** · Go | Native MCP servers for Android/Termux. Self-contained ARM64 binaries that give any MCP client (Claude Code, Gemini CLI, your own) access to files, SMS, contacts, calendar, sensors, network and more. | 14 servers · cosign-signed releases · lint + gosec in CI |
| **[Work-Agents](https://github.com/kahz12/Work-Agents)** · Python | One-command security and quality audit for Python projects. Rule-based engines (AST, Bandit, OSV) check code, secrets, dependencies and infrastructure; a baseline makes CI fail only on new findings. | 97% coverage gate in CI · SARIF 2.1.0 for GitHub Code Scanning |
| **[Grimore-MD](https://github.com/kahz12/Grimore-MD)** · Python | Local-first knowledge engine for Markdown and document vaults. Offline LLM tagging, semantic indexing and hybrid retrieval (BM25 + vectors) on Ollama. | Retrieval eval harness (Hit@k, MRR) · 100+ test files |
| **[NetPresence-Sentinel](https://github.com/kahz12/NetPresence-Sentinel)** · Python | Home presence detection and IoT security daemon for Home Assistant. Passive ARP/DHCP/mDNS capture, a HOME/GRACE/AWAY state machine, and spoofing or unknown-device alerts over MQTT and Telegram. | Rootless read-only container · hardened systemd unit · ruff + mypy in CI |
| **[DroidNet-Sentinel](https://github.com/kahz12/DroidNet-Sentinel)** · Python | Wi-Fi network auditor that runs from the phone (Termux) or Linux. Host discovery, service fingerprinting, CVE and exploit cross-referencing, scan-to-scan diffs and an authenticated dashboard. | Authorized-use only · CI |
| **[ScannUs](https://github.com/kahz12/ScannUs)** · Python | AI-driven OSINT framework. Multi-engine search, automated dork generation, entity graphs and structured evidence export. | Runs on Linux, macOS, Windows and Termux · CI |

---

## How I Build

I use AI coding agents (Claude Code, Antigravity) as part of my workflow, the same way I use a linter or a debugger.
I decide what gets built and how it should work, then review and test what the agents produce.

---

## Work With Me

Available for **part-time remote** and **freelance** projects:

- **Backend & tooling** in Python and Go
- **MCP servers and AI integrations**, local or cloud
- **LLM and RAG evaluation**: building test sets, measuring retrieval, finding failure cases
- **Security testing and hardening** for small networks and self-hosted services, and security gates in CI
- **Home automation** with Home Assistant and MQTT

**Languages:** Spanish (native) · English (professional written · async-first)

- **Email:** [ale12dev@gmail.com](mailto:ale12dev@gmail.com)
- **GitHub:** open an issue or discussion in any repository

---

> *"Control the system before the system controls you."*
