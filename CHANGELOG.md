# Changelog

## 1.1.0 · 01/12/2026

- **Sem emoji em arte nem em site** (`docs/04`, `docs/11`, skill `regua-de-criativo`): emoji no texto de criativo,
  post, carrossel, vídeo, página ou tela reprova sempre. O `conferir-prompt.mjs` passa a barrar emoji dentro do texto
  da arte (entre aspas), com teste.
- **Marca nova: estilo pesquisado e logo tratada sem ninguém pedir** (`docs/02`, `docs/11`, skill
  `entrevista-de-marca`): antes da primeira arte, a IA lê o site e os 12 últimos posts do perfil público; logo em
  baixa definição se vetoriza fiel ao original (ícone por máscara de cor, texto em contorno, conferência lado a lado),
  nunca por vetorizador automático puro sobre JPEG.

## 1.0.0 · 25/11/2026

Primeira versão pública.

- Método completo em `docs/01` a `docs/12`: entrevista de marca, pesquisa do mercado, régua de criativo (4 lentes e
  regras de ouro), direção de arte, copy nos 4 campos, motor de prompt de imagem, carrossel orgânico, modelar
  referência, formatos e entrega, erros que viraram regra e como conectar em qualquer estrutura.
- 8 skills universais em `skills/`.
- Ferramentas sem IA: `conferir-prompt.mjs` (barra erros mecânicos de prompt) e `logo.py` (versão branca da logo
  oficial e composição sem chapa).
- 3 exemplos de ponta a ponta (hamburgueria, clínica odontológica, loja de roupa).
