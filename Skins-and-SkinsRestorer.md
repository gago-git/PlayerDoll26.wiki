# Skins & SkinsRestorer Integration

> **Language**: English | [Português (Brasil)](PT-BR-Skins-e-SkinsRestorer)

PlayerDoll26 (`v3.1.0+` and `v4.0.0+`) includes a built-in **4-tab Skin Picker GUI**, full **7 outer skin layers (`0x7F`)**, and **optional** deep integration with **SkinsRestorer v15+** (the plugin works 100% standalone when SkinsRestorer is not installed).

---

## Opening the Skin Menu

- Run **`/doll skin <doll>`**, or
- Open **`/doll menu <doll>`** (or `Shift + Right-Click` the Doll with an empty hand) and click the **Skin** button at **slot 5**.

### Direct CLI Shortcuts
- `/doll skin <doll> <skinName>` — applies a Mojang username, server catalog entry, or SkinsRestorer custom skin.
- `/doll skin <doll> self` — copies your current skin (including your active SkinsRestorer skin if present).
- `/doll skin <doll> <https://...>` — applies a direct skin texture URL *(requires SkinsRestorer + `playerdoll.skin.url`)*.
- `/doll skin <doll> reset` — resets the Doll to its default skin.

---

## 4-Tab Skin Picker GUI

The 54-slot chest menu displays up to 36 skin heads per page with pagination and 4 tabs:

1. **SkinsRestorer Gallery** *(when SkinsRestorer is installed)* — browses SkinsRestorer's built-in Recommended Skins collection (~93 curated skins).
2. **Custom & Favourites (SR)** *(when SkinsRestorer is installed)* — displays your server's SkinsRestorer custom skins, player favourites, and history (reads from both file storage and MySQL via SkinsRestorer's `StorageAdapter`). Optionally includes `.playerskin` cache files when `skinsrestorer-include-player-cache: true`.
3. **Server Catalog (`skins.yml`)** — shows curated skins configured by server admins in `plugins/PlayerDoll/skins.yml` (works with or without SkinsRestorer).
4. **Online Players** — lists currently online players so you can copy any player's skin with one click.

Bottom control bar actions: **Use My Skin**, **Type Name / URL**, **Reset Skin**, **Previous / Next Page**, and **Back to Doll Menu**.

---

## Full Outer Skin Layers (`0x7F`)

By default in vanilla, fake players spawned without a `ClientInformation` packet appear with outer skin layers hidden (missing hat, jacket, sleeves, pants, and cape).

PlayerDoll26 sets `modelCustomisation = 0x7F` (`127`) during login/configuration/join and re-applies `DATA_PLAYER_MODE_CUSTOMISATION = 0x7F` after live skin refreshes so every Doll displays all 7 outer skin layers properly.

---

## Live Skin Application Modes (`skin-live-apply-mode`)

Configured in `plugins/PlayerDoll/config.yml`:

| Mode | Behavior when changing an online Doll's skin |
| :--- | :--- |
| **`AUTO`** *(Recommended)* | Uses SkinsRestorer's `SkinApplier` for an instant live refresh without disconnecting the Doll; automatically falls back to an in-place **Soft Respawn** if SkinsRestorer is absent or when running on Folia. |
| **`SKINSRESTORER`** | Attempts live update via SkinsRestorer `SkinApplier` only. |
| **`RESPAWN`** | Always performs a clean in-place **Soft Respawn** at the Doll's exact location. |
