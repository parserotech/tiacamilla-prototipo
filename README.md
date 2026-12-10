# Tia Camilla Natação: protótipo

Site de cursos de natação em vídeo, com compra e área do aluno simuladas. Nada é cobrado nem salvo: ao recarregar a página, tudo volta ao início.

Um único `index.html`, sem build. Abra no navegador ou publique na Vercel como site estático.

- Textos e telas: dentro de `<template id="modelo">`.
- Cursos, aulas e planos: `MODS` e `planos`, em `renderVals()`.
- Fontes: em `assets/fonts/`, servidas pelo próprio site.
- A página pede para não aparecer no Google (`noindex`). Remover no site final.

## Duas versões de cor

`index.html` é o site publicado, com as cores da marca: azul-marinho, petróleo, azul-água e âmbar. `bandeira-guarda-vidas.html` é o mesmo site com a bandeira vermelha e amarela de guarda-vidas, guardado como alternativa; ele usa o `favicon-bandeira.svg`.

## Conteúdo a confirmar com o cliente

Preços (R$ 97, R$ 49,90/mês e R$ 397/ano), faixa de idade (6 meses a 7 anos), duração das aulas (8 a 12 minutos) e os três depoimentos foram inventados para o protótipo. Os depoimentos levam a etiqueta "depoimento de exemplo" e precisam virar depoimentos reais, com autorização das famílias, antes de o site ir ao ar.

## Documentos de design

- `PRODUCT.md`: para quem é o site, o que ele vende e o que não se pode inventar.
- `DESIGN.md` e `.impeccable/design.json`: cores, fontes, componentes e regras do visual "Área vigiada".
- `.impeccable/surfaces/index-html.md`: a direção visual escolhida e o que a primeira tela precisa mostrar.

O `.vercelignore` tira esses arquivos do deploy.

## Skills de UX e UI

O visual foi feito com duas skills do Claude Code. Instale as duas antes de mexer no design, porque a crítica, a auditoria e o polimento leem o `PRODUCT.md` e o `DESIGN.md` deste repositório.

| Skill | Uso | Origem |
| --- | --- | --- |
| `impeccable` | crítica com nota, auditoria, polimento, redesenho e documentação do design | `pbakaus/impeccable` 4.10, commit `b49177d` |
| `web-design-guidelines` | revisão do código pelas Web Interface Guidelines | `vercel-labs/agent-skills`, commit `5a37a63` |

Copie as duas do repositório `dazarte/parsero-site`, onde está a cópia revisada, em vez de instalar pela rede:

```sh
git clone --depth 1 https://github.com/dazarte/parsero-site.git /tmp/parsero-site
mkdir -p .claude/skills
cp -R /tmp/parsero-site/.claude/skills/impeccable /tmp/parsero-site/.claude/skills/web-design-guidelines .claude/skills/
rm -rf /tmp/parsero-site
```

O `dazarte/parsero-site` é privado; peça acesso a quem administra a organização.

Abra o Claude Code na raiz deste repositório e use, por exemplo:

- `/impeccable critique index.html`: nota por heurística e problemas por prioridade.
- `/impeccable audit index.html`: acessibilidade, desempenho e responsividade.
- `/impeccable polish index.html`: última passada antes de mostrar ao cliente.
- `/web-design-guidelines index.html`: checagem pelas Web Interface Guidelines.

A telemetria da Impeccable está desligada em `.impeccable/config.json`. Na primeira execução, o script `impeccable` baixa um binário próprio; não precisa de Node.
