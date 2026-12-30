# OBOI 2025 - Nível Júnior

- Fonte: https://neps.academy/br/competition/3010
- Data: 2025-09-21
- Problemas: 4

---

## A. Fitas da OBM

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 20*

Esse ano, a Semana Olímpica da OBM (Olimpíada Brasileira de Minerais) ocorreu em Salvador, e a organização do evento decidiu entregar fitas do Bonfim para os alunos.

Esmeralda ficou encarregada de comprar e distribuir as fitinhas, e acabou comprando fitas amarelas, vermelhas e azuis, em diferentes quantidades.

Porém, apenas depois foi informada de que essas fitas serviriam para diferenciar os alunos em três níveis ($N_1$, $N_2$ e $N_3$), e que cada nível deveria receber uma cor diferente de fita.

Agora que a Semana Olímpica acabou, Esmeralda ficou preocupada em saber se todos os alunos conseguiram receber suas fitinhas corretamente, ou se as quantidades compradas não foram suficientes.

Por isso, sabendo que você é um ótimo programador, ela resolveu pedir sua ajuda para resolver esse problema.

### Entrada
A primeira linha de entrada contém três inteiros $A,\space B,\space C$, representando a quantidade de fitas das cores __amarela__, __vermelha__ e __azul__, respectivamente. 

A segunda linha de entrada contém três inteiros $N_1,\space N_2,\space N_3$, indicando a quantidade de alunos em cada nível. É garantido que $N_1\leq N_2\leq N_3$

### Saída
A saída deve conter o caractere 'S' caso seja possível distribuir as fitinhas entre os níveis, ou 'N' caso contrário.

### Restrições

- $A, B, C\leq100$
- $N_1 \leq N_2 \leq N_3 \leq100$

### Informações sobre a pontuação

A tarefa vale 100 pontos, distribuídos nas seguintes subtarefas:

- __Subtarefa 1 (50 pontos):__ $A \leq B \leq C$
- __Subtarefa 2 (50 pontos):__ Sem restrições adicionais
  
### Explicação dos exemplos
No primeiro exemplo, é possível entregar as fitas de qualquer maneira para os três níveis, portanto a resposta é 'S'.

No segundo exemplo, independentemente da forma como se distribuir as cores de fita entre os níveis, a cor __vermelha__ sempre será insuficiente para todos os alunos. Assim, a resposta é 'N'.

#### Exemplo 1 — entrada
```
51 52 53
48 49 50
```
#### Exemplo 1 — saída
```
S
```

#### Exemplo 2 — entrada
```
88 55 100
56 69 78
```
#### Exemplo 2 — saída
```
N
```

---

## B. B - Aquele Cara

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

Eu começo com $N$, termino com $N$ e sou cheio de $N$. Quem sou eu?
Joãozinho aspira, um dia, se tornar grande, se tornar “aquele cara”! E é claro que isso passa por entrar para o NOIC (Núcleo de Operações Incrivelmente Computacionais). Mas, como todo desafio na vida, há obstáculos; afinal, não é possível que todos sejam vencedores. Para Joãozinho, o desafio proposto envolve um caractere ‘N’. É definido o “grau de beleza” de uma string $S$ pela seguinte regra:
* Se o primeiro e último caractere de $S$ é ‘N’ e $|S| \geq 3$: seja $k$ a quantidade de ‘N’ em $S$. O “grau de beleza” dessa string será $\frac{(k - 2)}{( |S| - 2 )}$, onde $|S|$ é o tamanho de $S$. Note que a resposta pode não ser um inteiro.


* Caso contrário, o “grau de beleza” será igual a 0.


É dada uma string $N$ (de NOIC). Encontre o maior “grau de beleza” de  uma **substring** de $N$.

#### Entrada
A entrada consiste de uma única linha contendo uma string $N$.

#### Saída
Imprima uma única linha, o maior “grau de beleza” de uma **substring** de $N$.
Sua resposta deve ter uma precisão de exatamente 9 casas decimais.


#### Subtarefas
(33 pontos) É garantido que existe no máximo três 'N' em $N$
(67 pontos) Sem restrições adicionais


#### Restrições

* $1 \leq |N| \leq 1000$
$N$ é uma string consistindo apenas de letras maiúsculas ou minúsculas do alfabeto português.


#### Exemplo 1 — entrada
```
oNNoNNoNN
```
#### Exemplo 1 — saída
```
0.666666667
```

#### Exemplo 2 — entrada
```
NOIC
```
#### Exemplo 2 — saída
```
0.000000000
```

---

## C. C - Barquinhos Pomposos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

O NOIC (Núcleo de Operações Incrivelmente Computacionais) está desenvolvendo um novo jogo de lançamento de barquinhos no mar. A cada lançamento, é registrada a distância percorrida pelo barquinho, representada por um número inteiro. Uma sequência de lançamentos é dita pomposa se a soma das distâncias dos barquinhos for divisível por um número inteiro $M$. Ou seja, uma sublista consecutiva é pomposa se a soma de seus elementos for um múltiplo exato de $M$.  Dada a lista de distâncias dos $N$ lançamentos e um valor $M$, determine o tamanho do maior intervalo consecutivo de lançamentos que seja pomposo.                                                                          Como o NOIC está muito ocupado otimizando outros minigames, ele pediu sua ajuda para resolver esse problema.

#### Entrada
A primeira linha contém dois inteiros $N$ e $M$: o número de lançamentos e o valor que define se uma sequência é pomposa. A segunda linha contém $N$ inteiros $​​​a_1, a_2, .. a_N$:  as distâncias dos barquinhos.


#### Saída
Imprima um único inteiro: o tamanho do maior intervalo consecutivo cuja soma dos elementos seja divisível por M. Se não existir nenhum intervalo pomposo, imprima 0.

#### Restrições

* $1 \leq N \leq 5 \times 10^{5}$
* $1 < M \leq 10^{9}$
* $0 \leq a_i \leq 10^{6}$

#### Subtarefas
* (33 pontos) Para todo $1 \leq i \leq N$, $a_i = 1$
* (33 pontos) $N \leq 10^3$
* (34 pontos) Sem restrições adicionais 


#### Exemplo 1 — entrada
```
10 7
1 2 3 4 5 6 7 8 9 10
```
#### Exemplo 1 — saída
```
7
```

#### Exemplo 2 — entrada
```
4 2
8 7 7 4
```
#### Exemplo 2 — saída
```
4
```

---

## D. D - Equipe balanceada

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 50*

André está selecionando seus $N$ alunos para participarem de uma competição de informática e para isso decidiu adotar um processo de seleção um tanto peculiar.

Cada aluno possui um nível de habilidade representado por um único número inteiro $h[i]\leq10^9$. É garantido que nenhum aluno possui o mesmo nível de habilidade que outro.

A competição determina um número inteiro $k$, sendo que a quantidade de alunos que uma equipe deve ter é exatamente $k-1$. Assim, André realiza o seguinte processo enquanto a quantidade de alunos no grupo for maior ou igual a $k$:
 - Seleciona qualquer intervalo contíguo de $k$ alunos.
   
 - Dentro desse intervalo, identifica o aluno com a habilidade mediana (ou seja, se ele ordenasse os $k$ alunos por ordem de habilidade crescente, ele escolhe o que estaria na posição $\lceil k\space/\space2 \rceil$, considerando a primeira posição como $1$).

 - Remove esse aluno da equipe.

Ele repete esse processo até restarem exatamente $k-1$ alunos, acreditando que isso levará a uma equipe mais balanceada.
No entanto, devido a mudanças na organização do evento, André descobriu que poderá enviar duas equipes para representar sua escola na competição, desde que cada equipe seja formada a partir de um intervalo contíguo de alunos.

Agora, ele quer dividir sua lista de alunos em dois intervalos contíguos e aplicar o processo descrito acima separadamente em cada grupo. Seu objetivo é maximizar o MEX da união das duas equipes formadas, isto é, a menor habilidade que não está presente em nenhuma das equipes. Por exemplo, se $k=4$ e as equipes são {1, 4, 7} e {2, 3, 9}, então a união dos conjuntos é {1, 2, 3, 4, 7, 9} e o MEX é 5. Como ele está muito ocupado, André pediu sua ajuda para resolver esse problema.

### Entrada
A primeira linha de entrada contém dois números inteiros $N$ e $K$, indicando a quantidade de alunos e o número definido pela competição.
A segunda linha de entrada contém $N$ inteiros $h[1],\space h[2],\space ...,\space h[n]$, representando os níveis de habilidade dos alunos.

### Saída

A saída deve conter um único número inteiro: o maior MEX que pode ser obtido após realizar o processo de seleção.

### Restrições
 - $2\leq 2K-2\leq N \leq 10^5$
 - $1\leq h[i]\leq 10^9$  
 - Todos os $h[i]$ são distintos

### Informações sobre a pontuação 
A tarefa vale 100 pontos, divididos em diferentes subtarefas:
 - __Subtarefa 1 (5 pontos):__ $N\leq5$
 - __Subtarefa 2 (10 pontos):__ $2K - 2 = N$
 - __Subtarefa 3 (15 pontos):__ Para $i<K,h[i] =i$
 - __Subtarefa 4 (20 pontos):__ $K = 3$
 - __Subtarefa 5 (25 pontos):__ $N\leq10^3$
 - __Subtarefa 6 (25 pontos):__ Sem restrições adicionais
  
### Explicação do primeiro exemplo
No primeiro exemplo, é ótimo escolher os dois grupos sendo {6, 3, 1} e {2, 4}. Assim, no primeiro grupo, a operação será realizada no intervalo inteiro e o aluno com habilidade 3 será removido da equipe e, no segundo grupo, nenhuma operação é necessária.

Logo, a união das duas equipes será {1, 2, 4, 6}, cujo MEX é 3, pois é o primeiro valor $\geq1$ que não aparece no conjunto. 

#### Exemplo 1 — entrada
```
5 3
6 3 1 2 4
```
#### Exemplo 1 — saída
```
3
```

#### Exemplo 2 — entrada
```
2 2 
1 2
```
#### Exemplo 2 — saída
```
3
```

#### Exemplo 3 — entrada
```
7 4
1 5 4 8 11 2 3
```
#### Exemplo 3 — saída
```
4
```
