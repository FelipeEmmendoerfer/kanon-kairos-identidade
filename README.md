# Kanon Kairos · Manual de identidade visual

![Símbolo K do Kanon Kairos com núcleo violeta sobre fundo escuro](manual-web/previa.png)

Manual web da identidade visual do Kanon Kairos, ferramenta de diagnóstico de inovação para micro, pequenas e médias empresas baseada na família ABNT NBR ISO 56000. Projeto do Programa INOV@ÇÃO UFLA (Universidade Federal de Lavras, DAE e DCC).

**Ver o manual:** https://felipeemmendoerfer.github.io/kanon-kairos-identidade/

## O que tem no manual

| Seção | Conteúdo |
|---|---|
| 0 · Conceito | O que significam Kanon (a norma) e Kairos (o momento certo) |
| 1 · Anatomia | Os sete módulos do K e a etapa do diagnóstico que cada um representa, com a leitura do símbolo como grafo |
| 2 · Construção | Folha de construção com medidas, vãos, respiro e área de proteção |
| 3 · Cores | Núcleo, base e apoio, com HEX, RGB e CMYK (Pantone sugerido para as cores do núcleo), proporção de uso e tabela de contraste WCAG |
| 4 · Tipografia | Plus Jakarta Sans para títulos, Inter para texto, e a escala de tamanhos |
| 5 · Assinaturas e aplicações | Assinaturas principal, em linha e vertical, versões de cor e simulações de fachada, vestuário, papelaria e embalagens |
| 6 · Regras de uso | Tamanhos mínimos e o que não fazer com o símbolo |

Partes interativas:

- O K da capa se monta peça por peça na ordem do diagnóstico, do sintoma ao rediagnóstico, quando a pessoa clica nele.
- As versões de cor estão em slides, que dá para passar pelas setas, pelo teclado ou arrastando no celular.
- Na anatomia, passar o mouse sobre cada módulo acende a peça no símbolo, e um botão mostra o K como grafo.
- Clicar em uma amostra de cor copia o HEX.

Quem ativou "reduzir movimento" no sistema vê o manual sem animações.

## Paleta

| Papel | Cor | HEX |
|---|---|---|
| Núcleo | Violeta Kairos | `#7C3AED` |
| Núcleo (alternativa) | Azul Elétrico | `#3B5BFF` |
| Base | Obsidiana | `#14151A` |
| Base | Branco | `#FFFFFF` |
| Base | Areia | `#F2F1EC` |
| Base | Preto Carbono | `#18181B` |
| Apoio | Ciano Escuro | `#007A7A` |
| Apoio | Champanhe | `#E9D8B4` |
| Apoio | Cinza Gelo | `#DCE3EA` |
| Apoio | Grafite | `#3A3B42` |

Os valores completos estão na seção Cores do manual e em `DESIGN.md`.

## Estrutura

```
manual-web/
  index.html        a página inteira, em HTML, CSS e um pouco de JavaScript, sem dependências
  favicon.svg       ícone da aba, com a geometria oficial do K
  previa.png        imagem de prévia para links compartilhados (1200 × 630)
  fonts/            Plus Jakarta Sans e Inter, hospedadas junto com a página
  aplicacoes/       simulações de aplicação geradas por IA
DESIGN.md           tokens de cor, tipografia e espaçamento do manual
.github/workflows/  publicação automática no GitHub Pages
```

## Sobre as simulações

As imagens em `manual-web/aplicacoes/` foram geradas por IA para mostrar a marca em uso. Elas não são peças produzidas, e o letreiro foi desenhado pelo gerador, não composto em Plus Jakarta Sans. Cada legenda no manual diz o que precisa ser corrigido na produção.

Para trocar uma simulação por uma foto real, substitua o arquivo mantendo o mesmo nome (`fachada.jpg`, `vestuario.jpg`, `papelaria.jpg` ou `embalagens.jpg`) e tire o selo "Simulação · IA" daquela peça no `index.html`. Para ficar nítida, a fachada precisa de uns 1600 px de largura; as outras, de uns 1200 px.

## Ver localmente

Abra `manual-web/index.html` no navegador, ou sirva a pasta:

```
npx http-server manual-web -p 4317
```

## Publicação

Cada push na branch `main` publica a pasta `manual-web` no GitHub Pages pelo workflow `.github/workflows/pages.yml`. O site atualiza em menos de um minuto.

## Fontes

Plus Jakarta Sans e Inter são distribuídas sob a SIL Open Font License 1.1.
