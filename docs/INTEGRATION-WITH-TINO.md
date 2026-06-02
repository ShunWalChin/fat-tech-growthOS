# Integração `fat-tech-growthOS` ↔ `fat-tech-tino`

> Como conectar os 2 forks FAT Tech num loop **curadoria → produção** automatizado.

---

## A ideia em 30 segundos

```
fat-tech-tino          fat-tech-growthOS
─────────────          ─────────────────
Lê fontes de IA   ──►  Vira artigo/carrossel/vídeo
Filtra ruído                 ↓
Favorita relevante     Publica em redes
```

Você lê uma vez (Tino), produz N vezes (growthOS), publica em M canais — sem repetir investigação.

---

## Setup do loop

### 1. Ambos forks instalados

```bash
# fat-tech-tino
git clone https://github.com/ShunWalChin/fat-tech-tino.git
cd fat-tech-tino && ./install.sh
/tino:setup ~/Obsidian/FAT-Tech-Vault

# fat-tech-growthOS
git clone https://github.com/ShunWalChin/fat-tech-growthOS.git
cd fat-tech-growthOS && ./install.sh
/grow setup
```

### 2. Convenção de pasta compartilhada

Aponte os dois para o mesmo vault Obsidian:

```yaml
# em ~/.tino/config.sh
export TINO_VAULT="$HOME/Obsidian/FAT-Tech-Vault"
```

```yaml
# em brand-voice.yaml do fat-tech-growthOS
research:
  tino_vault_path: "$HOME/Obsidian/FAT-Tech-Vault"
  tino_favorites: "$HOME/Obsidian/FAT-Tech-Vault/Tino/favoritos"
```

### 3. Comando de bridge (manual hoje, automático na v1.3)

```bash
# Dentro do Claude Code:
/grow research "$(cat ~/Obsidian/FAT-Tech-Vault/Tino/favoritos/2026-06-04-anthropic-batch-pricing.md)"
```

O agente `intelligence-analyst` consome o deep-dive já feito pelo Tino como base, não precisa pesquisar do zero.

---

## Fluxos típicos

### Fluxo A — "Vi essa novidade de IA, vira material amanhã"

```bash
# Segunda 8h — leitura Tino
/tino:refresh

# Identifiquei um item, favorito no dashboard.html

# Quarta — produção growthOS
TINO_FAV=$(ls -t ~/Obsidian/FAT-Tech-Vault/Tino/favoritos/ | head -1)
/grow research "$(cat ~/Obsidian/FAT-Tech-Vault/Tino/favoritos/$TINO_FAV)"
/grow create blog "Análise: a novidade da semana e o que muda pro seu negócio"
/grow carousel "3 implicações práticas dessa novidade"
/grow publish linkedin "this blog post"
```

### Fluxo B — "Cliente B2B perguntou X, vou montar uma resposta de autoridade"

```bash
# Cliente pergunta no WhatsApp: "essa Claude 4.7 muda o custo do nosso agente?"

/tino:refresh
# Procuro em Tino/novidades/ o item Claude 4.7

# Se tiver, deep dive
/tino:deep-dive 02

# Pego o output do deep-dive
/grow create email "Resposta técnica ao questionamento de @cliente sobre Claude 4.7"
```

### Fluxo C — "Newsletter semanal automática"

```bash
# Cron sexta 17h:
/tino:refresh && \
/grow create newsletter "Boletim semanal — 3 movimentos de IA que importam pro seu negócio" \
  --source ~/Obsidian/FAT-Tech-Vault/Tino/novidades/$(date +%Y-%m)/
```

---

## v1.3 — integração nativa (roadmap)

O fork `fat-tech-growthOS` v1.3 vai adicionar a skill `tino-bridge` que automatiza:

1. Detecta novidades favoritadas em `Tino/favoritos/` desde o último run.
2. Para cada uma, propõe formato de output (blog, carrossel, vídeo, email).
3. Executa o pipeline completo.
4. Marca a novidade como "produzida" no vault para evitar duplicação.

API mental do comando:

```bash
/grow tino:produce            # processa todos os favoritos pendentes
/grow tino:produce --format blog
/grow tino:produce --since 2026-06-01
```

---

## Quando NÃO usar a integração

- **Material 100% interno FAT Tech** (cases, depoimentos, sobre nós) — não tem origem em curadoria, vai direto pelo growthOS.
- **Resposta tática a cliente em <15min** — bridge tem latência. Para urgência, vai direto pelo growthOS sem passar pelo Tino.
- **Conteúdo em volume alto sem origem editorial** (ex: posts sazonais de e-commerce) — não vai pelo Tino, é template.

---

## Métricas do loop

- **Itens Tino favoritados / mês** — input
- **% favoritos virando output growthOS** — taxa de conversão editorial (target FAT Tech: 60-80%)
- **Tempo médio favorito → output publicado** — velocidade da esteira (target: <72h)
- **Engagement do output (LinkedIn/IG)** — qualidade do tema curado
