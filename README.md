# Tia Camilla Natação: protótipo

Site de cursos de natação em vídeo, com compra e área do aluno simuladas. Nada é cobrado nem salvo: ao recarregar a página, tudo volta ao início, menos o idioma escolhido.

Um único `index.html`, sem build. Abra no navegador ou publique na Vercel como site estático.

- Telas: dentro de `<template id="modelo">`.
- Textos: em `TEXTOS`, um bloco por idioma (`pt-BR`, `pt-PT`, `en`, `es`). Todo texto novo entra nos quatro.
- Cores e ícones dos cursos: `MODS`. Nomes, descrições, planos e preços ficam em `TEXTOS`; cada idioma tem a sua moeda, então um preço novo precisa mudar nos quatro blocos.
- Formas de pagar: `METODOS`. O Pix só aparece em português do Brasil; nos outros idiomas só há cartão.
- Idioma: escolhido no topo da página ou pelo endereço (`?lang=en`, `?lang=es`, `?lang=pt-PT`). Sem escolha, segue o idioma do navegador.
- Fontes: Figtree e Caveat, carregadas do Google Fonts.
- A página pede para não aparecer no Google (`noindex`). Remover no site final.

## Visual

O `index.html` usa o layout do protótipo original (commit `df5a876`), que a Camilla preferiu ao redesenho "Área vigiada". O redesenho continua no histórico e em `bandeira-guarda-vidas.html` (só em português do Brasil).

## Conteúdo a confirmar com o cliente

Os preços foram inventados para o protótipo: no Brasil, R$ 97, R$ 49,90/mês e R$ 397/ano; em Portugal, 19 €, 9,90 €/mês e 79 €/ano; em inglês e espanhol, US$ 19, US$ 9,90/mês e US$ 79/ano. Os nomes das aulas também são exemplos.

## Documentos de design

Descrevem o redesenho "Área vigiada" (assim como `assets/fonts/`), e não o layout publicado hoje.

- `PRODUCT.md`: para quem é o site, o que ele vende e o que não se pode inventar.
- `DESIGN.md` e `.impeccable/design.json`: cores, fontes, componentes e regras do visual "Área vigiada".
- `.impeccable/surfaces/index-html.md`: a direção visual escolhida e o que a primeira tela precisa mostrar.

O `.vercelignore` tira esses arquivos do deploy.

## Skills de UX e UI

Antes de usar estas skills, atualize o `DESIGN.md` para o layout atual: hoje ele descreve o "Área vigiada", e uma crítica ou polimento puxaria o site de volta para aquele visual.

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
