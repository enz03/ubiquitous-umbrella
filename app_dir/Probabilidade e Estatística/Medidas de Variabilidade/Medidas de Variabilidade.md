

# O que é uma medida de variabilidade?
?
Nem sempre a média consegue mostar o grau de homogeneidade de dados, então podemos usar medidas de dispersão nesses casos.
As medidas de dispersão (ou variabilidade) são métricas que mostram a variação dos dados de um conjunto. 


# Quais são os dois grupos de métricas para medidas de variabilidade?
?
1. Medidas de dispersão absoluta
2. Medidas de dispersão relativa


# O que são medidas de dispersão absoluta?
?
São valores que medem a variação **na mesma unidade dos dados** (exceto variância).
- amplitude total; 
- amplitude interquartílica; 
- desvio médio; 
- variância;  
- desvio-padrão.


# O que são medidas de dispersão relativa?
?
valores **sem unidade**, geralmente percentuais, permitindo **comparações entre variáveis diferentes**.
- coeficiente de variação (de Pearson);
- variância relativa.



# Qual a fórmula de amplitude total para elementos sem classe?
?
só fazer a diferença entre o maior e menor dos elementos do conjunto
$A_{t} = x_{max} - x_{min}$



# Qual a fórmula de amplitude total para elementos com classe?
?
tem 2 jeitos:
1. só fazer a diferença entre o maior e menor dos elementos do conjunto
	$A_{t} = x_{max} - x_{min}$
2. fazer a diferenã entre o **ponto médio** da última classe - primeira classe:
	 $A_{t} = PM_{ult} - PM_{pri}$
![[amplitude-com-classes.PNG]]

 
# A amplitude total não é sensível ao tamanho da amostra e não varia muito de uma amostra para outra
?
Errado. é sim!! pensa que o máximo e o mínimo depende muito dos valoers que vc pegar


# O que é amplitude interquartílica?
?
é a diferença entre o terceiro $Q_3$ e o primeiro $Q_1$ quartis.
$A_{in}=Q_3 - Q_1$

# O que é amplitude semi-interquartílica?
?
é a diferença entre o terceiro $Q_3$ e o primeiro $Q_1$ quartis.
$A_{in}=\frac{Q_3 - Q_1}{2}$


# O que é um quartil?
?
Corresponde a separação de $25\% \cdot n$ da amostra
em que n é o numero do quartil.




#  O que é um desvio em relação a média ou mediana
?
é simplesmente a diferença do valor em obbservação e a mediana/média:
$d_i=x_i-\overline{x}$
ou
$d_i=x_i-M_d$


# Soma dos desvios em relação a média é sempre zero
?
Sim. e faz todo sentido. pela definição de média.



# A média é o ponto ótimo para minimizar o desvio absoluto médio entre as amostras
?
Errado. O valor que minimiza isso é a mediana!
ainda é meio obscuro pra mim o porquê disso. mas acho q tem a ver com valores extremos, porque a media dá muito peso a eles.





# A média é o ponto ótimo para minimizar o desvio quadrático médio entre as amostras
?
Certo.



  
  

# Qual a fórmula de desvio absoluto médio?
?
## $D_M = \frac{\sum{|x_i - \overline{x}|}}{n}$

  
  

# O que significa *robustez* em medidas de dispersão?
?
- Uma medida **robusta** **não é muito afetada por outliers**.
- Uma medida **não robusta** **pode mudar bastante** se houver um valor muito grande ou muito pequeno na amostra.

  
  

# A amplitude quartílica é uma medida de dispersão mais robusta que o desvio absoluto médio
?
Errado. O desvio médio é uma medida de dispersão mais robusta do que a amplitude total e a amplitude interquartílica, pois leva em consideração todos os valores do conjunto.

  
  
  

# Qual a fórmula de desvio absoluto médio para dados agrupados em classes, sem intervalo de classe?
?
## $D_M = \frac{\sum{|x_i - \overline{x}|\cdot f_i}}{\sum{f_i}}$

  
  

# Qual a fórmula de desvio absoluto médio para dados agrupados em classes, com intervalo de classe?
?
## $D_M = \frac{\sum{|PM_i - \overline{x}|\cdot f_i}}{\sum{f_i}}$
- Em que PM é o ponto médio da classe *i*
- $f_i$ é a frequência da classe $i$.

  
  

# O desvio médio do conjunto é alterado caso seja somada uma constante $k$ ao conjunto inteiro de dados
?
Errado

  
  

# O desvio médio do conjunto é multiplicado por uma constante $k$ quando o conjunto de valores é multiplicado por $k$
?
Certo

  
  
  

# Qual a fórmula de variância populacional?
?
## $\sigma^2 = \frac{\sum{(\overline{x}- x_i)^2}}{n}$

  
  
  

# Qual a fórmula de variância amostral?
?
## $s^2 = \frac{\sum{(\mu - x_i)^2}}{n-1}$
<!--SR:!2025-08-25,4,270-->

  
  

# A variância populacional é um estimador
?
Errado. Ela é um parâmetro populacional

  
  

# A variância amostral é um parâmetro populacional
?
Errado. É um estimador

  
  
  

# Expresse a fórmula da variância populacional em função do quadrado da média
?
## $\sigma^2 = \overline{x^2} - \overline{x}^2$
Veja que ela é muito semelhante a [[Introdução à Estatística#Qual a fórmula de variância? Usando E(x)?]]

  
  
  
  

# Expresse a fórmula da variância populacional em função do quadrado da média
?
## $s^2 = \overline{x^2} - \overline{x}^2 \cdot (\frac{n}{n-1})$
É igual a [[#Expresse a fórmula da variância populacional em função do quadrado da média]], mas com a multiplicação do número de amostras.
Note que a média é a a populacional $\overline{x}$ e não $\mu$ (média amostral).
De tal forma que podemos escrever:
## $s^2 = \sigma^2 \cdot (\frac{n}{n-1})$

  
  

# Em qual situação a variância de um conjunto de elementos é igual a $zero$?
?
Caso todos os elementos sejam iguais

  
  
  

# Qual a fórmula de variância amostral/populacional para dados em classes, sem intervalos de classe?
?
Muda só o divisor, mas a ideia é essa:
## $\sigma^2 = \frac{\sum{(\overline{x}- x_i)^2 \cdot f_i}}{\sum{f_i}}$

  
  
  

# Qual a fórmula de variância amostral/populacional para dados em classes, com intervalos de classe?
?
Muda só o divisor, mas a ideia é essa:
## $\sigma^2 = \frac{\sum{(\overline{x}- PM_i)^2 \cdot f_i}}{\sum{f_i}}$

  
  
  

# Ao somar-se o conjunto de dados uma constante $c$ , a variância é alterada
?
Errado. Não muda em nada

  
  

# Ao multiplicar-se o conjunto de dados uma constante $c$ , a variância é multiplicada ao quadrado de $c$
?
Certo.

  
  

# Quais as fórmulas de desvio-padrão populacional e amostral?
?
Amostral:
## $s = \sqrt{\frac{\sum{(\mu - x_i)^2}}{n-1}}$
Populacional
## $\sigma = \sqrt{\sigma^2} = \sqrt{\frac{\sum{(\overline{x}- x_i)^2 \cdot f_i}}{\sum{f_i}}}$

  
  

# Na moral bem moralzinha, qual a diferença entre as fórmulas de dados agrupados em classes sem intervalo, para dados não agrupados em classes
?
Nenhuma. É só um jeito simplificado de demonstrar os dados

  
  

# Na moral bem moralzinha, qual a diferença entre as fórmulas de dados agrupados em classes com intervalo, para dados não agrupados em classes
?
Significativa. Para as fórmulas de dados agrupados em classes, vc usa o Ponto-médio de cada classe como simplificação dos dados que compõem a classe. então $x_i$ vira $PM_i$

  
  
  
  
  
  

# Ao se multiplicar o conjunto de dados por uma constante $k$ o desvio-padrão do conjunto não é alterado
?
Errado. é multiplicado por K também

  
  
  

# Qual a fórmula para coeficiente de variação?
?
## $C_v=\frac{\sigma}{\mu}$ ou $C_v=\frac{s}{\overline{x}}$

  
  
  
  

# O que o coeficiente de variação mede?
?
O grau de homogeneidade da distribuição.

  
  

# Quando se considera que um conjunto de dados tem baixa dispersão?
?
Quando $C_v<15\%$

  

# Quando se considera que um conjunto de dados tem média dispersão?
?
Quando $15\%<C_v<30\%$

  

# Quando se considera que um conjunto de dados tem alta dispersão?
?
Quando $C_v>30\%$

  
  

# Quando chama-se uma dispersão de homogênea?
?
Quando tem dispersão média ou baixa. ([[Medidas de Variabilidade#Quando se considera que um conjunto de dados tem baixa dispersão?]])

  
  

# Quando chama-se uma dispersão de heterogênea?
?
Quando tem dispersão alta. ([[Medidas de Variabilidade#Quando se considera que um conjunto de dados tem alta dispersão?]])

  
  

# O que é variância relativa?
?
É o quadrado do coeficiente de dispersão, ou seja:
## $V_r=(C_v)^2=\frac{s^2}{\overline{x}^2}$ ou $\frac{\sigma^2}{\mu^2}$