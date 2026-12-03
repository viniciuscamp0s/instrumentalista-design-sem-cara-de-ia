---
name: prompt-de-imagem
description: Escreve o prompt de imagem de uma peça estática (anúncio, post, card de carrossel) para ChatGPT/gpt-image, Gemini ou outro gerador, com texto exato em português, cores em hex, respiro em porcentagem e logo intocada, e confere com o conferir-prompt.mjs. Use quando a copy já está aprovada e falta gerar a arte ou o prompt, ou quando pedirem para corrigir um prompt que gerou imagem errada.
---

# Prompt de imagem

Base: `instrumentalista-design-sem-cara-de-ia/docs/07-prompt-de-imagem.md`.

1. Estrutura: primeira linha (tipo, proporção, qualidade, idioma) · ATTACHMENTS · BRAND COLORS · SCENE · LAYOUT &
   HIERARCHY · TEXT ON THE ARTWORK · SPACING · LOGO · QUALITY.
2. Prosa em inglês; **todo texto da arte em português exato, entre aspas**; branco é `#FFFFFF`; cores com hex;
   respiro em % (margem de cerca de 6%, folga de 3%, respiro interno de 4%); descrever em positivo.
3. Logo: arquivo anexado, "exactly as provided, do not redraw", texto da logo por extenso, versão branca em fundo
   escuro, pousada direto na arte com sombra suave. Nunca badge, chapa, pílula ou "logo na parede".
4. Uma proporção por prompt; no máximo 4 peças por bloco; com referência, um prompt por imagem.
5. Nunca "8K", telefone, travessão na arte, marca real de terceiro, número não confirmado.
6. Rode `node instrumentalista-design-sem-cara-de-ia/ferramentas/conferir-prompt.mjs` no prompt. Bloqueio = corrigir antes de entregar.
7. **Rode o prompt você mesmo** se tiver gerador acionável na assinatura do usuário: anexe os arquivos, gere uma
   prova, confira pela skill `regua-de-criativo` e entregue a arte para aprovação. Modo manual (ele avisou que vai
   gerar à mão, ou não há gerador): entregue no chat, **primeiro conteúdo da mensagem, num bloco de código único**, e
   diga quais arquivos anexar. API paga só com o custo dito antes e o sim.
   Para refazer só o fundo de uma composição: anexe o original e peça "a mesma cena, mesmo enquadramento, sem
   painéis, sem texto, sem interface".
8. O gerador errou a logo mesmo assim? Plano B: gerar com o canto vazio e compor com
   `python instrumentalista-design-sem-cara-de-ia/ferramentas/logo.py compor arte.png marca/logo-branca.png --sombra`.
