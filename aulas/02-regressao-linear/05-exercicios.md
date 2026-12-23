# 5. Exercícios com respostas

[Índice da aula](README.md)

### 1. Calcule uma reta

Para $x=(0,1,2)$ e $y=(1,3,2)$, calcule $\widehat\beta_0$, $\widehat\beta_1$, os resíduos e o $R^2$.

<details>
<summary>Ver resposta</summary>

$\bar x=1$, $\bar y=2$, $S_{xx}=2$ e a soma dos produtos centrados é 1. Logo, $\widehat\beta_1=0{,}5$ e $\widehat\beta_0=1{,}5$. As previsões são $(1{,}5;\,2;\,2{,}5)$, e os resíduos são $(-0{,}5;\,1;\,-0{,}5)$. A RSS é $1{,}5$ e a TSS é $2$, então $R^2=0{,}25$.

</details>

### 2. Interprete o valor-p

Um teste bilateral de $H_0:\beta_1=0$ retorna $p=0{,}03$. O que se pode dizer? O IC de 95% correspondente contém zero?

<details>
<summary>Ver resposta</summary>

Sob $H_0$ e as hipóteses do teste, há 3% de probabilidade de uma estatística t pelo menos tão extrema em módulo quanto a observada. O teste rejeita $H_0$ a 5%, e o IC bilateral de 95% construído pelo mesmo método exclui zero. Isso não dá a probabilidade de $H_0$ nem mede o tamanho prático da associação.

</details>

### 3. Escolha o teste e conte os graus de liberdade

Com 40 observações e três previsores além do intercepto, compare um modelo com todos os termos a outro apenas com o intercepto e o primeiro previsor. Suponha posto de coluna completo e as hipóteses clássicas.

<details>
<summary>Ver resposta</summary>

O teste é F, com $q=2$ no numerador e $\nu=40-(3+1)=36$ no denominador. A hipótese nula é que os coeficientes dos dois previsores retirados são simultaneamente iguais a zero.

</details>

### 4. Leia uma dummy e uma interação

No modelo $\widehat y=20+3x+10D-2xD$, calcule a previsão para $x=4$ em cada grupo. O que muda quando $x$ passa de 4 a 5?

<details>
<summary>Ver resposta</summary>

Com $D=0$, a previsão em $x=4$ é 32 e sobe para 35. Com $D=1$, é 34 e sobe para 35. A diferença nas inclinações é −2: o primeiro grupo sobe 3 por unidade e o segundo sobe 1.

</details>

### 5. Diagnostique o ajuste

Na [figura de diagnóstico](03-multipla.md#diagnóstico-e-previsão), por que o gráfico em U sugere uma modificação do modelo? Como verificar se ela ajuda na prática?

<details>
<summary>Ver resposta</summary>

Os resíduos positivos nas pontas e negativos no meio indicam que o modelo tende a prever abaixo do observado nas pontas e acima no meio. Um termo quadrático pode capturar esse padrão. Compare o erro de previsão do modelo original e do ampliado em dados que ficaram fora do ajuste, usando o mesmo protocolo para ambos.

</details>

### 6. Escolha o intervalo

Para um gasto definido em TV, você quer (a) estimar a média de vendas e (b) prever a venda de um novo mercado com esse mesmo gasto. Qual intervalo usar em cada caso?

<details>
<summary>Ver resposta</summary>

Use um intervalo de confiança para a média condicional em (a) e um intervalo preditivo individual em (b). O segundo é mais largo porque também precisa acomodar a variabilidade de uma nova observação. Veja a [figura das duas bandas](02-inferencia.md#um-coeficiente-uma-média-e-uma-observação-são-alvos-diferentes).

</details>

[← Extensões](04-extensoes.md) · [Índice da aula](README.md)
