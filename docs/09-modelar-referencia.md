# 09 · Modelar uma referência: o estilo pode, o conteúdo nunca

> "Faz igual a esse anúncio para a minha marca." Este é o ofício: decompor a peça elemento por elemento e
> reescrever o prompt com a sua identidade e o seu texto, mantendo a estrutura e a força visual.

## A linha que não se cruza

| Pode modelar (até idêntico, se pedido) | Nunca se copia |
|---|---|
| composição, grid, hierarquia | o **texto**: argumento, frases, sequência de cards, exemplos |
| tipo de cena, ângulo, luz, tratamento da foto | logo, cores e identidade da marca de origem |
| estilo tipográfico (peso, caixa, condensação) | marca, mascote, produto ou rosto de terceiro |
| efeitos (brilho, borda, selo, botão), ritmo | o próprio arquivo como base editada (trocar só logo e preço numa peça alheia continua sendo a peça alheia) |

O texto se escreve **com a referência fechada**: nenhuma frase, título de card, lista ou exemplo de terceiro entra,
nem traduzido nem com palavras trocadas. Fato que apareceu num post de terceiro só entra com a fonte original.

Exceção: texto que virou **trend** (um formato de frase que muita gente repete) pode ser usado igual, porque já é
linguagem comum.

## O fluxo

1. **Ler todas as referências.** Pasta com 6 peças? Lê as 6 antes de escrever qualquer prompt. Direção baseada em
   amostra erra. Mais de uma peça: perguntar se é para recriar o pack inteiro ou peças específicas.
2. **Ler a logo da marca nova** e tirar as cores (nome + hex). As cores da marca nova substituem a paleta da
   referência em todos os destaques; fundos neutros da referência ficam, a menos que briguem com a marca.
3. **Decompor** pelo checklist de 9 pontos (abaixo), campo a campo.
4. **Mapear o que muda** numa tabela de substituição e perguntar só o que falta:
   - nome da marca como aparece na logo;
   - headline: manter o ângulo da referência ou trocar a mensagem?
   - oferta e números (só confirmados);
   - prova social (só real);
   - elemento regional (cidade, mapa);
   - CTA (sempre genérico, nunca telefone);
   - **cena:** manter a da referência ou adaptar ao produto da marca nova (a vitrine de uma loja vira o salão de
     um restaurante, o consultório de uma clínica)?
   - nome ou tema da campanha: liberdade criativa por padrão, propor e seguir.
5. **Escrever o prompt** pelo motor ([`07`](07-prompt-de-imagem.md)) e **gerar** com a logo da marca nova anexada
   (a IA roda o gerador; no modo manual, entrega o prompt). O resultado precisa sair semelhante à referência em
   estrutura e força visual, com a identidade e os textos da marca nova. Um prompt por peça da referência (o pack
   espelha o pack). Com referência anexada, **um prompt por imagem**, e o aviso de que ela é só modelo e não deve ser
   reproduzida.
6. **Conferência final** do motor, com dois itens que mais falham aqui:
   - **contaminação de marca cruzada:** reler o prompt inteiro caçando o nome, as cores e o texto da referência;
   - **cena coerente com o produto novo.**

## Checklist de decomposição (9 pontos)

1. **Formato e proporção** (1:1, 4:5, 9:16).
2. **Fundo:** fotografia (cena, hora do dia, luz, ângulo, o que domina cada região) ou gráfico (textura, gradiente).
3. **Estrutura de layout:** grid, o que é maior, recortes diagonais, zonas topo/meio/base.
4. **Blocos de texto:** todos, campo a campo (para medir tamanho e função; o texto em si será reescrito).
5. **Tipografia:** peso, itálico, caixa alta, condensação e a cor de **cada** palavra ou linha.
6. **Efeitos:** brilho, borda luminosa, selo, botão com volume, sombra, elementos de apoio.
7. **Ícones e selos:** cada um, com posição e função.
8. **CTA:** texto, formato do botão, cor, o que há ao redor.
9. **Rodapé:** faixas, frases, notas.

## Recriar sem empobrecer

Ao recriar uma peça para dados novos, **mude o conteúdo mantendo a força visual**. Tirar os dados da referência e
deixar o espaço vazio piora a peça. Copie estrutura e hierarquia; troque a identidade inteira.

## Organizar as suas referências

Guarde as referências que você admira num banco simples (`referencias/INDEX.md`), uma linha por peça:

| Data | Arquivo ou link | Segmento | O que chamou a atenção |
|---|---|---|---|
| 2026-01-15 | `2026-01-15-cartaz-cafe.png` | cafeteria | preço como pílula flutuante, não adesivo chapado |

Referência é **insumo**: alimenta a peça e para ali. Não vira tela, painel nem produto sem você pedir.
