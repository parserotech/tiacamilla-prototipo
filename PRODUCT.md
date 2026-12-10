# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Pais e mães de crianças pequenas que querem o filho seguro na água. A cena típica é a mãe no celular, à noite ou num intervalo, com pouco tempo e algum medo de afogamento, decidindo se confia na professora e se o curso serve para a idade do filho. Muitas famílias têm piscina em casa ou no condomínio.

Público secundário: famílias de Alphaville que podem preferir aula presencial (o site leva ao WhatsApp).

## Product Purpose

Vender cursos de natação infantil em vídeo da Tia Camilla Natação para os pais praticarem junto com a criança, e dar a quem comprou uma área do aluno para assistir as aulas e acompanhar o progresso. Sucesso: o visitante assiste à aula grátis e compra um curso ou uma assinatura.

O repositório é um protótipo navegável para aprovação do cliente. Compra e área do aluno são simuladas, e nada é cobrado nem salvo.

## Positioning

O Método Tia Camilla, criado pela Camilla Diniz, ensina segurança antes de técnica: seis pilares (Segurança, Adaptação, Autonomia, Sobrevivência aquática, Técnica, Diversão e vínculo), na ordem em que a criança deve aprender. O pai ou a mãe vira o par da criança na água, guiado pela professora em vídeo.

## Operating Context

- Telas: home (venda), página de curso com lista de aulas, checkout, área do aluno ("Meus cursos") e player da aula.
- A primeira aula do curso Segurança é grátis.
- Planos: curso avulso (um pilar), assinatura mensal e assinatura anual (todos os cursos).
- Pagamento por Pix ou cartão (simulado).
- Contato para aula presencial pelo WhatsApp; Instagram @tiacamillanatacao.

## Capabilities and Constraints

- Um único `index.html`, sem build, publicável como site estático na Vercel. Usa um mini-renderizador próprio (`<template id="modelo">` com `<sc-if>`/`<sc-for>`, dados em `renderVals()`).
- A página pede `noindex` enquanto for protótipo.
- Conteúdo inventado para o protótipo, a pedido do Albert, a confirmar com o cliente: preços, faixa etária, duração e número de aulas, nomes de aulas que não existiam e depoimentos de pais. Depoimentos ficam marcados como exemplo no protótipo.

## Brand Commitments

- Nome: Tia Camilla Natação. Assinatura "Tia Camilla" em letra manuscrita.
- Voz: calorosa, honesta sobre risco, sem alarmismo e sem promessa de que vídeo substitui supervisão ou professor. O aviso "Criança na água, só com um adulto atento e ao alcance do braço" é compromisso, não letra miúda.

## Evidence on Hand

- `camilla.webp`: foto real da Camilla Diniz sorrindo.
- Fatos confirmados no texto atual: formada em Educação Física há mais de 25 anos, especialista em natação infantil, mãe de dois, método próprio de sobrevivência aquática, aulas presenciais em Alphaville.
- Não existem: depoimentos reais, vídeos das aulas, fotos de alunos, números de alunos formados. Não inventar números sobre a Camilla nem resultados.

## Product Principles

1. Segurança vem antes de tudo, inclusive antes da venda.
2. A pessoa real (Camilla) é a prova; o site mostra o rosto e o método dela.
3. Responder rápido o que o pai precisa: para que idade serve, quanto tempo dura, o que precisa ter e quanto custa.
4. Deixar experimentar antes de pagar (aula grátis).

## Accessibility & Inclusion

Uso majoritário no celular, com uma mão. Alvos de toque de 44px ou mais, foco visível e contraste AA. Texto em pt-BR simples.
