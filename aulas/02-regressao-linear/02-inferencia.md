# 2. Da reta à inferência

[Índice da aula](README.md) · [Trecho do IMPA: 19:48](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=1188s)

## Se eu coletar outros dados, a reta muda?

Sim. Imagine repetir o experimento com os mesmos valores de $x$ e novos valores de $Y$. Cada amostra entrega uma reta. Os coeficientes do modelo populacional ficam fixos; as **estimativas** variam.

![Trinta e cinco retas ajustadas a amostras simuladas em torno da reta verdadeira](imagens/06-amostras.png)

![Histograma de 600 inclinações estimadas centrado perto da inclinação verdadeira 0,65](imagens/07-distribuicao.png)

Com $x$ fixo e erros de média zero, os dois estimadores são **não viesados**: $\mathbb E[\widehat\beta_j]=\beta_j$. Se os erros também forem não correlacionados e tiverem a mesma variância $\sigma^2$, obtemos:

$$
\operatorname{Var}(\widehat\beta_1)=\frac{\sigma^2}{S_{xx}},\qquad
\operatorname{Var}(\widehat\beta_0)=\sigma^2\left(\frac{1}{n}+\frac{\bar x^2}{S_{xx}}\right).
$$

**De onde vem isso?** A inclinação é uma soma ponderada dos $Y_i$, com pesos $w_i=(x_i-\bar x)/S_{xx}$. Como $\sum_iw_i=0$ e $\sum_iw_ix_i=1$, a esperança da soma é $\beta_1$. Os erros não correlacionados fazem a variância ser $\sigma^2\sum_iw_i^2=\sigma^2/S_{xx}$. No intercepto, a covariância entre $\bar Y$ e $\widehat\beta_1$ some, pois é proporcional a $\sum_iw_i$.

![Com o mesmo ruído, os estimadores de inclinação se concentram mais quando os valores de x se espalham](imagens/08-espalhamento.png)

## Por que a normal dá lugar à t de Student?

1. Com erros gaussianos independentes, $\widehat\beta_1$ é normal por ser uma combinação linear dos $Y_i$. Com $\sigma$ conhecido, $Z=(\widehat\beta_1-\beta_1)/(\sigma/\sqrt{S_{xx}})$ é normal padrão.
2. Na prática, estimamos $\sigma^2$ por $s^2=\operatorname{RSS}/(n-2)$. Existe uma razão para o $n-2$: [duas direções foram usadas no ajuste](03-multipla.md#de-onde-vêm-os-graus-de-liberdade).
3. Sob o modelo gaussiano, $U=\operatorname{RSS}/\sigma^2$ é qui-quadrado com $n-2$ graus de liberdade e é independente de $Z$. Por definição, $Z/\sqrt{U/(n-2)}$ segue uma t de Student com $n-2$ graus de liberdade.

![Densidades qui-quadrado com vários graus de liberdade; a assimetria diminui à medida que os graus aumentam](imagens/commons-qui-quadrado.png)

*Figura externa: [Geek3, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Chi-square_pdf.svg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). A qui-quadrado com $\nu$ graus de liberdade é a soma dos quadrados de $\nu$ normais padrão independentes.*

![Comparação entre densidades t de Student com vários graus de liberdade e a normal padrão](imagens/commons-student.png)

*Figura externa: [Skbkekas, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Student_t_pdf.svg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Observe as caudas mais pesadas da t com poucos graus de liberdade.*

## Intervalo de confiança do coeficiente

O erro padrão **estimado** da inclinação é $\operatorname{EP}(\widehat\beta_1)=s/\sqrt{S_{xx}}$. O intervalo bilateral de 95% é

$$
\widehat\beta_1\ \pm\ t_{0{,}975;\,n-2}\ \operatorname{EP}(\widehat\beta_1).
$$

Use o **quantil da t** com os graus de liberdade corretos. O valor 2 é só uma aproximação; com poucos graus de liberdade, a diferença importa. Com $\sigma$ conhecido, o quantil normal correspondente é aproximadamente 1,96.

![Intervalos horizontais obtidos em amostras diferentes; a linha vertical marca o único valor verdadeiro](imagens/09-cobertura.png)

**Leia a figura assim:** se repetirmos o procedimento muitas vezes sob o modelo, cerca de 95% dos intervalos vão cobrir o valor fixo. Depois de observar uma amostra, o intervalo calculado contém ou não contém esse valor.

## Teste t e valor-p

Para testar $H_0:\beta_1=0$ contra $H_1:\beta_1\ne0$, divida a inclinação estimada pelo seu erro padrão. Sob $H_0$, a estatística segue uma t com $n-2$ graus de liberdade. O valor-p bilateral é $\Pr_{H_0}(|T|\ge |t_{\mathrm{obs}}|)$.

![Densidade t com as duas caudas coloridas além do t observado de mais ou menos 2,3](imagens/10-valor-p.png)

O valor-p mede quão extremos os dados seriam **se a hipótese nula e as hipóteses do modelo valessem**. Não é a probabilidade de $H_0$ ser verdadeira. Na figura, $p\approx0{,}0505$: com limiar de 5%, não rejeitamos $H_0$. Isso não prova que o coeficiente seja zero.

Em *Advertising*, a inclinação de TV é aproximadamente **0,04754**, com erro padrão **0,00269**, $t\approx17{,}67$ e IC de 95% **[0,04223; 0,05284]**. O intervalo exclui zero: o teste bilateral a 5% rejeita $H_0$. Isso é evidência de associação linear dentro do modelo.

## Um coeficiente, uma média e uma observação são alvos diferentes

| Pergunta | Intervalo |
| --- | --- |
| Qual é a inclinação verdadeira? | Confiança para $\beta_1$. |
| Qual é a média de vendas em um gasto de TV fixo? | Confiança para a média condicional. |
| Quanto uma nova observação poderá vender nesse gasto? | Intervalo preditivo para uma observação. |

![A banda estreita da média ajustada fica dentro da banda mais larga para uma nova observação](imagens/11-intervalos.png)

A banda preditiva é mais larga porque inclui o erro da **nova observação**, além da incerteza do ajuste. As bandas da figura são intervalos **pontuais** ao longo do eixo, ou seja, o nível se refere a cada gasto fixado individualmente.

[← Ajuste](01-ajuste.md) · [Próximo: regressão múltipla e projeção →](03-multipla.md)
