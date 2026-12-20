# Skins e Integração com SkinsRestorer

> **Idioma**: Português (Brasil) | [English](Skins-and-SkinsRestorer)

O PlayerDoll26 (`v3.1.0+` e `v4.0.0+`) conta com um **Menu Interativo de Skins com 4 abas**, suporte completo às **7 camadas externas da skin (`0x7F`)** e integração **opcional** com o **SkinsRestorer v15+** (o plugin funciona 100% standalone caso o SkinsRestorer não esteja instalado).

---

## Como Abrir o Menu de Skins

- Execute **`/doll skin <doll>`**, ou
- Abra **`/doll menu <doll>`** (ou agache + clique direito na Doll com a mão vazia) e clique no botão **Skin** no **slot 5**.

### Atalhos Diretos por Comando
- `/doll skin <doll> <nome>` — aplica um nick Mojang, item do catálogo `skins.yml` ou skin customizada do SkinsRestorer.
- `/doll skin <doll> self` — copia a sua skin atual (incluindo sua skin ativa do SkinsRestorer, se houver).
- `/doll skin <doll> <https://...>` — aplica uma textura por URL direta *(requer SkinsRestorer + `playerdoll.skin.url`)*.
- `/doll skin <doll> reset` — restaura a skin padrão da Doll.

---

## Menu de Skins com 4 Abas

O menu de 54 slots exibe até 36 cabeças por página com paginação e 4 abas:

1. **Galeria SkinsRestorer** *(quando o SkinsRestorer está ativo)* — navega pelas skins recomendadas embutidas do SkinsRestorer (~93 skins curadas).
2. **Customizadas & Favoritas (SR)** *(quando o SkinsRestorer está ativo)* — lista as skins customizadas do servidor, favoritos e histórico do jogador (compatível com armazenamento em arquivo e MySQL via `StorageAdapter` do SkinsRestorer). Opcionalmente inclui arquivos `.playerskin` quando `skinsrestorer-include-player-cache: true`.
3. **Catálogo do Servidor (`skins.yml`)** — exibe skins configuradas pela equipe em `plugins/PlayerDoll/skins.yml` (funciona com ou sem SkinsRestorer).
4. **Jogadores Online** — lista jogadores conectados para copiar a skin com um clique.

Barra inferior de ações: **Usar Minha Skin**, **Digitar Nome / URL**, **Resetar Skin**, **Página Anterior / Próxima** e **Voltar ao Menu da Doll**.

---

## Camadas Externas da Skin (`0x7F`)

No vanilla, fake players sem pacote `ClientInformation` aparecem sem a segunda camada da skin (chapéu, jaqueta, mangas, pernas e capa ocultos).

O PlayerDoll26 configura `modelCustomisation = 0x7F` (`127`) no login/configuração/entrada da Doll e reaplica `DATA_PLAYER_MODE_CUSTOMISATION = 0x7F` após trocas ao vivo, garantindo que todas as 7 camadas externas sejam exibidas corretamente.

---

## Modos de Aplicação em Dolls Online (`skin-live-apply-mode`)

Configurado em `plugins/PlayerDoll/config.yml`:

| Modo | Comportamento ao trocar a skin de uma Doll online |
| :--- | :--- |
| **`AUTO`** *(Recomendado)* | Usa o `SkinApplier` do SkinsRestorer para atualizar instantaneamente sem desconectar a Doll; faz fallback automático para **Soft Respawn** no mesmo local quando o SkinsRestorer não está instalado ou no Folia. |
| **`SKINSRESTORER`** | Tenta atualização ao vivo exclusivamente via `SkinApplier` do SkinsRestorer. |
| **`RESPAWN`** | Executa sempre um **Soft Respawn** limpo na mesma coordenada da Doll. |
