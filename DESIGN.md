---
name: Kanon Kairos
description: Identidade visual do Kanon Kairos, registrada a partir do manual web (manual-web/index.html).
colors:
  violeta: "#7C3AED"
  azul: "#3B5BFF"
  obsidiana: "#14151A"
  areia: "#F2F1EC"
  carbono: "#18181B"
  branco: "#FFFFFF"
  ciano: "#007A7A"
  champanhe: "#E9D8B4"
  gelo: "#DCE3EA"
  grafite: "#3A3B42"
  linha: "#D5D3CB"
  linha-escura: "#2A2B33"
  texto-suave: "#55565E"
  texto-escuro-suave: "#A6A7B0"
typography:
  display:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "clamp(3rem, 7.4vw, 6rem)"
    fontWeight: 700
    lineHeight: 0.98
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "clamp(2.5rem, 6.2vw, 5.25rem)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "clamp(19px, 1.5vw, 22px)"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  marca-h1:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "44px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  marca-h2:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "27px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  marca-h3:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 600
    lineHeight: 1.35
  lede:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "clamp(17px, 1.35vw, 20px)"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "\"cv11\", \"ss01\""
  texto-sm:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.4
  label:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "0.12em"
  legenda:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  none: "0px"
  foco: "2px"
  modulo: "5px"
  nucleo: "50%"
spacing:
  junta: "12px"
  sm: "20px"
  md: "28px"
  lg: "56px"
  gutter: "clamp(20px, 4vw, 56px)"
  secao: "clamp(64px, 9vw, 120px)"
  trilho: "232px"
components:
  corrente:
    textColor: "{colors.grafite}"
    typography: "{typography.label}"
    padding: "0 0 20px"
  corrente-escura:
    textColor: "{colors.texto-escuro-suave}"
    typography: "{typography.label}"
  placa:
    backgroundColor: "{colors.branco}"
    rounded: "{rounded.none}"
  placa-escura:
    backgroundColor: "{colors.obsidiana}"
    textColor: "{colors.branco}"
    rounded: "{rounded.none}"
    padding: "clamp(28px, 4vw, 56px)"
  amostra:
    rounded: "{rounded.none}"
    padding: "20px 18px 18px"
    height: "clamp(280px, 30vw, 400px)"
  trilho-item:
    textColor: "{colors.texto-suave}"
    padding: "7px 8px 7px 0"
  trilho-item-ativo:
    textColor: "{colors.carbono}"
  aviso:
    backgroundColor: "{colors.carbono}"
    textColor: "{colors.branco}"
    rounded: "{rounded.none}"
    padding: "12px 16px"
  selo-nao:
    backgroundColor: "{colors.carbono}"
    textColor: "{colors.branco}"
    rounded: "{rounded.none}"
    padding: "5px 8px"
---

# Design System: Kanon Kairos

## Overview

**Creative North Star: "A régua e o momento"**

O sistema é um documento impresso que virou página web. O chão é Areia, as divisões são fios finos de 1px, os títulos de seção são enormes e em caixa alta, e o cabeçalho corrente em versalete espaçado vem direto das páginas do manual impresso: ele abre a capa e se repete acima de cada seção. Placas Obsidiana (capa, rodapé, assinaturas em negativo) são os únicos blocos escuros e servem para mostrar o símbolo em seu fundo nativo.

Toda a estrutura deriva do K de sete módulos. As seções são numeradas de 0 a 6 porque esses são os números dos módulos, e o K pequeno do trilho lateral acende o módulo da seção em leitura. A cor viva mora em um lugar só: o núcleo. Violeta (ou Azul elétrico) não aparece em fundo, link, botão ou destaque de interface. O resto da paleta é neutro quente, com um único tom de apoio, o Ciano Escuro, reservado a destaque e dados (cotas, arestas do grafo, a fatia de 10%).

A densidade é de manual técnico: tabelas de medidas, especificações em números tabulares, amostras de cor grandes e verticais. Não há cartões com sombra, cantos arredondados nem gradiente.

**Key Characteristics:**
- Chão Areia, fios de 1px em Linha ou Carbono, nada de sombra em superfícies.
- Títulos de seção em Plus Jakarta Sans Bold, caixa alta, tracking −2% e espaço entre palavras +0,06em.
- Cabeçalho corrente em Inter Medium 13px, caixa alta, tracking 0,12em, acima de cada abertura de seção.
- Numeração 0–6 das seções = módulos do K; o K do trilho acende o módulo ativo.
- Cor viva só no núcleo; Ciano Escuro só como destaque gráfico. Cantos retos em tudo que não é o símbolo.

## Colors

Neutros quentes e escuros carregam a página; a cor viva pertence ao núcleo do símbolo, e um ciano escuro e sóbrio faz todo o destaque.

### Primary
- **Violeta Kairos** (violeta): cor do núcleo, padrão. Aparece no círculo central do K, na amostra do núcleo e no marcador redondo do botão que troca o núcleo. Em nenhum outro lugar.
- **Azul elétrico** (azul): alternativa do núcleo, com o mesmo isolamento do Violeta. Troca-se o núcleo inteiro, nunca se mistura os dois.

### Secondary
- **Ciano Escuro** (ciano; RGB 0, 122, 122; CMYK 100, 0, 0, 52; papel "Apoio · dados"): o único destaque da paleta, os 10% da proporção 70/20/10. No manual: linhas de cota da folha de construção, arestas do grafo e a fatia de destaque da barra de proporção. Branco sobre Ciano dá 5,2:1 e Carbono sobre Ciano 3,4:1, então texto por cima é sempre Branco; Ciano sobre Areia dá 4,6:1, só em títulos e números de destaque e nunca serve para texto corrido.

### Neutral
- **Obsidiana** (obsidiana): fundo escuro da capa, do rodapé e das placas em negativo; módulos brancos por cima.
- **Areia** (areia): chão da página e fundo claro do símbolo.
- **Preto Carbono** (carbono): texto principal, módulos no claro, fio forte que abre cada seção e cabeça de tabela.
- **Branco** (branco): módulos no escuro e fundo das placas de demonstração (anatomia, construção, assinaturas).
- **Champanhe** (champanhe): superfície de apoio; preenche a linha ativa da lista de módulos e a seleção de texto.
- **Cinza Gelo** (gelo): superfície de apoio e divisórias em aplicações.
- **Grafite** (grafite): texto neutro e cabeçalho corrente no claro.
- **Linha** (linha) e **Linha escura** (linha-escura): fios de 1px no claro e no escuro.
- **Texto suave** (texto-suave) e **Texto escuro suave** (texto-escuro-suave): texto secundário, legendas e notas no claro e no escuro.

### Named Rules
**The Núcleo Rule.** Violeta e Azul elétrico pertencem ao núcleo e a mais nada: nem fundo, nem link, nem estado de interface.

**The Ciano Como Destaque Rule.** Ciano Escuro entra como preenchimento, traço gráfico ou dado; texto sobre ele sempre Branco (5,2:1), nunca Carbono (3,4:1); Ciano como texto sobre fundo claro só em títulos e números de destaque (4,6:1 na Areia), nunca em texto corrido.

**The 70 / 20 / 10 Rule.** Em uma peça, cerca de 70% superfícies (Areia, Champanhe, Gelo), 20% estrutura (Grafite, Carbono) e 10% destaque (Ciano Escuro).

## Typography

**Display Font:** Plus Jakarta Sans (com system-ui, sans-serif)
**Body Font:** Inter (com system-ui, sans-serif), com `cv11` e `ss01` ativos
**Label Font:** Inter Medium em caixa alta espaçada

**Character:** Plus Jakarta Sans tem o desenho geométrico que conversa com os módulos retos do K; usada pesada e apertada, ela vira estrutura. Inter fica neutra e legível em texto corrido, tabelas e especificações.

### Hierarchy
- **Display** (700, clamp 3–6rem, 0,98): só o título da capa; a segunda linha em SemiBold 600 e Texto escuro suave.
- **Headline** (700, clamp 2,5–5,25rem, 0,95, caixa alta, `word-spacing: .06em`): título de cada seção, ao lado do K pequeno, logo abaixo do cabeçalho corrente. O tracking menos apertado e o espaço extra entre palavras mantêm títulos de duas palavras ("Regras de uso") legíveis em caixa alta.
- **Title** (600, clamp 19–22px, 1,3): subtítulos dentro das seções.
- **Subseção** (Plus Jakarta 600, 14px, caixa alta, tracking 0,02em): rótulos de bloco como "Núcleo", "Apoio", "Escala".
- **Lede** (Inter 400, clamp 17–20px, 1,5, até 60ch): parágrafo de abertura de cada seção.
- **Body** (Inter 400, 16px, 1,5, até 66ch): texto corrido.
- **Label** (Inter 500, 13px, tracking 0,12em, caixa alta): cabeçalho corrente da capa e de cada seção.
- **Legenda** (Inter 500, 12–13px, 1,4): notas, figcaptions, especificações.

A escala de aplicação da marca (marca-h1 44px, marca-h2 27px, marca-h3 19px, corpo 16px, legenda 12px) é a que vale para peças fora do manual; os tamanhos de display e headline acima são deste documento.

### Named Rules
**The Números Tabulares Rule.** Toda medida, HEX, RGB e número de módulo usa `font-variant-numeric: tabular-nums`.

**The Duas Famílias Rule.** Plus Jakarta Sans para títulos, Inter para o resto. Nenhuma terceira família.

## Layout

Coluna de leitura com trilho. No desktop, um trilho fixo de 232px à esquerda (K pequeno, sumário numerado 0–6, rodapé com a troca de núcleo) separado do conteúdo por um fio de 1px; o conteúdo ocupa o resto. A margem lateral é `clamp(20px, 4vw, 56px)` e cada seção começa com `clamp(64px, 9vw, 120px)` de espaço acima.

Cada seção abre com o mesmo bloco: cabeçalho corrente (número e nome da seção à esquerda, "Kanon Kairos · Manual de identidade" à direita) com fio Linha embaixo e 20px de respiro, depois o K pequeno com o módulo da seção aceso e o título enorme alinhado pela base. Depois vem o lede e então grades de duas colunas divididas por fio vertical, tabelas ou grades de placas com junta de 12px.

Abaixo de 1100px o trilho some e vira um sumário em grade no topo do conteúdo; grades de duas colunas viram uma. Abaixo de 720px as amostras de cor ficam em duas colunas, assinaturas empilham e o segundo item do cabeçalho corrente some. Abaixo de 460px versões e usos indevidos ficam em uma coluna.

### Named Rules
**The Módulo Numera a Seção Rule.** Seções de um documento da marca são numeradas pelos módulos do K (0 a 6), e o K de navegação acende o módulo correspondente.

## Elevation & Depth

Plano. A profundidade vem de troca de chão (Areia, Branco, Obsidiana) e de fios de 1px, não de sombra. Placas brancas sobre Areia com contorno Linha são o único "levantamento" das superfícies.

### Shadow Vocabulary
- **Aviso flutuante** (`box-shadow: 0 8px 24px -8px rgba(20,21,26,.45)`): só o toast de "HEX copiado", que flutua sobre a página.
- **Botão da chave** (`box-shadow: 0 1px 2px rgba(20,21,26,.3)`): a bolinha do interruptor "Ver como grafo".

### Named Rules
**The Chão Plano Rule.** Superfícies e o símbolo não têm sombra. Sombra só em elemento que flutua de fato sobre o conteúdo.

## Shapes

Cantos retos (0px) em placas, amostras, tabelas, selos e aviso. O arredondado pertence ao símbolo: raio 5 nos cantos da haste e o círculo do núcleo. Na interface, só três exceções funcionais: o anel de foco (2px), a pista do interruptor (pílula de 9px) e o marcador redondo do núcleo, que é o próprio núcleo em miniatura. Fios de 1px fazem todo o trabalho de borda.

## Components

### Cabeçalho corrente
Faixa em Inter Medium 13px, caixa alta, tracking 0,12em, Grafite, com dois itens nas pontas e fio de 1px embaixo (Linha no claro, Linha escura no escuro). Aparece no topo da capa e acima de cada abertura de seção, onde o item da esquerda traz o número do módulo e o nome da seção. No rodapé o fio passa para cima. Abaixo de 720px o item da direita some.

### Abertura de seção
Cabeçalho corrente acima, K de 38px (30px no mobile) com o módulo da seção aceso e os demais a 20% de opacidade, e o título Headline alinhado pela base.

### Trilho (navegação)
- **Estilo:** itens em Inter 500 14px, Texto suave, número em Plus Jakarta 600 12px numa coluna de 22px.
- **Hover:** texto passa a Carbono, transição de cor .2s.
- **Ativo:** `aria-current`, Carbono e peso 600; o K do topo acende o módulo da seção visível (opacidade .35s).
- **Mobile:** vira sumário em grade, fio Carbono em cima e fio Linha sob cada item.

### Amostra de cor
Botão de altura grande (clamp 280–400px) preenchido com a cor, sem cantos, contorno quase invisível. Nome em Plus Jakarta Bold caixa alta, papel em Plus Jakarta 600 11px espaçado, lista HEX/RGB/CMYK/Pantone em números tabulares na base. "Copiar" aparece no canto ao passar o mouse ou focar; o clique copia o HEX e dispara o aviso. Texto Branco nas cores escuras, Carbono nas claras.

### Placas
- **Placa clara:** fundo Branco, contorno Linha, cantos retos; abriga o símbolo, a folha de construção e as assinaturas.
- **Placa escura:** fundo Obsidiana, contorno da mesma cor, texto Branco e legenda em Texto escuro suave.
- **Padding interno:** clamp 28–56px nas assinaturas, clamp 12–28px na folha de construção.

### Lista de módulos
Linhas separadas por fio Linha, número em Plus Jakarta 700 22px. Ao passar o mouse ou focar, um preenchimento Champanhe cresce da esquerda até cobrir a linha (.3s) e o módulo correspondente acende no K ao lado.

### Tabela
Inter 14px, fios Linha entre linhas, cabeçalho em Plus Jakarta 600 12px caixa alta (tracking 0,06em) sobre fio Carbono. Medidas em números tabulares, sem quebra. Na tabela de contraste, o selo "Passa" é contornado na cor do texto e o selo "Não usar como texto" é Carbono cheio com texto Branco.

### Aviso
Toast centrado na base, fundo Carbono, texto Branco Inter 500 14px, cantos retos; entra subindo 16px com opacidade.

### Interruptor
Pista de 30 × 18px em Linha que passa a Carbono quando ligado; bolinha Branca desliza 12px. Rótulo em Inter 500 13px.

### Uso indevido
Placa branca 4:3 com o símbolo aplicado errado e um marcador redondo Carbono de 26px com X Branco no canto; legenda com título em Plus Jakarta 600 15px e explicação em Texto suave.

### Motion
Uma curva só: `cubic-bezier(.16,1,.3,1)`. Na capa, os módulos assentam vindo de fora (1,1s, atrasos escalonados do centro para as pontas) e o núcleo aparece por último só em opacidade (0,9s, atraso 0,4s), sem escala. Tudo protegido por `prefers-reduced-motion`.

## Do's and Don'ts

### Do:
- **Do** manter o Violeta (ou o Azul elétrico) só no núcleo do símbolo e nos lugares que representam o núcleo.
- **Do** usar o Ciano Escuro como único destaque (cotas, arestas, dados, a fatia de 10%), com texto Branco por cima.
- **Do** separar conteúdo com fios de 1px (Linha no claro, Linha escura no escuro, Carbono para cabeça de tabela, escala e grade de mínimos).
- **Do** repetir o cabeçalho corrente acima de cada abertura de seção.
- **Do** numerar seções de documentos da marca de 0 a 6 pelos módulos do K.
- **Do** mostrar cor como amostra grande e vertical, com HEX, RGB e CMYK em números tabulares.
- **Do** manter cantos retos em placas, amostras e selos.
- **Do** respeitar os mínimos: assinatura horizontal 130px, vertical 105px, símbolo 32px, favicon 16px.

### Don't:
- **Don't** usar Violeta ou Azul elétrico como fundo, link, botão ou destaque de interface.
- **Don't** usar Ciano Escuro como cor de texto corrido sobre Areia (4,6:1, só em títulos e números de destaque) nem colocá-lo no núcleo.
- **Don't** colocar sombra, brilho, gradiente ou contorno nos módulos do símbolo.
- **Don't** pôr sombra em placas e amostras; sombra só no que flutua (o aviso).
- **Don't** tirar o respiro do núcleo, distorcer, espelhar ou reordenar os módulos.
- **Don't** misturar com a identidade antiga "Rota B" (petróleo, Bricolage Grotesque, K de linha e ponto).
- **Don't** adicionar uma terceira família tipográfica.
