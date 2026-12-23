# 3. Regressão múltipla e projeção

[Índice da aula](README.md) · [Trecho do IMPA: 58:45](https://www.youtube.com/watch?v=h_8fUxdA0QU&t=3525s)

## De uma coluna para várias

Em *Advertising*, podemos usar TV, rádio e jornal para prever vendas. O coeficiente de TV passa a medir a variação prevista em vendas por uma unidade de TV **mantendo rádio e jornal fixos**. O modelo é outro, e a interpretação muda junto.

![Intervalo de confiança do coeficiente de TV no modelo simples e no modelo múltiplo](imagens/12-coeficiente-tv.png)

Cada linha de $X$ é uma observação. A primeira coluna, toda de uns, multiplica o intercepto. Se há $n$ observações e $p$ previsores, $X$ tem dimensão $n\times(p+1)$ e $\beta$ é um vetor com $p+1$ entradas.

![Matriz com três observações nas linhas e intercepto, TV, rádio e jornal nas colunas](imagens/13-matriz.png)

$$
y=X\beta+\varepsilon,\qquad \operatorname{RSS}(b)=\|y-Xb\|^2.
$$

## A fórmula e o desenho dizem a mesma coisa

O gradiente da perda é $-2X^\top(y-Xb)$. Igualá-lo a zero dá as **equações normais** $X^\top X\widehat\beta=X^\top y$. Se $X$ tiver posto de coluna completo, a solução é única:

$$
\widehat\beta=(X^\top X)^{-1}X^\top y,\qquad
\widehat y=Hy,\qquad H=X(X^\top X)^{-1}X^\top.
$$

A fórmula explica a álgebra; para calcular em código, use um solucionador de mínimos quadrados (por exemplo, `numpy.linalg.lstsq`) em vez de formar a inversa explicitamente.

![O vetor observado está fora do espaço coluna; o ajuste está no espaço e o resíduo é perpendicular](imagens/14-projecao.png)

$H$ é a **matriz chapéu** porque leva $y$ a $\widehat y$. É simétrica ($H^\top=H$) e idempotente ($H^2=H$): projetar duas vezes produz o mesmo resultado que projetar uma vez. A equação $X^\top(y-\widehat y)=0$ diz que os resíduos são ortogonais a cada coluna de $X$.

## De onde vêm os graus de liberdade

As $p+1$ direções independentes do espaço coluna pertencem ao ajuste. O resíduo vive nas $\nu=n-(p+1)$ direções ortogonais restantes. Para estimar a variância residual, precisamos de $\nu>0$.

![Oito direções divididas em três para o ajuste e cinco para o resíduo](imagens/15-graus.png)

$$
e=(I-H)y=(I-H)\varepsilon,\qquad s^2=\frac{\|e\|^2}{\nu}.
$$

Com erros gaussianos independentes de variância $\sigma^2$, uma base ortonormal que separa esses espaços transforma os erros em coordenadas gaussianas independentes. A soma dos quadrados das $\nu$ coordenadas residuais padronizadas é $\|e\|^2/\sigma^2\sim\chi^2_\nu$. A estimativa $\widehat\beta$ depende da parte projetada; $s^2$, da parte residual. É daí que vem a independência usada no teste t.

**Gauss–Markov.** Com $X$ fixo de posto completo, erros de média zero e covariância $\sigma^2 I$, MQO é o estimador linear não viesado de menor variância (inclusive para qualquer combinação linear dos coeficientes). Normalidade não é necessária para esse teorema. Nessas condições,

$$
\mathbb E[\widehat\beta]=\beta,\qquad
\operatorname{Cov}(\widehat\beta)=\sigma^2(X^\top X)^{-1}.
$$

## Teste t para um coeficiente; teste F para um conjunto

Para um coeficiente $j$, sob as hipóteses gaussianas clássicas, o erro padrão estimado é $s\sqrt{[(X^\top X)^{-1}]_{jj}}$. Para testar se $\beta_j$ é zero, divida $\widehat\beta_j$ por esse erro padrão e compare à t com $\nu$ graus de liberdade.

Para testar $q$ restrições em conjunto, compare o modelo **restrito** com o **completo**. Se ambos usam as mesmas observações, o restrito está encaixado no completo e as hipóteses clássicas valem, sob $H_0$ a estatística abaixo segue uma distribuição $F_{q,\nu}$:

$$
F=\frac{(\operatorname{RSS}_{\mathrm{restrito}}-\operatorname{RSS}_{\mathrm{completo}})/q}{\operatorname{RSS}_{\mathrm{completo}}/\nu}.
$$

![A soma dos resíduos ao quadrado cai de cerca de 2103 para 557 quando rádio e jornal são acrescentados ao modelo com TV](imagens/16-teste-f.png)

Aqui, $q=2$ e $\nu=196$. O teste compara **TV** com **TV + rádio + jornal** e pergunta se rádio e jornal têm coeficientes conjuntamente iguais a zero, dado TV. Rejeitar a hipótese não indica qual deles contribui. Com uma única restrição, $F=t^2$ e o valor-p coincide com o do teste t bilateral.

| Termo no modelo completo | Estimativa | Erro padrão | Valor-p bilateral |
| --- | ---: | ---: | ---: |
| Intercepto | 2,939 | 0,312 | < 0,001 |
| TV | 0,04576 | 0,00139 | < 0,001 |
| Rádio | 0,18853 | 0,00861 | < 0,001 |
| Jornal | −0,00104 | 0,00587 | 0,860 |

**Como ler “jornal”:** com TV e rádio fixos, o modelo não mostra evidência clara de uma associação linear adicional de jornal. Isso não diz como jornal se comporta sozinho. Rádio e jornal têm correlação amostral de cerca de 0,35 nessa base; a tabela por si só não explica por que seus coeficientes diferem.

![À esquerda, calor influencia sorvete e banhistas; à direita, duas medidas simuladas se associam](imagens/17-causalidade.png)

**Associação e causalidade.** Vender mais sorvete e observar mais banhistas podem coincidir porque ambos aumentam em dias quentes. Um coeficiente estatisticamente significativo não identifica por si só o efeito de mudar uma variável.

## Diagnóstico e previsão

![Resíduos sem padrão claro à esquerda e com formato de U à direita](imagens/18-diagnostico.png)

Uma curva nos resíduos sugere que a média foi mal especificada. Dispersão crescente sugere variância não constante. Resíduos sem padrão evidente são um bom sinal, mas não demonstram que as hipóteses valem.

![O erro de treino diminui com o grau do polinômio, mas o erro de teste pode aumentar](imagens/19-treino-teste.png)

Na **seleção para frente**, começamos com poucos previsores e adicionamos um por vez; na **eliminação para trás**, começamos com o modelo cheio e retiramos um por vez. São estratégias gulosas. Adicionar colunas nunca aumenta a RSS de treino no mesmo conjunto de dados; para escolher um modelo preditivo, compare em validação e reserve o teste para avaliar a escolha final.

**Para uma nova linha** $x_*$ (incluindo o 1 do intercepto), a previsão é $x_*^\top\widehat\beta$. Defina $h_*=x_*^\top(X^\top X)^{-1}x_*$. Sob as hipóteses clássicas, a margem de um intervalo de confiança pontual da média é $t_{0{,}975;\nu}\,s\sqrt{h_*}$; para uma nova observação independente, a margem preditiva é $t_{0{,}975;\nu}\,s\sqrt{1+h_*}$. É o **1 adicional** que faz a diferença na [figura dos intervalos](02-inferencia.md#um-coeficiente-uma-média-e-uma-observação-são-alvos-diferentes).

[← Inferência](02-inferencia.md) · [Próximo: extensões →](04-extensoes.md)
