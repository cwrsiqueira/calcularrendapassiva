---
name: pode-subir
description: Publica as alterações do site Calculadora Renda Passiva — build, atualização do CLAUDE.md, commit e push para master (a Vercel faz o deploy). Use quando o usuário disser "Pode subir", "sobe aí", "pode commitar" ou pedir para publicar/subir as mudanças.
---

# Pode subir

Sequência obrigatória para publicar o site. Só executar com autorização explícita do usuário
("Pode subir" ou variação clara) — nunca fazer commit/push por conta própria.

Branch única: `master`. A Vercel faz o deploy automaticamente a cada push
(`buildCommand: npm install && npm run build`, saída em `dist/`).

## 1. Conferir o que vai subir

- `git fetch` e `git status -sb`. Se estiver **atrás** do remoto (o robô mensal das taxas faz commits
  sozinho em `scripts/taxas.json`, `artigos/`, `en/` e `sitemap.xml`): `git pull --rebase` antes de seguir.
  Conflito ⇒ parar e mostrar ao usuário.
- `git status --short` e `git diff --stat`
- Arquivos não rastreados que não fazem parte da mudança (ex.: PDFs em `docs/`) **não** entram
  no commit — listar para o usuário no final.
- Nunca commitar `.env*`, `dist/`, `node_modules/`.

## 2. Build — portão de qualidade

- `npm test` e `npm run build` — **abortar tudo se algum falhar** e mostrar o erro ao usuário.
- Checar sintaxe dos JS alterados: `node -e "new Function(require('fs').readFileSync('<arquivo>','utf8'))"`.

Se algo falhar, **não** faça commit. Antes de responder, descubra se a falha veio da mudança atual ou já
existia: se os arquivos apontados não estão no diff (`git diff --name-only` e arquivos novos), o problema
já existia. Não use `git stash` para isso.

- **Veio da mudança atual:** corrija, rode de novo e siga.
- **Já existia:** explique em linguagem simples (o que é a verificação, quais arquivos, que não foi a
  mudança de agora e se afeta ou não o funcionamento) e pergunte: "Posso corrigir esses problemas antigos
  agora, antes de publicar? Responda **sim** ou **não**."
  - **sim:** corrija com a menor mudança possível, sem alterar o comportamento, rode tudo de novo e siga
    (mencione a correção na mensagem de commit).
  - **não:** não publique. Se a mudança atual for só de documentação, pergunte se a pessoa quer publicar
    mesmo assim, avisando que as verificações continuam falhando. Registre a pendência em
    `docs/STATUS_PROJETO.md`.

## 3. Cache dos assets

O `vercel.json` serve `.js`/`.css` com `max-age=31536000, immutable`. Se algum arquivo em
`css/` ou `js/` mudou, atualizar o `?v=AAAAMMDD` das referências a ele em todos os HTML
(ex.: `/css/style.css?v=20261007`), senão visitantes recorrentes ficam com a versão antiga.
Arquivos novos não precisam disso.

## 4. Atualizar o CLAUDE.md

Se a mudança concluiu uma etapa do checklist ou alterou uma decisão/regra, atualizar o
`CLAUDE.md` (fonte de verdade do projeto) antes do commit.

## 5. Backup e ponto de volta

O site não tem banco; o único dado real são os contatos no Brevo. Se a mudança mexe nos contatos
(importação, limpeza, troca de lista) ou é uma entrega grande:

- Contatos do Brevo: confirme que há exportação CSV feita agora (veja `docs/DEPLOY.md`). Sem ela: pare,
  explique em uma frase e pergunte como a pessoa quer fazer.
- Entrega grande (várias páginas, template, cálculo, `vercel.json`): crie a marcação de volta
  `git tag antes-<assunto>-<AAAA-MM-DD>` e envie com o push (`git push origin <tag>`).
- Diga à pessoa, em uma linha, como voltar se der errado (ver "Voltar versão" em `docs/DEPLOY.md`).

## 6. Commit e push

- `git add` só dos arquivos da mudança (por caminho, não `git add -A`).
- Mensagem no padrão do repositório: prefixo curto (`Fix:`, `Docs:`, `Fase N:`…) + resumo
  em português.
- `git push origin master`

## 7. Relatório final (até 5 linhas)

- Hash do commit, testes, arquivos deixados de fora e que a Vercel vai publicar em alguns minutos.
- **Teste isto na tela:** 2 a 4 passos para a pessoa conferir o que mudou. Funcionalidade nova:
  acrescente esse roteiro em "Como testar na tela" do `docs/TESTES.md`.
