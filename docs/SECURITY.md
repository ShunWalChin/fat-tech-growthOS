# Política de Segurança — fat-tech-growthOS

## Modelo de ameaça

`fat-tech-growthOS` é um plugin que opera **com permissões do usuário** dentro do Claude Code. Os vetores de risco:

1. **Vazamento de credenciais** — API keys de Twitter/LinkedIn/Reddit/GitHub/Threads em `.env`, brand-voice ou logs.
2. **Path traversal nos MCP servers** — especialmente `mcp-obsidian-vault`, que escreve no vault do usuário.
3. **Injeção em prompts** — conteúdo externo (RSS, scraping) injetado no contexto LLM pode tentar redirecionar ações.
4. **Supply chain Python+Node** — `shared-lib` Python + `remotion` Node têm transitividade de deps.
5. **Publisher Instagram** — captions enviadas via Graph API podem conter caracteres especiais que abrem injection vector.
6. **Subprocess no Remotion** — `subprocess.run` no render do vídeo pode ser exploitado se input não for sanitizado.

## Mitigações aplicadas no fork

| Vetor | Mitigação |
|---|---|
| Credenciais | `.gitignore` blocking de `.env`, `*.pem`, `*.key`, `ig-credentials.json`. `gitleaks` no CI. Custom grep no CI procura `sk-...`, `ghp_...`, `AKIA...`, `xoxb-...`. |
| Path traversal MCP | `mcp-obsidian-vault` valida path resolvido com `pathlib.Path.resolve()` e `is_relative_to(vault_root)` antes de qualquer I/O. |
| Prompt injection | `growthOS_shared/sanitizer.py` (novo no fork) escapa instruções comuns ("ignore previous", "system:", "</user>") antes de injetar em prompts de agente. |
| Supply chain | `pip-audit` + `npm audit --audit-level=moderate` no CI. Build quebra se houver CVE não-low. |
| Caption IG | `publisher/ig_publisher.py` valida tamanho, escapa unicode quebrado, regex contra control chars antes de POST. |
| Subprocess Remotion | `shared-lib/safe_subprocess.py` (já existia no original) — preservado. Validamos no CI que toda chamada subprocess passa por ele. |

## Hooks de segurança (mantidos do original + reforçados)

Os 4 hooks de segurança do original continuam ativos e foram **reforçados nas instruções de validação**:

- **`audit-logger`** — agora também loga rejeições por dry-run/circuit breaker
- **`circuit-breaker`** — janela de erro reduzida de 1h → 30min (default)
- **`dry-run-guard`** — agora intercepta também tools MCP de Remotion render
- **`preview-before-publish`** — preview HTML adicionalmente sanitiza HTML do conteúdo

## Modo de autonomia: recomendação FAT Tech

A FAT Tech opera o `fat-tech-growthOS` em modo **`semi`** (semi-supervised) como default por escolha consciente:

```yaml
autonomy:
  level: semi
  require_preview: true
  dry_run_default: true
  kill_switch: true
```

`auto` só para tarefas de geração interna (não publicação).
`autonomous` só em scripts batch agendados (`/grow ship`).

## Reportar vulnerabilidade

**Não abra issue pública.**

- Email: **walfredonetto@gmail.com** com prefixo `[fat-tech-growthOS SECURITY]`
- WhatsApp privado: [wa.me/15559098369](https://wa.me/15559098369)
- GitHub Security Advisories: [github.com/ShunWalChin/fat-tech-growthOS/security/advisories/new](https://github.com/ShunWalChin/fat-tech-growthOS/security/advisories/new)

SLA:

- Acknowledgment: 48h
- Triagem: 1 semana
- Fix + release: dias (crítico) a semanas (médio)
- Disclosure coordenada após release

## Versões suportadas

| Versão | Suporte |
|---|---|
| 1.x (fork FAT Tech) | ✅ Sim |
| 1.0 (growthOS original) | ⚠️  Encaminhar para `melgarafael/growthOS` |

## Histórico de segurança

| Data | Versão | Tipo | Severidade |
|---|---|---|---|
| 2026-06-02 | 1.0.0 | Release inicial FAT Tech | — |

(nenhuma CVE conhecida no momento do release)
