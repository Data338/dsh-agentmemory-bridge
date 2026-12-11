# Agent memory bridge

Liga o DeepSeek Harness ao `agentmemory` compartilhado do workspace
(`http://localhost:3111`). O objetivo é que a memória deixe de ser opcional:
a sessão é capturada sozinha e o contexto do projeto entra no prompt sem o
modelo precisar chamar nada.

## O que ele faz

### 1. Captura automática

| Evento do DSH | Chamada ao agentmemory | Corpo |
| --- | --- | --- |
| `session/created` / `agent/created` | `POST /session/start` | `sessionId`, `project`, `cwd`, `agentId` |
| `user/message` (source `user`) | `POST /observe` (`prompt_submit`) | `prompt`, `message_id` |
| `assistant/message` | `POST /observe` (`assistant_text`) | `text`, `turn`, `step`, `interrupted` |
| `tool/call` | `POST /observe` (`pre_tool_use`) | `tool_name`, `call_id`, `tool_input` |
| `tool/result` | `POST /observe` (`post_tool_use` ou `post_tool_failure`) | `tool_output`, `error` |
| `turn/end` | `POST /observe` (`stop`) | `reason`, `assistant_response` |
| `compaction/start` / `compaction/end` | `POST /observe` (`pre_compact` / `session_compacted`) | — |
| `session/disposed` | `POST /session/end` | `final: true` |

Observações passam por uma fila em memória com limite e circuit breaker: se o
servidor cair, o DSH não sente. O servidor ainda aplica o `scrubRecord` dele
em cada payload, então segredo que entrar por acidente não fica gravado em
texto puro.

### 2. Injeção no system prompt

No `agent/created`, o plugin registra uma seção `agentmemory:context` no
escopo daquele agente, com ordem 120 (depois da persona, antes do plano). A
seção devolve:

- um bloco curto `<agentmemory>` com as tools que importam;
- o bloco que `POST /context` retornou no início da sessão, limitado por
  `contextBudget`.

A seção é reavaliada a cada assembly. O **primeiro** assembly do agente é
segurado até `/session/start` e `/context` responderem (ou `startTimeout`
estourar), para a sessão já nascer com memória; depois disso o texto fica
estável e o cache de prompt do gateway continua valendo.

Detalhe de implementação que custou caro: `session/event` é despachado no
escopo do agente (`agent.ctx.sessions` entra a sessão no store), então um
listener no contexto raiz **não recebe**. O plugin registra no `agent.ctx`,
deduplica por `seq` e lê o payload em `event.data` (o `SessionEvent` é um
envelope `{ type, seq, time, data }`).

### 3. Tool nativa `memory_context`

Puxa `POST /context` na hora, com o mesmo budget. Serve para quando o
contexto mudou no meio da sessão (outra sessão gravou uma decisão) sem
depender do MCP.

## Configuração

Tudo em `cordis.patch.yml`, no seu patch layer:

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `url` | `http://localhost:3111` | base do servidor; `AGENTMEMORY_URL` é fallback |
| `project` | `korolev` | escopo da memória; `auto` usa o basename do cwd |
| `agentId` | `dsh` | atribuição das observações |
| `capture` | `true` | liga/desliga a captura |
| `injectContext` | `true` | injeta o bloco de contexto |
| `injectInstructions` | `true` | injeta o bloco `<agentmemory>` |
| `nativeTool` | `true` | registra `memory_context` |
| `contextBudget` | `1200` | teto de tokens do bloco injetado |
| `maxChars` | `8000` | truncamento por observação |
| `queueLimit` | `2000` | tamanho da fila offline |
| `consolidateOnEnd` | `false` | roda `crystals/auto` + `consolidate-pipeline` no fim |
| `timeoutMs` | `2500` | timeout das chamadas |
| `debug` | `false` | loga cada falha no logger do Host |

Segredo: lê `~/.agentmemory/secret` primeiro, depois `AGENTMEMORY_SECRET`.
Iguais ao plugin do OpenCode, para as duas integrações não divergirem.

## Como verificar

```bash
# a sessão do DSH aparece no servidor?
curl -fsS -H "Authorization: Bearer $(cat ~/.agentmemory/secret)" \
  'http://localhost:3111/agentmemory/sessions' | head -c 400

# observações da sessão
curl -fsS -H "Authorization: Bearer $(cat ~/.agentmemory/secret)" \
  'http://localhost:3111/agentmemory/observations?sessionId=<session-id>' | head -c 400
```

No DSH, a prova de injeção é a seção aparecer no prompt do próximo turno; com
`debug: true`, o Host loga as falhas de transporte.

## Limites conhecidos

- O contexto é buscado **uma vez** no início da sessão (antes do primeiro
  assembly). Para atualizar no meio do caminho, use `memory_context`.
- `session/disposed` fecha com `final: true`; `agent/disposed` fecha com
  `final: false` (o finalize ocioso do agentmemory decide), para não marcar
  como concluída uma sessão que pode ser retomada.
- `user/message` injetado por plugin/skill/goal não vira `prompt_submit` (só
  `source.kind === 'user'`), para não poluir o histórico com contexto sintético.
- `session/disposed` pode não disparar se o processo for morto; a sessão fica
  `active` e o sweep de abandono do agentmemory resolve depois.
- O action graph (`actions`/`frontier`/`leases`) não é tocado. Para subagentes
  do DSH, o `team_task_*` nativo é a fonte de verdade.
- Não há deduplicação entre DSH e OpenCode além do `sessionId`: cada harness
  tem o seu, e isso é intencional.
