# Aula 02 — Regressão linear

[Voltar ao repositório](../../README.md) · [Assistir à aula oficial do IMPA](https://www.youtube.com/watch?v=h_8fUxdA0QU)

![Vendas observadas em função do investimento em TV, com uma reta ajustada](imagens/00-capa.png)

**Paulo Orenstein · Escola de Verão do IMPA · 7 de janeiro de 2026**

Guia de estudo independente em português brasileiro, baseado na aula e no capítulo 3 de *An Introduction to Statistical Learning with Applications in Python* (ISLP).

> **Pergunta da aula:** como ajustar uma reta, medir a incerteza das suas conclusões e adaptar o modelo quando os dados pedem algo mais flexível?

## Roteiro ilustrado

| Etapa | Acompanhe no vídeo | Ao terminar, você consegue… |
| --- | --- | --- |
| [1. Da nuvem de pontos à reta](01-ajuste.md) | [04:19](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=259s) | Calcular uma reta à mão, interpretar resíduos e explicar o $R^2$. |
| [2. Da reta à inferência](02-inferencia.md) | [19:48](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=1188s) | Entender por que a inclinação varia, construir um intervalo e interpretar um valor-p. |
| [3. Regressão múltipla e projeção](03-multipla.md) | [58:45](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=3525s) | Montar a matriz de dados, entender a matriz chapéu e escolher entre teste t e F. |
| [4. Dummies, interações e curvas](04-extensoes.md) | [1:38:29](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=5909s) | Criar variáveis a partir de categorias, combinar previsores e ajustar relações curvas. |
| [5. Exercícios com respostas](05-exercicios.md) | — | Refazer os cálculos e treinar a interpretação dos gráficos. |

**Como usar:** em cada etapa, olhe a figura antes da fórmula. Tente explicar o que mudou de uma imagem para a outra, e depois confira a interpretação no texto. Para as demonstrações, ajuda conhecer derivadas, variância e multiplicação de matrizes.

## Fontes e créditos

- **Aula:** [gravação oficial de Paulo Orenstein no canal do IMPA](https://www.youtube.com/watch?v=h_8fUxdA0QU).
- **Livro e gráficos de referência:** [recursos oficiais do ISLP](https://www.statlearning.com/resources-python), com os [slides do capítulo 3](https://web.stanford.edu/~hastie/ISLR2/Slides/Ch3_Linear_Regression.pdf) e o [laboratório em Python](https://github.com/intro-stat-learning/ISLP_labs/tree/stable).
- **Dados dos gráficos:** [Advertising.csv](https://www.statlearning.com/s/Advertising.csv) para TV, rádio, jornal e vendas; [Auto.csv](https://www.statlearning.com/s/Auto.csv) para potência e eficiência. As demais figuras autorais são esquemas ou simulações didáticas.
- **Figuras externas incorporadas como PNG:** [Linear regression.svg](https://commons.wikimedia.org/wiki/File:Linear_regression.svg), de **Sewaqu** (domínio público; versão atualizada por RaphaelQS); [Student t pdf.svg](https://commons.wikimedia.org/wiki/File:Student_t_pdf.svg), de **Skbkekas** ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)); [Chi-square pdf.svg](https://commons.wikimedia.org/wiki/File:Chi-square_pdf.svg), de **Geek3** ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)). A única adaptação foi converter as figuras de SVG para PNG.
