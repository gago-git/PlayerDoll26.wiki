# Primeiros Passos e Instalação

> **Idioma**: Português (Brasil) | [English](Getting-Started)

## Escolha a Linha de Versão

O PlayerDoll26 é distribuído em **1 único JAR universal** por geração do Minecraft/Java — funciona automaticamente em **Paper, Purpur, Spigot e Folia**, sem builds separadas e sem baixar addons à parte.

### Opção A — `v4.0.0` (Minecraft `26.1`–`26.4.1` | Java `25+` | Desofuscado)
Baixe **`PlayerDoll-4.0.0.jar`** na [Release v4.0.0](https://github.com/gago-git/PlayerDoll26/releases/tag/v4.0.0):

| Versão Minecraft | Protocolo | Paper / Purpur | Spigot | Folia | Módulos NMS Ativos |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `26.1` / `26.1.1` / `26.1.2` | `775` | ✓ | ✓ | ✓ | `Addon-Doll-v26_1` + `Addon-Wrapper-26` |
| `26.2` | `776` | ✓ | ✓ | ✓ | `Addon-Doll-v26_2` + `Addon-Wrapper-26` |
| `26.3` | `777` | ✓ | ✓ | ✓ | `Addon-Doll-v26_3` + `Addon-Wrapper-26` |
| `26.4` / `26.4.1` | `778` / `779` | ✓ | ✓ | — | `Addon-Doll-v26_4` + `Addon-Wrapper-26` |

> **Nota para Minecraft `26.3+`:** A Mojang alterou o valor padrão de `white-list` no `server.properties` para `true`. Verifique a configuração da whitelist do seu servidor ao spawnar Dolls.

### Opção B — `v3.1.0` (Minecraft `1.21.0`–`1.21.11` | Java `21+`)
Baixe **`PlayerDoll-3.1.0.jar`** na [Release v3.1.0](https://github.com/gago-git/PlayerDoll26/releases/tag/v3.1.0):

| Versão Minecraft | Paper / Purpur | Spigot | Folia |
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

## Instalação Rápida (100% Automática)

1. Coloque **`PlayerDoll-4.0.0.jar`** (para `26.1`–`26.4.1`) ou **`PlayerDoll-3.1.0.jar`** (para `1.21.0`–`1.21.11`) na pasta `plugins/`.
2. *(Opcional)* Instale o **SkinsRestorer v15+** para atualização de skin ao vivo sem desconectar a Doll, galeria de ~93 skins recomendadas e skins customizadas/URL.
3. Inicie o servidor. Na inicialização, o PlayerDoll faz tudo automaticamente:
   - Detecta a versão exata do Minecraft e a plataforma (`PAPERSERIES`, `SPIGOT` ou `FOLIA`);
   - Extrai **apenas** os 2 addons compatíveis (ou 3 no Folia, incluindo `Addon-Folia.jar`) em `plugins/PlayerDoll/addon/` e limpa arquivos obsoletos em upgrades ou migrações de servidor;
   - Salva o estado em `.bundled-state.properties` para que os próximos reinícios subam em uma única linha limpa (`Ready`).

---

## Atualização

1. Pare o servidor e remova o `PlayerDoll-*.jar` antigo de dentro de `plugins/`.
2. Coloque o novo JAR universal em `plugins/` (seus arquivos em `plugins/PlayerDoll/doll/*.yml` são preservados automaticamente).
3. Inicie o servidor — addons antigos em `plugins/PlayerDoll/addon/` são removidos automaticamente no primeiro boot.
4. Para recarregar `config.yml`, `flag.yml`, `perm.yml`, `skins.yml` e arquivos de idioma sem reiniciar:
   ```text
   /doll misc reload config
   ```

---

## Idiomas Embutidos

Defina `plugin-language` em `plugins/PlayerDoll/config.yml` (o arquivo é extraído automaticamente ao iniciar ou recarregar):

| Valor de `plugin-language` | Idioma | Status |
| :--- | :--- | :--- |
| `default` | Inglês | Embutido |
| `pt_BR` ou `pt-br` | Português (Brasil) | Embutido |
| `chs` / `cht` | Chinês Simplificado / Tradicional | Disponível em `customlanguages/` |
| Personalizado (`<nome>`) | Qualquer arquivo colocado em `plugins/PlayerDoll/language/<nome>.yml` | Suportado |
