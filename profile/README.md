<div align="center">
  <img src="https://omenspace.github.io/images/omenspace.png" alt="OMEN Space Logo" width="110" />

  # OMEN Space

  **Independent open-source hardware control center for HP OMEN, Victus & Transcend laptops.**

  <p>
    <a href="https://omenspace.github.io">Website</a> ·
    <a href="https://github.com/omenspace/omen-space/releases/latest">Latest Release</a> ·
    <a href="https://github.com/omenspace/omen-space/security/advisories/new">Security Advisories</a>
  </p>
</div>

---

## Repositories

| Repository | Platform | Description |
| :--- | :--- | :--- |
| **[omenspace/omen-space](https://github.com/omenspace/omen-space)** | Linux | Native Rust daemon (`omen-space-daemon`), GTK4 + Libadwaita GUI, CLI, tray/overlay, and DKMS kernel drivers (`hp-wmi` & `hp-omen-extra`). |
| **[omenspace/omen-space-windows](https://github.com/omenspace/omen-space-windows)** | Windows | Hardware-level fan and lighting controller for HP OMEN & Victus laptops. |
| **[omenspace/omenspace.github.io](https://github.com/omenspace/omenspace.github.io)** | Web | Official OMEN Space project website and installation portal (`https://omenspace.github.io`). |

## Quick Linux Install

```bash
curl -sSL https://raw.githubusercontent.com/omenspace/omen-space/main/install.sh | sudo bash -s -- --stable
```

## Contributing & Security

- Read the **[Contributing Guide](https://github.com/omenspace/omen-space/blob/main/docs/CONTRIBUTING.md)** before opening a pull request.
- Report security vulnerabilities privately via **[GitHub Security Advisories](https://github.com/omenspace/omen-space/security/advisories/new)** — please do not open public issues for security bugs.

---

*Disclaimer: OMEN Space is an independent open-source project and is not affiliated with or endorsed by HP Inc.*