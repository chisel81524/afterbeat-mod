![Afterbeat](./assets/hero.svg)

### [**⬇ Afterbeat (v3.9.1) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Afterbeat — Client Plugin & Configuration Pack (v3.9.1 · Windows 10/11 x64)

> Modular client extension and configuration loader for **Afterbeat** (`v3.9.1`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `afterbeat-mod-v3.9.1-x64.zip` (`v3.9.1`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Afterbeat` (`afterbeat-mod`) |
| **Version** | `v3.9.1` (Build `0xE9DF26`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `afterbeat-mod-v3.9.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `0c3d3ff13477d6d02aa5635b...` |
| **License** | `BSD-3-Clause` |

---

## Plugin & Loader Architecture (`Afterbeat` v3.9.1)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./profiles/`).

---

## Default Configuration Profile (`./profiles/afterbeat_mod.json`)

```json
{
  "package": "afterbeat-mod",
  "target": "Afterbeat",
  "version": "v3.9.1",
  "build_salt": "0xE9DF26",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
afterbeat-mod/
├── profiles/
│   └── afterbeat_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── afterbeat_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `afterbeat-mod-v3.9.1-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./profiles/` and source bindings in `./runtime/`.

---

## Desktop Overview & Module Preview (`v3.9.1`)

![Afterbeat Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`afterbeat` · `afterbeat mod` · `afterbeat v3.9.1` · `afterbeat windows 11` · `afterbeat x64` · `afterbeat download` · `afterbeat github` · `afterbeat 2026` · `afterbeat portable` · `afterbeat setup` · `afterbeat config` · `afterbeat release`
