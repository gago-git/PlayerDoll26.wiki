# Avisos e Limitações Conhecidas

> **Idioma**: Português (Brasil) | [English](Cautions-and-Known-Issues)

## Servidores Folia

- **Mapas em Molduras / Mapas na Mão**: evite que Dolls entrem em regiões com **mapas na mão** ou **mapas pendurados em molduras (Item Frames)**. O rastreamento de mapas regionalizado do Folia pode travar o servidor ao rastrear um fake player entre regiões.
  - **Solução alternativa**: em `config/paper-world-defaults.yml`, defina:
    ```yaml
    item-frame-cursor-update-interval: 0
    ```
- **Threading por Região**: o PlayerDoll26 agenda operações no Folia via `Addon-Folia` (`FoliaScheduler` com `entityTask` / `globalTask`) e evita chamadas Bukkit fora de thread a partir do Netty. Tanto `PlayerDoll-4.0.0.jar` quanto `PlayerDoll-3.1.0.jar` são JARs universais que detectam o Folia automaticamente e extraem `Addon-Folia.jar` junto com os módulos NMS correspondentes.
- **Troca de Skin no Folia**: devido às restrições regionais de rastreamento de entidades no Folia, `skin-live-apply-mode: AUTO` usa automaticamente o fallback limpo de **Soft Respawn** no mesmo local.

---

## Proxies e Redes

- **Velocity**: suportado diretamente sem configuração extra (as Dolls conectam automaticamente via loopback local).
- **IP customizado / Docker / Pterodactyl**: se `server-ip` estiver vazio, `0.0.0.0` ou `::`, o PlayerDoll normaliza automaticamente o loopback para `127.0.0.1`. Se sua topologia exigir outro endereço, ative `force-proxy-ip: true` e defina `proxy-ip` / `proxy-port` no `config.yml`.
- **Proxy-Protocol**: não testado oficialmente.
- **BungeeCord**: modo legado de BungeeCord não é suportado desde a `v2.0` do projeto original.

---

## Limitações Conhecidas (Vanilla / NMS)

- **Blocos de Slime + Pistões**: Dolls podem não ser empurradas de forma idêntica a jogadores reais por sistemas de pistão com bloco de slime.
- **Spawn Protection**: certas ações da Doll (`attack`, `use`, quebrar/colocar blocos) podem ser bloqueadas dentro da área de `spawn-protection` do vanilla, salvo com permissão adequada ou `spawn-protection=0`.
- **Whitelist padrão no Minecraft `26.3+`**: a Mojang mudou `white-list` em `server.properties` para `true` por padrão. O PlayerDoll adiciona Dolls à whitelist automaticamente no `/doll spawn`, mas verifique a configuração de whitelist do servidor.
- **Dependência de NMS**: como as Dolls estendem `ServerPlayer` (NMS), novas versões do Minecraft exigem módulos `Addon-Doll` e `Addon-Wrapper` dedicados compilados para aquela versão.

---

## Notas para Desenvolvedores de Addons

- **`v4.0.x` (`26.1`–`26.4.1`, Java 25+)**: Mojang, Paper, Purpur, Spigot e Folia passaram a distribuir bytecode **100% desofuscado** — não há mais remapeamento `SpecialSource`; um único JAR universal empacota `Addon-Folia`, `Addon-Wrapper-26` e `Addon-Doll-v26_1..4`.
- **`v3.1.x` (`1.21.0`–`1.21.11`, Java 21+)**: Paper / Purpur / Folia usam Mojang mappings e Spigot usa Spigot mappings. Cada `Addon-Doll` e `Addon-Wrapper` compila uma vez contra Mojang mappings, é remapeado via `specialsource-maven-plugin` em `-Mojang.jar` e `-Spigot.jar`, e empacotado junto com `Addon-Folia.jar` no JAR único universal `PlayerDoll-3.1.0.jar`.
