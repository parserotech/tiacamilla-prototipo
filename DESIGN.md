---
name: Tia Camilla Natação
description: Área vigiada. Um posto de guarda-vidas da praia brasileira em que o pai fica ao alcance do braço.
colors:
  mar: "#0b5fa5"
  noite: "#10263d"
  vermelho: "#d62828"
  sol: "#ffc61a"
  ceu: "#e9f6fb"
  ceu-2: "#d6ecf6"
  tinta: "#10263d"
  tinta-2: "#3b5873"
  linha: "#b9d5e5"
  mar-claro: "#d9ebf8"
  noite-claro: "#bccfe0"
  apagado: "#5a7186"
  erro: "#a61b1b"
  placa: "#ffffff"
  parafuso: "#7d93a8"
  sol-hover: "#ffd651"
  vermelho-hover: "#bf1f1f"
  noite-hover: "#1d3d5e"
  opcao-marcada: "#fff7d9"
typography:
  display:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "clamp(64px, 6.3vw, 92px)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "0.005em"
  headline:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "clamp(42px, 6vw, 76px)"
    fontWeight: 900
    lineHeight: 0.92
  title:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "28px"
    fontWeight: 900
    lineHeight: 1
  numeral:
    fontFamily: "Big Shoulders Stencil Display, Big Shoulders Display, sans-serif"
    fontSize: "112px"
    fontWeight: 800
    lineHeight: 1
  body:
    fontFamily: "Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "18px"
    fontWeight: 800
    lineHeight: 1.3
    letterSpacing: "0.05em"
  hand:
    fontFamily: "Caveat, cursive"
    fontSize: "clamp(32px, 3.8vw, 46px)"
    fontWeight: 600
    lineHeight: 1.1
rounded:
  xs: "3px"
  sm: "6px"
  md: "10px"
  lg: "12px"
  xl: "14px"
  full: "50%"
spacing:
  margem: "clamp(20px, 4vw, 40px)"
  secao: "clamp(64px, 9vw, 120px)"
  xs: "6px"
  sm: "10px"
  md: "18px"
  lg: "32px"
  xl: "48px"
components:
  button-sol:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.noite}"
    rounded: "{rounded.lg}"
    padding: "0 24px"
    height: "52px"
  button-sol-grande:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.noite}"
    rounded: "{rounded.lg}"
    padding: "0 30px"
    height: "62px"
  button-sol-hover:
    backgroundColor: "{colors.sol-hover}"
  button-vermelho:
    backgroundColor: "{colors.vermelho}"
    textColor: "#ffffff"
    rounded: "{rounded.lg}"
    padding: "0 24px"
    height: "52px"
  button-vermelho-hover:
    backgroundColor: "{colors.vermelho-hover}"
  button-noite:
    backgroundColor: "{colors.noite}"
    textColor: "#ffffff"
    rounded: "{rounded.lg}"
    padding: "0 24px"
    height: "52px"
  button-contorno:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.noite}"
    rounded: "{rounded.lg}"
    padding: "0 24px"
    height: "52px"
  placa:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.noite}"
    rounded: "{rounded.xl}"
  plaquinha:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.noite}"
    rounded: "{rounded.md}"
    padding: "16px 20px 14px"
  placa-camilla-topo:
    backgroundColor: "{colors.noite}"
    textColor: "#ffffff"
    rounded: "{rounded.md}"
    padding: "10px 14px 8px"
  rota-placa:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.noite}"
    rounded: "{rounded.lg}"
    size: "84px"
  rota-placa-posto-1:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.noite}"
    rounded: "{rounded.lg}"
    size: "84px"
  curso-placa:
    backgroundColor: "{colors.noite}"
    textColor: "{colors.sol}"
    rounded: "{rounded.xl}"
    padding: "10px 14px 8px"
  recomendado:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.noite}"
    rounded: "{rounded.sm}"
    padding: "5px 12px 5px 8px"
  campo:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.noite}"
    rounded: "{rounded.md}"
    height: "54px"
  opcao:
    backgroundColor: "{colors.placa}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.lg}"
    height: "60px"
  opcao-marcada:
    backgroundColor: "{colors.opcao-marcada}"
    rounded: "{rounded.lg}"
---

# Design System: Tia Camilla Natação

## Overview

**Creative North Star: "A Área Vigiada"**

O site é o posto de guarda-vidas da praia brasileira. A bandeira vermelha e amarela diz "aqui tem um adulto olhando", e isso vira a promessa do método: segurança antes de técnica, com o pai ao alcance do braço. Os campos de cor são grandes e chapados (azul de mar, azul-noite, céu claro). As informações vêm em placas esmaltadas aparafusadas, e o percurso do método é uma rota de Posto 1 a 6. A hierarquia vem da escala: numerais de posto gigantes em estêncil, títulos condensados em caixa-alta e corpo humanista legível.

O sistema recusa o padrão da categoria de natação infantil: azul-piscina pastel, ondas, criança de desenho e grade de cards com ícone em círculo. A única nota manuscrita é a assinatura "Tia Camilla" e a citação dela, em Caveat. O contraste com a placa fria é a pessoa real.

A leitura é pensada para uma mãe no celular, com uma mão, à noite. Alvos de toque de 44px ou mais, foco visível em 3px e contraste AA são parte do sistema, não ajuste posterior.

**Key Characteristics:**
- Campos chapados de azul-mar (#0b5fa5) e azul-noite (#10263d), sem gradiente decorativo.
- Vermelho racionado à bandeira, ao botão vermelho de ação e à faixa do rodapé.
- Placas brancas com borda de 3px em azul-noite, cantos de 14px, sombra curta e quatro parafusos.
- Numerais de posto em estêncil (Big Shoulders Stencil Display 800), de 32px a 168px.
- Estado de curso por bandeira: hasteada (liberado) e recolhida (bloqueado).
- Rota única Posto 1 a 6, a mesma na home, na página de curso, no checkout e na área do aluno.

## Colors

Uma paleta de sinalização marítima: dois azuis profundos, vermelho e amarelo de bandeira, e um céu claro como fundo de página.

### Primary
- **Azul de Mar** (#0b5fa5, `--mar`): campo da seção da rota Posto 1 a 6, links, numerais de aula e de posto sobre fundo claro, barra de rolagem, estado "feito" dos segmentos de progresso.
- **Azul-Noite** (#10263d, `--noite`, igual a `--tinta`): texto principal, bordas de placa, botão escuro, seção de planos, rodapé e placa de curso. É a cor que desenha o contorno de tudo que é "peça".

### Secondary
- **Vermelho de Bandeira** (#d62828, `--vermelho`): a metade da bandeira do hero, o botão vermelho, o triângulo da bandeira de estado e a metade esquerda da faixa do rodapé. Racionado: fora desses usos não aparece.
- **Amarelo-Sol** (#ffc61a, `--sol`): botão primário "Assistir a aula grátis", a faixa sob o título do hero, a placa do Posto 1, o selo "Recomendado", a bandeira hasteada, o botão de play e o realce de seleção.

### Neutral
- **Céu** (#e9f6fb, `--ceu`): fundo da página e da barra de topo.
- **Céu 2** (#d6ecf6, `--ceu-2`): faixa de aviso de protótipo.
- **Tinta 2** (#3b5873, `--tinta-2`): texto secundário e legendas sobre claro.
- **Linha** (#b9d5e5, `--linha`): divisórias de lista de aulas e de "Meus cursos".
- **Mar Claro** (#d9ebf8, `--mar-claro`) e **Noite Claro** (#bccfe0, `--noite-claro`): texto de apoio sobre azul-mar e sobre azul-noite.
- **Apagado** (#5a7186, `--apagado`): aula e curso bloqueados.
- **Erro** (#a61b1b, `--erro`): mensagens de erro de formulário.
- **Placa** (#ffffff): superfície de placas, campos e opções.

### Named Rules
**The Red Is Rationed Rule.** O vermelho (#d62828) pertence à bandeira e à ação de compra. Se aparecer num terceiro lugar, o sinal "bandeira" se dilui.

**The Flat Field Rule.** Seções inteiras são uma só cor: céu, mar, noite ou branco. Nada de degradê de fundo. A única diagonal é o corte da bandeira do hero e a faixa de 10px do rodapé (vermelho 50% e amarelo 50%).

**The Dark Focus Rule.** Foco visível é um anel de 3px em azul-noite (offset 3px). Sobre as seções escuras (`.escuro`) vira amarelo-sol, e dentro de placa dentro dessas seções volta a azul-noite.

## Typography

**Display Font:** Big Shoulders Display (com Arial Narrow, sans-serif), pesos 800 e 900, sempre em caixa-alta.
**Numeral Font:** Big Shoulders Stencil Display 800 (com Big Shoulders Display), só para numerais de posto e de aula.
**Body Font:** Atkinson Hyperlegible (com system-ui), pesos 400 e 700.
**Hand Font:** Caveat 600, só para a assinatura da marca, a citação da Camilla e o nome na marca.

**Character:** Cartaz de praia contra legibilidade de saúde. A fonte condensada em caixa-alta fala de longe, como uma placa de posto. A Atkinson, desenhada para baixa visão, faz o texto corrido ser lido por quem está com sono e com a criança no colo. A Caveat é o único toque humano e aparece pouco.

### Hierarchy
- **Display** (900, clamp(44px,12.4vw,64px) no celular, até clamp(64px,6.3vw,92px) no desktop, 1.0, caixa-alta): título do hero, com `max-width` de 11,5 a 13ch.
- **Headline** (900, clamp(42px,6vw,76px), 0.92, caixa-alta): `titulo-1`, título de página. `titulo-2` usa clamp(38px,5.2vw,68px) e 0.94 nas seções.
- **Title** (900 a 800, 24 a 34px, 1 a 1.05, caixa-alta): nomes de posto (30px), de plano (34px), de curso na lista (28px), `titulo-3` (800, 24px, 0.03em).
- **Numeral** (800 estêncil, 32px a 168px): numeral da rota (76px, 112px em 1100px+), numeral de aula (34px), de "Meus cursos" (60px), placa de curso (clamp(84px,13vw,168px)).
- **Body** (400, 18px, 1.55): corpo da página. Introduções a 19px com `max-width` de 54ch; texto de curso a 20px com 36em.
- **Label** (800 Big Shoulders, 12 a 18px, 0.05em a 0.32em, caixa-alta): legenda de ficha, tag do vídeo e subtítulo da marca. Rótulos de placa ("Posto") usam 15px e 0.24em.
- **Hand** (600 Caveat, 26 a 46px): marca (31px), citação (clamp(32px,3.8vw,46px)) e assinatura (30px).

### Named Rules
**The Stencil Is For Numbers Rule.** A fonte estêncil serve só a numerais de posto e de aula. Palavras ficam na Big Shoulders comum.

**The Scale Is The Hierarchy Rule.** Peso e cor não separam níveis; escala separa. Títulos são maiores que tudo por um salto claro, e o corpo fica em 18px.

## Layout

Coluna única no celular, que se divide em duas ou três só quando há espaço. Contêiner de 1200px (`.conteudo`) com margem lateral fluida `--margem` clamp(20px, 4vw, 40px). Seções com `padding-block` fluido `--secao` clamp(64px, 9vw, 120px). Ritmo de espaçamento observado: 6, 10, 12, 18, 22, 32, 44 e 48px, sem escala formal.

Breakpoints usados: 379, 420, 520, 600, 700, 720, 900, 960, 1000 e 1100px. No hero, abaixo de 960px a bandeira é um bloco vermelho recortado na diagonal com um triângulo amarelo no canto; a partir de 960px, o vermelho vira um polígono diagonal atrás do texto e a placa da Camilla fica numa coluna de 360px à direita, pendurada num mastro. A rota Posto 1 a 6 é vertical ao longo de uma linha amarela de 6px até 1100px, e vira seis colunas com a linha na horizontal acima disso. O checkout tem barra de pagamento fixa no celular e resumo fixo ao lado a partir de 900px. O botão primário do hero ocupa a largura toda no celular.

Aviso de protótipo e barra de topo ficam acima do hero. A faixa do rodapé (10px, vermelho e amarelo) fecha o site como uma bandeira.

## Elevation & Depth

Híbrido, com maioria plana. Campos de seção são chapados e não têm sombra. Peças que são "objetos fixados" (placas, botão amarelo, botão vermelho, placa de rota, play) levam a sombra curta única `--sombra`: `0 1px 2px rgb(16 38 61 / .22), 0 12px 26px -14px rgb(16 38 61 / .55)`. A barra de pagamento fixa do celular tem sombra para cima: `0 -10px 24px -16px rgb(16 38 61 / .6)`. Profundidade também vem do contorno de 3px em azul-noite.

### Named Rules
**The One Shadow Rule.** Existe uma sombra de placa. Ela é suave e baixa; sombra dura e deslocada não faz parte deste mundo.

## Shapes

Cantos arredondados de médios a grandes, nunca pílula: botões 12px, placas 14px, plaquinhas 10px, campos 10px, rótulos e chips 6px, placa de rota 12px, segmentos de progresso 3px. Círculo só para o botão de play (50%) e para o marcador de rádio. Contornos são sempre 2px (opção, campo, nav do aluno) ou 3px (placa, botão, quadro de vídeo, placa de rota) em azul-noite ou azul de apoio (#8daec4, #6c89a0 para campos).

A silhueta recorrente é a placa com quatro parafusos nos cantos (círculo de #7d93a8, 14px, a 5px das bordas). A bandeira diagonal (triângulo vermelho sobre fundo amarelo ou branco) é o segundo motivo de forma.

## Components

### Buttons
- **Shape:** 12px de raio, borda de 3px, altura mínima de 52px (62px no `.bt-grande`), texto a 700 e 18px (20px no grande).
- **Primary (`bt-sol`):** fundo amarelo-sol, texto azul-noite, borda azul-noite e sombra de placa. É a ação "Assistir a aula grátis".
- **Vermelho (`bt-vermelho`):** fundo vermelho, texto branco, sem borda visível, para compra.
- **Noite (`bt-noite`)** e **Contorno (`bt-contorno`, `bt-contorno-claro`):** secundários. O contorno claro é para fundos escuros.
- **Link (`bt-link`):** sublinhado de 2px, altura mínima de 44px.
- **Hover / Focus:** hover sobe 2px, active desce 1px, transição 250ms com `cubic-bezier(.16,1,.3,1)`; cada variante clareia ou escurece a cor. Foco visível em 3px (ver Dark Focus Rule).

### A placa esmaltada (componente-assinatura)
Placa branca, borda de 3px em azul-noite, 14px de raio, sombra de placa e **quatro parafusos** nos cantos (gradiente radial `--parafuso`). Serve a plaquinhas de fato (idade, duração, "você junto"), à regra do posto, à ficha da Camilla, ao resumo do checkout, ao plano anual e ao lembrete do player. Variantes: plaquinha (10px de raio, borda de 2px), regra do posto (borda de 4px em azul-mar), plano anual (borda de 4px em amarelo-sol).

### Placa Posto Tia Camilla
Placa com cabeçalho azul-noite ("Posto" em amarelo, 15px, 0.24em; "Tia Camilla" em estêncil 30px), foto de 4:5 e rodapé com nome e legenda. Pendurada num mastro (12px, azul-noite) por duas barras de 39px; no topo do mastro hasteia a bandeira do hero (92 a 120px de largura) com animação de subida e tremulação, só com movimento permitido.

### Bandeira de estado (hasteada e recolhida)
SVG de 26 por 36px (18 por 26px no selo "Recomendado"). **Hasteada** é um pano retangular no topo do mastro, com fundo amarelo-sol (#ffc61a) e triângulo vermelho na diagonal, contorno de 2px, para curso liberado. **Recolhida** é o pano enrolado e caído junto ao mastro, vermelho com cintas, para curso bloqueado; o texto de estado acompanha. O mastro é azul-noite (branco sobre fundo escuro). O selo "Recomendado" usa a bandeira com pano branco.

### A rota Posto 1 a 6
Seis botões-placa (84px no celular, 120px em 1100px+) com numeral estêncil (76 e 112px), sobre uma linha amarela de 6px, na seção azul-mar. O Posto 1 vem em amarelo-sol com selo "comece"; hover sobe a placa 4px e gira -2deg. Na página de curso, a versão mini (46 a 56px, 6 colunas) sobre linha azul de 4px marca o posto atual em amarelo, com escala 1.1. Cada tela mostra o posto atual: placa de curso azul-noite com numeral amarelo, e a lista de aulas com numeral em azul-mar.

### Plano e preço
Plano anual recomendado: placa de borda amarela de 4px com selo "Recomendado" a -22px, nome a 34px, preço a 68px com algarismos tabulares. Planos avulso e mensal são linhas com borda de 2px em #2f4d6b sobre azul-noite.

### Quadro de vídeo
16:9, borda de 3px, 14px de raio, tag azul-noite no canto, duração em branco, play redondo amarelo (64 a 92px). Fechado: barra azul-noite no rodapé do quadro com borda amarela de 3px e botão.

### Campos e opções
Campo: 54px, borda de 2px (#6c89a0), 10px de raio; erro com borda #a61b1b e fundo #fff6f5. Opção de escolha: 60px, borda de 2px (#8daec4), 12px de raio, marcador de rádio de 22px; marcada ganha borda de 3px em azul-noite e fundo #fff7d9.

### Navegação
Topo sobre céu: marca (Caveat 31px, subtítulo Big Shoulders 12px a 0.32em), itens de 17px a 700 e altura de 44px. Página atual: sublinhado de 3px em azul-mar. "Meus cursos" é botão com borda de 2px que, ativo, enche de azul-noite. No celular estreito, "Início" some a 520px e "Cursos" a 379px.

## Do's and Don'ts

### Do:
- **Do** usar o vermelho (#d62828) só na bandeira e na ação de compra; use amarelo-sol (#ffc61a) para a ação principal e para estados "liberado".
- **Do** prender fatos em placas (borda de 3px azul-noite, 14px de raio, quatro parafusos) em vez de cards soltos.
- **Do** carregar o estado do curso com a bandeira hasteada (liberado) ou recolhida (bloqueado) e com texto escrito ao lado.
- **Do** manter a rota Posto 1 a 6 igual em todas as telas e usar numerais estêncil para os postos.
- **Do** escalar para hierarquia: título em Big Shoulders 900 caixa-alta, corpo em Atkinson 18px.
- **Do** manter alvos de toque de 44px ou mais, foco visível em 3px e texto de aviso de segurança sempre legível, nunca em letra miúda.

### Don't:
- **Don't** usar azul-piscina pastel, ondas, ilustração de criança de desenho ou grade de cards com ícone em círculo.
- **Don't** usar estêncil em palavras; ele é para numerais.
- **Don't** espalhar o vermelho em fundos de seção, links ou ícones.
- **Don't** usar sombra dura e deslocada ou degradê de fundo de seção.
- **Don't** usar a Caveat em corpo de texto ou botões.
- **Don't** marcar estado só por cor: bandeira e texto andam juntos.

## Divergências e defeitos não canonizados

- O contrato previa "três plaquinhas presas à cena" e o build as tem (`plaquinhas`), mas as placas de rótulo com texto minúsculo e espaçado ("Posto" a 0.24em, subtítulo da marca a 0.32em) são acabamento de placa, não um padrão para rótulos novos em outras telas.
- O Posto 1 recebe o fundo amarelo e o selo "comece" apenas na rota da home; nas outras telas o destaque é o posto atual.
- A bandeira do selo "Recomendado" tem pano branco, diferente da hasteada amarela, e não representa estado de curso.
