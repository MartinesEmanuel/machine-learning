# 1. Da nuvem de pontos à reta

[Índice da aula](README.md) · [Trecho do IMPA: 04:19](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=259s)

Imagine que você quer prever vendas a partir do investimento em TV. Cada linha da sua tabela fornece um par: $x_i$ é o investimento, $y_i$ são as vendas observadas. A variável que entra no modelo é o **previsor**, também chamado *feature*; a variável que queremos prever é a **resposta**.

![Nuvem de pontos azul e uma reta vermelha ajustada](imagens/commons-regressao.png)

*Figura externa: [Sewaqu, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Linear_regression.svg), domínio público. A reta resume a tendência da nuvem.*

## Intercepto e inclinação

Chamamos de $\beta_0$ e $\beta_1$ os coeficientes do modelo populacional $Y_i=\beta_0+\beta_1x_i+\varepsilon_i$. O termo $\varepsilon_i$ é o erro não observado. O chapéu indica que calculamos uma estimativa a partir da amostra:

$$
\widehat y_i=\widehat\beta_0+\widehat\beta_1 x_i.
$$

- **Intercepto** $\widehat\beta_0$: previsão em $x=0$. Se zero estiver longe dos dados, a leitura prática pode ser ruim.
- **Inclinação** $\widehat\beta_1$: mudança prevista em $y$ para uma unidade a mais em $x$.

![Reta com intercepto 2,6 e triângulo mostrando que mais uma unidade em x aumenta a previsão em 1,2](imagens/01-reta.png)

## O que os mínimos quadrados minimizam?

O **resíduo** $e_i=y_i-\widehat y_i$ é a diferença vertical entre ponto e reta. Se o ponto está acima, o resíduo é positivo. O critério de mínimos quadrados ordinários (MQO) escolhe a reta com menor **soma dos quadrados dos resíduos**, ou RSS. Dividir por $n$ dá a média quadrática de treino e produz o mesmo minimizador.

![Segmentos verticais tracejados conectam as observações ao ajuste e marcam resíduos positivos e negativos](imagens/02-residuos.png)

$$
\operatorname{RSS}(b_0,b_1)=\sum_{i=1}^n(y_i-b_0-b_1x_i)^2.
$$

![A perda após ajustar o intercepto para cada inclinação é uma parábola com mínimo em 1,2](imagens/03-perda.png)

## Refazendo a conta da aula

1. Derive em $b_0$ e iguale a zero: $\sum_i(y_i-b_0-b_1x_i)=0$. Isso dá $\widehat\beta_0=\bar y-\widehat\beta_1\bar x$.
2. Derive em $b_1$: $\sum_i x_i(y_i-b_0-b_1x_i)=0$. Com a relação anterior, o resíduo fica $(y_i-\bar y)-b_1(x_i-\bar x)$.
3. No segundo somatório, substitua o fator $x_i$ por $x_i-\bar x$: a diferença é $\bar x$ multiplicada pela soma dos resíduos, que é zero. Isole $b_1$.

$$
S_{xx}=\sum_i(x_i-\bar x)^2,\qquad
\widehat\beta_1=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{S_{xx}}.
$$

Com $S_{xx}>0$, esse problema quadrático convexo tem uma solução única. Se todos os $x_i$ são iguais, os dados não distinguem inclinações diferentes. A fórmula do intercepto também mostra que a reta passa por $(\bar x,\bar y)$.

![A reta passa pelo losango que marca o ponto de coordenadas x médio e y médio](imagens/04-centro.png)

### Exemplo à mão

| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| $y$ | 2 | 5 | 4 | 7 | 7 |
| $\widehat y$ | 2,6 | 3,8 | 5,0 | 6,2 | 7,4 |
| $e$ | −0,6 | 1,2 | −1,0 | 0,8 | −0,4 |

$\bar x=2$, $\bar y=5$, $S_{xx}=10$ e a soma dos produtos centrados é 12. Logo, a inclinação é $12/10=1{,}2$ e o intercepto é $5-1{,}2(2)=2{,}6$. A soma dos resíduos dá zero; a soma **dos quadrados** dá $3{,}6$.

## Ajuste: compare com prever sempre a média

![Em dourado, desvios em relação à média; em verde, desvios em relação à reta](imagens/05-r2.png)

$$
\operatorname{TSS}=\sum_i(y_i-\bar y)^2,\qquad
R^2=1-\frac{\operatorname{RSS}}{\operatorname{TSS}},\qquad
\operatorname{RSE}=\sqrt{\frac{\operatorname{RSS}}{n-2}}.
$$

No exemplo à mão, $\operatorname{TSS}=18$ e $R^2=0{,}80$: a reta deixa 20% do erro quadrático do modelo que só prevê a média. Em **treino**, para MQO com intercepto e $\operatorname{TSS}>0$, o $R^2$ fica entre 0 e 1. Em teste, pode ficar negativo. A RSE é o **erro padrão residual**, expresso na unidade de $y$; é diferente do erro padrão de um coeficiente.

**Exemplo da aula:** em *Advertising*, o ajuste simples é $\widehat{\mathrm{vendas}}=7{,}033+0{,}04754\,\mathrm{TV}$, com $R^2\approx0{,}612$. O gasto é medido em milhares de dólares; as vendas, em milhares de unidades. Mais 100 no previsor se associam a cerca de 4,75 a mais na previsão. Veja a [imagem de Advertising no mapa da aula](README.md).

[Próximo: intervalos, testes e valor-p →](02-inferencia.md)
