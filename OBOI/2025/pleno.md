# OBOI 2025 - Nível Pleno

- Fonte: https://neps.academy/br/competition/3011
- Data: 2025-09-21
- Problemas: 5

---

## A. Barquinhos Pomposos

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

## B. B - Equipe balanceada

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

---

## C. C - Números Vitorianos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

Giovani adora bases númericas, ele ama principalmente a base decimal e a base binária, ama tanto que seus números favoritos são os números vitorianos. Um inteiro positivo é dito vitoriano se ele é formado apenas por 0 e 1 na base decimal. Ou seja números que parecem ser binários mas são da base decimal.

O vício do Giovani em números vitorianos chegou a um nivel incontrolável tanto que tudo na sua vida tinha que envolver eles, como por exemplo fazer 10 morangos do amor, andar apenas com 1 sapato, correr 1101 metros todo dia, até pra comprar qualquer coisa no shopping tem que ser em quantidades vitorianas (felizmente 1 é um número vitoriano, infelizmente 0 não é um número vitoriano).

Você é amigo do Giovani e quer ajudar ele a controlar seu vício, para isso você teve a ideia de mostrar que os outros números são também bem próximos dos números vitorianos. Você provou a ele que todo inteiro positivo tem um múltiplo  positivo vitoriano. Ele não acredita em você então você cria um programa que dado um número inteiro positivo $N$ retorna o menor múltiplo vitoriano.

#### Entrada
Um único inteiro $N$

#### Saída
Uma string $S$ que representa o menor múltiplo inteiro positivo vitoriano de $N$
- é possível provar que $|S| \leq N$ (ou seja a quantidade de caracteres na resposta não ultrapassa $N$).

#### Restrições
* $1 \leq n \leq 10^6$

#### Informações Sobre a Pontuação
Essa tarefa é dividida em 3 subtarefas com diferentes pontuações:
- Subtarefa 1: $N \leq 20$ (16 pontos)
- Subtarefa 2: $N \leq 10^4$ (34 pontos)
- Subtarefa 3: Sem restrições adicionais (50 pontos)

#### Exemplo 1 — entrada
```
5
```
#### Exemplo 1 — saída
```
10
```

#### Exemplo 2 — entrada
```
1
```
#### Exemplo 2 — saída
```
1
```

#### Exemplo 3 — entrada
```
3
```
#### Exemplo 3 — saída
```
111
```

---

## D. D - Hotéis Infinitos

*Limite de tempo: 1.0 s — Memória: 256 MB — Pontos: 50*

A cidade de Larbos é famosa mundialmente por ter a maior concentração de hotéis. Porém, o NOIC (Núcleo Oficial do Infinito Conforto) está perdendo espaço no mercado e precisa agir rápido.

Para encontrar uma solução, Pedro foi escolhido. Em sua pesquisa, ele descobriu que um ônibus com pessoas infinitas está a caminho da cidade. Esses visitantes exigem um hotel com andares infinitos, e para atraí-los Pedro teve uma ideia: tirar uma foto de seus hotéis de forma que pareça que eles não têm fim em altura. Ou seja, a foto não pode mostrar espaço vazio acima dos prédios.

Na rua em que o NOIC atua existem N hotéis alinhados, cada um com altura A[i] metros. Pedro quer descobrir quantas fotos diferentes podem ser tiradas de modo que não sobre espaço vazio na primeira linha da imagem. Pedro está muito ocupado jogando Hollow Knight: Silksong e ele sabe que você é o melhor programador de Larbos, por isso pede sua ajuda para criar um programa que dado as alturas dos prédios retorna a quantidade de fotos que podem ser tiradas. (A definição de uma foto nesse contexto se encontra abaixo).

Mais formalmente: podemos representar os hotéis como uma matriz com N colunas (uma para cada prédio) e $Max(a[1],a[2], \ldots, a[N-1], a[N])$ linhas correspondendo a 1 metro de altura. Definimos M[i][j] = 1 se, e somente se, o prédio j tem altura maior ou igual a i.
Uma foto corresponde a uma submatriz desse arranjo.

Uma submatriz é obtida ao remover zero ou mais linhas/colunas do início ou do fim da matriz.

Por exemplo no primeiro caso de entrada:
(as células pintadas de pretos são as que $M[i][j]=1$)
![Alt text](https://i.ibb.co/whQzq1qD/imagem-2025-09-09-085557429.png)
denote: $((x_1,y_1), (x_2,y_2))$ como a submatriz em que o canto superior esquerdo é $M[x_1][y_1]$ e o canto inferior direito é $M[x_2][y_2]$. Perceba que contar a quantidade de fotos é também contar quantos $x_1<=x_2,y_1<=y_2$ existem para os quais existe um $x_1<=x<=x_2$ tal que $M[x][y_1] = 1$, ou seja é o mesmo que contar a quantidade de retângulos tal que a primeira fileira não seja composta apenas por caras em branco.

alguns exemplos de fotos válida são ((1, 1),(2, 2)), ((2,4),(2,4)), ((1,2),(3,2))
e alguns exemplos de fotos não válidas são: ((1,3),(2,4)) -> pois 1,3 e 1,4 mostram espaço em branco na foto, ((1,3),(2,3))->nem prédio tem na foto

* Vale ressaltar que um submatriz vazia não é considerado uma foto.

#### Entrada
* Na primeira linha da entrada será dado um inteiro $N$ o número de hotéis
* Na segunda linha há $N$ inteiros que representam a altura do $i$-ésimo hotel

#### Saída
A quantidade de fotos distintas que podem ser tiradas que faça parecer que o NOIC tenha hotéis infinitos.
**como essa quantidade pode ser muito grande imprima o resto da divisão da resposta por $10^9 + 7$.**

#### Restrições
* $1 \le N \le 2\cdot 10^5$
* $1 \le A_i \le 10^9$

#### Informações sobre subtarefas
* Subtarefa 1: $N \le 20, A[i] \le 20$ (5 pontos)
* Subtarefa 2: $N \le 100$ (10 pontos)
* Subtarefa 3: $N \le 2000$ (25 pontos)
* Subtarefa 4: $A[i] > A[i-1] \forall 1 < i \le N$ (25 pontos)
* Subtarefa 5: Sem restrições adicionais (35 pontos)

  



#### Exemplo 1 — entrada
```
2
1 2
```
#### Exemplo 1 — saída
```
7
```

#### Exemplo 2 — entrada
```
4
2 3 1 2
```
#### Exemplo 2 — saída
```
46
```

#### Exemplo 3 — entrada
```
1
5
```
#### Exemplo 3 — saída
```
15
```

---

## E. E - Promoção da Nlogônia

*Limite de tempo: 2.0 s — Memória: 256 MB — Pontos: 50*

Na cidade da Nlogônia, há exatamente $N$ pontos turísticos, conectados por $N-1$ estradas bidirecionais, formando uma árvore enraizada no ponto turístico $1$, que também é a entrada da cidade.

Cada ponto turístico vende exatamente um produto, que custa $a_i$ reais.

Você decidiu fazer uma viagem pela Nlogônia para conhecer os pontos turísticos e comprar alguns desses produtos. Entretanto, ouviu boatos de que o prefeito da cidade pretende interditar uma das estradas durante sua estadia. 

Quando uma estrada é interditada, a cidade se divide em duas partes. Os pontos turísticos que ficam desconectados da entrada são considerados afetados pela interdição. Como consequência do isolamento e da queda no fluxo de visitantes, os comerciantes desses pontos turísticos oferecem a possibilidade de comprar dois produtos por $b_i$ reais, com $b_i \ge 2 \cdot a_i$. Note que ainda é possível comprar apenas um produto por $a_i$ e essa promoção é válida somente para os pontos afetados.

Sabendo disso, você preparou $Q$ perguntas, cada uma composta por dois inteiros $i$ e $k$, indicando que a $i$-ésima estrada (numerada conforme a ordem de entrada) será interditada e que você deseja comprar exatamente $k$ produtos. Seu objetivo é determinar, para cada pergunta, o menor custo possível para comprar exatamente $k$ produtos.

#### Entrada
A primeira linha contém o inteiro $N$, a quantidade de pontos turísticos. A segunda e terceira linhas contém $N$ inteiros, respectimante, $a_1, a_2, \dots a_n$ e $b_1, b_2, \dots b_n$. As próximas $n-1$ linhas contém dois inteiros cada, $u_i, v_i$, indicando as cidades que cada estrada conecta. A linha seguinte contém o inteiro $Q$, a quantidade de perguntas. As últimas $Q$ linhas contém dois inteiros $i, k$, representando o índice da estrada a ser removida e a quantidade de produtos que devem ser comprados.

#### Saída
Imprima $Q$ linhas, a $i$-ésima linha deve conter a resposta para a $i$-ésima pergunta.

#### Restrições
As restrições do exercício deve ser informada através de listas, conforme o exemplo abaixo:

* $2 \leq N \leq 10^5$
* $1 \leq Q \leq 10^5$
* $1 \leq a_i, b_i \leq 10^9, b_i \ge 2 \cdot a_i$
* Para todas as queries, $1 \le i \le n-1, 1 \le k \le n$
* $1 \leq u_i, v_i \leq n$

#### Informações sobre a Pontuação

- (10 pontos) $N, Q \leq 20$
- (10 pontos) $b_i \geq 2 \cdot A$, sendo $A$ o maior $a_i$.
- (20 pontos) Para arestas $1 \leq i \leq N-1$: $u_i=1$ e $v_i=i+1$ (o grafo é uma estrela)
- (20 pontos) $N, Q \le 2000$
- (40 pontos) Sem restrições adicionais


#### Exemplo 1 — entrada
```
4
1 2 3 4
9 9 9 9
1 2
2 3
1 4
4
1 2
2 3
3 4
1 1
```
#### Exemplo 1 — saída
```
3
6
10
1
```

#### Exemplo 2 — entrada
```
4
4 14 28 38 
19 57 89 78 
1 2
2 3
3 4
6
1 1
3 2
2 4
3 3
1 4
2 2
```
#### Exemplo 2 — saída
```
4
18
84
46
84
18
```

#### Exemplo 3 — entrada
```
8
3 2 2 1 2 1 4 2 
8 7 6 7 5 6 9 7 
1 2
2 3
3 4
3 5
4 6
1 7
7 8
4
1 4
4 7
5 2
3 5
```
#### Exemplo 3 — saída
```
6
13
2
8
```
