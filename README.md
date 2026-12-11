# dsh-agentmemory-bridge

[DeepSeek Harness](https://github.com/Data338/dsh-mcp-defer) bundle que trata o
[`agentmemory`](https://github.com/rohitg00/agentmemory) como memória nativa:
captura a sessão sozinho, injeta o contexto do projeto no system prompt e
expõe `memory_context` para consulta sob demanda.

- **Captura:** `session/start` → `observe` (prompt, resposta, tool call/result,
  fim de turno, compactação) → `session/end`.
- **Injeção:** seção `agentmemory:context` no escopo do agente, alimentada por
  `POST /agentmemory/context` com budget de tokens. O primeiro assembly espera
  o contexto chegar.
- **Tool nativa:** `memory_context`, sem depender do MCP.
- **Resiliência:** fila com limite + circuit breaker; servidor fora do ar não
  derruba a sessão.

## Instalação

```bash
git clone https://github.com/Data338/dsh-agentmemory-bridge
dsh plugin --profile web add ./dsh-agentmemory-bridge
```

Ou pela UI: **Plugins** → **Add plugin** → o diretório clonado. Repita para
cada perfil que deva capturar (`web`, `minimal`, `tui`, ...).

Requer o servidor agentmemory em `http://localhost:3111` (ou ajuste `url` no
patch do perfil). O segredo é lido de `~/.agentmemory/secret`, com
`AGENTMEMORY_SECRET` como fallback.

## Configuração

Tudo em `cordis.patch.yml` (ou no patch do perfil, sobrescrevendo a linha
`agentmemory-bridge`):

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `url` | `http://localhost:3111` | base do servidor |
| `project` | `korolev` | escopo da memória (`auto` = basename do cwd) |
| `agentId` | `dsh` | atribuição das observações |
| `capture` | `true` | liga/desliga a captura |
| `injectContext` | `true` | injeta o bloco de contexto |
| `injectInstructions` | `true` | injeta o bloco `<agentmemory>` |
| `nativeTool` | `true` | registra `memory_context` |
| `contextBudget` | `1200` | teto de tokens do bloco injetado |
| `maxChars` | `8000` | truncamento por observação |
| `consolidateOnEnd` | `false` | `crystals/auto` + `consolidate-pipeline` no fim |

Detalhes, mapeamento de eventos e limites: [`docs/DETAIL.md`](docs/DETAIL.md).

## Verificação

```bash
curl -fsS -H "Authorization: Bearer $(cat ~/.agentmemory/secret)" \
  'http://localhost:3111/agentmemory/sessions' | head -c 400
```

A sessão do DSH deve aparecer com observações; no system prompt do primeiro
turno devem constar `<agentmemory>` e `<agentmemory-context>`.

## Licença

MIT.
