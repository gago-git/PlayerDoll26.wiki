# Cautions & Known Issues

> **Language**: English | [Português (Brasil)](PT-BR-Avisos-e-Limitacoes)

## Folia Servers

- **Maps in Item Frames / Handheld Maps**: Avoid letting Dolls enter regions with active **handheld maps** or **hanging maps in item frames**. Folia's regionized map tracking may crash when tracking a fake player across region boundaries.
  - **Workaround**: In `config/paper-world-defaults.yml`, set:
    ```yaml
    item-frame-cursor-update-interval: 0
    ```
- **Region Threading**: PlayerDoll26 schedules Folia operations through `Addon-Folia` (`FoliaScheduler` with `entityTask` / `globalTask`) and avoids off-thread Bukkit API calls from Netty threads. Both `PlayerDoll-4.0.0.jar` and `PlayerDoll-3.1.0.jar` are universal JARs that detect Folia automatically and extract `Addon-Folia.jar` alongside the matching NMS addons.
- **Skin Refresh on Folia**: Because Folia restricts cross-region entity/tracker mutations, `skin-live-apply-mode: AUTO` automatically falls back to a clean in-place **Soft Respawn** on Folia.

---

## Proxy Setups

- **Velocity**: Supported directly without extra configuration (Dolls connect over local loopback automatically).
- **Custom Bind IP / Docker / Pterodactyl**: If `server-ip` is blank, `0.0.0.0`, or `::`, PlayerDoll automatically normalizes loopback connections to `127.0.0.1`. If your network topology requires a custom address, enable `force-proxy-ip: true` and set `proxy-ip` / `proxy-port` in `config.yml`.
- **Proxy-Protocol**: Not officially tested.
- **BungeeCord**: Legacy BungeeCord mode is unsupported since upstream `v2.0`.

---

## Known Vanilla / NMS Limitations

- **Slime Blocks + Pistons**: Dolls may not be pushed identically to real clients by slime-block piston contraptions.
- **Spawn Protection**: Certain Doll interactions (`attack`, `use`, block breaking/placing) are restricted inside vanilla `spawn-protection` unless the Doll has appropriate permissions or spawn protection is set to `0`.
- **Minecraft `26.3+` Default Whitelist**: Mojang changed `white-list` in `server.properties` to default to `true`. PlayerDoll auto-whitelists Dolls during `/doll spawn`, but ensure your server whitelist configuration matches your setup.
- **NMS Dependency**: Because Dolls subclass NMS `ServerPlayer`, new Minecraft releases require dedicated `Addon-Doll` and `Addon-Wrapper` modules compiled against that release.

---

## Notes for Addon Developers

- **`v4.0.x` (`26.1`–`26.4.1`, Java 25+)**: Mojang, Paper, Purpur, Spigot, and Folia all ship **100% unobfuscated** bytecode — no `SpecialSource` remapping is needed; one universal JAR bundles `Addon-Folia`, `Addon-Wrapper-26`, and `Addon-Doll-v26_1..4`.
- **`v3.1.x` (`1.21.0`–`1.21.11`, Java 21+)**: Paper / Purpur / Folia run with Mojang mappings and Spigot runs with Spigot mappings. Each `Addon-Doll` and `Addon-Wrapper` compiles once against Mojang mappings, is remapped via `specialsource-maven-plugin` into `-Mojang.jar` and `-Spigot.jar`, and is bundled with `Addon-Folia.jar` into the single universal `PlayerDoll-3.1.0.jar`.
