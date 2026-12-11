# dsh-agentmemory-bridge

Bundle do [DeepSeek Harness](https://github.com/Data338/dsh-mcp-defer) que trata
o [`agentmemory`](https://github.com/rohitg00/agentmemory) como memória nativa:
captura a sessão, injeta o contexto do projeto e traz um recorte relevante **a
cada turno**.

- **Captura:** `session/start` → `observe` (prompt, resposta, reasoning, tool
  call/result, fim de turno, compactação) → `session/end`.
- **Contexto de sessão:** bloco `<memory>` como runtime context required (user-role), com
  `/context` e budget.
- **Recall por turno:** no `agent/pre-step`, `/search` (memórias) +
  `/lessons/search` em paralelo, com prepend de `<memory>` na decisão
  do step.
- **Enrich por arquivo:** `/enrich` com os caminhos tocados e
  `<files>` no mesmo `<memory>`.
- **Linhagem:** `session_meta` (parent/depth/preset) + goal/todo/compaction summary.
- **Superfície única:** tool `memory` (`recall`/`context`/`save`/`lesson`/`pin`/`pins`); o MCP do agentmemory fica oculto no DSH.
- **Pins:** `action="pin"` grava a decisão num slot e ela entra no `<context>`; exige `AGENTMEMORY_SLOTS=true` no servidor.
- **Commit link + approvals:** `git commit` liga o SHA à sessão; approvals e `fs/observed` também são capturados.
- **Resiliência:** fila com limite + circuit breaker; servidor fora do ar não
  derruba a sessão.

## Instalação

```bash
git clone https://github.com/Data338/dsh-agentmemory-bridge
dsh plugin --profile web add ./dsh-agentmemory-bridge
```

Ou pela UI: **Plugins** → **Add plugin** → o diretório clonado. Repita para
cada perfil que deva capturar (`web`, `minimal`, `tui`, ...).

Requer o servidor agentmemory em `http://localhost:3111` (ou ajuste `url`). O
segredo é lido de `~/.agentmemory/secret`, com `AGENTMEMORY_SECRET` como
fallback.

## Configuração

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `url` | `http://localhost:3111` | base do servidor |
| `project` | `korolev` | escopo (`auto` = basename do cwd) |
| `agentId` | `dsh` | atribuição das observações |
| `capture` | `true` | captura ligada/desligada |
| `injectContext` | `true` | contexto de sessão no system prompt |
| `recall` | `true` | recall por turno |
| `recallBudget` | `350` | tokens do `/search` por turno |
| `recallLimit` | `4` | itens no `<memory>` |
| `enrich` | `true` | enrich por arquivo |
| `enrichBudget` | `600` | teto do `<files>` |
| `contextBudget` | `1200` | tokens do contexto de sessão |
| `nativeTool` | `true` | registra a tool `memory` |
| `consolidateOnEnd` | `false` | `crystals/auto` + pipeline no fim |

Mapa completo de eventos, hooks Cordis e limites: [`docs/DETAIL.md`](docs/DETAIL.md).

## Verificação

```bash
curl -fsS -H "Authorization: Bearer $(cat ~/.agentmemory/secret)" \
  'http://localhost:3111/agentmemory/sessions?project=korolev&limit=5'
```

No log da sessão DSH devem constar `<agentmemory>` e `<agentmemory-context>`
no primeiro `system/message`, e `<memory>` nos snapshots de contexto
quando houver resultado.

## Licença

MIT.
