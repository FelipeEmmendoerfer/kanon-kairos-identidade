# Kanon Kairos · Manual de identidade visual

Manual web da identidade visual do Kanon Kairos: conceito, anatomia do símbolo K, construção, cores, tipografia, assinaturas, aplicações e regras de uso.

**Ver o manual:** https://felipeemmendoerfer.github.io/kanon-kairos-identidade/

## Estrutura

- `manual-web/index.html`: a página, em HTML e CSS sem dependências.
- `manual-web/fonts/`: Plus Jakarta Sans e Inter (SIL Open Font License), hospedadas junto com a página.
- `manual-web/aplicacoes/`: simulações de aplicação geradas por IA. Não são peças produzidas.
- `DESIGN.md`: tokens de cor, tipografia e espaçamento usados no manual.

## Ver localmente

Abra `manual-web/index.html` no navegador, ou sirva a pasta:

```
npx http-server manual-web -p 4317
```

## Publicação

Cada push na branch `main` publica a pasta `manual-web` no GitHub Pages pelo workflow em `.github/workflows/pages.yml`.
