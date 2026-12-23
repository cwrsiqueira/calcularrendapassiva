@AGENTS.md

# CLAUDE.md — Projeto: Máquina de Vendas | Calculadora Renda Passiva

> Este arquivo contém todo o contexto do planejamento estratégico desenvolvido em sessão anterior.
> Leia integralmente antes de qualquer ação. É a fonte de verdade do projeto.

---

## 1. Quem é o dono do projeto

- **Nome:** Carlos Wagner (Carlos Dev)
- **Localização:** Macapá, Amapá, BR
- **Perfil:** Desenvolvedor indie, criador de múltiplos produtos digitais, objetivo de montar uma
  carteira de produtos gerando renda passiva em paralelo.
- **GitHub:** https://github.com/cwrsiqueira
- **LinkedIn:** https://www.linkedin.com/in/carloswagner1975/
- **YouTube:** https://www.youtube.com/@carlosjornadadev
- **Site pessoal:** https://carlosdev.com.br

---

## 2. O produto em foco: Calculadora Renda Passiva

### Status atual
- **Produto validado** — não precisa de validação do zero.
- 500+ downloads no Google Play
- 5,0 estrelas (8 avaliações) no Google Play
- 8.000 visitas orgânicas comprovadas (pico histórico com site HTML puro anterior)
- Atualmente ~2.000 visitas/mês (queda após migração para Lovable/React)
- 6 atualizações do app em ~2 meses — sinal positivo para ASO

### Links do produto
| Canal | URL |
|---|---|
| Site principal | https://calcularrendapassiva.com |
| Google Play | https://play.google.com/store/apps/details?id=com.cwrsiqueira.crp_app |
| App Store | https://apps.apple.com/us/app/calculadora-renda-passiva/id6762054224 |
| Lovable (descontinuado) | https://calcularrendapassiva.lovable.app |

### O que o produto faz
Simulador financeiro completo para independência financeira no Brasil:
- Renda passiva com FII (Fundos de Investimento Imobiliário)
- Simulação de dividendos de ações
- Tesouro Direto e renda fixa (IPCA+, CDI, prefixado)
- Juros compostos e evolução do patrimônio
- Meta de aposentadoria e FIRE (Financial Independence, Retire Early)
- Quanto investir por mês para atingir a meta

### Monetização atual do app
- Versão gratuita com AdMob
- PRO: pagamento único R$12,99 (vitalício) — remove anúncios + histórico ilimitado

### Outros produtos (para replicar a máquina depois)
- **Calc IMC** — calculadora de IMC (Health & Fitness)
  - Play Store: https://play.google.com/store/apps/details?id=br.com.carlosdev.imc
  - App Store: https://apps.apple.com/us/app/calc-imc/id6762569468
- **Outros domínios do ecossistema:**
  - https://charconverter.com
  - https://calcularemprestimo.com
  - https://calcularaposentadoria.com
  - https://calculadorasfinanceiras.com.br

---

## 3. Visão estratégica — A Máquina de Vendas

### Objetivo geral
Construir uma máquina de vendas replicável para cada produto. A lógica é:
1. Lançar a máquina em um produto
2. Acompanhar métricas por 60–90 dias
3. Se vingar → escalar e focar
4. Manter em background e replicar para o próximo produto
5. Com o tempo, ter uma carteira de produtos gerando renda passiva

### Estrutura da máquina (para cada produto)
```
Produto validado
    ↓
Landing page / site (SEO + captura de leads + CTA)
    ↓
Artigos de blog (SEO, tráfego orgânico, interno)
    ↓
ASO (se app) — App Store + Google Play
    ↓
Redes sociais (Instagram + TikTok + YouTube)
    ↓
Funil de email (boas-vindas → nutrição → oferta PRO)
    ↓
WhatsApp Business (conversão direta)
    ↓
Dashboard de acompanhamento (KPIs semanais)
    ↓
Remarketing (Meta Ads — após pixel maduro)
    ↓
Afiliados (após conversão provada)
    ↓
Decisão: escalar ou pivotar
```

### Critérios de decisão (após 60 dias com máquina completa)
- **Escalar:** CAC < LTV, tráfego crescendo semana a semana
- **Pivotar ângulo:** tráfego existe mas conversão baixa → mudar mensagem
- **Abandonar:** 90 dias sem nenhuma tração em nenhum canal → próximo produto

---

## 4. Diagnóstico atual do ecossistema CRP

### Site (calcularrendapassiva.com)

#### O que está bom
- Domínio exato com keyword principal
- Meta title, description e og:locale pt_BR corretos
- 5 artigos publicados no blog
- Links de afiliado Hotmart já integrados (3 produtos)
- Sitemap presente (verificar se atualizado)
- HTML puro — rastreável pelo Google (decisão correta)

#### Problemas críticos
- **Queda de 8k para 2k visitas** causada pela migração para Lovable (React CSR)
  → URLs antigas do Lovable podem ainda estar indexadas, fragmentando autoridade
- **Sem captura de email estruturada** — campo "Quero novidades" sem isca digital
- **Sem pixel do Meta** instalado — impossível fazer remarketing
- **AdSense instalado** — $0,02/dia, prejudica Core Web Vitals e taxa de conversão
- **Sem Schema markup** (WebApplication, Article, FAQPage, BreadcrumbList)
- **Sem texto de suporte SEO** na home abaixo da calculadora
- **Sem internal links** cruzados entre artigos

#### Problemas secundários
- Lovable.app sem canonical próprio — possível duplicação de conteúdo
- Blog com 5 artigos — bom começo, precisa escalar para 15–20

### App Store (iOS)
#### Problemas críticos
- **Idioma listado como "EN English"** — app em português, invisível para buscas PT-BR
- **Otimizado para iPad** — deveria ser iPhone (público principal)
- **Zero avaliações** na App Store

#### O que está bom
- Descrição bem escrita em português
- Monetização freemium configurada
- Screenshots presentes

### Google Play (Android)
#### O que está bom
- 5,0 estrelas, 8 avaliações
- 500+ downloads
- Trailer de vídeo publicado
- Atualizações frequentes (sinal positivo para algoritmo)
- Screenshots presentes

#### Melhorias necessárias
- Título não usa os 30 caracteres disponíveis (falta keyword secundária)
- Short description (80 chars) pode ser mais keyword-dense

### Redes sociais
- **Instagram:** não existe para este produto
- **TikTok:** não existe para este produto
- **YouTube:** canal @carlosjornadadev existe mas sem vídeos sobre o app/site
- **WhatsApp Business:** não configurado para o produto

### Demanda (Google Trends — dados reais coletados)
- Termos do ecossistema com volume forte e constante: "ações", "investimentos",
  "tesouro direto", "dividendos" — pico entre 13h e 20h
- Top query relacionada: "o que é renda passiva" (interesse educacional)
- Queries de "renda passiva" em queda de 50–60% vs período anterior
- **Conclusão:** ângulo de entrada deve ser pela dor específica
  ("quanto rende meu dinheiro no Tesouro?"), não pelo termo genérico

---

## 5. Decisões estratégicas já tomadas

### Monetização — decisões finais

#### Site
| Canal | Decisão |
|---|---|
| AdSense | **MANTER** — 4 blocos por página/artigo: topo (slot 8539778688) e Footer CRP antes da última seção (7851150331), topo responsivo `horizontal` e Footer responsivo `auto` (o 328×90 fixo derrubava o RPM para US$0,14 — trocado em 15/10/2026); laterais verticais LE CRP à esquerda (2239731005) e LD CRP à direita (4865894344), estas só em telas ≥ 1100px — decisão de 07/10/2026 |
| Afiliados Hotmart | **MANTER E AMPLIAR** — muito mais rentável com o mesmo tráfego |
| Captura de email | **CRIAR** — isca digital + sequência de 5 emails |
| CTA para o app | **DESTACAR** — desde 07/11/2026 o app fica no acesso rápido da home e em seção própria na página de resultado (junto com planilha e afiliados) |

#### App
| Item | Decisão |
|---|---|
| Modelo de cobrança | **MANTER pagamento único** — produto de uso episódico, assinatura não faz sentido |
| Preço | **AJUSTAR para R$19,90** — R$12,99 sinaliza barato, conversão similar com LTV dobrado |
| AdMob | **REPOSICIONAR** — banner apenas na tela de resultado (após uso satisfeito), não durante |
| Interstitial | Apenas ao reabrir o app, nunca durante simulação |
| Incentivo PRO | Anúncio desaparece ao comprar — incentivo claro e não invasivo |

### Tecnologia do site
- **HTML/CSS/JS puro** — decisão correta e mantida
- React (Lovable) foi descartado por prejudicar SEO (CSR invisível para crawlers)
- Migração para HTML puro foi a causa do problema, não a solução — o problema foi
  a migração mal feita (URLs quebradas, autoridade fragmentada)

### ASO — decisão
- App Store: corrigir idioma para PT-BR, reescrever metadados, focar em iPhone
- Google Play: otimizar título e short description com keywords brasileiras
- Solicitar avaliações in-app após 3+ simulações completadas (meta: 50 em 60 dias)

---

## 6. Checklist da máquina de vendas — 28 etapas em 5 fases

### Fase 1 — Base técnica e SEO (Semana 1) ✅ CONCLUÍDA

- [x] **1.1** Auditar Google Search Console — encontrar URLs do Lovable ainda indexadas,
       erros de rastreamento, páginas duplicadas, redirecionamentos quebrados
- [x] **1.2** Verificar e corrigir sitemap.xml — listar todos os artigos e a home,
       submeter no Search Console, remover URLs antigas
- [x] **1.3** Adicionar Schema markup na home — WebApplication + FAQPage (JSON-LD)
- [x] **1.4** Adicionar Schema nos artigos — Article + BreadcrumbList em cada artigo
- [x] **1.5** Adicionar texto de suporte SEO na home — 3–4 parágrafos abaixo da calculadora
- [x] **1.6** Criar internal links entre artigos — cada artigo linka para 2+ outros + calculadora
- [x] **1.7** Corrigir ASO App Store — idioma PT-BR, iPhone, título (30 chars), keywords (100 chars)
- [x] **1.8** Otimizar metadados Google Play — título completo (30 chars), short description (80 chars)

**Entregáveis da Fase 1:**
- `index.html` refatorado (sem AdSense, com schema, com texto SEO, com formulário de captura)
- Template de artigo com schema Article + BreadcrumbList
- `sitemap.xml` atualizado
- Metadados ASO prontos para copiar nas lojas

### Fase 2 — Captura de leads e funil (Semana 2) ✅ CONCLUÍDA

- [x] **2.1** Isca digital: Planilha Google Sheets PT + EN (verificadas, links /view sem login)
       → PT: "Planilha: Quanto Preciso Investir para Viver de Renda [2026]"
       → EN: "How Much Do I Need to Invest to Live Off My Passive Investments [2026]"
- [x] **2.2** Formulário de captura integrado com Brevo — seção "Planilha grátis de renda passiva"
       antes dos afiliados; listas 11 (PT) e 12 (EN); api/subscribe.js roteia por idioma
- [x] **2.3** 10 emails criados em docs/ (5 PT + 5 EN):
       - Email 1: boas-vindas + entrega da planilha via link Google Sheets
       - Email 2: erro comum (poupança vs LCI/LCA / savings vs HYSA)
       - Email 3: 3 dicas avançadas da calculadora
       - Email 4: simulação real (R$2k→R$4.466/mês | $1k→$1.553/mo)
       - Email 5 PT: oferta app PRO R$19,90 (pagamento único)
       - Email 5 EN: app em português — CTA para web calculator EN
- [ ] **2.4** Instalar pixel do Meta — eventos: PageView, Lead, DownloadApp
- [x] **2.5** Configurar GA4 ✅ 16/10/2026 — `clique_calcular`, `resultado_gerado`, `clique_loja` (play_store/app_store),
       `generate_lead`, `compartilhar`, `clique_afiliado` (em js/calculadora.js e js/email.js). Configurar GA4 — eventos: clique calculadora, resultado gerado,
       clique Play Store, clique App Store

### Fase 3 — Conteúdo SEO (Semanas 2–3) 🟡

- [ ] **3.1** Artigo: "Quanto investir para R$5.000/mês de renda passiva"
       → +4.000 chars, simulações reais por tipo de investimento, CTA calculadora
- [ ] **3.2** Artigo: "Como viver de renda passiva no Brasil — guia completo"
       → Público FIRE, alta intenção, linkagem para todos os artigos
- [ ] **3.3** Artigo: "FII ou Tesouro Direto — qual rende mais?"
       → Comparação, meio de funil, alta conversão para calculadora
- [ ] **3.4** Landing page `/app` — converter visitante do site em usuário do app
       → Screenshots, reviews, benefícios PRO, botões das lojas

### Fase 4 — Redes sociais e tráfego social (Semanas 3–4) 🔵

- [ ] **4.1** Criar perfil Instagram @calcularrendapassiva — bio otimizada, conta profissional
- [ ] **4.2** Publicar primeiros 3 Reels:
       → "Quanto rende R$100k por mês?"
       → "Você sabe quanto precisa pra se aposentar?"
       → "FII vs Poupança: veja a diferença em 20 anos"
       → Formato: tela da calculadora + narração
- [ ] **4.3** Criar perfil TikTok @calcularrendapassiva — prioridade alta (maior alcance orgânico BR)
- [ ] **4.4** Publicar primeiro vídeo YouTube — "Como calcular sua renda passiva ideal" (8–15 min)
       → Canal já existe: @carlosjornadadev
- [ ] **4.5** Configurar WhatsApp Business — resposta automática, link para app e site

### Fase 5 — Escala e decisão (Mês 2+) 🟢

- [ ] **5.1** Montar dashboard de acompanhamento semanal
       → Métricas: visitas, leads, downloads por loja, conversão gratuito→PRO, receita afiliados
- [ ] **5.2** Ativar remarketing Meta Ads — após 200+ visitantes/semana no pixel
       → Budget inicial: R$10–15/dia
- [ ] **5.3** Ativar programa de afiliados para o app PRO
       → Influenciadores de finanças, Hotmart ou programa próprio
- [ ] **5.4** Avaliar métricas de decisão (60 dias) — escalar ou pivotar
- [ ] **5.5** Solicitar avaliações in-app — após 3+ simulações completadas, meta: 50 reviews em 60 dias
- [ ] **5.6** Replicar a máquina para o próximo produto (Calc IMC ou novo)

---

## 7. Projeção de receita realista (90 dias com máquina funcionando)

| Fonte | Estimativa mensal |
|---|---|
| Afiliados Hotmart (2–5 vendas/mês × R$40) | R$80–200 |
| App PRO R$19,90 (50 conversões/mês) | R$995 |
| AdMob app (usuários gratuitos) | R$30–80 |
| **Total projetado** | **R$800–1.500/mês** |

> Meta de validação: qualquer receita consistente e crescente após 60 dias = escalar.
> Sem tração após 90 dias completos = pivotar para próximo produto (Calc IMC).

---

## 8. Próxima sessão — por onde começar (atualizado 16/10/2026)

**Diagnóstico real (dados lidos em 16/10/2026):**
- Search Console (3 meses): só **129 cliques / 4,08 mil impressões**, posição média 31,6. A home faz 97% dos
  cliques ("calculadora renda passiva", posição ~7). Só **11 páginas indexadas** — as 100+ páginas novas ainda
  não foram descobertas pelo Google.
- AdSense: ~128 pageviews/dia, **RPM US$ 0,25**, ~US$ 1/mês. Saldo US$ 97,26 (mínimo de saque US$ 100) e
  **"Etapas para receber pagamentos" pendentes** na conta. Bing gera mais receita que o Google.
- Consultas com impressões e sem página → viraram séries novas: "quanto rende X na poupança",
  "onde investir X", "calculadora independência financeira"; "passive income calculator" (207 impr., pos. 51).

**Feito em 16/10/2026:** eventos GA4 (2.5); 34 páginas EN programáticas + hub `/en/articles`
(`scripts/paginas-en.js`, taxas EUA no bloco `en` de `taxas.json`); 10 páginas PT novas (poupança, onde investir,
independência financeira); template com `lang` (pt/en); redirect `/articles/best-dividend-etfs`; sitemap sem
linhas em branco acumuladas. Sitemap reenviado no Search Console (138 URLs) e indexação pedida para 6 páginas
(/artigos, /en/articles, onde-investir-200-mil, 500-mil-na-poupanca, calculadora-independencia-financeira,
how-much-does-1-million-earn-per-month). IndexNow (Bing): chave `98b4a40f84f382c9360e38a2bf94e1be.txt` na raiz;
reenviar após cada `npm run paginas` com POST em api.indexnow.org/indexnow (lista de URLs do sitemap).

**Revisão de 30 dias (16/11/2026):** Search Console (28d vs 28d anteriores): impressões 1,18 mil → **6,79 mil**, cliques 39 → 53,
posição 20,8 → 18,8; **94 páginas indexadas** (antes 11; 35 "detectadas, não indexadas"). "passive income calculator" posição 45,5 → 34,5
(sem cliques). Páginas novas com impressões: 1-milhão-e-meio (524), 80/600/800 mil, EN how-much-does-1/2/10-million. AdSense 30d (só
CRP): 525 PV, RPM US$ 0,74, US$ 0,39 — tráfego ainda pequeno; saldo da conta US$ 100,74. GA4 (propriedade `calcularrendapassiva.com`
na conta "Google Ads Account", **compartilhada com calcularemprestimo.com** — filtrar por Nome do host): ~320 sessões CRP, 175
`clique_calcular`, 135 `resultado_gerado`, 2 `generate_lead`, **0 `clique_afiliado`**. `www.` respondia 200 em `/` e `/en/` (o redirect `/:path*` não pegava barra final) — corrigido no `vercel.json` em 16/11/2026.

**Revisão de 60 dias (23/12/2026) — recomendação: AJUSTAR O ÂNGULO (foco em EN e em ganhar o clique; decisão final do Carlos):**
- Search Console (24/11–21/12 vs 28 dias anteriores): impressões 12,5 mil → **31,7 mil**, cliques 74 → **144**, posição 9,7, CTR só 0,5%; 100 páginas indexadas,
  32 "detectadas, não indexadas". Incidente de DNS de 10/12: queda em 11–12/12, recuperada a partir de 13/12.
- Séries em 28 dias (cliques / impressões / posição): EN "earn per month" 27 / 8.889 / 8,4; EN "make Xk a month" 20 / 2.730 / 7,0; EN "save 1 million" 8 / 1.146 / 6,6;
  PT "quanto rende X" 14 / 9.852 / 10,6; PT "renda de X" 18 / 2.886 / 10,5; poupança 2 / 3.660 / 14,3; "onde investir" 1 / 224 / 19,0; "quanto tempo" 0 / 151 / 7,1;
  guias PT+EN 0 / 72. Home PT 52 / 1.661 / 8,2; home EN 2 / 626 / 11,1.
- GA4 (só o host CRP, 25/11–22/12 vs 28/10–24/11): usuários 346 → **710**, pageviews 699 → **1.533**, `resultado_gerado` 141 → 350, `clique_loja` 8 → 2,
  `generate_lead` 2 → 0, **`clique_afiliado` 0 → 0**. 58% das sessões são "direct" com 11% de engajamento (provável robô).
- AdSense só CRP: ago US$ 0,17 · set 0,18 · out 0,18 · nov 0,63 · dez (até 22) **0,81** (RPM 0,83). RPM por país (16/11–22/12): **EUA US$ 3,73 × Brasil US$ 0,50** (amostra pequena).
  Meta de US$ 300/mês ainda muito distante (~0,4%). Pagamento de US$ 100,74 emitido em 21/11.
- Bing Webmaster Tools (lido em 23/12): 225 cliques / 11,1 mil impressões / CTR 2,03% desde 11/10; nos 28 dias até 20/12, 135 cliques com 6,5 mil impressões (o Google teve 144 com 31,7 mil).
  "200 mil na poupança": CTR 18% na posição 2,6. Sitemap ok (138 URLs). Único alerta: título longo em `/en/articles/best-dividend-etfs` (corrigido em 23/12).
- Não coletado: vendas Hotmart (Carlos informar).
- Consultas sem página própria: "60 / 800 / 600 / 40 mil e 1,5 milhão na poupança"; "monthly interest on $1.5 / 2 / 3 / 10 million"; "200 mil em fundos imobiliários".
- Próximas tarefas de código: (0) robô das taxas falhou em 12/12 (API do BCB, série 13522, HTTP 503) — ✅ corrigido em 23/12: tenta todo dia do 12 ao 28; (1) ✅ títulos/descrições EN reescritos em 23/12 com a resposta no título
  ("Monthly Interest on $X", "Millionaire in About N Years"), nas 34 páginas; antes: 55 cliques / 12.765 impressões / CTR 0,43% em 28 dias — comparar 28 dias depois de publicar; (2) mais valores nas séries EN "earn" e "make"; (3) ✅ poupança: 40, 60, 80, 600, 800 mil e 1,5 milhão criadas em 23/12.
  Não ampliar "quanto tempo", "onde investir" nem guias por enquanto.

**Ações do Carlos (fora do código):**
1. ~~AdSense → concluir "Etapas para receber pagamentos"~~ ✅ pagamento de US$ 100,74 emitido em 21/11/2026
2. Lovable → despublicar `calcularrendapassiva.lovable.app` (precisa login no lovable.dev)
3. ~~Bing Webmaster Tools → importar o site do Search Console~~ ✅ site ativo no Bing, com sitemap lido
4. ~~Afiliados Hotmart~~ ✅ 17/10/2026 — recolocados (ver seção 11, "Afiliados")

**Próximas tarefas de código para o Claude:**
1. Acompanhar indexação (Search Console → Páginas) 2–3 semanas após o reenvio do sitemap
2. ~~Home EN focada em "passive income calculator"~~ ✅ 17/10/2026 — title/H1/description, texto de apoio, FAQPage e links internos em `en/index.html` (antes: posição ~51)
3. Checklist: 2.4 pixel Meta (precisa do ID do pixel criado pelo Carlos no Meta Business)
4. Acompanhar no GA4 o evento `clique_afiliado` (parâmetro `produto`) e no Hotmart as vendas; trocar a ordem/produtos conforme resultado

**Layout novo (07/11/2026):** tema claro no site todo; home = calculadora (virada mantida) + acesso rápido + blog +
perguntas frequentes recolhidas (texto SEO mantido); planilha, afiliados e app na página de resultado. Calculadora por
pergunta (aporte / prazo / quanto vou ter / quanto preciso juntar), 7 investimentos + "outra rentabilidade", IR regressivo
e "valores de hoje" opcionais, aviso de simulação educativa. Próximo: automação mensal das taxas (GitHub Actions, publica
sozinha com trava de faixa) — decisão de 07/11/2026.

**Rotina mensal — AUTOMÁTICA desde 07/11/2026:** `.github/workflows/atualizar-taxas.yml` roda do dia 12 ao 28 (09h de Brasília) até atualizar o mês:
`scripts/atualizar-taxas.js` busca Selic/CDI/IPCA/poupança (BCB SGS), IPCA esperado (Focus), Tesouro IPCA+ (Tesouro
Transparente), T-bill (Treasury) e CPI (BLS) → trava de faixa/salto → `npm run paginas` → testes → build → commit do
robô no `master` (Vercel publica) → IndexNow. Se a trava barrar ou uma fonte falhar: nada é publicado e o site segue
com as taxas anteriores. Rodar à mão: GitHub → Actions → "Atualizar taxas" → Run workflow (ou `node scripts/atualizar-taxas.js --dry-run`).
**Site self-service (decisão de 07/11/2026): o dono não revisa taxas nem recebe avisos.** Cada taxa tem data
(`atualizadoEm` do robô; `revisadoEm` das estimativas); a calculadora mostra o campo de rentabilidade sempre preenchido e
editável, com selo: verde "Atualizada em…", amarelo "pode estar desatualizada" (mais de 45 dias) ou "Estimativa média
(mês)", e roxo "sua própria taxa" quando o visitante digita outra (mantém o IR do investimento). Estimativas sem fonte
automática (FII/ações, poupança/CD/ETF dos EUA) ficam fixas, com a data da última revisão nas páginas geradas.
Antes de "Pode subir", fazer `git pull --rebase` (o robô commita sozinho).
Os artigos escritos à mão **não** são regenerados — a cada mudança da Selic, buscar a taxa antiga
(ex.: `grep -rn "13,75" artigos/`) e atualizar os números à mão.
**Esperar 2–6 semanas** de reindexação antes de julgar o efeito no AdSense.

---

## 9. Regras do projeto (para o Claude seguir sempre)

1. **Nunca pular fases** — a ordem do checklist é deliberada e cada fase alimenta a próxima
2. **Sempre HTML/CSS/JS puro** no site — sem React, sem framework CSR
3. **AdSense** — exatamente 4 blocos por página (topo, Footer CRP, laterais LE/LD via `js/ads.js`); laterais nunca em telas < 1100px para não cobrir o conteúdo; não adicionar além desses
4. **Preço do PRO é R$19,90** (decisão tomada) — não questionar
5. **Decisão de escalar ou pivotar só após 60 dias** com máquina completa rodando
6. **Produto principal:** Calculadora Renda Passiva — Calc IMC é o próximo na fila
7. **Afiliados Hotmart** — links só em `js/afiliados.js` (fonte única); manter e ampliar, não substituir
8. **Brevo ou MailerLite** para email marketing (gratuitos, fáceis de integrar em HTML puro)
9. Ao receber arquivos HTML, **sempre preservar a estrutura existente** e adicionar/corrigir
   apenas o que está no checklist
10. **Métricas de sucesso semanais:** visitas, leads captados, downloads, receita

---

## 10. Plano AdSense US$300/mês (iniciado 15/10/2026)

- **Meta:** US$300+/mês com AdSense. PT-BR rende ~US$2–4 por mil pageviews → precisa 75k–150k PV/mês; EN (EUA) ~US$10–20 → 15k–30k PV.
- **Causas da queda:** anúncios 328×90 fixos (tamanho fora do padrão); migração Lovable→HTML cortou ~30 artigos e 28 páginas programáticas (redirecionados para páginas sem relação = soft 404); canonical EN com `.html` (URL que redireciona).
- **Feito em 15/10/2026:** anúncios responsivos; 22 artigos do Lovable restaurados nas URLs originais (extraídos do bundle de calcularrendapassiva.lovable.app); 49 páginas programáticas; hub `/artigos`; `fire-movement-guide` EN; canonicals EN corrigidos; 12 redirects removidos do vercel.json.
- **Páginas programáticas:** geradas por `scripts/paginas.js` a partir de `scripts/taxas.json` (template em `scripts/template.js`). **Todo mês** (após Copom/IPCA): atualizar `taxas.json` → `npm run paginas` → subir. O script também regenera o hub `/artigos` e o bloco `GERADO` do sitemap.xml.
- **Não gerar** as páginas manuais (50k, 100k, 200k, 500k, 1 mi, renda de 2 mil, ganhar 5 mil) — estão em `RENDE_MANUAIS`/`RENDA_MANUAIS`.
- **Publicado em 15/10/2026** (commit `903df71`).
- **Pendências:** ver seção 8.

---

## 11. Contexto técnico do site

- **Stack:** HTML puro + CSS + JavaScript vanilla; Node só para build/geração
- **Hospedagem:** Vercel — deploy automático a cada push no `master`
  (`npm install && npm run build` → `dist/`). Publicar via skill `pode-subir`.
- **Scripts:** `npm run build` (`scripts/build.js`, minifica para `dist/`); `npm run paginas`
  (gera páginas programáticas PT e EN, hubs `/artigos` e `/en/articles` e bloco `GERADO` do sitemap)
- **Cache:** `.js`/`.css` com `immutable` — ao alterar, subir o `?v=` nas referências dos HTML
- **API:** `api/subscribe.js` (Brevo, listas 11 PT / 12 EN) — anti-robô desde 06/11/2026: Origin = host, campo-isca `website`, 5 pedidos/10 min por IP; testes em `tests/` (`npm test`, não publicados)
- **robots.txt:** ok (bloqueia só `/results.html`, aponta o sitemap)
- **Calculadora:** cálculo em `js/simulador.js` (puro, testado em `tests/simulador.test.js`); tela em `js/calculadora.js`;
  investimentos montados por `scripts/produtos.js` a partir de `scripts/taxas.json` e gravados pelo build em `/dados/taxas.json`
- **Analytics:** GA4 `G-V1JD0D4KM1` instalado; eventos personalizados em `js/calculadora.js` (`resultado_gerado` com `modo` e `produto`) e `js/email.js`
- **Pixel Meta:** não instalado — etapa 2.4 do checklist
- **Afiliados:** `js/afiliados.js` preenche todo `[data-afiliados]` — seção na página de resultados PT
  (`data-afiliados="secao"`) e bloco "Para Ir Além" antes do Footer CRP em todos os artigos PT (template + artigos
  manuais). Produtos: Liberdade Financeira Sem Mistérios (W105671119E), Método IRM (F105671164L), Simulador de Renda
  Passiva FII (P83025749U). Ordem por assunto da URL: Tesouro/CDB/poupança → IRM primeiro; FII/dividendos → planilha.
  Para trocar um link, editar só esse arquivo e subir o `?v=` dele nos HTML (`grep -rl "afiliados.js?v="`).

---

*Documento gerado em 13/05/2026 — sessão de planejamento estratégico completa.*
*Última atualização: 23/12/2026 — revisão de 60 dias, títulos EN e páginas de poupança.*
*Atualizar este arquivo sempre que uma decisão importante for tomada ou uma etapa concluída.*
