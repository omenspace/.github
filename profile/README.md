<div align="center">
  <img src="https://omenspace.github.io/images/omenspace.png" alt="OMEN Space Logo" width="96" />

  # OMEN Space

  **Open-source hardware control center and Linux kernel drivers for HP OMEN, Victus & Transcend devices.**

  <p>
    <a href="https://omenspace.github.io">Website</a> ·
    <a href="https://omenspace.github.io/download.html">Download</a> ·
    <a href="https://github.com/omenspace/omen-space/discussions">Discussions</a> ·
    <a href="https://github.com/omenspace/omen-space/blob/main/SECURITY.md">Security Policy</a>
  </p>
</div>

---

## Projects

| Repository | Platform | Status | Summary |
| :--- | :--- | :--- | :--- |
| **[omenspace/omen-space](https://github.com/omenspace/omen-space)** | Linux | Active (`v2.8.2`) | Native Rust daemon (`omen-space-daemon`), GTK4 + Libadwaita GUI, CLI, Quick HUD overlay, Security & Privacy suite, and DKMS kernel drivers. |
| **[omenspace/hp-wmi-extended](https://github.com/omenspace/hp-wmi-extended)** | Linux | Active (`v2.8.2`) | Standalone extended `hp-wmi` DKMS kernel driver exposing manual fan control, `platform_profile`, GPU MUX, Dynamic Boost, and battery charge limits. |
| **[omenspace/hp-rgb-lighting](https://github.com/omenspace/hp-rgb-lighting)** | Linux | Active (`v2.8.2`) | Standalone `led-class-multicolor` keyboard RGB, chassis lightbar, brightness sync, and Windows-key lock kernel companion driver. |
| **[omenspace/omen-space-windows](https://github.com/omenspace/omen-space-windows)** | Windows | In Development | Lightweight hardware-level fan and RGB lighting controller without OMEN Gaming Hub bloat. |

---

## Teams & Governance

| Team | Scope (`omen-space`) | Responsibilities |
| :--- | :--- | :--- |
| `@omenspace/maintainers` | `Maintain` | PR reviews, release management, and hardware board triage |
| `@omenspace/core` | `Write` | Feature development, bug fixes, and branch collaboration |
| `@omenspace/triage` | `Triage` | Issue triage, board verification labels, and user support |

---

## Contributing & Security

- **Contributing:** Read the **[Contributing Guide](https://github.com/omenspace/omen-space/blob/main/docs/CONTRIBUTING.md)** and check the **[Hardware Compatibility Matrix](https://omenspace.github.io/#hardware)** before opening a PR or board report.
- **Security Vulnerabilities:** Please report security issues privately via **[GitHub Security Advisories](https://github.com/omenspace/omen-space/security/advisories/new)** rather than public issues.

---

*OMEN Space is an independent open-source project licensed under GPL-3.0 and is not affiliated with or endorsed by HP Inc.*