<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./docs/banner-light.svg">
    <img alt="sunrise-fast-totem" src="./docs/banner-dark.svg" width="100%">
  </picture>
</div>

<br>

Native Rust mod for [Sunrise](https://playsunrise.net) (Minecraft `26.3`, Sunrise build `94256510`).

---

### What it does

- **Quick equip** — Shift + left-click a Totem of Undying in an open inventory screen to swap it straight into the offhand slot (`45`).
- **Offhand lock** — While a totem is in the offhand, mouse clicks that would replace it are cancelled. Shift + left-click still quick-moves the totem back into the inventory.

<p align="center">
  <img src="./page/fast-totem.png" alt="Fast Totem screenshot" width="720">
</p>

---

### Build & check

```sh
cargo sunrise-mod check
cargo test
cargo sunrise-mod build
```

Run in game:

```sh
cargo sunrise-mod run --resources ~/.local/share/sunrise/game -- --world Test --creative
```

---

### Details

| Field | Value |
| :--- | :--- |
| Mod ID | `fast_totem` |
| Version | `1.0.3` |
| Game / SDK | Minecraft `26.3` · Sunrise `94256510` |
| Side | `both` |
| License | `GPL-3.0-only` |

---

<sub>Part of <a href="https://github.com/brysmax">brysmax</a>'s Sunrise mod collection.</sub>
