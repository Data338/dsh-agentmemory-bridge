# dsh-agentmemory-bridge

Bundle do DeepSeek Harness que trata o `agentmemory` como memória nativa:
captura a sessão sozinho, injeta o contexto do projeto no system prompt e
expõe `memory_context` para consulta sob demanda.

- Captura: `session/start` → `observe` (prompt, resposta, tool call/result,
  fim de turno, compactação) → `session/end`.
- Injeção: seção `agentmemory:context` no escopo do agente, alimentada por
  `POST /agentmemory/context` com budget de tokens.
- Tool nativa: `memory_context`.
- Falha do servidor não derruba a sessão: fila com limite + circuit breaker.

Instalação (Plugin Manager, diretório local):

```bash
# pela UI: Plugins → Add plugin → /home/korolev/projetos/dsh-agentmemory-bridge
# ou pelo plugin_manager: action=install_bundle, target=<diretório absoluto>
```

Configuração e limites: `docs/DETAIL.md`.
