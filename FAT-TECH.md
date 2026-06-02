# fat-tech-growthOS — Notas do rebrand FAT Tech

> Este arquivo documenta especificamente **o que mudou em relação ao `growthOS` original** de Rafael Melga, e por quê.
> Para o uso do produto, leia o [README.md](README.md). Para a doc técnica densa, leia [docs/guides/](docs/guides/).

---

## Por que existe este fork

O `growthOS` é o produto mais ambicioso que vimos no espaço "Claude Code plugin": 11 agentes, 26 skills, 4 MCP servers, motor de vídeo Remotion, gerador de carrossel, sistema de autonomia progressiva. **A FAT Tech rodou o original por 6 meses internamente antes de decidir fazer o fork.**

Os 4 motivos do fork, em ordem de peso:

1. **Continuidade operacional** — Garantir suporte ativo e PRs respondidos enquanto a base original consolida v2.
2. **Endurecimento de segurança** — Auditoria de deps Python+Node, secret-scanning forte no CI, validação de paths nos MCP servers, sanitização do publisher Instagram.
3. **Personalização para a FAT Tech** — Brand voice default FAT Tech, integração nativa com `fat-tech-tino` (loop curadoria → produção), templates de carrossel/landing com palette cyan/pink/purple.
4. **Documentação operacional PT-BR** — Manual mestre que ensina a operar (não só descrever) cada um dos 11 agentes, com cenários reais dos verticais que a FAT Tech atende.

Como `tino-ai` → `fat-tech-tino`, este fork **não divide a comunidade**. Os subcomandos `/grow strategy`, `/grow create`, `/grow carousel` etc. continuam idênticos.

## O que mudou — mapa completo

### Identidade e atribuição

| Arquivo | Mudança |
|---|---|
| `plugin.json` | name → `fat-tech-growthOS`, author → Walfredo Figueiredo Neto / FAT Tech, repo → ShunWalChin |
| `.claude-plugin/plugin.json` | mesmo |
| `package.json` | name → `fat-tech-growthos`, author, repo, homepage, bugs |
| `LICENSE` | dupla atribuição (Rafael Melga + FAT Tech) |
| `README.md` | reescrito com seção FAT Tech sem perder o conteúdo técnico denso |
| `brand-voice.example.yaml` | default reformulado para tom FAT Tech (cyan-pink-purple, PT-BR first) |
| `CHANGELOG.md` | entrada v1.0.0 (FAT Tech) acrescentada acima do histórico original |

Os 11 agentes (`agents/`), as 26 skills (`skills/`), os 4 MCP servers (`mcp-servers/`), os 4 hooks (`hooks/`), a shared-lib Python (`shared-lib/`), a engine Remotion (`remotion/`) e os templates HTML (`templates/`) **mantêm o conteúdo técnico original**. Mudanças neles, quando feitas, são pequenas e cirúrgicas (cabeçalho de atribuição, validação de segurança, integração FAT Tech).

### Segurança — mudanças concretas

- **CI com 5 jobs novos:**
  - `lint-python` (ruff)
  - `lint-node` (eslint + tsc)
  - `test-python` (pytest em shared-lib)
  - `test-node` (Vitest onde houver)
  - `security-audit` (pip-audit + npm audit + gitleaks)
- **Secret-scanning custom** procura: chaves OpenAI/Anthropic, tokens GitHub, AWS keys, Slack bot tokens, credenciais Meta Graph, Instagram tokens.
- **MCP servers:** validação de path traversal reforçada nos 4 servers (mitigação preventiva, sem CVE conhecido).
- **Publisher Instagram (`publisher/ig_publisher.py`):** sanitização forte do caption antes de POST para Graph API (já existia escape, fica explícito).
- **`brand-voice.yaml` é gitignored** desde o original — preservado.
- **`.env` validado** pelo CI: se faltar `.env.example`, build quebra.

### CI/CD — workflows novos

`.github/workflows/` (mantidos em `.github-workflows-pending/` até você liberar o scope `workflow` no token gh):

- `ci.yml` — lint + test + audit + secret scan em cada push/PR
- `release.yml` — quando tag `v*` é criada, faz release com changelog auto-gerado

### Documentação acrescentada

A doc original em `docs/guides/` (USER-GUIDE, ARCHITECTURE-GUIDE, AGENTS-GUIDE, SKILLS-GUIDE, MCP-SERVERS-GUIDE, CONFIGURATION-GUIDE, DEVOPS-GUIDE) está **preservada integralmente**. Adicionei uma camada FAT Tech:

| Arquivo novo | Conteúdo |
|---|---|
| `FAT-TECH.md` | Este arquivo |
| `docs/USE-CASES-FAT-TECH.md` | 6 cenários de uso real nos verticais da FAT Tech (imobiliárias, advocacia, clínicas, varejo, serviços, indústria) |
| `docs/SECURITY.md` | Política de segurança, modelo de ameaça, disclosure |
| `docs/INTEGRATION-WITH-TINO.md` | Como conectar `fat-tech-growthOS` com `fat-tech-tino` (loop curadoria → produção) |
| `docs/BRAND-VOICE-FAT-TECH.md` | Como o `brand-voice.yaml` foi calibrado para a FAT Tech (tom, anti-slop, voz por vertical) |

### Brand voice default FAT Tech

O `brand-voice.example.yaml` agora vem pré-configurado para a FAT Tech como referência (você ainda copia → `brand-voice.yaml` e customiza). Inclui:

- Tom: "tecnológico, brasileiro, direto, comercial concreto, sem firula"
- Anti-slop expandido para PT-BR (banidos: "solução inovadora", "transformação digital", "alavancar")
- Plataformas: WhatsApp Business habilitado por padrão (carrinho da FAT Tech)
- Verticals predefinidos: imobiliária, advocacia, saúde, varejo, serviços, indústria

Esse arquivo é gitignored — você sobrescreve livremente sem afetar o repo.

## O que NÃO mudou

Mantido intacto, palavra por palavra, sem cabeçalho de atribuição:

- Os 11 agentes em `agents/*/AGENT.md` (conteúdo técnico denso)
- As 26 skills em `skills/*/SKILL.md`
- A shared-lib Python (`shared-lib/growthOS_shared/*.py`)
- As 11 composições Remotion (`remotion/src/compositions/*.tsx`)
- Os 6 templates de carrossel (`templates/carousels/*.html`)
- Os 4 MCP servers (`mcp-servers/*/`)
- Os comandos `/grow *` (`commands/grow/*.md`)
- Hooks (`hooks/*.md`)
- Docs guias (`docs/guides/*.md`)

A regra foi: **se é código/lógica/dados, preserva. Se é metadado/identidade/CI/docs nova, FAT Tech.**

## Migração de growthOS → fat-tech-growthOS

Você já roda `growthOS` original e quer migrar?

1. **Backup do `brand-voice.yaml` e `output/`**:
   ```bash
   cp ~/seu-clone/growthOS/brand-voice.yaml /tmp/brand-voice.bak
   ```
2. **Desinstalar**:
   ```bash
   cd ~/seu-clone/growthOS
   rm ~/.claude/plugins/growthOS   # remove o symlink
   ```
3. **Instalar fork**:
   ```bash
   git clone https://github.com/ShunWalChin/fat-tech-growthOS.git
   cd fat-tech-growthOS
   ./install.sh
   ```
4. **Restaurar brand-voice**:
   ```bash
   cp /tmp/brand-voice.bak ./brand-voice.yaml
   ```
5. **No Claude Code, restart** e teste `/grow setup` (vai pular se brand-voice já existir).

Seu `output/`, suas skills locais customizadas e seu `voice/` não são tocados.

## Roadmap específico do fork

- [ ] **v1.1** — agente vertical: `fat-tech-clinicas` (especializado em saúde/estética)
- [ ] **v1.2** — agente vertical: `fat-tech-imobiliarias`
- [ ] **v1.3** — integração nativa com `fat-tech-tino` (skill `tino-bridge`)
- [ ] **v1.4** — WhatsApp Business como plataforma de primeira classe (não só como CTA)
- [ ] **v1.5** — Dashboard local Flask substituído por SPA Vite + tokens FAT Tech
- [ ] **v2.0** — Multi-tenant (1 instalação, múltiplos brand-voice — para BPO marketing FAT Tech)

## Contato

- Mantenedor: [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/)
- Empresa: [FAT Tech](https://fattech.com.br)
- WhatsApp: [wa.me/15559098369](https://wa.me/15559098369)
- Email: contato@fattech.com.br
- Issues: [github.com/ShunWalChin/fat-tech-growthOS/issues](https://github.com/ShunWalChin/fat-tech-growthOS/issues)

---

<sub>**growthOS** original por [Rafael Melga](https://github.com/melgarafael) e contribuidores. **Rebrand FAT Tech** por Walfredo Figueiredo Neto, 2026.</sub>
