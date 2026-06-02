# 6 casos de uso reais do fat-tech-growthOS na FAT Tech

> Como a FAT Tech opera o `/grow` no dia a dia, mapeado pelos 6 verticais que atende (imobiliária, advocacia, clínicas, varejo, serviços, indústria).

---

## Caso 1 — Lançamento de cliente novo de **clínica estética**

**Cliente:** clínica de estética em interior MG, 2-3 funcionários, R$15-25k MRR.

**Brand-voice setup:**
```yaml
brand:
  name: "Clínica Bella Vita"
  tone: [acolhedor, profissional, próximo, brasileiro-interior]
  audience: "mulheres 25-50 anos, classe B/C, interessadas em estética facial e corporal"
  industry: "saúde estética"
```

**Sequência de comandos (semana 1):**
```bash
/grow analyze "5 concorrentes da Bella Vita em Januária"
/grow strategy "lançamento dos serviços de bioestimulador no Q3"
/grow research "objeções comuns de cliente sobre bioestimulador no interior"
/grow create blog "Bioestimulador funciona? Verdade sobre o tratamento" --vertical=saude
/grow carousel "5 sinais que você precisa de bioestimulador agora" --style dark --slides 7
/grow video reel "depoimento da Maria, 38 anos, antes e depois" --duration 45
/grow create landing "agende avaliação gratuita de bioestimulador" --vertical=clinica
```

**Resultado entregue:** 1 estratégia 90-dias + 1 blog SEO 1800 palavras + 1 carrossel 7 slides PNG + 1 reel 45s MP4 + 1 landing page HTML. Tempo total operacional: ~3h sentado no Claude Code.

---

## Caso 2 — Campanha mensal de **imobiliária**

**Cliente:** imobiliária com foco em locação residencial, 8 corretores.

**Comandos:**
```bash
/grow report monthly "performance dos últimos 30 dias"   # leitura inicial
/grow analyze "anúncios de concorrentes na semana"
/grow strategy "campanha de captação de imóveis novos para alugar"
/grow create thread "5 mitos sobre alugar pelo administrador vs. autônomo"
/grow carousel "checklist do imóvel pronto para anunciar" --type educational
/grow create landing "anuncie seu imóvel — avaliação gratuita em 24h"
/grow publish linkedin "this thread"
/grow ship --dry-run                                   # simula publicação carrosséis IG
```

**Bridge com Tino:** quando uma novidade do mercado imobiliário aparece em `fat-tech-tino`, vira material:
```bash
/grow research "$(cat Tino/favoritos/2026-06-novo-marco-imobiliario.md)"
/grow create newsletter "o que muda no marco imobiliário e como isso afeta locação"
```

---

## Caso 3 — Atualização semanal de **advocacia**

**Cliente:** banca jurídica boutique, 2 sócios + estagiários, foco em direito empresarial e família.

**Brand-voice:**
```yaml
brand:
  tone: [técnico, consultivo, sóbrio, sem populismo jurídico]
  avoid: [polêmica, "advogado top", emoji em headlines]
```

**Sequência semanal:**
```bash
/grow research "decisões do STJ na semana sobre direito empresarial"   # via Tino bridge ideal
/grow create blog "Análise: a decisão do STJ sobre [tema] e o impacto"
/grow carousel "3 erros que matam o seu contrato social" --type listicle
/grow publish linkedin "this blog post"
```

Anti-slop fica brutal aqui — branca de "advogado top 1%" cai todas. O agente content-creator respeita.

---

## Caso 4 — Promoção de **varejo** (sazonal)

**Cliente:** loja de modas DA Modas (mencionada no site FAT Tech).

**Setup:**
```yaml
brand:
  tone: [vibrante, brasileiro, comercial direto, voz de loja de bairro]
  industry: "varejo de moda feminina"
```

**Comandos pré-Dia dos Namorados:**
```bash
/grow strategy "campanha Dia dos Namorados — 14 dias de aquecimento + 3 dias de pico"
/grow create social "post diário sequência 14 dias" --platform instagram
/grow carousel "5 looks pro encontro perfeito" --style vibrant
/grow video reel "como transformar o look básico em looke de encontro"
/grow create email "sequência de 5 emails para a base"
```

**Output:** calendário editorial Tabela com 14 posts + 5 carrosséis + 3 reels + 5 emails. Lojista executa, FAT Tech revisa.

---

## Caso 5 — Suporte pós-venda para **serviços**

**Cliente:** Prime Resolve (assistência técnica — case real FAT Tech).

**Foco:** content marketing pós-venda + recuperação de cliente perdido.

**Comandos:**
```bash
/grow research "queixas comuns de cliente pós-assistência técnica"
/grow create email "sequência de 4 follow-ups pós-conserto (24h, 7d, 30d, 90d)"
/grow create newsletter "carta mensal aos clientes — 'como cuidar do seu equipamento'"
/grow carousel "5 sinais que sua geladeira precisa de manutenção" --style minimal
```

---

## Caso 6 — Cultura de IA para **indústria** (consultoria estratégica)

**Cliente:** Atlas Estruturas Metálicas (case real FAT Tech) — média indústria que quer adotar IA.

**Setup:** brand-voice mais técnico, audiência interna (não cliente final).

**Comandos:**
```bash
/grow strategy "plano de adoção de IA em 90 dias para Atlas"
/grow create article "Como industrializar IA sem virar relatório PDF"
/grow create thread "10 lições da implantação de IA na Atlas Estruturas"
/grow create landing "case Atlas: industrialização de IA em 90 dias" --vertical=industria
```

Esse tipo de cliente entrega case study completo + landing dedicada, que vira material comercial da FAT Tech.

---

## Padrão de integração com `fat-tech-tino`

Os 6 casos compartilham o mesmo loop:

```
fat-tech-tino                                          fat-tech-growthOS
─────────────                                          ─────────────────
/tino:refresh                                          /grow research <tópico>
   ↓ favorita item relevante                              ↓
/tino:deep-dive <id>                                   /grow strategy "campanha sobre X"
   ↓ Tino/favoritos/<slug>.md                             ↓
   ↓ (contém: o que é, por que importa, fontes)        /grow create blog / carousel / video
   ↓                                                      ↓
   └──────────── cat Tino/favoritos/<slug>.md ──────►  output/ → /grow publish
```

Esse loop fecha **curadoria → conteúdo → distribuição** em uma operação só. É o motivo dos 2 forks viverem sob o mesmo guarda-chuva FAT Tech.

---

## Métricas que valem acompanhar (por cliente)

| Métrica | Por que importa |
|---|---|
| Tempo cliente → output entregue | Velocidade da esteira FAT Tech (target: <48h para campanha completa) |
| Aprovações na 1ª revisão | Qualidade do brand-voice + agente (target: >70%) |
| Custo Claude por output | Eficiência de prompt (target: <$2/post) |
| Conversão da landing gerada | Qualidade do agente sales-page-architect (target: 3-8% trial→pago) |
| Cliques no carrossel | Adequação visual ao vertical (target: variar por vertical) |

Esses dados alimentam o roadmap do fork: se conversão de landing cai sistematicamente em advocacia, refina o `sales-page-architect` para advocacia.
