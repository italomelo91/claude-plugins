# claude-plugins

Marketplace pessoal: um catálogo só com tudo que eu uso pra codificar — skills próprias mais
os plugins de terceiros — pra que **Claude web, sessões em nuvem e qualquer máquina nova**
carreguem o mesmo ambiente sem configuração manual.

## O que tem

| Plugin | Origem | O que faz |
|---|---|---|
| `italo-skills` | `./plugins/italo-skills` (autoral) | `fuso-brasilia`: força America/Sao_Paulo (UTC−3) ao ler e escrever datas em ClickUp, Todoist, Google Calendar e Gmail |
| `ponytail` | `DietrichGebert/ponytail` | Modo dev sênior preguiçoso: YAGNI, stdlib primeiro, diff mais curto |
| `caveman` | `JuliusBrussee/caveman` | Saída ultracomprimida, ~65% menos tokens |
| `context-mode` | `mksglu/context-mode` | Processa saídas grandes numa sandbox indexada, fora da janela de contexto |

Os três de terceiros entram por **referência** (`source: github`), não por cópia. Não há
código de terceiro versionado aqui: cada um continua atualizando do repo original, sob a
licença do autor.

## Como fazer os plugins seguirem você (o ponto principal)

Adicionar o marketplace à mão em cada máquina não resolve Claude web nem sessão em nuvem.
O que resolve: **commitar `.claude/settings.json` no repo do projeto**. Claude Code lê esse
arquivo, adiciona o marketplace e instala os plugins assim que você aceita o diálogo de
confiança do workspace — sem prompt separado.

Em cada repo onde você codifica:

```bash
mkdir -p .claude && curl -sL https://raw.githubusercontent.com/italomelo91/claude-plugins/main/templates/project-settings.json -o .claude/settings.json
git add .claude/settings.json && git commit -m "chore: habilita plugins do claude-plugins"
```

Conteúdo:

```json
{
  "extraKnownMarketplaces": {
    "claude-plugins": {
      "source": { "source": "github", "repo": "italomelo91/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "ponytail@claude-plugins": true,
    "caveman@claude-plugins": true,
    "context-mode@claude-plugins": true,
    "italo-skills@claude-plugins": true
  }
}
```

O repo é público, então a sessão em nuvem busca o marketplace sem precisar de credencial.

Escopos, do mais forte pro mais fraco: `managed-settings.json` → `.claude/settings.local.json`
(por máquina, não versionado) → `.claude/settings.json` (projeto, versionado) →
`~/.claude/settings.json` (usuário). Projeto vence usuário: dá pra desligar um plugin só num
repo com `false`.

## Uso manual

```bash
claude plugin marketplace add italomelo91/claude-plugins
claude plugin install italo-skills@claude-plugins
```

No Cowork: **Customize → Plugins → Add marketplace** e cole `italomelo91/claude-plugins`.

## Estrutura

```
.claude-plugin/marketplace.json   → catálogo (4 plugins)
.claude/settings.json             → este repo usa os próprios plugins
templates/project-settings.json   → copiar para .claude/settings.json dos seus projetos
plugins/italo-skills/
  .claude-plugin/plugin.json
  skills/fuso-brasilia/
```

Plugin novo autoral: crie `plugins/<nome>/.claude-plugin/plugin.json` e registre em
`.claude-plugin/marketplace.json`. Plugin de terceiro: só a entrada no catálogo com
`"source": { "source": "github", "repo": "dono/repo" }`.

Pra congelar versão de um terceiro, acrescente `"ref": "v4.8.4"` ou `"sha": "<commit>"` no
`source`. Sem isso, segue o branch padrão e atualiza sozinho — que é o comportamento
desejado aqui.

## Fora deste repo

- **Skills embutidas no Claude Code** (`code-review`, `simplify`, `dataviz`, `artifact-design`, `security-review`, `run`, `init`, `loop`…): vêm no binário, não são instaláveis nem distribuíveis.
- **Plugins gerenciados pela Anthropic no Cowork** (`data`, `design`, `cowork-plugin-management`, `anthropic-skills`): entregues pelo claude.ai, já presentes na web.
- **Conectores MCP** (Figma, Gmail, ClickUp, Todoist, WordPress, Notion, Canva, Drive, Calendar…): configurados em Customize → Connectors, não são plugins.
- **Skills privadas**: ficam fora deste repo por serem públicas aqui. `geekoito-artigo` vive
  em [`italomelo91/sites-revidia`](https://github.com/italomelo91/sites-revidia); as skills de
  NF-e/NFS-e ficam no repo do RVX.

## Licença

Conteúdo autoral sob MIT. Os plugins de terceiros são apenas referenciados — cada um mantém
a licença do seu próprio repositório.
