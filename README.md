<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/banner-dark.gif">
    <source media="(prefers-color-scheme: light)" srcset="./docs/banner-light.gif">
    <img alt="sunrise-fast-totem" src="./docs/banner-dark.gif" width="100%">
  </picture>
</div>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.3-0d1117?style=flat-square&labelColor=f74c00">
  <img alt="Minecraft" src="https://img.shields.io/badge/MC-26.3-0d1117?style=flat-square&labelColor=ffb703">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-0d1117?style=flat-square&labelColor=34d399">
</p>

Native Rust mod for [Sunrise](https://playsunrise.net) (`94256510`): keeps a Totem of Undying ready in your offhand without accidental swaps.

### ⚡ Features

- **Quick equip** — Shift + left-click a Totem of Undying in an open inventory screen to swap it straight into the offhand slot (`45`).
- **Offhand lock** — While a totem is in the offhand, mouse clicks that would replace it are cancelled. Shift + left-click still quick-moves it back into your inventory.

<p align="center">
  <img src="./page/fast-totem.png" alt="Fast Totem screenshot" width="720">
</p>

### 🔧 Build & run

```sh
cargo sunrise-mod check
cargo test
cargo sunrise-mod build
```

Run in game:

```sh
cargo sunrise-mod run --resources ~/.local/share/sunrise/game -- --world Test --creative
```

| Field | Value |
| :--- | :--- |
| Mod ID | `fast_totem` |
| Version | `1.0.3` |
| Game / SDK | Minecraft `26.3` · Sunrise `94256510` |
| Side | `both` |
| License | `GPL-3.0-only` |
