# OBOI 2023 - Segunda Fase - Nível Pleno

- Fonte: https://neps.academy/br/competition/1731
- Data: 2023-09-24
- Problemas: 5

---

## A. Par de palitos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Leo Paes é um menino apaixonado por comida birmanesa e, enquanto desfrutava de um delicioso prato, ele percebeu um detalhe incoveniente: os palitos usados para saborear sua refeição tinham alturas diferentes. Assim, ele decidiu procurar os dois palitos com a menor diferença de altura entre si.

Escreva um programa que ajude Leo a encontrar a menor diferença de altura entre dois palitos.

#### Entrada
A primeira linha contém um número inteiro $N$ ($2 \le N \le 10^5$), representando o número de palitos disponíveis.
A segunda linha contém $N$ números inteiros separados por espaços, $A_1, A_2, ..., A_N$ ($1 \le A_i \le 10^9$), representando as alturas dos $N$ palitos.

#### Saída
Seu programa deve imprimir uma única linha contendo um único inteiro: a resposta para o problema.

#### Restrições
* $2 \le N \le 10^5$
* $1 \le A_i \le 10^9$

#### Informações sobre pontuação
* O primeiro conjunto de casos vale 50 pontos e tem $N \leq 500$
* O segundo conjunto de casos vale 50 pontos e não tem restrições adicionais

#### Exemplo 1 — entrada
```
5
10 4 6 1 4
```
#### Exemplo 1 — saída
```
0
```

#### Exemplo 2 — entrada
```
2
1 10
```
#### Exemplo 2 — saída
```
9
```

---

## B. B - Permutação Máxima

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Andremfq é um programador talentoso e entusiasta de programação competitiva. Recentemente, ele se deparou com um problema fascinante envolvendo permutações e funções.

Dado um array $A$ de tamanho $N$ contendo os inteiros $A_1,A_2,...,A_N$, Andremfq definiu uma função intrigante chamada $f(A)$. Essa função é calculada da seguinte forma: $f(A) = |1-A_1| + |2-A_2| + |3-A_3| + ... + |N-A_N|$.

Ou seja, Andremfq soma as diferenças absolutas entre a posição de um elemento no array e o próprio valor desse elemento. Agora, ele está curioso para saber dentre todas as permutações $P_1,P_2,...,P_N$ de ${1,2,...,N}$, qual o maior valor de $f(P)$.

Uma permutação de  ${1,2,...,N}$ é uma sequência de números inteiros de 1 a $N$ na qual todos os números ocorrem exatamente uma vez. Por exemplo, $[1]$, $[3, 5, 2, 1, 4]$, $[1, 3, 2]$ são permutações, enquanto $[2, 3, 2]$, $[4, 3, 1]$ e $[0]$ não são.

Ajude Andremfq dizendo qual é o maior valor possível de $f(P)$.

#### Entrada
A entrada contém um único inteiro $N$, o tamanho da permutação.

#### Saída
Imprima um único valor: o maior valor possível de $f(P)$ entre todas as permutações de ${1,2,..,N}$.

#### Restrições

* $1 \leq N \leq 10^{5}$

#### Exemplo 1 — entrada
```
5
```
#### Exemplo 1 — saída
```
12
```

#### Exemplo 2 — entrada
```
10
```
#### Exemplo 2 — saída
```
50
```

---

## C. C - Entrega de Mantimentos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Na cidade de Geovila, um grupo de voluntários dedicados está trabalhando arduamente para ajudar os idosos e pessoas com mobilidade reduzida a receber mantimentos essenciais durante a pandemia. Eles planejam fazer entregas eficientes para garantir que todos tenham acesso aos itens necessários.

Dadas as coordenadas das casas de idosos, sua tarefa é encontrar a melhor localização (representada por coordenadas $(a,b)$) para um novo centro de distribuição de mantimentos. O objetivo é minimizar o somatório das distâncias às casas dos idosos.

A cidade é dividida em quarteirões, então as distâncias são calculadas usando a distância de Manhattan. Lembre-se que a distância de Manhattan entre dois pontos $(a,b)$ e $(x,y)$ é calculada como $|a-x|+|b-y|$.

A cidade conta com a sua ajuda!

#### Entrada
A primeira linha contém um inteiro $N$, o número de casas de idosos.
Em seguida seguem $N$ linhas.
A $i$-ésima ($1 \le i \le N$) linha possui 2 inteiros, $x_i$ e $y_i$ (as coordenadas da i-ésima casa idosos)

#### Saída
As coordenadas $(a, b)$ que minimizam $\sum distancia( (a,b), (x_i,y_i) )$.
Caso existam várias respostas, retorne o ponto de maior coordenada $X$ e, se ainda tiver empate, o de maior coordenada Y.

#### Restrições
* $ 1 \leq N \leq 10^5$
* $ 1 \leq x_i,y_i \leq 10^9$ 

#### Informações sobre pontuação
* Para um conjunto de casos de 30 pontos, $N,x_i,y_i \leq 100$
* Para um conjunto de casos de 70 pontos, sem restrições adicionais

#### Exemplo 1 — entrada
```
5
4 8
2 5
10 8
9 15
13 16
```
#### Exemplo 1 — saída
```
9 8
```

---

## D. D - Heróis

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 40*

Dois heróis lendários da nação COIN são Vachina e Giuseppe Giuliano Giorgio (G.G.G). Depois de anos lutando para defender a sua nação, as duas lendas decidiram se aposentar e passear pela nação COIN, que é composta por $N$ cidades, conectadas por $M$ estradas bidirecionais que possuem um tempo de viagem. Como o país é bem desenvolvido, as cidades são conexas, isto é, a partir de qualquer cidade é possível ir para todas as outras. As duas lendas marcaram $K$ cidades que tem atrações turísticas que lhes interessam, mas, como eles já estão velhos, decidiram visitar apenas 2 dessas $K$ cidades marcadas. Além disso, para que o passeio seja menos cansativo, eles querem minimizar o tempo de viagem entre essas duas cidades. Então, dadas $N$ cidades, $M$ estradas com peso e $K$ cidades (dentre as $N$) que interessem Vachina e G.G.G, encontre duas cidades distintas dentre as $K$ que  sejam as mais próximas.

#### Entrada
A primeira linha contém 3 números: $N$, $M$ e $K$, o número de cidades, o número de estradas e o número de cidades com uma atração interessante, respectivamente.
A segunda linha contém $K$ números: $A_1, A_2 ... A_k$, as cidades com uma atração interessante.
As $M$ linhas seguintes contém 3 números: $U$, $V$ e $P$, indicando que há uma estrada entre as cidades $U$ e $V$ de peso $P$. Há no máximo uma aresta entre duas cidades.
#### Saída
Imprima uma única linha: a menor distância possível entre duas cidades distintas com uma atração interessante.
#### Limites
- $2 \leq N \leq 10^5$
- $N - 1 \leq M \leq 3 \times10^5$
- $2 \leq K \leq 10^4$
- $1 \leq P \leq 10^4$
- $K \leq N$
#### Pontuações Parciais
- Para uma pontuação de 20 pontos, $N\leq 10³$ ,$K \leq 5 \times 10²$ e $M \leq 10⁴$
- Para uma pontuação de 40 pontos, $M = N - 1$
- Para 40 pontos, sem restrições adicionais.


#### Exemplo 1 — entrada
```
4 6 2
1 2
1 3 5
2 4 10
1 2 30
1 4 5
3 4 1
2 3 7
```
#### Exemplo 1 — saída
```
12
```

---

## E. E - Bonsai

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 70*

O bonsai é uma antiga arte japonesa de cultivar árvores em miniatura, criando paisagens em pequena escala. Com cuidados meticulosos e podas precisas, os praticantes criam obras-primas vivas que refletem a beleza da natureza em escala reduzida, demonstrando paciência e apreço pela delicadeza da natureza. 

Pedro, um renomado vendedor de bonsai, está preparando a próxima planta a ser vendida. Naturalmente, todo bonsai pode ser representado como uma árvore, sendo ela formada por $N$ nós, numerados de $1$ a $N$.  Além disso, a árvore se encontra enraizada no nó de número $1$. Foram atribuídos por Pedro valores de beleza $b[i]$ a cada um dos nós da árvore, podendo ser tanto positivos (aumentam a beleza do bonsai) quanto negativos (diminuem a beleza do bonsai). A beleza de uma planta é definida como a soma das belezas de seus nós.

Para preparar o bonsai, ele fará até $K$ podas na árvore, podendo inclusive deixar ela inalterada. Em uma poda, deve-se selecionar um nó $u$ e remover a subárvore de $u$ da árvore. Você deve ajudá-lo a maximizar a beleza total da planta ao final dessas operações, informando a ele a beleza máxima que pode atingir. 

#### Entrada
A primeira linha da entrada contém dois inteiros, $N$ e $K$, o número de nós e o número máximo de podas, respectivamente. A segunda linha contém $N$ inteiros, descrevendo (em ordem) a beleza $b[i]$ de cada ramo do bonsai. As seguintes $N - 1$ linhas descrevem as conexões entre nós, que conectam $u[i]$ a $v[i]$ de forma bidirecional. 

#### Saída
Imprima um único inteiro, representando a maior beleza da árvore  realizando no máximo $K$ podas.

#### Restrições
* $1 \leq N \leq 2*10^5$.
* $1 \leq K \leq min(N, 200)$.
* $-10^9 \leq b[i] \leq 10^9$, para todo $1 \leq i \leq N$.

#### Pontuação Parcial
* Num conjunto de casos valendo $20$ pontos, a árvore é  uma "linha", satisfazendo $u[i] = i$ e $v[i] = i + 1$ para todo $1 \leq i \leq N - 1$.
* Num conjunto de casos valendo mais $40$ pontos, $1 \leq N \leq 10^3$ e $1 \leq K \leq 100$.
* Num conjunto de casos valendo mais $40$ pontos, sem restrições adicionais.

#### Exemplo 1 — entrada
```
5 2
1 2 -10 12 1
2 1
3 2
4 3
5 1
```
#### Exemplo 1 — saída
```
6
```

#### Exemplo 2 — entrada
```
7 7
1 -5 9 -15 12 -8 5
1 2
2 3
3 4
1 5 
5 6 
7 1
```
#### Exemplo 2 — saída
```
22
```
