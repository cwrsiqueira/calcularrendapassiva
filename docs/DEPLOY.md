# Deploy

## Onde roda

| Ambiente | Onde | URL | Como publica |
| --- | --- | --- | --- |
| Produção | Vercel | https://calcularrendapassiva.com | push no `master` → Vercel roda `npm install && npm run build` → publica `dist/` + `api/` |
| DNS | Hostinger (ns1/ns2.dns-parking.com) | — | `@` A `216.198.79.1` e `www` CNAME `12b11c2f4965aaac.vercel-dns-016.com` (Vercel). Sem AAAA. O plano Hostinger ainda tem um site antigo com o mesmo domínio: **não ligar CDN nele**, isso sobrescreve esses registros (incidente de 2026-12-10). |
| Dev | local | `http://localhost:8765` | `npm run build` e `npm run local` (links sem .html como na Vercel; a API não roda assim; para ela, `vercel dev`) |

`www.` redireciona para o domínio sem `www` (`vercel.json`).

## Variáveis de ambiente

Só os **nomes**. Valores ficam na Vercel e no `.env.local` (fora do Git), nunca aqui.

| Nome | Para que serve | Pública? |
| --- | --- | --- |
| `BREVO_API_KEY` | chave da API do Brevo, usada por `api/subscribe.js` | não |
| `BREVO_LIST_ID` | lista PT (padrão 11) | não |
| `BREVO_LIST_ID_EN` | lista EN (padrão 12) | não |

Gravar um valor: painel da Vercel → Project → Settings → Environment Variables. Nunca `CHAVE=valor` na linha de comando.

IDs públicos que ficam no HTML de propósito (não são segredo): GA4 `G-V1JD0D4KM1`, cliente e slots do AdSense, chave IndexNow (`98b4a40f84f382c9360e38a2bf94e1be.txt`).

## Publicar

1. "Pode subir" (build sem erro, `?v=` atualizado se mudou `.js`/`.css`, commit, push no `master`).
2. A Vercel faz o build e publica em alguns minutos.
3. Depois de `npm run paginas` à mão: `node scripts/indexnow.js` e, se houver páginas novas, pedir indexação no Search Console.

## Publicação automática (robô das taxas)

- `.github/workflows/atualizar-taxas.yml`: do dia 12 ao 28, 09h de Brasília, até conseguir atualizar o mês (depois disso as execuções não fazem nada), e à mão em GitHub → Actions → "Atualizar taxas" → Run workflow.
- Faz commit como `github-actions[bot]` no `master` sempre que as buscas passarem na trava (renova as datas de confirmação mesmo sem mudança de valor); a Vercel publica; depois roda o IndexNow.
- Falhou ou travou ⇒ nada publicado e nova tentativa no dia seguinte; só a do dia 28 aparece como falha no GitHub; o resumo fica na própria execução (Actions). Sem issue: a calculadora mostra a data de cada taxa ao visitante.
- O GitHub pode mandar o e-mail padrão de execução agendada que falhou; desligar em GitHub → Settings → Notifications → Actions.
- Usa só o `GITHUB_TOKEN` da própria execução (permissão `contents: write`); nenhum segredo novo.

## Conferir depois de publicar

- [ ] https://calcularrendapassiva.com responde 200
- [ ] Calculadora gera resultado e abre `/results`
- [ ] Formulário de e-mail cadastra (teste com e-mail próprio)
- [ ] Headers de segurança presentes (`curl -I https://calcularrendapassiva.com`)
- [ ] `/.env`, `/.git/config`, `/CLAUDE.md`, `/AGENTS.md`, `/docs/...` respondem 404

## Voltar versão (rollback)

Painel da Vercel → Deployments → escolher o deploy anterior → "Promote to Production". Depois, `git revert` do commit problemático e "Pode subir".

## Rotacionar uma chave

1. Gerar a nova no Brevo (SMTP & API → API Keys).
2. Gravar na Vercel e no `.env.local`.
3. Redeploy.
4. Revogar a antiga no Brevo.
5. Registrar a data em `docs/SEGURANCA.md`.

## Backup e ponto de volta

- Código: GitHub (`cwrsiqueira/calcularrendapassiva`). Contatos: ficam no Brevo (exportar CSV de vez em quando).
- O site não tem banco de dados; o único dado real são os contatos do Brevo (listas 11 PT e 12 EN).
- Fazer um backup agora: Brevo → Contatos → selecionar as listas 11 e 12 → Exportar (CSV). Guardar fora do repositório.
- Restaurar um backup: Brevo → Contatos → Importar contatos → enviar o CSV para a lista original.
- Última restauração testada: nunca.
- Antes de mexer nos contatos (importação, limpeza): exportar agora. Antes de entrega grande: `git tag antes-<assunto>-<AAAA-MM-DD>` e `git push origin <tag>`. Voltar o código: "Promote to Production" do deploy anterior na Vercel (ver "Voltar versão") e depois `git revert` do commit.
