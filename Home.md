# PlayerDoll26 Wiki

> **Switch language**: English | [Português (Brasil)](PT-BR-Home)

Welcome to the official **PlayerDoll26** wiki — a maintained fork of `sjavi4/PlayerDoll` designed for modern **Paper, Purpur, Spigot, and Folia** servers.

Each release ships as **1 single universal JAR** — drop it into `plugins/` and PlayerDoll automatically detects your Minecraft version and server platform, extracts only the matching NMS addons, and caches the result for fast, clean restarts.

---

## Release Lines

| Release Line | Universal JAR | Minecraft Versions | Platforms | Java | GitHub Branch |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **[v4.0.0](https://github.com/gago-git/PlayerDoll26/releases/tag/v4.0.0)** *(Latest)* | `PlayerDoll-4.0.0.jar` | `26.1` – `26.4.1` *(unobfuscated)* | Paper, Purpur, Spigot, Folia | `25+` | [`v4.0.x`](https://github.com/gago-git/PlayerDoll26/tree/v4.0.x) |
| **[v3.1.0](https://github.com/gago-git/PlayerDoll26/releases/tag/v3.1.0)** | `PlayerDoll-3.1.0.jar` | `1.21.0` – `1.21.11` | Paper, Purpur, Spigot, Folia | `21+` | [`v3.1.x`](https://github.com/gago-git/PlayerDoll26/tree/v3.1.x) |

---

## Documentation Pages

1. **[Getting Started & Installation](Getting-Started)** — Supported version matrices (`26.1`–`26.4.1` and `1.21.0`–`1.21.11`), universal JAR setup, automatic selective extraction & startup cache, upgrading, and built-in languages.
2. **[Commands & Permissions](Commands-and-Permissions)** — Full Brigadier command list (including `/doll skin`), permission nodes, wildcards, global/personal flags, and tab-completion hover tooltips.
3. **[Configuration Files](Configs)** — Exact reference for `config.yml`, `flag.yml`, `perm.yml`, and `skins.yml`.
4. **[Skins & SkinsRestorer](Skins-and-SkinsRestorer)** — Interactive 4-tab Skin Picker GUI, optional SkinsRestorer v15 integration, full `0x7F` outer skin layers, and live apply vs. Soft Respawn.
5. **[Mechanisms & Inventories](Mechanisms)** — How Dolls work, in-world shortcuts, snapshot vs. real inventory access, clean `/doll remove`, and `convert-player`.
6. **[Cautions & Known Issues](Cautions-and-Known-Issues)** — Important notes for Folia (maps), Velocity proxies, pistons/slime blocks, and NMS architecture.
