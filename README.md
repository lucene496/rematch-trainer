![REMATCH](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — REMATCH v1.2.7 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# REMATCH — Campaign Save Manager & Hotkey Suite (v1.2.7 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **REMATCH** (`v1.2.7`).

### 📦 Official `REMATCH` (`v1.2.7`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## How to Download & Run `REMATCH` (`v1.2.7`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `rematch-win64-v1.2.7-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `REMATCH` — all default presets in `./profiles/` are loaded automatically.

---

## Configuration & Save Modules (`REMATCH` v1.2.7)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/rematch_win64.json`)

```json
{
  "package": "rematch-win64",
  "target": "REMATCH",
  "version": "v1.2.7",
  "build_salt": "0xE9F1DE",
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
rematch-win64/
├── profiles/
│   └── rematch_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── rematch_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `REMATCH` (`rematch-win64`) |
| **Version** | `v1.2.7` (Build `0xE9F1DE`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `rematch-win64-v1.2.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `208bb65903622bd75740424f...` |
| **License** | `BSD-3-Clause` |

---

## Live Dashboard Preview (`v1.2.7`)

![REMATCH Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`rematch` · `rematch trainer` · `rematch v1.2.7` · `rematch windows 11` · `rematch x64` · `rematch download` · `rematch github` · `rematch 2026` · `rematch portable` · `rematch setup` · `rematch config` · `rematch release`
