# Status do projeto

Última atualização: 2026-12-23

<!-- Curto e datado. O git manda: se este arquivo divergir do git, o git está certo. Detalhe estratégico no CLAUDE.md. -->

## Onde estamos

- Em produção: sim — https://calcularrendapassiva.com — último deploy de código: `fb71fd0` (páginas de poupança, 23/12/2026)
- Fase atual: máquina de vendas — Fases 1 e 2 concluídas (falta 2.4 pixel Meta); Fase 3 (conteúdo SEO) em andamento. Ver checklist no `CLAUDE.md`.

## Feito recentemente

- 2026-12-23: 6 páginas novas de poupança (40, 60, 80, 600, 800 mil e 1,5 milhão), com links das páginas "quanto rende X por mês"; pergunta "na poupança da Caixa" em toda a série; título longo de `best-dividend-etfs` encurtado (alerta do Bing).
- 2026-12-23: títulos e descrições das 34 páginas EN programáticas reescritos (`scripts/paginas-en.js`), com o valor no título; "earn per month" saiu do título porque atraía buscas de conversão de salário. URLs e H1 iguais. Medir o CTR 28 dias depois de publicar (base: 0,43%).
- 2026-12-23: robô das taxas — falhou em 12/12 (API do Banco Central fora do ar, HTTP 503); agora tenta todo dia do 12 ao 28 até atualizar o mês (`--se-pendente`, teste novo).
- 2026-12-23: revisão de 60 dias (resumo no `CLAUDE.md`, seção 8): recomendação de ajustar o ângulo, com foco nas páginas em inglês.
- 2026-12-10: **incidente** — site com aviso "conexão não é particular": o CDN da Hostinger, ligado no site antigo do plano, trocou o DNS para fora da Vercel. CDN desligado e DNS restaurado (registro em `docs/SEGURANCA.md`, DNS correto em `docs/DEPLOY.md`).
- 2026-12-10: kit de contexto atualizado para 1.5.0 (Como conversar, pedido grande em etapas, backup e ponto de volta, lacunas com situação).

- 2026-11-16: robô das taxas corrigido — falhou em 12/11 porque o BLS marcou out/2025 com "-" (CPI virava NaN); agora recua para o último mês comparável (teste novo). Taxas de 12/11 publicadas à mão (IPCA 4,63%, Focus 4,98%, Tesouro IPCA+ 7,45%, T-bill 4,22%) e páginas regeneradas.

- 2026-11-16: revisão de 30 dias (resumo no `CLAUDE.md`, seção 8). `vercel.json`: o www passa a redirecionar também `/` e caminhos com barra final (`/en/`), que antes respondiam 200 — conferir com `curl -sI https://www.calcularrendapassiva.com/` após publicar.

- 2026-11-07: artigos "Como usar a calculadora" (PT e EN) e "Entendendo os resultados" reescritos para a calculadora nova, com exemplos calculados pelo motor (taxas de novembro de 2026); contas antigas erradas corrigidas; passo a passo da página de independência financeira atualizado.
- 2026-11-07: taxa sempre editável na calculadora, com selo de situação (atualizada / pode estar desatualizada / estimativa / sua taxa); datas próprias das estimativas nas páginas geradas.
- 2026-11-07: robô mensal das taxas (GitHub Actions, trava de faixa/salto, sem avisos ao dono, IndexNow); calculadora usa IPCA esperado (Focus).
- 2026-11-07: layout claro no site todo; calculadora nova (4 perguntas, 7 investimentos + personalizado, IR e inflação opcionais, aviso de simulação); resultado e card de compartilhar novos; planilha/afiliados/app movidos para o resultado. Motor em `js/simulador.js` com testes.
- 2026-11-06: `/api/subscribe` protegido contra robôs (origem, campo-isca, limite por IP, tamanho) com 9 testes (`npm test`).
- 2026-11-06: kit de contexto para IA instalado (`AGENTS.md`, `docs/`, `docs/padroes/`, skills).
- Out/2026: home EN focada em "passive income calculator"; afiliados Hotmart recolocados; 34 páginas EN + 10 PT; eventos GA4; IndexNow.

## Pendências

| Prioridade | Item | Depende de |
| --- | --- | --- |
| P2 | Remover da Hostinger o site antigo `calcularrendapassiva.com` (sobra da hospedagem antiga; foi a origem do incidente de 10/12) | Carlos confirmar |
| P2 | 2.4 Pixel do Meta | ID do pixel (Carlos) |
| P2 | Despublicar `calcularrendapassiva.lovable.app` | Carlos |
| P3 | Aviso LGPD no formulário; headers de segurança | nada |
| P1 | A partir de 24/12, conferir que o robô publicou as taxas de dezembro (commit "Taxas: atualização automática de dezembro de 2026"); entre os dias 12 e 27 a execução aparece verde mesmo se uma fonte falhar, então ler o resumo dela | nada |
| P2 | Página de resultado: em 28 dias, 82 pessoas viram o resultado e houve 0 clique em afiliado e 0 e-mail; testar um clique real no evento e rever a página | nada |
| P2 | Pedir indexação no Search Console das 6 páginas novas de poupança (começar por 60 e 800 mil) | Carlos |
| P2 | Por volta de 20/01/2027: medir títulos EN (base: 55 cliques / 12.765 impressões / 0,43%) e páginas de poupança (base: 2 cliques / 3.660 impressões) | nada |
| P3 | Informar as vendas Hotmart de out/nov/dez para fechar a revisão de 60 dias | Carlos |
| P3 | Fase 3: artigos 3.1–3.3 e landing `/app` | nada |

## Próximo passo

Conferir se o robô publicou as taxas de dezembro; depois investigar a página de resultado (dizer **Página de resultado**). Não criar mais páginas até a medição de 20/01/2027.

## Decisões em aberto

- Revisão de 60 dias: escalar, ajustar o ângulo ou manter. Recomendação: ajustar (foco em EN e em ganhar o clique). Falta o Carlos confirmar.
