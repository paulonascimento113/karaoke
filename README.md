# Karaoke

Lista de músicas de karaokê com busca instantânea, feita para rodar na Vercel.

**Site:** https://karaoke-psi-seven.vercel.app/

![QR code do site](karaoke-qrcode.svg)

## O que tem aqui

- `index.html` — a página do site (HTML, CSS e JavaScript puros, sem build)
- `musicas.json` — as 12.997 músicas extraídas do PDF da lista, no formato
  `[cantor, código, música, início da letra]`
- `karaoke-qrcode.svg` — QR code apontando para o site

## Busca

A busca procura em qualquer campo da linha — cantor, código, música ou início
da letra — ignorando acentos e maiúsculas. Dá para combinar palavras
(ex.: `abba dancing` ou `sao paulo tem dias`). Toque no código amarelo para
copiá-lo.

## Deploy na Vercel

O site é estático e não precisa de configuração: basta importar este
repositório na Vercel (framework preset **Other**) que o `index.html` da raiz
é servido automaticamente. Cada push na branch `main` gera um novo deploy.
