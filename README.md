# Lírios para Ari

Uma carta em ASCII que abre, vira um lírio e depois um buquê. Tudo é desenhado com caracteres em 3D, num único arquivo HTML, sem biblioteca e sem build.

## Como ver

Abra o `index.html` no navegador. Precisa de WebGL2, que existe em praticamente todo celular e computador atual. A fonte DM Mono vem do Google Fonts; sem internet, a página usa a monoespaçada do aparelho.

## Como mexer nos textos

Tudo que se troca fica no objeto `PRESENTE`, no começo do script:

| Campo | O que é |
| --- | --- |
| `carta` | Texto da carta. `\n` quebra a linha, e texto comprido diminui a letra sozinho |
| `assina` | Nome no fim da carta (pode ficar vazio) |
| `etiqueta` | Texto da etiqueta do buquê |
| `mensagem` | Frase que aparece embaixo do buquê |
| `petalas` | Texto que forma as pétalas e o envelope |
| `cor` | `rosa`, `vermelha` ou `branca` |

## Controles

- Toque: abre a carta e, no fim, solta pétalas
- Arrastar: gira o buquê
- Pinça ou roda do mouse: aproxima
- Teclado: setas giram, `+` e `-` aproximam, Enter ou espaço abre

## Como funciona

1. O JavaScript monta as superfícies (envelope, papel, laço, folhas) e escreve um caractere em cada ponto.
2. As flores são calculadas no shader: cada pétala é um arco que vai de botão fechado a flor aberta.
3. Embaixo dos caracteres há uma malha escura, que esconde o que está atrás.
4. As letras da carta voam até a posição delas na primeira flor.
5. Um brilho leve é somado no final.

Para testar quadro a quadro, defina `window.FILMAR = true` antes de a página carregar e use `buque.step(dt)` e `buque.draw(t)`.
