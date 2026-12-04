# Changelog

## 1.3.0 · 04/12/2026

- **Data comemorativa** (`docs/04`, `docs/11`, skills `criativo-de-anuncio`, `regua-de-criativo`): a arte é da data, a
  estrutura é da marca; anúncio com card de preço tem fundo limpo e a região vai no texto.
- **Pack de ofertas com preço** (`docs/01`, `04`, `10`): a prova são 2 peças (oferta única e combo), só no quadrado.
- **Das provas à campanha** (`docs/04`, `10`): valores conferidos, restante só em quadrado e junto, verticais só com o
  sim e a ordem de subir, campanha nova na mesma estrutura da anterior.
- **Provas pedidas juntas** chegam numa página de aprovação só.
- **Trio de cards fixados é uma obra só** (`docs/04`, `05`, `10`): arte planificada 3240×1440, fatiada ao postar; a
  tarja de máquina de escrever deixa de servir para fixados de campanha.

## 1.2.0 · 03/12/2026

- **A IA gera a arte** (`docs/01`, `04`, `07`, `09`, `12`, skills `direcao-de-arte`, `prompt-de-imagem`,
  `modelar-referencia`): com um gerador acionável na sua assinatura, o pedido termina em arte pronta para aprovar,
  com uma prova conferida na régua antes do lote. Prompt para colar vira o modo manual (você avisa, ou não há
  gerador). Travas mantidas: API paga só com custo dito e o seu sim; logo sempre o arquivo oficial.
- **Erro que virou regra** (`docs/11`): entregar só o prompt deixava a campanha parada esperando alguém gerar.
- **Fundo limpo em camadas** (`docs/07`): como pedir ao gerador a mesma cena sem painéis, texto nem interface.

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
