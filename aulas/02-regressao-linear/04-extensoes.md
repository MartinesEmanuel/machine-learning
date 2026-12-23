# 4. Dummies, interações e curvas

[Índice da aula](README.md) · [Trecho do IMPA: 1:38:29](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=5909s)

## 1. Dummies: transformar categorias em colunas

Se $D=1$ para quem tem casa própria e $D=0$ para quem não tem, o modelo de saldo $b_0+b_1D$ entrega a previsão $b_0$ para a categoria de referência e $b_0+b_1$ para quem tem casa própria. O coeficiente $b_1$ é a **diferença prevista** entre os grupos.

Para três regiões, crie duas dummies se o modelo já tiver intercepto. Aqui, Norte é a referência:

![Norte tem dummies 0 e 0; Sul, 1 e 0; Oeste, 0 e 1](imagens/20-dummies.png)

| Região | Previsão |
| --- | --- |
| Norte | $b_0$ |
| Sul | $b_0+b_{\mathrm{Sul}}$ |
| Oeste | $b_0+b_{\mathrm{Oeste}}$ |

Se usarmos uma coluna para cada região **junto com o intercepto**, a soma das três dummies é a própria coluna de uns. Essa dependência linear torna $X^\top X$ singular. Para perguntar se a região, como um todo, acrescenta informação ao modelo, teste as duas dummies em conjunto com um teste F.

## 2. Interações: a inclinação pode mudar

Sem interação, a condição de estudante muda o nível previsto, mas o efeito previsto de aumentar a renda é o mesmo para os dois grupos. Ao adicionar renda vezes a dummy de estudante, as inclinações podem ser diferentes:

![Retas paralelas sem interação; retas com inclinações diferentes ao adicionar renda vezes estudante](imagens/21-interacao-grupos.png)

$$
\widehat y=b_0+b_1\,\mathrm{renda}+b_2D+b_3\,\mathrm{renda}\,D.
$$

- $D=0$: intercepto $b_0$, inclinação $b_1$.
- $D=1$: intercepto $b_0+b_2$, inclinação $b_1+b_3$.

O **princípio da hierarquia** sugere manter os dois termos principais ao incluir seu produto. Isso permite interpretar $b_3$ como a mudança de inclinação entre os grupos.

### Duas variáveis numéricas: TV × rádio

$$
\widehat{\mathrm{vendas}}=b_0+b_1\,\mathrm{TV}+b_2\,\mathrm{rádio}+b_3\,\mathrm{TV}\cdot\mathrm{rádio}.
$$

Mantendo rádio em $r$, uma unidade a mais de TV muda a previsão em $b_1+b_3r$. A figura mostra três cortes do mesmo modelo:

![Em níveis crescentes de investimento em rádio, a reta de vendas em função de TV fica mais inclinada](imagens/22-interacao-tv.png)

Nos dados *Advertising*, o $R^2$ **em treino** vai de **89,7%** no modelo aditivo com TV e rádio para **96,8%** com a interação. Isso é melhora de ajuste na amostra; a melhora em dados novos precisa de avaliação separada.

## 3. Polinômios: uma curva que continua sendo regressão linear

Ao acrescentar $x^2$ e $x^3$ como novas colunas, o modelo ganha curvatura em $x$, mas continua linear **nos coeficientes**:

$$
\widehat y=b_0+b_1x+b_2x^2+b_3x^3.
$$

![Nos dados Auto, uma reta e dois polinômios relacionam potência do motor à eficiência](imagens/23-polinomios.png)

Em *Auto*, carros com maior potência tendem a percorrer menos milhas por galão. O grau 2 consegue acompanhar uma mudança de inclinação que a reta não representa. Compare os resíduos dos dois ajustes:

![A curvatura nos resíduos contra potência fica menos evidente quando se passa do grau 1 ao grau 2](imagens/24-residuos-auto.png)

Potências maiores deixam o modelo mais flexível, mas podem tornar as estimativas mais sensíveis à amostra. Compare graus em validação e evite tomar a forma da curva fora da faixa observada como evidência.

> **Ideia central:** a mesma máquina de mínimos quadrados serve para dummies, produtos e potências. O que muda são as colunas de $X$ e a interpretação dos coeficientes.

[← Regressão múltipla](03-multipla.md) · [Próximo: exercícios com respostas →](05-exercicios.md)
