<div align="center">
  <a href="https://rasdar-io.web.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rasdar-io/.github/main/assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rasdar-io/.github/main/assets/banner-light.svg">
      <img alt="Rasdar - Observe Every Signal. Guard Every Command." src="https://raw.githubusercontent.com/rasdar-io/.github/main/assets/banner-dark.svg" width="100%">
    </picture>
  </a>

  <p>
    <strong>Observe Every Signal. Guard Every Command.</strong>
    &nbsp;&middot;&nbsp;
    <span dir="rtl">ارصد كل إشارة. واحمِ كل أمر.</span>
  </p>

  <p>
    <a href="https://rasdar-io.web.app/">
      <img src="https://img.shields.io/badge/Website-rasdar--io.web.app-0E9F8E?style=flat-square&logo=googlechrome&logoColor=white" alt="Website">
    </a>
    <a href="https://github.com/rasdar-io/RasdTerm-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/rasdar-io/RasdTerm-releases?style=flat-square&label=RasdTerm&color=0E9F8E" alt="RasdTerm Latest Release">
    </a>
    <a href="https://github.com/rasdar-io/RasdTerm-releases/releases/latest">
      <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-102F3A?style=flat-square" alt="Platforms">
    </a>
    <a href="#security--verification">
      <img src="https://img.shields.io/badge/Telemetry-Zero%20Telemetry-1B4A59?style=flat-square" alt="Zero Telemetry">
    </a>
    <a href="https://www.linkedin.com/company/rasdar">
      <img src="https://img.shields.io/badge/LinkedIn-Rasdar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn">
    </a>
  </p>
</div>

---

## About Rasdar

**Rasdar** builds local-first infrastructure operations, DevSecOps tooling, and modular network/MSP monitoring software for engineering teams across MENA and globally. Every tool is engineered around a strict zero-telemetry architecture, deterministic binary hardening, and operator-first guardrails that protect production environments without cloud lock-in or mandatory accounts.

---

## Product Suite

| Product | Status | Focus | Access |
| :--- | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/rasdar-io/.github/main/assets/rasdterm-icon.svg" width="24" align="absmiddle" alt=""> **RasdTerm** | `Available Now` (`v1.0.2`, Free Forever) | Security-first SSH, SFTP, RDP, VNC, Serial & local DevSecOps workstation | [Website](https://rasdar-io.github.io/RasdTerm-releases/) &middot; [Releases](https://github.com/rasdar-io/RasdTerm-releases/releases/latest) |
| <img src="https://raw.githubusercontent.com/rasdar-io/.github/main/assets/rasdar-one-icon.svg" width="24" align="absmiddle" alt=""> **Rasdar One** | `Coming Soon` | Modular MSP, infrastructure & network operations suite (8 integrated modules) | [Website](https://rasdar-one.web.app/) &middot; [LinkedIn](https://www.linkedin.com/company/rasdar) |

---

### RasdTerm

**RasdTerm** is a security-hardened, environment-aware terminal workstation built for DevSecOps, Cloud, SRE, and SysOps teams:

- **4-Zone Obsidian Cockpit**: Color-coded `PROD`, `STG`, and `DEV` session tabs, Quick Jump (`Ctrl+K`), split layouts (`1x1`, `2x1`, `2x2`), inline Follow-SSH SFTP, and live host telemetry.
- **Zero-Clipboard Secret Vault & OpenBao (`Ctrl+Alt+V`)**: OS-encrypted local vault (Windows DPAPI, macOS Keychain, Linux Secret Service) plus OpenBao KV v2 support that injects secrets directly into PTY stdin.
- **Production Safety Guard & Live Masking**: Pre-execution safety guardrails on destructive `PROD` commands paired with real-time terminal secret masking and multi-chunk key redaction in logs.
- **Fleet Runner, Tunnels & NetTools**: Concurrent multi-host execution with redacted Markdown reports, global `-L` / `-R` / `-D` tunnel control, built-in TCP port scan, DNS, ping, traceroute, Cloud/K8s context HUD, and 27 DevSecOps runbooks.

#### Quick Install (SHA-256 Verified)

```powershell
# Windows (PowerShell)
irm https://rasdar-io.github.io/RasdTerm-releases/install.ps1 | iex
```

```bash
# Linux & macOS (Apple Silicon)
curl -fsSL https://rasdar-io.github.io/RasdTerm-releases/install.sh | bash
```

Links: [Download Page](https://rasdar-io.github.io/RasdTerm-releases/) &middot; [Latest Release](https://github.com/rasdar-io/RasdTerm-releases/releases/latest) &middot; [SHA256SUMS.txt](https://github.com/rasdar-io/RasdTerm-releases/releases/latest/download/SHA256SUMS.txt)

---

### Rasdar One (Coming Soon)

**Rasdar One** unifies MSP operations, zero-trust access, network discovery, and IT service workflows into eight modular components:

| Module | Capability |
| :--- | :--- |
| **RasdNet** | Automated SNMP, NetFlow, and LAN/WAN topology discovery with real-time link telemetry. |
| **RasdCore** | Cross-platform endpoint RMM for fleet inventory, patch orchestration, and remote remediation. |
| **RasdID** | Identity directory, RBAC policy enforcement, SSO federation, and just-in-time access elevation. |
| **RasdVault** | Centralized team credential broker with short-lived ephemeral SSH certificates and secret rotation. |
| **RasdShield** | Continuous security posture auditing, baseline compliance checks, and anomaly alerting. |
| **RasdDesk** | Integrated MSP ticketing, SLA tracking, and operator runbook handoffs tied directly to host telemetry. |
| **RasdInsight** | Custom operational dashboards, capacity forecasting, and automated executive/compliance reporting. |
| **RasdPay** | Multi-tenant MSP contract metering, usage invoicing, and regional payment gateway support. |

---

## Engineering Principles

| Principle | Commitment |
| :--- | :--- |
| **Local-First & Zero Telemetry** | All keys, sessions, vaults, and audit transcripts remain on your workstation with no phone-home analytics. |
| **Verifiable Hardening** | Release artifacts undergo automated post-build integrity verification and publish reproducible `SHA256SUMS.txt`. |
| **Operator Ergonomics** | Keyboard-centric workflows, environment boundaries (`PROD` / `STG` / `DEV`), and safe execution guardrails reduce human error. |
| **Built for MENA & Global Operations** | Designed for high-latency links, strict data-residency requirements, and multi-region infrastructure teams. |

---

## Security & Verification

> [!NOTE]
> Every **RasdTerm** release ships with `SHA256SUMS.txt` and enforces Electron hardening fuses verified post-build (`OnlyLoadAppFromAsar = Enabled`, `EnableEmbeddedAsarIntegrityValidation = Enabled`, `EnableCookieEncryption = Enabled`, `EnableNodeCliInspectArguments = Disabled`), with zero mandatory accounts or background tracking.

---

## Official Channels

| Channel | URL |
| :--- | :--- |
| **Rasdar Website** | https://rasdar-io.web.app/ |
| **Rasdar One** | https://rasdar-one.web.app/ |
| **RasdTerm** | https://rasdar-io.github.io/RasdTerm-releases/ |
| **Releases & Installers** | https://github.com/rasdar-io/RasdTerm-releases |
| **LinkedIn** | https://www.linkedin.com/company/rasdar |
| **GitHub Organization** | https://github.com/rasdar-io |
