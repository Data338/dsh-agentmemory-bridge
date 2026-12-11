# Agent memory bridge

Liga o DeepSeek Harness ao `agentmemory` compartilhado do workspace
(`http://localhost:3111`). A memória deixa de ser opcional: a sessão é
capturada sozinha, o contexto do projeto entra no prompt e cada turno recebe
um recorte do que é relevante para o que está sendo feito.

## O que ele faz

### 1. Captura automática

| Evento do DSH | Chamada ao agentmemory | Corpo |
| --- | --- | --- |
| `session/created` / `agent/created` | `POST /session/start` | `sessionId`, `project`, `cwd`, `agentId` |
| `user/message` (source `user`) | `POST /observe` (`prompt_submit`) | `prompt`, `message_id` |
| `assistant/message` | `POST /observe` (`assistant_text` e `reasoning`) | `text`, `turn`, `step`, `interrupted` |
| `tool/call` | `POST /observe` (`pre_tool_use`) | `tool_name`, `call_id`, `tool_input` |
| `tool/result` | `POST /observe` (`post_tool_use`/`post_tool_failure`); em `git commit`, `POST /session/commit` | `tool_output`, `error`, `sha` |
| `approval/asked` / `approval/decided` | `POST /observe` (`approval_asked`/`approval_decided`) | payload do evento |
| `turn/end` | `POST /observe` (`stop`) | `reason`, `assistant_response` |
| `compaction/start` / `compaction/end` | `POST /observe` (`pre_compact` / `session_compacted`) | — |
| `session/disposed` | `POST /session/end` | `final: true` |
| `session/created` (só com linhagem/goal) | `POST /observe` (`session_meta`) | `parent_session`, `delegation_depth`, `agent_preset`, `goal`, `origin`, `is_seeded` |
| `compaction/summary` | `POST /observe` (`compaction_summary`) | sumário do DSH |
| `goal/change` / `todo/write` | `POST /observe` (`goal_change` / `todo_write`) | payload do evento |

Fila em memória com limite e circuit breaker: servidor fora do ar não derruba
a sessão. O servidor aplica o `scrubRecord` dele em cada payload.

### 1.1 Linhagem de sessão

O `/session/start` envia `parentSession`, `delegationDepth`, `agentPreset` e
`goal` (lido do `ctx.goals`). O servidor local foi **patcheado em 2026-12-11**
para aceitar e persistir esses campos no registro de sessão — o 0.9.34 original
faz whitelist e os descartava. A observação `session_meta` só é emitida quando
há linhagem/goal, para não poluir sessões top-level, e serve de insumo para
summary/consolidação. O patch é local no `dist` do agentmemory (com backup);
um upgrade do pacote o sobrescreve.

### 2. Contexto de sessão (runtime context)

No `agent/created` (serial e awaited), o plugin abre a sessão, puxa
`POST /context` com `contextBudget` e registra o **contexto required**
`agentmemory:context` no `agent.ctx` (ordem 120), via `systemPrompt.context`.
Ele vira snapshot user-role e não é descartado por `persona.complete: true` nem
por `includeRuntimeContext: false` — os dois casos do preset `minimal`. É o
equivalente nativo do `AGENTS.md`: baseline de perfil, sessões recentes e lições
no começo da conversa.

### 3. Recall por turno (contexto dinâmico)

No `agent/pre-step` — waterfall awaited no escopo do agente — o plugin:

1. pega a última mensagem humana do step e os arquivos tocados na sessão;
2. chama em paralelo `POST /search` (`targetLayer: "memory"`, narrative) e
   `POST /lessons/search`; se o conjunto de arquivos mudou, `POST /enrich`;
3. monta `<memory>` com `<lessons>` (confiança + conteúdo), `<memories>` e
   `<files>` (enrich);
4. **prepend** a mensagem de recall na decisão do `agent/pre-step` (spread do
   decision, como a doc exige), então ela entra no step a que pertence.

O bloco é deduplicado por `query + arquivos`. Como o system prompt é montado
antes do waterfall, a injeção não pode ser via provider de contexto; o prepend
na decisão é o caminho determinado.

### 4. Enrich por arquivo

Os caminhos saem dos argumentos de `tool/call` (chaves `path`, `file`,
`file_path`, `filePath`, … e tokens `@arquivo`). Quando o conjunto muda, o
plugin chama `POST /enrich` com `{ sessionId, files, terms, project }` e anexa
`<files>…</files>` ao mesmo snapshot de recall. É o que traz
contexto de arquivo, bugs conhecidos e convenções para perto do turno.

### 5. Superfície única

- Uma tool nativa `memory` com `action`: `recall`, `context`, `save`, `lesson`, `pin`, `pins`.
- As tools `mcp__agentmemory__*` são **escondidas no DSH** (`agent.ctx.tools.restrict`);
  o MCP continua servindo OpenCode/Hermes. O modelo vê só `memory`.

## Integração Cordis (pontos de extensão)

| Mecanismo | Onde | Para quê |
| --- | --- | --- |
| `agent/created` | root, serial awaited | abrir sessão, anexar agente, prefetch do contexto |
| `session/event` | `agent.ctx` | captura (o evento é escopado ao agente; root não recebe) |
| `agent/pre-step` | `agent.ctx`, waterfall | recall por turno: prepend da mensagem na decisão |
| `systemPrompt.context()` | `agent.ctx`, ordem 120, `required: true` | baseline de contexto + instruções (user-role) |
| `session/disposed` / `agent/disposed` | `agent.ctx` | fechar sessão (final true/false) e desanexar |
| `ctx.tools.register()` | root, em `ctx.effect` | tool nativa única `memory` |
| `agent.ctx.tools.restrict()` | `agent.ctx` | esconde as tools MCP do agentmemory no DSH |

Tudo é registrado com `ctx.effect`/`agent.ctx.effect` e desmontado no descarte
do agente. O plugin não mexe em tools de MCP e não usa `system-prompt/assemble`
(que é para apresentação, não para adicionar texto).

### 6. Pins (slots)

`action="pin"` cria/usa o slot de projeto `decisions` (ou o `label` passado),
faz append do texto e **atualiza o bloco de contexto da sessão**. O `/context`
inclui `# agentmemory pinned slots` e o slot é selecionado primeiro (recência
agora), então sobrevive ao budget. `action="pins"` lista os slots.

## 7. Commit link e arquivos

`git commit` é detectado nos argumentos de tool; o SHA sai do output e
`POST /session/commit` liga o commit à sessão (message, branch/repo opcionais).
`fs/observed` alimenta o conjunto de arquivos do enrich mesmo quando o arquivo
é tocado por bash/outro tool, sem depender de parsing de argumentos.

Requer `AGENTMEMORY_SLOTS=true` em `~/.agentmemory/.env` do servidor e
restart; sem isso a API responde "Memory slots not enabled".

## Configuração

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `url` | `http://localhost:3111` | base do servidor |
| `project` | `korolev` | escopo (`auto` = basename do cwd) |
| `agentId` | `dsh` | atribuição das observações |
| `capture` | `true` | captura ligada/desligada |
| `injectContext` | `true` | contexto de sessão no system prompt |
| `injectInstructions` | `true` | bloco `<agentmemory>` |
| `recall` | `true` | recall por turno |
| `recallBudget` | `350` | tokens do `/search` por turno |
| `recallLimit` | `4` | itens no `<memory>` |
| `enrich` | `true` | enrich por arquivo |
| `enrichBudget` | `600` | teto do `<files>` |
| `fileLimit` | `20` | arquivos rastreados por sessão |
| `prefetchTimeout` | `2000` | timeout do prefetch no `pre-step` |
| `contextBudget` | `1200` | tokens do contexto de sessão |
| `nativeTool` | `true` | registra a tool `memory` |
| `consolidateOnEnd` | `false` | `crystals/auto` + pipeline no fim |
| `debug` | `false` | loga falhas de transporte |

Segredo: `~/.agentmemory/secret`, com `AGENTMEMORY_SECRET` como fallback.

## Como verificar

```bash
# sessão e observações
curl -fsS -H "Authorization: Bearer $(cat ~/.agentmemory/secret)" \
  'http://localhost:3111/agentmemory/sessions?project=korolev&limit=5'
```

No log da sessão DSH (`session.v4.jsonl.zstd`), o primeiro `system/message`
deve conter `<agentmemory>` e `<agentmemory-context>`; os snapshots de
contexto seguintes devem conter `<memory>` quando
houver resultado.

## Limites conhecidos

- O recall roda no caminho crítico do step: `/search` leva ~0,8 s e
  `/lessons/search` ~9 ms; `prefetchTimeout` limita a espera. Servidor fora,
  o step segue sem recall.
- `/search` devolve narrativa; o `<memory>` é truncado por item.
- O conjunto de arquivos vem dos argumentos de tool, não de `fs/observed`
  (atribuição de sessão mais confiável no primeiro).
- `session/disposed` pode não disparar em kill -9; o sweep de abandono do
  agentmemory resolve.
- O action graph (`actions`/`frontier`/`leases`) não é tocado.
