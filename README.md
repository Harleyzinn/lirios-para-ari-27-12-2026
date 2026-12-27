# Lírios para Ari

Uma carta em ASCII que abre, vira um lírio e depois um buquê. Tudo é desenhado com caracteres em 3D, num único arquivo HTML, sem biblioteca e sem build.

## Como ver

No ar: https://harleyzinn.github.io/lirios-para-ari-27-12-2026/

Ou abra o `index.html` no navegador. Usa WebGL2; em navegador sem ele, aparece um lírio em ASCII parado com o texto da carta. A fonte DM Mono vem do Google Fonts; sem internet, a página usa a monoespaçada do aparelho.

## Como mexer nos textos

Tudo que se troca fica no objeto `PRESENTE`, no começo do script:

| Campo | O que é |
| --- | --- |
| `carta` | Texto da carta. `\n` quebra a linha, e texto comprido diminui a letra sozinho |
| `assina` | Nome no fim da carta (pode ficar vazio) |
| `etiqueta` | Texto da etiqueta do buquê |
| `verso` | Texto curto atrás da etiqueta: uma data, um apelido |
| `segredo` | Nome que aparece no coração do final escondido |
| `mensagem` | Frase que aparece embaixo do buquê |
| `petalas` | Texto que forma as pétalas e o envelope |
| `cor` | `rosa`, `vermelha` ou `branca` |

## Controles

- Toque: abre a carta, continua depois da leitura e, no fim, solta pétalas
- Arrastar: gira o buquê
- Segurar o dedo no buquê: final escondido (os lírios se fecham e viram um coração)
- Pinça ou roda do mouse: aproxima
- Teclado: setas giram, `+` e `-` aproximam, Enter ou espaço vale como toque
- `[ som ligado ]`: liga e desliga a caixinha de música

## Como funciona

1. O JavaScript monta as superfícies (envelope, papel, laço, folhas) e escreve um caractere em cada ponto.
2. As flores são calculadas no shader: cada pétala é um arco que vai de botão fechado a flor aberta.
3. Embaixo dos caracteres há uma malha escura, que esconde o que está atrás.
4. As letras da carta voam até a posição delas na primeira flor.
5. Um brilho leve é somado no final.
6. A música é uma melodia própria, tocada nota a nota pelo navegador, sem arquivo de áudio. Depois de "continuar", ela é presa ao relógio da animação: a flor abre, os lírios brotam, o laço infla e a etiqueta cai em cima das notas. Se mudar um tempo na animação, mude também em `som.transforma`.
7. A página roda a no máximo 60 quadros por segundo, cai pra 30 quando ninguém mexe e ajusta a resolução ao aparelho.

Para testar quadro a quadro, defina `window.FILMAR = true` antes de a página carregar e use `buque.abrir()`, `buque.seguir()`, `buque.step(dt)` e `buque.draw(t)`.

## Menos movimento

A animação roda pra todo mundo. Se o aparelho estiver com "reduzir movimento" ligado, aparece também o botão `[ abrir sem animação ]`.
