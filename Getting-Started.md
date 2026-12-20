# Getting Started & Installation

> **Language**: English | [Português (Brasil)](PT-BR-Primeiros-Passos)

## Choose Your Release Line

PlayerDoll26 ships as **1 single universal JAR** per Java/Minecraft generation — it works automatically on **Paper, Purpur, Spigot, and Folia** without separate builds or manual addon downloads.

### Option A — `v4.0.0` (Minecraft `26.1`–`26.4.1` | Java `25+` | Unobfuscated)
Download **`PlayerDoll-4.0.0.jar`** from the [v4.0.0 Release](https://github.com/gago-git/PlayerDoll26/releases/tag/v4.0.0):

| Minecraft Version | Protocol | Paper / Purpur | Spigot | Folia | Active NMS Modules |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `26.1` / `26.1.1` / `26.1.2` | `775` | ✓ | ✓ | ✓ | `Addon-Doll-v26_1` + `Addon-Wrapper-26` |
| `26.2` | `776` | ✓ | ✓ | ✓ | `Addon-Doll-v26_2` + `Addon-Wrapper-26` |
| `26.3` | `777` | ✓ | ✓ | ✓ | `Addon-Doll-v26_3` + `Addon-Wrapper-26` |
| `26.4` / `26.4.1` | `778` / `779` | ✓ | ✓ | — | `Addon-Doll-v26_4` + `Addon-Wrapper-26` |

> **Note for Minecraft `26.3+`:** Mojang changed the default value of `white-list` in `server.properties` to `true`. Ensure your whitelist setup matches your server configuration when spawning Dolls.

### Option B — `v3.1.0` (Minecraft `1.21.0`–`1.21.11` | Java `21+`)
Download **`PlayerDoll-3.1.0.jar`** from the [v3.1.0 Release](https://github.com/gago-git/PlayerDoll26/releases/tag/v3.1.0):

| Minecraft Version | Paper / Purpur | Spigot | Folia |
| :--- | :---: | :---: | :---: |
| `1.21.0` – `1.21.1` | ✓ | ✓ | ✓ |
| `1.21.2` – `1.21.3` | ✓ | ✓ | ✓ |
| `1.21.4` | ✓ | ✓ | ✓ |
| `1.21.5` | ✓ | ✓ | ✓ |
| `1.21.6` | ✓ | ✓ | ✓ |
| `1.21.7` – `1.21.8` | ✓ | ✓ | ✓ |
| `1.21.9` | ✓ | ✓ | ✓ |
| `1.21.10` | ✓ | ✓ | ✓ |
| `1.21.11` | ✓ | ✓ | ✓ |

---

## Quick Installation (100% Automatic)

1. Drop **`PlayerDoll-4.0.0.jar`** (for `26.1`–`26.4.1`) or **`PlayerDoll-3.1.0.jar`** (for `1.21.0`–`1.21.11`) into your server's `plugins/` folder.
2. *(Optional)* Install **SkinsRestorer v15+** to unlock instant live Doll skin updates, the 93-skin SkinsRestorer Gallery, and custom/URL skins.
3. Start the server. On boot, PlayerDoll automatically:
   - Detects your exact Minecraft version and runtime platform (`PAPERSERIES`, `SPIGOT`, or `FOLIA`);
   - Extracts **only** the 2 matching addons (or 3 on Folia, including `Addon-Folia.jar`) into `plugins/PlayerDoll/addon/` and cleans up obsolete addons during upgrades or server migrations;
   - Caches the detected state in `.bundled-state.properties` so subsequent restarts print a single clean `Ready` status line.

---

## Upgrading

1. Stop the server and remove any older `PlayerDoll-*.jar` from `plugins/`.
2. Place the new universal JAR into `plugins/` (your existing `plugins/PlayerDoll/doll/*.yml` files are preserved automatically).
3. Start the server — obsolete addons in `plugins/PlayerDoll/addon/` are cleaned automatically on first boot.
4. To reload `config.yml`, `flag.yml`, `perm.yml`, `skins.yml`, and language files live without restarting:
   ```text
   /doll misc reload config
   ```

---

## Built-in Languages

Set `plugin-language` in `plugins/PlayerDoll/config.yml` (the language file is extracted automatically on startup or reload):

| `plugin-language` Value | Language | Status |
| :--- | :--- | :--- |
| `default` | English | Built-in |
| `pt_BR` or `pt-br` | Portuguese (Brazil) | Built-in |
| `chs` / `cht` | Simplified / Traditional Chinese | Available in `customlanguages/` |
| Custom (`<name>`) | Any custom file placed in `plugins/PlayerDoll/language/<name>.yml` | Supported |
